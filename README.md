# Quantum Computing Projects — Quantum Error Correction (QEC)

This repository contains the quantum error correction (QEC) notebooks developed during my **B.Sc. in Physics** at the **Universidad de Alicante (UA)**, including the implementation and experimental benchmarking from my **B.Sc. Thesis** (*"Introducción a la Corrección Cuántica de Errores"*, **9.1/10 — Sobresaliente**, advised by Prof. Joaquín Fernández Rossier, June 2026).

All circuits are built with **Qiskit** and **Qiskit IBM Runtime**, covering ideal simulation, calibrated noisy simulation (`FakeFez`), and execution on real superconducting quantum hardware (`ibm_fez`).

---

## Repository Structure

### 1. B.Sc. Thesis — [`Quantum Error Correction/Thesis/`](./Quantum%20Error%20Correction/Thesis)
Implementation of 3-qubit and 9-qubit QEC codes using **mid-circuit measurements and classical feed-forward correction**, evaluated via **single-qubit quantum state tomography** ($X, Y, Z$ bases, $N = 8{,}192$ shots) on the test state $|\psi\rangle = R_y(\pi/3)|0\rangle = \frac{\sqrt{3}}{2}|0\rangle + \frac{1}{2}|1\rangle$:

| Notebook | Description |
| :--- | :--- |
| `Starting.ipynb` | Baseline state preparation and initial single-qubit tomography |
| `bitflip-correction-code-tomography.ipynb` | 3-qubit **bit-flip** code — ideal & noisy (`FakeFez`) simulation |
| `bit-flip-correction-code-tomography-real.ipynb` | 3-qubit **bit-flip** code — execution on real IBM Quantum hardware (`ibm_fez`) |
| `phaseflip-correction-code-tomography.ipynb` | 3-qubit **phase-flip** code — ideal & noisy (`FakeFez`) simulation |
| `phaseflip-correction-code-tomography-real.ipynb` | 3-qubit **phase-flip** code — execution on real IBM Quantum hardware (`ibm_fez`) |
| `Shor-correction-code-tomography.ipynb` | 9-qubit **Shor** code (17 active qubits incl. ancillas) — ideal & noisy (`FakeFez`) simulation |
| `Shor-correction-code-tomography-real.ipynb` | 9-qubit **Shor** code — execution on real IBM Quantum hardware (`ibm_fez`) |

#### Summary of Measured Fidelities ($F = \langle\psi|\rho|\psi\rangle$)

| Code | Ideal Simulation | Noisy (`FakeFez`) | Real Hardware (`ibm_fez`) |
| :--- | :---: | :---: | :---: |
| **3-qubit Bit-flip** | 0.993 | 0.967 | 0.905 |
| **3-qubit Phase-flip** | ~1.00 | 0.971 | 0.921 |
| **9-qubit Shor** | 0.992 | 0.923 | 0.567 |

*(The sharp drop in Shor's code on real hardware reflects SWAP routing overhead on the heavy-hex topology, mid-circuit measurement latency, and correlated crosstalk across 17 active qubits.)*

### 2. Introductory Notebook
- [`3-qubit-repetition-codes.ipynb`](./3-qubit-repetition-codes.ipynb) — Introductory implementation of 3-qubit bit-flip and phase-flip repetition codes with deterministic $X/Z$ error injection, CNOT parity decoding, and Toffoli (CCX) correction.

---

## Tech Stack

- **Frameworks:** Qiskit, Qiskit Aer, Qiskit IBM Runtime
- **Scientific Python:** NumPy, Matplotlib, Jupyter Notebook

---

## Getting Started

```bash
pip install qiskit qiskit-aer qiskit-ibm-runtime matplotlib pylatexenc
git clone https://github.com/davidgonzalezmolero7/quantum-computing-projects.git
cd quantum-computing-projects
```

> **Note:** Running the `*-real.ipynb` notebooks requires an IBM Quantum account configured via `QiskitRuntimeService`.

---

## About Me

I am a Physics graduate (Universidad de Alicante, 2026) and currently an **M.Sc. in Quantum Computing** student at **Universidad Autónoma de Madrid (UAM)**, focused on quantum error correction, noise modeling, quantum algorithms, and optimization.

- **Portfolio:** [davidgonzalezmolero7.github.io](https://davidgonzalezmolero7.github.io)
- **LinkedIn:** [linkedin.com/in/david-gonzález-molero](https://www.linkedin.com/in/david-gonz%C3%A1lez-molero)
