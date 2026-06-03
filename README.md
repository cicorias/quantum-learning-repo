# Quantum Software Engineering — 6-Month Curriculum

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Qiskit](https://img.shields.io/badge/Qiskit-2.x-6929C4.svg)](https://www.ibm.com/quantum/qiskit)
[![PennyLane](https://img.shields.io/badge/PennyLane-latest-0067C5.svg)](https://pennylane.ai/)
[![liboqs](https://img.shields.io/badge/liboqs-0.14.x-FF6600.svg)](https://openquantumsafe.org/)
[![NIST PQC](https://img.shields.io/badge/NIST_PQC-FIPS_203%2F204%2F205-002868.svg)](https://csrc.nist.gov/projects/post-quantum-cryptography)
[![IBM Cert](https://img.shields.io/badge/IBM-C1000--179-052FAD.svg)](https://www.ibm.com/training/certification/ibm-certified-quantum-computation-using-qiskit-v2x-developer-associate-C9008400)

> A graduate-level, self-paced syllabus that takes an expert software engineer from qubit math to commercial-grade quantum software, with a QML and quantum-safe security tilt — culminating in three portfolio capstones and the IBM **C1000-179** certification.

---

## 📚 Contents

| Document | Description |
|---|---|
| [`docs/00-curriculum.md`](docs/00-curriculum.md) | The full 25-week curriculum (Week 0 + 24 graded weeks): lessons, readings, labs, quizzes, deliverables, capstones, final exam, answer keys |
| [`docs/01-cert-ramp.md`](docs/01-cert-ramp.md) | Concise 2-week IBM C1000-179 certification ramp — exam facts, gap analysis, day-by-day plan, exam-day cheat sheet |
| [`docs/02-reading-list.md`](docs/02-reading-list.md) | Consolidated reading list (books, papers, standards) — extracted for quick reference |
| [`docs/03-resources.md`](docs/03-resources.md) | Courses, MOOCs, communities, tooling URLs — extracted for quick reference |
| [`assets/images/`](assets/images/) | Diagrams (curriculum map, repo layout, cert timeline) |

---

## 🎯 Outcomes

By the end of 6 months you will have:

- ✅ Implemented the canonical quantum algorithm zoo from scratch (Deutsch–Jozsa, Bernstein–Vazirani, Simon, QFT, QPE, Shor, Grover, amplitude estimation)
- ✅ Built and trained variational quantum algorithms (VQE, QAOA, VQCs, quantum kernels) in **Qiskit 2.x** and **PennyLane**
- ✅ Stood up post-quantum cryptography with **liboqs / oqs-provider / OpenSSL 3.5** including hybrid TLS handshakes
- ✅ Shipped **three portfolio-grade capstones**: QAOA portfolio optimizer, quantum-kernel fraud detector, PQC migration assessment tool with CycloneDX CBOM
- ✅ Earned the **IBM Certified Quantum Computation using Qiskit v2.X Developer – Associate** credential (exam C1000-179)
- ✅ Made at least one merged contribution to a quantum open-source project

---

## 🗺️ Curriculum Map

![Curriculum map](assets/images/curriculum-map.svg)

| Month | Theme | Weeks | Deliverables |
|---|---|---|---|
| 1 | Foundations | 1–4 | Bloch sphere, CHSH > 2.0, teleportation, density matrices |
| 2 | Core Algorithms | 5–8 | DJ/BV/Simon, QFT, QPE, Shor (N=15), Grover (4-qubit) |
| 3 | NISQ + QML | 9–12 | VQE (H₂), QAOA (MaxCut), barren plateaus, quantum kernels |
| 4 | PQC + Compilation | 13–16 | ML-KEM/ML-DSA, hybrid TLS, transpilation, QEC literacy |
| — | **Cert ramp** | 16–17 | **IBM C1000-179 earned** |
| 5 | Capstones | 17–20 | Portfolio QAOA · Fraud QML · PQC CBOM tool |
| 6 | Integration | 21–24 | Runtime mastery, OSS PR, final exam (50 Q), retrospective |

---

## ⏱️ Time Commitment

- **Total:** ~360 hours (15 hrs/week × 24 weeks) + ~8 hrs Week 0 + ~30 hrs cert ramp
- **Cadence:** weekday evenings (2 hrs) + weekend blocks (5 hrs)
- **Hard constraint:** every week ends with a committed deliverable

---

## 🧰 Stack

- **Languages:** Python 3.11+
- **Quantum SDKs:** Qiskit 2.x (primary), PennyLane (QML), with awareness of Cirq, Braket SDK, OpenQASM 3
- **Cloud QPUs:** IBM Quantum Platform (Open Plan — 10 min QPU / 28 days free), AWS Braket (1 sim-hour / month free)
- **PQC:** liboqs 0.14.x, oqs-provider 0.10.x, OpenSSL 3.5+, liboqs-python
- **Tooling:** Jupyter, VS Code, pytest, CycloneDX CBOM, PQCA sonar-cryptography

---

## 🚀 Quick Start

```bash
# Clone this curriculum
git clone <this-repo-url> quantum-learning
cd quantum-learning

# Read in order
open docs/00-curriculum.md      # start with Week 0 prerequisites
open docs/01-cert-ramp.md       # reference when you reach Weeks 16–17

# Then create your portfolio repo (separate from this curriculum)
mkdir ~/quantum-portfolio
cd ~/quantum-portfolio
# Initialize the structure documented in Week 0 of the curriculum
```

---

## 📖 How to Use This Repo

1. **Read [`docs/00-curriculum.md`](docs/00-curriculum.md) Week 0** first — set up the environment and take the diagnostic quiz
2. **Work weeks 1–24 in order** — each week is self-contained with explicit acceptance criteria
3. **At Week 16, switch to [`docs/01-cert-ramp.md`](docs/01-cert-ramp.md)** — sit the exam before starting capstones
4. **Track progress** in your own portfolio repo's README (template in Week 0)
5. **Use [`docs/02-reading-list.md`](docs/02-reading-list.md) and [`docs/03-resources.md`](docs/03-resources.md)** as quick-reference indices

---

## 🤝 Contributing

This is a personal study syllabus, but PRs that fix errors, add resources, or share completed-week notes are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## 📜 License

Curriculum content licensed under [Creative Commons Attribution-ShareAlike 4.0](LICENSE). Code samples in the curriculum are MIT-licensed.

---

## 🙏 Acknowledgments

Built on the freely available work of John Watrous (IBM Quantum Learning), Michael Nielsen & Isaac Chuang, John Preskill (Caltech Ph219), Umesh Vazirani (Berkeley CS191x), the Qiskit and PennyLane teams, the Open Quantum Safe project, and NIST's PQC standardization effort.
