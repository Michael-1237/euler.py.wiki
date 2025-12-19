# VQLS-style solver for an implicit Euler step (FLRW toy system)

This repo demonstrates how to reformulate a forward-Euler whiteboard update into an **implicit Euler linear system** and solve each time-step using a **VQE-style variational loop** (often called **VQLS: Variational Quantum Linear Solver**).

> ⚠️ This is a pedagogical demo using **2 qubits** and **statevector simulation** to compute the cost exactly. On real hardware you would estimate the same quantities with measurements (Pauli expectation values + overlap/Hadamard tests).

---

## 1) forward Euler update in matrix form:

\[
y_{n+1} = (I + \Delta t\,A_n)\,y_n,
\qquad
y_n = \begin{pmatrix}\rho_n\\ H_n\\ 1\end{pmatrix}.
\]

With the (linearized) matrix:

\[
A_n=
\begin{pmatrix}
-3H_n(1+w) & 0 & 0\\[4pt]
-\frac{\kappa}{6}(1+3w) & -H_n & \frac{\Lambda}{3}\\[8pt]
0&0&0
\end{pmatrix}.
\]

---

## 2) Why implicit Euler (to get a linear system)

VQLS is designed for solving **linear systems** \(Ax=b\). Forward Euler is just a multiply.

Implicit Euler (freezing \(A_n\) at step \(n\)) gives:

\[
y_{n+1} = y_n + \Delta t\,A_n\,y_{n+1}
\quad\Rightarrow\quad
(I-\Delta t\,A_n)\,y_{n+1}=y_n.
\]

Define:

\[
A := I-\Delta t\,A_n,\quad x := y_{n+1},\quad b := y_n,
\]

so we have the standard linear system:

\[
A x = b.
\]

---

## 3) Quantum encoding: why 4 amplitudes (2 qubits)

Our classical vector has length \(N=3\). Amplitude encoding needs length \(2^n\), so:

\[
n=\lceil \log_2 N\rceil = \lceil \log_2 3\rceil = 2,\quad 2^n=4.
\]

Pad vectors:

\[
x_4=\begin{pmatrix}\rho_{n+1}\\H_{n+1}\\1\\0\end{pmatrix},
\qquad
b_4=\begin{pmatrix}\rho_n\\H_n\\1\\0\end{pmatrix}.
\]

Embed the matrix without changing the original 3D problem:

\[
A_4=
\begin{pmatrix}
A_3 & 0\\
0 & 1
\end{pmatrix}.
\]

**Basis ordering used in the code:** the 4 amplitudes correspond to \(|00\rangle,|01\rangle,|10\rangle,|11\rangle\) (Qiskit’s statevector indexing matches this for 2 qubits when interpreted as \(|q_1 q_0\rangle\)).

---

## 4) VQLS-style objective (cost)

We want \(A|x\rangle \propto |b\rangle\) (proportional because quantum states are normalized).

A scale-invariant “alignment” cost is:

\[
C(\theta)=1-\frac{|\langle b|A|x(\theta)\rangle|^2}{\|A|x(\theta)\rangle\|^2}
\in [0,1].
\]

- \(C(\theta)=0\) means \(A|x(\theta)\rangle\) is perfectly aligned with \(|b\rangle\).
- \(C(\theta)>0\) measures “how wrong” the current guess is.

We prepare \(|x(\theta)\rangle\) with an ansatz circuit \(U(\theta)\) (here `EfficientSU2`).

---

## 5) What the code does

For each time-step:
1. Build the implicit matrix \(A_3 = I-\Delta tA_n\), then embed to \(A_4\).
2. Build and normalize the RHS state \(|b\rangle\) from \((\rho_n,H_n,1,0)\).
3. Choose an ansatz \(|x(\theta)\rangle\) on 2 qubits.
4. Evaluate the cost \(C(\theta)\) by statevector simulation.
5. Use a classical optimizer (SciPy COBYLA if available) to minimize \(C(\theta)\).
6. Decode \(\rho_{n+1},H_{n+1}\) from the optimized amplitudes by fixing the scale so that the “constant slot” equals 1.
7. Plot \(\rho(t)\), \(H(t)\), and cost per step. Optionally compare against the classical solve.

---

## 6) Install and run

```bash
pip install qiskit numpy matplotlib
pip install scipy   # optional but recommended
python vqls_implicit_euler.py
