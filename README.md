# Conformal risk control for black-box LLM routing over static program-analysis graphs

**Nicholas Michael Kloster**

Compact local open-weight models can estimate a zero-logprob black-box LLM's decision uncertainty, steer frozen larger local and commercial cloud models upward at inference time without weight edits, and bound free-form and multi-turn claim error. This standalone paper repository provides the compiled manuscript ([`paper.pdf`](./paper.pdf)), LaTeX source ([`paper/paper.tex`](./paper/paper.tex)), publication figures ([`figures/`](./figures/)), and standalone 18-result machine-checked `SymPy` proof packet ([`verify_proof_packet.py`](./verify_proof_packet.py)).

> **Full Reproducibility Archive, Raw Telemetry, Visual Storyboard, & Agent Playbook:** All raw per-item model JSONL logs, benchmark suites (`598` code unit tests + `300` algorithmic items), exact Ollama SHA-256 model digests, sanitized execution and pre-registration logs, the 9-stop visual storyboard (`STORYBOARD.md`), and the zero-dependency raw reproducer (`reproduce_results.py`) live in the companion research archive: **[`Operational-Metacognition-Research`](https://github.com/Nicholas-Michael-Kloster/Operational-Metacognition-Research)**.

---

## Abstract

Black-box large language models (LLMs) are increasingly orchestrated through multi-model routers to balance accuracy, latency, and query cost, yet deployed systems lack finite-sample risk guarantees when target interfaces withhold token log-probabilities. Existing routing heuristics and single-model uncertainty scores provide no distribution-free risk bounds behind opaque endpoints, degrade strong target models when correlated smaller models outvote or distract them, and ignore static dependency structure across generated claims. This paper presents a conformal risk-control, selective routing, and inference-time steering framework that governs frozen black-box LLMs using compact local open-weight models and static program-analysis claim graphs without reading target log-probabilities or editing internal weights. The framework combines dual-pass box-constrained Capped-Tsallis bandpass routing, out-of-fold meta-labeled no-trade gating, capacitated Edmonds-Karp claim flowgraph min-cuts, Cooper-Harvey-Kennedy dominator taint quarantine, and simultaneous multi-family entity collision. Under finite-sample exchangeability for split-conformal sets and deterministic telescoping updates for online adaptive inference, we establish machine-checked symbolic guarantees covering marginal risk control, upstream single-expert recovery, zero-lineage no-trade error-enrichment odds thresholds, competence-weighted cross-family collateral reduction, blind-spot separation, exponential fake-entity collision decay, behavioral code quotienting, super-additive peer excess margins, and orthogonal weight non-identifiability, paired with formal counterexamples demonstrating assumption necessity.

---

## Architecture and Empirical Figures

![Fig. 1: Five-stage conformal risk-controlled black-box LLM routing architecture](./figures/fig1_architecture_workflow.png)

![Fig. 2: Simultaneous multi-family entity collision and static claim-graph workflow](./figures/fig2_static_claim_graph_workflow.png)

![Fig. 3: Blind gemma4:26b choice-set tomography across solo rungs and Pass 1 bandpass routing](./figures/fig3_upstream_bandpass_routing.png)

![Fig. 4: Meta-labeled no-trade upward steering and query cost foveation](./figures/fig4_notrade_upward_steering.png)

![Fig. 5: Split-conformal claim filtering and multi-turn dominator taint quarantine](./figures/fig5_conformal_claim_and_graph_taint.png)

---

## Repository Layout and One-Command Proof Verification

```text
conformal-llm-routing/
├── paper.pdf                # Compiled single-column research article (zero LaTeX warnings)
├── paper/paper.tex          # Complete LaTeX manuscript source
├── figures/                 # 300-DPI architecture, graph workflow, and empirical figures (Figs. 1-5)
├── scripts/                 # Deterministic figure generator (generate_figures.py)
├── verify_proof_packet.py   # Standalone SymPy proof verifier (18/18 results = 0 symbolic residual)
├── evidence/                # Cryptographically hashed proof packet receipt (proof_packet_receipt.json)
├── CITATION.cff             # ScholarlyArticle + companion archive citation metadata
├── LICENSE                  # CC-BY-4.0 (manuscript & figures) + MIT (verification scripts)
└── SHA384SUMS.txt           # Full-repository SHA-384 integrity manifest
```

```bash
# 1. Verify all 18 formal results to exact 0 symbolic residual in SymPy (zero hardcoded paths)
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
