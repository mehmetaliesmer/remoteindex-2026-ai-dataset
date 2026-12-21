---
license: cc-by-4.0
task_categories:
  - tabular-classification
  - text-classification
  - question-answering
language:
  - en
tags:
  - remote-jobs
  - ai-engineering
  - salary-benchmark
  - llm-evaluation
  - rlhf
  - technical-interviews
  - mercor
  - micro1
  - turing
  - braintrust
pretty_name: RemoteIndex 2026 Global Remote AI, LLM & Software Engineering Compensation & Interview Dataset
size_categories:
  - 1K<n<10K
---

# RemoteIndex 2026 Global Remote AI & Software Engineering Open Dataset

Curated and maintained by **[RemoteIndex.dev](https://remoteindex.dev)** — an independent, free directory tracking live remote AI training, LLM evaluation, machine learning, data science, domain-expert, and software engineering contracts across **Mercor**, **Micro1 AI**, **Turing**, **Braintrust**, **Terac**, and **BairesDev**.

* **Snapshot Date:** `2026-12-21`
* **Total Deduplicated Roles:** `1,598`
* **Roles with Published Hourly USD Pay:** `1,029`
* **Global Median Hourly Rate:** `$80.0/hr` (P75: `$105.0/hr` · P90: `$135.0/hr`)
* **Interactive Salary Report:** [https://remoteindex.dev/2026-remote-ai-salary-report](https://remoteindex.dev/2026-remote-ai-salary-report)
* **Free AI Technical Interview Simulator (MAI):** [https://remoteindex.dev/ai-interview-practice](https://remoteindex.dev/ai-interview-practice)

---

## Dataset Files Included

| File | Rows | Description |
| :--- | ---: | :--- |
| `01_remote_ai_roles_master_2026.csv` / `.jsonl` | 1,598 | Master deduplicated table of verified remote AI, SWE, and domain-expert roles with parsed min/max/midpoint USD pay, domain cluster, seniority, and extracted skills. |
| `02_platform_compensation_benchmarks_2026.csv` | 6 | Platform-by-platform compensation benchmarks (median, mean, P25, P75, P90, min, max), screening format, and candidate fee structure. |
| `03_domain_and_seniority_salary_matrix_2026.csv` | 35 | Cross-tabulated hourly USD pay matrix across every Domain Cluster × Seniority Level. |
| `04_skills_demand_and_pay_premium_2026.csv` | 21 | Demand share and hourly USD pay premium across 20 core engineering, AI/ML, and domain skill clusters. |
| `05_ai_technical_interview_benchmark_2026.csv` / `.json` | 40 | Structured 40-prompt AI technical screening benchmark (5 tracks × 4 seniority levels) with passing rubric signals modeled on MAI (`remoteindex.dev/ai-interview-practice`). |

---

## Quick Start (Python / Pandas)

```python
import pandas as pd

roles = pd.read_csv("01_remote_ai_roles_master_2026.csv")
print(roles.groupby("platform_name")["pay_midpoint_usd"].agg(["count", "median", "max"]))

skills = pd.read_csv("04_skills_demand_and_pay_premium_2026.csv")
print(skills.sort_values("median_hourly_usd", ascending=False).head(10))
```

## Methodology & Transparency
- All pay figures are parsed directly from publicly published source listings. Where a listing does not publish compensation, `pay_unit` is marked `unlisted` and numeric fields remain empty (never imputed or fabricated).
- RemoteIndex.dev is an independent directory and is not an employer or official partner of the listed platforms. Full methodology: [https://remoteindex.dev/remoteindex-listing-methodology](https://remoteindex.dev/remoteindex-listing-methodology).

## Citation (BibTeX)

```bibtex
@dataset{remoteindex_2026_ai_compensation,
  title        = {RemoteIndex 2026 Global Remote AI, LLM & Software Engineering Compensation and Interview Dataset},
  author       = {Mehmet Ali and RemoteIndex},
  year         = {2026},
  url          = {https://remoteindex.dev/2026-remote-ai-salary-report},
  license      = {CC-BY-4.0}
}
```
