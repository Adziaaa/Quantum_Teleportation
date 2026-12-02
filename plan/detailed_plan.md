# Quantum Teleportation — Detailed Project Plan

**Team:** 2 people  
**Approach:** Divide independent tasks, then integrate and review together. The project is organized by work packages rather than a fixed calendar. Build on concepts you already know and revisit theory when it is needed for implementation or analysis.

---

## Part 1 — Standard teleportation protocol

**Goal:** Implement the standard one-qubit teleportation protocol.

### Actions
1. Review the teleportation material in Lecture 2.5, Section 3.7 and Lab 2.5.
2. Prepare a Bell pair shared by Alice and Bob.
3. Prepare an input qubit, initially using simple test states and then
   \(|\psi\rangle = \alpha|0\rangle + \beta|1\rangle\).
4. Implement Alice's CNOT and Hadamard operations.
5. Measure Alice's two qubits in the computational basis.
6. Implement Bob's conditional correction.
7. Compare Bob's final state with the input state.

### Suggested task split
- **Person 1:** Bell-pair preparation and mathematical verification.
- **Person 2:** Alice's circuit and measurement implementation.
- **Together:** Integrate the code and verify the output.

### Deliverables
- Working basic teleportation circuit.
- Explanation of the protocol.
- Initial verification that Bob's corrected state matches the input.

---

## Part 2 — Bell-measurement outcomes, Pauli byproducts and feedforward

**Goal:** Track and verify every Bell-measurement outcome.

### Actions
1. List the four possible measurement outcomes: 00, 01, 10 and 11.
2. Derive Bob's uncorrected state for each outcome.
3. Identify the corresponding Pauli byproduct.
4. Implement the classical feedforward logic.
5. Test each branch separately, rather than relying only on an aggregate result.
6. Check the corrected output against the original input state.

A common convention gives the byproducts \(I, X, Z, XZ\) for outcomes 00, 01, 10 and 11 respectively. The correction is the inverse (equal to the same Pauli up to global phase). Verify the mapping against the bit order and circuit convention in your implementation.

### Suggested task split
- **Person 1:** Derive and document the four measurement branches.
- **Person 2:** Implement the branch-dependent corrections and tests.
- **Together:** Compare the derivation with the simulator's bit-order convention.

### Deliverables
- Four individually verified measurement branches.
- Byproduct and correction mapping.
- Tests confirming that corrections recover the input state.

---

## Part 3 — General states, measurements and tomography

**Goal:** Verify teleportation for general qubit states and reconstruct the output state.

### Actions
1. Test \(|0\rangle\), \(|1\rangle\), \(|+\rangle\) and \(|-\rangle\).
2. Test a superposition with complex amplitudes.
3. Implement measurements in:
   - **Z basis:** computational basis.
   - **X basis:** rotate with a Hadamard before measuring in Z.
   - **Y basis:** apply the appropriate basis rotation before measuring in Z.
4. Implement one-qubit state tomography using measurements in X, Y and Z.
5. Reconstruct Bob's density matrix from measurement results.
6. Compare the reconstructed state with the original input.
7. Write unit tests for state preparation, measurement probabilities, reconstruction and teleportation fidelity.

For a pure input state and reconstructed output density matrix \(\rho_B\), calculate:

\[
F = \langle\psi|\rho_B|\psi\rangle.
\]

### Suggested task split
- **Person 1:** Input states and X/Y/Z measurement routines.
- **Person 2:** Tomography and unit tests.
- **Together:** Check reconstructed density matrices and fidelity calculations.

### Deliverables
- General one-qubit teleportation.
- X, Y and Z measurement routines.
- Tomography implementation.
- Unit tests covering the main protocol and verification steps.

---

## Part 4 — Latency and noisy entanglement

**Goal:** Measure how delay and imperfect entanglement affect teleportation fidelity.

### Experiment A — Latency and dephasing
1. Add a delay between Alice's measurement and Bob's correction.
2. Apply dephasing noise during that delay.
3. Run several delay values or dephasing strengths.
4. Calculate fidelity for each setting.
5. Plot fidelity against delay or noise strength.
6. Explain the observed trend.

### Experiment B — Noisy Bell pair
1. Prepare an ideal Bell pair.
2. Apply depolarizing noise to the Bell pair.
3. Run teleportation and calculate fidelity.
4. Repeat with amplitude damping.
5. Compare both noise models with the ideal Bell-pair baseline.
6. Plot and explain the results.

### Suggested task split
- **Person 1:** Latency and dephasing experiment.
- **Person 2:** Depolarizing noise and amplitude damping.
- **Together:** Check that noise is applied at the intended point and compare plots.

### Deliverables
- Reproducible latency and noise experiments.
- Fidelity results and plots.
- Recorded noise parameters and explanations of the observed effects.

---

## Part 5 — Multiple-qubit teleportation and classical communication

**Goal:** Extend teleportation and demonstrate why Bob needs Alice's classical measurement results.

### Part A — Multiple-qubit teleportation
1. Extend the protocol to two qubits.
2. Test independent input qubits and, if practical, an entangled two-qubit input.
3. Track the Pauli correction required for each teleported qubit.
4. Apply the corrections and verify the final state.
5. Compare the extra operations and measurement outcomes with the one-qubit protocol.

### Part B — Omit Bob's corrections
1. Run the protocol without applying Bob's corrections.
2. Reconstruct Bob's state conditioned on each Alice measurement outcome.
3. Average over Alice's outcomes.
4. Compare the conditional states with the averaged state and the original input.
5. Explain why Bob cannot recover the original state without the classical information.

