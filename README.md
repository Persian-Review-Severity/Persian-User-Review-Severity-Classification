# Persian User Review Severity Classification

A manually labeled dataset of **2,000 Persian app reviews** , annotated for the severity of the problem each review reports.

The dataset is in [`labeled_dataset.xlsx`](labeled_dataset.xlsx).

## Severity levels

Severity is judged by the **nature and consequence of the problem**, not by tone or words such as "urgent".

| Label | Severity | Definition | Example | Reviews |
|:---:|---|---|---|---:|
| 3 | Critical | Direct financial loss, money deducted without service, unauthorized access or account security issue | Money was deducted but the package was not activated | 237 |
| 2 | High | The core service cannot be used (ordering, login, payment), the app does not open or install, or support is completely unresponsive | The app cannot be installed on Android 8 | 470 |
| 1 | Medium | A real problem with limited impact or loss, or with a workaround | Delayed order, bug, discount not applied | 517 |
| 0 | Low | Minor dissatisfaction, suggestion, visual issue or no problem | "Please add night mode" | 776 |

## Annotation process

1. **Blind labeling.** App name, star rating, date and like count were kept in a separate sheet. Annotators judged the review text only.
2. **Random order.** Reviews were shuffled so that similar reviews or reviews of one app did not appear together.
3. **Shared set.** Both annotators independently labeled the first 500 reviews.
4. **Guideline update.** Labels were compared, the guideline was updated and disagreements were reviewed.
5. **Final labels.** For remaining disagreements, the label most consistent with the guideline was chosen.
6. **Split.** The other 1,500 reviews were divided between the two annotators (749 and 751) and labeled with the updated guideline.

## Inter-annotator agreement

Measured on the shared 500 reviews, **after the disagreement review** (not on the initial independent labels).

| Metric | Value |
|---|---:|
| Matching labels | 418 (83.6%) |
| Disagreements | 82 (16.4%) |
| Expected chance agreement | 28.8% |
| Cohen's kappa | 0.770 |
| Linear weighted kappa | 0.826 |
| Quadratic weighted kappa | 0.872 |

A kappa of 0.770 is "substantial agreement" on the Landis and Koch scale. The higher weighted values show that most disagreements were between neighboring levels.

### Confusion matrix

| Annotator 1 \ Annotator 2 | 0 | 1 | 2 | 3 | Total | Specific agreement |
|:---:|---:|---:|---:|---:|---:|---:|
| **0** | 174 | 17 | 2 | 0 | 193 | 90.4% |
| **1** | 12 | 88 | 7 | 1 | 108 | 74.6% |
| **2** | 3 | 18 | 113 | 1 | 135 | 83.7% |
| **3** | 3 | 5 | 13 | 43 | 64 | 78.9% |
| **Total** | 192 | 128 | 135 | 45 | 500 | |

Level 1 was the most ambiguous, especially its boundary with levels 0 and 2.

## Label distribution

| Part | 0 | 1 | 2 | 3 | Total |
|---|---:|---:|---:|---:|---:|
| Shared 500 | 191 | 113 | 131 | 65 | 500 |
| Full dataset | 776 | 517 | 470 | 237 | 2,000 |

## Rules for borderline cases

| Case | Rule |
|---|---|
| App does not open or install (including "Android above 8 only") | 2 |
| Money deducted and not returned, or service not delivered | 3 |
| Order cancelled and money returned | 1 |
| Unwanted debt or charge (wrong debt, repeated deduction) | 3 |
| High price or delivery fee | 0 |
| Wrong or defective item the user cannot return | 3 |
| Logged out of the app, login code not received, payment error | 2 |
| Defect in a secondary feature | 1 |
| Support completely unresponsive | 2 |
| Unresponsive support with financial loss | 3 |
| Complaint about not winning a prize, or about advertising | 0 |
| Points or prize that should have been recorded but were not | 1 |
| Suggestions and preferences (night mode, deleting history, frequent updates) | 0, unless they prevent use |
| Several problems in one review | The most severe one decides |
| Praise together with a complaint | Label the problem mentioned |

## File contents

| Sheet | Content |
|---|---|
| `Labeling` | Review ID, text, final severity label and label source |
| `Agreement_500` | Both annotators' labels on the shared set |
| `Agreement_Statistics` | Confusion matrix |
| `Metadata` | App, category, rating, date and likes |
| `Summary` | Counts per app |
| `Guide` | Short annotation guideline |

> ⚠️ Please delete this line and commit the change.
