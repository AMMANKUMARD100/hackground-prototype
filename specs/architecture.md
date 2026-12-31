> **NON-FUNCTIONAL SPECIFICATION:** Architecture and data-flow draft only. Frontend & backend intentionally unbuilt; coded live offline on 4 Jan.

# AgentGate — Architecture & Data-Flow Specification

Aligned with **Slide 3** (*One checkpoint traces, judges and records*) and **Slide 5** (*Simple parts keep decisions inspectable*) of `AgentGate_final.pptx`.

---

## 1. Five-Step Checkpoint Pipeline (Slide 3)

```mermaid
flowchart LR
    A["1. Ask\nUser states task"] --> B["2. Propose\nAgent calls tool"]
    B --> C["3. Trace\nMatch values to sources"]
    C --> D["4. Decide\nAllow, pause, block"]
    D --> E["5. Record\nRun approved call; log"]
```

| Module | Feature |
| --- | --- |
| **Interceptor** | Wraps every tool call so the agent cannot bypass the gate |
| **Source Tracker** | Tags inputs and value origins (`trusted` vs `untrusted`) |
| **Policy Engine** | Ordered, testable, deterministic rules (first match wins) |
| **Approval Card** | Shows reason, source origin, and `Block` / `Approve once` actions |
| **Executor** | Runs only the unchanged approved call (`args_hash` verified) |
| **Audit Log** | Masked, hash-linked history (`prev_hash`, `hash`) |

**USP:** Source-first approval. *Novelty is the combination and clarity; uniqueness is unverified.*

---

## 2. System Component & Data-Flow Diagram (Slide 5)

```mermaid
flowchart TD
    subgraph Inputs["Inputs (Mocked in MVP)"]
        U["User Request\n(trusted)"]
        V["Vendor Record\n(trusted: XXXX1234)"]
        P["Email / invoice.pdf\n(untrusted: XXXX9876)"]
    end

    Agent["Agent\nLlama 3.1 8B via Ollama\n(planned)"]

    subgraph Gate["AgentGate Checkpoint (FastAPI - planned)"]
        INT["Interceptor\nPOST /calls"]
        ST["Source Tracker\nexact value matching"]
        PE["Policy Engine\nfirst match wins"]
        EX["Executor\nchecks args_hash match"]
    end

    Card["Approval Card (React - planned)\nPOST /calls/{id}/decision"]
    Tools["Mock Tools (planned)\nEmail, Payment"]
    DB[("SQLite (planned)\nsources, calls, decisions, audit")]

    U --> Agent
    V --> ST
    P --> Agent
    P --> ST
    Agent -->|"Proposed tool call\npay(48000, XXXX9876)"| INT
    INT --> ST
    ST --> PE
    PE -->|"ALLOW"| EX
    PE -->|"PAUSE"| Card
    PE -->|"BLOCK"| DB
    Card -->|"Approve once (unchanged args_hash)"| EX
    Card -->|"Block (₹0 moved)"| DB
    EX --> Tools
    INT --> DB
    PE --> DB
    Card --> DB
    EX --> DB
```

---

## 3. Planned Technology Stack (Slide 5 — Not Yet Built)

| Planned Choice | Why It Fits |
| --- | --- |
| **Llama 3.1 8B (Meta), Ollama** | Local inference; ₹0 per-call API fee |
| **LangGraph interrupts** | Pause and resume workflows cleanly on `PAUSE` verdict |
| **Python + FastAPI** | Quick rule engine and API development |
| **React** | Clear interactive approval card |
| **SQLite** | Zero-server MVP storage |
| **Exact value matching** | Predictable; needs no training |
| **AgentDojo + own invoices** | Public prompt-injection attacks plus local invoice cases |

> **Security invariant (Slide 7):** Only the gate/executor holds tool credentials. If the gate or database is down, risky tools are disabled (fail closed). If call arguments change after approval (`args_hash` mismatch), the gate pauses and asks again.
