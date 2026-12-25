# Older Adult Financial Abuse Dataset

This repository contains **3,832 consumer complaint narratives** about financial harm involving older adults. We curated the narratives from the U.S. Consumer Financial Protection Bureau’s [Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/).

[Download the CSV](https://github.com/ProtikDey/older-adult-financial-abuse-dataset/raw/refs/heads/master/final_dataset_v1_shuffled.csv) · [Column descriptions](#column-descriptions) · [Privacy and responsible use](#privacy-and-responsible-use)

## About the study

We screened complaints using keyword searches and a fine-tuned DeBERTa-v3-large classifier. Researchers reviewed each included narrative for relevance. We randomly selected **1,500 of the 3,832 narratives** for qualitative analysis to examine the forms of harm people reported, the circumstances that contributed to them, and their consequences.

## Column descriptions

The file [`final_dataset_v1_shuffled.csv`](./final_dataset_v1_shuffled.csv) contains one narrative per row.

| Column | Description |
| --- | --- |
| `_id` | Unique identifier for each row. |
| `Complaint ID` | CFPB complaint identifier. One ID appears twice in this release. |
| `Consumer complaint narrative` | The consumer’s account of the complaint, with CFPB redactions preserved. |
| `Date received` | Date the CFPB received the complaint. The file contains both day-month-year dates and ISO 8601 timestamps. |
| `Product` | Financial product or service associated with the complaint. |
| `keyword` | Search term matched in the narrative, if available. |
| `label` | Final human-reviewed relevance decision. All rows are labeled `relevant`. |
| `notes` | Optional annotations recorded during review. |
| `predicted_label` | Model prediction of relevance, when available. |
| `confidence_score` | Model confidence in its prediction, when available. |

The `label` field indicates whether a complaint met the study’s inclusion criteria. It does not identify a category of financial abuse. The six categories reported in the paper describe the qualitatively coded sample.

## Privacy and responsible use

- **Privacy.** We preserved the CFPB’s redactions. The remaining text can still describe sensitive financial and family circumstances. Please do not attempt to identify individuals, reconstruct redacted information, or link narratives to personal records. When sharing results, use aggregate summaries or paraphrases where possible.
- **Interpretation.** The narratives reflect consumers’ reported experiences. We reviewed them for relevance without independently verifying the allegations. Voluntary complaints cannot establish how common financial abuse is among older adults.

## Citation

If you use this dataset, please acknowledge the CFPB Consumer Complaint Database and cite our paper, accepted at ACM CHI 2027.

> Protik Dey, Abhinaya Sai Tanmai Guduru, Tousif Ahmed, and Taslima Akter. 2027. **Beyond Fraud Detection: Understanding Older Adult Financial Abuse and Consequences through Consumer Complaint Narratives.** In *Proceedings of the 2027 CHI Conference on Human Factors in Computing Systems (CHI ’27)*.

## Contact

For questions or privacy concerns, contact [Protik Dey](mailto:protik.dey@my.utsa.edu). Please avoid sharing complaint text in public issues.
