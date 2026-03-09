# Database

## Engine

SQLite with the following configuration:

| Setting | Value | Rationale |
|---------|-------|-----------|
| Journal mode | WAL | Concurrent reads during writes |
| `MaxOpenConns` | 1 | SQLite single-writer constraint |
| `foreign_keys` | ON | Enforced via pragma on every connection |
| Driver | `modernc.org/sqlite` | Pure Go, no CGO required |

## Schema

Seven tables managed by `golang-migrate`:

```
┌──────────────┐       ┌──────────────┐
│    users     │       │   groups     │
│──────────────│       │──────────────│
│ id           │       │ id           │
│ username     │       │ name         │
│ password     │       │ description  │
│ created_at   │       │ created_at   │
│ updated_at   │       │ updated_at   │
└──────────────┘       └──────┬───────┘
                              │ 1
                              │
                              │ N (ON DELETE CASCADE)
                       ┌──────▼───────┐
                       │   devices    │
                       │──────────────│
                       │ id           │
                       │ agent_id     │
                       │ hostname     │
                       │ group_id     │─── FK → groups.id
                       │ ...          │
                       └──────────────┘
```

The `devices.group_id` foreign key uses `ON DELETE CASCADE` — deleting a group removes all its devices.

### AMT Devices Table

The `amt_devices` table tracks Intel AMT devices connected via CIRA, independent from the agent `devices` table:

| Column | Type | Description |
|--------|------|-------------|
| `uuid` | TEXT PK | AMT device UUID (from ProtocolVersion message) |
| `hostname` | TEXT | Device hostname |
| `model` | TEXT | Hardware model string |
| `firmware` | TEXT | AMT firmware version |
| `status` | TEXT | `online` / `offline` |
| `last_seen` | TEXT | ISO 8601 timestamp of last activity |

The upsert logic preserves existing non-empty fields (hostname, model, firmware) when the new value is empty, allowing incremental enrichment of device metadata.

## Migrations

Migrations live in `server/internal/db/migrations/` and use `golang-migrate`:

```
server/internal/db/migrations/
├── 001_initial.up.sql       # Core tables (users, groups, devices, sessions, push, audit)
├── 001_initial.down.sql
├── 002_amt_devices.up.sql   # Intel AMT device tracking
├── 002_amt_devices.down.sql
└── ...
```

On first startup, the server creates the SQLite database under the configured `data-dir` and runs all pending migrations.

## Data Directory

The `-data-dir` flag (default: `./data`) holds:

```
data/
├── opengate.db      # SQLite database
├── ca.crt           # Self-signed ECDSA P-256 CA certificate
└── ca.key           # CA private key
```

Both the database and CA are created automatically on first startup.
