# Certification Ramp & Study Guide

## IBM Certified Associate Developer — Quantum Computation using Qiskit v2.X (Exam C1000-179)

> *Module to append to the [6-month quantum curriculum](00-curriculum.md). Placed to be earned **before the Month-5 capstones** — inserted as a dedicated 2-week sprint at Weeks 16–17.*

[![Exam](https://img.shields.io/badge/Exam-C1000--179-052FAD.svg)](https://www.ibm.com/training/certification/ibm-certified-quantum-computation-using-qiskit-v2x-developer-associate-C9008400)
[![Questions](https://img.shields.io/badge/Questions-68-blue.svg)]()
[![Pass](https://img.shields.io/badge/Pass-47%2F68_(69%25)-success.svg)]()
[![Time](https://img.shields.io/badge/Time-90_min-orange.svg)]()
[![Cost](https://img.shields.io/badge/Cost-~%24200-yellow.svg)]()

---

## Table of Contents

1. [Exam Facts (verified)](#1-exam-facts-verified)
2. [Gap Analysis Framework](#2-gap-analysis-framework-for-an-expert-engineer-who-finished-months-14)
3. [The 2-Week Ramp (~30 hours)](#3-the-2-week-ramp-30-hours-day-by-day)
4. [Exam-Day Cheat Sheet](#4-exam-day-cheat-sheet-one-memorizable-page)
5. [Practice Question Strategy](#5-practice-question-strategy)
6. [Booking & Logistics](#6-booking--logistics)
7. [Common Failure Modes](#7-common-failure-modes)
8. [Placement Decision](#8-placement-decision)

---

## 1. Exam Facts (verified)

- **Current exam:** C1000-179 — "Fundamentals of Quantum Computing Using Qiskit v2.X Developer." Credential earned: **IBM Certified Quantum Computation using Qiskit v2.X Developer – Associate** (offering code C9008400). **Status: Live/current.**
- **Question count:** **68 questions** (IBM Quantum blog: "It consists of 68 questions administered live with a time limit of 90 minutes").
- **Passing score:** **47 of 68 correct** — i.e., you must exceed **69%** (confirmed by a 2025 passer who scored ~90%).
- **Time limit:** 90 minutes (~79 sec/question).
- **Cost:** **Up to $200 USD**, varies by country; administered by Pearson VUE.
- **$30 assessment:** IBM offers an **optional online assessment exam via Pearson VUE for $30**, written to the same difficulty and length as the real exam. Retakeable as many times as you like ($30 each), though questions repeat in a different order. Search Pearson VUE for "C1000-179" or the exam title. (The predecessor's assessment was coded A1000-112; the v2.X assessment is likely A1000-179 but the A-code is not officially confirmed — search by exam title.)

### Eight Domains / Official Weightings

| # | Domain | Weight |
|---|---|---|
| 1 | Perform quantum operations | **16%** |
| 2 | Visualize quantum circuits, measurements, and states | **11%** |
| 3 | Create quantum circuits | **18%** (largest) |
| 4 | Run quantum circuits | **15%** |
| 5 | Use the Sampler primitive | **12%** |
| 6 | Use the Estimator primitive | **12%** |
| 7 | Retrieve and analyze the results of quantum circuits | **10%** |
| 8 | Operate with OpenQASM | **6%** |

> Note: IBM's marketing/training page summarizes these into 4 high-level sections (Perform 16%, Visualize 11%, Create 18%, Run 15%), but the detailed study guide and the Pearson VUE assessment break them into the 8 domains above. **Study to the 8-domain breakdown**; the four "Run-family" domains 4–7 together are **49%** of the exam.

### Other Logistics
- **Registration URL:** [ibm.com/training/certification/ibm-certified-quantum-computation-using-qiskit-v2x-developer-associate-C9008400](https://www.ibm.com/training/certification/ibm-certified-quantum-computation-using-qiskit-v2x-developer-associate-C9008400) → links to Pearson VUE
- **Retake policy:** No wait after a single first failure. **If you fail twice, wait 30 days (measured from the date of the first attempt) before retaking.** Reschedule free ≥48h ahead; $10 fee 24–48h; cannot change <24h.
- **Voucher/discount paths:** IBM $100 and $30 vouchers sold on the [Pearson VUE eMarketplace](https://emarketplace1.pearsonvue.com/p/IBM100) (can stack multiple; expire 12 months; cannot exceed exam cost); developing/emerging-market vouchers; IBM TechXchange conference free-exam perks (time-bound, event-specific). No active C1000-179-specific exam+retake bundle was confirmed as of June 2026.
- **C1000-112 (v0.2X) retirement:** Retired **September 30, 2025** (IBM Quantum blog: "IBM Training will retire the old Qiskit v0.2X developer certification on 30 September 2025"). **C1000-179 is the sole current Qiskit developer exam.**
- **Validity:** **Never expires** (IBM Quantum blog: "Qiskit developer certifications never expire, and you'll still have your certification even after that exam is fully retired").

---

## 2. Gap Analysis Framework (for an expert engineer who finished Months 1–4)

An expert with Qiskit fluency already knows circuits, gates, linear algebra, and algorithms cold. The exam, however, tests **specific v2.X API surface and IBM-service idioms** — easy points are lost on syntax recall, not concepts. Likely gaps:

### Qiskit 2.x API changes vs. 1.x/0.x
- `qiskit.execute` is **gone**
- `backend.run()` is superseded by **V2 primitives**
- `qiskit.pulse` is **completely removed** in v2.0 (no `inst_map`, no `BackendProperties`, no calibrations)
- The transpiler now favors **`target`/`backend`** inputs over loose `coupling_map`/`basis_gates`; passing both raises a `UserWarning`
- **The default transpiler optimization level is 2** in current Qiskit ("Qiskit defaults to optimization level 2, as a trade-off between compilation time and the expected amount of optimization") — a frequent distractor since older material says 1

### Primitives V2 PUB Structure (heavily tested)

Both Sampler V2 and Estimator V2 take an iterable of **PUBs** (Primitive Unified Blocs). **Memorize the tuple shapes exactly:**

```python
# SamplerV2
sampler.run([(circuit, parameter_values?, shots?)])

# EstimatorV2
estimator.run([(circuit, observables, parameter_values?, precision?)])
```

V2 primitives accept **only ISA circuits** — they do NOT transpile for you. You must run `generate_preset_pass_manager` first. Estimator uses `precision`; Sampler uses `shots`.

### Visualization Method → Use Case

| Method | Use For | Gotcha |
|---|---|---|
| `plot_histogram(counts)` | measurement counts (dict) | — |
| `plot_bloch_multivector(state)` | per-qubit Bloch spheres | **fails for entangled states** (Bloch vectors have zero length) |
| `plot_state_city(state)` | 3D real/imag bars of the density matrix | — |
| `plot_state_qsphere(state)` | amplitude (arrow thickness) + phase (color); reveals entanglement/Hamming structure | — |

### OpenQASM 3
- `qiskit.qasm3.dumps(qc)` → string
- `qiskit.qasm3.dump(qc, file)` → file stream
- `loads`/`load` import (needs `qiskit-qasm3-import`)
- Know that **`qc.qasm()` is the old v0.x method** and appears as a distractor
- OpenQASM 3 supports classical control flow (`if`, `while`, `switch`) and classical scalar types (`int`, `float`, `bit`, `bool`); Runtime only supports the conditional `if` for dynamic circuits

### Result Analysis (V2)
```python
result = job.result()
pub_result = result[0]
counts = result[0].data.meas.get_counts()  # 'meas' is the register name from measure_all()
# With a named ClassicalRegister("alpha", …): result[0].data.alpha
evs = result[0].data.evs  # expectation values
```
The data container is a **`DataBin`**; bit data is a **`BitArray`** (`.get_counts()`, `.get_bitstrings()`, `.get_int_counts()`).

---

## 3. The 2-Week Ramp (~30 hours, day-by-day)

Assumes weekday evenings + weekend blocks. Each day: topic (+domain weight), 1–2 resources, a 15–30 min micro-drill, and a self-check.

### Week 1: Primitives, Domains 1–6 (Foundations & Core APIs)

#### Day 1 — Orientation + Primitives mental model (Run 15% / Sampler 12% / Estimator 12%)
- **Resources:** IBM Quantum docs ["Introduction to primitives"](https://docs.quantum.ibm.com/guides/primitives); ["Get started with primitives"](https://docs.quantum.ibm.com/guides/get-started-with-primitives)
- **Drill:** From memory, write the SamplerV2 and EstimatorV2 PUB tuples and a minimal end-to-end run for each on a fake backend.
- **Self-check:** What does a V2 primitive NOT do that V1/`backend.run` did? (Layout/routing/translation — you must transpile to ISA first.)

#### Day 2 — Sampler V2 deep dive (Sampler 12%)
- **Resources:** ["Migrate to the Qiskit Runtime V2 primitives"](https://quantum.cloud.ibm.com/docs/en/guides/v2-primitives); SamplerV2 API page
- **Drill:** Build a Bell circuit, `measure_all()`, transpile, run `Sampler`, and pull counts via `result[0].data.meas.get_counts()`. Then rename the classical register and re-access by name.
- **Self-check:** Where does `shots` go — in `run()`, per-PUB, or both? (Both; per-PUB overrides.)

#### Day 3 — Estimator V2 + observables (Estimator 12%)
- **Resources:** EstimatorV2 API page; "Get started with primitives" (Estimator section)
- **Drill:** Build `SparsePauliOp.from_list([("IZ",1),("XI",2)])`, transpile circuit, `apply_layout` the observable, run Estimator, read `result[0].data.evs`.
- **Self-check:** If `precision` halves (e.g., 0.03125 → 0.015625), what happens to shots? (Shots increase — finer precision needs more samples.)

#### Day 4 — Create circuits I: parameterized + dynamic (Create 18%)
- **Resources:** Qiskit docs "Parameter"/"ParameterVector"; "Execute dynamic circuits"
- **Drill:** Make a `Parameter("θ")` RY circuit, `assign_parameters`. Then build a dynamic circuit with `with qc.if_test((c0, 1)):`.
- **Self-check:** What's the `if_test` context-manager `else` syntax? (`with circuit.if_test((c0,1)) as else_: … with else_: …`)

#### Day 5 — Create circuits II: transpilation (Create 18%)
- **Resources:** ["Introduction to transpilation"](https://quantum.cloud.ibm.com/docs/en/guides/transpile); "Transpiler stages"; [Qiskit v2.0 migration guide](https://quantum.cloud.ibm.com/docs/migration-guides/qiskit-2.0)
- **Drill:** `generate_preset_pass_manager(backend=backend, optimization_level=1)`, run on a circuit requiring a SWAP, inspect inserted SWAPs and final layout.
- **Self-check:** Name the 6 transpiler stages and what each optimization level (0–3) does.

#### Day 6 — Quantum operations: Pauli, phase, rotation (Perform 16%)
- **Resources:** [Schrodinteq sample-test explanations Parts 1 & 2](https://schrodinteq.github.io/ibmcertsamplev2x01/); `qiskit.quantum_info.Pauli` docs
- **Drill:** Predict and verify `Pauli('IZ').to_matrix()`, `Pauli('XX').to_matrix()`; compute measurement prob after `ry(π/2, 0)`.
- **Self-check:** T gate on |1⟩ adds what phase? (π/4.) S gate on |1⟩? (π/2.)

#### Day 7 — Consolidation + first $30 assessment dry run
- **Drill:** Take the Pearson VUE $30 assessment OR a full practice set; mark every miss by domain.
- **Self-check:** Are you ≥70% overall? Identify your two weakest domains for Week 2 focus.

### Week 2: Domains 7–8 + Polish

#### Day 8 — Visualization (Visualize 11%)
- **Resources:** Qiskit visualization API; "Plotting data in Qiskit"
- **Drill:** For a GHZ state, run all four plotters; observe `plot_bloch_multivector` collapsing for entanglement.
- **Self-check:** Counts dict → which function? Statevector with phase → which? (`plot_histogram`; `plot_state_qsphere`.)

#### Day 9 — Retrieve & analyze results (Retrieve 10%)
- **Resources:** BitArray API; "Migrate to V2 primitives" (result section)
- **Drill:** From a Sampler result, extract `DataBin`, `BitArray`; call `.get_counts()`, `.get_bitstrings()`, `.get_int_counts()`; slice bits.
- **Self-check:** With two classical registers `alpha`/`beta`, how do you get each register's counts? (`result[0].data.alpha.get_counts()`, etc.)

#### Day 10 — Execution modes + error mitigation (Run 15%)
- **Resources:** "Execution modes"; "Configure error mitigation"; "Error mitigation and suppression techniques"
- **Drill:** Write a `Batch` and a `Session` block; set `estimator.options.resilience_level = 2`; toggle `dynamical_decoupling`, `measure_mitigation`, `zne`.
- **Self-check:** Name the 3 execution modes and the resilience-level → technique map (0 none; 1 TREX/M3; 2 +ZNE+twirling; 3 +PEC).

#### Day 11 — OpenQASM 3 (OpenQASM 6%)
- **Resources:** [`qiskit.qasm3` API](https://docs.quantum.ibm.com/api/qiskit/qasm3); "OpenQASM 3 feature table"
- **Drill:** `qasm3.dumps` a Bell circuit; `qasm3.dump` to a file; attempt `loads` round-trip (note the `switch`/`int` import limitation).
- **Self-check:** Which export function returns a string vs. writes a file? (`dumps` vs `dump`.) Which old method is a distractor? (`qc.qasm()`.)

#### Day 12 — Weakest-domain remediation
- **Drill:** Re-drill your two weakest domains from Day 7; re-read the exact docs pages.
- **Self-check:** Can you now answer the missed questions without looking?

#### Day 13 — Second full assessment under timed conditions
- **Drill:** Full 68-question practice in 90 min, no notes. Target ≥85%.
- **Self-check:** Pace ≤79 sec/question? Flag-and-move discipline working?

#### Day 14 — Final review + cheat sheet memorization; book exam
- **Drill:** Recite the [§4 cheat sheet](#4-exam-day-cheat-sheet-one-memorizable-page) from memory; review only flagged items.
- **Self-check:** ≥85% on practice twice → book the real exam.

---

## 4. Exam-Day Cheat Sheet (one memorizable page)

### Primitives V2 PUB Structures (memorize exactly)

```python
SamplerV2.run([ (circuit, params?, shots?) ])
EstimatorV2.run([ (circuit, observables, params?, precision?) ])
```

V2 primitives require **ISA circuits**; transpile first. Sampler → `shots`; Estimator → `precision`.

### Top 20 API Patterns

```python
# 1. Imports
from qiskit_ibm_runtime import SamplerV2 as Sampler, EstimatorV2 as Estimator

# 2-5. Transpile-and-run pipeline
pm = generate_preset_pass_manager(backend=backend, optimization_level=1)
isa = pm.run(qc)
isa_obs = observable.apply_layout(isa.layout)
job = sampler.run([isa])
result = job.result()

# 6-7. Result access
counts = result[0].data.meas.get_counts()
evs = result[0].data.evs

# 8-9. Circuits & parameters
qc.measure_all()                     # → register named 'meas'
θ = Parameter("θ"); qc.assign_parameters({θ: 1.57})

# 10. Dynamic circuits
with qc.if_test((c0, 1)) as else_:
    qc.x(0)
with else_:
    qc.h(0)

# 11. Observables
Pauli("IZ").to_matrix()
op = SparsePauliOp.from_list([("IZ", 1)])

# 12. OpenQASM 3
qasm3.dumps(qc)              # → string
qasm3.dump(qc, f)            # → file

# 13. State inspection
Statevector(qc); DensityMatrix(qc)

# 14-17. Mitigation & options
estimator.options.resilience_level = 2
sampler.options.default_shots = 1024
estimator.options.dynamical_decoupling.enable = True
estimator.options.resilience.zne_mitigation = True

# 18. Execution modes
with Batch(backend=backend) as batch: ...
with Session(...) as session: ...

# 19. Backend selection
service.least_busy(operational=True, simulator=False)

# 20. BitArray data extraction
ba = result[0].data.meas
ba.get_counts(); ba.get_bitstrings(); ba.get_int_counts()
```

### Visualization → Use Case

| Input | Function |
|---|---|
| counts dict | `plot_histogram` |
| single/few qubits, per-qubit | `plot_bloch_multivector` (**breaks on entanglement**) |
| density-matrix bars | `plot_state_city` |
| amplitude + phase + entanglement | `plot_state_qsphere` |

### Transpiler Optimization Levels

| Level | Description |
|---|---|
| 0 | No optimization; just map to backend (trivial layout) |
| 1 | Light: trivial/VF2 layout + adjacent-inverse-gate cancellation |
| 2 | **Default**; VF2 + Sabre layout, commutation cancellation, permutation elision |
| 3 | Heaviest; all of 2 plus more aggressive synthesis (longest compile, not always best) |

### Transpiler Pipeline: 6 Stages
`init` → `layout` → `routing` → `translation` → `optimization` → `scheduling`

### Resilience Levels
*(Estimator only; Sampler has none)*

| Level | Techniques |
|---|---|
| 0 | None |
| 1 | TREX/measurement mitigation (M3 in Sampler context) |
| 2 | + ZNE + gate twirling |
| 3 | + PEC (unbiased, most expensive) |

### Execution Modes
- **Single job** — fire-and-forget
- **Batch** — async, multiple jobs, no order guarantee
- **Session** — dedicated reserved slot, keeps backend warm for iterative/variational algorithms

### Phase Gates on |1⟩
- `T` → π/4
- `S` → π/2
- `Z` → π

### v0.x/v1.x Distractors to Reject

| Looks like | Actually | Reject because |
|---|---|---|
| `qiskit.execute(...)` | gone | removed in v1+ |
| `backend.run(...)` as primary path | superseded | use V2 primitives |
| `qc.qasm()` | old v0.x method | use `qasm3.dumps()` |
| `from qiskit_ibm_runtime import Options` (V1) | V1 only | V2 uses `EstimatorV2.options` etc. |
| `BackendProperties`, `inst_map`, `qiskit.pulse` | removed | pulse fully gone in 2.0 |

---

## 5. Practice Question Strategy

### Legitimate Practice Sources
- **IBM official:** the $30 Pearson VUE assessment (same difficulty/length as the real exam) and the **free Sample Test** (21 questions) linked from the official exam page
- **[Schrodinteq's blog](https://schrodinteq.github.io/ibm-cert-quantum-exam-v2x/)** (a verified 2025 passer who "scored around 90% and was able to pass"): detailed worked explanations of all 21 official sample questions (Parts 1 & 2)
- **[Udemy "IBM Certified Quantum Computation Qiskit v2.x Practice Exams"](https://www.udemy.com/course/ibm-certified-quantum-computation-qiskit-v2x-practice-exams/)** (230+ questions with explanations, by an author who passed)
- **[ppalme WordPress](https://ppalme.wordpress.com/2025/11/06/qiskit-developer-certification-2-0-a-comprehensive-review-of-core-competencies-and-learning-resources/)** review + practice questions
- **Ark Rana's Medium practice set**

### Avoid
- ❌ Braindump sites (dumpscollege, certsexpert, actualpdf, examcollection) — stale, low quality, and against IBM policy

### Runs & Thresholds Before Booking
Take the assessment/practice at least **twice full-length under timed conditions**. Book the real exam only after scoring **≥85%** on two consecutive runs.

> Schrodinteq's explicit benchmark: *"Aim to repeatedly practice the practice exams until you can answer at least 90% correctly. Achieving this level of accuracy is likely to significantly improve your score on the actual exam."*

### Two-Pass Strategy
1. **First pass** — answer everything you know in <60 sec each, flag anything requiring calculation or doubt, never get stuck
2. **Second pass** — return to flagged items with banked time (~20+ min). Code-reading questions reward a careful second look

### Time Management
- 90 min ÷ 68 = **~79 sec/question average**
- Aim ~45–60 sec on recall questions to bank time for matrix/probability calculations

---

## 6. Booking & Logistics

### Register
Via the [IBM training page (C9008400)](https://www.ibm.com/training/certification/ibm-certified-quantum-computation-using-qiskit-v2x-developer-associate-C9008400) → Pearson VUE. Create/sign in to a Pearson VUE account (use your IBM Candidate Testing ID if you have one). Select C1000-179, choose online (OnVUE) or a test center, pay (apply any vouchers).

### Online (OnVUE) vs. Test Center

| Aspect | OnVUE (online) | Test center |
|---|---|---|
| **Location** | From home | Travel required |
| **Scratch paper** | ❌ **Not allowed** | ✅ **Erasable whiteboard provided** |
| **Scheduling** | Flexible | Fixed availability |
| **Environment** | Strict (private room, 360° scan, webcam, AI + human proctor) | Controlled, on-site help |
| **Check-in** | Begins 30 min early | Standard |
| **System test** | Required pre-exam | N/A |

> **Recommendation for this learner:** choose a **test center**, specifically because the whiteboard helps with Pauli-matrix and measurement-probability questions (Domains 1 & 6 = 28% of the exam).

### ID Requirements
Valid, unexpired government-issued photo ID matching your registration name exactly (see the Pearson VUE ID Policy). Certain ID types and OnVUE-restricted countries are excluded.

### Allowed/Not Allowed
- ❌ No calculator
- ❌ No notes
- ❌ No phone/watch
- ❌ OnVUE: no scratch paper
- ✅ Test center: whiteboard provided
- ❌ No personal belongings in the room

### Score & Badge
- Pass/fail shown immediately on completion
- Printed score report at a test center
- Results reflect in IBM My Learning within ~2 days
- **Digital badge via Credly emailed within ~1 day** of passing (per a 2025 passer: *"you will receive an IBM Digital Badge via email within about one day"*); claim it through the Credly email

---

## 7. Common Failure Modes

1. **Studying v0.x/v1.x material.** The single biggest trap: the exam is built on V2 primitives and the cloud Runtime paradigm. Old tutorials teaching `execute()` / `backend.run()` / Aqua / Ignis cause systematic wrong answers. (Documented in the ppalme review and Quantum Computing Stack Exchange threads.)
2. **Fuzzy on the PUB tuple structure.** Sampler vs. Estimator PUB shapes and the shots-vs-precision distinction are heavily tested; confusion here bleeds across Domains 4–6 (39% of the exam).
3. **Not transpiling to ISA before running primitives.** Questions test the awareness that V2 primitives don't transpile — forgetting `generate_preset_pass_manager` is a common conceptual miss.
4. **Visualization mix-ups.** Feeding counts to a statevector plotter (or vice versa), and not knowing `plot_bloch_multivector` fails on entangled states.
5. **Treating it as a physics exam.** Per community reports, the exam rewards **exact Qiskit method-name recall**, not deep theory. Experts who skip API drilling underperform relative to expectation. Schrodinteq's core advice: read the specific Qiskit docs pages for each domain until method names are intuitive, then drill the sample/practice tests to ≥90%.

> *Sources for pitfalls: Schrodinteq passer blog, ppalme certification review, Reddit r/QuantumComputing experience threads, Qiskit community discussions.*

---

## 8. Placement Decision

> **Recommendation: Insert as a dedicated 2-week ramp at Weeks 16–17, immediately after Month 4 (compilation/QEC/PQC) and before the Month-5 capstones — earning the cert before capstones begin.**

### Rationale for this expert learner

- **The learner already has Qiskit fluency by then**, so a focused, API-surface-and-idiom ramp (not foundational re-learning) is exactly the right scope — matching the "Physicist/Quantum Scientist" persona path (a 4–8-week recommendation, compressible to 2 weeks for an expert who has been coding Qiskit for four months).
- **Placing it post-Month-4 leverages just-learned transpilation/compilation knowledge.** Domain 3 "Create circuits" (18%) and the V2 ISA-circuit requirement map directly onto Month-4 compilation content while it is fresh, turning recent learning into exam points.
- **The cert acts as a forcing function** to consolidate primitives, Runtime, execution modes, and result-analysis fundamentals into reflexive fluency *before* the capstones — where the learner will lean on these exact APIs heavily — reducing capstone friction.
- **Prefer the new Weeks 16–17 insertion over restructuring Weeks 15–16 into cert prep**, because Weeks 15–16 likely carry Month-4 technical content that should not be displaced. A clean 2-week insert preserves curriculum integrity and creates a natural credential checkpoint at the Month-4 / Month-5 boundary. **Fallback:** if the calendar is fixed and cannot extend, convert Weeks 15–16 to cert prep — but only if Month-4 deliverables are already complete.
- **Credential-timing bonus:** the cert never expires, so earning it at the 4-month mark locks in the credential with zero downside and signals capstone-readiness.

### Benchmarks That Would Change This Recommendation

| Trigger | Adjustment |
|---|---|
| Day-1 diagnostic ≥85% on a full practice exam | Compress ramp to ~1 week and book immediately — over-prepared |
| Day-7 assessment <60% | Extend remediation by one week (push capstones a week) — don't sit underprepared |
| Month-4 deliverables slip | Do NOT compress them. Keep the cert as the clean Weeks 16–17 insert; let it follow completed Month-4 work |

---

*Return to the [main curriculum](00-curriculum.md) after passing the exam to begin Month 5 capstones.*
