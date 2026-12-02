# QAOA for the Travelling Salesman Problem (4 Cities)

A Python implementation of the **Quantum Approximate Optimization Algorithm (QAOA)** applied to the **Travelling Salesman Problem (TSP)** on a 4-city instance. The QAOA circuit is built with **Qiskit** and executed on the **Qiskit Aer simulator**, then compared against a classical solver built with **Google OR-Tools**.

---

## Overview

TSP asks for the shortest closed tour that visits every city exactly once. It is NP-hard, which makes it a common benchmark for quantum optimization algorithms.

This project:

1. Encodes the 4-city TSP as a QUBO with a one-hot binary encoding (16 qubits).
2. Converts the QUBO into an Ising Hamiltonian made of Z and ZZ terms.
3. Builds a parametrized QAOA circuit (cost layer + mixer layer) in Qiskit.
4. Optimizes the circuit parameters with COBYLA, running the circuit on `AerSimulator`.
5. Samples the optimized circuit, decodes valid tours, and picks the best one.
6. Solves the same instance classically with OR-Tools and compares the routes and execution times.
7. Visualizes both solutions on the city graph.
   

<img width="5456" height="3420" alt="qaoa_schematic" src="https://github.com/user-attachments/assets/921d9d7d-aeaa-41ea-ad8e-9ec4e2bc6999" />

