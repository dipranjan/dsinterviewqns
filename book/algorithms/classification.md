# Classification

## Logistic Regression

It is easy to say that the linear regression predicts a “value” of the targeted variable through a linear combination of the given features, while on the other hand, a Logistic regression predicts “probability value” through a linear combination of the given features plugged inside a logistic function. Linear regression is unbounded, and this brings logistic regression into picture. Their value strictly ranges from 0 to 1.

<figure><img src="../.gitbook/assets/image3.png" alt=""><figcaption><p>Logistic regression uses Sigmoid function to transform linear regression into the logit function. Logit is nothing but log of Odds. Then using log of Odds it calculates the required probability. (<a href="https://www.vebuso.com/2020/02/linear-to-logistic-regression-explained-step-by-step/">Source</a>)</p></figcaption></figure>

### Cost Function

One more thing to note here is that logistic regression uses maximum likelihood estimation (MLE) instead of least squares method of minimizing the error which is used in linear models. In Linear regression we minimized SSE. In Logistic Regression we maximize log likelihood instead. Linear regression uses mean squared error as its cost function. If this is used for logistic regression, then it will be a non-convex function of parameters (theta). Gradient descent will converge into global minimum only if the function is convex.

<figure><img src="../.gitbook/assets/image4 (2).png" alt=""><figcaption><p>Cost function (<a href="https://pvgisours.tistory.com/59">Source</a>)</p></figcaption></figure>

## Metrics

<figure><img src="../.gitbook/assets/image5 (5).png" alt=""><figcaption><p>Confusion Matrix and key Metrics</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image6 (5).png" alt=""><figcaption><p>(a) ROC curve (b) Precision-Recall curve. Both are a helpful diagnostic tool for evaluating a single classifier but challenging for comparing classifiers. Like ROC AUC, we can calculate the area under the curve as a score and use that score to compare classifiers. The focus on the minority class makes the Precision-Recall AUC more useful for imbalanced classification problems. (<a href="https://machinelearningmastery.com/tour-of-evaluation-metrics-for-imbalanced-classification/">Source</a>)</p></figcaption></figure>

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

&#x20;**Training:** To train a Naive Bayes classifier, you need labeled training data where you know both the features and the corresponding class labels. The training process involves:

a. Calculating Prior Probabilities (P(C)):

* Calculate the prior probability of each class, i.e., the probability that an example belongs to that class based on the training data.

b. Estimating Conditional Probabilities (P(Xᵢ | C)):

* For each feature Xᵢ and each class C, estimate the conditional probability that the feature Xᵢ occurs given the class C. This is typically done using techniques like Maximum Likelihood Estimation (MLE) or Laplace smoothing (to handle zero probabilities).

&#x20;**Types of Naive Bayes:** There are different variants of Naive Bayes classifiers, including:

* **Gaussian Naive Bayes**: Assumes that continuous features follow a Gaussian distribution.
* **Multinomial Naive Bayes**: Used for discrete data like text data, where features represent word counts or frequencies.
* **Bernoulli Naive Bayes**: Suitable for binary data, where features are binary variables.

**Advantages:**

* Naive Bayes is simple, computationally efficient, and scales well to high-dimensional data.
* It works well with small to moderate-sized datasets.
* It is particularly effective for text classification tasks like spam detection and sentiment analysis.

&#x20;**Limitations:**

* The "naive" assumption of feature independence may not hold in some real-world scenarios.
* It can perform poorly when features are highly correlated.
* Handling of continuous and numerical data may require additional preprocessing.

Despite its simplifying assumptions, Naive Bayes is a powerful and often surprisingly effective algorithm, especially for text classification tasks and situations where feature independence is a reasonable approximation.

## Questions

<details>

<summary>[ROBINHOOD] Interpret Coefficients</summary>

How would you interpret coefficients of logistic regression for categorical and boolean variables?

**Answer**

