---
description: "Detect and handle outliers in data science interviews: box plots, Z-score, IQR, DBSCAN, Isolation Forest, winsorization, and log transforms."
---

# Outlier

<figure><img src="../../.gitbook/assets/outlier cartoon.png" alt="Outlier: outlier cartoon"><figcaption></figcaption></figure>

Outliers are the extreme values that exhibit significant deviation from the other observations in our data set. By looking at the outlier, it initially seems that this data probably does not belong with the rest of the data set as they look different from the rest.

An outlier may occur due to the variability in the data, or due to experimental error/human error. They may indicate an experimental error or heavy skewness in the data (heavy-tailed distribution).

In the cases when you have a small sample size, outliers can significantly mess up all your results. For statistical analysis of data, outliers can impact the normality test results of our data, invalidate the basic assumptions like constant variances for regression testing etc.

<figure><img src="../../.gitbook/assets/image2 (5).png" alt="Outliers tend to affect mean more than median or mode"><figcaption><p>Outliers tend to affect mean more than median or mode</p></figcaption></figure>

## Detecting Outliers

When starting an outlier detection quest you need to answer 2 important questions about your dataset:

* _Which and how many features am I taking into account to detect outliers? (univariate / multivariate)_
* _Can I assume a distribution(s) of values for my selected features? (parametric / non-parametric)_

Here are some of the techniques for detecting outliers:

* **IQR and Boxplots:** Usually data points which lie 1.5 times of IQR above Q3 and below Q1 are considered outliers

<figure><img src="../../.gitbook/assets/image3 (3).png" alt="Detecting Outliers diagram in Outlier"><figcaption></figcaption></figure>

* **Z-Score or Extreme Value Analysis (parametric):** The z-score or standard score of an observation is a metric that indicates how many standard deviations a data point is from the sample’s mean, assuming a gaussian distribution. This makes z-score a parametric method. Very frequently data points are not to described by a gaussian distribution, this problem can be solved by applying transformations to data ie: scaling it. It is a very effective method if you can describe the values in the feature space with a gaussian distribution. However, it is only convenient to use in a low dimensional feature space, in a small to medium sized dataset.

<figure><img src="../../.gitbook/assets/image4 (3).png" alt="Any data point whose Z-score falls out 3rd standard deviation is usually considered an outlier"><figcaption><p>Any data point whose Z-score falls out 3rd standard deviation is usually considered an outlier</p></figcaption></figure>

* **Dbscan:** Dbscan is a density based clustering algorithm, it is focused on finding neighbors by density (MinPts) on an ‘n-dimensional sphere’ with radius $\epsilon$. A cluster can be defined as the maximal set of ‘density connected points’ in the feature space.Dbscan then defines different classes of points:
  * **Core point:** A is a core point if its neighborhood (defined by $\epsilon$) contains at least the same number or more points than the parameter MinPts.
  * **Border point:** C is a border point that lies in a cluster and its neighborhood does not contain more points than MinPts, but it is still ‘density reachable’ by other points in the cluster.
  * **Outlier:** N is an outlier point that lies in no cluster and it is not ‘density reachable’ nor ‘density connected’ to any other point. Thus this point will have “his own cluster”.

It is an unsupervised model and needs to be re-calibrated each time a new batch of data is analyzed.

<figure><img src="../../.gitbook/assets/image5 (2).png" alt="Detecting Outliers diagram in Outlier"><figcaption></figcaption></figure>

* **Isolation Forests:** Isolation forests are an effective method for detecting outliers or novelties in data. The basic principle is that outliers are few and far from the rest of the observations. To build a tree (training), the algorithm randomly picks a feature from the feature space and a random split value ranging between the maximums and minimums. This is made for all the observations in the training set. To build the forest a tree ensemble is made averaging all the trees in the forest.

Then for prediction, it compares an observation against that splitting value in a “node”, that node will have two node children on which another random comparisons will be made. The number of “splittings” made by the algorithm for an instance is named: “path length”. As expected, outliers will have shorter path lengths than the rest of the observations.

If not correctly optimized, training time can be very long and computationally expensive.

<figure><img src="../../.gitbook/assets/image6.png" alt="Detecting Outliers diagram in Outlier"><figcaption></figcaption></figure>

## Dealing with Outliers

Below are a few common practices to deal with Outliers:

* Drop the outlier records
* Cap your outliers data or even you can try binning them
* Assign a new value: If an outlier seems to be due to a mistake in the data, you try imputing a value. Common imputation methods include using the mean of a variable or utilizing a regression model to predict the missing value
* Try a transformation: A different approach to true outliers could be to try creating a transformation of the data rather than using the data itself. For example, try creating a percentile version of your original field and working with that new field instead.

## Questions

<details>

<summary>[GOOGLE] Detecting Univariate vs. Multivariate Outliers (MAD, IQR, Isolation Forest)</summary>

