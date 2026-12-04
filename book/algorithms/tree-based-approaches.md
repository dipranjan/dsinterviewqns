---
description: "Learn tree-based machine learning models: Decision Trees, Gini vs. entropy, Random Forests, bagging, AdaBoost, Gradient Boosting, and XGBoost."
---

# Tree based approaches

Tree-based models partition feature space using hierarchical splits and power many top-performing tabular machine learning pipelines. This chapter covers Decision Trees, Random Forests, bagging, AdaBoost, Gradient Boosting, and common interview questions.

<figure><img src="../.gitbook/assets/image13 (1).png" alt="Tree based approaches diagram in Tree Based Approaches"><figcaption></figcaption></figure>

## Decision Tree

A decision tree is a flowchart-like structure in which each internal node represents a "test" on an attribute (e.g., whether a coin flip comes up heads or tails), each branch represents the outcome of the test, and each leaf node represents a class label (decision taken after computing all attributes). It is immensly popular primarily due to its ease of explanation which is often a critical requirement in business.

Decision Trees follow Sum of Product (SOP) representation. The Sum of product (SOP) is also known as Disjunctive Normal Form. For a class, every branch from the root of the tree to a leaf node having the same class is conjunction (product) of values, different branches ending in that class form a disjunction (sum).

The primary challenge in the decision tree implementation is to identify which attributes do we need to consider as the root node and each level. Handling this is to know as the attribute selection. We have different attributes selection measures to identify the attribute which can be considered as the root note at each level.

The decision of making strategic splits heavily affects a tree’s accuracy. The decision criteria are different for classification and regression trees.

Decision trees use multiple algorithms to decide to split a node into two or more sub-nodes. The creation of sub-nodes increases the homogeneity of resultant sub-nodes. In other words, we can say that the purity of the node increases with respect to the target variable. The decision tree splits the nodes on all available variables and then selects the split which results in most homogeneous sub-nodes.

<figure><img src="../.gitbook/assets/image11 (1).png" alt="Decision Tree"><figcaption><p>Decision Tree</p></figcaption></figure>

The algorithm selection is also based on the type of target variables. Let us look at some algorithms used in Decision Trees:

* ID3 → (extension of D3)
* C4.5 → (successor of ID3)
* CART → (Classification And Regression Tree)
* CHAID → (Chi-square automatic interaction detection Performs multi-level splits when computing classification trees)
* MARS → (multivariate adaptive regression splines)

The ID3 algorithm builds decision trees using a top-down greedy search approach through the space of possible branches with no backtracking. A greedy algorithm, as the name suggests, always makes the choice that seems to be the best at that moment.

### Steps in the ID3 algorithm:

* It begins with the original set as the root node.
* On each iteration of the algorithm, it iterates through the unused attributes of the set and calculates a measure of Homogeneity:
  * **Gini Index:** Gini Index uses the probability of finding a data point with one label as an indicator for homogeneity — if the dataset is completely homogeneous, then the probability of finding a datapoint with one of the labels is 1 and the probability of finding a data point with the other label is zero
  * **Information Gain / Entropy-based:** The idea is to use the notion of entropy which is a central concept in information theory. Entropy quantifies the degree of disorder in the data. Entropy is always a positive number between zero and 1. Another interpretation of entropy is in terms of information content. A completely homogeneous dataset has no information content in it (there is nothing non-trivial to be learnt from the dataset) whereas a dataset with a lot of disorder has a lot of latent information waiting to be learnt.
  * For Regression models the split can happen by checking metrics like $$R^2$$
* It then selects the attribute which has the smallest Entropy or Largest Information gain
* The set is then split by the selected attribute to produce a subset of the data
* The algorithm continues to recur on each subset, considering only attributes never selected before

Decision trees have a strong tendency to overfit the data. So practical uses of the decision tree must necessarily incorporate some ’regularization’ measures to ensure the decision tree built does not become more complex than is necessary and starts to overfit. There are broadly two ways of regularization on decision trees:

* **Truncation:** Truncate the decision tree during the training (growing) process preventing it from degenerating into one with one leaf for every data point in the training dataset. Below criterion are used to decide if the decision tree needs to be grown further:
  * Minimum Size of the Partition for a Split: Stop partitioning further when the current partition is small enough.
  * Minimum Change in Homogeneity Measure: Do not partition further when even the best split causes an insignificant change in the purity measure (difference between the current purity and the purity of the partitions created by the split).
  * Limit on Tree Depth: If the current node is farther away from the root than a threshold, then stop partitioning further.
  * Minimum Size of the Partition at a Leaf: If any of partitions from a split has fewer than this threshold minimum, then do not consider the split. Notice the subtle difference between this condition and the minimum size required for a split.
  * Maxmimum number of leaves in the Tree: If the current number of the bottom-most nodes in the tree exceeds this limit then stop partitioning.
