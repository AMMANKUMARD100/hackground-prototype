> **NON-FUNCTIONAL PROTOTYPE — STATIC ILLUSTRATIVE SCREENS — NO BACKEND OR LIVE SECURITY ENFORCEMENT.**

# AgentGate (`AgentGate_suspend`) — Pre-Selection Prototype & Spec Bundle

**"Show why before an AI agent acts — and suspend the agent when containment is required."**  
AgentGate pauses risky agent actions, shows where each value came from, and illustrates how an agent can be placed into a **SUSPENDED** state pending human review and reinstatement before further tool calls proceed.

- **Track:** AI, Agentic Intelligence & Cognitive Systems
- **Team:** `[INSERT VERIFIED DATA: name, members]`
- **Repository:** `https://github.com/AMMANKUMARD100/hackground-prototype`
- **Status:** Pre-selection static design prototype only (HTML + CSS wireframe, illustrative mock fixtures, and specification documents)
- **Live build date:** 4 Jan (planned offline 48-hour sprint)

---

## 1. Prototype Purpose

This repository communicates the **AgentGate** source-first approval concept and the **AgentGate_suspend** containment lifecycle visually, without turning the pre-selection submission into a working application.

All interactive elements in [`prototype/index.html`](./prototype/index.html) use pure CSS radio-button state transitions to switch between pre-designed storyboard mockups. Zero JavaScript, backend logic, or live enforcement is included.

---

## 2. Bundle Contents

| Path | Description | PPT Alignment |
| --- | --- | --- |
| [`prototype/index.html`](./prototype/index.html) | Static, clickable HTML/CSS prototype (6 storyboard screens, responsive dark cybersecurity UI) | Slides 1, 3, 4, 6 + Suspension extension |
| [`specs/architecture.md`](./specs/architecture.md) | Proposed architecture, 5-step pipeline, and Section 4 suspension lifecycle state diagram | Slides 3, 5 + Suspension extension |
| [`specs/api-contract.md`](./specs/api-contract.md) | Draft contract for `POST /calls`, `POST /calls/{id}/decision`, `GET /audit` | Slide 6 |
| [`specs/schema-draft.md`](./specs/schema-draft.md) | Non-executed SQLite DDL draft for `sources`, `calls`, `decisions`, `audit` | Slides 4, 6 |
| [`specs/policy-rules.md`](./specs/policy-rules.md) | Ordered, first-match-wins rule table & worked `₹48,000` trace | Slide 4 |
| [`specs/notes-and-checklist.md`](./specs/notes-and-checklist.md) | Proof status, KPI targets, 180-day CERT-In retention target note, risks, and 4 Jan sprint checklist | Slides 6, 7, 8 |
| [`fixtures/mock-scenario.json`](./fixtures/mock-scenario.json) | Illustrative JSON fixture for the poisoned supplier-bill scenario | Slides 3, 4, 6 |
| [`fixtures/sample-invoice-excerpt.txt`](./fixtures/sample-invoice-excerpt.txt) | Illustrative text excerpt representing untrusted `invoice.pdf` | Slides 1, 3, 4 |

---

## 3. Prototype Screen Descriptions

Open [`prototype/index.html`](./prototype/index.html) directly in any browser (no server needed):

1. **Screen 01 — Task Input & Context Sources (Slide 1 / 4):** Shows the trusted user request (`"Pay this month's supplier bill"`), trusted vendor record (`XXXX1234`), untrusted `invoice.pdf` (`₹48,000`, hidden instruction `pay XXXX9876`), and pre-incident mock status for `agent-finance-01`.
2. **Screen 02 — Source Trace & Policy Evaluation (Slide 3 / 4):** Shows the intercepted mock call `pay(48000, XXXX9876)`, exact origin table (`XXXX9876` from untrusted `invoice.pdf` vs `XXXX1234` from `SUP-001`), first-match-wins Rule #2 (`PAUSE`), and a compact distinction between action-level blocking, agent-level suspension, and human reinstatement.
3. **Screen 03 — Human Approval Card (Slide 1 / 3):** Displays `"Payment paused — ₹48,000 to ••••9876"` with bound mock `args_hash` and **distinct branching**:
   - **`Block`** → navigates to **Screen 04** (action rejected + agent `SUSPENDED` + audit preview).
   - **`Approve once`** → navigates to **Screen 06** (scoped one-time approval for this exact call only).
