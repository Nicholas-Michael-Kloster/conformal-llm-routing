# Conformal risk control for black-box LLM routing over static program-analysis graphs

**Nicholas Michael Kloster**

Small local open-weight models can estimate a zero-logprob black-box LLM's decision uncertainty, steer frozen larger targets upward across five distinct architectures at inference time without weight edits, and bound free-form and multi-turn claim risk. This repository provides the formal research article ([`paper.pdf`](./paper.pdf)), LaTeX source ([`paper/paper.tex`](./paper/paper.tex)), publication figures, and fifteen-result machine-checked `SymPy` proof verifier ([`verify_proof_packet.py`](./verify_proof_packet.py)) uniting selective multi-model routing (`0.13 ms` dual-pass box-constrained bandpass projection and meta-labeled no-trade gating), static program-analysis claim graphs (capacitated Edmonds-Karp flow min-cuts and Cooper-Harvey-Kennedy dominator taint quarantine), and multi-family conformal risk control.

---

## Abstract

Black-box large language models (LLMs) are increasingly orchestrated through multi-model routers to balance accuracy, latency, and query cost, yet deployed systems lack finite-sample risk guarantees when target interfaces withhold token log-probabilities. Existing routing heuristics and single-model uncertainty scores provide no distribution-free risk bounds behind opaque endpoints, degrade strong target models when correlated smaller models outvote or distract them, and ignore static dependency structure across generated claims. This paper presents a conformal risk-control, selective routing, and inference-time steering framework that governs frozen black-box LLMs using compact local open-weight models and static program-analysis claim graphs without reading target log-probabilities or editing internal weights. The framework combines dual-pass box-constrained Capped-Tsallis bandpass routing, out-of-fold meta-labeled no-trade gating, capacitated Edmonds-Karp claim flowgraph min-cuts, Cooper-Harvey-Kennedy dominator taint quarantine, and simultaneous multi-family entity collision. Under finite-sample exchangeability for split-conformal sets and deterministic telescoping updates for online adaptive inference, we establish fifteen machine-checked symbolic guarantees covering marginal risk control, upstream single-expert recovery, zero-lineage no-trade error-enrichment odds thresholds, competence-weighted cross-family collateral reduction, blind-spot separation, exponential fake-entity collision decay, and orthogonal weight non-identifiability, paired with nine counterexamples demonstrating assumption necessity. Experiments across seven benchmarks, fifteen local open-weight models spanning eight vendor families, and two live proprietary closed-weight cloud endpoints (`gemini-3.5-flash-lite` and `gemini-3-flash-preview`) show that our router predicts zero-logprob 26B target errors at **`0.9917` AUROC**, outperforms solo 12B on blind 26B agreement (**`93.0%` versus `92.5%`**) while reducing probability-simplex error by **`53.9%`**, lifts live zero-logprob 26B accuracy on 300 hard algorithmic queries from **`53.7%` to `70.7%`** (**`+51` net rescues**, McNemar **`p = 4.27e-11`**, versus `-1` same-family), and with competence-weighted cross-family pooling lifts five architectures on a matched 90-query slice at **`50.0%` silent gating**: closed-cloud **`gemini-3.5-flash-lite`** (**`86.7%` to `96.7%`**, `10:1`, `p = 0.0117`), Google **`gemma4:26b`** (**`58.9%` to `81.1%`**, `23:3`, Brier **`-53.6%`**), and three zero-lineage non-Google targets (Alibaba 30B Sparse MoE, Mistral 8B Dense, and non-Transformer NVIDIA Mamba-2 4B SSM) with **`57` rescues and `0` collateral losses** (Holm **`p <= 2.4e-4`**), while raising free-form claim $F_1$ from **`0.602` to `0.881`** and curtailing multi-turn error propagation by **`83.3%` to `100.0%`** at **`0.13 ms`** median router CPU latency.

---

## Architecture and Empirical Results

![Fig. 1: Five-stage conformal risk-controlled black-box LLM routing architecture](./figures/fig1_architecture_workflow.png)

![Fig. 2: Simultaneous multi-family entity collision and static claim-graph workflow](./figures/fig2_static_claim_graph_workflow.png)

![Fig. 3: Blind gemma4:26b choice-set tomography across solo rungs and Pass 1 bandpass routing](./figures/fig3_upstream_bandpass_routing.png)

![Fig. 4: Meta-labeled no-trade upward steering and query cost foveation](./figures/fig4_notrade_upward_steering.png)

![Fig. 5: Split-conformal claim filtering and multi-turn dominator taint quarantine](./figures/fig5_conformal_claim_and_graph_taint.png)

---

## Repository Layout and One-Command Verification

```text
conformal-llm-routing/
├── paper.pdf                # Compiled single-column research article (zero LaTeX warnings)
├── paper/paper.tex          # Complete LaTeX manuscript source (Figures 1-5, Listings 1-3, Tables 1-7)
├── figures/                 # 300-DPI architecture, graph workflow, and empirical figures (Figs. 1-5)
├── scripts/                 # Deterministic figure generator (generate_figures.py)
├── verify_proof_packet.py   # Machine-checked SymPy proof verifier (15/15 results = 0 symbolic residual)
├── evidence/                # Cryptographically hashed proof packet receipt (proof_packet_receipt.json)
├── CITATION.cff             # ScholarlyArticle + companion software citation metadata
├── LICENSE                  # CC-BY-4.0 (manuscript & figures) + MIT (verification scripts)
└── SHA384SUMS.txt           # Full-repository SHA-384 integrity manifest
```

```bash
# 1. Verify all 15 formal results to exact 0 symbolic residual in SymPy
python3 verify_proof_packet.py

# 2. Recompile paper.pdf from LaTeX source
cd paper && pdflatex -interaction=nonstopmode -halt-on-error paper.tex && pdflatex -interaction=nonstopmode -halt-on-error paper.tex && cp paper.pdf ../paper.pdf && rm -f *.aux *.log *.out && cd ..

# 3. Verify cryptographic SHA-384 integrity of every file in this repository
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

**Scope:** Open-access advisory computational research (`measurement != evidence != belief update != action`, `advisory_only=True`, `clinical_action_authorized=False`, `cure_claim=False`, `wet_lab_validation_required=True`, `sentience_claimed=False`, `zoe_clone_claimed=False`, `l5_agi_qualified=False`, `decompilation_of_W_QKV_claimed=False`, `external_actions=0`).
