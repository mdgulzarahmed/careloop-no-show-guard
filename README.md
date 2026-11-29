# CareLoop Clinics — No-Show Guard

**GitHub repository:** https://github.com/mdgulzarahmed/careloop-no-show-guard

## Project Overview

CareLoop Clinics — No-Show Guard is a data-driven project designed to analyse appointment no-shows and follow-up notes, identify reasons behind missed appointments, and support better patient follow-up.

## Project Summary

### Part 1 — Data Cleaning
1,020 raw bookings were reduced to 990 clean rows after removing 20 duplicates and 10 rows with unreadable dates or blank status. A total of 218 of 990 bookings (22.0%) were no-shows.

### Part 2 — SQL Analysis
The no-show rate rises with lead time. Bookings made further in advance show a higher no-show rate in the analysed dataset.

### Part 3 — Machine Learning
Logistic regression achieved a cross-validated ROC-AUC of 0.774. At threshold 0.35, the model flagged 49 of 198 test bookings, with precision 0.57, recall 0.57 and test ROC-AUC 0.79.

### Part 4 — GenAI Analysis
The GenAI workflow analysed follow-up notes using structured JSON responses and Pydantic validation.

- 6 valid responses
- 3 invalid responses
- 1 skipped blank note
- 6 of 9 expected root-cause matches
- 18 API calls in the notebook session

Some requests initially failed due to 503 server errors and 429 quota errors. Failed notes were subsequently re-run where possible without modifying or repairing model responses.

## Recommendation

Clinics can use the machine-learning model to identify bookings that may need additional follow-up before the appointment. The overall no-show rate was 22.0%, and the no-show rate increased with booking lead time in the analysed data.

The logistic regression model provides an interpretable approach for flagging bookings for follow-up. The results are exploratory and should be evaluated further before deployment in a real clinic environment.

## Model Selection

Logistic regression was selected based on its cross-validated ROC-AUC and interpretability. The threshold was selected using out-of-fold training predictions to balance precision and recall. The test set was used for final evaluation.

## GenAI Validation

The GenAI workflow used structured output and validation to check the generated root-cause classification, confidence, summary and recommended action.

Two invalid-input tests in Task 4.3(a) were caught using ValidationError:
- Confidence exceeding the permitted range.
- Missing required recommended_action field.

Task 4.3(b), comparing V1 and V2 prompts, remains pending due to API quota limitations.

## Part 4.4 — Reminder Analysis

The crosstab analysis included 10 follow-up notes. In the merged dataset, 5 of 10 appointments had reminder_sent recorded as No.

The reminder analysis is illustrative and based on the available follow-up-note sample.

## API Usage and Limitations

The notebook recorded 18 API calls during the session. AI Studio usage screenshots showed 62 total requests across the projects used during the process.

The workflow experienced 503 server errors and 429 quota errors. Some requests failed because of server availability and quota limitations. An accidental Run All execution also affected the notebook state during development.

Two Gemini projects were used during the troubleshooting process.

## Limitations

1. The 10 follow-up notes are illustrative and do not represent the full population of clinic patients.
2. The data are observational, so associations do not prove causation.
3. GenAI prompt comparison in Task 4.3(b) remains incomplete due to quota limitations.
4. GenAI classifications should be reviewed before being used in real clinical operations.

## Technologies Used

- Python
- Pandas
- SQL
- Scikit-learn
- Jupyter Notebook
- Gemini API
- Pydantic

## Project Files

- `01_ingest_clean.ipynb` — Data cleaning
- `02_queries.sql` — SQL analysis
- `03_model.ipynb` — Machine-learning analysis
- `04_genai.ipynb` — GenAI analysis and validation
- `notes_analysed.csv` — Analysed follow-up notes
- `appointments_clean.csv` — Cleaned appointments
- `clinics_enriched.csv` — Enriched clinic dataset
- `load_data.sql` — Data loading script

**Project status:** Parts 1, 2 and 3 completed. Part 4 completed partially, with prompt comparison pending due to quota limitations.