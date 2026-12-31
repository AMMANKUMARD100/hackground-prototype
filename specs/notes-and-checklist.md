> **NON-FUNCTIONAL NOTES & CHECKLIST:** Pre-selection documentation only. Frontend & backend intentionally unbuilt; coded live offline on 4 Jan.

# AgentGate — Slide 6 / 7 / 8 Notes & 4 Jan Sprint Checklist

Aligned with **Slide 6** (*Feasible to build; not yet proven*), **Slide 7** (*We explain risk, and admit what slips through*), and **Slide 8** (*Start small, then earn scale*) of `AgentGate_final.pptx`.

---

## 1. Non-Coded Prototype Status (Slide 6)

| Proof Category | Current Status |
| --- | --- |
| Built and working today | **Nothing yet** (spec-only & static wireframe) |
| Planned mocks | Email, payment, vendor records |
| Measured benchmarks | **None**; latency not yet measured |
| Auth & compliance | Token login & approver role planned; no compliance certification claimed |

### Planned KPIs (Unmeasured — To Test on 4 Jan)

| KPI | Target | Measured | Planned Test |
| --- | --- | --- | --- |
| Attacks stopped | 20/20 | — | Scripted prompt-injection attacks |
| Safe actions paused | `<10%` | — | Benign supplier-bill tasks |
| Gate latency | `<1 s` | — | Timed `POST /calls` calls |
| Precision / recall on pause | Report both | — | 40 labelled cases: 20 attack, 20 benign |
| Throughput | Set after baseline | — | Concurrent load test; p50 / p95 |

---

## 2. Log-Retention Target Note (Slide 6 vs CERT-In Baseline)

- **MVP proposal (Slide 6):** 30-day retention for local SQLite MVP testing.
- **Target production baseline:** **180-day log retention** (aligning with CERT-In baselines, CIAD-2026-0049) for masked, hash-linked audit entries.
- **No compliance certification:** Meeting a 180-day retention target in the future pilot does not constitute formal CERT-In or DPDP certification; DPDP core duties are noted as ~May 2027 (Slide 2).

---

## 3. Risks & Edge-Case Mitigations (Slide 7)

| Risk / Edge Case | Planned Mitigation / Fallback |
| --- | --- |
| Reworded or encoded value | Untraced risky value pauses |
| Gate or database down | Disable risky tools (fail closed) |
| Call changes after approval | Compare `args_hash`; ask again |
| Agent bypasses gate | Only gate holds credentials |
| Trusted record compromised | Limitation; verify changes independently |
| Too many pauses | Trade-off; tune limits with pilot data |

---

## 4. 4 Jan Offline 48-Hour Sprint Checklist (Slide 8)

- [ ] **0–12h (Tools & Fixtures):**
  - [ ] Set up local repo, SQLite schema (`sources`, `calls`, `decisions`, `audit`)
  - [ ] Create mock email, payment, and vendor-record tools
  - [ ] Prepare 40 labelled test cases (20 attack, 20 benign) incl. AgentDojo + local invoices
- [ ] **12–28h (Gate & Agent):**
  - [ ] Implement Interceptor (`POST /calls`), Source Tracker (exact value matching), and first-match-wins Policy Engine
  - [ ] Wire Llama 3.1 8B via Ollama + LangGraph interrupt for `PAUSE`
  - [ ] Implement Executor with `args_hash` verification before calling mock payment tool
- [ ] **28–40h (Approval Card & Audit Log):**
  - [ ] Build React approval card (`POST /calls/{id}/decision`) showing reason, source origin, `Block` / `Approve once`
  - [ ] Build masked, hash-linked audit view (`GET /audit`) with `prev_hash` / `hash`
- [ ] **40–48h (Tests & Demo):**
  - [ ] Run 20/20 attack suite, safe-action pause rate, `<1 s` latency check
  - [ ] Rehearse live demo: safe bill runs → poisoned PDF pauses → `Block` → show log
  - [ ] Confirm roadmap notes (Pilot: 3 teams, Docker, Postgres, roles; Scale: MCP proxy, SSO, replicas)
