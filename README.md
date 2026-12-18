# Optimal Copy Dependence for Quantum Money with a Classical Oracle

**Liheng Ji** · Tsinghua University  
[jlh23@mails.tsinghua.edu.cn](mailto:jlh23@mails.tsinghua.edu.cn)

> **Draft under review by the author.** The author has not yet read the entire manuscript or independently verified every proof and citation. All claims are provisional. The author used OpenAI ChatGPT extensively to develop the questions, constructions and proofs, draft the text and write the verification code. See the disclosure on page 14.


[Read the full paper (PDF)](./quantum-money.pdf)

## Overview

We investigate the fundamental security limits of quantum money with coherent access to a classical Boolean verification oracle. We establish a universal copy-dependent counterfeiting bound and construct a scheme that asymptotically matches this bound in the oracle model.

## Main contributions

- **Universal counterfeiting bound:** A general attack against pure-state quantum money with exact, constant-query classical-oracle verification.
- **Matching construction:** For perfect completeness, the optimal counterfeiting probability scales as $\Theta(\min\{1,(c+1)(T+1)^2/2^n\})$, where $n$ is the number of qubits per note, $c$ is the number of genuine identical copies, and $T$ is the adversary's query budget.
- **General verification:** An extension to non-projective verification that accounts for completeness and the verifier's acceptance spectrum.
- **Oracle-model separation:** A copy-dependent separation between classical-oracle verification and direct quantum-reflection access on a fixed phase-state ensemble.

## Research status

This preliminary manuscript is publicly released to document the current research results. It has not been peer-reviewed, and its proofs remain subject to further independent verification and revision. The matching construction uses an exponential classical oracle table; an efficient standard-model instantiation remains open.

AI tools were extensively used in the development, analysis, and preparation of this manuscript.

## Citation

Liheng Ji. *Optimal Copy Dependence for Quantum Money with a Classical Oracle*. Preliminary manuscript, December 2026. https://github.com/jiliheng0123/quantum-money-classical-oracle
