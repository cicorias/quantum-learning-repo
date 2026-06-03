# Resources

> Courses, MOOCs, communities, tooling URLs — extracted for quick reference. Full context in the [curriculum](00-curriculum.md).

## Table of Contents
- [Courses & MOOCs](#courses--moocs)
- [Documentation](#documentation)
- [Tooling](#tooling)
- [Practice & Certification](#practice--certification)
- [Communities](#communities)
- [Datasets & Demos](#datasets--demos)

---

## Courses & MOOCs

### IBM Quantum Learning *(free, the spine of this curriculum)*

| Course | Author | Used In |
|---|---|---|
| [Basics of quantum information](https://learning.quantum.ibm.com/course/basics-of-quantum-information) | Watrous | Weeks 1–3 |
| [Fundamentals of quantum algorithms](https://learning.quantum.ibm.com/course/fundamentals-of-quantum-algorithms) | Watrous | Weeks 5–8 |
| [General formulation of quantum information](https://learning.quantum.ibm.com/course/general-formulation-of-quantum-information) | Watrous | Week 4 |
| [Foundations of quantum error correction](https://learning.quantum.ibm.com/course/foundations-of-quantum-error-correction) | Watrous | Week 16 |
| [Practical Introduction to Quantum-Safe Cryptography](https://learning.quantum.ibm.com/course/practical-introduction-to-quantum-safe-cryptography) | IBM | Week 13 |
| Use a quantum computer today | IBM | Week 21 |
| Quantum Diagonalization Algorithms | IBM | Reference |
| Qiskit 101 / 102 | IBM | Reference |

### IBM Qiskit Global Summer School

| Year | Theme | Repo |
|---|---|---|
| 2025 | Past, Present & Future | [github.com/qiskit-community/qgss-2025](https://github.com/qiskit-community/qgss-2025) |
| 2025 | Lecture notes | [github.com/qiskit-community/qgss-2025-lecture-notes](https://github.com/qiskit-community/qgss-2025-lecture-notes) |

### Xanadu / PennyLane

| Resource | URL |
|---|---|
| PennyLane Codebook (Foundations of Quantum Computing) | [pennylane.ai/codebook/learning-paths/foundations-of-quantum-computing](https://pennylane.ai/codebook/learning-paths/foundations-of-quantum-computing) |
| PennyLane Fundamentals | [pennylane.ai/codebook/pennylane-fundamentals](https://pennylane.ai/codebook/pennylane-fundamentals) |
| Foundations of Quantum Algorithms (incl. Shor) | [pennylane.ai/codebook/learning-paths/introduction-to-quantum-algorithms](https://pennylane.ai/codebook/learning-paths/introduction-to-quantum-algorithms/) |
| PennyLane Demos | [pennylane.ai/qml/demonstrations.html](https://pennylane.ai/qml/demonstrations.html) |
| QHack tutorials | [qhack.ai](https://qhack.ai/) |

### Academic

| Course | Institution | URL |
|---|---|---|
| 18.435J / 8.370 *Quantum Computation* | MIT OCW | [ocw.mit.edu](https://ocw.mit.edu/courses/8-370-quantum-computation-and-information-spring-2003/) |
| 8.370x / 8.371x *Quantum Information Science I & II* | MITx / Aram Harrow | edX |
| CS191x *Quantum Mechanics and Quantum Computation* | UC Berkeley / Vazirani | [YouTube playlist](https://www.youtube.com/playlist?list=PLDAjb_zu5aoFazE31_8yT0OfzsTcmvAVg) |
| Ph219 / CS219 lecture notes | Caltech / Preskill | [theory.caltech.edu/~preskill/ph219](http://theory.caltech.edu/~preskill/ph219/) |
| Ph219 2020 lecture videos | Caltech / Preskill | YouTube |

---

## Documentation

### Qiskit 2.x

| Topic | URL |
|---|---|
| Migration guide v1 → v2 | [quantum.cloud.ibm.com/docs/migration-guides/qiskit-2.0](https://quantum.cloud.ibm.com/docs/migration-guides/qiskit-2.0) |
| V2 primitives | [quantum.cloud.ibm.com/docs/en/guides/v2-primitives](https://quantum.cloud.ibm.com/docs/en/guides/v2-primitives) |
| Get started with primitives | [docs.quantum.ibm.com/guides/get-started-with-primitives](https://docs.quantum.ibm.com/guides/get-started-with-primitives) |
| Transpiler API | [quantum.cloud.ibm.com/docs/en/api/qiskit/transpiler](https://quantum.cloud.ibm.com/docs/en/api/qiskit/transpiler) |
| Intro to transpilation | [quantum.cloud.ibm.com/docs/en/guides/transpile](https://quantum.cloud.ibm.com/docs/en/guides/transpile) |
| `qiskit.qasm3` | [docs.quantum.ibm.com/api/qiskit/qasm3](https://docs.quantum.ibm.com/api/qiskit/qasm3) |
| IBM Quantum Platform | [quantum.cloud.ibm.com](https://quantum.cloud.ibm.com) |

### PQC / Crypto

| Topic | URL |
|---|---|
| Open Quantum Safe project | [openquantumsafe.org](https://openquantumsafe.org/) |
| liboqs | [github.com/open-quantum-safe/liboqs](https://github.com/open-quantum-safe/liboqs) |
| oqs-provider | [github.com/open-quantum-safe/oqs-provider](https://github.com/open-quantum-safe/oqs-provider) |
| CycloneDX CBOM | [cyclonedx.org/capabilities/cbom](https://cyclonedx.org/capabilities/cbom/) |
| IBM CBOM repo | [github.com/IBM/CBOM](https://github.com/IBM/CBOM) |
| PQCA sonar-cryptography | [github.com/PQCA/sonar-cryptography](https://github.com/PQCA/sonar-cryptography) |
| OQS interop test server | [test.openquantumsafe.org](https://test.openquantumsafe.org/) |

### Other Vendors *(reference / breadth)*

| Vendor | URL | Notes |
|---|---|---|
| AWS Braket | [aws.amazon.com/braket](https://aws.amazon.com/braket/) | 1 sim-hour/month free |
| AWS Braket Getting Started | [aws.amazon.com/braket/getting-started](https://aws.amazon.com/braket/getting-started/) | — |
| IonQ docs | docs.ionq.com | Trapped-ion |
| QuEra docs | docs.quera.com | Neutral-atom |
| Microsoft Azure Quantum / Q# | learn.microsoft.com/azure/quantum | Deprioritized |

---

## Tooling

| Tool | Version | Purpose |
|---|---|---|
| Python | 3.11+ | All notebooks |
| Qiskit | ~=2.0 | Primary SDK |
| qiskit-ibm-runtime | latest | Cloud QPU access |
| qiskit-aer | latest | Local simulator |
| PennyLane | latest | QML / differentiable |
| pennylane-lightning | latest | Fast simulator |
| liboqs | 0.14.x (Jul 2025) | PQC primitives (C) |
| oqs-provider | 0.10.x (Jul 2025) | OpenSSL provider |
| OpenSSL | 3.5+ | Native ML-KEM/ML-DSA |
| liboqs-python | latest | Python PQC bindings |
| CycloneDX CLI | latest | CBOM generation |
| pytest | latest | Acceptance tests |
| JupyterLab | latest | Notebooks |
| VS Code + Python + Jupyter ext. | latest | IDE |

---

## Practice & Certification

| Resource | URL |
|---|---|
| IBM Certification page (C9008400) | [ibm.com/training/certification/.../C9008400](https://www.ibm.com/training/certification/ibm-certified-quantum-computation-using-qiskit-v2x-developer-associate-C9008400) |
| Pearson VUE IBM page | [pearsonvue.com/us/en/ibm](https://www.pearsonvue.com/us/en/ibm.html) |
| Pearson VUE Test Center FAQs | [pearsonvue.com/us/en/ibm/faqs-for-ibm-exams-delivered-in-test-centers.html](https://www.pearsonvue.com/us/en/ibm/faqs-for-ibm-exams-delivered-in-test-centers.html) |
| IBM $100 voucher | [emarketplace1.pearsonvue.com/p/IBM100](https://emarketplace1.pearsonvue.com/p/IBM100) |
| IBM Quantum cert blog | [ibm.com/quantum/blog/qiskit-v2x-developer-certification](https://www.ibm.com/quantum/blog/qiskit-v2x-developer-certification) |
| Schrodinteq passer blog | [schrodinteq.github.io/ibm-cert-quantum-exam-v2x](https://schrodinteq.github.io/ibm-cert-quantum-exam-v2x/) |
| Schrodinteq sample test Part 1 | [schrodinteq.github.io/ibmcertsamplev2x01](https://schrodinteq.github.io/ibmcertsamplev2x01/) |
| Schrodinteq sample test Part 2 | [schrodinteq.github.io/ibmcertsamplev2x02](https://schrodinteq.github.io/ibmcertsamplev2x02/) |
| ppalme cert review | [ppalme.wordpress.com/.../qiskit-developer-certification-2-0](https://ppalme.wordpress.com/2025/11/06/qiskit-developer-certification-2-0-a-comprehensive-review-of-core-competencies-and-learning-resources/) |
| Udemy practice exams | [udemy.com/course/ibm-certified-quantum-computation-qiskit-v2x-practice-exams](https://www.udemy.com/course/ibm-certified-quantum-computation-qiskit-v2x-practice-exams/) |
| Exam guide (PDF, third-party hosted) | [scribd.com/document/909459255](https://www.scribd.com/document/909459255/Qiskit-Developer-Exam) |

---

## Communities

| Community | URL | Purpose |
|---|---|---|
| Qiskit Slack | qisk.it/slack | General + `#qiskit-cert-exam` channel |
| Unitary Fund Discord | [discord.gg/unitary-fund](https://discord.gg/unitary-fund) | QML, mitigation |
| PennyLane discussion | [discuss.pennylane.ai](https://discuss.pennylane.ai/) | PennyLane Q&A |
| r/QuantumComputing | [reddit.com/r/QuantumComputing](https://reddit.com/r/QuantumComputing) | Broad |
| Quantum Computing Stack Exchange | [quantumcomputing.stackexchange.com](https://quantumcomputing.stackexchange.com/) | Technical Q&A |
| QOSF | [qosf.org](https://qosf.org/) | Open-source mentorship |

---

## Datasets & Demos

| Resource | Use |
|---|---|
| `sklearn.datasets.make_moons` | Week 12 QML toy |
| Kaggle credit-card fraud | Week 18 fraud capstone (use balanced subsample) |
| Historical asset returns CSV | Week 17 portfolio optimization |
| PennyLane demo gallery | Throughout Month 3 |
| Qiskit Optimization tutorials | Week 10, Week 17 |
| Qiskit Finance tutorials | Week 17 |
| Qiskit Nature tutorials (VQE for chemistry) | Week 9 |
