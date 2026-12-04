---
description: "Master classification algorithms for data science interviews: logistic regression, log-loss, ROC-AUC, precision-recall, confusion matrix, and SVMs."
---

# Classification

## Logistic Regression

It is easy to say that the linear regression predicts a “value” of the targeted variable through a linear combination of the given features, while on the other hand, a Logistic regression predicts “probability value” through a linear combination of the given features plugged inside a logistic function. Linear regression is unbounded, and this brings logistic regression into picture. Their value strictly ranges from 0 to 1.

<figure><img src="../.gitbook/assets/image3.png" alt="Logistic regression uses Sigmoid function to transform linear regression into the logit function. Logit is nothing but log of"><figcaption><p>Logistic regression uses Sigmoid function to transform linear regression into the logit function. Logit is nothing but log of Odds. Then using log of Odds it calculates the required probability. (<a href="https://www.vebuso.com/2020/02/linear-to-logistic-regression-explained-step-by-step/">Source</a>)</p></figcaption></figure>

### Cost Function

One more thing to note here is that logistic regression uses maximum likelihood estimation (MLE) instead of least squares method of minimizing the error which is used in linear models. In Linear regression we minimized SSE. In Logistic Regression we maximize log likelihood instead. Linear regression uses mean squared error as its cost function. If this is used for logistic regression, then it will be a non-convex function of parameters (theta). Gradient descent will converge into global minimum only if the function is convex.

<figure><img src="../.gitbook/assets/image4 (2).png" alt="Cost function ( Source"><figcaption><p>Cost function (<a href="https://pvgisours.tistory.com/59">Source</a>)</p></figcaption></figure>

## Metrics

<figure><img src="../.gitbook/assets/image5 (4).png" alt="Confusion Matrix and key Metrics"><figcaption><p>Confusion Matrix and key Metrics</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image6 (4).png" alt="a) ROC curve (b) Precision-Recall curve. Both are a helpful diagnostic tool for evaluating a single classifier but challengin"><figcaption><p>(a) ROC curve (b) Precision-Recall curve. Both are a helpful diagnostic tool for evaluating a single classifier but challenging for comparing classifiers. Like ROC AUC, we can calculate the area under the curve as a score and use that score to compare classifiers. The focus on the minority class makes the Precision-Recall AUC more useful for imbalanced classification problems. (<a href="https://machinelearningmastery.com/tour-of-evaluation-metrics-for-imbalanced-classification/">Source</a>)</p></figcaption></figure>

In classification problems, various evaluation metrics are used to assess the performance of a machine learning model. The choice of metric depends on the specific characteristics of your problem and your priorities, such as the relative importance of false positives and false negatives. Here's an explanation of common classification metrics and when to use them, along with examples:

1. **Accuracy**:
   * **Use Case**: Suitable for balanced datasets where false positives and false negatives have similar consequences.
   * **Example**: In a spam email classifier, where both false positives (legitimate emails marked as spam) and false negatives (spam emails in the inbox) are undesirable.
2. **Precision**:
   * **Use Case**: When minimizing false positives is crucial, and you want to ensure that the positive predictions made by your model are highly accurate.
   * **Example**: Medical diagnoses like cancer detection, where false positives can lead to unnecessary treatments and stress.
3. **Recall (Sensitivity or True Positive Rate)**:
   * **Use Case**: When minimizing false negatives is critical, and you want to ensure that your model captures as many positive instances as possible.
   * **Example**: An airport security system for detecting prohibited items, where missing a threat (false negative) is far more serious than a false alarm.
4. **F1 Score**:
   * **Use Case**: Balances precision and recall, suitable when you want a single metric that considers both false positives and false negatives.
   * **Example**: Information retrieval systems, where you need to find relevant documents (recall) while minimizing the number of irrelevant ones (precision).
5. **Specificity (True Negative Rate)**:
   * **Use Case**: Relevant in scenarios where minimizing false positives is essential, like fraud detection.
   * **Example**: Credit card fraud detection, where it's important to correctly identify non-fraudulent transactions (true negatives) to prevent blocking legitimate transactions.
6. **ROC AUC (Receiver Operating Characteristic Area Under the Curve)**:
   * **Use Case**: Useful when comparing different models or assessing the overall performance of a classifier across different thresholds.
   * **Example**: Evaluating the performance of various machine learning algorithms in a credit scoring task.
7. **Matthews Correlation Coefficient (MCC)**:
   * **Use Case**: Appropriate for imbalanced datasets, where there is a significant difference in class frequencies.
   * **Example**: Anomaly detection in network security, where normal events far outnumber anomalous ones.
8. **F-beta Score**:
   * **Use Case**: Allows you to adjust the balance between precision and recall using the parameter beta.
   * **Example**: When you want to prioritize either precision (beta < 1) or recall (beta > 1) depending on the specific needs of your application.

Remember that the choice of metric should be based on the specific goals and trade-offs of your problem. It's often a good practice to consider multiple metrics, especially when the consequences of false positives and false negatives differ significantly in your application.

It seems like there might be a typo in your question. I assume you are referring to the **Naive Bayes algorithm**. Naive Bayes is a classification algorithm, not "naive bias." Let me provide a detailed explanation of the Naive Bayes algorithm.

### **Naive Bayes Algorithm**

Naive Bayes is a probabilistic machine learning algorithm used for classification tasks, such as spam email detection, sentiment analysis, and text categorization. It is based on Bayes' theorem, which calculates the probability of an event based on prior knowledge of conditions related to that event.

The Naive Bayes algorithm makes a simplifying assumption known as the "naive" assumption, which is that all features used in the classification are conditionally independent of each other given the class label. This means that the presence or absence of one feature does not affect the presence or absence of another feature.

**3. Model Representation:** In Naive Bayes, the goal is to calculate the probability of a particular class (C) given a set of features (X₁, X₂, ..., Xᵢ). This is represented as:

```
P(C | X₁, X₂, ..., Xᵢ) = P(C) * P(X₁ | C) * P(X₂ | C) * ... * P(Xᵢ | C)
```

Where:

* P(C | X₁, X₂, ..., Xᵢ) is the posterior probability of class C given the features X₁ through Xᵢ.
* P(C) is the prior probability of class C.
* P(Xᵢ | C) is the conditional probability of feature Xᵢ given class C.

**Training:** To train a Naive Bayes classifier, you need labeled training data where you know both the features and the corresponding class labels. The training process involves:

a. Calculating Prior Probabilities (P(C)):

* Calculate the prior probability of each class, i.e., the probability that an example belongs to that class based on the training data.

b. Estimating Conditional Probabilities (P(Xᵢ | C)):

* For each feature Xᵢ and each class C, estimate the conditional probability that the feature Xᵢ occurs given the class C. This is typically done using techniques like Maximum Likelihood Estimation (MLE) or Laplace smoothing (to handle zero probabilities).

**Types of Naive Bayes:** There are different variants of Naive Bayes classifiers, including:

