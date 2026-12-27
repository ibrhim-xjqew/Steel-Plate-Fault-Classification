# Steel plate fault classification

Steel plates come off the line with scratches, stains, bumps and other surface faults. Can a computer name the fault from measurements alone? In this COE 292 (Introduction to AI) team project at KFUPM, we trained three machine learning models on 1,941 real defects to find out.

![Title slide: each dot is one real steel defect](images/cover.jpg)

## The task

Each defect comes with 27 measurements, such as its size, position and brightness. The model has to pick one of seven fault types.

![Slide showing 27 measurements going in and one of 7 fault types coming out](images/problem.jpg)

## Results

The best models name the right fault about 76% of the time.

| Model | Accuracy | Macro F1 | Time to train and test |
|---|---:|---:|---:|
| K-nearest neighbors (K = 7) | 0.730 | 0.750 | 0.23 s |
| Support vector machine (RBF, C = 10) | **0.762** | 0.779 | 0.91 s |
| Neural network (100 and 50 units, tanh) | 0.760 | **0.782** | 39.0 s |

Macro F1 gives every fault type equal weight, so a model cannot score well by handling only the common ones. The neural network and the support vector machine are effectively tied, and the support vector machine is about 43 times faster.

![Results slide with scores for each fault type](images/results.jpg)

## What we learned

All three models make the same main mistake: they label "Other" faults as "Bumps". "Other" is a catch-all category with no clear pattern to learn, so better labels would probably help more than a better model.

![Confusion matrices for the three models](images/confusion-matrices.jpg)

## Method

- Five-fold stratified cross-validation, with the same folds for every model
- Feature scaling fitted on the training folds only, so no test data leaks in
- Settings chosen by grid search on macro F1. Tuning and scoring used the same folds, so the scores are slightly optimistic.

## Run it

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/steel-plate-fault-classification.ipynb
```

The neural network grid search can take several minutes.

## Files

- [Final report (PDF)](reports/final-report.pdf)
- [Slides (PDF)](presentation/classifying-steel-plate-faults-team-presentation.pdf), also as [PowerPoint with a demo clip and speaker notes](presentation/classifying-steel-plate-faults-team-presentation.pptx)
- [Notebook](notebooks/steel-plate-fault-classification.ipynb) and [dataset](data/steel-plate-faults.csv)
- [Preliminary report (Word)](development/preliminary-results.docx)
- [Video walkthrough](https://youtu.be/_qWhrs7mSvA)

Dataset: Buscema, M., Terzi, S., & Tastle, W. (2010). *Steel Plates Faults*. UCI Machine Learning Repository. https://doi.org/10.24432/C5J88N

My teammates' names and all student IDs have been removed.
