# PCA Project With SVM on Gene Expression Data

## Overview

This project is a PCA-focused study of high-dimensional gene expression cancer classification.
Instead of comparing multiple models, it uses a single classifier, SVM, so the effect of PCA is easier to isolate, justify, and explain.

The main notebook is `cancer_pca_svm_study.ipynb`. It is structured to answer five core questions:

1. Why is PCA needed for this dataset?
2. Why is 50 components a reasonable choice?
3. How does SVM perform with and without PCA?
4. What does PCA help with, and what does it lose?
5. Why does it matter that PCA is unsupervised?

## Project Goal

The goal of this project is not only to use PCA, but to demonstrate practical understanding of PCA in a real machine learning workflow.

To do that, the notebook compares:

- scaled raw features plus SVM
- scaled features plus PCA plus SVM

This makes the contribution of PCA measurable rather than assumed.

## Why PCA Matters Here

Gene expression datasets typically contain a large number of features relative to the number of samples. In this kind of high-dimensional setting:

- many features are correlated or redundant,
- noise can make modeling harder,
- overfitting risk is higher,
- training can become less tractable,
- direct visualization is not possible in the original feature space.

PCA helps compress the feature space into a smaller number of orthogonal components that preserve most of the variance in the input data.

PCA is also **unsupervised**. It does not use the cancer labels when constructing components. It only looks at the structure of the input features and finds directions of maximum variance.

## Dataset

This project uses the UCI Gene Expression Cancer RNA-Seq dataset:

- Source: https://archive.ics.uci.edu/dataset/401/gene+expression+cancer+rna+seq
- Feature file: `csv/gene_expression_cancer/data.csv`
- Label file: `csv/gene_expression_cancer/labels.csv`

The notebook works with these cancer classes:

- BRCA
- COAD
- KIRC
- LUAD
- PRAD


The notebook includes:

- dataset loading and target encoding,
- leakage-safe train/test splitting,
- a no-PCA SVM baseline,
- a PCA component sweep,
- focused evaluation with 50 PCA components,
- baseline vs PCA comparison,
- explained variance and component-tradeoff plots,
- classification reports,
- a discussion of PCA benefits and limitations.

## Method

### 1. Load and Prepare the Data

The notebook loads the gene expression features and labels from CSV files, removes the extra index column, and encodes the class labels.

### 2. Split Before Preprocessing

The data is split into training and test sets before scaling or PCA. This avoids leakage from the test set into preprocessing.

### 3. Build the No-PCA Baseline

The baseline model is:

- `StandardScaler` plus `SVC`

This establishes how well SVM performs on scaled raw features without dimensionality reduction.

### 4. Sweep PCA Component Counts

The notebook evaluates several PCA dimensions:

- 10
- 25
- 50
- 100
- 200

This shows whether PCA improves, preserves, or hurts performance as dimensionality changes.

### 5. Evaluate PCA With 50 Components

Fifty components are evaluated as a practical tradeoff between:

- dimensionality reduction,
- retained variance,
- and classification performance.

### 6. Compare Baseline vs PCA

The same SVM is compared in two conditions:

- without PCA,
- with PCA using 50 components.

This is the key experiment in the project.

## What the Notebook Demonstrates

This project is designed to show more than PCA usage. It demonstrates:

- correct preprocessing order,
- understanding of PCA as an unsupervised method,
- dimensionality reduction in a realistic high-dimensional dataset,
- comparison between a no-PCA baseline and a PCA-enhanced pipeline,
- component selection through cross-validation and explained variance,
- awareness of the tradeoff between compression and interpretability.

## Visualizations

The notebook includes visual outputs for:

- cumulative explained variance,
- SVM performance across PCA component counts,
- baseline vs PCA comparison.

These plots help explain both the statistical and practical effect of PCA.

## What PCA Helps and What It Loses

### What PCA Helps With

- reducing dimensionality,
- suppressing redundancy and some noise,
- improving tractability in high-dimensional settings,
- making lower-dimensional analysis and visualization possible.

### What PCA Loses

- direct interpretability of original gene features,
- possible class-discriminative information that is not aligned with maximum variance,
- biological readability of the transformed components.


## Requirements

This project uses:

- pandas
- numpy
- matplotlib
- scikit-learn
