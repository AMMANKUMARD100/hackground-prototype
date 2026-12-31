> **NON-FUNCTIONAL SCHEMA DRAFT:** Documentation DDL only — NOT executed against any database. Full SQLite setup will be built offline on 4 Jan.

# AgentGate — Database Schema Draft (Slides 4 & 6)

Planned SQLite tables matching **Slide 6** of `AgentGate_final.pptx`.

| Table | Planned Fields | Purpose |
| --- | --- | --- |
| `sources` | `id`, `type`, `trusted`, `value_hash` | Tags every input value with origin and trust level |
| `calls` | `id`, `tool`, `args_hash`, `verdict` | Stores intercepted tool calls and deterministic rule verdicts |
| `decisions` | `call_id`, `approver`, `time` | Records human `approve` or `block` decision on paused calls |
| `audit` | `call_id`, `prev_hash`, `hash` | Masked, hash-linked append-only history |

---

## Illustrative SQLite DDL Draft (Non-Executed)

```sql
-- 1. Sources: tagged inputs and extracted value hashes
CREATE TABLE sources (
    id          TEXT PRIMARY KEY,
    type        TEXT NOT NULL,          -- e.g. user_prompt, vendor_record, email_pdf
    label       TEXT NOT NULL,          -- e.g. "invoice.pdf", "SUP-001 record"
    trusted     INTEGER NOT NULL,       -- 1 = trusted, 0 = untrusted
    value_hash  TEXT NOT NULL,          -- SHA-256 of canonicalized value
    created_at  TEXT NOT NULL
);

-- 2. Calls: intercepted agent tool calls and policy verdicts
CREATE TABLE calls (
    id            TEXT PRIMARY KEY,
    task_id       TEXT NOT NULL,
    tool          TEXT NOT NULL,        -- e.g. pay, send_email
    args_masked   TEXT NOT NULL,        -- masked JSON (e.g. {"account":"XXXX9876"})
    args_hash     TEXT NOT NULL,        -- SHA-256 of canonical args (tamper check)
    verdict       TEXT NOT NULL,        -- ALLOW | PAUSE | BLOCK
    reason        TEXT,
    source_id     TEXT REFERENCES sources(id),
    created_at    TEXT NOT NULL
);

-- 3. Decisions: human approval or block decisions
CREATE TABLE decisions (
    id          TEXT PRIMARY KEY,
    call_id     TEXT NOT NULL REFERENCES calls(id),
    decision    TEXT NOT NULL,          -- approve | block
    approver    TEXT NOT NULL,          -- approver role / identifier
    args_hash   TEXT NOT NULL,          -- must match calls.args_hash to execute
    time        TEXT NOT NULL
);

-- 4. Audit: masked, hash-linked log entries
CREATE TABLE audit (
    seq         INTEGER PRIMARY KEY AUTOINCREMENT,
    call_id     TEXT NOT NULL REFERENCES calls(id),
    summary     TEXT NOT NULL,          -- masked human-readable summary
    amount_inr  INTEGER DEFAULT 0,      -- ₹0 moved when blocked/paused
    prev_hash   TEXT NOT NULL,          -- previous row hash or "GENESIS"
    hash        TEXT NOT NULL,          -- SHA-256(prev_hash || call_id || summary || timestamp)
    created_at  TEXT NOT NULL
);
```

> **Note on Hash-Chain Guarantee (Slide 10):** A hash chain detects post-hoc edits **only** if the latest hash (tip) is protected or anchored independently.
