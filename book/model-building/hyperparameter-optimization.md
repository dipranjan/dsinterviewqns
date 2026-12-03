---
description: Learn hyperparameter optimization for ML interviews: Grid Search, Random Search, Bayesian optimization, Hyperband, and nested cross-validation.
---

# Hyperparameter Optimization

While building a machine learning model, many design choices need to be made as in how to define the model architecture. For example what should be the depth of my Decision Tree, how many trees should be present in my Random Forest, how many layers should be there in my Meural network, so on and so forth.

In most cases the optimal model architecture is not obvious or readily available to us. **This exploration to select the optimal model architecture automatically from a defined range of options is referred to as hyperparameter optimization or tuning.**

## What's a Hyperparameter?

[📚 Source](https://cloud.google.com/ai-platform/training/docs/hyperparameter-tuning-overview)

Hyperparameters contain the data that govern the training process itself.

Your training application handles **three categories of data** as it trains your model:

* Your **input data (also called training data)**, however, the values in your input data never directly become part of your model.
* Your **model's parameters** are the variables that your chosen machine learning technique uses to adjust to your data. For example, a deep neural network (DNN) is composed of processing nodes (neurons), each with an operation performed on data as it travels through the network. When your DNN is trained, each node has a weight value that tells your model how much impact it has on the final prediction. Those weights are an example of your model's parameters. In many ways, your model's parameters are the model—they are what distinguishes your particular model from other models of the same type working on similar data.
* Your **hyperparameters** are the variables that govern the training process itself. For example, part of setting up a deep neural network is deciding how many hidden layers of nodes to use between the input layer and the output layer, and how many nodes each layer should use. These variables are not directly related to the training data. They are configuration variables. Note that parameters change during a training job, while hyperparameters are usually constant during a job.

## Tuning

The process of Hyperparameter Tuning usually involves the following steps:

* Decide on the hyperparameters that is applicable for the model
* Provide a range or set of values for all the hyperparameters
* Run the training process on the set of parameter combinations to find the best hyperparameter which optimizes your model performance

Now this last step can be an extremely time and resource intensive process depending upon the model and range of the hyperparameters provided. There are many ways to perfrom the last step. Let's start with an example, suppose you are trying to optimize a XGBoost model and this is the **parameter space**:

* 'max\_depth': \[3,6,10],
* 'learning\_rate': \[0.01, 0.05, 0.1],
* 'n\_estimators': \[100, 500, 1000]

### Grid Search

Grid search will search all 27 combinations and find out the combination which gives the best possible value for the parameter of your choice. But the caveat being it takes huge amount of time and resources to perform grid search.

### Randomized Search

Same as Grid search, just that instead of searching the entire parameter space you randomly sample a subset of it, say you sample 10 of the 27 possible combinations. Random search might not give the best possible combination but in most cases it gives reasonably good result.

### Halving Grid Search

[📚 Source](https://scikit-learn.org/stable/modules/grid\_search.html#successive-halving-user-guide)

Successive halving (SH) is like a tournament among candidate parameter combinations. SH is an iterative selection process where all candidates (the parameter combinations) are evaluated with a small amount of resources at the first iteration. Only some of these candidates are selected for the next iteration, which will be allocated more resources. For parameter tuning, the resource is typically the number of training samples, but it can also be an arbitrary numeric parameter such as `n_estimators` in a random forest.

### Bayesian Optimization

[📚 Additional Material](http://neupy.com/2016/12/17/hyperparameter\_optimization\_for\_neural\_networks.html#bayesian-optimization)

Bayesian optimization (BO) is a global optimization method for noisy black-box functions. Applied to hyperparameter optimization, BO builds a probabilistic model of the function mapping from hyperparameter values to the objective evaluated on a validation set. By iteratively evaluating a promising hyperparameter configuration based on the current model, and then updating it, BO aims to gather observations revealing as much information as possible about this function and, in particular, the location of the optimum. It tries to balance exploration (hyperparameters for which the outcome is most uncertain) and exploitation (hyperparameters expected close to the optimum). In practice, BO has been shown to obtain better results in fewer evaluations compared to grid search and random search, due to the ability to reason about the quality of experiments before they are run.

In plain English, BO evaluates hyperparameters that appear more promising from past results, and finds better settings, rather than using random search with fewer iterations. The performance of the past hyperparameter affects future decisions.

### Evolutionary Optimization

Evolutionary hyperparameter optimization follows a process inspired by the biological concept of evolution:

* Create an initial population of random solutions (i.e., randomly generate tuples of hyperparameters, typically 100+)
* Evaluate the hyperparameters tuples and acquire their fitness function (e.g., 10-fold cross-validation accuracy of the machine learning algorithm with those hyperparameters)
* Rank the hyperparameter tuples by their relative fitness
* Replace the worst-performing hyperparameter tuples with new hyperparameter tuples generated through crossover and mutation
* Repeat steps 2-4 until satisfactory algorithm performance is reached or algorithm performance is no longer improving

### Population-based training

Population Based Training (PBT) learns both hyperparameter values and network weights. Multiple learning processes operate independently, using different hyperparameters. As with evolutionary methods, poorly performing models are iteratively replaced with models that adopt modified hyperparameter values and weights based on the better performers. This replacement model warm starting is the primary differentiator between PBT and other evolutionary methods. PBT thus allows the hyperparameters to evolve and eliminates the need for manual hypertuning. The process makes no assumptions regarding model architecture, loss functions or training procedures.

PBT and its variants are adaptive methods: they update hyperparameters during the training of the models. On the contrary, non-adaptive methods have the sub-optimal strategy to assign a constant set of hyperparameters for the whole training.

## Open Source Tools

[📚 Source](hhttps://neptune.ai/blog/best-tools-for-model-tuning-and-hyperparameter-optimization)

### Ray Tune

Ray provides a simple, universal API for building distributed applications. Tune is a Python library for experiment execution and hyperparameter tuning at any scale. Tune is one of the many packages of Ray. Ray Tune is a Python library that speeds up hyperparameter tuning by leveraging cutting-edge optimization algorithm such as Ax/Botorch, HyperOpt, and Bayesian Optimization at scale.

### Optuna

Optuna is designed specially for machine learning. It’s a black-box optimizer, so it needs an objective function. This objective function decides where to sample in upcoming trials, and returns numerical values (the performance of the hyperparameters). It uses different algorithms, such as GridSearch, Random Search, Bayesian and Evolutionary algorithms to find the optimal hyperparameter values.

### HyperOpt

Hyperopt is a Python library for serial and parallel optimization over awkward search spaces, which may include real-valued, discrete, and conditional dimensions. It uses Bayesian optimization algorithms for hyperparameter tuning, to choose the best parameters for a given model. It can optimize a large-scale model with hundreds of hyperparameters. HyperOpt requires 4 essential components for the optimization of hyperparameters: the search space, the loss function, the optimization algorithm, a database for storing the history (score, configuration).

### Scikit-Optimize

Scikit-Optimize is an open-source library for hyperparameter optimization in Python. It was developed by the team behind Scikit-learn. It’s relatively easy to use compared to other hyperparameter optimization libraries. It has sequential model-based optimization libraries known as Bayesian Hyperparameter Optimization (BHO). The advantage of BHO is that they find better model settings than random search in fewer iterations.

## Questions

<details>

<summary>[UBER] Cross-Validation and Why We Use It</summary>

Define the cross-validation process and explain the motivation behind using it when training machine learning models.

**Answer**

Imagine studying for an exam using *only* the practice test you accidentally memorized last night—you'd feel like a genius right up until question 1 of the real exam! That's what happens when a model is evaluated solely on its training data (or a single lucky train/validation split). **Cross-validation (CV)** fixes this by repeatedly testing how well your model generalizes to data it has never seen.

**1. How $$k$$-Fold Cross-Validation Works Step by Step**

1. **Hold out a final test set first** (never peek at it while tuning!).
2. **Shuffle and partition** the remaining training dataset into $$k$$ roughly equal subsets called **folds** (commonly $$k = 5$$ or $$k = 10$$).
3. **Iterate $$k$$ times:** In round $$j \in \{1, \dots, k\}$$:
   * Train the model (including *all* preprocessing steps!) on the other $$k - 1$$ folds.
   * Evaluate the metric (e.g., RMSE, Log-Loss, ROC-AUC) on the held-out fold $$j$$, producing score $$s_j$$.
4. **Aggregate the scores:** Compute the mean and spread across all $$k$$ folds:

$$\text{CV Score} = \frac{1}{k}\sum_{j=1}^{k} s_j, \qquad \text{SD} = \sqrt{\frac{1}{k - 1}\sum_{j=1}^{k}(s_j - \text{CV Score})^2}$$

**2. Why Cross-Validation Matters**

* **Catches overfitting early:** A model that memorizes training noise scores high on training data but drops sharply on held-out folds.
* **Reduces split luck & uses data efficiently:** Instead of sacrificing 20% of a small dataset forever inside one fixed validation split, *every* sample gets to act as validation once and training $$k - 1$$ times—giving both lower variance estimates and stability diagnostics (high fold-to-fold SD warns your model is brittle!).
* **Safe hyperparameter tuning:** Comparing Grid Search or Bayesian Optimization candidates via CV avoids picking hyperparameters that happened to get lucky on one single validation slice.

**3. Variants & Common Interview Traps**

* **Stratified $$k$$-Fold:** Preserves class proportions in every fold (essential for imbalanced classification!).
* **Group $$k$$-Fold:** Keeps all rows for the same user/store/patient inside the same fold so you don't leak entity identity across train and validation.
* **Time-Series Split:** Never randomly shuffle temporal data—always validate chronologically on future windows!
* **Data-leakage trap:** Scalers, imputers, encoders, and feature selectors must be fit **strictly inside each training fold** (e.g., via `scikit-learn` `Pipeline`), never on the entire dataset beforehand!

</details>

---

## Related Chapters

* [Bias/Variance Tradeoff](../algorithms/bias-variance-tradeoff.md)
* [Tree-Based Approaches](../algorithms/tree-based-approaches.md)
* [Algorithms Overview](../algorithms/overview.md)
