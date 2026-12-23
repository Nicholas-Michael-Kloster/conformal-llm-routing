# Conformal risk control for black-box LLM routing over static program-analysis graphs

**Nicholas Michael Kloster**

Compact local open-weight models can estimate a zero-logprob black-box LLM's decision uncertainty, steer frozen larger local and commercial cloud models upward at inference time without weight edits, and bound free-form and multi-turn claim error. This self-contained research and forensic reproduction repository bundles the formal paper ([`paper.pdf`](./paper.pdf)), LaTeX source ([`paper/paper.tex`](./paper/paper.tex)), visual step-by-step storyboard with animated GIFs and live session captures ([`STORYBOARD.md`](./STORYBOARD.md)), 18 machine-checked `SymPy` proofs ([`verify_proof_packet.py`](./verify_proof_packet.py)), all raw per-item benchmark and model telemetry logs ([`data/`](./data/)), exact Ollama SHA-256 model digests ([`models/MODEL_MANIFEST.json`](./models/MODEL_MANIFEST.json)), sanitized execution and pre-registration logs ([`logs/`](./logs/)), an agent-executable step-by-step reproduction playbook ([`REPRODUCE.md`](./REPRODUCE.md)), and a zero-dependency independent reproducer ([`reproduce_results.py`](./reproduce_results.py)).

> **Prefer a visual walkthrough first?** Start at **[`STORYBOARD.md`](./STORYBOARD.md)** for the 9-stop visual trail (animated math GIFs, live terminal recordings, ASCII breakdowns, plot twists, and verify-it-yourself commands). For an AI-agent executable audit prompt, open **[`REPRODUCE.md`](./REPRODUCE.md)**.

---

## 60-Second Independent Verification (Zero API Keys, Zero GPU)

Any researcher, skeptical reviewer, or AI coding agent can verify every theorem, raw per-item p-value, and SHA-384 digest directly from a clean checkout without trusting pre-computed summary tables:

```bash
git clone https://github.com/Nicholas-Michael-Kloster/conformal-llm-routing.git
cd conformal-llm-routing

# 1. Machine-check all 18 symbolic proofs to exact 0 residual in SymPy + verify bundled SHA-384 receipts
python3 verify_proof_packet.py

# 2. Independently recompute every table, flip count, McNemar p, Counterexample F9 Fisher p,
#    and execute all 60/60 (598 assertions) reference Python code solutions in an isolated -I sandbox
python3 reproduce_results.py

# 3. Verify SHA-384 integrity of every file in this repository
sha384sum -c SHA384SUMS.txt
```

For full live reproduction from scratch (including `ollama pull` commands, exact SHA-256 model digests, cloud CLI/API flags, RAM pre-flight checks, and a copy-pasteable prompt for independent AI auditing agents), see **[`REPRODUCE.md`](./REPRODUCE.md)**.

---

## Headline Empirical Results (Recomputed Directly from Raw `data/telemetry/*.jsonl`)

All evaluations below use strictly out-of-fold (`5-fold OOF CV`, `SEED_CV = 20261223`) router calibration with zero target weights, zero target logprobs, zero target labels, and strict zero-lineage vendor isolation:

