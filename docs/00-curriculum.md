# A 6-Month Quantum Software Engineering Curriculum

**QML + Quantum-Safe Security Tilt**

> *A graduate-level, self-paced syllabus. 24 weeks + Week 0. Target: 10–20 hrs/week (planned at ~15). Primary stack: Python 3.11+, Qiskit 2.x, PennyLane (QML), liboqs/oqs-provider + OpenSSL 3.5 (PQC). Outcome: a commercially capable quantum software engineer who can build/transpile/run hybrid quantum programs, design QML pipelines, and lead a post-quantum cryptography (PQC) migration assessment. Certification target: IBM C1000-179.*

---

## Table of Contents

- [TL;DR](#tldr)
- [Key Findings — How to Use This Syllabus](#key-findings--how-to-use-this-syllabus)
- [Week 0 — Prerequisites & Lab Setup](#week-0--prerequisites-diagnostic--lab-environment)
- [Month 1 — Foundations (Weeks 1–4)](#month-1--foundations-weeks-14)
- [Month 2 — Core Algorithms (Weeks 5–8)](#month-2--core-quantum-algorithms-weeks-58)
- [Month 3 — NISQ & QML (Weeks 9–12)](#month-3--nisq-algorithms--qml-weeks-912)
- [Month 4 — PQC & Compilation (Weeks 13–16)](#month-4--quantum-safe-cryptography--compilationhardware-weeks-1316)
- [Month 5 — Capstones (Weeks 17–20)](#month-5--capstone-projects-weeks-1720)
- [Month 6 — Integration & Cert (Weeks 21–24)](#month-6--integration-advanced-topics-cert-prep--final-assessment-weeks-2124)
- [Appendix A — Weekly Quiz Answers](#appendix-a--weekly-quiz-answer-key-worked)
- [Appendix B — Final Comprehensive Exam](#appendix-b--final-comprehensive-exam-50-questions-with-answers)
- [Appendix C — Reading List](#appendix-c--consolidated-reading-list)
- [Appendix D — Course/MOOC List](#appendix-d--consolidated-course--mooc-list-with-urls)

---

## TL;DR

- **This is a 25-week build-while-you-learn syllabus** (Week 0 setup + 24 graded weeks) that takes an expert engineer from qubit math to three portfolio-grade capstones (QAOA portfolio optimizer, quantum-kernel fraud detector, PQC migration tool) and the IBM C1000-179 certification — every week ships a GitHub deliverable with explicit acceptance criteria, a 5–10 question quiz (answers in the appendix), and ~15 logged hours.
- **The spine is four free, authoritative sources** — IBM Quantum Learning's *Understanding quantum information and computation* series (John Watrous), the PennyLane Codebook, Preskill's Ph219 notes, and Nielsen & Chuang — cross-referenced to specific chapters/sections each week, plus primary papers (Shor, Grover, Farhi QAOA [`arXiv:1411.4028`](https://arxiv.org/abs/1411.4028), Peruzzo VQE, McClean barren plateaus [`arXiv:1803.11173`](https://arxiv.org/abs/1803.11173), Havlíček quantum kernels [`arXiv:1804.11326`](https://arxiv.org/abs/1804.11326)) and the finalized NIST standards FIPS 203/204/205.
- **The security tilt is concrete and current**: you will build [liboqs 0.14.x + oqs-provider 0.10.x](https://openquantumsafe.org/) against OpenSSL 3.5, run hybrid TLS handshakes (`X25519MLKEM768`), and generate a [CycloneDX CBOM](https://cyclonedx.org/capabilities/cbom/) with the [PQCA SonarQube plugin](https://github.com/PQCA/sonar-cryptography) — mapped to NIST IR 8547's deprecate-2030 / disallow-2035 timeline and CNSA 2.0's ML-KEM-1024 + ML-DSA-87 mandate.

---

## Key Findings — How to Use This Syllabus

1. **Cadence.** Each week is a self-contained module with eight fixed parts: (1) Learning objectives, (2) Lessons with hours, (3) Required readings, (4) Video lectures, (5) Hands-on labs, (6) Coding exercises, (7) Quiz, (8) Deliverable + time budget. Quizzes are answered in [Appendix A](#appendix-a--weekly-quiz-answer-key-worked); the final exam is **Week 24** with answers in [Appendix B](#appendix-b--final-comprehensive-exam-50-questions-with-answers).
2. **Repo-first.** Everything commits to one mono-repo, `quantum-portfolio/` (template in Week 0). Acceptance criteria are written so you can self-grade: a deliverable "passes" only if its stated numeric/behavioral checks hold (e.g., "CHSH S > 2.0", "Grover success > 0.90 in 100 shots").
3. **Free tier is sufficient.** Per IBM Quantum's Open Plan you get **up to 10 minutes of QPU runtime per rolling 28-day window for free**, and (per IBM's "Doubling down on open-access quantum computing" update, effective 16 March 2026) active users who log 20 minutes in any 12-month period can opt into a **one-time 180-minute/12-month promotion**; the Heron r2 device **`ibm_kingston` (156 qubits, ~340k CLOPS, median two-qubit error 2.03×10⁻³)** is reachable from the Open Plan. AWS Braket's **AWS Free Tier includes one hour of on-demand simulator time per month**, and new AWS customers can earn **up to $200 in credits ($100 at sign-up + $100 for completing activities)** — note Braket **QPU** time is *not* free (per-shot/per-task fees apply). Budget real-QPU jobs deliberately; do 90% of work on simulators (Aer, `lightning.qubit`).
4. **Calibrate, don't grind.** For an expert with a PhD CS + finance/cybersecurity/data-science background, Week 0's diagnostic tells you which Month-1 lessons to compress. If you ace the diagnostic, treat weeks 1–2 as a 6-hour skim + labs and reinvest hours into Month 3 (QML) and Month 4 (PQC), which are the genuinely new material.

---

## WEEK 0 — Prerequisites, Diagnostic & Lab Environment

*Do before Week 1; budget 8–10 hrs, not counted in the 24.*

### Objectives
By the end you will be able to:
- (a) confirm your math/Python readiness via a timed diagnostic
- (b) stand up a reproducible Qiskit 2.x + PennyLane environment
- (c) authenticate to IBM Quantum Platform and AWS Braket
- (d) initialize the portfolio mono-repo

### Diagnostic Quiz
60 min, closed-book; answers in [Appendix A-0](#a-0-diagnostic). Score yourself; <80% on any block ⇒ do the targeted refresher in Week 1.

- **Linear algebra (8 Q):** eigenvalues/eigenvectors of Pauli matrices; is a given 2×2 matrix unitary/Hermitian; compute a tensor product of two 2-vectors; spectral decomposition; trace and trace-cyclicity; outer product `|0⟩⟨0|`; rank of a projector; what does a unitary preserve.
- **Complex numbers (4 Q):** modulus/argument of `1+i`; `e^{iπ}`; complex conjugate of a bra; global vs relative phase.
- **Probability (4 Q):** expectation of a ±1 observable; Born-rule probability from amplitudes; marginal vs conditional; variance of a Bernoulli.
- **Python/Numpy (4 Q):** vectorize a kron product; predict `np.kron` output shape; difference between `@` and `*`; complex dtype gotcha.

### Lab Environment Setup (the Week-0 deliverable)

Install via `uv` or `conda`. Create `environment.yml` pinning:

```yaml
name: quantum-portfolio
channels: [conda-forge]
dependencies:
  - python=3.11
  - pip
  - pip:
    - "qiskit~=2.0"
    - qiskit-ibm-runtime
    - qiskit-aer
    - pennylane
    - pennylane-lightning
    - scikit-learn
    - matplotlib
    - numpy
    - pytest
    - jupyterlab
```

Add a separate `pqc/` dir with build scripts (compilers: `cmake`, `ninja`, `gcc`, `libssl-dev`).

**VS Code:** install Python + Jupyter extensions; select the env kernel; verify `import qiskit; print(qiskit.__version__)` ≥ 2.0.

**IBM Quantum Platform:** create a free account at [`quantum.cloud.ibm.com`](https://quantum.cloud.ibm.com), save your API token via `QiskitRuntimeService.save_account(...)`, and confirm `service.backends()` lists QPUs (Open Plan).

**AWS Braket:** create account, enable Braket, confirm the local `LocalSimulator()` runs (defer cloud SV1 until needed).

### Repo Template `quantum-portfolio/`

```
quantum-portfolio/
├── README.md              # learning log + weekly checkboxes
├── environment.yml
├── 00-foundations/
├── 01-gates/
├── 02-entanglement/
├── 03-density-noclone/
├── grover-4qubit/
├── algorithms/
├── qft-qpe/
├── nisq-vqe/
├── qaoa/
├── qml-kernels/
├── qml-vqc/
├── pqc-liboqs/
├── pqc-cbom/
├── transpilation/
├── qec/
├── capstone-portfolio/
├── capstone-fraud/
├── capstone-pqc-tool/
├── cert-prep/
├── quizzes/
├── final-exam/
└── tests/                 # pytest acceptance checks
```

### Acceptance Criteria
- Repo pushed to GitHub
- CI-free `pytest tests/test_env.py` prints all package versions
- `service.backends()` and `LocalSimulator()` both succeed
- Diagnostic score recorded in `README.md`

---

## MONTH 1 — FOUNDATIONS (Weeks 1–4)

### WEEK 1 — Math refresh, qubits, the Bloch sphere, Dirac notation

**Learning objectives.** By end of week you will be able to:
1. write any single-qubit pure state in Dirac notation and as a Bloch vector
2. verify unitarity/Hermiticity of 2×2 matrices by hand and in code
3. compute Born-rule measurement probabilities
4. map between (θ, φ) and amplitudes
5. implement state normalization and inner products in Python

**Lessons (~9 hrs study).**
- (a) Vector spaces, inner products, bra-ket [2h]
- (b) Pauli matrices, eigen-decomposition, unitary/Hermitian [2h]
- (c) Single-qubit states + Bloch sphere [2h]
- (d) Born rule & projective measurement [2h]
- (e) global vs relative phase [1h]

**Required readings.**
- Nielsen & Chuang (N&C) §2.1–2.1.4 + §2.2.1–2.2.3
- Preskill Ph219 Ch.2 §2.1–2.2 (axioms, the qubit, Bloch sphere)
- [IBM Quantum Learning, *Basics of quantum information* → "Single systems"](https://learning.quantum.ibm.com/course/basics-of-quantum-information) (entire lesson)
- [PennyLane Codebook "Foundations of Quantum Computing → All About Qubits"](https://pennylane.ai/codebook/learning-paths/foundations-of-quantum-computing) (read intro)

**Video.** Vazirani BerkeleyX CS191x Parts 1–2 (qubits, superposition, measurement); IBM/Watrous *Basics of quantum information* "Single systems" video.

**Hands-on lab (`/00-foundations`).** In a notebook, implement `normalize(alpha,beta)`, `inner_product(psi,phi)`, and `bloch_vector(psi)`. Plot |0⟩, |1⟩, |+⟩, |−⟩, |i⟩ on a Bloch sphere using `qiskit.visualization.plot_bloch_vector`.
- **Expected output:** |+⟩ at (1,0,0); |i⟩ at (0,1,0).

**Coding exercise.** Complete PennyLane Codebook codercises **I.1.1 (normalize), I.1.2 (inner product), I.1.3 (sample measurements)**; commit solutions with one-line explanations.

**Quiz Q1** — see [Appendix A-1](#a-1-week-1). 7 questions incl. "Is `H=(1/√2)[[1,1],[1,-1]]` unitary? Hermitian? Prove both"; "Given `|ψ⟩=(√3/2)|0⟩+(1/2)|1⟩`, `P(1)=?`"; predict Bloch coords of `e^{iπ/4}|+⟩`.

**Deliverable.** `00-foundations/foundations.ipynb` with the three functions, Bloch plots, codercises, and a 150-word note on why global phase is unobservable.
- **Acceptance:** `inner_product(|0>,|1>)==0`; `bloch_vector(|+>)≈(1,0,0)` within 1e-9.

**Time budget.** Study 9 / lab 3 / coding 2 / quiz+writeup 1 = **15**.

---

### WEEK 2 — Single-qubit gates, circuits, Qiskit basics, measurement

**Objectives.**
1. Apply X/Y/Z/H/S/T and Rx/Ry/Rz and predict outputs
2. build/draw/measure circuits in Qiskit 2.x
3. explain the T gate's π/4 phase and S's π/2 phase
4. run on Aer with shots and read counts
5. use `Statevector`/`Operator` from `qiskit.quantum_info`

**Lessons (~8 hrs).**
- Pauli & Clifford gates [2h]
- rotation gates & universality intuition [2h]
- Qiskit `QuantumCircuit`, registers, `measure_all` [2h]
- AerSimulator + SamplerV2 basics [2h]

**Readings.**
- N&C §4.2 (single-qubit ops)
- IBM *Basics of quantum information* → "Quantum circuits" lesson
- PennyLane Codebook "Single-Qubit Gates" (X, H, rotations, global phase) topics

**Video.** Vazirani CS191x Part 3 (gates); IBM/Watrous "Quantum circuits."

**Lab (`/01-gates`).** Build a circuit that prepares |+⟩, measures 1000 shots; confirm ~50/50. Then `ry(π/2,0)` from |0⟩ and predict/verify `P(1)`. Reproduce the C1000-179 sample fact that **T applied to |1⟩ adds a π/4 phase** by comparing `Operator(qc)` to analytic matrices.

**Coding exercise.** Implement `apply_gate_sequence(gates)` returning the final `Statevector`; assert `HXH = Z` (up to global phase) via `Operator`.

**Quiz Q2** — see [Appendix A-2](#a-2-week-2). 8 Q incl. "Predict counts for `qc.h(0); qc.measure_all()`"; "T|1⟩ global phase = ?" (ans: π/4); "identify the bug: a circuit that measures before the gate."

**Deliverable.** `01-gates/gates.ipynb`: gate cheat-sheet table (matrix + Bloch action), the |+⟩ experiment, `HXH=Z` proof.
- **Acceptance:** counts within ±5% of 50/50; `Operator(HXH)≈Z` to 1e-9 phase-adjusted.

**Time budget.** Study 8 / lab 4 / coding 2 / quiz 1.

---

### WEEK 3 — Multi-qubit systems, entanglement, Bell states, CHSH

**Objectives.**
1. Build all four Bell states and verify with `Statevector`
2. explain tensor-product structure and why entangled states aren't separable
3. implement and run the CHSH game and **measure S > 2.0** (violating the classical bound)
4. implement teleportation
5. reason about no-signaling

**Lessons (~8 hrs).**
- Tensor products & multi-qubit states [2h]
- CNOT, entanglement, Bell basis [2h]
- CHSH/Bell inequality theory [2h]
- teleportation & superdense coding [2h]

**Readings.**
- N&C §1.3.6–1.3.7 (Bell), §2.3 (EPR/Bell)
- IBM *Basics of quantum information* → "Entanglement in action" (teleportation, superdense coding, CHSH)
- Preskill Ch.2 §2.4 (Schmidt decomposition, entanglement)

**Video.** Vazirani CS191x (entanglement, EPR); IBM QGSS community **CHSH game lab** notebook (qiskit-community).

**Lab (`/02-entanglement`).** Implement a Bell-state generator (H + CNOT). Then implement the **CHSH experiment**: choose measurement angles, estimate the four correlators E(a,b), compute `S = E(a,b)−E(a,b′)+E(a′,b)+E(a′,b′)`; plot the four correlators. Run on Aer (expect S≈2.8) and optionally on `ibm_kingston` (Open Plan).
- **Expected:** simulator S > 2.0 (ideally ≈2√2≈2.83).

**Coding exercise.** Implement quantum teleportation; verify the teleported state's Bloch vector matches the input within tolerance over 5 random inputs.

**Quiz Q3** — see [Appendix A-3](#a-3-week-3). 7 Q incl. "Is (|00⟩+|01⟩)/√2 entangled? Prove via factorization"; "classical CHSH bound = ?" (2); derive S for ideal angles.

**Deliverable.** `02-entanglement/chsh.ipynb` + `teleport.ipynb`.
- **Acceptance:** Bell state fidelity ≥0.99 (sim); CHSH S>2.0 with the four correlators plotted; teleport fidelity ≥0.95 across 5 trials.

**Time budget.** Study 8 / lab 4 / coding 2 / quiz 1.

---

### WEEK 4 — Density matrices, mixed states, no-cloning, partial trace

**Objectives.**
1. Represent pure & mixed states as density matrices
2. compute purity Tr(ρ²) and distinguish pure/mixed
3. compute reduced states via partial trace and connect to entanglement
4. state & prove the no-cloning theorem
5. use `DensityMatrix`/`partial_trace` in `qiskit.quantum_info`

**Lessons (~8 hrs).**
- Density operator, ensembles [2h]
- partial trace & reduced density matrices [2h]
- Bloch ball for mixed states, purity [2h]
- no-cloning theorem proof [2h]

**Readings.**
- N&C §2.4 (density operator), §12.1.1 (no-cloning is §1.3.5/Box; also Preskill)
- Preskill Ch.2 §2.3 (density operator), §2.5 (ensemble ambiguity)
- IBM *General formulation of quantum information* → "Density matrices" lesson

**Video.** Preskill Ph219 2020 Lecture 2 (Density operators), Lecture 3 (Convexity, HJW).

**Lab (`/03-density-noclone`).** For the Bell state, compute the 2-qubit ρ and the single-qubit reduced ρ via `partial_trace`; show the reduced state is maximally mixed (ρ=I/2, purity 0.5). Build a mixed state from an ensemble and verify Tr(ρ²)<1.

**Coding exercise.** Write a function that, given ρ, returns `(is_pure: bool, purity: float, bloch: vec)`. Test on |+⟩, I/2, and a 70/30 mixture.

**Quiz Q4** — see [Appendix A-4](#a-4-week-4). 8 Q incl. "Tr(ρ²) for I/2 = ?" (0.5); "prove no-cloning from linearity"; "reduced state of a Bell pair = ?".

**Deliverable.** `03-density-noclone/density.ipynb` + a 250-word markdown proof of no-cloning.
- **Acceptance:** reduced Bell state ≈ I/2 (1e-9); purity classifier correct on all 3 tests.

**Time budget.** Study 8 / lab 4 / coding 2 / quiz 1.

> **Month-1 checkpoint:** push a `README` summary; you should now hold the full single/multi-qubit + density-matrix toolkit.

---

## MONTH 2 — CORE QUANTUM ALGORITHMS (Weeks 5–8)

### WEEK 5 — Query model: Deutsch–Jozsa & Bernstein–Vazirani

**Objectives.**
1. Explain the oracle/query model and phase kickback
2. implement Deutsch–Jozsa and prove the 1-query separation
3. implement Bernstein–Vazirani and recover the hidden string in one query
4. build oracles in Qiskit
5. relate to classical query lower bounds

**Lessons (~8 hrs).**
- Oracles & phase kickback [2h]
- Deutsch & Deutsch–Jozsa [2h]
- Bernstein–Vazirani [2h]
- building reversible oracles [2h]

**Readings.**
- N&C §1.4.3–1.4.4
- IBM *Fundamentals of quantum algorithms* → "Quantum query algorithms" lesson
- Preskill Ch.6 (black-box model, DJ, Simon — 2020 Lecture 13)

**Video.** Vazirani CS191x Part 8 (hidden-string/Fourier sampling); Preskill 2020 Lecture 13.

**Lab (`/algorithms`).** Implement DJ for a 3-bit constant and a 3-bit balanced oracle; show deterministic discrimination in one query. Implement BV for hidden string `s=1011`; recover it in one shot.

**Coding exercise.** Parameterize the BV oracle by `s`; loop over 8 random strings and assert exact recovery each time.

**Quiz Q5** — see [Appendix A-5](#a-5-week-5). 7 Q incl. "phase kickback: what state must the target ancilla be in?" (|−⟩); "classical queries to solve DJ worst case?" (2^{n-1}+1); predict BV output for given oracle.

**Deliverable.** `algorithms/dj_bv.ipynb`.
- **Acceptance:** DJ correct on both oracle types; BV recovers all 8 strings exactly.

**Time budget.** Study 8 / lab 4 / coding 2 / quiz 1.

---

### WEEK 6 — Simon's algorithm, QFT

**Objectives.**
1. Implement Simon's algorithm and recover the hidden period via linear post-processing
2. explain the exponential speedup intuition
3. implement the Quantum Fourier Transform and verify against the classical DFT matrix
4. analyze QFT gate count O(n²)
5. connect Simon → period finding → Shor

**Lessons (~9 hrs).**
- Simon's problem & sampling [3h]
- classical linear-algebra post-processing (GF(2)) [2h]
- QFT definition, circuit, inverse [3h]
- QFT vs DFT [1h]

**Readings.**
- N&C §5.1 (QFT), §5.4.3 (Simon historically in §6/Box)
- Preskill Ch.6 (period finding — 2020 Lecture 14)
- IBM *Fundamentals of quantum algorithms* → "Phase estimation and factoring" (QFT portion)

**Video.** Preskill 2020 Lecture 14 (Period finding); IBM/Watrous QFT segment.

**Lab (`/algorithms`).** Implement Simon for `s=110`; collect n−1 independent bitstrings, solve the GF(2) system to recover `s`. Implement QFT(3) and compare `Operator(qft)` to the analytic DFT matrix (1e-9).

**Coding exercise.** Write `qft(n)` and `iqft(n)`; assert `iqft∘qft == I` on 4 qubits.

**Quiz Q6** — see [Appendix A-6](#a-6-week-6). 7 Q incl. "why does Simon need ~n−1 samples?"; "QFT gate complexity?" (O(n²)); "is QFT its own inverse?" (no).

**Deliverable.** `algorithms/simon_qft.ipynb`.
- **Acceptance:** Simon recovers `s=110`; QFT matches DFT to 1e-9; `iqft∘qft=I`.

**Time budget.** Study 9 / lab 3 / coding 2 / quiz 1.

---

### WEEK 7 — Quantum Phase Estimation, Shor's algorithm

**Objectives.**
1. Implement QPE and estimate eigenphases to k bits
2. analyze precision vs ancilla count
3. walk through Shor's order-finding and the classical reduction from factoring
4. run Shor for N=15 (and 21) end-to-end
5. articulate the **RSA threat model**

**Lessons (~10 hrs).**
- QPE circuit & precision [3h]
- order finding via QPE [2h]
- continued fractions post-processing [2h]
- Shor end-to-end & complexity [3h]

**Readings.**
- N&C §5.2 (phase estimation), §5.3 (order-finding & factoring)
- **Shor**, "Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer," [`arXiv:quant-ph/9508027`](https://arxiv.org/abs/quant-ph/9508027) (skim §1–§5; the algorithm runs in time polynomial in log N, giving a super-polynomial speedup over the best known classical factoring)
- Preskill 2020 Lecture 15 (Factoring, public-key crypto, phase estimation)
- [PennyLane Codebook "Foundations of Quantum Algorithms"](https://pennylane.ai/codebook/learning-paths/introduction-to-quantum-algorithms/) (Shor path: modular arithmetic → period finding → full Shor → breaking encryption)

**Video.** Preskill 2020 Lecture 15; IBM/Watrous "Phase estimation and factoring."

**Lab (`/qft-qpe`).** QPE on a known phase gate (e.g., T → phase 1/8); recover 0.125 with 4 ancillas. Then run Qiskit's Shor pathway / PennyLane Shor for N=15; recover factors 3,5.

**Coding exercise.** Implement continued-fraction recovery of r from a measured phase; test on synthetic phases.

**Quiz Q7** — see [Appendix A-7](#a-7-week-7). 7 Q incl. "ancillas needed for 3-bit phase precision?"; "Shor reduces factoring to which subroutine?" (order finding); "why is RSA vulnerable but AES only weakened?"

**Deliverable.** `qft-qpe/qpe_shor.ipynb` + a 1-page "RSA threat model" note.
- **Acceptance:** QPE recovers 0.125 (±1 LSB); Shor returns {3,5} for N=15.

**Time budget.** Study 10 / lab 3 / coding 1.5 / quiz 0.5.

---

### WEEK 8 — Grover, amplitude amplification & estimation, HHL literacy

**Objectives.**
1. Implement Grover for a 4-qubit oracle and exceed 90% success
2. derive the optimal iteration count `⌊(π/4)√N⌋`
3. explain amplitude amplification as the generalization
4. describe amplitude estimation and its quadratic speedup for Monte-Carlo
5. explain HHL's promise and its caveats (state prep, condition number, readout)

**Lessons (~9 hrs).**
- Grover operator (oracle + diffuser) [3h]
- iteration count & geometry [2h]
- amplitude amplification/estimation [2h]
- HHL overview & caveats [2h]

**Readings.**
- N&C §6.1–6.3 (quantum search)
- **Grover**, "A fast quantum mechanical algorithm for database search," [`arXiv:quant-ph/9605043`](https://arxiv.org/abs/quant-ph/9605043) (the search succeeds in O(√N) queries — a quadratic speedup over the classical O(N))
- IBM *Fundamentals of quantum algorithms* → "Grover's algorithm" lesson
- HHL: skim Harrow–Hassidim–Lloyd abstract + Aaronson "Read the fine print"

**Video.** Vazirani CS191x (Grover); IBM/Watrous "Grover's algorithm."

**Lab (`/grover-4qubit`).** Implement Grover's algorithm for a 4-qubit oracle marking `|1011⟩`; use `⌊(π/4)√16⌋=3` iterations; run 100 shots on Aer.
- **Expected output:** `P(|1011⟩) > 0.90`; plot the histogram and the success probability vs iteration count (showing over-rotation past the optimum).

**Coding exercise.** Generalize to a parameterized marked state; verify success>0.9 for 3 different targets; submit to `/grover-4qubit`.

**Quiz Q8** — see [Appendix A-8](#a-8-week-8). 8 Q incl. "optimal Grover iterations for N=16?" (3); "what happens at 5 iterations?" (success drops — over-rotation); "Grover speedup type?" (quadratic); "name two HHL caveats."

**Deliverable.** `/grover-4qubit/grover.ipynb` with histogram + iteration-sweep plot.
- **Acceptance:** P(target)>0.90 in 100 shots for all 3 targets; sweep plot shows the √N optimum.

**Time budget.** Study 9 / lab 4 / coding 1.5 / quiz 0.5.

> **Month-2 checkpoint:** you can now implement the canonical algorithm zoo from scratch.

---

## MONTH 3 — NISQ ALGORITHMS & QML (Weeks 9–12)

### WEEK 9 — Variational circuits, VQE

**Objectives.**
1. Explain the variational principle and the hybrid quantum-classical loop
2. build parameterized ansätze (`TwoLocal`, hardware-efficient)
3. implement VQE for H₂ (or a small Ising Hamiltonian) and converge near the ground-state energy
4. use Qiskit `EstimatorV2`
5. compare COBYLA vs SPSA optimizers

**Lessons (~9 hrs).**
- Variational principle & expectation values [2h]
- ansatz design [2h]
- classical optimizers [2h]
- VQE pipeline with Estimator primitive [3h]

**Readings.**
- **Peruzzo et al.**, "A variational eigenvalue solver on a photonic quantum processor," [*Nature Communications* 5:4213 (2014)](https://www.nature.com/articles/ncomms5213) (the original VQE)
- **Preskill**, "Quantum Computing in the NISQ era and beyond," [`arXiv:1801.00862`](https://arxiv.org/abs/1801.00862) (read fully — the framing document for everything in Month 3)
- Tilly et al. "The Variational Quantum Eigensolver: a review" (skim)
- IBM tutorial "Variational quantum eigensolver"

**Video.** QGSS 2024/2025 VQE lecture (qiskit-community lecture-notes repo); PennyLane "VQE" demo.

**Lab (`/nisq-vqe`).** Implement VQE for H₂ at bond length 0.735 Å using a 2-qubit reduced Hamiltonian; converge to within chemical accuracy (~1.6 mHa) of the exact diagonalization value. Plot energy vs iteration for COBYLA and SPSA.

**Coding exercise.** Swap the ansatz depth (reps=1,2,3) and tabulate final energy & iterations; comment on expressibility vs trainability.

**Quiz Q9** — see [Appendix A-9](#a-9-week-9). 7 Q incl. "what does the variational principle guarantee?" (E(θ)≥E₀); "why is Estimator (not Sampler) used for VQE?"; "name a gradient-free optimizer."

**Deliverable.** `nisq-vqe/vqe_h2.ipynb`.
- **Acceptance:** final energy within 1.6 mHa of exact; both optimizers' convergence plotted.

**Time budget.** Study 9 / lab 4 / coding 1.5 / quiz 0.5.

---

### WEEK 10 — QAOA & combinatorial optimization

**Objectives.**
1. Map MaxCut/QUBO to an Ising Hamiltonian
2. implement QAOA at depth p and tune (γ,β)
3. decode bitstrings to solutions
4. benchmark vs brute force
5. explain the p→∞ adiabatic connection

**Lessons (~9 hrs).**
- QUBO↔Ising mapping [2h]
- QAOA cost/mixer unitaries [2h]
- parameter optimization & landscapes [2h]
- decoding & approximation ratio [3h]

**Readings.**
- **Farhi, Goldstone & Gutmann**, "A Quantum Approximate Optimization Algorithm," [`arXiv:1411.4028`](https://arxiv.org/abs/1411.4028) (14 Nov 2014) — note the headline result: *"For p = 1, on 3-regular graphs the quantum algorithm always finds a cut that is at least 0.6924 times the size of the optimal cut."*
- IBM tutorial "Quantum approximate optimization algorithm"
- Qiskit Optimization `QuadraticProgram`/`QuadraticProgramToQubo` docs

**Video.** QGSS QAOA/optimization lecture; PennyLane QAOA demo.

**Lab (`/qaoa`).** Solve MaxCut on a 5-node graph with QAOA p=1,2,3 (AerSimulator + SamplerV2); report approximation ratio vs the brute-force optimum and vs the 0.6924 p=1 bound on a 3-regular instance.

**Coding exercise.** Implement the QUBO→`SparsePauliOp` mapping by hand (linear Z + quadratic ZZ terms + offset); assert it matches `QuadraticProgramToQubo`.

**Quiz Q10** — see [Appendix A-10](#a-10-week-10). 7 Q incl. "QAOA p=1 worst-case ratio on 3-regular graphs?" (0.6924); "role of the mixer Hamiltonian?"; "QAOA as p→∞ approximates what?" (adiabatic evolution).

**Deliverable.** `qaoa/maxcut.ipynb`.
- **Acceptance:** approximation ratio improves with p; p=1 ratio ≥0.69 on the 3-regular instance.

**Time budget.** Study 9 / lab 4 / coding 1.5 / quiz 0.5.

---

### WEEK 11 — PennyLane, encoding strategies, barren plateaus, error mitigation

**Objectives.**
1. Build/train QNodes in PennyLane with autodiff (parameter-shift)
2. implement basis, angle, and amplitude encoding
3. reproduce a **barren plateau** numerically (gradient variance vanishing with qubit count)
4. apply error mitigation (ZNE, measurement mitigation)
5. compare `lightning.qubit` performance

**Lessons (~9 hrs).**
- PennyLane QNodes, devices, gradients [2h]
- data encoding strategies [2h]
- barren plateaus theory + experiment [3h]
- error mitigation (ZNE, readout) [2h]

**Readings.**
- **McClean et al.**, "Barren plateaus in quantum neural network training landscapes," [*Nature Communications* 9:4812 (2018)](https://www.nature.com/articles/s41467-018-07090-4), [`arXiv:1803.11173`](https://arxiv.org/abs/1803.11173) (for a wide class of random parameterized circuits, the probability that a gradient is non-zero to fixed precision is *exponentially small in the number of qubits*)
- **Schuld & Killoran**, "Quantum machine learning in feature Hilbert spaces," [*PRL* 122, 040504 (2019)](https://link.aps.org/doi/10.1103/PhysRevLett.122.040504), [`arXiv:1803.07128`](https://arxiv.org/abs/1803.07128) (encoding = nonlinear feature map)
- **Cerezo et al.**, "Variational Quantum Algorithms," *Nature Reviews Physics* 3, 625–644 (2021) (the VQA review — read §error mitigation & trainability)
- [PennyLane Codebook "PennyLane Fundamentals"](https://pennylane.ai/codebook/pennylane-fundamentals) (Circuits/QNodes, Gradients and Optimization)

**Video.** PennyLane "Barren plateaus" demo/video; Xanadu QHack tutorials.

**Lab (`/qml-vqc`).** Reproduce McClean: for a hardware-efficient random circuit, plot `Var[∂⟨H⟩/∂θ]` vs qubit count n=2..8; show the exponential decay. Then implement ZNE on a noisy Aer expectation value.

**Coding exercise.** Implement three encoders (`basis_encode`, `angle_encode`, `amplitude_encode`) as PennyLane templates; verify amplitude encoding normalizes and reproduces the input vector via state readout.

**Quiz Q11** — see [Appendix A-11](#a-11-week-11). 8 Q incl. "barren plateau: gradient variance scales how with n?" (exp. small); "parameter-shift rule needs how many circuit evals per parameter?" (2); "ZNE extrapolates to what noise level?" (zero).

**Deliverable.** `qml-vqc/barren_encoding.ipynb`.
- **Acceptance:** gradient-variance plot shows monotone exponential decay; amplitude encoder round-trips a 4-dim vector to 1e-6.

**Time budget.** Study 9 / lab 4 / coding 1.5 / quiz 0.5.

---

### WEEK 12 — Quantum kernels & variational classifiers (VQC)

**Objectives.**
1. Implement a quantum kernel estimator (`ZZFeatureMap`) and feed it to a classical SVM
2. implement a variational quantum classifier and train it
3. compute and visualize the kernel (Gram) matrix
4. compare quantum vs RBF kernel on a small dataset
5. articulate when a quantum-enhanced feature space could help

**Lessons (~9 hrs).**
- Feature maps & kernel trick [2h]
- quantum kernel estimation (fidelity overlaps) [3h]
- VQC training [2h]
- benchmarking vs classical [2h]

**Readings.**
- **Havlíček et al.**, "Supervised learning with quantum-enhanced feature spaces," [*Nature* 567, 209–212 (2019)](https://www.nature.com/articles/s41586-019-0980-2), [`arXiv:1804.11326`](https://arxiv.org/abs/1804.11326) — *"The use of a quantum-enhanced feature space that is only efficiently accessible on a quantum computer provides a possible path to quantum advantage."* (the two methods: quantum variational classifier and quantum kernel estimator)
- PennyLane "Kernel methods" demo
- Qiskit Machine Learning `FidelityQuantumKernel` docs

**Video.** PennyLane kernels demo; QGSS QML lecture.

**Lab (`/qml-kernels`).** On the 2-feature `make_moons` (or ad-hoc Havlíček dataset), build `ZZFeatureMap`, compute the quantum Gram matrix, train `sklearn.svm.SVC(kernel='precomputed')`; report test accuracy vs an RBF-kernel SVM. Visualize both kernel matrices.

**Coding exercise.** Implement a 2-qubit VQC with angle encoding + `TwoLocal` ansatz; train with parameter-shift gradients; report accuracy.

**Quiz Q12** — see [Appendix A-12](#a-12-week-12). 7 Q incl. "what does the quantum kernel estimate?" (state-overlap/fidelity `|⟨φ(x)|φ(x′)⟩|²`); "necessary condition for quantum advantage in kernels?" (kernel not classically estimable); "VQC vs kernel: which optimizes a circuit?".

**Deliverable.** `qml-kernels/quantum_svm.ipynb`.
- **Acceptance:** quantum-kernel SVM trains and reports accuracy with both Gram matrices plotted; VQC reaches >80% on the toy set.

> **Month-3 checkpoint:** QML toolkit complete.

**Time budget.** Study 9 / lab 4 / coding 1.5 / quiz 0.5.

---

## MONTH 4 — QUANTUM-SAFE CRYPTOGRAPHY & COMPILATION/HARDWARE (Weeks 13–16)

### WEEK 13 — PQC standards: FIPS 203/204/205 + the quantum threat model

**Objectives.**
1. State precisely what FIPS 203 (ML-KEM), 204 (ML-DSA), 205 (SLH-DSA) standardize and their lineage
2. choose the right primitive per function (KEM vs signature)
3. quantify Shor's threat to RSA/ECC vs Grover's quadratic weakening of symmetric ciphers
4. map parameter sets to NIST security categories
5. summarize the migration timeline

**Lessons (~9 hrs).**
- Lattice & hash-based PQC overview [2h]
- FIPS 203/204/205 structure [3h]
- Shor vs Grover impact (asymmetric break vs symmetric key-doubling) [2h]
- timelines & policy [2h]

**Readings.**
- NIST [**FIPS 203**](https://csrc.nist.gov/pubs/fips/203/final) (ML-KEM, ex-CRYSTALS-Kyber), [**FIPS 204**](https://csrc.nist.gov/pubs/fips/204/final) (ML-DSA, ex-CRYSTALS-Dilithium), [**FIPS 205**](https://csrc.nist.gov/pubs/fips/205/final) (SLH-DSA, ex-SPHINCS+) — all finalized **13 Aug 2024, effective 14 Aug 2024** (Federal Register 2024-17956)
- [**NIST IR 8547** (Initial Public Draft, 12 Nov 2024)](https://csrc.nist.gov/pubs/ir/8547/ipd): RSA-2048/ECC P-256 *deprecated after 2030*; all quantum-vulnerable public-key algorithms *disallowed after 2035*
- **NSA CNSA 2.0** (Sept 2022): *"NSA has selected two: ML-DSA-87 for signing and ML-KEM-1024 for key establishment"* for National Security Systems (only Level-5 parameter sets; ML-KEM-512/768 not approved)
- IBM Quantum Learning **"Practical Introduction to Quantum-Safe Cryptography"** course

**Video.** IBM "Practical Introduction to Quantum-Safe Cryptography" modules.

**Lab (`/pqc-cbom`, theory).** Build a comparison table: for ML-KEM-512/768/1024 and ML-DSA-44/65/87 record NIST security category, public-key/ciphertext/signature sizes; annotate which are CNSA-2.0-approved.

**Coding exercise.** Write a small Python script that, given an algorithm name, returns `{type, replaces, NIST category, FIPS doc}`.

**Quiz Q13** — see [Appendix A-13](#a-13-week-13). 8 Q incl. "which FIPS for key establishment?" (203); "Grover's effect on AES-128 effective security?" (~64-bit → use AES-256); "CNSA 2.0 signature choice?" (ML-DSA-87); "disallow date for RSA?" (2035).

**Deliverable.** `pqc-cbom/standards.md` table + lookup script.
- **Acceptance:** table covers all 6 parameter sets with correct categories; script returns correct FIPS mapping.

**Time budget.** Study 9 / lab 3 / coding 2 / quiz 1.

---

### WEEK 14 — liboqs + oqs-provider + OpenSSL hands-on

**Objectives.**
1. Build liboqs and oqs-provider from source against OpenSSL 3.5
2. list available KEM/signature algorithms via the provider
3. generate ML-DSA keys/certs and ML-KEM key exchanges
4. run a hybrid TLS 1.3 handshake (`X25519MLKEM768`)
5. measure handshake sizes/latency vs classical

**Lessons (~8 hrs).**
- Build toolchain (cmake/ninja) [2h]
- oqs-provider activation & config [2h]
- openssl PQC commands [2h]
- hybrid TLS & test server [2h]

**Readings.**
- Open Quantum Safe [**liboqs Getting Started**](https://github.com/open-quantum-safe/liboqs) + [**oqs-provider USAGE.md**](https://github.com/open-quantum-safe/oqs-provider/blob/main/USAGE.md)
- IBM Developer tutorial **"Developing with quantum-safe OpenSSL"**

Note current versions: **liboqs 0.14.0 / oqs-provider 0.10.0 (Jul 2025)**; OpenSSL ≥3.5 ships native ML-KEM/ML-DSA (IDs e.g. `MLKEM768`, `MLDSA65`).

**Lab (`/pqc-liboqs`).** Build liboqs and oqs-provider:

```bash
cmake -GNinja -DBUILD_SHARED_LIBS=ON .. && ninja install
```

Run `openssl list -kem-algorithms -provider oqsprovider` and `-signature-algorithms`. Generate an ML-DSA-65 self-signed cert; run an `openssl s_server`/`s_client` handshake using group `X25519MLKEM768`; capture the negotiated group. Connect to `test.openquantumsafe.org` for interop.

**Coding exercise.** Use `liboqs-python` (`oqs`) to do an ML-KEM-768 encapsulate/decapsulate round-trip and an ML-DSA sign/verify; assert shared secrets match and signature verifies.

**Quiz Q14** — see [Appendix A-14](#a-14-week-14). 7 Q incl. "command to list provider KEMs?"; "what does a hybrid group like X25519MLKEM768 provide?" (classical+PQC defense-in-depth); "why prototype-quality, not production?".

**Deliverable.** `pqc-liboqs/` with build script, a `handshake.log` showing the negotiated PQC group, and `kem_sig_roundtrip.py`.
- **Acceptance:** provider lists ML-KEM & ML-DSA; s_client shows a hybrid group; python round-trip asserts pass.

**Time budget.** Study 8 / lab 5 / coding 1.5 / quiz 0.5.

---

### WEEK 15 — Transpilation, OpenQASM 3, noise models, pulse-level basics

**Objectives.**
1. Transpile circuits with `generate_preset_pass_manager` across optimization levels and read depth/gate counts
2. target a real backend's coupling map and basis gates
3. export/import OpenQASM 3 (`qasm3.dumps`/`loads`)
4. build a custom `NoiseModel` in Aer and observe fidelity loss
5. understand pulse-level control conceptually

**Lessons (~9 hrs).**
- Transpiler passes & layout/routing [3h]
- OpenQASM 3 I/O [2h]
- Aer noise models [2h]
- pulse basics & calibration [2h]

**Readings.**
- Qiskit docs: Transpiler, `generate_preset_pass_manager`, OpenQASM 3 (`qiskit.qasm3`)
- Aer `NoiseModel` docs
- IBM QGSS noise/error-mitigation lecture notes

**Video.** QGSS 2024/2025 "noise mitigation" + transpilation lectures.

**Lab (`/transpilation`).** Take a 5-qubit circuit; transpile at optimization_level 0,1,2,3 for `ibm_kingston`'s coupling map; tabulate depth and 2-qubit gate count; show SWAP insertion. Export the level-3 circuit to OpenQASM 3 and re-import; assert equivalence.

**Coding exercise.** Build a `NoiseModel` with depolarizing + readout error; run a Bell state and show fidelity degradation vs ideal; apply measurement mitigation.

**Quiz Q15** — see [Appendix A-15](#a-15-week-15). 8 Q incl. "what does routing solve?" (qubit connectivity via SWAPs); "OpenQASM 3 export method in Qiskit?" (`qasm3.dumps`); "which opt level does the most optimization?" (3).

**Deliverable.** `transpilation/transpile_qasm_noise.ipynb` + `circuit.qasm`.
- **Acceptance:** depth/gate table across 4 levels; QASM3 round-trip equivalent; noisy-vs-ideal fidelity plotted.

**Time budget.** Study 9 / lab 4 / coding 1.5 / quiz 0.5.

---

### WEEK 16 — Quantum error correction literacy: surface codes, qLDPC

**Objectives.**
1. Explain stabilizer formalism and the `[[n,k,d]]` notation
2. encode/decode the 3-qubit bit-flip and Shor 9-qubit codes
3. describe the surface code, logical qubits, threshold theorem
4. summarize qLDPC codes and why they matter for overhead
5. relate physical error rates to logical error suppression

**Lessons (~9 hrs).**
- Stabilizer codes & syndrome measurement [3h]
- bit-flip/phase-flip/Shor code [2h]
- surface code & threshold [2h]
- qLDPC overview [2h]

**Readings.**
- N&C §10.1–10.5 (QEC, stabilizer codes)
- Preskill Ch.7 (QEC)
- IBM **"Foundations of quantum error correction"** course (Watrous)
- skim a qLDPC review (e.g., Bravyi et al. Nature 2024 "high-threshold low-overhead" abstract)

**Video.** IBM/Watrous "Foundations of quantum error correction"; QGSS 2025 error-correction lectures; QGSS community **Surface-17 code** lab.

**Lab (`/qec`).** Implement the 3-qubit bit-flip code: inject an X error on a random qubit, measure syndromes, correct, verify recovery over 20 random trials. Implement syndrome extraction for the phase-flip code.

**Coding exercise.** Extend to the 9-qubit Shor code; demonstrate correction of an arbitrary single-qubit error on the encoded `|0⟩_L`.

**Quiz Q16** — see [Appendix A-16](#a-16-week-16). 8 Q incl. "`[[9,1,3]]` means?"; "surface code corrects how many errors at d=3?" (1); "what is the threshold theorem's promise?"; "why qLDPC over surface codes?" (lower qubit overhead).

**Deliverable.** `qec/bitflip_shor.ipynb`.
- **Acceptance:** bit-flip code corrects all 20 trials; Shor code corrects an injected arbitrary single-qubit error.

> **Month-4 checkpoint:** security + hardware/compilation literacy complete.
>
> **🎓 Cert ramp insert:** at this point, switch to [`01-cert-ramp.md`](01-cert-ramp.md) for a 2-week sprint to earn the IBM C1000-179 credential before starting capstones.

**Time budget.** Study 9 / lab 4 / coding 1.5 / quiz 0.5.

---

## MONTH 5 — CAPSTONE PROJECTS (Weeks 17–20)

> Three substantial projects. Each gets two weeks of partial effort interleaved, but the schedule front-loads one project per ~1.3 weeks; treat acceptance criteria as the contract.

### WEEK 17 — Capstone A (build): Portfolio optimization with QAOA + classical baseline

**Objectives.**
1. Formulate mean-variance portfolio selection as a QUBO with a budget constraint
2. solve with QAOA (Qiskit Optimization `PortfolioOptimization`)
3. build a classical baseline (brute force for small N + `NumPyMinimumEigensolver` + classical mean-variance QP)
4. decode to weights and compute Sharpe ratio
5. benchmark quantum vs classical solution quality

**Lessons/work (~14 hrs).**
- Problem formulation & data prep (returns μ, covariance Σ) [3h]
- QUBO/Ising mapping with budget penalty [3h]
- QAOA solve + parameter tuning [3h]
- classical baselines [2h]
- evaluation/reporting (Sharpe, risk contributions) [3h]

**Readings.**
- Qiskit Finance "Portfolio Optimization" tutorial (`PortfolioOptimization(expected_returns=μ, covariances=Σ, risk_factor=q, budget=B)` → `to_quadratic_program()`)
- Egger et al. "Quantum computing for finance: state-of-the-art and future prospects" (IEEE TQE 2020)
- Revisit Farhi [`arXiv:1411.4028`](https://arxiv.org/abs/1411.4028)

**Lab/Deliverable (`/capstone-portfolio`).** Use 6–8 real assets (daily returns from a CSV). Build QUBO with budget = N/2; solve with QAOA (reps≥2, COBYLA/SPSA) on AerSimulator; produce: selected assets, weights, in/out-of-sample return, risk, Sharpe; compare to brute-force optimum and classical QP. Include 4 plots (efficient frontier, probability of top bitstrings, risk contributions, convergence).

**Acceptance:** QAOA selects a feasible (budget-satisfying) portfolio; its objective is within 5% of the brute-force optimum for N≤8; README documents the QUBO derivation and a quantum-vs-classical comparison table.

**Quiz Q17** — see [Appendix A-17](#a-17-week-17). 5 Q on QUBO penalty terms, risk_factor meaning, budget constraint encoding.

**Time budget.** Work 14 / quiz 1.

---

### WEEK 18 — Capstone A (finish) + Capstone B (start): Quantum kernel fraud detection

**Objectives.**
1. Finalize/clean Capstone A (tests, README, plots)
2. frame fraud detection as binary classification on an imbalanced dataset
3. build a quantum-kernel SVM (`ZZFeatureMap` + precomputed Gram) and a classical RBF-SVM baseline
4. handle class imbalance (resampling/weights)
5. evaluate with precision/recall/F1/ROC-AUC, not accuracy

**Lessons/work (~14 hrs).**
- Capstone A polish + pytest [3h]
- fraud dataset prep & feature selection (≤4 features for qubit budget) [3h]
- quantum kernel pipeline [4h]
- classical baseline + imbalance handling [2h]
- metrics & comparison [2h]

**Readings.**
- Havlíček [`arXiv:1804.11326`](https://arxiv.org/abs/1804.11326)
- Schuld & Killoran [`arXiv:1803.07128`](https://arxiv.org/abs/1803.07128)
- Qiskit ML `FidelityQuantumKernel`
- A fraud-detection dataset card (e.g., Kaggle credit-card fraud — use a subsampled balanced subset for tractability)

**Deliverable (`/capstone-fraud`, partial this week).** Working quantum-kernel SVM + classical baseline on a balanced subsample; ROC curves for both.

**Acceptance (interim):** quantum and classical pipelines both run end-to-end; metrics table (precision/recall/F1/AUC) produced; Capstone A merged with passing `pytest`.

**Quiz Q18** — see [Appendix A-18](#a-18-week-18). 5 Q on why accuracy misleads on imbalanced data, what the quantum kernel computes, feature-count vs qubit-count tradeoff.

**Time budget.** Capstone A 3 / Capstone B 10 / quiz 1.

---

### WEEK 19 — Capstone B (finish): security framing + analysis

**Objectives.**
1. Complete the fraud detector with a security narrative (adversarial/feature-poisoning awareness)
2. perform statistical comparison (cross-validation, confidence intervals) of quantum vs classical kernels
3. analyze where (if anywhere) the quantum kernel helps and honestly report null/negative results
4. document data provenance and privacy considerations

**Lessons/work (~14 hrs).**
- Cross-validation & significance testing [4h]
- kernel-matrix visualization & expressibility discussion [3h]
- security/privacy writeup [3h]
- final report + plots [4h]

**Readings.**
- Cerezo VQA review (trainability/utility caveats)
- Liu, Arunachalam & Temme "A rigorous and robust quantum speed-up in supervised machine learning" (*Nature Physics* 2021) — abstract/claims, for an honest advantage discussion

**Deliverable (`/capstone-fraud`).** Final notebook + `REPORT.md`: dataset, pipeline, metrics with CIs, quantum-vs-classical verdict, threats-to-validity, and an explicit "does quantum help here?" conclusion.

**Acceptance:** cross-validated metrics with confidence intervals for both models; a defensible written conclusion (positive or negative) about quantum kernel utility on this dataset; reproducible via `pytest`/seed.

**Quiz Q19** — see [Appendix A-19](#a-19-week-19). 5 Q on cross-validation, kernel concentration/expressibility, honest advantage claims.

**Time budget.** Work 14 / quiz 1.

---

### WEEK 20 — Capstone C: PQC migration assessment tool with liboqs PoC

**Objectives.**
1. Build a CLI tool that scans a target codebase and emits a **CycloneDX CBOM** of crypto assets
2. flag quantum-vulnerable algorithms (RSA/ECC/DH/DSA) and classify by NIST risk
3. recommend FIPS-203/204/205 replacements per asset
4. include a **liboqs proof-of-concept** demonstrating a migrated handshake/signature
5. produce a prioritized migration roadmap aligned to NIST IR 8547 dates

**Lessons/work (~15 hrs).**
- CBOM schema & scanning [4h]
- integrate [PQCA **sonar-cryptography**](https://github.com/PQCA/sonar-cryptography) SonarQube plugin (or `cryptography`-library AST scan) to generate `cbom.json` [4h]
- risk classification + replacement mapping logic [3h]
- liboqs PoC (reuse Week 14) showing an RSA→ML-KEM/ML-DSA swap [2h]
- roadmap report [2h]

**Readings.**
- [CycloneDX **CBOM** capability spec](https://cyclonedx.org/capabilities/cbom/)
- [**IBM/CBOM** model](https://github.com/IBM/CBOM) (`nistQuantumSecurityLevel` 0–6, OID, assetType)
- PQCA/sonar-cryptography README
- NIST IR 8547 timeline
- ETSI/NCCoE CBOM guidance (skim)

**Deliverable (`/capstone-pqc-tool`).** `pqc-assess` CLI: input a repo path → outputs (1) a valid CycloneDX `cbom.json`, (2) a human-readable `migration_report.md` ranking assets by risk with recommended PQC replacement + target deadline, (3) a runnable `poc/` showing the migrated primitive via liboqs/oqs-provider.

**Acceptance:** `cbom.json` validates against the CycloneDX CBOM schema; report correctly flags ≥3 vulnerable-algorithm instances and maps each to the correct FIPS replacement; liboqs PoC executes a successful ML-KEM exchange + ML-DSA verify; `pytest` covers the classification logic.

> **Month-5 checkpoint:** three portfolio-grade projects shipped.

**Quiz Q20** — see [Appendix A-20](#a-20-week-20). 5 Q on CBOM vs SBOM, OMB M-23-02 inventory mandate, correct RSA/ECDH replacements.

**Time budget.** Work 15.

---

## MONTH 6 — INTEGRATION, ADVANCED TOPICS, CERT PREP & FINAL ASSESSMENT (Weeks 21–24)

### WEEK 21 — Qiskit Runtime mastery + advanced topics (dynamic circuits, primitives deep-dive)

**Objectives.**
1. Use SamplerV2 & EstimatorV2 with sessions/batch/single-job execution modes
2. apply broadcasting rules and PUB structure
3. set resilience/optimization levels
4. run dynamic circuits (mid-circuit measurement + conditionals)
5. tune error mitigation (resilience levels, ZNE) on a real backend within the Open-Plan minute budget

**Lessons (~9 hrs).**
- Runtime primitives & PUBs [3h]
- execution modes (session/batch/job) [2h]
- resilience/optimization options [2h]
- dynamic circuits [2h]

**Readings.**
- Qiskit Runtime docs: Sampler/Estimator PUBs, execution modes, options
- IBM **"Use a quantum computer today"** (utility-scale) course
- transpilation chapter of the IBM Quantum Challenge (referenced by C1000-179 passers as the clearest transpilation explainer)

**Video.** QGSS 2024/2025 utility-scale & primitives lectures.

**Lab (`/cert-prep`).** Construct correct PUB tuples for both primitives: Estimator PUB `(circuit, observable, parameter_values, precision)`; run a parameterized circuit in session mode; run the same as batch; compare. Implement a dynamic circuit with `if_test`.

**Coding exercise.** Write code that submits a batch of 3 PUBs and aggregates results; intentionally insert then fix a malformed PUB (debugging drill).

**Quiz Q21** — see [Appendix A-21](#a-21-week-21). 8 Q drawn from C1000-179 style: "three Runtime execution modes?" (session, batch, single job); "Estimator PUB format?"; "which register stores measurement results?" (classical).

**Deliverable.** `cert-prep/runtime_primitives.ipynb`.
- **Acceptance:** both primitives run with valid PUBs; dynamic-circuit conditional verified; batch aggregation correct.

**Time budget.** Study 9 / lab 4 / coding 1.5 / quiz 0.5.

---

### WEEK 22 — IBM C1000-179 cert prep (focused, exam-weighted)

**Objectives.**
1. Master the 8 exam domains to ≥90% on practice tests
2. memorize Qiskit 2.x API surface (circuit construction, visualization, primitives, OpenQASM, transpilation)
3. drill timed questions
4. close gaps by domain

**Exam structure (study to the weights).** C1000-179 "Fundamentals of Quantum Computing Using Qiskit v2.X Developer" = **68 questions, 47 to pass (~69%), 90 minutes**, ~$200 (optional Pearson VUE assessment $30). Earns "IBM Certified Quantum Computation using Qiskit v2.X Developer – Associate" (cert code C9008400).

**Eight sections and weights:**
1. Perform quantum operations ~16%
2. Visualize circuits, measurements & states ~11%
3. Create quantum circuits ~18%
4. Run quantum circuits ~15%
5. Use the Sampler primitive ~12%
6. Use the Estimator primitive ~12%
7. Retrieve & analyze results ~10%
8. Operate with OpenQASM ~6%

**Lessons (~10 hrs).** Domain drills proportional to weight: Create circuits (largest) → Operations → Run → Sampler/Estimator → Visualize → Results → OpenQASM.

**Readings.**
- Official **Qiskit v2.X Developer Exam Guide** (objectives + sample test)
- Qiskit API docs for each domain
- The IBM Quantum blog certification announcement

**Lab/exercise.** Work the official IBM Sample Test; for every question write *why* each option is right/wrong. Take the $30 Pearson VUE assessment if budget allows; record per-section scores.

**Quiz Q22.** A 20-question timed mini-mock — see [Appendix A-22](#a-22-week-22-mini-mock) — mirroring section weights.

**Deliverable.** `cert-prep/exam_notes.md` (per-domain cheat sheet) + `mock_scores.csv`.
- **Acceptance:** ≥90% on at least one full practice run; every missed question annotated.

**Time budget.** Study 10 / drills 4 / quiz 1.

---

### WEEK 23 — Open-source contribution + integration

**Objectives.**
1. Make a real contribution to a quantum OSS project (Qiskit ecosystem, PennyLane, liboqs, or PQCA)
2. follow contribution guidelines (tests, docs, PR etiquette)
3. integrate one capstone into a reusable package with docs
4. write a technical blog post explaining one capstone

**Lessons/work (~12 hrs).**
- Identify a "good first issue" [2h]
- implement + test + PR [5h]
- package one capstone (`pyproject.toml`, docstrings, README badges) [3h]
- draft blog post [2h]

**Readings.**
- Qiskit/PennyLane CONTRIBUTING guides
- liboqs "not commercially supported / contributions welcome" notes
- PennyLane documentation style guide (Canadian spelling, docstring format)

**Deliverable.** A submitted PR (link in README) **or** a published demo/tutorial; one capstone packaged & pip-installable locally; a draft blog post in `/cert-prep/blog.md`.

**Acceptance:** PR opened against a real upstream repo (or a substantive issue/triage + doc fix) with passing local tests; packaged capstone installs and its tests pass.

**Quiz Q23** — see [Appendix A-23](#a-23-week-23). 5 Q on OSS workflow, semantic versioning, test coverage.

**Time budget.** Work 12 / quiz 1 / buffer 2.

---

### WEEK 24 — Final comprehensive exam + mock assessment + retrospective

**Objectives.**
1. Pass the 50-question final ([Appendix B](#appendix-b--final-comprehensive-exam-50-questions-with-answers)) at ≥80%
2. sit a full-length C1000-179 mock under timed conditions
3. complete a portfolio retrospective
4. (optional) schedule the real C1000-179

**Work (~12 hrs).**
- Take the **Final Comprehensive Exam (50 Q, [Appendix B](#appendix-b--final-comprehensive-exam-50-questions-with-answers))** closed-book, 2.5 hrs; grade and remediate weak areas [5h]
- Sit a timed 68-question C1000-179 mock [1.5h] + review [2h]
- Portfolio retrospective: update top-level README with project summaries, skills matrix, and links [2h]

**Deliverable.** `final-exam/results.md` (final-exam score + per-topic breakdown + remediation notes) and a polished repo README serving as a portfolio index.

**Acceptance:** final exam ≥80%; mock C1000-179 ≥69%; README links all 24 deliverables + 3 capstones.

**Time budget.** Exam 2.5 / review 5 / mock+review 3.5 / retro 2.

---

## Recommendations — How to Run This, and Thresholds That Change the Plan

1. **Weeks 1–4, calibrate aggressively.** Take the Week-0 diagnostic first. **If you score ≥90% across all blocks** (likely given your background), compress Weeks 1–2 to ~8 hrs each (labs + quizzes only) and bank the time for Month 3/Month 4. **If any block <80%**, do the full lessons there.
2. **Protect QPU minutes.** Run everything on Aer/`lightning.qubit` first. Spend real-QPU time (Open Plan's 10 min / 28 days) only on the Week-3 CHSH run, the Week-8 Grover run, and one capstone validation. **If you opt into the one-time 180-min promotion** (offered to active users from 16 Mar 2026), schedule it for Month 5 capstones.
3. **Sequence security learning after algorithms.** Month 4's PQC work assumes you understand Shor (Week 7) for the threat model — don't reorder. The liboqs build (Week 14) is the highest-friction setup; if the source build fails, fall back to OpenSSL ≥3.5's native ML-KEM/ML-DSA and the OQS Docker image, and note it in your log.
4. **Capstone scope control.** Keep qubit counts small (≤8 assets, ≤4 ML features) so everything runs on simulators in minutes. **Trigger to scale up:** only after all acceptance criteria pass at small scale.
5. **Certification timing.** Sit the **$30 Pearson VUE assessment in Week 22**. **Threshold to book the real C1000-179:** ≥90% on a full practice run *and* ≥69% on the Week-24 timed mock. If you miss either, spend Week 24's buffer on the weakest two exam domains (likely "Create quantum circuits" 18% and the Sampler/Estimator pair 24% combined) before booking.
6. **Stretch goals if you finish early:** add HHL implementation (Week 8 extension), a qLDPC decoder experiment (Week 16), or a hybrid PQC TLS reverse-proxy demo (Week 20 extension).

---

## Caveats & Source-Quality Notes

- **Tooling drifts fast.** Qiskit 2.x, `qiskit-ibm-runtime`, liboqs (0.14.x), oqs-provider (0.10.x), and OpenSSL (3.5+) all change APIs frequently. Pin versions in `environment.yml` and expect to adjust method names (e.g., Qiskit's primitives and transpiler APIs changed between 1.x and 2.x). The OQS project explicitly states its integrations are **prototype quality, not for production**.
- **IBM Open-Plan limits and the 180-minute promotion** are subject to change by IBM; the 10-min/28-day free allowance and the device list (e.g., `ibm_kingston`) reflect IBM's 2025–2026 announcements and may be revised — verify on the IBM Quantum Platform before scheduling QPU work.
- **Exam-dump sites were not used** for the C1000-179 figures (68 Q / 47 to pass / 90 min / ~$200). Those come from IBM's official certification blog and exam guide; treat third-party "braindump" vendors as unreliable. Section weights sum to 100% and are quoted from the official exam guide.
- **No claimed "quantum advantage."** Per Preskill ([`arXiv:1801.00862`](https://arxiv.org/abs/1801.00862)), McClean barren plateaus ([`arXiv:1803.11173`](https://arxiv.org/abs/1803.11173)), and Cerezo et al. (Nat Rev Phys 2021), NISQ-era VQE/QAOA/QML results are **not** guaranteed to beat classical methods; the QML capstone is explicitly designed to allow — and honestly report — a **negative** result. Quantum-kernel "advantage" (Havlíček [`arXiv:1804.11326`](https://arxiv.org/abs/1804.11326)) is a *possible path*, conditioned on the kernel being classically hard to estimate.
- **PQC dates are policy, not physics.** NIST IR 8547's deprecate-2030 / disallow-2035 timeline is an *Initial Public Draft* and CNSA 2.0 applies specifically to U.S. National Security Systems; commercial timelines (NCSC, ETSI/NIS2) differ. Treat the dates as planning anchors, not hard guarantees.
- **Free academic sources are primary.** The spine (IBM/Watrous courses, Preskill Ph219 notes, PennyLane Codebook, Vazirani CS191x, arXiv originals) is free and authoritative; paid books (Nielsen & Chuang, Hidary, Mermin, etc.) are recommended depth, not required purchases.

---

## APPENDIX A — Weekly Quiz Answer Key (worked)

### A-0 (Diagnostic)
- **LA:** Pauli eigenvalues ±1; H is both unitary (HH†=I) and Hermitian (H=H†); kron of (a,b)⊗(c,d)=(ac,ad,bc,bd); a unitary preserves inner products/norm; projector rank=1 for |0⟩⟨0|.
- **Complex:** `|1+i|=√2`, `arg=π/4`; `e^{iπ}=−1`; global phase unobservable.
- **Prob:** `⟨A⟩=Σ a_i p_i`; Born `P=|amp|²`; Var Bernoulli=`p(1−p)`.
- **Python:** `np.kron` shape = product of dims; `@`=matmul, `*`=elementwise; use `dtype=complex`.

### A-1 (Week 1)
H unitary&Hermitian (shown); `P(1)=1/4` for (√3/2,1/2); `e^{iπ/4}|+⟩` Bloch coords still (1,0,0) (global phase). Inner product `⟨0|1⟩=0`. |i⟩→(0,1,0).

### A-2 (Week 2)
`h(0)` then measure → ~50/50. `T|1⟩` phase = **π/4** (T=diag(1,e^{iπ/4})). Bug: measuring before applying the gate yields deterministic |0⟩. `HXH=Z` up to global phase. `ry(π/2)` from |0⟩ → `P(1)=1/2`.

### A-3 (Week 3)
`(|00⟩+|01⟩)/√2 = |0⟩⊗(|0⟩+|1⟩)/√2` → **separable**, not entangled. Classical CHSH bound = **2**; quantum (Tsirelson) = 2√2≈2.83. Bell reduced state = I/2.

### A-4 (Week 4)
`Tr((I/2)²)=0.5` (mixed). No-cloning: assume `U|ψ⟩|0⟩=|ψ⟩|ψ⟩` for all ψ; linearity contradicts for superpositions ⇒ impossible. Reduced state of a Bell pair = I/2 (maximally mixed).

### A-5 (Week 5)
Phase-kickback ancilla in **|−⟩**. Classical DJ worst case = 2^{n−1}+1 queries; quantum = 1. BV recovers s in one query via Hadamard sandwich.

### A-6 (Week 6)
Simon needs ~n−1 independent samples to solve the GF(2) system. QFT complexity O(n²). QFT is **not** self-inverse (need inverse QFT).

### A-7 (Week 7)
3-bit precision ⇒ 3 ancillas (more for success probability). Shor reduces factoring → **order finding**. RSA broken (Shor, polynomial); AES only quadratically weakened (Grover) ⇒ double key length.

### A-8 (Week 8)
Optimal Grover iterations for N=16: `⌊(π/4)·4⌋=`**3**. At 5 iterations success drops (over-rotation past the target). Grover = **quadratic** speedup. HHL caveats: efficient state preparation, condition number κ, and readout of the full solution vector.

### A-9 (Week 9)
Variational principle: `E(θ)=⟨ψ(θ)|H|ψ(θ)⟩ ≥ E₀`. Estimator (not Sampler) because VQE needs expectation values of observables. Gradient-free optimizer: COBYLA (or Nelder-Mead/SPSA).

### A-10 (Week 10)
QAOA p=1 worst-case ratio on 3-regular graphs = **0.6924** (Farhi). Mixer drives transitions/exploration. p→∞ approximates adiabatic evolution. Penalty term enforces the budget constraint in the QUBO.

### A-11 (Week 11)
Barren plateau: gradient variance **exponentially small in n**. Parameter-shift = **2** evaluations per parameter. ZNE extrapolates to **zero** noise. Amplitude encoding packs 2ⁿ values into n qubits.

### A-12 (Week 12)
Quantum kernel estimates **`|⟨φ(x)|φ(x′)⟩|²`** (state fidelity/overlap). Advantage condition: kernel not efficiently classically computable. VQC optimizes a parameterized circuit; the kernel method optimizes a classical SVM on a quantum-computed Gram matrix.

### A-13 (Week 13)
FIPS **203** = key establishment (ML-KEM). Grover halves AES-128's effective security (~64-bit) ⇒ use AES-256. CNSA 2.0 signature = **ML-DSA-87**; KEM = ML-KEM-1024. RSA disallowed after **2035** (NIST IR 8547 draft).

### A-14 (Week 14)
List provider KEMs: `openssl list -kem-algorithms -provider oqsprovider`. Hybrid group (X25519MLKEM768) gives classical + PQC defense-in-depth (secure if *either* holds). Prototype-only because algorithms/implementations lack the scrutiny of deployed crypto.

### A-15 (Week 15)
Routing inserts SWAPs to satisfy hardware connectivity. OpenQASM 3 export: `qiskit.qasm3.dumps(qc)`. Optimization_level **3** does the most optimization. Layout maps virtual→physical qubits.

### A-16 (Week 16)
`[[9,1,3]]` = 9 physical, 1 logical, distance 3 (corrects 1 error). Surface code at d=3 corrects 1 error. Threshold theorem: below a physical-error threshold, logical error → arbitrarily small with more qubits. qLDPC preferred for **lower qubit overhead**.

### A-17 (Week 17)
Penalty term `λ(Σx_i − B)²` enforces budget. `risk_factor q` weights variance vs return. Budget B = number of assets selected.

### A-18 (Week 18)
Accuracy misleads under imbalance (a trivial "all-negative" classifier scores high). Quantum kernel computes state overlap. Feature count ≤ qubit budget (one qubit per feature in angle encoding).

### A-19 (Week 19)
Cross-validation estimates generalization; report CIs. Kernel concentration/expressibility can make quantum kernels degenerate (all overlaps→0). Advantage claims require classical-hardness evidence.

### A-20 (Week 20)
CBOM extends SBOM with crypto-asset detail (algorithms, keys, certs). OMB M-23-02 mandated federal crypto inventories. RSA/ECDH → ML-KEM (KEM); RSA/ECDSA signatures → ML-DSA or SLH-DSA.

### A-21 (Week 21)
Three Runtime execution modes: **session, batch, single job**. Estimator PUB = `(circuit, observable, parameter_values, precision)`. Classical register stores measurement results.

### A-22 (Week 22, mini-mock)
Answers distributed across the 8 domains; key facts: T adds π/4; classical register stores results; `qasm3.dumps` exports; Sampler returns quasi-distributions/bitstrings, Estimator returns expectation values; opt-level 3 max; session reserves a dedicated slot.

### A-23 (Week 23)
OSS workflow: fork → branch → test → PR → review → merge. Semver: MAJOR.MINOR.PATCH (breaking.feature.fix). Test coverage: aim ≥80% line coverage, focus on critical paths.

---

## APPENDIX B — Final Comprehensive Exam (50 questions) with answers

*Closed-book, 2.5 hrs. One mark each; ≥40/50 to pass.*

### Foundations (1–10)
1. Write |+⟩ in the Z basis. **`(|0⟩+|1⟩)/√2`.**
2. Is `XY=iZ`? **Yes.**
3. Bloch vector of |−⟩? **(−1,0,0).**
4. Purity of a pure state? **1.**
5. Partial trace of a Bell pair → ? **I/2.**
6. No-cloning follows from? **Linearity/unitarity.**
7. `⟨0|H|0⟩`? **`1/√2`.**
8. Eigenvalues of Z? **±1.**
9. Tensor dim of 3 qubits? **8.**
10. Global phase observable? **No.**

### Algorithms (11–25)
11. DJ quantum queries? **1.**
12. BV recovers s in? **1 query.**
13. Simon's speedup type? **Exponential (query).**
14. QFT complexity? **O(n²).**
15. QPE estimates? **Eigenphase φ.**
16. Shor reduces factoring to? **Order finding.**
17. Shor's runtime? **Polynomial in log N ([`arXiv:quant-ph/9508027`](https://arxiv.org/abs/quant-ph/9508027)).**
18. Grover's speedup? **Quadratic ([`arXiv:quant-ph/9605043`](https://arxiv.org/abs/quant-ph/9605043)).**
19. Optimal Grover iters N=16? **3.**
20. Amplitude estimation speeds up? **Monte-Carlo (quadratically).**
21. Phase kickback ancilla state? **|−⟩.**
22. Diffuser reflects about? **The mean/uniform state.**
23. HHL outputs? **A quantum state ∝ A⁻¹b (not the explicit vector).**
24. One HHL caveat? **Condition number κ / readout.**
25. Over-rotating Grover does what? **Lowers success probability.**

### NISQ/QML (26–37)
26. VQE guarantees? **Upper bound on E₀.**
27. VQE original paper? **Peruzzo et al., Nat Commun 2014.**
28. QAOA authors/year? **Farhi, Goldstone, Gutmann, 2014 ([`arXiv:1411.4028`](https://arxiv.org/abs/1411.4028)).**
29. QAOA p=1 3-regular ratio? **0.6924.**
30. Barren plateau paper? **McClean et al. 2018 ([`arXiv:1803.11173`](https://arxiv.org/abs/1803.11173)).**
31. Gradient variance scaling? **Exp. small in n.**
32. Parameter-shift evals? **2 per parameter.**
33. Quantum kernel paper? **Havlíček et al., Nature 2019 ([`arXiv:1804.11326`](https://arxiv.org/abs/1804.11326)).**
34. Kernel computes? **`|⟨φ(x)|φ(x′)⟩|²`.**
35. Encoding = feature map (paper)? **Schuld & Killoran ([`arXiv:1803.07128`](https://arxiv.org/abs/1803.07128)).**
36. ZNE extrapolates to? **Zero noise.**
37. NISQ framing paper? **Preskill [`arXiv:1801.00862`](https://arxiv.org/abs/1801.00862).**

### PQC/Security (38–46)
38. FIPS 203? **ML-KEM (key establishment).**
39. FIPS 204? **ML-DSA (signatures).**
40. FIPS 205? **SLH-DSA (hash-based signatures).**
41. Finalization date? **13–14 Aug 2024.**
42. CNSA 2.0 KEM/sig? **ML-KEM-1024 / ML-DSA-87.**
43. RSA disallow date (IR 8547 draft)? **2035.**
44. Grover vs AES-256 effective security? **~128-bit (still safe).**
45. Command to list provider signatures? **`openssl list -signature-algorithms -provider oqsprovider`.**
46. CBOM standard? **CycloneDX.**

### Compilation/Hardware/QEC/Runtime (47–50)
47. Transpiler step for connectivity? **Routing (SWAP insertion).**
48. `[[7,1,3]]` distance/correctable errors? **d=3, corrects 1.**
49. Estimator PUB tuple? **`(circuit, observable, parameter_values, precision)`.**
50. Three Runtime execution modes? **Session, batch, single job.**

---

## APPENDIX C — Consolidated Reading List

> Quick-reference index of every book, paper, and standard cited in the curriculum.

### Books
- Nielsen & Chuang, *Quantum Computation and Quantum Information* (the standard reference — chapters mapped weekly)
- Mermin, *Quantum Computer Science*
- Hidary, *Quantum Computing: An Applied Approach*
- Bernhardt, *Quantum Computing for Everyone* (gentle)
- Lipton & Regan, *Introduction to Quantum Algorithms via Linear Algebra*
- Wong, *Introduction to Classical and Quantum Computing* (free PDF)
- Kitaev, Shen & Vyalyi, *Classical and Quantum Computation* (advanced)
- Watrous, *The Theory of Quantum Information* (reference)
- de Wolf, *Quantum Computing: Lecture Notes* ([`arXiv:1907.09415`](https://arxiv.org/abs/1907.09415), free)

### Key Papers
- Shor ([`arXiv:quant-ph/9508027`](https://arxiv.org/abs/quant-ph/9508027))
- Grover ([`arXiv:quant-ph/9605043`](https://arxiv.org/abs/quant-ph/9605043))
- Farhi–Goldstone–Gutmann QAOA ([`arXiv:1411.4028`](https://arxiv.org/abs/1411.4028))
- Peruzzo et al. VQE ([*Nat Commun* 5:4213, 2014](https://www.nature.com/articles/ncomms5213))
- McClean et al. barren plateaus ([`arXiv:1803.11173`](https://arxiv.org/abs/1803.11173), *Nat Commun* 9:4812)
- Cerezo et al. VQA review (*Nat Rev Phys* 3:625, 2021)
- Bharti et al. NISQ algorithms review (*Rev Mod Phys* 94:015004, 2022)
- Preskill "NISQ era and beyond" ([`arXiv:1801.00862`](https://arxiv.org/abs/1801.00862))
- Havlíček et al. quantum kernels ([`arXiv:1804.11326`](https://arxiv.org/abs/1804.11326), *Nature* 567:209, 2019)
- Schuld & Killoran feature Hilbert spaces ([`arXiv:1803.07128`](https://arxiv.org/abs/1803.07128), *PRL* 122:040504)

### Standards
- NIST [**FIPS 203**](https://csrc.nist.gov/pubs/fips/203/final), [**FIPS 204**](https://csrc.nist.gov/pubs/fips/204/final), [**FIPS 205**](https://csrc.nist.gov/pubs/fips/205/final) (csrc.nist.gov, Aug 2024)
- [**NIST IR 8547**](https://csrc.nist.gov/pubs/ir/8547/ipd) (transition draft)
- **NSA CNSA 2.0**
- Bernstein & Lange "Post-quantum cryptography" (*Nature* 549:188, 2017, survey)

---

## APPENDIX D — Consolidated Course / MOOC List (with URLs)

| Provider | Resource | Use For |
|---|---|---|
| IBM | [Quantum Learning catalog](https://learning.quantum.ibm.com/catalog) — *Understanding quantum information and computation* (Watrous, 4 courses) | Months 1–4 spine |
| IBM | *Practical Introduction to Quantum-Safe Cryptography* | Week 13 |
| IBM | *Use a quantum computer today*; *Quantum Diagonalization Algorithms*; Qiskit 101/102 | Months 5–6 |
| IBM | [Qiskit Global Summer School 2025](https://github.com/qiskit-community/qgss-2025) (14 lectures, labs, notes) | Algorithm depth |
| Xanadu | [PennyLane Codebook](https://pennylane.ai/codebook) — Foundations; PennyLane Fundamentals; Intro to Quantum Algorithms (Shor); QML | Months 1, 3 |
| Xanadu | [PennyLane Demos](https://pennylane.ai/qml/demonstrations.html) (barren plateaus, kernels, VQE, QAOA) | Month 3 |
| Xanadu | [QHack tutorials](https://qhack.ai/) | Month 3 |
| MIT | OpenCourseWare 18.435J/8.370 *Quantum Computation* | Reference |
| MITx | 8.370x/8.371x *Quantum Information Science I & II* (Aram Harrow) | Reference |
| Berkeley | [CS191x](https://www.youtube.com/playlist?list=PLDAjb_zu5aoFazE31_8yT0OfzsTcmvAVg) — Vazirani, *Quantum Mechanics and Quantum Computation* | Months 1–2 video spine |
| Caltech | [Ph219/CS219 — Preskill](http://theory.caltech.edu/~preskill/ph219/) + 2020 lecture videos | Theoretical depth |
| OQS | [openquantumsafe.org](https://openquantumsafe.org/) (liboqs Getting Started, oqs-provider USAGE.md, oqs-demos) | Week 14 |
| IBM | "Developing with quantum-safe OpenSSL" | Week 14 |
| CycloneDX | [CBOM](https://cyclonedx.org/capabilities/cbom/), [IBM/CBOM](https://github.com/IBM/CBOM), [PQCA/sonar-cryptography](https://github.com/PQCA/sonar-cryptography) | Week 20 |
| AWS | [AWS Braket](https://aws.amazon.com/braket/) (Free Tier 1 sim-hour/month) | Optional |

---

*End of syllabus. Track progress in the repo README; treat every "Acceptance" line as the definition of done.*
