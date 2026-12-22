# Email Spam Detection with Weka

A comparative machine learning study of **SVM (SMO)**, **Naïve Bayes**, and **ZeroR** for classifying emails as spam or not spam.

This was a team project for the Machine Learning course (CS1461) at Imam Mohammad Ibn Saud Islamic University.

## My contribution

I obtained the Spambase dataset from the UCI Machine Learning Repository and conducted the classification experiments in Weka using the three algorithms, evaluating their performance across different configurations.

## Dataset & methodology

- **Dataset:** 4,601 emails, 57 features, and one binary class (2,788 non-spam and 1,813 spam).
- **Tool:** Weka Explorer (ARFF format).
- **Evaluation:** stratified 10-fold cross-validation (seed 1).
- **Experiments:** three SVM kernels with C = 0.1, 1, and 10; Naïve Bayes with and without internal supervised discretization; ZeroR as the baseline.

## Results

| Classifier | Accuracy (original) | F1 (original) | Accuracy (pre-discretized) | F1 (pre-discretized) |
|---|---:|---:|---:|---:|
| ZeroR | 60.60% | — | 60.60% | — |
| Naïve Bayes (-D) | 89.85% | 0.866 | 90.20% | 0.871 |
| SVM (NormalizedPoly, C = 10) | **92.74%** | **0.908** | **94.39%** | **0.928** |

SVM achieved the best reported performance. ZeroR detected no spam, demonstrating why accuracy alone is insufficient on imbalanced data.

**Limitation:** Discretization was applied to the full dataset before cross-validation in the pre-discretized experiments, which may introduce data leakage and inflate the results. A stricter evaluation would fit the filter within each training fold using Weka's FilteredClassifier.

## Repository contents

| File | Description |
|---|---|
| [spambase.arff](spambase.arff) | Prepared dataset |
| [spambase_discretized.arff](spambase_discretized.arff) | Supervised-discretized dataset |
| [experiment_results.csv](experiment_results.csv) | Full results for all 15 runs |

## Reproducing the experiments

Open either ARFF file in [Weka Explorer](https://www.cs.waikato.ac.nz/ml/weka/), select the last attribute as the class, and use 10-fold cross-validation (seed 1). Test SMO with PolyKernel and NormalizedPolyKernel (exponent 1) or RBFKernel (gamma 0.01), with C = 0.1, 1, and 10. For Naïve Bayes, compare supervised discretization on and off; use ZeroR as the baseline. See the CSV for the configurations and results of all runs.

## Dataset source

[Spambase](https://archive.ics.uci.edu/dataset/94/spambase) — Hopkins, M., Reeber, E., Forman, G., & Suermondt, J. (1999), UCI Machine Learning Repository. [DOI: 10.24432/C53G6X](https://doi.org/10.24432/C53G6X).

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Adaptations: ARFF conversion, nominal class conversion, and supervised discretization.
