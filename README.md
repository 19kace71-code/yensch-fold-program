# Yensch Fold Program
A carry-aware fold automaton for `3n+1` (a testable certificate program)

**What this is:** Not a proof — a method you can falsify.
- Fold length `L(n)=v2(3n+1)`; macro `T(n)=(3n+1)/2^{L(n)}` (odd→odd).
- Build a finite, carry-aware automaton (odd residue mod `2^k` + short `L`-history).
- Edges = **extendable** W-fold segments; weight `w = log2(n_W) − log2(n_0)`.
- Compute **maximum cycle mean** μ (Karp). If μ/W < 0 ⇒ bounded Lyapunov ψ ⇒ uniform drift on this abstraction.

**Included:**
- `LICENSE` (MIT)
- `notebooks/01_fold_automaton_demo.ipynb` — a *small, reproducible* run (fast).
- `data/tiny_edges_mod1024_W5.csv` — tiny edge list produced by the same settings.

### Minimal experiment (what the notebook does)
- State = `(odd residue mod 2^10, L_{-1})` with `L` capped at `6+` (keeps it tiny).
- Window `W=5` folds, **extendable** (we compute `n_{W+1}`).
- Samples: 4,000 odd starts.
- We build the graph, compute SCC-like in-degree filtering, and estimate the **max cycle mean** on the core.

### Interpreting the result
- `mu_step = mu_window / W < 0` ⇒ bounded Lyapunov on this abstraction (uniform drift).
- `mu_step ≈ log2(3/2) ≈ 0.585` ⇒ still admits weak-fold cycles; need richer carry context.

**Open question:** how to encode **2-adic carry** so long runs of `L=1` become *impossible* in the finite automaton?

---
## Reproduce
Open `notebooks/01_fold_automaton_demo.ipynb` and run all cells.