| Evaluation Setting | Target Model & Provider | Baseline -> Steered | Flip Ledger (`Wins:Losses`) | Exact McNemar `p` | Key Telemetry |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Hard Algorithmic (`N = 300`)** | Google `gemma4:26b` (Cross-family `v2.1`) | `161 -> 212/300` (`53.7% -> 70.7%`) | **`58:7`** (`+51`) | **`4.27e-11`** | Brier `-36.8%`, `26.0%` silent `NO_TRADE` |
| **Matched `N = 90` (`50%` Silent)** | Google Cloud `gemini-3.5-flash-lite` (Closed Cloud #1) | `78 -> 87/90` (`86.7% -> 96.7%`) | **`10:1`** (`+9`) | `1.17e-02` | `96.7%` conf. cov; `-23.0%` active `thoughts` |
| **Matched `N = 90` (`50%` Silent)** | DeepSeek Cloud `deepseek-v4-pro` (Closed Cloud #2) | `61 -> 81/90` (`67.8% -> 90.0%`) | **`21:1`** (`+20`) | **`1.10e-05`** | `13.5x` blind error enrichment, `95.6%` conf. cov |
| **Matched `N = 90` (`50%` Silent)** | DeepSeek Cloud `deepseek-flash` (Native Thinking ON) | `88 -> 89/90` (`97.8% -> 98.9%`) | **`1:0`** (`+1`) | `1.00` (`2` errors) | Blind AUROC **`0.977`**, **`Spearman rho = +0.456`** (`p = 2.0e-4`) vs. `reasoning_tokens` |
| **Matched `N = 90` (`50%` Silent)** | Google Local `gemma4:26b` (Live `v2.3` vs. `v2.1`) | `53 -> 73/90` (`58.9% -> 81.1%`) | **`23:3`** (`+20`) | `8.80e-05` | Brier `-53.6%` (beats `v2.1` `68/90` at `-27.4%` trades) |
| **Matched `N = 90` Zero-Lineage** | Alibaba `qwen3-coder:30b` (`0`-Qwen router) | `40 -> 55/90` (`44.4% -> 61.1%`) | **`15:0`** (`+15`) | `6.10e-05` | Brier `-30.8%`, blind AUROC `0.733` |
| **Matched `N = 90` Zero-Lineage** | Mistral `ministral-3:8b` (`0`-Mistral router) | `32 -> 56/90` (`35.6% -> 62.2%`) | **`24:0`** (`+24`) | **`1.19e-07`** | Brier `-37.7%`, blind AUROC `0.753` |
| **Matched `N = 90` Zero-Lineage** | NVIDIA `nemotron-3-nano:4b` (Mamba-2 SSM, `0`-NVIDIA) | `42 -> 60/90` (`46.7% -> 66.7%`) | **`18:0`** (`+18`) | **`7.63e-06`** | Brier `-23.0%`, `94.4%` conf. cov, AUROC `0.729` |
| **Matched `N = 90` Zero-Lineage** | Microsoft `phi4:14b` (`14B` Dense STEM, `0`-Microsoft) | `42 -> 54/90` (`46.7% -> 60.0%`) | **`12:0`** (`+12`) | `4.88e-04` | Brier `-21.4%`, `90.0%` conf. cov, AUROC `0.675` |
| **Matched `N = 90` Zero-Lineage** | IBM `granite4:3b` (`3B` Dense, `0`-IBM) | `22 -> 34/90` (`24.4% -> 37.8%`) | **`12:0`** (`+12`) | `4.88e-04` | Brier `-26.3%`, blind AUROC `0.838` |
| **Blind Tomography (`N = 200`)** | Local `1B-12B` predicting hidden `gemma4:26b` | `185 -> 186/200` (`92.5% -> 93.0%`) | Beats solo `12B` | `Holm 0.0004` | `0.9917` hesitation AUROC, `-53.9%` L2 error |
| **Free-Form Stereo (`N = 60`)** | Simultaneous `26B + Qwen-30B + GPT-OSS-20B` | `0.602 -> 0.881` Claim $F_1$ | **`24:1`** | `1.55e-06` | `5.45%` surviving hallucinations (zero web search) |
| **Multi-Turn Taint (`N = 30 x 3`)** | Dominator `CLR` quarantine (`Granite`, `Gemma`, `Qwen`) | `87.5%-100%` -> `-83.3%` to `-100%` | Snowball cut | Deterministic | `0.13 ms` median router CPU latency |

- **Combined 5-Vendor Local Zero-Lineage Tally (`450` queries across Alibaba, Mistral, NVIDIA Mamba-2 SSM, Microsoft, IBM):** **`81` rescues and `0` collateral losses (`81:0`)**.
- **Combined 2-Provider Commercial Closed-Cloud Tally (`270` live queries across Google Cloud + DeepSeek Cloud):** **`32` rescues and `2` collateral losses (`p = 6.94e-08`)**.

---

## Scope, Negative Results, and Known Failure Modes

Every pre-registered hypothesis was git-locked before live execution (see [`logs/PRE_REGISTRATION_AUDIT.md`](./logs/PRE_REGISTRATION_AUDIT.md)), and every falsified arm and hard impossibility boundary is preserved transparently:

1. **No Weight Recovery Over Black-Box APIs (Theorem 1):** Gustafson partial identification ($\lim_{n \to \infty} \gamma_{\text{ID}} = 0$) and orthogonal hidden-state gauge invariance prove that input-output queries cannot recover internal weight matrices $(W_Q, W_K, W_V)$. This framework estimates external decision uncertainty and intervenes via prompts and graph filtering only.
2. **Same-Family Hints Fail to Lift a Stronger Sibling (`H14.2`, `FALSIFIED`):** Steering `gemma4:26b` using only smaller `1B-12B` Gemma models on `N = 300` yielded `9` rescues vs. `10` losses (`161 -> 160/300`, `-1` net), confirming that upward steering requires orthogonal cross-family information.
3. **Unweighted Referee Averaging Causes Dilution Losses (`H14.4`, `FALSIFIED` -> Counterexample `F8`):** Equal `50/50` pooling of a fast single-shot referee (`40.3%`) with a deep reasoning referee (`95.3%`) caused `6/7` (`85.7%`) of `v2.1` steering losses on `26B`. Out-of-fold inverse-Brier weighting (`v2.3`) eliminated `6/6` (`100%`) of those dilution losses.
4. **Closed-Server Binary Thinking Dropouts Break Linear Token Correlation (`H15.1`, `FALSIFIED` -> Counterexample `F9`):** On Google Cloud `gemini-3.5-flash-lite`, `18/90` prompts experienced hidden server thinking dropouts (`thoughts = 0`), collapsing accuracy from `95.8%` to `50.0%` (Fisher `p = 1.10e-05`) and breaking Spearman correlation (`rho = +0.067`). On competing DeepSeek Cloud `deepseek-flash` (`0/90` dropouts), the same local `1B-12B` uncertainty strongly predicted hidden cloud `reasoning_tokens` (`Spearman rho = +0.4557, p = 0.00020`).
5. **Advisory Computational Scope:** All methods are advisory computational research tools (`measurement != evidence != belief update != action`) with no clinical, diagnostic, autonomous-actuation, or AGI claims.

---

## Architecture and Empirical Figures

![Fig. 1: Five-stage conformal risk-controlled black-box LLM routing architecture](./figures/fig1_architecture_workflow.png)

![Fig. 2: Simultaneous multi-family entity collision and static claim-graph workflow](./figures/fig2_static_claim_graph_workflow.png)

![Fig. 3: Blind gemma4:26b choice-set tomography across solo rungs and Pass 1 bandpass routing](./figures/fig3_upstream_bandpass_routing.png)

![Fig. 4: Meta-labeled no-trade upward steering and query cost foveation](./figures/fig4_notrade_upward_steering.png)

![Fig. 5: Split-conformal claim filtering and multi-turn dominator taint quarantine](./figures/fig5_conformal_claim_and_graph_taint.png)

---

## Repository Map

```text
conformal-llm-routing/
├── README.md                            # Executive summary, verified tables, negative results, and quickstart
├── STORYBOARD.md                        # Visual 9-stop walkthrough (animated GIFs, terminal captures, ASCII maps)
├── REPRODUCE.md                         # Human & AI-agent executable reproduction playbook (prompt + shell runbook)
├── paper.pdf                            # Compiled single-column research article (zero LaTeX warnings)
├── paper/paper.tex                      # Complete LaTeX source
├── figures/                             # 300-DPI publication figures (Figs. 1-5)
├── media/                               # Animated math GIFs, cropped live terminal captures, & live N=300 run GIF
├── models/
│   ├── MODEL_MANIFEST.json              # Exact Ollama SHA-256 digests, quantizations, cloud endpoints, fixed seeds
│   └── MODEL_MANIFEST.md                # Readable model inventory and exact `ollama pull` commands
├── data/
│   ├── DATA_DICTIONARY.md               # Field-by-field schema and 5-second raw spot-check commands
│   ├── benchmarks/                      # All 6 self-contained benchmark JSONL suites (including 598 code unit tests)
│   └── telemetry/                       # Raw per-item model replies, logprobs, cloud thinking tokens, & SHA-384 receipts
├── math/
│   └── EQUATIONS_AND_THEOREMS.md        # All operators, assumptions (A1-A4), 18 theorems, and counterexamples (F1-F9)
├── logs/
│   ├── PRE_REGISTRATION_AUDIT.md        # Chronological git pre-registration SHA trail (all pass/partial/falsified arms)
│   ├── SESSION_EXECUTION_LOG_SANITIZED.md # Sanitized chronological engineering, canary, OOM, and RAM clearance log
│   └── VERIFICATION_RECEIPT.txt         # Verbatim terminal output of full offline verification pass
├── verify_proof_packet.py               # Standalone 18/18 zero-residual SymPy proof & SHA-384 receipt verifier
├── reproduce_results.py                 # Standalone zero-dependency raw-JSONL statistical & code-sandbox reproducer
├── scripts/generate_figures.py          # Deterministic 300-DPI figure generator
├── evidence/proof_packet_receipt.json   # Cryptographically sealed SymPy + empirical verification receipt
├── CITATION.cff                         # BibTeX / ScholarlyArticle citation metadata
├── LICENSE                              # CC-BY-4.0 (manuscript & figures) + MIT (code & verification scripts)
└── SHA384SUMS.txt                       # Full-repository SHA-384 integrity manifest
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
