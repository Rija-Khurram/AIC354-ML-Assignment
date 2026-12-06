# AIC354-ML-Assignment

**Course:** Machine Learning Fundamentals (AIC354)
**Assignment:** 3 - Implementation and Evaluation of Machine Learning Algorithms Using Python
**Student:** Rija Khurram | **Reg. No.:** [SP24-BCS-099]
**University:** COMSATS University Islamabad, Sahiwal Campus
**Instructor:** Raheela Shahzadi

## About This Assignment

This repository contains my solution to Assignment 3, which covers two main topics in machine learning: **Clustering** (K-Means, DBSCAN and Hierarchical Clustering) and **Artificial Neural Networks with Backpropagation**. The assignment uses real-world scenarios to explain how each algorithm works, when to use it and what its limitations are.

## Introduction to Clustering

Clustering is an unsupervised learning technique that groups similar data points together without using predefined labels. It helps discover hidden patterns in data, such as customer groups or dense geographic areas.

- **K-Means:** divides data into K clusters by assigning each point to the nearest centroid. The number of clusters is chosen with methods like the elbow method or silhouette score.
- **DBSCAN:** groups points by density using Epsilon and MinPts. It finds clusters of any shape and marks isolated points as noise.
- **Hierarchical Clustering:** builds a tree of clusters (a dendrogram) by merging or splitting groups step by step.

![Clustering](Images/Clustering.png)

## Introduction to Artificial Neural Networks

An Artificial Neural Network (ANN) is a model inspired by the brain. It has an input layer, hidden layers and an output layer. Each connection has a weight and each neuron has a bias, and activation functions let the network learn complex patterns.

Training works in two passes:

1. **Forward propagation:** the inputs pass through the layers to produce a prediction, and the loss function measures the error.
2. **Backpropagation:** the error is sent backward through the network, gradients are calculated with the chain rule, and gradient descent updates the weights and biases.

![ANN and Backpropagation](Images/ANN-Backpropagation.png)

## Summary of Concepts Learned

- Clustering is unsupervised learning and needs no labels.
- K-Means is fast but needs K in advance and is sensitive to outliers and feature scales.
- DBSCAN handles noise and irregular cluster shapes without needing K.
- A dendrogram helps choose the number of clusters in hierarchical clustering, and single and complete linkage can give different results.
- Weights, bias and activation functions are the building blocks of a neural network.
- The loss function tells the network how wrong its prediction is.
- Backpropagation and gradient descent reduce the loss over many training epochs.
- The learning rate matters: too high makes training unstable, too low makes it very slow.

## Repository Contents

```
AIC354-ML-Assignment/
├── README.md
├── Assignment-03.pdf
└── Images/
    ├── Clustering.png
    └── ANN-Backpropagation.png
```

## Full Assignment

The complete solved assignment is available in [Assignment-03.pdf](Assignment-03.pdf).

## Hashtags

#MachineLearning #Clustering #KMeans #DBSCAN #ArtificialNeuralNetworks #Backpropagation #ComputerScience