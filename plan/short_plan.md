# Quantum Teleportation — Project Plan

**Team:** 2 people

## Project parts

| Part | Focus | Main outcome |
|---|---|---|
| **1. Protocol foundation** | Bell-pair preparation and standard teleportation | Working basic teleportation circuit |
| **2. Measurement outcomes and corrections** | Bell-measurement branches, Pauli byproducts and feedforward | All four branches verified |
| **3. General states and verification** | General input states, X/Y/Z measurements, tomography and unit tests | Reconstructed output state and verified fidelity |
| **4. Noise experiments** | Latency, dephasing, depolarizing noise and amplitude damping | Fidelity results and comparison plots |
| **5. Protocol extensions** | Multiple-qubit teleportation and omitted corrections | Conditional and averaged states; explanation of classical communication |
| **6. Magic-state injection** | T-gate teleportation, both measurement branches and noisy resources | Comparison with direct T-gate application |
| **7. Report and final review** | Write, combine, verify and proofread the report | Reproducible code, results and final report |

## Team workflow

- Plan each work session together and split independent tasks.
- Agree on shared function interfaces before coding in parallel.
- Integrate and test together; review each other's work.
- Save results, plots and notes as each part is completed.
- Use Git branches and commit working versions regularly.
- Both team members should understand the full implementation and report.

## Report structure

1. Introduction and objectives
2. Theory and standard teleportation
3. Bell-measurement outcomes, Pauli byproducts and feedforward
4. General states, X/Y/Z measurements and tomography
5. Unit tests and verification
6. Latency, dephasing and noisy entanglement
7. Multiple-qubit teleportation
8. Omitted corrections and classical communication
9. T-gate teleportation with a magic state
10. Results, discussion and conclusion

## Final checklist

- [ ] Basic teleportation works
- [ ] All four measurement branches are verified
- [ ] Feedforward corrections work
- [ ] General one-qubit states are teleported
- [ ] X, Y and Z measurements work
- [ ] Tomography and unit tests are implemented
- [ ] Latency and dephasing are analyzed
- [ ] Depolarizing noise and amplitude damping are analyzed
- [ ] Multiple-qubit teleportation is tested
- [ ] Conditional and averaged states without corrections are compared
- [ ] T-gate injection and both branches are verified
- [ ] Noisy magic-state preparation is compared with direct T-gate application
- [ ] Report is reviewed by both team members
- [ ] Final code and results are reproducible

**Working principle:** implement → verify → introduce noise → extend → analyze → report.