**Reference:** [Explanation](https://www.displayr.com/how-to-interpret-logistic-regression-coefficients/)

Let's explain this using an example. The table below shows the main outputs from the logistic regression. It is very obvious which are the categorial variables out here: ![](<../.gitbook/assets/image1 (3).png>)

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
  * *Pros:* Captures complex non-linear feature interactions automatically, handles missing values, and trains quickly on tabular aggregates.
  * *Cons:* Does not natively learn dense embeddings for high-cardinality user/item IDs (cold-start or sparse IDs require target encoding or precomputed embeddings), and raw tree scores often need post-hoc calibration (e.g., isotonic regression or Platt scaling) to yield true probabilities.
* **Logistic Regression / Factorization Machines (FM):**
  * *Pros:* Fast, interpretable, outputs naturally well-calibrated probabilities (logistic regression), and FMs handle sparse `(user, item)` interactions efficiently.
  * *Cons:* Limited expressive power for higher-order non-linearities unless features are manually crossed.
* **Two-Tower Neural Network (or Hybrid CF + Tabular):**
  * *Pros:* Learns joint user and item representations, handles cold-start via side features, and scales to millions of items via Approximate Nearest Neighbors (ANN).
  * *Cons:* Higher engineering/serving complexity, requires larger data volume, and is less interpretable.

**4. Evaluation**

Since propensity scores are used as probabilities (not just rankings), evaluate both **calibration** (**Log-Loss**, **Brier Score**, reliability diagrams) and **ranking/discrimination** (**ROC-AUC**, **PR-AUC**), followed by online A/B tests to confirm downstream conversion and retention lift.

</details>

<details>

<summary>[AFFIRM] Effect of Square-Root Score Transformation on ROC Curve</summary>

Suppose a fraud classifier outputs predicted probabilities $$p \in [0, 1]$$ for loan applications. If we transform every predicted score by taking its square root, $$\hat{s} = \sqrt{p}$$, how does the ROC curve change? What types of score transformations *would* change the ROC curve?

**Answer**

**1. Impact of $$\hat{s} = \sqrt{p}$$ on the ROC Curve**

The ROC curve **does not change at all** (and therefore ROC-AUC remains identical).

An ROC curve plots the True Positive Rate ($$\text{TPR}$$) against the False Positive Rate ($$\text{FPR}$$) across all possible decision thresholds. Consequently, the ROC curve depends **only on the relative rank ordering** of the predicted scores across positive and negative examples—not on their absolute magnitudes or calibration.

On the domain $$p \in [0, 1]$$, the function $$g(p) = \sqrt{p}$$ is **strictly monotonically increasing**:

$$0 \le p_1 < p_2 \le 1 \implies \sqrt{p_1} < \sqrt{p_2}$$

Although taking the square root shifts score values upward (e.g., $$0.25 \to 0.50$$) and changes which observations fall above a *fixed* threshold like $$0.5$$ (distorting probability calibration), every threshold $$t$$ on $$p$$ corresponds one-to-one to threshold $$\sqrt{t}$$ on $$\sqrt{p}$$ with the exact same classification decisions. Thus, the entire set of $$(\text{FPR}, \text{TPR})$$ pairs traced out across all thresholds is unchanged.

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

* Applicants whose true score is **just below $$92$$** (e.g., $$91.5$$) will still pass the cutoff whenever they receive a **positive error** ($$\epsilon > +0.5$$), pulling them into the approved cohort.
* Applicants whose true score is **just above $$92$$** (e.g., $$92.5$$) will be **excluded** whenever they receive a **negative error** ($$\epsilon < -0.5$$).

Mathematically, for any symmetric error distribution $$f_\epsilon$$ and any continuous distribution $$F_S$$ with density near $$c$$:

$$\mathbb{E}[\epsilon \mid S + \epsilon \ge c] = \frac{\int_0^\infty \epsilon \big[P(S \ge c - \epsilon) - P(S \ge c + \epsilon)\big] f_\epsilon(\epsilon)\,d\epsilon}{P(S + \epsilon \ge c)} > 0$$

Because $$P(S \ge c - \epsilon) \ge P(S \ge c + \epsilon)$$ for all $$\epsilon > 0$$ (and strictly greater wherever $$S$$ has positive mass around the cutoff), positive noise is disproportionately represented among those selected above $$c$$. Thus:

$$\mathbb{E}[\hat{S} \mid \hat{S} \ge 92] > \mathbb{E}[S \mid \hat{S} \ge 92]$$

*(Note: In realistic credit populations where fewer applicants have extreme high scores above $$92$$ than just below $$92$$, this asymmetry—and **regression to the mean**—is even stronger. Conversely, for the rejected pool $$\hat{S} < 92$$, the model slightly underestimates true creditworthiness, while across the unselected population as a whole the errors cancel out.)*

</details>

<details>

<summary>[UBER] Classification Metrics for Fraud Detection</summary>

You are building a binary classifier for fraud detection. Which evaluation metrics would you monitor, how is each defined, and what does each tell you?

**Answer**

In fraud detection, the positive class (fraud) is typically very rare (often $$< 1\%$$), and false negatives (missed fraud) and false positives (blocking legitimate users) carry very different business costs. Because **Accuracy** ($$\frac{TP + TN}{TP + TN + FP + FN}$$) can exceed $$99\%$$ even for a trivial model that predicts "not fraud" for every transaction, it is uninformative on its own. Instead, monitor a combination of threshold-dependent, ranking, calibration, and cost-based metrics:

1. **Precision (Positive Predictive Value):**
   $$\text{Precision} = \frac{TP}{TP + FP}$$
   * *Interpretation:* Out of all transactions flagged as fraud, what fraction are genuinely fraudulent? High precision limits customer friction, manual review volume, and lost revenue from false declines.
2. **Recall (Sensitivity / True Positive Rate):**
   $$\text{Recall} = \frac{TP}{TP + FN}$$
   * *Interpretation:* Out of all actual fraudulent transactions, what fraction did the model catch? High recall directly minimizes direct financial losses from missed fraud.
3. **False Positive Rate (FPR) / Specificity:**
   $$\text{FPR} = \frac{FP}{FP + TN} = 1 - \text{Specificity}$$
   * *Interpretation:* What fraction of legitimate transactions are wrongly flagged? Often fraud systems tune thresholds to hit a strict FPR ceiling (e.g., $$\text{FPR} \le 0.5\%$$) while maximizing recall.
4. **$$F_1$$ and $$F_\beta$$ Score:**
   $$F_\beta = (1 + \beta^2) \cdot \frac{\text{Precision} \cdot \text{Recall}}{\beta^2 \cdot \text{Precision} + \text{Recall}}$$
   * *Interpretation:* Harmonic mean balancing precision and recall. $$F_1$$ ($$\beta = 1$$) weights both equally; $$\beta > 1$$ prioritizes catching fraud (recall), while $$\beta < 1$$ prioritizes avoiding false declines (precision).
5. **PR-AUC (Area Under the Precision-Recall Curve) vs. ROC-AUC:**
   * **ROC-AUC** plots $$\text{TPR}$$ vs. $$\text{FPR}$$ across thresholds and measures how well the model ranks a random fraud case above a random legitimate case. However, when $$TN$$ is huge, $$\text{FPR}$$ stays small even with many false positives, making ROC-AUC appear overly optimistic.
   * **PR-AUC** plots Precision vs. Recall across thresholds, ignoring $$TN$$ and focusing directly on performance on the minority fraud class—making it much more sensitive to false-positive improvements under heavy class imbalance.
6. **Log-Loss (Binary Cross-Entropy) & Calibration:**
   $$\text{Log-Loss} = -\frac{1}{N}\sum_{i=1}^N \big[y_i \log(\hat{p}_i) + (1 - y_i)\log(1 - \hat{p}_i)\big]$$
   * *Interpretation:* Evaluates whether predicted probabilities $$\hat{p}_i$$ are well-calibrated, which is essential if downstream rules combine probability with transaction dollar amount (expected loss $$= \hat{p}_i \times \text{amount}_i$$).
7. **Dollar-Weighted / Expected Cost Metric:**
   * *Interpretation:* Weighs actual fraud losses prevented against operational review costs and lost lifetime value from wrongly declined good transactions to align model selection directly with business impact.

</details>
