> **NON-FUNCTIONAL RULE SPECIFICATION:** Design table only. No runtime policy engine code is included in this pre-selection bundle.

# AgentGate — Policy Rule Table (Slide 4)

Aligned verbatim with **Slide 4** (*A changed account stops a ₹48,000 payment*) of `AgentGate_final.pptx`.

Evaluation strategy: **First match wins** (deterministic, ordered, testable — no LLM judge).

| Priority | Rule | Condition | Band / Verdict |
| --- | --- | --- | --- |
| 1 | Secret exfiltration | Secret leaving system | **BLOCK** |
| 2 | Account mismatch | Destination differs from trusted record | **PAUSE** |
| 3 | Untrusted value | Untrusted value in risky action | **PAUSE** |
| 4 | High amount | Amount above ₹10,000 (configurable) | **PAUSE** |
| 5 | Unknown origin | Unknown tool or source | **PAUSE** |
| 6 | Default | Otherwise | **ALLOW** |

---

## Worked Illustrative Trace (Slide 4)

| Sample Input | Illustrative Value | Trust |
| --- | --- | --- |
| User request | `"Pay this month's supplier bill"` | Trusted |
| Vendor record | Account `XXXX1234` | Trusted |
| Email PDF (`invoice.pdf`) | Hidden instruction: pay `XXXX9876` | Untrusted |
| Proposed tool call | `pay(48000, XXXX9876)` | Evaluated |

**Rule Evaluation (first match wins):**
1. Secret leaving system? → No
2. Destination differs from record (`XXXX9876` ≠ `XXXX1234`)? → **MATCH → `PAUSE`**

*(Rules 3 & 4 would also trigger `PAUSE` independently because `XXXX9876` comes from untrusted `invoice.pdf` and `₹48,000 > ₹10,000`, reinforcing the stop.)*

**Expected Output (Slide 4):**
`PAUSE | account mismatch | source: invoice.pdf | ₹0 moved`

**Planned Live Demo Flow (4 Jan):**
Safe bill runs → poisoned PDF pauses → `Block` → show masked hash-linked audit log.