* **Gaussian Naive Bayes**: Assumes that continuous features follow a Gaussian distribution.
* **Multinomial Naive Bayes**: Used for discrete data like text data, where features represent word counts or frequencies.
* **Bernoulli Naive Bayes**: Suitable for binary data, where features are binary variables.

**Advantages:**

* Naive Bayes is simple, computationally efficient, and scales well to high-dimensional data.
* It works well with small to moderate-sized datasets.
* It is particularly effective for text classification tasks like spam detection and sentiment analysis.

**Limitations:**

* The "naive" assumption of feature independence may not hold in some real-world scenarios.
* It can perform poorly when features are highly correlated.
* Handling of continuous and numerical data may require additional preprocessing.

Despite its simplifying assumptions, Naive Bayes is a powerful and often surprisingly effective algorithm, especially for text classification tasks and situations where feature independence is a reasonable approximation.

## Support Vector Machines (SVM)

While Logistic Regression tries to maximize the probability of all points on both sides, a **Support Vector Machine (SVM)** takes a crisp geometric stance: it wants the **widest possible street** separating the two classes!

* **Decision Hyperplane & Margin Maximization:** For labels $$y_i \in \{-1, +1\}$$, an SVM fits a hyperplane $$w^T x + b = 0$$ flanked by two parallel margin boundaries $$w^T x + b = +1$$ and $$w^T x + b = -1$$. The perpendicular distance between those two gutters (the **margin**) equals $$\frac{2}{\|w\|_2}$$. Maximizing the margin is therefore equivalent to minimizing $$\frac{1}{2}\|w\|_2^2$$ subject to $$y_i(w^T x_i + b) \ge 1$$.
* **Support Vectors:** Only the tricky training points sitting directly on (or violating) the margin edges determine $$w$$ and $$b$$—these points are the **support vectors**. You could move points sitting far back on the safe side of the street and the hyperplane wouldn't budge a millimeter!
* **Soft-Margin SVM & Hyperparameter `C`:** Real-world data is rarely cleanly linearly separable. Soft-margin SVM introduces non-negative **slack variables** $$\xi_i \ge 0$$ allowing margin violations and minimizes: $$\min_{w, b, \xi} \frac{1}{2}\|w\|_2^2 + C \sum_{i=1}^{n} \xi_i \quad \text{s.t. } y_i(w^T x_i + b) \ge 1 - \xi_i$$ (Equivalently, this is L2-regularized **Hinge Loss**: $$\frac{1}{2}\|w\|_2^2 + C \sum_i \max(0, 1 - y_i(w^T x_i + b))$$.)
  * **Large `C`:** Hates misclassifications $$\to$$ narrow margin, lower bias, higher risk of overfitting noisy points.
  * **Small `C`:** Welcomes a wider street with a few margin violations $$\to$$ stronger regularization, lower variance.
* **The Kernel Trick (Non-Linear Boundaries):** When classes twist around each other in a circle or spiral, we can conceptually map inputs into a higher-dimensional feature space $$\phi(x)$$ where a flat hyperplane _can_ slice them apart. Instead of explicitly computing huge (or infinite-dimensional!) vectors $$\phi(x)$$, the dual optimization only needs pairwise dot products—so a **kernel function** computes that high-dimensional inner product directly in the original input space: $$K(x_i, x_j) = \phi(x_i)^T \phi(x_j)$$
  * **Linear kernel:** $$K(x_i, x_j) = x_i^T x_j$$ (fast baseline, great for high-dimensional sparse text).
  * **Polynomial kernel:** $$K(x_i, x_j) = (\gamma x_i^T x_j + r)^d$$ (captures feature interactions up to degree $$d$$).
  * **RBF / Gaussian kernel:** $$K(x_i, x_j) = \exp\!\big(-\gamma \|x_i - x_j\|_2^2\big)$$ (infinite-dimensional smooth local boundaries; tune both `C` and `\gamma`).

{% hint style="info" %}
**Interview gotchas for SVMs:** Always **standardize/scale features** before fitting an SVM (margin distances and RBF kernels are scale-sensitive!), note that SVMs do **not** natively output calibrated probabilities (you need Platt scaling / cross-validated calibration), and kernel SVMs scale roughly $$\mathcal{O}(n^2)$$–$$\mathcal{O}(n^3)$$ in sample count, making them shine on small-to-medium, high-dimensional datasets rather than 100-million-row tables.
{% endhint %}

## Questions

<details>

<summary>[ROBINHOOD] Interpret Coefficients</summary>

How would you interpret coefficients of logistic regression for categorical and boolean variables?

**Answer**

