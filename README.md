# Direct Collapsing Reductions for Sparse-Input Linear Hashes

**Mingyi Chen** · Tsinghua University · [chenming22@mails.tsinghua.edu.cn](mailto:chenming22@mails.tsinghua.edu.cn)

[Main paper (main.pdf)](./main.pdf) · [Undergraduate thesis (Chinese)](./materials/Mingyi_Chen_Undergraduate_Thesis.pdf) · [Defense slides](./materials/Mingyi_Chen_Undergraduate_Thesis.pdf)

The main paper proves the collapsing security of the plain syndrome hash under decisional Learning Parity with Noise (LPN). I obtained the direct reduction and its explicit loss independently of Anthropic, whose *Crypto Notes* report the same result.

## Development of the reduction

My June 2026 thesis and defense slides are the early work mentioned in the [acknowledgments](./main.pdf). The January and October dates below come from my account on page 1 of the main paper.

- **January 26, 2026.** I began discussing the construction of collapsing hash functions from LPN with Professor Yilei Chen.
- **June 2026.** [Thesis §§4.2–4.4](./materials/Mingyi_Chen_Undergraduate_Thesis.pdf) and [slide 9](./materials/Mingyi_Chen_Undergraduate_Thesis_Slides.pdf) present the phase-based reduction. For a fixed digest, the secret contributes only a global phase, while averaging over a uniform challenge gives complete dephasing. Slides 11 and 13 explain why the additive error $2\sqrt{\tau\beta m}$ limits the parameters for standard collapsing. Here $\beta m$ is the weight bound denoted by $W$ in the main paper.
- **October 2026.** With assistance from ChatGPT, I derived the explicit multiplicative loss using signed recovery. I discussed the reduction and its loss with Professor Chen on **October 29, 2026**.

## Relation to concurrent work

For $h_M(z)=M E(z)$ with a uniform binary matrix $M$, an efficient injective encoding $E$ of Hamming weight at most $W$, and LPN noise rate $\tau$, [Corollary 4.1 of the main paper](./main.pdf) gives the loss factor

$$
C_g=\left(\frac{2}{(1-2\tau)^2}-1\right)^W.
$$

Anthropic’s [*Crypto Notes*, Note 12, Section E, Theorem 3](https://github.com/anthropics/crypto-notes/blob/a9d52cd52f439085d5bcb306a8c318cd258878e9/notes/000012-pq-zcash/notes/recursion/unreduced-lattice-folds.md#L756-L838) gives the same reduction and loss in this setting, with $(\mu,w)=(\tau,W)$. The [initial commit](https://github.com/anthropics/crypto-notes/commit/a9d52cd52f439085d5bcb306a8c318cd258878e9) is dated December 22, 2026 (UTC).

The note leaves the optimality of the loss open. Section 4 of the main paper studies this question within the **universal single-shot recovery model**. Theorem 4.3 gives the exact minimum recovery cost on the full one-hot product domain. Under its stated parameter conditions, Theorem 4.6 gives an asymptotically matching lower bound for negligible recovery error. With high probability over $M$, the bound holds simultaneously for every digest.
