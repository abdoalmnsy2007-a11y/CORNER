# TeaM C0RnER — Student Performance Analysis (LAB 06)

A data analysis and introductory machine-learning project exploring how study
time, student absences, and previous grades relate to students' final grades.

## Scientific Questions

1. Is there a relationship between study time (`studytime`) and the final
   grade (`G3`), and can study time predict `G3`?
2. How does the final grade differ across absence groups, and how do previous
   grades (`G1`, `G2`) relate to `G3`?

## Dataset

- **Source:** Student Performance Dataset on Kaggle —
  https://www.kaggle.com/datasets/ahmedmohamed33116/student-performance-dataset
- **Size:** 395 students, 33 columns. Used for educational purposes.
- **Main variables:** `studytime` (1 = <2h, 2 = 2–5h, 3 = 5–10h, 4 = >10h),
  `absences`, `G1`, `G2`, and `G3` (final grade, 0–20).
- Absence groups (0, 1–5, 6+) were created for this analysis; they are not
  original categories in the dataset.

## Files

| File | Description |
|------|-------------|
| `TeaM_C0RnER_Lab06.ipynb` | Final notebook: exploration, cleaning, descriptive statistics, visualization, group comparisons, regression, Bonus, testing, conclusion |
| `student_data.csv` | Dataset used by the notebook |
| `lab06_test_predictions.csv` | Actual vs predicted `G3` on the 79-student test set |
| `Student_Performance_Documentation.pdf` | Project documentation report |
| `README.md` | This file |

## How to Run

1. Open `TeaM_C0RnER_Lab06.ipynb` in Google Colab (or Jupyter).
2. Keep `student_data.csv` in the same folder as the notebook. On Colab, if
   the file is not present, the loading cell asks you to upload it.
3. Run all cells from top to bottom (Runtime → Run all).
4. The notebook regenerates `lab06_test_predictions.csv` and ends with a
   testing cell that prints `ALL TESTS COMPLETED!`.

Requirements: Python 3 with `pandas`, `numpy`, `matplotlib`, `seaborn`,
`scipy`, and `scikit-learn` (all preinstalled on Google Colab).

## Key Results

- Mean final grade `G3` = 10.42 (SD 4.58); mean `G1` = 10.91, mean `G2` = 10.71.
- Study time correlates only weakly with `G3` (r = 0.098). The all-data
  regression line is `G3 = 9.33 + 0.53 × studytime`, and mean grade
  differences across study-time groups are not statistically significant
  (one-way ANOVA p = 0.1607).
- Absence groups differ significantly in mean `G3` (ANOVA p ≈ 5.37×10⁻⁸),
  but the zero-absence group has the lowest mean in this sample (8.44), so
  the result is an association in this sample, not proof of causation.
- Previous grades correlate strongly with `G3`: G1 & G2 = 0.85,
  G1 & G3 = 0.80, G2 & G3 = 0.91.
- Simple linear regression on study time does not predict `G3` usefully:
  test MAE = 3.68 vs baseline MAE = 3.65, test R² = -0.048. The notebook
  explains why R² is negative and tests improved models as a Bonus.

## Team

| Member | Role | Contribution |
|--------|------|--------------|
| Ahmed Mohamed Moawad Ali | Team Leader | Overall supervision, submission stages M1–M4, code review, final submission |
| Youssef Nagy Abdel Masih Sadek | Programming | Colab environment, importing data with Pandas, data cleaning |
| Mariam Hany Fayez | Data Analysis | Descriptive statistics and group comparisons |
| Mimi Ishaq Gad | Machine Learning | Bonus: simple linear regression and sampling comparison |
| Elizabeth Ibrahim Magdy Iskandar | Graphics & Animation | Histogram, box plot, scatter plot, presentation visuals |
| Kenzi Emad Ahmed Ismail | UI/UX Design | Notebook organization with Markdown headings |
| Mary Doss Milad | Testing | Running cells in order and verifying results |
| Mennat Allah Mohamed Sary | Documentation | Final report and the three main findings |
| Mirna Adel Aziz Naguib | Documentation | Documenting data cleaning and column descriptions, reviewing the report |
| Abdelrahman Ali Abdallah | GitHub & Integration | GitHub repository, uploading notebook/data/report, submission links |

## AI Disclosure

AI tools were used to assist with reviewing the project organization and
drafting parts of the documentation. The code, analysis, and results were
reviewed by the team members.
