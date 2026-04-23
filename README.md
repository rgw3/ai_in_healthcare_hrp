# Faithful by Design: Evaluating and Improving LLM-Generated Clinical Trial Summaries for Multi-Stakeholder Audiences

**Rocket Williams** · UT Austin MSAI · AI in Health · Spring 2026

---

## Overview

Large language models (LLMs) are increasingly used to summarize clinical trial results for diverse audiences — healthcare providers, patients, and payers. However, LLMs are known to hallucinate, misstate statistics, and selectively emphasize favorable findings. This project introduces a faithfulness evaluation framework that measures how accurately GPT-4o, Claude Sonnet 4.6, and Gemini 2.5 Flash summarize ClinicalTrials.gov trial records across three therapeutic areas and three audience personas.

The core contribution is a reproducible benchmark pipeline — not just a summarization tool. A knowledge-graph-augmented retrieval (KG-RAG) system, grounded in Ying Ding's PubMed Knowledge Graph, is evaluated against the baseline using Wilcoxon signed-rank testing on 1,800 paired observations.

## Key Results

| Metric | Baseline Mean | KG-RAG Mean | Change | p-value |
|---|---|---|---|---|
| `entailment_mean` | — | — | +0.0125 | < 0.0001 |
| `faithfulness_score` | — | — | +0.0130 | < 0.0001 |

NLI-based faithfulness scores improve significantly under KG-RAG augmentation (Wilcoxon signed-rank, n = 1,800 paired observations, p < 0.0001). Model-specific pathways differ: Claude Sonnet 4.6 and Gemini 2.5 Flash improve primarily via entailment; GPT-4o improves via reduced contradiction (−0.010, p = 0.001).

---

## Repository Structure

```
HRP/
├── hrp.ipynb                  # Main notebook — all phases end-to-end
├── api_info.ipynb             # API key loader (not committed — see Setup)
├── project_notes.md           # Internal project notes and development log
├── annotation_guide.md        # Six-dimension faithfulness annotation rubric
├── data/
│   ├── aact/                  # AACT flat-file exports (not committed — see Data)
│   ├── pubmed/                # PubMed abstract cache (not committed — see Data)
│   ├── pkg/                   # PubMed Knowledge Graph CSV exports (not committed)
│   ├── benchmark_trials.parquet
│   ├── baseline_results.parquet
│   ├── annotations.parquet
│   ├── nli_results.parquet
│   ├── kg_rag_results.parquet
│   └── kg_rag_nli_results.parquet
└── images/
    ├── fig1_benchmark_composition.png
    ├── fig2_annotation_dimension_means.png
    ├── fig3_model_radar.png
    ├── fig4_annotation_heatmap.png
    ├── fig5_nli_violin.png
    ├── fig6_nli_human_correlation.png
    ├── fig7_kgrag_vs_baseline.png
    └── fig8_workflow_diagram.png
```

---

## Setup

### Requirements

Python 3.10+ is recommended. Install all dependencies by running Cell 4 of `hrp.ipynb`, or manually:

```bash
pip install pandas pyarrow numpy scipy scikit-learn \
    openai anthropic google-genai \
    transformers sentence-transformers nltk \
    matplotlib plotly seaborn \
    biopython tqdm ipywidgets
```

### API Keys

This project requires API keys for OpenAI, Anthropic, Google Gemini, and NCBI Entrez. Create an `api_info.ipynb` file in the project root that sets the following environment variables:

```python
import os
os.environ["NCBI_API_KEY"]    = "your_key"
os.environ["NCBI_EMAIL"]      = "your_email"
os.environ["CHATGPT_API_KEY"] = "your_key"
os.environ["GEMINI_API_KEY"]  = "your_key"
os.environ["CLAUDE_API_KEY"]  = "your_key"
```

**Do not commit `api_info.ipynb`.** It is excluded from version control.

---

## Data Access

Large raw data files are not committed to this repository. To reproduce results from scratch, obtain the following:

