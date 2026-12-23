# Conformal risk control for black-box LLM routing over static program-analysis graphs

**Nicholas Michael Kloster**

Compact local open-weight models can estimate a zero-logprob black-box LLM's decision uncertainty, steer frozen larger local and commercial cloud models upward at inference time without weight edits, and bound free-form and multi-turn claim error. This standalone paper repository provides the compiled manuscript ([`paper.pdf`](./paper.pdf), `v1.4.0`), LaTeX source ([`paper/paper.tex`](./paper/paper.tex)), publication figures ([`figures/`](./figures/), including the Halbwachs-style modular verification wrapper and weak-bisimulation quotient), and standalone 19-result machine-checked `SymPy` proof packet ([`verify_proof_packet.py`](./verify_proof_packet.py)).

> **Full Reproducibility Archive, Raw Telemetry, Visual Storyboard, & Agent Playbook:** All raw per-item model JSONL logs, benchmark suites (`598` executable code unit tests + `300` algorithmic items), exact Ollama SHA-256 model digests, sanitized execution and pre-registration logs, the 10-stop visual storyboard (`STORYBOARD.md`), and the zero-dependency raw reproducer (`reproduce_results.py`) live in the companion research archive: **[`Operational-Metacognition-Research`](https://github.com/Nicholas-Michael-Kloster/Operational-Metacognition-Research)** (`v2.5.0`).

---

## Abstract

Black-box large language models (LLMs) are widely routed across multi-model pipelines, yet deployed routers lack finite-sample risk guarantees when target APIs withhold token log-probabilities. Uncalibrated heuristics degrade strong targets when correlated smaller models outvote them and ignore static dependency structure across generated claims. We present a conformal risk-control, selective routing, and inference-time steering architecture that governs frozen black-box LLMs via compact local open-weight models and static program-analysis claim graphs without reading target log-probabilities or modifying weights. The system combines dual-pass Capped-Tsallis bandpass routing, meta-labeled no-trade gating, Edmonds-Karp claim flowgraph min-cuts, Cooper-Harvey-Kennedy dominator taint quarantine, simultaneous multi-family entity collision, and a six-state reactive control kernel verified by past-time synchronous observers. Nineteen machine-checked symbolic proofs establish marginal risk control, upstream single-expert recovery, zero-lineage enrichment odds thresholds, fake-entity collision decay, orthogonal weight non-identifiability, and modular kernel safety with a three-state weak-bisimulation quotient, paired with nine counterexamples. Across eight benchmarks, sixteen local models (nine vendor families), and four commercial cloud endpoints (Google Cloud and DeepSeek Cloud), the router predicts zero-logprob 26B errors at 0.9917 AUROC, lifts live 26B accuracy on 300 hard queries from 53.7% to 70.7% (+51 rescues, p = 4.27e-11, versus -1 same-family), transfers across five zero-lineage local architectures at 81:0 rescues (450 queries, 50.0% silent), steers two commercial cloud providers at 32:2 (270 queries, p = 6.94e-8, tracking hidden reasoning tokens at rho = +0.4557), separates gated witness hints (4:3) from un-gated code dumps (2:7) on 60 executable Python tasks (598 sandbox tests) while documenting the competence-gap boundary where cross-cloud peers restore 60.0% silence and 0.847 to 0.896 error AUROC, raises free-form claim F1 from 0.602 to 0.881, and cuts multi-turn error latching by 83.3% to 100.0% at 0.13 ms router CPU latency.

---

## Architecture, Formal Verification, and Empirical Figures

![Fig. 1: Five-stage conformal risk-controlled black-box LLM routing architecture](./figures/fig1_architecture_workflow.png)

![Fig. 2: Simultaneous multi-family entity collision and static claim-graph workflow](./figures/fig2_static_claim_graph_workflow.png)

![Fig. 3: Modular verification wrapper and 6-to-3 weak-bisimulation safety automaton](./figures/fig6_halbwachs_reactive_verification.png)

![Fig. 4: Blind gemma4:26b choice-set tomography across solo rungs and Pass 1 bandpass routing](./figures/fig3_upstream_bandpass_routing.png)

![Fig. 5: Meta-labeled no-trade upward steering and query cost foveation](./figures/fig4_notrade_upward_steering.png)

![Fig. 6: Split-conformal claim filtering and multi-turn dominator taint quarantine](./figures/fig5_conformal_claim_and_graph_taint.png)

---

## Repository Layout and One-Command Proof Verification

```text
conformal-llm-routing/
├── paper.pdf                # Compiled single-column research article (v1.4.0, 0 LaTeX warnings)
├── paper/paper.tex          # Complete LaTeX manuscript source
├── figures/                 # 300-DPI architecture, observer automaton, and empirical figures
├── scripts/                 # Deterministic figure generator (generate_figures.py)
├── verify_proof_packet.py   # Standalone SymPy proof verifier (19/19 results = 0 symbolic residual)
├── evidence/                # Cryptographically hashed proof packet receipt (proof_packet_receipt.json)
├── CITATION.cff             # ScholarlyArticle + companion archive citation metadata
├── LICENSE                  # CC-BY-4.0 (manuscript & figures) + MIT (verification scripts)
└── SHA384SUMS.txt           # Full-repository SHA-384 integrity manifest
```

```bash
# 1. Verify all 19 formal results to exact 0 symbolic residual in SymPy (zero hardcoded paths)
python3 verify_proof_packet.py

# 2. Verify cryptographic SHA-384 integrity of every file in this repository
sha384sum -c SHA384SUMS.txt
```

---

## Citation

```bibtex
@misc{kloster2026conformal_routing,
  author       = {Kloster, Nicholas Michael},
  title        = {Conformal risk control for black-box LLM routing over static program-analysis graphs},
  year         = {2026},
  month        = dec,
  howpublished = {Preprint},
  url          = {https://github.com/Nicholas-Michael-Kloster/conformal-llm-routing}
}
```

**Scope:** Open-access computational machine learning research (`measurement != evidence != belief update != action`). As proven in Theorem 1 ($\lim_{n \to \infty} \gamma_{\text{ID}} = 0$), input-output queries cannot recover raw internal weight matrices $(W_Q, W_K, W_V)$; all methods are advisory reliability tools with no clinical, diagnostic, or autonomous-actuation claims.