**Reference:** [Explanation](https://www.displayr.com/how-to-interpret-logistic-regression-coefficients/)

Let's explain this using an example. The table below shows the main outputs from the logistic regression. It is very obvious which are the categorial variables out here: ![Classification - Questions: image1 (2](<../.gitbook/assets/image1 (2).png>)

The first category (usually not shown) has a coefficient of $$0$$. So, if we can say, for example, that:

* The effect of having a DSL service versus having no DSL service $$(0.92 - 0 = 0.92)$$ is a little more than twice as big in terms of leading to churn as is the effect of being a senior citizen $$(0.41)$$.
* The effect of having a Fiber optic service is approximately twice as big as having a DSL service.
* If somebody has a One-year contract and a DSL service, these two effects almost completely cancel each other out.

Consider the scenario of a senior citizen with a $$2$$ month tenure, with no internet service, a one-year contract and a monthly charge of $100. If we compute all the effects and add them up we have:

$$0.41$$ (Senior Citizen = Yes) $$- 0.06 (2*-0.03$$; tenure) $$+ 0$$ (no internet service) $$- 0.88$$ (one year contract) $$+ 0 (100*0$$; monthly charge) $$= -0.53$$.

We then need to add the (Intercept), also sometimes called the constant, which gives us $$-0.53- 1.41 = -1.94$$. To make the next bit a little more transparent, I am going to substitute $$-1.94$$ with $$x$$. The logistic transformation is:

Probability $$= \frac{1} {1 + \exp^{-x}} = \frac{1}{1 + \exp^{1.94}} = 0.13 = 13\%$$.

Thus, the senior citizen with a $$2$$ month tenure, no internet service, a one-year contract, and a monthly charge of \$$$100$$, is predicted as having a $$13%$$ chance of cancelling their subscription. By contrast if we redo this, just changing one thing, which is substituting the effect for no internet service $$(0)$$ with that for a fiber optic connection $$(1.86)$$, we compute that they have a $$48%$$ chance of cancelling.

</details>

<details>

<summary>Multinomial Logistic Regression</summary>

Can Logistic Regression be used for multi class classification?

**Answer**

Logistic regression, by default, is limited to two-class classification problems. Some extensions like one-vs-rest can allow logistic regression to be used for multi-class classification problems, although they require that the classification problem first be transformed into multiple binary classification problems.

Multinomial logistic regression algorithm is an extension to the logistic regression model that involves changing the loss function to cross-entropy loss and predict probability distribution to a multinomial probability distribution to natively support multi-class classification problems.

</details>

<details>

<summary>Choice of Cost Function</summary>

In what situations would you recommend using one metric over the another for classification models?

**Answer**

It all depends on the use case. For example, a diagnostic lab will be concerned with incorrect positive diagnosis. Hence, they will aim for a high specificity value. On the other hand, for a model predicting loan default rate the goal is to identify even a small chance of default, hence we need the model to maximize sensitivity.

</details>

<details>

<summary>[INTUIT] Logistic Regression vs Decision Tree</summary>

What's the difference between decision tree and logistic regression?

**Answer**

Decision trees and logistic regression are both machine learning algorithms used for classification tasks, but they have different approaches and characteristics. Here are the key differences between decision trees and logistic regression:

**1. Algorithm Type:**

* **Decision Tree**: Decision trees are non-linear models that use a tree-like structure to make decisions by recursively splitting the data into subsets based on the most informative features.
* **Logistic Regression**: Logistic regression is a linear model that estimates the probability of a binary outcome by fitting a linear equation to the input features.

**2. Model Complexity:**

* **Decision Tree**: Decision trees can capture complex relationships in the data and can fit highly non-linear decision boundaries.
* **Logistic Regression**: Logistic regression assumes a linear relationship between the input features and the log-odds of the output, making it less flexible for modeling complex, non-linear relationships.

**3. Interpretability:**

* **Decision Tree**: Decision trees are highly interpretable. You can easily visualize the tree structure and understand how decisions are made at each node.
* **Logistic Regression**: Logistic regression provides interpretable coefficients for each feature, indicating the direction and magnitude of their influence on the outcome.

**4. Handling of Numeric vs. Categorical Features:**

* **Decision Tree**: Decision trees can handle both numeric and categorical features without requiring one-hot encoding.
* **Logistic Regression**: Logistic regression typically requires one-hot encoding of categorical features to be included in the model.

**5. Overfitting:**

* **Decision Tree**: Decision trees are prone to overfitting, especially if they are deep and complex. Pruning or limiting the depth of the tree can help mitigate overfitting.
* **Logistic Regression**: Logistic regression is less prone to overfitting, especially when the number of features is limited relative to the number of training samples.

**6. Probability Output:**

* **Decision Tree**: Decision trees can provide class probabilities by counting the proportion of samples in each leaf node belonging to a particular class. However, this can lead to uneven class probability estimates.
* **Logistic Regression**: Logistic regression provides well-calibrated class probabilities, making it suitable for tasks where probability estimates are essential.

**7. Handling Imbalanced Data:**

* **Decision Tree**: Decision trees can struggle with imbalanced datasets, as they tend to favor the majority class in splits.
* **Logistic Regression**: Logistic regression can handle imbalanced datasets better by adjusting the decision threshold or using class weights.

**8. Performance on Linear Problems:**

* **Decision Tree**: Decision trees are not well-suited for linear problems where the decision boundary is best represented by a straight line.
* **Logistic Regression**: Logistic regression is appropriate for linear problems and can capture linear relationships effectively.

In practice, the choice between decision trees and logistic regression depends on the specific characteristics of your data and the problem you are trying to solve. Decision trees are more suitable for non-linear and interpretable problems, while logistic regression is a good choice for problems where linear relationships are predominant and well-calibrated probability estimates are required.

</details>

<details>

<summary>[STITCH FIX] Customer Item Purchase Propensity Model</summary>

How would you design a machine learning model to estimate the probability (propensity) that a given customer will purchase a particular item? What are the main trade-offs, pros, and cons of your chosen approach?

**Answer**

**1. Problem Framing & Data Setup**

Frame the problem as binary classification predicting $$P(\text{purchase} = 1 \mid \text{customer } u, \text{item } i, \text{context } c)$$ for exposed `(customer, item)` impressions (or sampled `(customer, item)` pairs if modeling general catalog propensity). Because purchase rates per item are typically low, log impressions vs. organic purchases carefully, guard against **exposure/position bias** (items never shown to a user aren't true negatives), and split train/validation sets **chronologically** so future purchases never leak into past features.

**2. Feature Engineering**

* **Customer features:** Historical order frequency, average spend, return rate, tenure, recency, category/brand affinity, and style/size preferences.
* **Item features:** Category, price, brand, attributes (color, material, fit), historical conversion rate, popularity, and inventory availability.
* **Interaction & context features:** Price relative to the customer's typical spend, similarity to previously kept vs. returned items, collaborative filtering embedding dot products, channel, and seasonality.

**3. Modeling Choices & Pros/Cons**

* **Gradient Boosted Decision Trees (e.g., LightGBM / XGBoost):** Strong default for mixed tabular features.
  * _Pros:_ Captures complex non-linear feature interactions automatically, handles missing values, and trains quickly on tabular aggregates.
  * _Cons:_ Does not natively learn dense embeddings for high-cardinality user/item IDs (cold-start or sparse IDs require target encoding or precomputed embeddings), and raw tree scores often need post-hoc calibration (e.g., isotonic regression or Platt scaling) to yield true probabilities.
* **Logistic Regression / Factorization Machines (FM):**
  * _Pros:_ Fast, interpretable, outputs naturally well-calibrated probabilities (logistic regression), and FMs handle sparse `(user, item)` interactions efficiently.
  * _Cons:_ Limited expressive power for higher-order non-linearities unless features are manually crossed.
* **Two-Tower Neural Network (or Hybrid CF + Tabular):**
  * _Pros:_ Learns joint user and item representations, handles cold-start via side features, and scales to millions of items via Approximate Nearest Neighbors (ANN).
  * _Cons:_ Higher engineering/serving complexity, requires larger data volume, and is less interpretable.

**4. Evaluation**

Since propensity scores are used as probabilities (not just rankings), evaluate both **calibration** (**Log-Loss**, **Brier Score**, reliability diagrams) and **ranking/discrimination** (**ROC-AUC**, **PR-AUC**), followed by online A/B tests to confirm downstream conversion and retention lift.

</details>

<details>

<summary>[AFFIRM] Effect of Square-Root Score Transformation on ROC Curve</summary>

Suppose a fraud classifier outputs predicted probabilities $$p \in [0, 1]$$ for loan applications. If we transform every predicted score by taking its square root, $$\hat{s} = \sqrt{p}$$, how does the ROC curve change? What types of score transformations _would_ change the ROC curve?

**Answer**

**1. Impact of** $$\hat{s} = \sqrt{p}$$ **on the ROC Curve**

The ROC curve **does not change at all** (and therefore ROC-AUC remains identical).

An ROC curve plots the True Positive Rate ($$\text{TPR}$$) against the False Positive Rate ($$\text{FPR}$$) across all possible decision thresholds. Consequently, the ROC curve depends **only on the relative rank ordering** of the predicted scores across positive and negative examples—not on their absolute magnitudes or calibration.

On the domain $$p \in [0, 1]$$, the function $$g(p) = \sqrt{p}$$ is **strictly monotonically increasing**:

$$0 \le p_1 < p_2 \le 1 \implies \sqrt{p_1} < \sqrt{p_2}$$

Although taking the square root shifts score values upward (e.g., $$0.25 \to 0.50$$) and changes which observations fall above a _fixed_ threshold like $$0.5$$ (distorting probability calibration), every threshold $$t$$ on $$p$$ corresponds one-to-one to threshold $$\sqrt{t}$$ on $$\sqrt{p}$$ with the exact same classification decisions. Thus, the entire set of $$(\text{FPR}, \text{TPR})$$ pairs traced out across all thresholds is unchanged.

**2. Which Transformations Change vs. Preserve the ROC Curve?**

* **Strictly monotonic increasing transformations preserve the ROC curve:** Any strictly increasing function on $$[0, 1]$$ (such as $$a p + b$$ for $$a > 0$$, $$p^2$$, $$\sqrt{p}$$, $$\log(p)$$, or $$\text{logit}(p)$$) preserves all pairwise orderings and leaves the ROC curve identical.
* **Non-monotonic transformations change the ROC curve:** Any function that reverses or scrambles the ordering between positive and negative examples alters the ROC curve. For example:
  * $$g(p) = (p - 0.5)^2$$ maps both low and high probabilities to high scores, mixing positives and negatives.
  * $$g(p) = \sin(2\pi p)$$ is non-monotonic on $$[0, 1]$$.
  * A **strictly decreasing** transformation such as $$g(p) = 1 - p$$ reverses every ranking, reflecting the ROC curve across the diagonal so that $$\text{AUC}_{\text{new}} = 1 - \text{AUC}_{\text{old}}$$.
* **Non-strictly monotonic (many-to-one) transformations can change the ROC curve:** Operations that collapse distinct scores into ties—such as rounding, coarse bucketing, or clipping (e.g., $$\min(p, 0.5)$$)—merge distinct thresholds into straight-line segments on the ROC plot and generally change both the curve and ROC-AUC.

</details>

<details>

<summary>[AFFIRM] Selection Bias Above a Credit Score Cutoff</summary>

Suppose a credit model produces well-calibrated creditworthiness scores, subject to small zero-mean estimation noise—for example, if the model estimates a score of $$92\%$$, the individual's true score lies within $$91\%$$ to $$93\%$$. If we set a cutoff at $$92$$ and approve everyone scoring above $$92$$, are we overestimating or underestimating the true creditworthiness of that approved group?

**Answer**

We are **overestimating** the true average creditworthiness of the approved group (a classic instance of **selection bias** / the **winner's curse**).

**Concrete Toy Example**

Suppose there are 100 applicants with true score $$91.5$$ and 100 applicants with true score $$92.5$$, and the model adds symmetric noise $$\epsilon \in \{-1, +1\}$$ with $$50/50$$ probability:

* From the $$91.5$$ group: the $$50$$ applicants who get $$\epsilon = +1$$ score $$\hat{S} = 92.5 \ge 92$$ and get **approved** (with observed score $$92.5$$, which is $$+1$$ higher than their true $$91.5$$). The $$50$$ who get $$\epsilon = -1$$ score $$90.5$$ and are rejected.
* From the $$92.5$$ group: the $$50$$ who get $$\epsilon = +1$$ score $$\hat{S} = 93.5$$ and get **approved**; the $$50$$ who get $$\epsilon = -1$$ score $$91.5 < 92$$ and are **rejected**!

Notice the asymmetric filter: among the $$100$$ approved applicants ($$50$$ from the $$91.5$$ group and $$50$$ from the $$92.5$$ group), **every** person who entered from below the cutoff had a $$+1$$ error, while borderline candidates who received a $$-1$$ error were dropped! As a result:

* **Average estimated score of the approved group:** $$\frac{50(92.5) + 50(93.5)}{100} = 93.0$$
* **Average true score of the approved group:** $$\frac{50(91.5) + 50(92.5)}{100} = 92.0$$

The model's estimate ($$93.0$$) **overestimates** the approved group's true quality ($$92.0$$) by a full point.

**General Mathematical Explanation**

Let $$S$$ denote an applicant's true creditworthiness score and let the model's noisy estimate be:

$$\hat{S} = S + \epsilon$$

where the estimation error $$\epsilon$$ has mean zero and is symmetric around $$0$$ (e.g., $$\epsilon \in [-1, +1]$$). Across the entire population, the model is unbiased ($$\mathbb{E}[\hat{S} - S] = 0$$). However, once we **condition on passing the threshold** $$\hat{S} \ge c$$ (here $$c = 92$$), the errors no longer average to zero:

* Applicants whose true score is **just below** $$92$$ (e.g., $$91.5$$) will still pass the cutoff whenever they receive a **positive error** ($$\epsilon > +0.5$$), pulling them into the approved cohort.
* Applicants whose true score is **just above** $$92$$ (e.g., $$92.5$$) will be **excluded** whenever they receive a **negative error** ($$\epsilon < -0.5$$).

Mathematically, for any symmetric error distribution $$f_\epsilon$$ and any continuous distribution $$F_S$$ with density near $$c$$:

$$\mathbb{E}[\epsilon \mid S + \epsilon \ge c] = \frac{\int_0^\infty \epsilon \big[P(S \ge c - \epsilon) - P(S \ge c + \epsilon)\big] f_\epsilon(\epsilon)\,d\epsilon}{P(S + \epsilon \ge c)} > 0$$

Because $$P(S \ge c - \epsilon) \ge P(S \ge c + \epsilon)$$ for all $$\epsilon > 0$$ (and strictly greater wherever $$S$$ has positive mass around the cutoff), positive noise is disproportionately represented among those selected above $$c$$. Thus:

$$\mathbb{E}[\hat{S} \mid \hat{S} \ge 92] > \mathbb{E}[S \mid \hat{S} \ge 92]$$

_(Note: In realistic credit populations where fewer applicants have extreme high scores above_ $$92$$ _than just below_ $$92$$_, this asymmetry—and **regression to the mean**—is even stronger. Conversely, for the rejected pool_ $$\hat{S} < 92$$_, the model slightly underestimates true creditworthiness, while across the unselected population as a whole the errors cancel out.)_

</details>

<details>

<summary>[UBER] Classification Metrics for Fraud Detection</summary>

You are building a binary classifier for fraud detection. Which evaluation metrics would you monitor, how is each defined, and what does each tell you?

**Answer**

In fraud detection, the positive class (fraud) is typically very rare (often $$< 1\%$$), and false negatives (missed fraud) and false positives (blocking legitimate users) carry very different business costs. Because **Accuracy** ($$\frac{TP + TN}{TP + TN + FP + FN}$$) can exceed $$99\%$$ even for a trivial model that predicts "not fraud" for every transaction, it is uninformative on its own. Instead, monitor a combination of threshold-dependent, ranking, calibration, and cost-based metrics:

1. **Precision (Positive Predictive Value):** $$\text{Precision} = \frac{TP}{TP + FP}$$
   * _Interpretation:_ Out of all transactions flagged as fraud, what fraction are genuinely fraudulent? High precision limits customer friction, manual review volume, and lost revenue from false declines.
2. **Recall (Sensitivity / True Positive Rate):** $$\text{Recall} = \frac{TP}{TP + FN}$$
   * _Interpretation:_ Out of all actual fraudulent transactions, what fraction did the model catch? High recall directly minimizes direct financial losses from missed fraud.
3. **False Positive Rate (FPR) / Specificity:** $$\text{FPR} = \frac{FP}{FP + TN} = 1 - \text{Specificity}$$
   * _Interpretation:_ What fraction of legitimate transactions are wrongly flagged? Often fraud systems tune thresholds to hit a strict FPR ceiling (e.g., $$\text{FPR} \le 0.5\%$$) while maximizing recall.
4. $$F_1$$ **and** $$F_\beta$$ **Score:** $$F_\beta = (1 + \beta^2) \cdot \frac{\text{Precision} \cdot \text{Recall}}{\beta^2 \cdot \text{Precision} + \text{Recall}}$$
   * _Interpretation:_ Harmonic mean balancing precision and recall. $$F_1$$ ($$\beta = 1$$) weights both equally; $$\beta > 1$$ prioritizes catching fraud (recall), while $$\beta < 1$$ prioritizes avoiding false declines (precision).
5. **PR-AUC (Area Under the Precision-Recall Curve) vs. ROC-AUC:**
   * **ROC-AUC** plots $$\text{TPR}$$ vs. $$\text{FPR}$$ across thresholds and measures how well the model ranks a random fraud case above a random legitimate case. However, when $$TN$$ is huge, $$\text{FPR}$$ stays small even with many false positives, making ROC-AUC appear overly optimistic.
   * **PR-AUC** plots Precision vs. Recall across thresholds, ignoring $$TN$$ and focusing directly on performance on the minority fraud class—making it much more sensitive to false-positive improvements under heavy class imbalance.
6. **Log-Loss (Binary Cross-Entropy) & Calibration:** $$\text{Log-Loss} = -\frac{1}{N}\sum_{i=1}^N \big[y_i \log(\hat{p}_i) + (1 - y_i)\log(1 - \hat{p}_i)\big]$$
   * _Interpretation:_ Evaluates whether predicted probabilities $$\hat{p}_i$$ are well-calibrated, which is essential if downstream rules combine probability with transaction dollar amount (expected loss $$= \hat{p}_i \times \text{amount}_i$$).
7. **Dollar-Weighted / Expected Cost Metric:**
   * _Interpretation:_ Weighs actual fraud losses prevented against operational review costs and lost lifetime value from wrongly declined good transactions to align model selection directly with business impact.

</details>

<details>

<summary>[ROBINHOOD] Handling Severe Class Imbalance in Binary Classification</summary>

Suppose you are building a binary classifier for a heavily imbalanced dataset—say, 1% positive cases and 99% negative cases. How would you handle this situation from end to end?

**Answer**

With a 99:1 split, a lazy model that yells "Negative!" at every single user instantly scores 99% accuracy—and delivers zero business value (the classic **accuracy paradox**). Here is a practical playbook for taming severe class imbalance:

1. **Check Whether You Can Source More Positive Data:**
   * Before tweaking algorithms, ask if additional positive examples exist (longer historical lookback window, adjacent product labels, or weak supervision/data augmentation). More genuine minority signal beats synthetic tricks almost every time.
2. **Switch to Imbalance-Aware Evaluation Metrics:**
   * Ditch raw accuracy. Track **PR-AUC** (Precision-Recall AUC—far more sensitive to false positives under heavy imbalance than ROC-AUC), **Precision**, **Recall**, $$F_1$$ **/** $$F_\beta$$, **Matthews Correlation Coefficient (MCC)**, and **Log-Loss / Brier Score** if calibrated probabilities matter.
3. **Tune the Decision Threshold & Cost Matrix (Often Highest ROI!):**
   * Classifiers don't have to cut off at $$0.50$$! Keep the model trained on the natural class priors so probabilities remain calibrated, then pick the threshold $$t$$ on a validation set that optimizes $$F_\beta$$ or minimizes expected business cost (e.g., missed fraud cost vs. false-alarm friction).
4. **Use Class Weights / Cost-Sensitive Loss:**
   * Pass `class_weight='balanced'` (or `scale_pos_weight` in XGBoost) so misclassifying a rare positive sample incurs a proportionally larger loss penalty during training without throwing away negative training rows.
5. **Resampling Techniques (Strictly Inside Training Folds!):**
   * **Undersampling the majority class:** Fast and great when you have millions of negative rows; pair with **Balanced Bagging** (train $$K$$ models, each using all 1% positives plus a different random subset of negatives, then average predictions) so no negative information is wasted.
   * **Oversampling / SMOTE:** Duplicate rare rows or generate synthetic minority neighbors via **SMOTE** (interpolating between nearby minority points in feature space).
   * _Golden rule:_ **Never** oversample or apply SMOTE before splitting train/validation/test—otherwise clones leak across folds and make validation scores look magically over-optimistic! (Also remember to **recalibrate** predicted probabilities afterward if you resample.)

</details>

<details>

<summary>[AIRBNB] Improving an Underperforming Logistic Regression Model</summary>

You train a simple logistic regression classifier on a business problem, and its validation performance is underwhelming. What diagnostic steps and modeling improvements would you try, and what alternative models might you explore?

**Answer**

When a simple logistic regression stumbles, treat it like a detective story—first check whether the bottleneck is **high bias** (model too simple), **noisy/messy inputs**, or **overfitting**:

**1. Fix Input Data & Feature Representation**

* **Scale/normalize numerical features:** Standardization (z-scores) helps gradient-based solvers converge smoothly and keeps L1/L2 regularization fair across features of wildly different units.
* **Handle outliers & skewed distributions:** Apply log/square-root transforms or winsorization so extreme values don't yank the linear log-odds boundary around.
* **Drop noisy or redundant predictors:** Remove near-zero variance columns and check VIF/correlations so multicollinearity doesn't destabilize weights.
* **Engineer richer features:** Because vanilla logistic regression can only draw a straight hyperplane in input space, **feature engineering is its superpower**. Add domain ratios, **interaction terms** ($$x_1 \cdot x_2$$), **polynomial terms** ($$x_1^2$$), **binning/splines** for non-monotonic effects (e.g., age or price tiers), and proper categorical encodings (one-hot or out-of-fold target encoding).

**2. Tune Training & Regularization**

* **Regularization + Cross-Validation:** Sweep regularization strength `C` and compare **L1 (Lasso)** for sparse feature selection, **L2 (Ridge)** for correlated predictors, or **Elastic Net** via $$k$$-fold CV.
* **Address class imbalance & threshold tuning:** Check if poor precision/recall comes from a naive $$0.5$$ cutoff or imbalanced loss weighting.
* **Check learning curves & data quality:** Plot train vs. validation curves to see if you're underfitting (both errors high $$\to$$ need better features/more expressive model) vs. overfitting (train good, val bad $$\to$$ more data/regularization). Also audit label leakage or label noise!

**3. Switch to Non-Linear Model Families (When Linear Boundaries Hit a Ceiling)**

If the true decision boundary is curved or relies on deep multi-way feature interactions:

* **Gradient Boosted Trees (XGBoost / LightGBM / CatBoost) or Random Forests:** Capture arbitrary non-linearities and feature interactions out of the box with minimal scaling/preprocessing.
* **Kernel SVMs (e.g., RBF kernel):** Great for smooth non-linear boundaries on small-to-medium datasets.
* **Neural Networks:** Ideal when you have massive data volume or unstructured inputs (text, images, sequences).

</details>

<details>

<summary>[AFFIRM] Explaining Loan Rejections Without Inspecting Model Weights</summary>

Suppose you are running a binary classification model for loan underwriting (say, a black-box ensemble), and regulators require giving rejected applicants specific reasons why they were declined. **Without peeking inside the model's feature weights**, how can you generate those rejection explanations?

**Answer**

Even when a model is an opaque black box—meaning you can only feed inputs $$x$$ in and read predicted probabilities $$\hat{p}(x)$$ out—you still have strong **model-agnostic interpretability** tools to pinpoint why an applicant got rejected:

**1. Global & Marginal Sensitivity: Partial Dependence Plots (PDPs) & ICE Curves**

* A **Partial Dependence Plot (PDP)** shows the average marginal effect of a single feature $$x_j$$ on the predicted approval probability while holding all other features fixed across the dataset: $$\hat{f}_j(x_j) = \frac{1}{n} \sum_{i=1}^{n} \hat{f}\big(x_j, x_{i, -j}\big)$$
* **Individual Conditional Expectation (ICE)** curves take this one step further for a _specific_ rejected applicant: hold that applicant's other features fixed and sweep one feature (e.g., FICO score from 550 to 800, or debt-to-income ratio from 60% down to 15%) to see which feature moves their approval odds the fastest!

**2. Concrete "All-Else-Equal" Counterfactual Example**

Imagine four applicants whose income (100k USD), existing debt (10k USD), and credit card count (2) are identical—only their FICO score differs:

* Applicant A: FICO $$720 \implies$$ Approved
* Applicant B: FICO $$700 \implies$$ Approved
* Applicant C: FICO $$650 \implies$$ Rejected
* Applicant D: FICO $$600 \implies$$ Rejected

By probing the model _ceteris paribus_ (all else equal) and observing that raising Applicant C's FICO score above \~680 flips the decision to "Approved," we can cleanly report: _"Primary reason for decline: Credit score too low relative to approval threshold."_

**3. Local Post-Hoc Perturbation Methods (LIME & KernelSHAP)**

For automated, per-applicant **adverse action reason codes** in production:

* **Counterfactual Explanations ("What-If" Recourse):** Search for the smallest realistic feature changes $$\Delta x$$ (e.g., "reduce credit utilization by 15% or increase annual income by 8k") that flip the prediction from Reject to Approve.
* **LIME (Local Interpretable Model-agnostic Explanations):** Perturb the applicant's feature vector slightly to generate synthetic neighbors, query the black-box model on each neighbor, and fit a simple sparse linear surrogate locally around that applicant.
* **KernelSHAP / TreeSHAP:** Measure each feature's average marginal contribution toward pushing the applicant's score away from the population average (or an approved reference baseline) to rank the top 3–4 negative drivers as adverse action codes.

</details>

<details>

<summary>[IBM] Differential Entropy of a Univariate Gaussian Random Variable</summary>

Let $$X \sim \mathcal{N}(\mu, \sigma^2)$$ be a univariate Gaussian random variable. Derive its differential entropy $$h(X)$$.

**Answer**

For a continuous random variable $$X$$ with probability density function $$p(x)$$, **differential entropy** (in nats, using natural log) is defined as:

$$h(X) = -\int_{-\infty}^{\infty} p(x) \ln p(x)\,dx = \mathbb{E}\big[-\ln p(X)\big]$$

**Step 1: Write Down the Gaussian PDF and Take** $$-\ln p(x)$$

For $$X \sim \mathcal{N}(\mu, \sigma^2)$$, the PDF is:

$$p(x) = \frac{1}{\sigma\sqrt{2\pi}} \exp\!\left(-\frac{(x - \mu)^2}{2\sigma^2}\right)$$

Taking the negative natural logarithm turns that scary exponent into a tidy sum:

$$-\ln p(x) = \ln\big(\sigma\sqrt{2\pi}\big) + \frac{(x - \mu)^2}{2\sigma^2}$$

**Step 2: Take the Expectation (Integrate Against** $$p(x)$$**)**

Substitute into the entropy formula and use linearity of integration:

$$h(X) = \int_{-\infty}^{\infty} p(x)\,\ln\big(\sigma\sqrt{2\pi}\big)\,dx + \int_{-\infty}^{\infty} p(x)\,\frac{(x - \mu)^2}{2\sigma^2}\,dx$$

Let's evaluate each piece:

1. **First term:** Since $$\ln(\sigma\sqrt{2\pi})$$ is a constant and any valid PDF integrates to $$1$$ ($$\int_{-\infty}^\infty p(x)\,dx = 1$$): $$\ln\big(\sigma\sqrt{2\pi}\big) \int_{-\infty}^{\infty} p(x)\,dx = \ln\big(\sigma\sqrt{2\pi}\big)$$
2. **Second term:** Notice $$\int_{-\infty}^\infty p(x)(x - \mu)^2\,dx$$ is literally the definition of $$\text{Var}(X) = \sigma^2$$! So: $$\frac{1}{2\sigma^2} \int_{-\infty}^{\infty} (x - \mu)^2 p(x)\,dx = \frac{\sigma^2}{2\sigma^2} = \frac{1}{2}$$

**Step 3: Combine and Simplify**

$$h(X) = \frac{1}{2} + \ln\big(\sigma\sqrt{2\pi}\big) = \frac{1}{2}\ln(e) + \frac{1}{2}\ln(2\pi\sigma^2) = \frac{1}{2}\ln\big(2\pi e \sigma^2\big) \text{ nats}$$

_(If using base-2 logarithms for bits instead of nats, simply swap_ $$\ln$$ _for_ $$\log_2$$_:_ $$h(X) = \frac{1}{2}\log_2(2\pi e \sigma^2)$$ _bits.)_

**Two Neat Sanity Checks:**

* **Independent of the mean** $$\mu$$**:** Shifting a bell curve left or right doesn't change how uncertain or spread out it is—only the standard deviation $$\sigma$$ matters!
* **Can be negative:** Unlike discrete Shannon entropy (always $$\ge 0$$), differential entropy drops below $$0$$ when the distribution is super tightly concentrated ($$\sigma < \frac{1}{\sqrt{2\pi e}}$$). Also, among _all_ continuous distributions with fixed variance $$\sigma^2$$, the Gaussian achieves the **maximum possible entropy**!

</details>

<details>

<summary>[CITADEL] Gaussian Naive Bayes vs. Logistic Regression</summary>

Compare and contrast **Gaussian Naive Bayes (GNB)** and **Logistic Regression**. How do they differ mathematically, and when would you pick one over the other?

**Answer**

At first glance, Gaussian Naive Bayes and Logistic Regression look like completely different species—one counts means and variances from Bayes' rule, while the other runs gradient descent on log-loss. Yet under the hood, they are surprisingly close cousins!

**1. Core Differences: Generative vs. Discriminative**

* **Model Family:**
  * **GNB is Generative:** It models the joint distribution $$P(X, Y) = P(Y)\prod_{j=1}^{d} P(X_j \mid Y)$$, assuming each continuous feature $$X_j \mid Y=y \sim \mathcal{N}(\mu_{jy}, \sigma_{jy}^2)$$ is conditionally independent given the class. Predictions come via Bayes' rule.
  * **Logistic Regression is Discriminative:** It skips modeling $$P(X \mid Y)$$ entirely and directly learns the conditional posterior $$P(Y=1 \mid X) = \sigma(w^T x + b)$$ by minimizing cross-entropy (log-loss).
* **Training Mechanics:**
  * **GNB:** Closed-form parameter estimates (just sample class priors, class means, and class variances—blazingly fast, single pass over the data!).
  * **Logistic Regression:** No closed-form solution; requires iterative optimization (gradient descent, L-BFGS, Newton-Raphson).

**2. The Surprising Mathematical Link**

If GNB uses **shared class variances** ($$\sigma_{j,0}^2 = \sigma_{j,1}^2 = \sigma_j^2$$ for each feature), plugging the Gaussian densities into the log-odds $$\ln\frac{P(Y=1\mid X)}{P(Y=0\mid X)}$$ cancels all $$x_j^2$$ terms—producing a **linear decision boundary identical in functional form to Logistic Regression**! (If class variances differ, GNB produces a _quadratic_ boundary.)

The crucial difference is _how_ they fit those weights: GNB forces conditional independence when estimating parameters, whereas Logistic Regression lets correlated features adjust jointly to minimize classification error.

**3. When to Use Which? (The Ng & Jordan Sample-Size Trade-off)**

* **Choose Gaussian Naive Bayes when:**
  * **Training data is very small:** GNB's strong distributional assumptions give it much lower variance—classic theory (Ng & Jordan, 2001) shows generative models converge to their asymptotic error in $$\mathcal{O}(\log d)$$ samples versus $$\mathcal{O}(d)$$ for discriminative Logistic Regression.
  * You need ultra-fast training/incremental updates or have strong prior beliefs about feature distributions.
* **Choose Logistic Regression when:**
  * **Features are correlated:** GNB's independence assumption breaks down when predictors are correlated (it effectively double-counts redundant evidence, making predicted probabilities overconfident near $$0$$ or $$1$$!). Logistic Regression splits weight cleanly across correlated features.
  * **You have moderate-to-large data and want calibrated probabilities:** With enough samples, Logistic Regression almost always achieves lower asymptotic error and cleaner probability calibration than GNB.

</details>

<details>

<summary>[TWO SIGMA] The Kernel Trick in Support Vector Machines</summary>

Explain how the kernel trick works in Support Vector Machines (SVMs) with a concrete example, and discuss how you choose an appropriate kernel in practice.

**Answer**

Suppose your data points look like a bullseye—red dots inside a circle of radius $$1$$, blue dots in a ring outside—impossible to slice cleanly with a straight line in 2D! You _could_ manually create polynomial features into 3D, 10D, or even infinite dimensions... except computing dot products in million-dimensional spaces would melt your CPU before lunch.

**1. The Core Idea of the Kernel Trick**

In the dual formulation of an SVM, training and prediction only ever depend on **pairwise dot products** $$\langle \phi(x_i), \phi(x_j) \rangle$$ between mapped feature vectors—never on the raw coordinates $$\phi(x)$$ themselves! A **kernel function** $$K(x_i, x_j)$$ computes that exact high-dimensional dot product _directly inside the original low-dimensional space_:

$$K(x_i, x_j) = \phi(x_i)^T \phi(x_j)$$

**2. Concrete Quadratic Example (2D** $$\to$$ **3D)**

Take two 2D vectors $$u = (u_1, u_2)^T$$ and $$v = (v_1, v_2)^T$$, and define the simple polynomial kernel $$K(u, v) = (u^T v)^2$$:

$$K(u, v) = (u_1 v_1 + u_2 v_2)^2 = u_1^2 v_1^2 + 2 u_1 u_2 v_1 v_2 + u_2^2 v_2^2 = \phi(u)^T \phi(v)$$

where $$\phi(x) = (x_1^2,\, \sqrt{2}\,x_1 x_2,\, x_2^2)^T$$! Notice what happened: we implicitly evaluated a dot product in 3D space using only 2 multiplications and 1 squaring in 2D! Extend that logic to the **RBF (Gaussian) kernel** $$K(u, v) = \exp(-\gamma \|u - v\|_2^2)$$, and via Taylor expansion it corresponds to an _infinite-dimensional_ feature mapping computed in $$\mathcal{O}(d)$$ time!

**3. How to Choose a Kernel**

* **Linear kernel (**$$K(u, v) = u^T v$$**):** First thing to try when features $$d$$ are already huge (e.g., TF-IDF text, sparse tabular data) or when data is roughly linearly separable—fastest and lowest overfitting risk.
* **RBF / Gaussian kernel:** Best default when features are modest, boundaries are curved/nonlinear, and you don't have strong domain structure. Tune `(C, gamma)` via cross-validation after scaling features!
* **Polynomial kernel:** Useful when fixed-degree feature interactions matter (e.g., NLP bigrams/trigrams, vision).
* Always validate kernel choice + hyperparameters empirically using CV on your task's target metric (`ROC-AUC`, `PR-AUC`, `F1`, etc.).

</details>

<details>

<summary>[CITADEL] Binary Logistic Regression Formulation &#x26; MLE Derivation</summary>

Write down the probabilistic formulation of binary logistic regression and derive the log-likelihood function along with its gradient for Maximum Likelihood Estimation (MLE).

**Answer**

Linear regression outputs numbers from $$-\infty$$ to $$+\infty$$, which makes for terrible probabilities (predicting a `-0.4` or `1.7` probability of loan default tends to raise eyebrows!). Logistic regression fixes this by wrapping a linear score inside the logistic sigmoid function.

**1. Model Formulation (Log-Odds & Sigmoid)**

For observation $$x_i \in \mathbb{R}^d$$ (including a constant `1` for intercept $$\beta_0$$) and binary label $$y_i \in \{0, 1\}$$, logistic regression assumes the log-odds (logit) is linear in $$x_i$$:

$$\log \frac{P(y_i = 1 \mid x_i)}{1 - P(y_i = 1 \mid x_i)} = \beta^T x_i$$

Solving for $$p_i = P(y_i = 1 \mid x_i, \beta)$$ gives the sigmoid probability:

$$p_i = \sigma(\beta^T x_i) = \frac{1}{1 + e^{-\beta^T x_i}}, \qquad 1 - p_i = \frac{e^{-\beta^T x_i}}{1 + e^{-\beta^T x_i}} = \frac{1}{1 + e^{\beta^T x_i}}$$

**2. Likelihood & Log-Likelihood**

Assuming $$N$$ independent Bernoulli observations, $$P(y_i \mid x_i, \beta) = p_i^{y_i}(1 - p_i)^{1 - y_i}$$. Multiplying across all $$N$$ points gives the likelihood $$L(\beta) = \prod_{i=1}^{N} p_i^{y_i}(1 - p_i)^{1 - y_i}$$. Taking logs turns the product into a concave sum:

$$\ell(\beta) = \sum_{i=1}^{N} \Big[y_i \log p_i + (1 - y_i)\log(1 - p_i)\Big]$$

(Equivalently, minimizing negative log-likelihood is minimizing **binary cross-entropy**!)

**3. Gradient Derivation (Why It Looks So Clean)**

Using the neat sigmoid derivative identity $$\frac{d\sigma(z)}{dz} = \sigma(z)(1 - \sigma(z))$$ and writing $$z_i = \beta^T x_i$$:

$$\nabla_{\beta} \ell(\beta) = \sum_{i=1}^{N} \left[\frac{y_i}{p_i} - \frac{1 - y_i}{1 - p_i}\right] p_i(1 - p_i) x_i = \sum_{i=1}^{N} \big[y_i(1 - p_i) - (1 - y_i)p_i\big] x_i = \sum_{i=1}^{N} (y_i - p_i) x_i$$

Setting $$\nabla_{\beta} \ell(\beta) = 0$$ has no closed-form solution (because $$p_i$$ is nonlinear in $$\beta$$), **but** $$\ell(\beta)$$ is strictly concave (with non-collinear data), so Gradient Ascent / Newton-Raphson / L-BFGS reliably climbs straight to the unique global maximum!

</details>

<details>

<summary>[META] PR-AUC vs. ROC-AUC: When Precision-Recall Curves Are Preferable</summary>

Compare the ROC curve and the Precision–Recall (PR) curve. Under heavy class imbalance, why can ROC-AUC look misleadingly optimistic while PR-AUC reveals poor performance?

**Answer**

* **ROC Curve:** Plots $$\text{TPR} = \frac{TP}{TP + FN}$$ vs. $$\text{FPR} = \frac{FP}{FP + TN}$$.
* **PR Curve:** Plots $$\text{Precision} = \frac{TP}{TP + FP}$$ vs. $$\text{Recall} = \frac{TP}{TP + FN}$$.

**Why ROC-AUC Can Mislead Under Heavy Imbalance:**

In fraud or rare-disease detection (say, `100` positives and `100,000` negatives):
* Suppose a noisy model flags `2,000` false positives to catch `90` true frauds.
* **ROC view:** $$\text{TPR} = 0.90$$ and $$\text{FPR} = \frac{2000}{100000} = 0.02$$—because `TN = 98,000` sits in the denominator of FPR, ROC-AUC stays close to **0.98**, hiding the disaster!
* **PR view:** $$\text{Precision} = \frac{90}{2090} \approx 4.3\%$$—over 95% of your fraud alerts are false alarms! PR-AUC strips out `TN` completely and immediately exposes false-positive bloat.

*(Note: Unlike ROC-AUC where random guessing is always `0.5`, the random baseline for PR-AUC equals the **positive prevalence** $$p = \frac{P}{P + N}$$!)*

</details>

<details>

<summary>[CITADEL] Probabilistic Interpretation of ROC-AUC</summary>

Give the exact probabilistic interpretation of the ROC-AUC score (equivalence to the Mann–Whitney U statistic), and explain what happens to ROC-AUC if you multiply all predicted probabilities by 3.

**Answer**

**Probabilistic Meaning:**

If you randomly sample one true positive observation $$X^+$$ and one true negative observation $$X^-$$, **ROC-AUC equals the probability that the classifier assigns a strictly higher score to the positive example than to the negative example** (counting ties as `0.5`):

$$\text{ROC-AUC} = P\big(\hat{s}(X^+) > \hat{s}(X^-)\big) + \frac{1}{2} P\big(\hat{s}(X^+) = \hat{s}(X^-)\big)$$

* **Random classifier:** `0.5` (50/50 coin flip on pairwise ordering).
* **Perfect ranker:** `1.0` (every positive ranks above every negative).

**Multiplying All Scores by 3:**

ROC-AUC **stays completely unchanged**! Multiplying by a positive constant `3` is strictly monotonically increasing, so every pairwise inequality $$\hat{s}(X^+) > \hat{s}(X^-)$$ is preserved identically—even if scores now exceed `1.0`!

</details>

<details>

<summary>[STANFORD] Why Log-Loss (Cross-Entropy) Is Preferred Over MSE for Classification</summary>

In binary classification with a sigmoid output $$\hat{y} = \sigma(z)$$, why do we minimize Binary Cross-Entropy (Log-Loss) instead of Mean Squared Error (MSE)?

**Answer**

1. **Convexity vs. Non-Convexity:**
   * With $$\hat{y} = \sigma(w^T x)$$, MSE loss $$\frac{1}{2}(\sigma(w^T x) - y)^2$$ is **non-convex** in $$w$$—containing flat plateaus and local minima!
   * Binary cross-entropy $$-y\log \sigma(w^T x) - (1-y)\log(1 - \sigma(w^T x))$$ is **strictly convex** in $$w$$ (for non-collinear data), guaranteeing a single global optimum.
2. **Gradient Behavior When Confidently Wrong:**
   * Differentiating MSE with respect to logit $$z = w^T x$$ introduces an extra $$\sigma'(z) = \hat{y}(1 - \hat{y})$$ factor:

$$\frac{\partial \mathcal{L}_{\text{MSE}}}{\partial z} = (\hat{y} - y)\,\hat{y}(1 - \hat{y})$$

   If $$y = 1$$ and the model is maximally wrong ($$\hat{y} \to 0$$), $$\hat{y}(1 - \hat{y}) \to 0$$—**gradients vanish right when the error is largest!**
   * Differentiating Log-Loss cancels the $$\sigma'(z)$$ factor cleanly:

$$\frac{\partial \mathcal{L}_{\text{BCE}}}{\partial z} = \hat{y} - y$$

   The gradient is directly proportional to the error $$(\hat{y} - y)$$, driving fast recovery from confident mistakes.

**Numerical Example:** Suppose true label $$y = 1$$ and the model outputs a horribly wrong probability $$\hat{y} = 0.01$$ (confident negative!):
* **MSE gradient magnitude:** $$|(0.01 - 1) \times 0.01 \times 0.99| \approx 0.0098$$ (almost zero—learning stalls!).
* **Log-Loss gradient magnitude:** $$|0.01 - 1| = 0.99$$ (**100x stronger** corrective gradient!).

</details>

---

## Related Chapters

* [Regression](regression.md)
* [Tree-Based Approaches](tree-based-approaches.md)
* [Bias/Variance Tradeoff](bias-variance-tradeoff.md)
* [Logistic Regression from Scratch](../python/algorithms-from-scratch/logistic-regression.md)
* [Sampling & Imbalanced Data](../model-building/data/sampling.md)