Why does standard Z-score outlier detection fail on skewed or contaminated data, how does Modified Z-Score (MAD) fix it, and how do you catch multivariate outliers that look normal in every single column individually?

**Answer**

1. **Why Standard Z-Score Fails:** Both the sample mean $$\bar{x}$$ and standard deviation $$s$$ are **non-robust**—a few extreme outliers inflate $$s$$ so heavily that the outliers' own Z-scores fall below 3 (**masking**!). *Toy Example:* In `[10, 11, 12, 11, 10, 100]`, the single `100` pushes the mean to `25.7` and SD to `36.4`, giving `100` a Z-score of only `(100 - 25.7) / 36.4 = 2.04 < 3`—completely hiding it! Meanwhile, median is `11.0`, $$\text{MAD} = 1.0$$, and Modified Z-Score gives `0.6745 * (100 - 11) / 1.0 = 60.0 >> 3.5`!
2. **Modified Z-Score (Robust Univariate Detection):** Uses the **median** and **Median Absolute Deviation (MAD)**:

$$\text{MAD} = \text{median}\big(|x_i - \text{median}(x)|\big), \qquad M_i = \frac{0.6745\,(x_i - \text{median}(x))}{\text{MAD}}$$

Values with $$|M_i| > 3.5$$ are flagged without extreme points corrupting the scale estimate. (Non-parametric **IQR** uses $$[Q_1 - 1.5\cdot\text{IQR},\; Q_3 + 1.5\cdot\text{IQR}]$$.)
3. **Multivariate Outliers (Joint Anomalies):** A person who is `age = 8` and `income = $250,000` is unremarkable in `age` alone and in `income` alone, yet clearly anomalous jointly! Use:
   * **Mahalanobis Distance:** $$D_M(x) = \sqrt{(x - \mu)^T \Sigma^{-1} (x - \mu)}$$ (accounts for feature correlations, assuming elliptical/Gaussian structure).
   * **Isolation Forest / Local Outlier Factor (LOF):** Non-parametric methods that isolate sparse points with short random tree splits or compare local neighborhood density.

</details>

<details>

<summary>[UBER] When to Remove, Winsorize, or Keep Outliers</summary>

You find extreme values in your training dataset. Walk through the decision tree for deciding whether to delete them, winsorize/cap them, transform them, or leave them untouched.

**Answer**

Never drop outliers automatically before diagnosing **why** they exist:

1. **Measurement / Data-Entry Bugs (e.g., negative age, `99999` sentinel):** Fix at the source, set to `NaN` and impute, or drop if truly corrupted.
2. **True Domain Extremes That Hurt Linear/Distance Models (e.g., billionaire income in OLS):**
   * **Winsorize / Cap** (e.g., clip at the 1st and 99th percentiles—computed strictly on the training set) or apply **monotonic compression** (`log1p`, Box-Cox, Yeo-Johnson).
   * Switch to **robust losses** (Huber loss / MAE instead of MSE) or **tree-based models** (invariant to monotonic feature scaling/outliers in $$X$$).
3. **Outliers That Are the Signal (Fraud, Churn Whales, VIPs):** **Keep them!** Removing high-spend VIPs or rare extreme transactions would blind a fraud detector or bias revenue forecasts downward.

</details>

<details>

<summary>[AIRBNB] Handling Heavily Skewed Targets (Prices or Flight Delays) in Regression</summary>

You are predicting flight delay duration or Airbnb nightly prices. A tiny fraction of extreme values (e.g., 12-hour delays or \$15,000/night villas) dominate squared error and wreck your regression model. How do you address this?

**Answer**

1. **Target Transformation (`log1p` or Box-Cox):** Predict $$\tilde{y} = \log(1 + y)$$ instead of raw $$y$$. This compresses right-tail extremes, stabilizes variance (homoscedasticity), and ensures positive predictions when exponentiated back: $$\hat{y} = \exp(\hat{\tilde{y}}) - 1$$. *(Note: Because $$\mathbb{E}[e^Z] \neq e^{\mathbb{E}[Z]}$$, apply Duan's smearing correction or $$\exp(\mu + \sigma^2/2)$$ if you need unbiased conditional means rather than medians!)*
2. **Robust Loss Function:** Replace MSE (which penalizes residuals quadratically, so a 12-hour error dominates 144x more than a 1-hour error) with **Huber Loss**, **MAE (L1)**, or **Quantile Regression** (predicting the median and 90th percentile).
3. **Problem Reframing / Capping:** Model **probability of severe delay** (e.g., `delay > 60 min` binary classifier) separately from expected delay among normal flights, or cap extreme tail targets if the business SLA treats all 6+ hour delays identically.

</details>

---

## Related Chapters

* [Missing Values](missing-value.md)
* [Feature Scaling](scaling.md)
* [Anomaly Detection](../../algorithms/anomaly-detection.md)
