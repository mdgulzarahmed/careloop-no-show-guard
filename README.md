# CareLoop Clinics - No-Show Guard

**GitHub repository:** https://github.com/mdgulzarahmed/careloop-no-show-guard

## Summary (one finding per Part)
1. **Part 1 - Cleaning:** 1,020 raw bookings became 990 clean rows (20 duplicates and 10 rows with an unreadable date or blank status removed); 218 of 990 bookings (22.0%) were no-shows.
2. **Part 2 - SQL:** The no-show rate rises with lead time, from 16.2% for bookings made 1-7 days ahead to 60.5% for 31+ days; Gomti Nagar Care Point had the highest clinic rate (33.3%, but only 90 appointments).
3. **Part 3 - ML:** Logistic regression (cross-validated ROC-AUC 0.774) flagged 49 of 198 test bookings at threshold 0.35, with precision 0.57, recall 0.57 and test ROC-AUC 0.79.
4. **Part 4 - GenAI:** Of the first 10 call notes, 9 were valid, 0 invalid and 1 blank (skipped); 9 of 9 matched the expected root cause, and both notes classed forgot_or_no_reminder (N001 and N007) belong to appointments with reminder_sent = No (2 of 2); 5 of the 10 notes belong to appointments with no reminder.

## Recommendation
CareLoop should phone the bookings its model flags on the evening before the visit and make sure every booking gets a reminder. Overall 22.0% of 990 bookings were no-shows, and the rate climbs from 16.2% for bookings made 1-7 days ahead to 60.5% for 31+ days. In the model, a reminder is associated with about 69% lower odds of a no-show (odds ratio 0.31, an association rather than proof). At threshold 0.35 the model catches 57% of no-shows on the test set (precision 0.57, ROC-AUC 0.79) with 49 calls for 198 bookings, about one booking in four, so the front desk can phone those patients the evening before. The follow-up notes are only 10 illustrative examples, but 5 of the 10 belong to appointments where no reminder was sent, which fits the model's finding that reminders matter.

## Model selection
Logistic regression won the 5-fold cross-validated ROC-AUC on the training set (0.774, versus 0.767 for the tuned random forest, 0.747 for the random forest and 0.678 for the depth-3 tree), and it is also the easiest model to explain. I chose threshold 0.35 from out-of-fold training predictions: compared with 0.5 it gave a higher F1 (0.49 vs 0.35) and much higher recall (0.47 vs 0.25), which matters because a missed warning costs an empty slot while an extra call costs about a minute. The test set was used only once, for the final report.

## Limitations
1. The 10 call notes are only an illustration and cannot show the real reasons for no-shows across the clinics.
2. The cleaning statistics (medians, quartiles and outlier fences) were calculated on all 990 rows before the train/test split, so the test rows slightly influenced the cleaning.
3. The data are observational, so the link between reminders and fewer no-shows is an association, not proof of a cause.

## Notes on the Part 4 run
The Gemini free tier returned repeated 503 (high demand) and 429 (quota exceeded) errors, so some requests failed and were re-run later without repairing any reply. The notebook counter for the final session shows 18 requests; the AI Studio usage page showed 62 total requests in Gemini Project 2 (76 across Default Gemini Project, Gemini Project, and Gemini Project 2) including failed ones. Three Gemini API keys/projects were used across runs. Task 4.3(b), the V1 vs V2 prompt comparison, is pending because of API quota limits.

Files: 01_ingest_clean.ipynb, 02_queries.sql, 03_model.ipynb, 04_genai.ipynb, notes_analysed.csv, test_risk_scores.csv, appointments_clean.csv, clinics_enriched.csv, load_data.sql, rejected_rows.json and the data/ folder.