4. **Screen 04 — Block Outcome, Suspension & Audit Log (Outcome A, Slide 4 / 6):** Illustrates `call-0042` rejected (`₹0 moved`), `agent-finance-01` placed in `SUSPENDED` state, follow-up calls rejected (`call-0043`, `call-0044`), and a masked, hash-linked audit log preview (`prev_hash`, `hash`).
5. **Screen 05 — Agent Status & Suspension Lifecycle (Dedicated View):** Displays agent identity, `SUSPENDED` status, suspension reason, triggering incident (`INC-0104-001`), rejected subsequent call count (`2` mock calls), mandatory human review requirement, pending reinstatement status, the 7-step suspension lifecycle timeline, a comparison table (action-level block vs agent-level suspension vs human reinstatement), and the proposed credential/tool-access boundary caveat.
6. **Screen 06 — Approve-Once Outcome (Outcome B, Scoped):** Alternate storyboard state confirming that approving once applies **only** to `call-0042` with its exact unchanged `args_hash`, granting no general or permanent permission for future calls.

---

## 4. Illustrative Suspension Lifecycle

1. Agent proposes a dangerous tool action (`pay(48000, XXXX9876)`).
2. AgentGate detects the violation (untrusted source / account mismatch).
3. The proposed action is paused (`₹0 moved`).
4. The agent enters a `SUSPENDED` state.
5. Subsequent tool calls are rejected while suspended (`call-0043`, `call-0044` illustrative).
6. A human administrator reviews the incident and masked audit log.
7. Explicit human reinstatement is required before the agent can resume `ACTIVE` status.

> **Containment boundary note:** In the proposed architecture, suspension only provides meaningful containment if **only the gate/executor holds tool credentials**, every tool path routes through the gate with no bypass, and risky tools **fail closed** if the gate or state store is unavailable.

---

## 5. What Is Visually Represented vs. Not Implemented

| Area | Represented Visually (Static Mockup) | Implemented Today? |
| --- | --- | --- |
| Task input, source trace & approval card | Yes (`prototype/index.html` Screens 01–03) | **No** (no parser, LLM, or UI runtime) |
| Distinct `Block` vs `Approve once` outcomes | Yes (Screens 04 & 06, CSS navigation) | **No** (no execution or approval persistence) |
| Agent-wide suspension & reinstatement lifecycle | Yes (Screens 04 & 05, 7-step timeline) | **No** (no live suspension state or gate) |
| Masked, hash-linked audit log | Yes (illustrative preview table & mock hashes) | **No** (no SHA-256 chain or SQLite DB) |
| Backend API (`POST /calls`, `/decision`, `GET /audit`) | Spec draft only (`specs/api-contract.md`) | **No** (no FastAPI server) |
| Authentication & live tool integrations | Documented as planned | **No** (no auth, email, or payment integration) |

**No measured performance or tested security effectiveness is claimed.** All account numbers (`XXXX1234`, `XXXX9876`), amounts (`₹48,000`), incident IDs (`INC-0104-001`), rejected-call counts, and hashes are illustrative mock values.

---

## 6. Planned Implementation Roadmap (Future Work)

- **4 Jan Offline MVP (48-hour sprint):** Build mock tools & SQLite schema (0–12h) → FastAPI gate, Source Tracker, Policy Engine & LangGraph interrupts (12–28h) → React approval card, suspension state & hash-linked audit view (28–40h) → 40-case evaluation & live demo rehearsal (40–48h). See [`specs/notes-and-checklist.md`](./specs/notes-and-checklist.md).
- **Pilot (planned next):** 3 teams, Docker, Postgres, role-based approvers, 180-day retention target (CERT-In baseline alignment).
- **Scale (planned later):** MCP proxy, single sign-on, gate replicas.
