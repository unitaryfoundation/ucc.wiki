# UCC H2 2025 Priorities

These are high-level themes and focus areas for July–December 2025. Not a commitment to deliver every item and priorities may shift as resourcing and findings evolve.  

## At-a-glance

| Initiative | Goal | H2 Outcome (target) | Where |
|---|---|---|---|
| Hardware-Optimized Compilation | Optimize for specific backends with HW-aware passes | Show ≥ vendor-default performance on ≥1 non-superconducting modality with a selected benchmark | [unitaryfoundation/ucc](https://github.com/unitaryfoundation/ucc) |
| Community Growth & Engagement | Build a home for compiler contributors | Weekly community calls, launch rolling bounties, publish whitepaper (arXiv) | GH / Discord / Docs |
| Tooling, Benchmarking & Maintenance | Improve DX; keep performance competitive | Expand benchmarks (noise/layout/dynamic circuits), prototype HW characterization format ([ucc-hw](https://github.com/unitaryfoundation/ucc-hw))| [unitaryfoundation/ucc-bench](https://github.com/unitaryfoundation/ucc-bench) |
| Early Fault-Tolerance (FT) Support | Support early FT research | Correlated noise models in `ucc-ft`; 3–5 FT example circuits | [unitaryfoundation/ucc-ft](https://github.com/unitaryfoundation/ucc-ft) |

---

## 1) Hardware-Optimized Compilation

**Why**  
Reduce friction for developers switching between hardware platforms by compiling with target-aware optimizations.

**What we’ll do**
- Select a benchmark and ≥1 non-superconducting hardware modality.
- Define an interface for hardware-specific info (connectivity, native gates, noise).
- Implement custom HW-aware passes and/or integrate existing libraries.
- Benchmark on real hardware or high-fidelity simulation to validate gains.

**What success looks like (H2)**
- For the chosen benchmark, UCC ≥ vendor default on the target backend (agreed metric: depth, error rate, or task observable).
- Reproducible scripts with baselines: vendor default vs. UCC default vs. UCC + HW-aware.

---

## 2) Community Growth & Engagement

**Why**  
Sustain velocity through contributors, shared practice, and clear entry points.

**What we’ll do**
- Host regular community calls (publish notes and action items).
- Launch rolling bounties for new passes/optimizations.
- Publish a UCC whitepaper to the arXiv for discoverability and citability.
- Collaborate on ecosystem challenges (IR exchange and HW characterization formats).

**What success looks like (H2)**
- Monthly community calls, 5+ unique external PRs, whitepaper pre-print available.

---

## 3) Tooling, Benchmarking & Maintenance

**Why**  
Make the effects of passes obvious, keep compile times reasonable, and broaden coverage.

**What we’ll do**
- Expand benchmarks: correlated noise models, placement/layout, dynamic circuits.
- Tackle tech debt and stabilize core APIs. **<-- let's be more specific here**
- Prototype hardware characterization format and use in HW-aware initiative and benchmarks

**<-- Are we focusing on characterization (i.e. an active process we initiate on HW) or specification (a set of metrics the HW vendor agrees to regularly update?**

**What success looks like (H2)**
- Benchmark suite includes noise/layout/dynamic cases; compile-time overhead tracked and within acceptable bounds

---

## 4) Early Fault-Tolerance (FT) Support

**Why**  
Provide primitives and examples for researchers working toward early FT.

**What we’ll do**
- Enhance `ucc-ft` with physically motivated, correlated noise models and alternative FT definitions.
- Publish example circuits and use cases that drive FT-compiler design choices.

**What success looks like (H2)**
- Correlated noise models supported; 3–5 example FT circuits with docs.