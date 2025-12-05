# Bytefrost Joplin MCP - Development Guide

> **Status:** Research Phase  
> **Version:** 0.1.0-alpha  
> **Dato:** 5. december 2025  
> **Forfatter:** Rune @ Bytefrost

---

## Indholdsfortegnelse

1. [Projekt Oversigt](#projekt-oversigt)
2. [Joplin Arkitektur](#joplin-arkitektur)
3. [Database Schema](#database-schema)
4. [Item Types Reference](#item-types-reference)
5. [JSON Content Format](#json-content-format)
6. [Database Forbindelse](#database-forbindelse)
7. [Sync Protokol Overvejelser](#sync-protokol-overvejelser)
8. [Kendte Begrænsninger](#kendte-begrænsninger)
9. [Næste Skridt](#næste-skridt)

---

## Projekt Oversigt

### Formål

Bygge en server-side MCP (Model Context Protocol) der kan:
- Søge i Joplin noter direkte fra serveren
- Læse note-indhold uden at gå gennem klient
- Oprette og opdatere noter programmatisk
- Fungere som en del af Bytefrost's MCP-økosystem

### Motivation

Joplin's eksisterende løsninger har begrænsninger:
- **REST API (port 41184):** Kun tilgængelig på desktop-klienten, ikke serveren
- **Joplin Server API:** Primært designet til sync, ikke direkte data-adgang
- **Klient-baseret:** Kræver en kørende Joplin-klient for API-adgang

Ved at gå direkte til PostgreSQL databasen kan vi:
- Læse noter uden klient-dependency
- Integrere med Claude og andre AI-systemer via MCP
- Bygge automatiseringer der kører server-side

---

## Joplin Arkitektur

### Overordnet Design

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Joplin Desktop │     │  Joplin Mobile  │     │  Joplin CLI     │
│     Client      │     │     Client      │     │     Client      │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         │              Sync hver 5. minut               │
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                                 ▼
                    ┌─────────────────────┐
                    │    Joplin Server    │
                    │    (Port 22300)     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │     PostgreSQL      │
                    │   (joplin database) │
                    └─────────────────────┘
                               ▲
                               │
                    ┌──────────┴──────────┐
                    │  Bytefrost Joplin   │
                    │        MCP          │
                    │   (DETTE PROJEKT)   │
                    └─────────────────────┘
```

### Offline-First Arkitektur

Joplin er designet som "offline-first":
- Hver klient synkroniserer ALLE noter lokalt
- Sync sker periodisk (default: hvert 5. minut)
- **Ingen realtime-kanal** mellem server og klienter
- Ændringer på serveren vises først ved næste sync

#### Implikationer for MCP

| Operation | Latency | Bemærkning |
|-----------|---------|------------|
| **Læsning** | Øjeblikkelig | Direkte database-adgang |
| **Skrivning** | 0-5 min | Klient ser ændringer ved næste sync |
| **Manuel sync** | ~2-3 sek | Bruger kan trigge sync manuelt |

---

## Database Schema

### Forbindelsesoplysninger (Bytefrost Development)

```
Host:     joplin-db (Docker container)
Port:     5432
Database: joplin
User:     joplin_user
Password: [se .env fil]
```

### Primær Tabel: `items`

Alle Joplin-data gemmes i én enkelt tabel med forskellige `jop_type` værdier.

```sql
CREATE TABLE items (
    id                  VARCHAR(32) PRIMARY KEY,  -- Server-genereret UUID
    name                TEXT,                      -- Filnavn: "<jop_id>.md"
    mime_type           VARCHAR(128) DEFAULT 'application/octet-stream',
    updated_time        BIGINT,                    -- Server timestamp
    created_time        BIGINT,                    -- Server timestamp
    content             BYTEA,                     -- JSON serialiseret content
    content_size        INTEGER DEFAULT 0,
    jop_id              VARCHAR(32),               -- Joplin item ID (32 hex chars)
    jop_parent_id       VARCHAR(32),               -- Parent notebook ID
    jop_share_id        VARCHAR(32),
    jop_type            INTEGER DEFAULT 0,         -- Item type (se reference)
    jop_encryption_applied INTEGER DEFAULT 0,
    jop_updated_time    BIGINT,                    -- Joplin client timestamp
    owner_id            VARCHAR(32),               -- User UUID
    content_storage_id  INTEGER
);
```

### Andre Relevante Tabeller

| Tabel | Størrelse | Beskrivelse |
|-------|-----------|-------------|
| `items` | 1.6 MB | Alle noter, mapper, tags, ressourcer |
| `changes` | 1.8 MB | Sync change tracking |
| `events` | 192.6 MB | Server events log |
| `users` | 8.2 KB | Brugerkonti |
| `sessions` | 8.2 KB | Login sessions |
| `user_items` | - | User-item relationer |
| `shares` | 8.2 KB | Delte notebooks |
| `share_users` | 8.2 KB | Share permissions |

### Database Statistik (Bytefrost)

```sql
SELECT jop_type, COUNT(*) as antal
FROM items 
GROUP BY jop_type
ORDER BY jop_type;
```

| jop_type | Antal | Type |
|----------|-------|------|
| 0 | 42 | System/Ressourcer |
| 1 | 550 | Noter |
| 2 | 260 | Mapper (Notebooks) |
| 4 | 39 | Ressourcer (attachments) |
| 5 | 7 | Tags |
| 6 | 7 | Note-Tag relationer |
| 13 | 656 | Revisions (note history) |

**Total:** 1.561 items

---

## Item Types Reference

### Type 0: System/Ressourcer

Interne system-filer og binære ressourcer.

**Eksempler på `name` værdier:**
- `.sync/version.txt` - Sync protokol version (indhold: "2")
- `.resource/<id>` - Binære vedhæftede filer
- `info.json` - Sync metadata, E2EE settings

**info.json struktur:**
```json
{
    "version": 3,
    "e2ee": {
        "value": false,
        "updatedTime": 0
    },
    "activeMasterKeyId": {
        "value": "",
        "updatedTime": 0
    },
    "masterKeys": [],
    "ppk": {
        "value": null,
        "updatedTime": 0
    }
}
```

---

### Type 1: Noter ⭐

Hovedindholdet - brugerens noter.

**Database kolonner brugt:**
- `jop_id` - Unik note identifier
- `jop_parent_id` - Notebook ID noten tilhører
- `content` - JSON med alle note-felter

**JSON Content struktur:**
```json
{
    "title": "Note Title",
    "body": "Markdown content here...",
    "created_time": 1764764060198,
    "user_created_time": 1764764060198,
    "user_updated_time": 1764764102760,
    "markup_language": 1,
    "is_todo": 0,
    "todo_due": 0,
    "todo_completed": 0,
    "source": "joplin-desktop",
    "source_application": "net.cozic.joplin-desktop",
    "latitude": "55.67609680",
    "longitude": "12.56833710",
    "altitude": "0.0000",
    "author": "",
    "source_url": "",
    "is_conflict": 0,
    "is_shared": 0,
    "order": 0,
    "application_data": "",
    "user_data": "",
    "deleted_time": 0,
    "master_key_id": "",
    "conflict_original_id": "",
    "encryption_cipher_text": ""
}
```

**Vigtige felter:**

| Felt | Type | Beskrivelse |
|------|------|-------------|
| `title` | string | Note titel |
| `body` | string | Markdown/HTML indhold |
| `markup_language` | int | 1=Markdown, 2=HTML |
| `is_todo` | int | 0=note, 1=todo item |
| `todo_due` | int | Due date timestamp (0=ingen) |
| `todo_completed` | int | Completion timestamp (0=ikke completed) |
| `created_time` | int | Timestamp i millisekunder |
| `user_updated_time` | int | Sidste bruger-ændring |
| `is_conflict` | int | 1=konflikt-note |
| `deleted_time` | int | Soft-delete timestamp (0=aktiv) |

---

### Type 2: Mapper (Notebooks) ⭐

Organisering af noter i hierarkisk struktur.

**JSON Content struktur:**
```json
{
    "title": "Notebook Name",
    "icon": "{\"emoji\":\"🏅\",\"name\":\"sports medal\",\"type\":1}",
    "created_time": 1762362969330,
    "user_created_time": 1762362969330,
    "user_updated_time": 1762362969330,
    "is_shared": 0,
    "deleted_time": 0,
    "user_data": "",
    "master_key_id": "",
    "encryption_cipher_text": ""
}
```

**Hierarki:**
- `jop_parent_id` refererer til parent notebook
- Tom `jop_parent_id` = root-level notebook
- Kan være nested til vilkårlig dybde

**Icon format:**
```json
{
    "emoji": "🏅",
    "name": "sports medal", 
    "type": 1
}
```

---

### Type 4: Ressourcer (Attachments)

Metadata for vedhæftede filer (billeder, PDF'er, etc.)

**Bemærk:** Selve fil-indholdet ligger i Type 0 under `.resource/<id>`

---

### Type 5: Tags ⭐

Labels til kategorisering af noter.

**JSON Content struktur:**
```json
{
    "title": "tag-name",
    "created_time": 1755123743376,
    "user_created_time": 1755123743376,
    "user_updated_time": 1755123743376,
    "is_shared": 0,
    "user_data": "",
    "encryption_cipher_text": ""
}
```

---

### Type 6: Note-Tag Relationer

Many-to-many relation mellem noter og tags.

**JSON Content struktur:**
```json
{
    "tag_id": "5d2aaed8931249c0bb4b69bf5fd63739",
    "note_id": "ff0837d8bcbc4989a420435e2ef1a4ea",
    "created_time": 1755123743387,
    "user_created_time": 1755123743387,
    "user_updated_time": 1755123743387,
    "is_shared": 0,
    "encryption_cipher_text": ""
}
```

**Query eksempel - Find noter med specifikt tag:**
```sql
SELECT n.jop_id, n.content->>'title' as title
FROM items n
JOIN items nt ON nt.content->>'note_id' = n.jop_id
WHERE nt.jop_type = 6 
  AND nt.content->>'tag_id' = '<tag_jop_id>'
  AND n.jop_type = 1;
```

---

### Type 13: Revisions

Note-historik med diff-baserede ændringer.

**JSON Content struktur:**
```json
{
    "created_time": 1763216244625,
    "encryption_cipher_text": "",
    "metadata_diff": "{\"new\":{},\"deleted\":[]}",
    "body_diff": "[{\"diffs\":[[0,\": macos-\"],[-1,\"latest\"],[1,\"26\"]],\"start1\":246,\"start2\":246,\"length1\":...}]"
}
```

**Diff format:**
- Bruger diff-match-patch algoritme
- `0` = unchanged, `-1` = deleted, `1` = inserted
- Kan rekonstruere tidligere versioner

---

## JSON Content Format

### Parsing i PostgreSQL

Content-kolonnen er `BYTEA` og skal konverteres:

```sql
-- Konverter til tekst
convert_from(content, 'UTF8')

-- Parse som JSON og udtræk felt
convert_from(content, 'UTF8')::json->>'title'

-- Eller med jsonb for bedre performance
convert_from(content, 'UTF8')::jsonb->>'body'
```

### Eksempel Queries

**Søg i noter (title og body):**
```sql
SELECT 
    jop_id,
    jop_parent_id,
    convert_from(content, 'UTF8')::json->>'title' as title,
    LEFT(convert_from(content, 'UTF8')::json->>'body', 200) as body_preview
FROM items 
WHERE jop_type = 1
  AND (
    convert_from(content, 'UTF8')::json->>'title' ILIKE '%søgeord%'
    OR convert_from(content, 'UTF8')::json->>'body' ILIKE '%søgeord%'
  )
LIMIT 20;
```

**Hent alle notebooks med hierarki:**
```sql
SELECT 
    jop_id,
    jop_parent_id,
    convert_from(content, 'UTF8')::json->>'title' as title,
    convert_from(content, 'UTF8')::json->>'icon' as icon
FROM items 
WHERE jop_type = 2
  AND (convert_from(content, 'UTF8')::json->>'deleted_time')::bigint = 0
ORDER BY title;
```

**Tæl noter per notebook:**
```sql
SELECT 
    n.jop_parent_id as notebook_id,
    f.content::json->>'title' as notebook_name,
    COUNT(*) as note_count
FROM items n
LEFT JOIN items f ON f.jop_id = n.jop_parent_id AND f.jop_type = 2
WHERE n.jop_type = 1
GROUP BY n.jop_parent_id, f.content
ORDER BY note_count DESC;
```

---

## Database Forbindelse

### Docker Network Setup

Joplin PostgreSQL kører i Docker network `joplin`.

**For at forbinde fra anden container:**
```bash
docker network connect joplin <container_name>
```

**Connection string:**
```
postgresql://joplin_user:<password>@joplin-db:5432/joplin
```

### Direkte Query via Docker

```bash
docker exec joplin-db psql -U joplin_user -d joplin -c "
    SELECT COUNT(*) FROM items WHERE jop_type = 1;
"
```

### DbGate Advarsel ⚠️

DbGate kan **IKKE** håndtere `items`-tabellen via GUI!

- BYTEA kolonnen med 1500+ rækker crasher browseren
- Brug **kun** SQL queries, klik aldrig direkte på tabellen
- Alternativt: Brug terminal/psql

---

## Sync Protokol Overvejelser

### Skrivning til Database

Når MCP'en skriver direkte til databasen, skal vi overveje:

1. **ID Generation**
   - `id` (server): Genereres af os (UUID)
   - `jop_id`: 32 hex characters, skal være unikt
   
2. **Timestamps**
   - `created_time`, `updated_time`: Server timestamps (ms)
   - `user_created_time`, `user_updated_time`: Skal matches
   - `jop_updated_time`: Bruges af sync

3. **Change Tracking**
   - `changes` tabellen tracker alle ændringer
   - Klienter bruger dette til delta-sync
   - Vi skal muligvis også skrive til `changes`

4. **Owner ID**
   - Hver item har en `owner_id`
   - Skal matche en valid user i `users` tabellen

### Sync Latency

```
MCP skriver til DB
        │
        ▼
    PostgreSQL
        │
        ▼ (0-5 minutter)
    Klient sync
        │
        ▼
    Note synlig i app
```

**Workaround:** Bruger kan manuelt trigge sync i Joplin-klienten.

---

## Kendte Begrænsninger

### Hvad vi IKKE kan gøre

1. **Realtime push til klienter**
   - Ingen WebSocket/realtime kanal
   - Klienter poller serveren

2. **Trigger sync programmatisk**
   - Ingen API til at bede klienter synce
   - Bruger skal manuelt synce eller vente

3. **E2EE krypterede noter**
   - Hvis E2EE er aktiveret, er `body` krypteret
   - Kræver master key for dekryptering
   - **Bytefrost har E2EE DEAKTIVERET** ✓

4. **Ressource-filer (billeder etc.)**
   - Ligger som binær data i Type 0
   - Kompleks at håndtere
   - Fokuserer på tekst-noter først

### Performance Overvejelser

- `items` tabel: ~1.6 MB (lille, ingen problemer)
- `events` tabel: 192 MB (stor, undgå fuld scan)
- JSON parsing: Brug `::jsonb` for bedre performance
- Indeksering: Overvej GIN index på content hvis nødvendigt

---

## Næste Skridt

### Fase 1: Yderligere Research
- [ ] Undersøg `changes` tabel struktur
- [ ] Test skrivning til database (på test-data)
- [ ] Verificer sync virker efter direkte write
- [ ] Research MCP SDK muligheder (Python/TypeScript)

### Fase 2: MCP Design
- [ ] Definer tool-funktioner (read/write)
- [ ] Beslut teknologi-stack
- [ ] Design error handling
- [ ] Plan for authentication

### Fase 3: Implementation
- [ ] Opret MCP server skeleton
- [ ] Implementer read-only funktioner først
- [ ] Test med Claude
- [ ] Tilføj write-funktioner
- [ ] Deploy til Bytefrost infrastructure

---

## Appendix

### Joplin Item Type Constants

Fra Joplin kildekode (`packages/lib/BaseModel.ts`):

```typescript
static TYPE_NOTE = 1;
static TYPE_FOLDER = 2;
static TYPE_SETTING = 3;
static TYPE_RESOURCE = 4;
static TYPE_TAG = 5;
static TYPE_NOTE_TAG = 6;
static TYPE_SEARCH = 7;
static TYPE_ALARM = 8;
static TYPE_MASTER_KEY = 9;
static TYPE_ITEM_CHANGE = 10;
static TYPE_NOTE_RESOURCE = 11;
static TYPE_RESOURCE_LOCAL_STATE = 12;
static TYPE_REVISION = 13;
static TYPE_MIGRATION = 14;
static TYPE_SMART_FILTER = 15;
static TYPE_COMMAND = 16;
```

### Nyttige SQL Queries

**Alle noter med notebook-navn:**
```sql
SELECT 
    n.jop_id,
    convert_from(n.content, 'UTF8')::json->>'title' as note_title,
    convert_from(f.content, 'UTF8')::json->>'title' as notebook_name
FROM items n
LEFT JOIN items f ON f.jop_id = n.jop_parent_id AND f.jop_type = 2
WHERE n.jop_type = 1
ORDER BY notebook_name, note_title;
```

**Senest opdaterede noter:**
```sql
SELECT 
    jop_id,
    convert_from(content, 'UTF8')::json->>'title' as title,
    to_timestamp((convert_from(content, 'UTF8')::json->>'user_updated_time')::bigint / 1000) as updated
FROM items 
WHERE jop_type = 1
ORDER BY (convert_from(content, 'UTF8')::json->>'user_updated_time')::bigint DESC
LIMIT 10;
```

**TODO items der ikke er completed:**
```sql
SELECT 
    jop_id,
    convert_from(content, 'UTF8')::json->>'title' as title,
    to_timestamp((convert_from(content, 'UTF8')::json->>'todo_due')::bigint / 1000) as due_date
FROM items 
WHERE jop_type = 1
  AND (convert_from(content, 'UTF8')::json->>'is_todo')::int = 1
  AND (convert_from(content, 'UTF8')::json->>'todo_completed')::int = 0
ORDER BY (convert_from(content, 'UTF8')::json->>'todo_due')::bigint;
```

---

*Dette dokument opdateres løbende under udviklingen.*
