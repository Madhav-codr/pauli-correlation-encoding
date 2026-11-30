# pauli-correlation-encoding
Implemented Pauli Correlation Encoding using QAOA

## Overview

Pauli Correlation Encoding (PCE) is a quantum encoding technique that represents classical binary optimization variables using expectation values of multi-qubit Pauli operators rather than assigning one physical qubit to each variable.

Traditional QAOA implementations generally require one qubit per binary variable. PCE aims to reduce this requirement by encoding multiple classical variables into Pauli correlations between a smaller number of qubits.

This approach explores how quantum resources can be used more efficiently when solving combinatorial optimization problems.

## Mathematical Background

### 1. Pauli Correlation Encoding

Consider a parameterized quantum state:

\[
|\psi(\theta)\rangle
\]

Each classical binary variable \(x_i\) is represented using the sign of the expectation value of an associated Pauli operator \(P_i\):

\[
x_i = \operatorname{sgn}(\langle P_i\rangle)
\]

where

\[
\langle P_i\rangle =
\langle\psi(\theta)|P_i|\psi(\theta)\rangle
\]

Here, \(P_i\) is a multi-qubit Pauli string constructed using tensor products of Pauli matrices \(X\), \(Y\), and \(Z\), along with identity operators \(I\).

### 2. Qubit Compression

For two-body Pauli correlations (\(k=2\)), the encoding capacity using three mutually commuting Pauli-string subsets is:

\[
m = 3\binom{n}{2}
\]

where:
- \(m\) = Number of classical binary variables.
- \(n\) = Number of physical qubits.
- \(k\) = Number of qubits involved in each Pauli correlation.

Therefore, the number of qubits required is:

\[
n =
\left\lceil
\frac{1+\sqrt{1+\frac{8m}{3}}}{2}
\right\rceil
\]

This gives a quadratic encoding capacity in the number of physical qubits, allowing polynomial compression of the classical problem representation.

### 3. Optimization Objective

For a Max-Cut problem defined on a graph \(G=(V,E)\), the objective is to partition the vertices into two sets such that the number of edges connecting the sets is maximized.

The relaxed PCE loss function uses the expectation values of the encoded Pauli operators:

\[
\mathcal{L} =
\sum_{(i,j)\in E}
w_{ij}
\tanh(\alpha\langle P_i\rangle)
\tanh(\alpha\langle P_j\rangle)
+
\mathcal{L}^{(\mathrm{reg})}
\]

The regularization term helps the optimization process produce expectation values closer to binary assignments.

## Implementation Workflow

The implementation follows the PCE-based quantum optimization workflow:

1. **Problem Formulation:** Represent the Max-Cut problem as a graph with vertices and edges.
2. **Pauli Encoding:** Construct multi-qubit Pauli strings to encode classical binary variables.
3. **Circuit Construction:** Prepare a parameterized quantum circuit to generate the variational quantum state.
4. **Expectation Value Estimation:** Evaluate the expectation values of the encoded Pauli operators.
5. **Classical Optimization:** Optimize the circuit parameters using a classical optimization algorithm.
6. **Solution Decoding:** Convert the optimized expectation values back into classical binary assignments and recover the graph partition.

## Technologies Used

- Python
- Qiskit
- NumPy
- SciPy
- NetworkX
- Matplotlib

## Key Concepts Explored

- Quantum Approximate Optimization Algorithm (QAOA)
- Pauli Correlation Encoding
- Multi-body Pauli correlations
- Variational quantum circuits
- Quantum-classical hybrid optimization
- Sparse Pauli operators
- Expectation value estimation
- Combinatorial optimization

## Future Scope

- Investigating higher-order Pauli correlations.
- Comparing PCE with conventional qubit-per-variable encodings.
- Studying circuit depth and gate requirements under different encoding strategies.
- Evaluating optimization performance under realistic quantum noise.
- Exploring applications of PCE to other combinatorial optimization problems.
