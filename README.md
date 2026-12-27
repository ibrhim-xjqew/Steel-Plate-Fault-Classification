# Steel Plate Fault Classification

A COE 292 Introduction to Artificial Intelligence team project on multiclass classification of steel-plate surface faults. The objective is to classify each recorded defect into one of seven fault categories to support industrial quality-control review.

## Project at a glance

- **Dataset:** 1,941 records, 27 numeric features, seven fault classes.
- **Models:** K-nearest neighbors (K-NN), support vector machine (SVM), and multilayer perceptron (MLP).
- **Evaluation:** shared five-fold stratified cross-validation with macro F1 and accuracy.
- **Preprocessing:** `StandardScaler` is fitted within each model pipeline on the training fold.

## Results

The final report records mean accuracy of 0.7300 for K-NN, 0.7620 for SVM, and 0.7604 for MLP. The MLP has the highest mean macro F1 (0.7822), while the SVM has the highest mean accuracy (0.7620). The 0.003 macro-F1 difference between MLP and SVM is small relative to fold-to-fold variability, so the report treats the results as close rather than a decisive MLP win.

A key finding is that the largest recurring confusion is between the catch-all `Other` class and `Bumps`, suggesting that label quality and class definition constrain performance as much as model choice.

## Repository contents

```text
.
├── data/
│   └── steel-plate-faults.csv
├── development/
│   └── preliminary-results.docx
├── notebooks/
│   └── steel-plate-fault-classification.ipynb
├── presentation/
│   └── classifying-steel-plate-faults-team-presentation.pptx
├── reports/
│   └── final-report.pdf
└── requirements.txt
```

- `reports/final-report.pdf` — final report; other team members' names and student identifiers have been omitted from this public-ready copy.
- `development/preliminary-results.docx` — preliminary report retained as a development record, with other team members' names omitted.
- `presentation/` — final team presentation. Teammate names are anonymized in the slides and speaker notes; Ibrahim's own attribution is retained.
- `notebooks/` — project analysis notebook, with its dataset path adjusted for this repository layout.
- `data/` — CSV dataset used in the analysis.

## Run the notebook

From the repository root:

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/steel-plate-fault-classification.ipynb
```

The notebook also supports being opened with `notebooks/` as the working directory. It expects the CSV at `data/steel-plate-faults.csv` relative to the repository root.

## Dataset source

Buscema, M., Terzi, S., & Tastle, W. (2010). *Steel Plates Faults* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5J88N

## Demonstration

The final report includes a video walkthrough: [COE 292 project demonstration](https://youtu.be/_qWhrs7mSvA).

## Notes

This repository preserves the submitted team project and its supporting analysis. The notebook is provided as a reproducibility aid; running the full grid searches may take some time depending on the machine.