* **Pruning:** Let the tree grow to any complexity. However add a post-processing step in which we prune the tree in a bottom-up fashion starting from the leaves. It is more common to use pruning strategies to avoid overfitting in practical implementations. One popular approach to pruning is to use a validation set. This method called reduced-error pruning, considers every one of the test (non-leaf ) nodes for pruning. Pruning a node means removing the entire subtree below the node, making it a leaf, and assigning the majority class (or the average of the values in case it is regression) among the training data points that pass through that node. A node in the tree is pruned only if the decision tree obtained after the pruning has an accuracy that is no worse on the validation dataset than the tree prior to pruning. This ensures that parts of the tree that were added due to accidental irregularities in the data are removed, as these irregularities are not likely to repeat.

### Hyperparameters

Though there are various ways to truncate or prune trees, the `DecisionTreeClassifier` function in sklearn provides the following hyperparameters which you can control:

* `criterion (Gini/IG or entropy)`: It defines the function to measure the quality of a split. Sklearn supports “gini” criteria for Gini Index & “entropy” for Information Gain. By default, it takes the value “gini”.
* `max_features`: It defines the no. of features to consider when looking for the best split
* `max_depth`: denotes maximum depth of the tree. It can take any integer value or None. If None, then nodes are expanded until all leaves are pure or until all leaves contain less than min\_samples\_split samples. By default, it takes “None” value.
* `min_samples_split`: This tells above the minimum no. of samples reqd. to split an internal node
* `min_samples_leaf`: The minimum number of samples required to be at a leaf node

## Random Forest

_Ensemble means a group of things viewed as a whole rather than individually. In ensembles, a collection of models is used to make predictions, rather than individual models. Arguably, the most popular in the family of ensemble models is the random forest: an ensemble made by the combination of a large number of decision trees._

For an ensemble to work, each model of the ensemble should comply with the following conditions:

* Each model should be diverse. Diversity ensures that the models serve complementary purposes, which means that the individual models make predictions independent of each other.
* Each model should be acceptable. Acceptability implies that each model is at least better than a random model.

Random forests are created using a special ensemble method called **bagging (Bootstrap Aggregation)**. Bootstrapping means creating bootstrap samples from a given data set. A bootstrap sample is created by sampling the given data set uniformly and with replacement. A bootstrap sample typically contains about $$30$$-$$70$$% data from the data set. Aggregation implies combining the results of different models present in the ensemble.

### Steps

* Create a bootstrap sample from the training set
* Now construct a decision tree using the bootstrap sample. While splitting a node of the tree, only consider a random subset of features. Every time a node has to split, a different random subset of features will be considered.
* Repeat the steps 1 and 2 for $$n$$ times, to construct $$n$$ trees in the forest. Remember each tree is constructed independently, so it is possible to construct each tree in parallel.
* While predicting a test case, each tree predicts individually, and the final prediction is given by the majority vote of all the trees

### OOB (Out-of-Bag) Error

The OOB error is calculated by using each observation of the training set as a test observation. Since each tree is built on a bootstrap sample, each observation can used as a test observation by those trees which did not have it in their bootstrap sample. All these trees predict on this observation and you get an error for a single observation. The final OOB error is calculated by calculating the error on each observation and aggregating it.

It turns out that the OOB error is as good as cross validation error.

### Advantages

* A random forest is more stable than any single decision tree because the results get averaged out; it is not affected by the instability and bias of an individual tree.
* A random forest is immune to the curse of dimensionality since only a subset of features is used to split a node.
* You can parallelize the training of a forest since each tree is constructed independently.
* You can calculate the OOB (Out-of-Bag) error using the training set which gives a really good estimate of the performance of the forest on unseen data. Hence there is no need to split the data into training and validation; you can use all the data to train the forest.

### Hyperparameters

* `n_estimators`: The number of trees in the forest.
* `criterion`: The function to measure the quality of a split. Supported criteria are “gini” for the Gini impurity and “entropy” for the information gain. This parameter is tree-specific.
* `max_features`: The number of features to consider when looking for the best split
* `max_depth`: The maximum depth of the tree
* `min_samples_split`: The minimum number of samples required to split an internal node
* `min_samples_leaf`: The minimum number of samples required to be at a leaf node
* `min_weight_fraction_leaf`: The minimum weighted fraction of the sum total of weights (of all the input samples) required to be at a leaf node. Samples have equal weight when sample\_weight is not provided
* `max_leaf_nodes`: Grow trees with max\_leaf\_nodes in best-first fashion. Best nodes are defined as relative reduction in impurity
* `min_impurity_split`: Threshold for early stopping in tree growth. A node will split if its impurity is above the threshold, otherwise it is a leaf

## Ensemble Learning

Ensemble Learning is called the Wisdom of the crowd. Combine multiple weak models/learners into one predictive model to reduce bias, variance and/or improve accuracy.

* **Bagging:** Trains N different weak models (usually of same types – homogenous) with N non-overlapping subset of the input dataset in parallel. In the test phase, each model is evaluated. The label with the greatest number of predictions is selected as the prediction. Bagging methods reduces variance of the prediction
* **Boosting:** Trains N different weak models (usually of same types – homogenous) with the complete dataset in a sequential order. The datapoints wrongly classified with previous weak model is provided more weights to that they can be classified by the next weak leaner properly. In the test phase, each model is evaluated and based on the test error of each weak model, the prediction is weighted for voting. Boosting methods decreases the bias of the prediction.
* **Stacking:** Trains N different weak models (usually of different types – heterogenous) with one of the two subsets of the dataset in parallel. Once the weak learners are trained, they are used to trained a meta learner to combine their predictions and carry out final prediction using the other subset. In test phase, each model predicts its label, these set of labels are fed to the meta learner which generates the final prediction.

