---
description: "Master sampling techniques for imbalanced datasets and surveys: stratified sampling, SMOTE, random oversampling, undersampling, and bootstrap."
---

# Sampling

{% hint style="warning" %}
This page is a Work In Progress
{% endhint %}

[📚 Source](https://www.kaggle.com/code/residentmario/undersampling-and-oversampling-imbalanced-data/notebook) [📚 Source](https://medium.com/analytics-vidhya/undersampling-and-oversampling-an-old-and-a-new-approach-4f984a0e8392) [📚 Source](https://www.analyticsvidhya.com/blog/2020/07/10-techniques-to-deal-with-class-imbalance-in-machine-learning/)

Oftentimes in practical machine learning problems there will be significant differences in the rarity of different classes of data being predicted. For example, when detecting cancer, we can expect to have datasets with large numbers of false outcomes, and a relatively smaller number of true outcomes. Same with fraud analysis, the number of actual fraud cases will be much lower.

The overall performance of any model trained on such data will be constrained by its ability to predict rare points. In problems where these rare points are only equally important or perhaps less important than non-rare points, this constraint may only become significant in the later "tuning" stages of building the model. But in problems where the rare points are important, or even the point of the classifier (as in a cancer example), dealing with their scarcity is a first-order concern for the model builder.

Tangentially, note that the relative importance of performance on rare observations should inform your choice of error metric for the problem you are working on; the more important they are, the more your metric should penalize underperformance on them.

Several different techniques exist in the practice for dealing with imbalanced dataset. The most naive class of techniques is sampling: _changing the data presented to the model by undersampling common classes, oversampling (duplicating) rare classes, or both._

## Undersampling vs Oversampling

<figure><img src="../../.gitbook/assets/image7 (1).png" alt="Undersampling vs Oversampling diagram in Sampling"><figcaption><p><a href="https://medium.com/analytics-vidhya/undersampling-and-oversampling-an-old-and-a-new-approach-4f984a0e8392">Source</a></p></figcaption></figure>

**Undersampling** means to get all of the classes to the same amount as the minority class or the one with the least amount of rows. To put this in an example: We have a dataset of 100 rows with three independent columns and one dependent feature, otherwise known as the class column. The class column has three labels: 1, 2, and 3. Label 1 has 39 instances, label 2 has 32 instances and label 3 has 29 instances. In order to apply undersampling to the aforementioned dataset, we would have to reduce label 1 and label 2 to the same amount of instances as label 3. Thus, each label would have, in this particular case, 29 instances each.

In **Oversampling** we try to duplicate the other classes' rows to be equal to that of the majority class.

However, there is a caveat, over-sampling can cause overfitting and in case of under-sampling it can result in loss of information.

## Questions

<details>

<summary>[META] Sampling With vs. Without Replacement in ML Workflows</summary>

Compare sampling with replacement vs. sampling without replacement, and give concrete examples of where each is used in machine learning (bootstrapping, mini-batch SGD, and train/test splitting).

**Answer**

* **Sampling With Replacement:** Each drawn observation stays in the pool and can be drawn multiple times (independent, identically distributed draws).
  * *Where used:* **Bootstrap / Bagging** (Random Forest draws $$N$$ samples with replacement per tree, leaving ~$$e^{-1} \approx 36.8\%$$ out-of-bag samples), **oversampling minority classes**, and **weighted importance sampling**.
* **Sampling Without Replacement:** Once drawn, an observation cannot be picked again in the same draw/epoch.
  * *Where used:* **Train/Validation/Test splitting** (having the same row in train and test causes catastrophic data leakage!), **mini-batch SGD epochs** (shuffling and visiting every training sample once per epoch guarantees equal weight per sample and lower gradient variance than with-replacement SGD).

</details>

<details>

<summary>[GOOGLE] Stratified, Cluster, and Reservoir Sampling for Massive Streams</summary>

Suppose you have a stream of 1 billion search queries of unknown total length and need a uniform random sample of exactly $$k = 10,000$$ queries in a single pass with $$O(k)$$ memory. How does Reservoir Sampling solve this, and when would you instead use Stratified or Cluster sampling?

**Answer**

1. **Reservoir Sampling (Uniform Single-Pass Stream Sampling):**
   * Store the first $$k$$ incoming items in an array `reservoir[0..k-1]`.
   * For each subsequent item $$i$$ (1-indexed, $$i > k$$), generate a random integer $$j \in \{1, \dots, i\}$$ uniformly. If $$j \le k$$, replace `reservoir[j - 1] = item_i`.
   * *Proof sketch:* Item $$i$$ enters with probability $$\frac{k}{i}$$ and survives all later steps $$t = i+1, \dots, N$$ with probability $$\prod_{t=i+1}^{N} \left(1 - \frac{1}{t}\right) = \frac{i}{N}$$, so every item has exact probability $$\frac{k}{i} \cdot \frac{i}{N} = \frac{k}{N}$$!
2. **Stratified Sampling:** Partition data into homogeneous strata (e.g., country, device, rare class) and sample within each—guaranteeing minority representation and **lower estimator variance** than simple random sampling.
3. **Cluster Sampling:** Randomly sample whole groups/clusters (e.g., cities or schools) and observe everyone inside—cheaper logistically and preserves network/geo boundaries (used in cluster-randomized A/B tests), at the cost of higher variance if intra-cluster correlation is high.

</details>

<details>

<summary>[STANFORD] Sample Duplication: When Removing Duplicates Helps vs. Hurts</summary>

You discover duplicate rows in your dataset. Should you always deduplicate the training set and test set? What happens to linear/logistic regression or evaluation metrics if every row in the training set or test set is duplicated?

**Answer**

1. **Deduplicating Training Data (Depends on Source!):**
   * *Remove* duplicates if they stem from logging bugs, repeated scraper fetches, or near-duplicate web boilerplate (prevents overfitting to repeated text and leaks across train/test splits!).
   * *Keep* (or encode via sample weights) duplicates if they represent genuinely distinct real-world events that happen to share identical feature vectors (e.g., two different customers with the same age/plan buying a product)—otherwise you distort true class priors $$P(Y \mid X)$$!
2. **Duplicating Every Row in Train vs. Test:**
   * *In the test set:* Simply scales counts by 2; averages like accuracy, MSE, and ROC-AUC remain **unchanged** (unless duplicates only occur unevenly, biasing metrics toward duplicated subgroups, or if train rows leak into test!).
   * *In the training set:* Unregularized OLS/Logistic Regression MLE is unchanged (sum of gradients scales by 2), **but regularized models shrink less** because doubling the data loss while keeping penalty $$\lambda \|\theta\|^2$$ fixed is equivalent to halving regularization strength $$\lambda \to \lambda / 2$$!

</details>

<details>

<summary>[DATABRICKS] Active Learning Under a Fixed Human Labeling Budget</summary>

You have 10 million unlabeled user comments and budget to label only 100,000 of them. How do you select which 100K examples to label instead of pure random sampling?

**Answer**

Combining **stratified/weighted sampling** with **Active Learning** yields far higher model accuracy per labeling dollar than uniform random sampling:

1. **Seed Set (10–20% of budget):** Start with a stratified random sample across time, topics, and user segments to build an unbiased baseline model and an untouched **golden evaluation set** (never select the eval set via active learning, or metrics become biased!).
2. **Iterative Active Learning (Pool-Based Sampling):** Score remaining unlabeled items with the current model and prioritize high-value examples:
   * **Uncertainty Sampling:** Pick samples near the decision boundary—highest entropy $$-\sum p \log p$$ or smallest margin $$|P(\hat{y}_1) - P(\hat{y}_2)|$$.
   * **Query-by-Committee (Disagreement):** Train an ensemble (or MC Dropout) and pick examples where models disagree most.
   * **Diversity / Core-Set Filtering:** Cluster uncertain candidates in embedding space so you don't waste budget labeling 1,000 near-identical borderline comments.

</details>

---

## Related Chapters

* [Classification Metrics](../../algorithms/classification.md)
* [Central Limit Theorem](../../statistics/central-limit-theorem.md)
* [A/B Testing](../../statistics/a-b-test.md)
