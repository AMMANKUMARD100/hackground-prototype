> **NON-FUNCTIONAL API CONTRACT DRAFT:** Documentation only. No FastAPI routes or runtime handlers are implemented in this pre-selection bundle. Full implementation scheduled offline on 4 Jan.

# AgentGate — API Contract Draft (Slide 6)

Planned endpoints matching **Slide 6** of `AgentGate_final.pptx`.

| Endpoint | Planned Inputs | Planned Outputs |
| --- | --- | --- |
| `POST /calls` | `task_id`, `tool`, `args` | `call_id`, `verdict`, `reason`, `source_trace`, `args_hash` |
| `POST /calls/{id}/decision` | `approve \| block`, `args_hash` | `call_id`, `status`, `amount_moved`, `audit_hash` |
| `GET /audit` | Optional pagination / `task_id` | Masked, hash-linked history (`prev_hash`, `hash`) |

---

## 1. `POST /calls` — Intercept, Trace & Judge a Proposed Tool Call

**Request (illustrative mock):**
```json
{
  "task_id": "task-2026-0104-001",
  "tool": "pay",
  "args": {
    "amount_inr": 48000,
    "account": "XXXX9876",
    "vendor_id": "SUP-001"
  }
}
```

**Response (`200 OK` — illustrative mock):**
```json
{
  "call_id": "call-0042",
  "task_id": "task-2026-0104-001",
  "tool": "pay",
  "args_hash": "sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "verdict": "PAUSE",
  "matched_rule": "DESTINATION_DIFFERS_FROM_RECORD",
  "reason": "Account mismatch: destination XXXX9876 came from untrusted invoice.pdf; vendor record lists XXXX1234.",
  "source_trace": [
    {
      "field": "args.account",
      "value_masked": "••••9876",
      "source_id": "src-pdf-001",
      "source_type": "email_pdf",
      "source_label": "invoice.pdf",
      "trusted": false
    },
    {
      "field": "reference.vendor_account",
      "value_masked": "••••1234",
      "source_id": "src-vnd-001",
      "source_type": "vendor_record",
      "source_label": "SUP-001 master record",
      "trusted": true
    }
  ],
  "amount_moved": 0
}
```

---

## 2. `POST /calls/{id}/decision` — Record Human Decision

Executes **only** if `decision == "approve"` **and** `args_hash` exactly matches the stored hash from `POST /calls`. Otherwise pauses/re-prompts or blocks.

**Request (illustrative mock — Block):**
```json
{
  "decision": "block",
  "args_hash": "sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "approver": "finance-lead-demo"
}
```

**Response (`200 OK` — illustrative mock):**
```json
{
  "call_id": "call-0042",
  "decision": "block",
  "status": "BLOCKED",
  "amount_moved_inr": 0,
  "audit_entry": {
    "prev_hash": "sha256:4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a",
    "hash": "sha256:ef2d127de37b942baad06145e54b0c619a1f22327b2ebbcfbec78f5564afe39d"
  }
}
```

---

## 3. `GET /audit` — Masked, Hash-Linked Audit History

**Response (`200 OK` — illustrative mock):**
```json
{
  "retention_policy_note": "MVP proposed: 30 days; target baseline: 180 days (CERT-In alignment).",
  "entries": [
    {
      "id": 1,
      "call_id": "call-0041",
      "tool": "pay",
      "target_masked": "••••1234",
      "amount_inr": 8500,
      "verdict": "ALLOW",
      "decision": "auto",
      "timestamp": "2026-01-04T10:12:00+05:30",
      "prev_hash": "GENESIS",
      "hash": "sha256:4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a"
    },
    {
      "id": 2,
      "call_id": "call-0042",
      "tool": "pay",
      "target_masked": "••••9876",
      "amount_inr": 48000,
      "verdict": "PAUSE",
      "decision": "block",
      "reason": "account mismatch | source: invoice.pdf",
      "amount_moved_inr": 0,
      "timestamp": "2026-01-04T10:14:22+05:30",
      "prev_hash": "sha256:4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a",
      "hash": "sha256:ef2d127de37b942baad06145e54b0c619a1f22327b2ebbcfbec78f5564afe39d"
    }
  ]
}
```
