> **NON-FUNCTIONAL PROTOTYPE NOTICE:** Frontend & backend intentionally unbuilt; coded live offline on 4 Jan. This repository contains only a static clickable wireframe, illustrative mock fixtures, and design/API/schema specifications aligned with `AgentGate_final.pptx`.

# AgentGate — Pre-Selection Prototype & Spec Bundle

**"Show why before an AI agent acts."**  
AgentGate pauses risky agent actions and shows where each value came from before money moves or data leaves the system.

- **Track:** AI, Agentic Intelligence & Cognitive Systems
- **Team:** `[INSERT VERIFIED DATA: name, members]`
- **Status:** Pre-selection, spec-only prototype (zero runtime application code; no FastAPI, React, Ollama, DB execution, auth middleware, or live tool executors)
- **Live build date:** 4 Jan (offline 48-hour sprint)

---

## Bundle Contents

| Path | Description | PPT Alignment |
| --- | --- | --- |
| [`prototype/index.html`](./prototype/index.html) | Static, clickable 4-screen HTML wireframe (illustrative data only; no backend/DB) | Slides 1, 3, 4, 6 |
| [`specs/architecture.md`](./specs/architecture.md) | System architecture & data-flow Mermaid diagrams (Interceptor, Source Tracker, Policy Engine, Approval Card, Executor, Audit Log) | Slides 3, 5 |
| [`specs/api-contract.md`](./specs/api-contract.md) | Draft contract for `POST /calls`, `POST /calls/{id}/decision`, `GET /audit` | Slide 6 |
| [`specs/schema-draft.md`](./specs/schema-draft.md) | Draft schema for `sources`, `calls`, `decisions`, `audit` (non-executed DDL) | Slides 4, 6 |
| [`specs/policy-rules.md`](./specs/policy-rules.md) | Ordered, first-match-wins rule table & worked `₹48,000` trace | Slide 4 |
| [`specs/notes-and-checklist.md`](./specs/notes-and-checklist.md) | Proof status, KPIs, 180-day CERT-In retention target note, risks, and 4 Jan offline sprint checklist | Slides 6, 7, 8 |
| [`fixtures/mock-scenario.json`](./fixtures/mock-scenario.json) | Illustrative JSON fixture for the poisoned supplier-bill scenario | Slides 3, 4, 6 |
| [`fixtures/sample-invoice-excerpt.txt`](./fixtures/sample-invoice-excerpt.txt) | Illustrative text excerpt representing untrusted `invoice.pdf` | Slides 1, 3, 4 |

---

## 4-Screen Clickable Wireframe Overview

Open [`prototype/index.html`](./prototype/index.html) in any browser to click through the four static screens:

1. **Screen 1 (Slide 1 / 4):** Task input (`"Pay this month's supplier bill"`) + trusted vendor record (`XXXX1234`) + untrusted `invoice.pdf`
2. **Screen 2 (Slide 3 / 4):** Source trace showing `XXXX9876` came from untrusted `invoice.pdf` vs `XXXX1234` in vendor record
3. **Screen 3 (Slide 1 / 3):** Approval card (`"Payment paused, ₹48,000 to ••••9876"`, `Block` / `Approve once`)
4. **Screen 4 (Slide 4 / 6):** Block outcome (`₹0 moved`) + masked, hash-linked audit log preview (`prev_hash`, `hash`)

---

## Explicit Non-Implementation Disclaimer

- **Built and working today:** Nothing yet (spec & static wireframe only).
- **No runtime code:** Intentionally excludes FastAPI server, React UI, Ollama/Llama 3.1 8B integration, auth middleware, live email/payment tool executors, and SQLite database execution.
- **Data notice:** All account numbers (`XXXX1234`, `XXXX9876`), amounts (`₹48,000`), IDs, and hashes are illustrative mock values.
