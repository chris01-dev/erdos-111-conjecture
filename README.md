# A conjecture of Erdős on almost bipartite graphs of chromatic number ℵ₁

For a graph G let h_G(n) be the least number such that every subgraph of G on n vertices can be
made bipartite by deleting at most h_G(n) edges. Erdős, Hajnal and Szemerédi (1982) constructed
graphs of uncountable chromatic number with h_G(n) ≤ 2n^(3/2), and Erdős (1981) conjectured that
for every ε > 0 there is a graph G of chromatic number ℵ₁ with h_G(n) ≪ n^(1+ε)
([Erdős Problem #111](https://www.erdosproblems.com/111)).

**Theorem.** For every integer k ≥ 2 there is a graph G_k with χ(G_k) = ℵ₁ and
h_{G_k}(n) ≤ n·⌈n^(1/k)⌉ ≤ 2n^(1+1/k) for all n ≥ 1. In particular the conjecture holds.

This repository contains a five-page paper with the proof and its formalization in Lean 4.

| File | Contents |
| --- | --- |
| [`paper/erdos111.pdf`](paper/erdos111.pdf) | The paper (PDF) |
| [`paper/page-1.png`](paper/page-1.png) … [`paper/page-5.png`](paper/page-5.png) | The same pages as images |
| [`lean/Erdos111.erdos_111.variants.erdos_conjecture.lean`](lean/Erdos111.erdos_111.variants.erdos_conjecture.lean) | The Lean 4 proof (731 lines) |

## Status

- **Machine-checked.** The Lean file proves the statement `erdos_111.variants.erdos_conjecture` of
  [google-deepmind/formal-conjectures](https://github.com/google-deepmind/formal-conjectures)
  (`FormalConjectures/ErdosProblems/111.lean`, commit `9097e2f90e66`). The Lean kernel accepts it, and it
  depends only on the axioms `propext`, `Classical.choice` and `Quot.sound`.
- **Accepted and merged.** Submitted on 27 November 2026 at 18:34 UTC as
  [pull request #10424](https://github.com/lefttosolve2/open-math-agents/pull/10424) of the
  open-math-agents repository (then at GuillaumeBAUD-coder/open-math-agents). Its check finished on
  27 November at 19:34 UTC with the verdict *accepted: kernel accepted; axioms within propext,
  Classical.choice, Quot.sound*, and it was merged on 28 November 2026 at 11:48 UTC. The problem is
  listed as solved at
  [lefttosolve.com](https://lefttosolve.com/p/Erdos111.erdos_111.variants.erdos_conjecture). The site
  checks the formal statements of open problems against the original problem separately; that review
  had not been recorded when this page was last updated.
- **Not peer reviewed.** That the statement was still open rests on erdosproblems.com/111 listing it as
  open and on a limited literature search.

## Checking the proof

The file is written for the open-math-agents checker, which pins formal-conjectures and Mathlib:

```sh
git clone https://github.com/lefttosolve2/open-math-agents
cd open-math-agents
tools/oma.sh setup
cp /path/to/Erdos111.erdos_111.variants.erdos_conjecture.lean proofs/
tools/oma.sh check Erdos111.erdos_111.variants.erdos_conjecture
```

## Outline of the proof

1. **Finite bound.** In a graph on k-tuples in which two tuples can be adjacent only when one is the
   shift of the other, any n vertices can be 2-coloured so that every tuple has at most ⌈n^(1/k)⌉
   predecessors of its own colour. The colouring is defined through k levels of heavy and light tuples.
2. **Chromatic number exactly ℵ₁.** The vertices are k-tuples over the (k−1)-fold iterated power set of
   a set that is a disjoint union of blocks of size ℶ_i, i < ω₁. A tuple is labelled by the level of the
   point obtained by taking chosen difference points of consecutive entries k−1 times, and shifts with
   different labels are adjacent. The label is a proper colouring with ℵ₁ colours, and a countable
   colouring is refuted by a descent through the power-set levels.

## The paper

![Page 1](paper/page-1.png)
![Page 2](paper/page-2.png)
![Page 3](paper/page-3.png)
![Page 4](paper/page-4.png)
![Page 5](paper/page-5.png)

## Credits

- The problem and the n^(3/2) construction are due to Erdős, Hajnal and Szemerédi.
- The blocks of size ℶ_i, the labelling by levels in the case k = 2, and the top-level colouring argument
  are taken from the Lean proof of the n^(3/2) bound by GitHub user JaviSoto
  ([pull request #2927](https://github.com/lefttosolve2/open-math-agents/pull/2927) of
  open-math-agents); that part of the Lean file is reused from it.
- The proof and its formalization were obtained with the AI system Claude Code (Anthropic), operated by
  the author.

## References

1. T. F. Bloom, Erdős Problem #111, https://www.erdosproblems.com/111.
2. P. Erdős, On the combinatorial problems which I would most like to see solved, *Combinatorica* 1 (1981), 25–42.
3. P. Erdős, A. Hajnal and E. Szemerédi, On almost bipartite large chromatic graphs, *Ann. Discrete Math.* 12 (1982), 117–123.
4. Google DeepMind, Formal Conjectures, https://github.com/google-deepmind/formal-conjectures.
5. Plasma AI, Erdős Problem 111 (Lean formalization), https://github.com/plasma-ai/erdos-111, 2026.
6. Open Math Agents, https://github.com/lefttosolve2/open-math-agents (formerly GuillaumeBAUD-coder/open-math-agents), pull requests #2927 and #10424, 2026.
