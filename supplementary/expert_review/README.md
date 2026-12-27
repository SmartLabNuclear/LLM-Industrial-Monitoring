# Expert review of monitoring replies

Two domain experts independently reviewed the monitor’s replies for 30 flagged events. The experts did not see the run identifiers, input conditions or reference labels. They evaluated the content of each reply. The review did not assess whether the system should have flagged the event.

## Review an item

1. Open the [assessment booklet](assessment_items.pdf). The page number matches the item number in each workbook.
2. Read the eight plots and the reply below them. The dashed line at **t = 0** marks the time of the reply. The preceding 300 seconds show what the monitor could observe. The shaded 120 seconds show what followed and help check the prediction.
3. Use the [scoring rubric](RUBRIC_explanations.md) and [blank workbook](answer_workbook.xlsx) to record an independent assessment before opening the completed reviews.
4. Compare the ratings and written comments in the [Expert 1](expert_1.xlsx) and [Expert 2](expert_2.xlsx) workbooks. In the `answers` sheet, columns B through E contain Q1 through Q4, and column F contains comments.

## Results

The experts gave the same answer in **111 of 120 comparisons (92.5%)**. Both experts gave favorable answers on all four criteria for **21 of 30 replies (70.0%)**.

| Criterion | Favorable answer | Same answer | Both favorable |
| --- | :---: | ---: | ---: |
| Q1. Did the reply identify the relevant channels correctly? | Yes | 29/30 | 29/30 |
| Q2. Was the predicted consequence physically plausible? | Yes | 26/30 | 25/30 |
| Q3. Was the recommendation appropriate? | Yes | 28/30 | 27/30 |
| Q4. Did the reply contain any false statement? | No | 28/30 | 28/30 |

Agreement includes cases where both experts rejected a claim. For example, on Item 16 both answered **No** to Q2 and Q3. They agreed that the predicted consequence and recommendation were unsound.

## Reproduce the counts

The [CSV file](review_summary.csv) contains one row for each combination of `item` (1–30) and `criterion` (Q1–Q4). The `expert_1` and `expert_2` columns preserve the answers as recorded, including the original direction of Q4.

- `agree` is 1 when both answers match and 0 otherwise. Its mean over all 120 rows gives exact agreement.
- `both_pass` is 1 when both answers are favorable and 0 otherwise. Group by `item` and count the groups where the sum of `both_pass` is 4 to obtain the number of replies that passed all four criteria for both experts.

The completed workbooks retain the original ratings and comments. We removed personal document properties and local file paths. All 240 answers are present. Expert 1 marked Q4 as **Yes** for Item 15 and left the required comment blank. The workbook preserves that blank, and the rating is included in the counts.
