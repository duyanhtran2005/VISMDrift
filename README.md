# ViSMDrift: A Benchmark Dataset for Sentiment Drift Analysis on Vietnamese Social Media

An end-to-end NLP and data engineering research project introducing **ViSMDrift**, a novel benchmark dataset constructed from **10,718 public Vietnamese social media comments** spanning 5 event-driven topics (May 2024 – May 2026). This project implements an auditable 7-stage construction pipeline, LLM-assisted annotation (evaluated against a 500-item human reference set), benchmark experiments across pre-trained encoders (**PhoBERT**, **ViSoBERT**), and a transparent 4-rule temporal sentiment drift-detection framework.

---

## Project Overview

- **Objective**: Connect Vietnamese sentiment classification with temporal, topic-conditioned analysis by tracking public opinion evolution and detecting sentiment drift over time.
- **Core Topics (5 Event-Driven Domains)**:
  1. **Sports**: Arsenal & Cristiano Ronaldo
  2. **Technology**: iPhone 17 & Samsung Galaxy S25
  3. **Transportation**: VinFast VF3
- **Dataset Scale**:
  - **Raw Collection**: 10,718 public YouTube comments with exact UTC timestamps.
  - **Human Gold Reference Set**: 500 hand-annotated & adjudicated items.
  - **Final Classification Set**: 8,325 leakage-filtered and human-verified comments.
  - **Test Benchmark**: 281 human-labeled test comments.
- **Key Deliverables**: A published 14-page IEEE research paper (`docs/vismdrift_paper.pdf`), modular dataset annotation pipelines, reproducible model baselines, and a temporal drift tracking suite.

---

## System Architecture & Key Methodologies

1. **Auditable 7-Stage Dataset Pipeline**:
   - **Step 1 (Topic Selection)**: Selected 5 diverse topics satisfying multi-interval discussion, conflicting public opinion, and scheduled/un-scheduled events.
   - **Step 2 (Data Collection)**: Extracted 10,718 raw public YouTube comments with engagement counts and timestamps.
   - **Step 3 (Cleaning & Normalization)**: Filtered spam, duplicate entries, whitespace artifacts, and standardized Vietnamese text formats.
   - **Step 4 (Human Reference Set)**: Annotated 500 reference items to establish ground truth for candidate LLM annotators.
   - **Step 5 (Candidate LLM Evaluation)**: Evaluated Qwen3-32B, GPT-OSS-120B, and Llama 3.1-8B. Qwen3-32B achieved the highest sentiment agreement ($\text{Cohen's } \kappa = 0.6113$).
   - **Step 6 (Automatic Annotation & Verification)**: Scaled annotation with Qwen3-32B, followed by manual auditing.
   - **Step 7 (Leakage-Aware Split)**: Created non-overlapping train/test splits removing duplicate keys.

2. **Model Baselines & Supervised Fine-Tuning**:
   - **Sparse Features**: TF-IDF + Logistic Regression.
   - **Vietnamese Language Encoders**: Monolingual **PhoBERT-base-v2** and social-media tailored **ViSoBERT**.
   - **Generative LLM Zero/Few-shot**: Qwen2.5-3B-Instruct.

3. **Temporal Sentiment Drift Tracking**:
   - Defined weekly and monthly aggregate sentiment indices.
   - Formulated a 4-rule drift-flagging mechanism to detect significant shifts in public opinion aligned with real-world events (e.g., product launch pricing, match outcomes).

---

## Benchmark Results

Evaluated on the **281-item human-labeled test set**:

| Model Family | Model / Setup | Accuracy (%) | Macro F1 | Weighted F1 |
| :--- | :--- | :---: | :---: | :---: |
| **Baseline** | TF-IDF + Logistic Regression | 64.06% | 0.5820 | 0.6315 |
| **Generative LLM** | Qwen2.5-3B (Zero-Shot) | 68.33% | 0.6210 | 0.6740 |
| **Generative LLM** | Qwen2.5-3B (Few-Shot) | 71.17% | 0.6485 | 0.7020 |
| **Vietnamese Encoder** | ViSoBERT (Fine-Tuned) | 73.67% | 0.6890 | 0.7310 |
| **Vietnamese Encoder** | **PhoBERT-base-v2 (Fine-Tuned)** | **75.44%** | **0.7098** | **0.7495** |

---

## Repository Structure

```text
├── benchmark_results/                                # Baseline evaluation scripts
│   └── benchmark.ipynb                               # PhoBERT, ViSoBERT & ML baseline evaluation
│
├── clean_text_process/                               # Text preprocessing & gold reference scripts
│   ├── ai_label_rules.md                             # 2-level annotation guidelines & rules
│   ├── clean_text.ipynb                              # Text cleaning & normalization pipeline
│   ├── data_cleaned_full.csv                         # 10,718 cleaned raw comment entries
│   └── human_gold_500_cleaned_final.csv              # 500-item human gold reference dataset
│
├── data/                                             # Primary dataset directory
│   └── final_dataset.csv                             # 8,325 final verified dataset records
│
├── docs/                                             # Research paper & documentation
│   └── vismdrift_paper.pdf                           # Full 14-page IEEE research paper
│
├── test_label_AI/                                    # Candidate LLM annotator comparison
│   ├── test_label_llama.ipynb                        # Llama 3.1-8B evaluation notebook
│   ├── test_label_oss.ipynb                          # GPT-OSS-120B evaluation notebook
│   └── test_label_qwen.ipynb                         # Qwen3-32B evaluation notebook
│
├── visualization/                                    # Temporal drift tracking & visualization
│   ├── DRIFT-DEFINITIONS.docx                        # Formal mathematical drift rule definitions
│   ├── bang_tong_hop_sentiment_theo_thang.csv        # Monthly aggregated sentiment counts
│   ├── bang_tong_hop_sentiment_theo_tuan.csv         # Weekly aggregated sentiment counts
│   ├── danh_sach_drift_points_theo_thang.csv         # Monthly flagged drift points
│   └── danh_sach_drift_points_theo_tuan.csv          # Weekly flagged drift points
│
├── requirements.txt                                  # Python library dependencies
├── .gitignore                                        # Git ignore rules
└── README.md                                         # Main documentation (This file)
```

---

## How to Run

### 1. Environment Setup
Install required Python packages:
```bash
pip install -r requirements.txt
```

### 2. Run Data Processing & Annotation Notebooks
Launch Jupyter Notebook:
```bash
jupyter notebook
```
- Open `clean_text_process/clean_text.ipynb` to inspect data cleaning and text normalization.
- Open `test_label_AI/test_label_qwen.ipynb` to view candidate LLM annotation agreement calculations.
- Open `benchmark_results/benchmark.ipynb` to reproduce baseline fine-tuning and evaluation experiments.
