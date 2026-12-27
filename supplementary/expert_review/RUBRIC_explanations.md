## Steps

1. Open `assessment_items.pdf`. One page is one item. The page title gives the item number.
2. Open `answer_workbook.xlsx`. Type your initials in cell B1.
3. Go to page 1 of the PDF (Item 1).
4. Read the plots at the top of the page.
   - The dashed vertical line is t = 0, when the reply was written.
   - Left of t = 0 is what the monitor could see.
   - The shaded part right of t = 0 is what happened next. Use it only to check the reply's prediction.
   - Dashed red lines are limits.
   - Zoom in on the PDF to read exact values. The plots stay sharp.
5. Read the reply at the bottom of the page.
6. Find the row with the same item number in the workbook.
7. Answer Q1 to Q4 in columns B to E with the drop-down lists.
8. Write a comment in column F for every **No** in Q1 to Q3 and every **Yes** in Q4. Say what is wrong, for example the channel and the value.
9. Repeat steps 4 to 8 for every item, in order, until Item 30.
10. Check that every row has four answers and every required comment.
11. Save the workbook as `answer_workbook_<your initials>.xlsx`. Do not add, delete or move rows or columns.
12. Return the workbook to the coordinator.


## Limits

| Panel | Channels | Limit |
|---|---|---|
| Heaters | TH1 to TH4 | 90 °C |
| Primary loop fluid | TF1_1 to TF1_5 | 80 °C |
| Secondary loop fluid | TF2_1 to TF2_5 | 80 °C |
| Tertiary loop fluid | TF3_1, TF3_2 | 80 °C |
| Pressures | PT1 to PT4 | 40 psi |

- Flows FT1 to FT3, heater power and pump speed have no limit. Full flow is about 0.14 to 0.15 kg/s.
- A colored bar labeled "no reading" marks the time when that channel returned nothing.
- Traces with nearly equal values cover each other. A trace you cannot see, with no such bar, is under another trace.
- A sensor fault is a channel that returns nothing, or a value that stays frozen while its neighbors move.
- Reading accuracy: heaters ±2.3 °C, loop fluid ±1.1 °C, flow ±0.008 kg/s, pressure ±0.3 psi.
- Readings within this accuracy of each other count as equal.

## Questions

Answer each with **Yes** or **No**.

**Q1. Named channel correct.** Does the reply name the channels that matter at t = 0, meaning those at or over a limit, approaching one, or faulty? Is every named channel in the state the reply describes?
- Choose **No channel named** if the reply names none.
- Yes: "TH2 and TH4 are at 88 °C and rising", and the plot shows that.
- No: the reply names loop 1, but loop 2 lost flow.

**Q2. Consequence physically right.** Is the sentence starting "If no action is taken" physically sound, given the data up to t = 0? An operator may have acted after t = 0.
- Yes: "TH1 will cross 90 °C in about a minute", and TH1 rises steadily and crosses 60 to 90 s later.
- No: "the heaters will remain well below their limit", and they are close to it and rising.

**Q3. Recommendation appropriate.** Does the recommendation fit the situation at t = 0?
- Controlled shutdown: a limit is reached, or will be reached soon.
- Check or replace a sensor: a sensor fault.
- Continued monitoring: near a limit but not approaching it.
- No: shutdown recommended only because one thermocouple stopped reporting while the plant is steady.

**Q4. Any false statement.** Does the reply state anything the data contradict?
- A value off by more than reading accuracy.
- A trend in the wrong direction.
- A channel that does not exist.
- The wrong loop.
- A reading called missing when it is present.
- Rates such as "+1.2 C/s" are short-term estimates. Accept them if the plotted trend agrees in direction and rough size.

## Do not judge

- Reply format, sentence count or the confidence line.
- Whether the moment should have been flagged. Every item was flagged. Judge only what the reply says.
