# Reading List

> Quick-reference index of every book, paper, and standard cited in the [curriculum](00-curriculum.md). Use this when you need to pull a citation fast — full context is in the relevant week.

## Table of Contents
- [Books](#books)
- [Key Papers](#key-papers)
- [Standards & Government Documents](#standards--government-documents)
- [Weekly Mapping](#weekly-mapping)

---

## Books

| Author(s) | Title | Use For | Free? |
|---|---|---|---|
| Nielsen & Chuang | *Quantum Computation and Quantum Information* | Standard reference — chapters mapped weekly | ❌ |
| Mermin | *Quantum Computer Science* | CS-first treatment | ❌ |
| Hidary | *Quantum Computing: An Applied Approach* | Applied/practical | ❌ |
| Bernhardt | *Quantum Computing for Everyone* | Gentle intro | ❌ |
| Lipton & Regan | *Introduction to Quantum Algorithms via Linear Algebra* | Algorithms via LA | ❌ |
| Wong | *Introduction to Classical and Quantum Computing* | Modern survey | ✅ (PDF) |
| Kitaev, Shen & Vyalyi | *Classical and Quantum Computation* | Advanced theory | ❌ |
| Watrous | *The Theory of Quantum Information* | Reference | ✅ |
| de Wolf | *Quantum Computing: Lecture Notes* ([`arXiv:1907.09415`](https://arxiv.org/abs/1907.09415)) | Lecture notes | ✅ |

---

## Key Papers

### Algorithms

| Citation | Topic | Used In |
|---|---|---|
| Shor, [`arXiv:quant-ph/9508027`](https://arxiv.org/abs/quant-ph/9508027) | Polynomial-time factoring | Week 7 |
| Grover, [`arXiv:quant-ph/9605043`](https://arxiv.org/abs/quant-ph/9605043) | O(√N) search | Week 8 |
| Farhi, Goldstone & Gutmann, [`arXiv:1411.4028`](https://arxiv.org/abs/1411.4028) | QAOA | Weeks 10, 17 |
| Peruzzo et al., [*Nat Commun* 5:4213, 2014](https://www.nature.com/articles/ncomms5213) | VQE original | Week 9 |
| Harrow, Hassidim & Lloyd | HHL linear systems | Week 8 (literacy) |

### QML & NISQ

| Citation | Topic | Used In |
|---|---|---|
| Preskill, [`arXiv:1801.00862`](https://arxiv.org/abs/1801.00862) | NISQ era framing | Months 3, 5 |
| McClean et al., [`arXiv:1803.11173`](https://arxiv.org/abs/1803.11173) ([Nat Commun 9:4812](https://www.nature.com/articles/s41467-018-07090-4)) | Barren plateaus | Week 11 |
| Schuld & Killoran, [`arXiv:1803.07128`](https://arxiv.org/abs/1803.07128) ([PRL 122:040504](https://link.aps.org/doi/10.1103/PhysRevLett.122.040504)) | Feature Hilbert spaces | Weeks 11, 18 |
| Havlíček et al., [`arXiv:1804.11326`](https://arxiv.org/abs/1804.11326) ([*Nature* 567:209, 2019](https://www.nature.com/articles/s41586-019-0980-2)) | Quantum kernels | Weeks 12, 18, 19 |
| Cerezo et al., *Nat Rev Phys* 3:625, 2021 | VQA review | Weeks 11, 19 |
| Bharti et al., *Rev Mod Phys* 94:015004, 2022 | NISQ algorithms review | Reference |
| Liu, Arunachalam & Temme, *Nat Phys* 2021 | Rigorous QML speedup | Week 19 |
| Tilly et al. | VQE review | Week 9 |

### Cryptography

| Citation | Topic | Used In |
|---|---|---|
| Bernstein & Lange, *Nature* 549:188, 2017 | PQC survey | Week 13 |

### Finance

| Citation | Topic | Used In |
|---|---|---|
| Egger et al., IEEE TQE 2020 | Quantum computing for finance | Week 17 |

### QEC

| Citation | Topic | Used In |
|---|---|---|
| Bravyi et al., *Nature* 2024 | qLDPC high-threshold low-overhead | Week 16 |

---

## Standards & Government Documents

| Document | Date | URL |
|---|---|---|
| NIST **FIPS 203** (ML-KEM, ex-CRYSTALS-Kyber) | Finalized 13 Aug 2024 | [csrc.nist.gov/pubs/fips/203/final](https://csrc.nist.gov/pubs/fips/203/final) |
| NIST **FIPS 204** (ML-DSA, ex-CRYSTALS-Dilithium) | Finalized 13 Aug 2024 | [csrc.nist.gov/pubs/fips/204/final](https://csrc.nist.gov/pubs/fips/204/final) |
| NIST **FIPS 205** (SLH-DSA, ex-SPHINCS+) | Finalized 13 Aug 2024 | [csrc.nist.gov/pubs/fips/205/final](https://csrc.nist.gov/pubs/fips/205/final) |
| NIST **IR 8547** (Transition to PQC, Initial Public Draft) | 12 Nov 2024 | [csrc.nist.gov/pubs/ir/8547/ipd](https://csrc.nist.gov/pubs/ir/8547/ipd) |
| NSA **CNSA 2.0** (Commercial National Security Algorithm Suite 2.0) | Sept 2022 | Search NSA Cybersecurity Advisories |
| OMB **M-23-02** (Federal crypto inventory mandate) | 2022 | whitehouse.gov |
| Federal Register notice 2024-17956 | 14 Aug 2024 | FIPS 203/204/205 effective date |

---

## Weekly Mapping

| Week | Primary Readings |
|---|---|
| 0 | None (lab setup only) |
| 1 | N&C §2.1–2.2; Preskill Ch.2 §2.1–2.2; IBM "Single systems" |
| 2 | N&C §4.2; IBM "Quantum circuits" |
| 3 | N&C §1.3.6–1.3.7, §2.3; IBM "Entanglement in action"; Preskill Ch.2 §2.4 |
| 4 | N&C §2.4, §12.1.1; Preskill Ch.2 §2.3, §2.5 |
| 5 | N&C §1.4.3–1.4.4; IBM "Quantum query algorithms"; Preskill Ch.6 |
| 6 | N&C §5.1, §5.4.3; Preskill Ch.6; IBM "Phase estimation and factoring" |
| 7 | N&C §5.2, §5.3; Shor `quant-ph/9508027`; Preskill 2020 L15 |
| 8 | N&C §6.1–6.3; Grover `quant-ph/9605043`; HHL skim |
| 9 | Peruzzo VQE; Preskill `1801.00862`; Tilly VQE review |
| 10 | Farhi QAOA `1411.4028`; Qiskit Optimization docs |
| 11 | McClean barren plateaus `1803.11173`; Schuld & Killoran `1803.07128`; Cerezo VQA review |
| 12 | Havlíček `1804.11326`; PennyLane kernel methods |
| 13 | FIPS 203/204/205; NIST IR 8547; CNSA 2.0; IBM PQC course |
| 14 | OQS liboqs Getting Started + oqs-provider USAGE.md; IBM "quantum-safe OpenSSL" |
| 15 | Qiskit transpiler/OpenQASM 3/Aer docs |
| 16 | N&C §10.1–10.5; Preskill Ch.7; IBM "Foundations of QEC"; qLDPC review |
| 17 | Qiskit Finance Portfolio Optimization; Egger et al.; Farhi `1411.4028` |
| 18 | Havlíček `1804.11326`; Schuld & Killoran `1803.07128`; Qiskit ML `FidelityQuantumKernel` |
| 19 | Cerezo VQA review; Liu/Arunachalam/Temme rigorous QML |
| 20 | CycloneDX CBOM; IBM/CBOM; PQCA sonar-cryptography; NIST IR 8547 |
| 21 | Qiskit Runtime docs; IBM "Use a quantum computer today" |
| 22 | IBM Qiskit v2.X Developer Exam Guide |
| 23 | Qiskit/PennyLane CONTRIBUTING; PennyLane docs style |
| 24 | Final exam (no new readings) |
