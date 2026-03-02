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

Six tables managed by `golang-migrate`:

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

## Migrations

Migrations live in `server/internal/db/migrations/` and use `golang-migrate`:

```
server/internal/db/migrations/
├── 001_initial.up.sql
├── 001_initial.down.sql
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