| Dataset | Source | Notes |
|---|---|---|
| **AACT** | [aact.ctti-clinicaltrials.org/downloads](https://aact.ctti-clinicaltrials.org/downloads) | Monthly static copy; pipe-delimited flat files. Download and extract to `data/aact/`. |
| **PubMed abstracts** | NCBI Entrez API | Fetched automatically by notebook Cells 17–59 using PMIDs from AACT `study_references`. Requires NCBI API key. |
| **PubMed Knowledge Graph (PKG2020S4)** | [er.tacc.utexas.edu/datasets/ped](http://er.tacc.utexas.edu/datasets/ped) | Download `OA02_Bio_entities_Main.zip` and `OA03_Bio_entities_Mutation.zip`. Extract to `data/pkg/`. No login required. |

All datasets are publicly available or obtainable via free academic license. No proprietary data is used in this project.

### Skipping Raw Data Acquisition

If you only want to reproduce the analysis and figures (not re-run LLM inference), the committed `.parquet` files in `data/` are sufficient. Start at Cell 73 in `hrp.ipynb`.

---

## Reproducing Results

Run `hrp.ipynb` end-to-end in cell order. All randomness is controlled by `RANDOM_SEED = 42`. All LLM calls use `temperature = 0`.

| Phase | Cells | Description |
|---|---|---|
| 1–2 | 17–59 | Data acquisition (AACT + PubMed) |
| 3 | 60–72 | Task and evaluation framework design |
| 4 | 73–101 | Baseline LLM evaluation and annotation |
| 5 | 102–120 | Automated faithfulness metrics (NLI) |
| 5 | 121–152 | KG-RAG system |
| — | 153–156 | Analysis and figures |

> **Note on LLM costs:** Re-running the full baseline (1,800 calls) and KG-RAG pipeline (1,800 calls) incurs API costs across OpenAI, Anthropic, and Google. Checkpointing is built in — interrupted runs resume from the last saved snapshot.

---

## Evaluation Framework

Faithfulness is measured on a six-dimension, 1–3 ordinal scale:

| Dimension | Audience |
|---|---|
| Factual Accuracy | HCP, Payer |
| Outcome Coverage | All |
| Risk & Safety Representation | All |
| Statistical Integrity | HCP, Payer |
| Unsupported Claims | All |
| Selective Reporting | All |

Automated scoring uses `cross-encoder/nli-deberta-v3-small` to compute `entailment_mean`, `contradiction_mean`, and a composite `faithfulness_score` per summary. NLI metrics are validated against 51 human-annotated summary pairs (Spearman r = +0.304, p = 0.030 for `entailment_mean`).

---

## Methods Summary

- **Benchmark:** 200 stratified trials (146 oncology, 34 mental health, 20 T2D), seed = 42
- **LLMs:** GPT-4o, Claude Sonnet 4.6, Gemini 2.5 Flash at temperature = 0
- **NLI model:** `cross-encoder/nli-deberta-v3-small`
- **KG-RAG retrieval:** PubMedBERT dense index (`pritamdeka/S-PubMedBert-MS-MARCO`, 768-d, L2-normalized) with PKG concept-grounding boost (α = 0.15), top-10 passages
- **Statistical test:** Wilcoxon signed-rank (paired, n = 1,800 observations)

---

## Citation

If you use this code or evaluation framework, please cite:

```bibtex
@misc{williams2026faithful,
  author    = {Williams, Rocket},
  title     = {Faithful by Design: Evaluating and Improving {LLM}-Generated
               Clinical Trial Summaries for Multi-Stakeholder Audiences},
  year      = {2026},
  note      = {UT Austin MSAI High Risk Project},
  url       = {https://github.com/rgw3/ai_in_healthcare_hrp}
}
```

---

## Acknowledgments

This project uses the PubMed Knowledge Graph (PKG2020S4) developed by Professor Ying Ding's lab at the UT Austin iSchool. The PKG is described in:

> Jian Xu, Sunkyu Kim, Min Song, Minbyul Jeong, Donghyeon Kim, Jaewoo Kang, Justin F. Rousseau, Xin Li, Weijia Xu, Vetle I. Torvik, Yi Bu, Chongyan Chen, Islam Akef Ebeid, Daifeng Li, and Ying Ding. 2020. Building a PubMed knowledge graph. *Scientific Data* 7, 205. https://doi.org/10.1038/s41597-020-0543-2

---

## License

This project is released for academic and research use. The code is available under the [MIT License](LICENSE). Datasets are subject to their respective terms of use (AACT, NCBI, TACC/PKG).