For the standard protocol with equally likely outcomes, the uncorrected average is expected to be:

\[
\rho_B^{\mathrm{avg}}
= \frac{1}{4}\sum_{m=0}^{3} P_m\rho P_m^\dagger
= \frac{I}{2},
\]

where \(P_m\) are the four Pauli byproducts. Check the outcome probabilities and conventions in your implementation.

### Suggested task split
- **Person 1:** Multiple-qubit extension and correction tracking.
- **Person 2:** Conditional states, averaged state and tomography without corrections.
- **Together:** Explain the role of classical communication.

### Deliverables
- Verified two-qubit teleportation.
- Comparison of conditional and averaged states.
- Explanation of why classical communication is essential.

---

## Part 6 — T-gate teleportation using a magic state

**Goal:** Implement magic-state injection and compare it with direct T-gate application.

### Actions
1. Review Lecture 3.2, Section 2 and Lab 2.5, focusing on magic-state injection.
2. Prepare the magic state:

\[
|A\rangle = T|+\rangle
= \frac{|0\rangle + e^{i\pi/4}|1\rangle}{\sqrt{2}}.
\]

3. Implement the T-gate injection circuit.
4. Track both possible measurement branches.
5. Implement the required branch-dependent correction or feedforward.
6. Compare the output with directly applying T to the same input state.
7. Introduce noise into magic-state preparation.
8. Measure fidelity and compare noisy resource injection with direct T-gate application.

Derive the branch correction from the exact circuit and gate convention used in your implementation.

### Suggested task split
- **Person 1:** Magic-state preparation and injection circuit.
- **Person 2:** Direct T-gate baseline and output verification.
- **Together:** Verify both measurement branches and run the noisy-resource comparison.

### Deliverables
- Working T-gate injection.
- Verification of both measurement branches.
- Ideal comparison with direct T-gate application.
- Analysis of noisy magic-state preparation.

---

## Part 7 — Report writing, integration and final review

**Goal:** Produce a clear report that connects the implementation, verification and experimental analysis.

Build the report outline early and add notes, equations, plots and results as each project part is completed. Then combine and review the full report.

### Suggested report structure
1. Introduction and project objectives
2. Theoretical background
3. Standard teleportation implementation
4. Bell-measurement outcomes, Pauli byproducts and feedforward
5. General qubit states, X/Y/Z measurements and tomography
6. Unit tests and verification
7. Latency and dephasing experiment
8. Depolarizing noise and amplitude damping
9. Multiple-qubit teleportation
10. Omitted corrections and classical communication
11. T-gate teleportation using a magic state
12. Results and discussion
13. Conclusion

### Suggested division of the first draft
- **Person 1:** Introduction/theory, Pauli byproducts, noise experiments and their analysis.
- **Person 2:** Standard implementation, tomography/unit tests and multiple-qubit implementation.
- **Together:** Classical communication, T-gate injection, overall discussion and conclusion.

Both people should read and understand every section. The division is for drafting efficiency, not separate ownership of the material.

### Include
- Circuit diagrams and relevant equations.
- Experimental setup and noise parameters.
- Fidelity tables and plots.
- Explanations of each measurement branch.
- Interpretation of results, limitations and unexpected behavior.
- References to course resources and relevant literature.

### Final code review
- Run all unit tests from a clean, reproducible setup.
- Recheck all four standard teleportation branches.
- Recheck both T-gate injection branches.
- Verify that noise is applied in the correct place.
- Check fidelity calculations and tomography.
- Remove duplicated or unused code.
- Confirm that saved plots can be reproduced.

### Final report review
- Check equations, notation and circuit diagrams.
- Confirm that graphs match the final code output.
- Check that each experiment explains what was changed, what was measured and what was observed.
- Verify that conclusions follow from the results.
- Check citations, grammar and formatting.
- Read the entire report from beginning to end together.

### Understanding check
Each person should be able to explain:
- How the Bell pair enables teleportation.
- What each measurement outcome does to Bob's state.
- Why the Pauli correction is needed.
- How tomography verifies the output.
- How delay and noise affect fidelity.
- Why classical communication is necessary.
- How magic-state injection implements the T gate.

### Deliverables
- Complete report reviewed by both team members.
- Reproducible code and experiments.
- Final plots, results and supporting materials.

---

## Team workflow

Use this routine for each work session:

1. **Plan together:** agree on the goal and split independent tasks.
2. **Implement in parallel:** work on separate tasks with agreed interfaces.
3. **Integrate:** combine code and run experiments.
4. **Review:** check each other's code, calculations and results.
5. **Document:** save plots, parameters, findings and remaining issues.

### Team working practices
- Use one shared Git repository and separate branches for independent work.
- Agree on function inputs and outputs before implementing in parallel.
- Commit working code regularly.
- Keep a shared folder for plots, experiment settings and report notes.
- Record random seeds and noise parameters where relevant.
- Review each other's work; both team members should understand the full project.

## Main resources

- Lecture 2.5, Section 3.7 and Lab 2.5 — teleportation and magic-state injection.
- Lecture 3.2, Section 2 — teleportation, measurement-based computation and measurement branches.
- *Quantum Teleportation* — Wikipedia.
- Bennett et al., *Physical Review Letters* 70, 1895 (1993).
- IBM Quantum Learning — Quantum Teleportation.
