# Optimal Copy Dependence for Quantum Money with a Classical Oracle

**Preliminary manuscript — December 18, 2026**

## Abstract

We investigate the fundamental security limits of quantum money with coherent access to a classical verification oracle. We establish a universal copy-dependent counterfeiting bound and construct a quantum money scheme that asymptotically matches this bound.

Our results characterize the optimal trade-off between the number of genuine banknotes, the number of oracle queries, and the probability of successful counterfeiting. They also demonstrate an intrinsic separation between classical-oracle and direct quantum-reflection models of quantum money.

## Main Contributions

- **Universal counterfeiting bound.** We establish a general attack against quantum money schemes with exact, constant-query classical-oracle verification.

- ** Matching construction.** We construct a scheme achieving the optimal counterfeiting probability
  $\Theta\left(\min\left\{1,\frac{(c+1)(T+1)^2}{2^n}\right\}\right)$,
  where $n$ is the number of qubits per banknote, $c$ is the number of genuine copies, and $T$ is the adversary's oracle query budget.

- **General verification.** We extend the analysis to non-projective verification and characterize the dependence on the verifier's acceptance spectrum.

- **Oracle-model separation.** We identify a fundamental difference between classical-oracle verification and direct quantum-reflection access.

## Manuscript

[Read the full paper (PDF)](./quantum-money.pdf)

## Research Status

This manuscript is publicly released to document the current research results and establish a record of their disclosure.

The manuscript has not been peer-reviewed, and its technical proofs remain subject to further independent verification and revision. The construction is established in the classical-oracle model; a standard-model instantiation remains open.

AI tools were extensively used in the development, analysis, and preparation of this manuscript.
