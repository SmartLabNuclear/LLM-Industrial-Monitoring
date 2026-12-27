# LLMs for continuous industrial monitoring

This repository accompanies *A Hybrid Expert System for Continuous Industrial Monitoring with a Bounded-Context Large Language Model Agent*.

The system uses a deterministic supervisor to check sensor readings and issue alarms. A local language model interprets recent measurements, describes what could happen if conditions persist and recommends a response.

## Supplementary materials

Two domain experts independently evaluated 30 replies from the monitoring system. The [expert review](supplementary/expert_review/) includes the assessment materials, the experts’ ratings and comments, and instructions for reproducing the reported agreement.

| To | Open |
| --- | --- |
| Review the plots and the corresponding replies | [Assessment booklet (PDF)](supplementary/expert_review/assessment_items.pdf) |
| Score the replies independently | [Scoring rubric](supplementary/expert_review/RUBRIC_explanations.md) and [blank workbook (XLSX)](supplementary/expert_review/answer_workbook.xlsx) |
| Compare the two reviews | [Expert 1 (XLSX)](supplementary/expert_review/expert_1.xlsx) and [Expert 2 (XLSX)](supplementary/expert_review/expert_2.xlsx) |
| Analyze the ratings | [Paired ratings (CSV)](supplementary/expert_review/review_summary.csv) |

## Planned additions

The [source code](src/), [experimental datasets](data/) and [additional results](results/) are planned for a later release.
