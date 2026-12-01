# Quantum Teleportation

## Goal
Implement standard teleportation, explicitly track the byproduct Paulis from Bell-measurement outcomes, and verify the teleportation via tomography. Explore the impact of latency and noisy entanglement.

## Tasks
- Prepare Bell pairs and implement the basic quantum teleportation protocol.
- Verify the byproduct Paulis from Bell-measurement outcomes and implement feedforward to correct them.
- Teleport a general 1-qubit state and implement measurement in the $X$, $Y$, and $Z$ bases.
- Write a 1-qubit tomography protocol to reconstruct the teleported state and unit tests to verify the teleportation.
- Add a delay between the measurement and correction and add dephasing noise during that delay. Analyze how this affects the fidelity of teleportation.
- Degrade the Bell pair with depolarizing noise or amplitude damping before teleportation. Analyze how this affects the fidelity of teleportation.
- Extend your protocol and analysis to the teleportation of multiple qubits.
- Omit Bob’s corrections and reconstruct his state after averaging over Alice’s measurement outcomes. Compare with the states conditioned on each outcome and explain why classical communication is necessary.
- Implement teleportation of a $T$ gate using a magic-state resource. Verify both measurement branches and compare its sensitivity to noisy resource preparation with applying the gate directly.

## Resources
- Lecture 2.5, Section 3.7, and Lab 2.5, especially teleportation and magic-state injection.
- Lecture 3.2, Section 2, for teleportation, measurement-based computation, and checking every measurement branch.
- [Quantum Teleportation - Wikipedia](https://en.wikipedia.org/wiki/Quantum_teleportation)
- [Bennett et al., Physical Review Letters 70, 1895 (1993)](https://journals.aps.org/prl/pdf/10.1103/PhysRevLett.70.1895)
- [IBM Quantum Learning: Quantum Teleportation](https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/entanglement-in-action/quantum-teleportation)