<figure><img src="../.gitbook/assets/image25.png" alt="Comparison for the above 3 methods (Source"><figcaption><p>Comparison for the above 3 methods <a href="https://www.cheatsheets.aqeel-anwar.com">(Source)</a></p></figcaption></figure>

## Boosting

Boosting was first introduced in 1997 by Freund and Schapire in the popular algorithm, AdaBoost. It was originally designed for classification problems. Since its inception, many new boosting algorithms have been developed those tackle regression problems also and have become famous as they are used in the top solutions of many Kaggle competitions.

An ensemble is a collection of models which ideally should predict better than individual models. The key idea of boosting is to create an ensemble which makes high errors only on the less frequent data points. Boosting leverages the fact that we can build a series of models specifically targeted at the data points which have been incorrectly predicted by the other models in the ensemble. If a series of models keep reducing the average error, we will have an ensemble having extremely high accuracy. Boosting is a way of generating a strong model from a weak learning algorithm.

## AdaBoost

[📖Read](https://towardsdatascience.com/log-book-adaboost-the-math-behind-the-algorithm-a014c8afbbcc)

* AdaBoost starts by assigning equal weight to each datapoint, the idea is to adjust the weights of each observation after every iteration such that the the algorithm is forced to take a harder look at these difficult to classify observations
* Post each iteration we will have a weak learner using which we will calculate 2 things:
  * the updated weights of each $$N$$ observation for the next iteration
  * the weight that the weak learner itself will have on the final output, in each of the $$t$$ iterations we will have a learner $$h_1$$, $$h_2$$, $$h_3$$ .. $$h_t$$ each of which will be combined to make the final model, the weight of each of these individual learners in the final output is given by $$\alpha_t$$. The models with low error rate will have higher values of $$\alpha_t$$ and hence higher weight in the final output.
* Before you apply the AdaBoost algorithm, you should specifically remove the Outliers. Since AdaBoost tends to boost up the probabilities of misclassified points and there is a high chance that outliers will be misclassified, it will keep increasing the probability associated with the outliers and make the progress difficult.

<figure><img src="../.gitbook/assets/image10 (1).png" alt="Adaboost Pseudocode"><figcaption><p>Adaboost Pseudocode</p></figcaption></figure>

***

## Gradient Boosting & XGBoost

While **AdaBoost** flags hard examples by bumping up sample weights, **Gradient Boosting** generalizes the same sequential idea to _any_ differentiable loss function $$L(y, F(x))$$—turning boosting into gradient descent in **function space**!

### How Gradient Boosting Works

1. **Start with a constant baseline prediction:** For example, $$F_0(x) = \bar{y}$$ under squared error, or log-odds under log-loss.
2. **Compute pseudo-residuals at iteration** $$m$$**:** For each training point $$i$$, compute the negative gradient of the loss with respect to the current ensemble prediction: $$r_{im} = -\left[\frac{\partial L\big(y_i, F(x_i)\big)}{\partial F(x_i)}\right]_{F(x) = F_{m-1}(x)}$$ _(Fun sanity check: when_ $$L(y, F) = \frac{1}{2}(y - F)^2$$_, that negative gradient simplifies cleanly to_ $$r_{im} = y_i - F_{m-1}(x_i)$$_—literally the ordinary residual!)_
3. **Fit a shallow regression tree** $$h_m(x)$$ **to those pseudo-residuals:** Each tree acts like a small repair crew targeting wherever the current model is still making mistakes.
4. **Update additively with shrinkage (learning rate** $$\nu \in (0, 1]$$**):** $$F_m(x) = F_{m-1}(x) + \nu \, h_m(x)$$ Taking smaller steps $$\nu$$ (e.g., $$0.01$$–$$0.1$$) paired with more trees dramatically reduces overfitting!

### Why XGBoost (and LightGBM / CatBoost) Dominates Tabular ML

**XGBoost (Extreme Gradient Boosting)** takes vanilla Gradient Boosting and supercharges both its math and systems engineering:

* **Regularized Objective Function:** At step $$t$$, XGBoost explicitly penalizes tree complexity (number of leaves $$T$$ and leaf weights $$w_j$$) right inside the split criterion: $$\mathcal{L}^{(t)} = \sum_{i=1}^{n} l\big(y_i, \hat{y}_i^{(t-1)} + f_t(x_i)\big) + \gamma T + \frac{1}{2}\lambda \sum_{j=1}^{T} w_j^2$$
* **Second-Order Taylor Approximation (Newton Boosting):** Instead of using only first-order gradients $$g_i$$, XGBoost also uses second-order curvature (Hessians $$h_i$$) to solve for optimal leaf weights $$w_j^* = -\frac{\sum_{i \in I_j} g_i}{\sum_{i \in I_j} h_i + \lambda}$$ and exact split gain in closed form—converging faster and more accurately than first-order GBM.
* **Column (Feature) Subsampling:** Borrowed from Random Forests (`colsample_bytree`), further decorrelating trees and speeding up training.
* **Sparsity-Aware Split Finding:** Learns an optimal default branch direction for missing values at every split automatically—no manual imputation required!
* **Systems Speed:** Parallelized block-sorted feature scans, cache-aware memory layout, and built-in cross-validation / early stopping. _(Modern cousins like **LightGBM** speed this up further via histogram binning and leaf-wise growth, while **CatBoost** excels on categorical features with ordered target statistics and oblivious trees.)_

## Questions

<details>

<summary>[AMAZON] Random Forest Explanation</summary>

How does random forest generate the forest? Additionally why would we use it over other algorithms such as logistic regression?

**Answer**

Random forest is a supervised learning algorithm. The "forest" it builds, is an ensemble of decision trees, usually trained with the “bagging” method. The general idea of the bagging method is that a combination of learning models increases the overall result. Put simply: random forest builds multiple decision trees and merges them together to get a more accurate and stable prediction.

Steps:

* Create a bootstrap sample from the training set
* Now construct a decision tree using the bootstrap sample. While splitting a node of the tree, only consider a random subset of features. Every time a node has to split, a different random subset of features will be considered.
* Repeat the steps 1 and 2 for $$n$$ times, to construct $$n$$ trees in the forest. Remember each tree is constructed independently, so it is possible to construct each tree in parallel.
* While predicting a test case, each tree predicts individually, and the final prediction is given by the majority vote of all the trees

As for why or when we use it over logistic regression, the answer is it depends:

* If your problem/data is linearly separable, then first try logistic regression. If you don’t know, then still start with logistic regression because that will be your baseline, followed by non-linear classifier such as random forest. Do not forget to tune the parameters of logistic regression / random forest for maximizing their performance on your data.
* If your data is categorical, then random forest should be your first choice; however, logistic regression can be dealt with categorical data
* If you want easy to understand results, logistic regression is a better choice because it leads to simple interpretation of the explanatory variables.
* If speed is your criteria, then logistic regression should be your choice
* If your data is unbalanced, then random forest may be a better choice
* If number of data objects are less than the number of features, logistic regression should not be used
* Lastly for either of the random forest or logistic regression “models appear to perform similarly across the datasets with performance more influenced by choice of dataset rather than model selection”

</details>

<details>

<summary>Explain CART</summary>

[📖Source](https://www.analyticsvidhya.com/blog/2021/05/25-questions-to-test-your-skills-on-decision-trees/)

Explain the CART Algorithm for Decision Trees.

**Answer**

The CART stands for Classification and Regression Trees is a greedy algorithm that greedily searches for an optimum split at the top level, then repeats the same process at each of the subsequent levels.

Moreover, it does verify whether the split will lead to the lowest impurity or not as well as the solution provided by the greedy algorithm is not guaranteed to be optimal, it often produces a solution that’s reasonably good since finding the optimal Tree is an NP-Complete problem that requires exponential time complexity.

As a result, it makes the problem intractable even for small training sets. This is why we must go for a “reasonably good” solution instead of an optimal solution.

</details>

<details>

<summary>Properties of Gini Impurity</summary>

[📖Source](https://www.analyticsvidhya.com/blog/2021/05/25-questions-to-test-your-skills-on-decision-trees/)

Briefly explain the properties of Gini Impurity.

**Answer**

Gini Impurity is the probability of incorrectly classifying a randomly chosen element in the dataset if it were randomly labeled according to the class distribution in the dataset. It’s calculated as

$$\text{Gini Impurity} = 1 - \text{Gini Index}$$

So there can be 2 cases:

* When all the data points belong to a single class: $$G = 1 - (1^2 + 0^2) = 0$$
* When $$50%$$ of the data points belong to a class: $$G = 1 - (0.5^2 + 0.5^2) = 0.5$$

<img src="https://github.com/dipranjan/dsinterviewqns/blob/gitbook/Algorithms/images/image12.PNG" alt="image 12" data-size="original">

Gini impurity tends to isolate the most frequent class in its own branch of the Tree, while entropy tends to produce slightly more balanced Trees.

</details>

<details>

<summary>CART vs ID3</summary>

[📖Source](https://www.analyticsvidhya.com/blog/2021/05/25-questions-to-test-your-skills-on-decision-trees/)

Explain the difference between the CART and ID3 Algorithms.

**Answer**

The CART algorithm produces only binary Trees: non-leaf nodes always have two children (i.e., questions only have yes/no answers).

On the contrary, other Tree algorithms such as ID3 can produce Decision Trees with nodes having more than two children.

</details>

<details>

<summary>Types of nodes</summary>

[📖Source](https://www.analyticsvidhya.com/blog/2021/05/25-questions-to-test-your-skills-on-decision-trees/)

List down the different types of nodes in Decision Trees.

**Answer**

The Decision Tree consists of the following different types of nodes:

* Root node: It is the top-most node of the Tree from where the Tree starts
* Decision nodes: One or more Decision nodes that result in the splitting of data into multiple data segments and our main goal is to have the children nodes with maximum homogeneity or purity
* Leaf nodes: These nodes represent the data section having the highest homogeneity

</details>

<details>

<summary>Information Gain</summary>

[📖Source](https://www.analyticsvidhya.com/blog/2021/05/25-questions-to-test-your-skills-on-decision-trees/)

What do you understand of Information gain? Any disadvantages that you can think of?

**Answer**

Information gain is the difference between the entropy of a data segment before the split and after the split i.e, reduction in impurity due to the selection of an attribute.

Some points keep in mind about information gain:

* The high difference represents high information gain.
* Higher the difference implies the lower entropy of all data segments resulting from the split.
* Thus, the higher the difference, the higher the information gain, and the better the feature used for the split. Mathematically, the information gain can be computed by the equation as follows:

Information Gain = $$E(S1) – E(S2)$$, $$E(S1)$$ denotes the entropy of data belonging to the node before the split and $$E(S2)$$ denotes the weighted summation of the entropy of children nodes by considering the weights as the proportion of data instances falling in specific children nodes.

As for the disadvantages, Information gain biases the Decision Tree against considering attributes with a large number of distinct values which might lead to overfitting. In order to solve this problem, the Information Gain Ratio is used.

</details>

<details>

<summary>Space Time complexity of a Decision tree</summary>

[📖Source](https://www.analyticsvidhya.com/blog/2021/05/25-questions-to-test-your-skills-on-decision-trees/)

Explain the time and space complexity of training and testing in the case of a Decision Tree.

**Answer**

What happens in the training stage is that for each of the features (dimensions) in the dataset we’ll sort the data which takes $$O(n log n)$$ time following which we traverse the data points to find the right threshold which takes $$O(n)$$ time. For $$d$$ dimensions, total time complexity would be:

$$O(n * log n * d) + O(n*d) \text{which asymptotically is } O(n * log n * d)$$

Train space complexity: The things we need while training a decision tree are the nodes which are typically stored as if-else conditions. Hence, the train space complexity would be: $$O(nodes)$$

Test time complexity would be $$O(depth)$$ since we have to move from root to a leaf node of the decision tree. Test space complexity would be $$O(nodes)$$

For Random forest the same would be:

Training Time Complexity = $$O(n*log(n)*d*k)$$, $$k$$=number of Decision Trees Notes: When we have a large number of data with reasonable features. Then we can use multi-core to parallelize our model to train different Decision Trees. Run-time Complexity= $$O(depth of tree* k)$$ Space Complexity= $$O(depth of tree *k)$$

Note: Random Forest is comparatively faster than other algorithms.

</details>

<details>

<summary>Training time</summary>

[📖Source](https://www.analyticsvidhya.com/blog/2021/05/25-questions-to-test-your-skills-on-decision-trees/)

If it takes one hour to train a Decision Tree on a training set containing 1 million instances, roughly how much time will it take to train another Decision Tree on a training set containing 10 million instances?

**Answer**

As we know that the computational complexity of training a Decision Tree is given by O(n × m log(m)). So, when we multiplied the size of the training set by 10, then the training time will be multiplied by some factor, say K.

Now, we have to determine the value of K. To finds K, divide the complexity of both:

$$K = (n × 10m × log(10m)) / (n × m × log(m)) = 10 × log(10m) / log(m)$$

For $$10$$ million instances i.e., $$m = 106$$, then we get the value of $$K ≈ 11.7$$.

Therefore, we can expect the training time to be roughly $$11.7$$ hours.

</details>

<details>

<summary>Missing data and neumerical values</summary>

[📖Source](https://www.analyticsvidhya.com/blog/2021/05/25-questions-to-test-your-skills-on-decision-trees/)

How does a Decision Tree handle missing attribute values? How does it deal with continuous(numerical) features?

**Answer**

Decision Trees handle missing values in the following ways:

* Fill the missing attribute value by the most common value of that attribute
* Fill the missing value by assigning a probability to each of the possible values of the attribute based on other samples

Decision Trees handle continuous features by converting these continuous features to a threshold-based boolean feature. To decide The threshold value, we use the concept of Information Gain, choosing that threshold that maximizes the information gain.

</details>

<details>

<summary>Inductive Bias</summary>

[📖Source](https://www.analyticsvidhya.com/blog/2021/05/25-questions-to-test-your-skills-on-decision-trees/)

What is the Inductive Bias of Decision Trees?

**Answer**

The ID3 algorithm preferred Shorter Trees over longer Trees. In Decision Trees, attributes having high information gain are placed close to the root are preferred over those that do not.

</details>

<details>

<summary>Compare different selection measures</summary>

[📖Source](https://www.analyticsvidhya.com/blog/2021/05/25-questions-to-test-your-skills-on-decision-trees/)

Compare the different attribute selection measures.

**Answer**

The three measures, in general, returns good results, but:

* Information Gain: It is biased towards multivalued attributes
* Gain ratio: It prefers unbalanced splits in which one data segment is much smaller than the other segment
* Gini Index: It is biased to multivalued attributes, has difficulty when the number of classes is large, tends to favor tests that result in equal-sized partitions and purity in both partitions

</details>

<details>

<summary>Effect of Outliers</summary>

[📖Source](https://www.analyticsvidhya.com/blog/2021/05/25-questions-to-test-your-skills-on-decision-trees/)

Are Decision Trees affected by the outliers? Explain

**Answer**

Decision Trees are not sensitive to noisy data or outliers since, extreme values or outliers, never cause much reduction in Residual Sum of Squares(RSS), because they are never involved in the split.

</details>

<details>

<summary>Advantages and Disadvantages of Decision Tree</summary>

[📖Source](https://www.analyticsvidhya.com/blog/2021/05/25-questions-to-test-your-skills-on-decision-trees/)

Discuss the advantages and disadvantages of Decision tree

**Answer**

**Advantages:**

* **Clear Visualization:** This algorithm is simple to understand, interpret and visualize as the idea is mostly used in our daily lives. The output of a Decision Tree can be easily interpreted by humans.
* **Simple and easy to understand:** Decision Tree works in the same manner as simple if-else statements which are very easy to understand.
* This can be used for both classification and regression problems.
* Decision Trees can handle both continuous and categorical variables.
* **No feature scaling required:** There is no requirement of feature scaling techniques such as standardization and normalization in the case of Decision Tree as it uses a rule-based approach instead of calculation of distances.
* **Handles nonlinear parameters efficiently:** Unlike curve-based algorithms, the performance of decision trees can’t be affected by the Non-linear parameters. So, if there is high non-linearity present between the independent variables, Decision Trees may outperform as compared to other curve-based algorithms.
* Decision Tree can automatically handle missing values.
* Decision Tree handles the outliers automatically, hence they are usually robust to outliers.
* **Less Training Period:** The training period of decision trees is less as compared to ensemble techniques like Random Forest because it generates only one Tree unlike the forest of trees in the Random Forest.

**Disadvantages:**

* **Overfitting:** This is the major problem associated with the Decision Trees. It generally leads to overfitting of the data which ultimately leads to wrong predictions for testing data points. it keeps generating new nodes in order to fit the data including even noisy data and ultimately the Tree becomes too complex to interpret. In this way, it loses its generalization capabilities. Therefore, it performs well on the training dataset but starts making a lot of mistakes on the test dataset.
* **High variance:** As mentioned, a Decision Tree generally leads to the overfitting of data. Due to the overfitting, there is more likely a chance of high variance in the output which leads to many errors in the final predictions and shows high inaccuracy in the results. So, in order to achieve zero bias (overfitting), it leads to high variance due to the bias-variance tradeoff.
* **Unstable:** When we add new data points it can lead to regeneration of the overall Tree. Therefore, all nodes need to be recalculated and reconstructed.
* **Not suitable for large datasets:** If the data size is large, then one single Tree may grow complex and lead to overfitting. So in this case, we should use Random Forest instead, an ensemble technique of a single Decision Tree.

</details>

<details>

<summary>[POINT72] Random Forest Motivation &#x26; Variance Reduction</summary>

What is the core motivation behind **Random Forests**, and what are the **two primary mechanisms** by which they improve upon an individual decision tree?

**Answer**

A single deep decision tree is like an over-caffeinated intern: it has **low bias** (it can carve up intricate non-linear boundaries), _but_ **terribly high variance**—nudge a few training rows and the entire tree topology can flip upside down!

Random Forests fix that instability by averaging a crowd of $$B$$ deep, diverse trees. Mathematically, if $$B$$ identically distributed trees each have variance $$\sigma^2$$ and average pairwise correlation $$\rho$$, the variance of their average is:

$$\text{Var}\!\left(\frac{1}{B}\sum_{b=1}^{B} T_b(x)\right) = \rho \sigma^2 + \frac{1 - \rho}{B} \sigma^2$$

Notice the two terms! As $$B$$ grows large, the second term $$\frac{1-\rho}{B}\sigma^2$$ vanishes—leaving $$\rho \sigma^2$$. Random Forests attack _both_ parts of that formula using two clever tricks:

1. **Bootstrap Aggregation (Bagging):** Each tree is trained on a different bootstrap resample (sampling $$n$$ rows _with replacement_, leaving out \~36.8% out-of-bag rows per tree). Averaging predictions across trees trained on different slices of the data slashes variance without noticeably increasing bias.
2. **Random Feature Subsampling at Every Split (**$$m < p$$**):** Suppose one superstar feature dominates the dataset. With pure bagging, every tree would put that same superstar at its root, making all trees look like identical twins ($$\rho \approx 1$$) so averaging barely helps! By forcing each split to pick the best cut from only a random subset of $$m$$ features (typically $$m \approx \sqrt{p}$$ for classification, $$m \approx p/3$$ for regression), weaker/complementary features get their turn to shine—**decorrelating the trees** (shrinking $$\rho$$) and dramatically lowering ensemble variance!

</details>

<details>

<summary>[PWC] Gradient Boosting vs. Random Forests</summary>

Compare and contrast **Gradient Boosting (e.g., XGBoost / LightGBM)** and **Random Forests**. When would you choose one over the other?

**Answer**

Both are beloved decision-tree ensembles that handle mixed tabular features, non-linear interactions, and missingness/scaling quirks far more gracefully than linear models—yet they take completely opposite architectural philosophies:

| Dimension                                 | Random Forest (Bagging)                                                             | Gradient Boosting (Boosting)                                                                                 |
| ----------------------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **How trees are built**                   | **In parallel & independently**, each on a bootstrap sample + random feature subset | **Sequentially**, each shallow tree fitting the negative gradient (errors) of the previous ensemble          |
| **Tree depth**                            | Typically **deep, unpruned** trees (low bias, high variance individually)           | Typically **shallow** weak learners (high bias, low variance individually)                                   |
| **Primary statistical goal**              | **Reduces variance** (averages out noisy deep trees)                                | **Reduces bias** (iteratively corrects underfitting mistakes)                                                |
| **How predictions combine**               | Simple average / majority vote at the very end                                      | Weighted additive sum $$F_M(x) = F_0(x) + \sum_{m=1}^M \nu h_m(x)$$                                          |
| **Overfitting risk**                      | Very resistant; adding more trees rarely overfits                                   | Higher risk if `n_estimators` is too large or `learning_rate`/`max_depth` aren't tuned (use early stopping!) |
| **Hyperparameter sensitivity**            | Easy out-of-the-box defaults (`n_estimators`, `max_features`)                       | More sensitive (`learning_rate`, `max_depth`, `subsample`, regularization `reg_lambda`)                      |
| **Sensitivity to label noise / outliers** | More forgiving because trees average independently                                  | Can over-focus on noisy outliers/mislabeled points unless regularized or using robust loss                   |
| **Training speed**                        | Embarrassingly parallel across trees                                                | Sequential across trees (though modern libs parallelize feature histogram scans within each tree)            |

**When to Pick Which?**

* **Choose Random Forest** when you want a fast, rock-solid baseline with minimal tuning, have noisy labels or limited time for hyperparameter search, or want out-of-bag validation almost for free.
* **Choose Gradient Boosting (XGBoost / LightGBM)** when squeezing maximum predictive accuracy out of structured tabular data matters most (fraud detection, credit risk, ranking, click-through prediction), especially under class imbalance—just tune carefully with validation early stopping!

</details>

<details>

<summary>[MICROSOFT] Entropy &#x26; Information Gain Numerical Walkthrough</summary>

Explain **Entropy** and **Information Gain** in the context of decision trees, and walk through a complete numerical example of evaluating a split.

**Answer**

When a decision tree decides which feature to split on next, it acts like a game of _20 Questions_: it wants the question that slashes uncertainty about the target label $$Y$$ the fastest.

**1. Entropy (Measuring Impurity / Uncertainty)**

For a discrete target $$Y$$ taking $$K$$ classes with proportions $$p_1, p_2, \dots, p_K$$ inside a node $$S$$, **Shannon Entropy** (in bits) is:

$$H(S) = -\sum_{k=1}^{K} p_k \log_2(p_k)$$

_(with the convention_ $$0 \log_2 0 = 0$$_)._

* **Pure node** (100% class $$A$$, 0% class $$B$$): $$H = -1\log_2(1) - 0 = 0$$ bits (zero surprise!).
* **Maximum disorder** (50% class $$A$$, 50% class $$B$$): $$H = -0.5\log_2(0.5) - 0.5\log_2(0.5) = 1.0$$ bit (pure coin flip!).

**2. Information Gain (Reduction in Entropy)**

**Information Gain** measures how much entropy drops after splitting node $$S$$ on feature $$X$$ into child nodes $$S_v$$:

$$IG(S, X) = H(S) - H(Y \mid X) = H(S) - \sum_{v} \frac{|S_v|}{|S|} H(S_v)$$

The tree tests candidate features/thresholds and picks whichever split yields the **largest Information Gain**.

**3. Numerical Walkthrough**

Suppose a parent node $$S$$ has **10 training samples**: **5 of class** $$A$$ and **5 of class** $$B$$.

* **Step 1 — Parent Entropy:** $$H(S) = -\frac{5}{10}\log_2\!\left(\frac{5}{10}\right) - \frac{5}{10}\log_2\!\left(\frac{5}{10}\right) = -0.5(-1) - 0.5(-1) = 1.0 \text{ bit}$$
* **Step 2 — Split on Binary Feature** $$X \in \{0, 1\}$$**:**
  * **Left child (**$$X = 0$$**):** 4 samples total (0 class $$A$$, 4 class $$B$$)
  * **Right child (**$$X = 1$$**):** 6 samples total (5 class $$A$$, 1 class $$B$$)
* **Step 3 — Child Entropies:**
  * Left child is completely pure: $$H(X = 0) = -0 - \frac{4}{4}\log_2\!\left(\frac{4}{4}\right) = 0 \text{ bits}$$
  * Right child is mostly $$A$$ with one stray $$B$$: $$H(X = 1) = -\frac{5}{6}\log_2\!\left(\frac{5}{6}\right) - \frac{1}{6}\log_2\!\left(\frac{1}{6}\right) \approx 0.2192 + 0.4308 = 0.6500 \text{ bits}$$
* **Step 4 — Weighted Entropy After Split:** $$H(Y \mid X) = \frac{4}{10} \cdot H(X=0) + \frac{6}{10} \cdot H(X=1) = 0.4(0) + 0.6(0.6500) = 0.3900 \text{ bits}$$
* **Step 5 — Information Gain:** $$IG(S, X) = H(S) - H(Y \mid X) = 1.0000 - 0.3900 = 0.6100 \text{ bits}$$

Splitting on $$X$$ wiped out **61% of the uncertainty** in a single cut—a great candidate split! _(Caveat: raw Information Gain favors high-cardinality features like `user_id` that shatter data into tiny pure leaves, which is why C4.5 normalizes by split entropy via **Gain Ratio**.)_

</details>

<details>

<summary>[YANDEX] Why Gradient Boosting Uses Shallow Trees While Random Forest Uses Deep Trees</summary>

Random Forests typically grow deep, unpruned trees (`max_depth=None` or deep), whereas Gradient Boosted Decision Trees (XGBoost/LightGBM) use shallow trees (`max_depth=3..8`). Explain why using the opposite depth hurts each algorithm.

**Answer**

Both ensembles reduce total generalization error ($$\text{Bias}^2 + \text{Variance}$$), but from **opposite directions**:

* **Random Forest (Bagging — Variance Reducer):**
  * Averages many **independent** bootstrap trees: $$\text{Var}(\bar{f}) = \rho \sigma^2 + \frac{1 - \rho}{B}\sigma^2$$.
  * Averaging reduces **variance**, *not* bias—the ensemble's bias equals the bias of a single tree! Therefore, each tree must be **deep (low bias, high variance)** so averaging eliminates variance without leaving high underfitting bias.
* **Gradient Boosting (Sequential Residual Fitting — Bias Reducer):**
  * Builds trees sequentially, where each tree fits the negative gradient (pseudo-residuals) left by previous trees.
  * Each added tree reduces **bias**, while variance accumulates if base learners are overly complex. Using **shallow trees** (weak learners with `max_depth = 3..8`, capturing up to 3–8 way feature interactions) keeps variance controlled while boosting drives bias down smoothly.

*Intuition:* Think of **Random Forest** as averaging 100 independent domain experts who each study the *full* problem deeply (deep trees) so their personal quirks cancel out; think of **Gradient Boosting** as an assembly line of 500 specialists where each one makes a small, cautious fix (`depth = 4`, learning rate `0.05`) to whatever error the previous workers left behind!

</details>

<details>

<summary>[META] Removing the First Tree from a 1,000-Tree Random Forest vs. GBDT</summary>

Suppose you have trained a Random Forest and a Gradient Boosted Decision Tree (GBDT) model, each with 1,000 trees. What happens to model accuracy if you delete the **very first tree** (`tree_0`) from each ensemble?

**Answer**

* **Random Forest — Negligible Impact:** All 1,000 trees are independent, identically distributed bootstrap estimators contributing roughly $$\frac{1}{1000} = 0.1\%$$ weight to the average. Dropping tree 0 leaves 999 trees doing the exact same job—test error barely budges!
* **Gradient Boosted Trees — Severe Degradation:** Trees in GBDT are **sequentially dependent**, and the **earliest trees carry the largest signal**! Tree 0 (along with the initial base prediction $$F_0$$) models the main coarse structure of $$y$$, while trees `1..999` only predict shrunken residuals conditioned on tree 0's predictions being present. Deleting tree 0 breaks every subsequent residual correction and introduces a massive systematic bias shift across the entire dataset!

</details>

<details>

<summary>[SCIKIT-LEARN] Extra-Trees vs. Random Forest & Impurity Feature Importance Bias</summary>

How do Extremely Randomized Trees (Extra-Trees) differ from Random Forests, and why is standard tree impurity-based feature importance (MDI) biased compared to Permutation Importance?

**Answer**

1. **Extra-Trees vs. Random Forest:**
   * **Random Forest:** Trains each tree on a **bootstrap sample** (with replacement) and searches for the **optimal split threshold** among a random subset of features (`max_features`).
   * **Extra-Trees:** Typically uses the **full training set** (no bootstrapping) and draws **random split thresholds** for each candidate feature, picking the best among those random cuts. This makes training much faster and injects stronger randomization—lowering variance further at a small bias cost.
2. **Why Impurity Feature Importance (MDI) Is Biased:**
   * Mean Decrease in Impurity (Gini/MSE gain summed across training splits) **artificially inflates high-cardinality numerical or categorical features**. For example, if you add a pure-noise `user_id` column with 10,000 unique integers, a deep tree has 9,999 candidate cut points to carve tiny pure training leaves and rack up Gini gain—making `user_id` look *more important* than a true binary predictor `has_coupon` with only 1 possible split!
   * **Fix:** Use **Permutation Importance** on a **held-out validation set** (or SHAP values) to measure true out-of-sample predictive contribution.

</details>

---

## Related Chapters

* [Classification](classification.md)
* [Bias/Variance Tradeoff](bias-variance-tradeoff.md)
* [Hyperparameter Optimization](../model-building/hyperparameter-optimization.md)
