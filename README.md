# Wall Crack Detection with Classical Machine Learning

Classifying wall photos as **crack** or **no crack** using hand-crafted image features
and classical machine learning algorithms.

This is a course project for the Machine Learning course at
Bilecik Şeyh Edebali University, Department of Computer Engineering.

## Goal

- Build a balanced dataset of wall photos collected by the author.
- Extract numeric features that describe cracks (thin, dark, winding lines).
- Compare five classical algorithms:
  - k-Nearest Neighbors (k-NN)
  - Gaussian Naive Bayes
  - Decision Tree with entropy (ID3 / C4.5)
  - Decision Tree with Gini index (CART)
  - Multilayer Perceptron with sigmoid activation (MLP)

## Documentation

- [Data collection guidelines](docs/data_collection.md)

## Project status

Work in progress. Dataset, code, results and the report will be added step by step.

## Setup

```bash
pip install -r requirements.txt
```
