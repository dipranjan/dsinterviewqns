---
description: "Understand feature scaling for machine learning interviews: standardization vs. min-max normalization, robust scaling, and when scaling matters."
---

# Scaling

**Feature scaling is a method used to standardize the range of independent variables or features of data. In data processing, it is also known as data normalization and is generally performed during the data preprocessing step.**

Since the range of values of raw data varies widely, in some machine learning algorithms, objective functions will not work properly without normalization. For example, the majority of classifiers calculate the distance between two points by the Euclidean distance. If one of the features has a broad range of values, the distance will be governed by this particular feature. Therefore, the range of all features should be normalized so that each feature contributes approximately proportionately to the final distance. Another reason why feature scaling is applied is that gradient descent converges much faster with feature scaling than without it.

## Rescaling (min-max normalization)

Also known as min-max scaling or min-max normalization, is the simplest method and consists in rescaling the range of features to scale the range in $$[0,1]$$ or $$[-1,1]$$. Selecting the target range depends on the nature of the data. The general formula is given as:

$$
x^{\prime} = \frac{x - min(x)}{max(x) - min(x)}
$$

## Mean normalization

This is similar to above with a slight change: $$x^{\prime} = \frac{x - average(x)}{max(x) - min(x)}$$

## Standardization

In machine learning, we can handle various types of data, e.g., audio signals and pixel values for image data, and this data can include multiple dimensions. Feature standardization makes the values of each feature in the data have zero-mean (when subtracting the mean in the numerator) and unit-variance. This method is widely used for normalization in many machine learning algorithms (e.g., support vector machines, logistic regression, and artificial neural networks).

$$
x^{\prime} = \frac{x - \bar x}{\sigma}
$$

## Scaling to Unit length

Another option that is widely used in machine-learning is to scale the components of a feature vector such that the complete vector has length one. This usually means dividing each component by the Euclidean length of the vector:

$$
x^{\prime} = \frac{x}{\Vert x \Vert}
$$

In some applications (e.g. Histogram features) it can be more practical to use the L1 norm (i.e., Manhattan Distance, City-Block Length or Taxicab Geometry) of the feature vector. This is especially important if in the following learning steps the Scalar Metric is used as a distance measure.

## Questions

<details>

<summary>[META] Which ML Algorithms Require Feature Scaling vs. Scale-Invariant Models?</summary>

For which machine learning algorithms is feature scaling critical, and which algorithms are invariant to monotonic rescaling of features? Explain why.

**Answer**

**Algorithms That Require Feature Scaling:**

1. **Distance-Based Models (KNN, K-Means, DBSCAN, Hierarchical Clustering):** Euclidean/Manhattan distance is dominated by whichever feature has the largest numerical scale (e.g., `salary` in dollars vs. `age` in years).
2. **Kernel & Margin Models (SVM with RBF/Linear/Poly kernels):** Both the dot-product / RBF kernel $$\exp(-\gamma \|x_i - x_j\|^2)$$ and margin maximization assume features share comparable scales.
3. **Regularized Linear/Logistic Models (Ridge, Lasso, ElasticNet):** An L1/L2 penalty $$\lambda \sum w_j^2$$ penalizes coefficient magnitudes equally; unscaled features with small numeric units (e.g., kilometers vs. millimeters) get larger weights and are unfairly penalized more!
4. **Gradient-Based Optimization & Neural Networks:** Elongated, ill-conditioned loss contours force gradient descent to oscillate slowly unless features are centered and scaled; similarly, weight initializations and activations expect roughly unit-scale inputs.
5. **PCA / Variance-Based Projections:** PCA maximizes variance; an unscaled feature ranging `0..10,000` will capture ~99.9% of total variance and dominate PC1 even if it is pure noise.

**Scale-Invariant Models (Scaling Not Needed):**

* **Tree-Based Models (Decision Trees, Random Forest, XGBoost, LightGBM, CatBoost):** Splits evaluate rank-order thresholds ($$x_j \le t$$), which are completely invariant to any strictly monotonic scaling of $$x_j$$ (though scaling doesn't hurt).
* **Unregularized OLS / Unregularized Logistic Regression (Exact/Converged):** Rescaling $$x_j$$ simply rescales $$\hat{\beta}_j$$ inversely with identical predictions (though scaling still helps numerical conditioning!).

</details>

<details>

<summary>[GOOGLE] Standardization vs. Min-Max Scaling vs. RobustScaler</summary>

Compare StandardScaler (Z-score), MinMaxScaler, and RobustScaler. When does each break down or excel?

**Answer**

| Scaler | Formula | Output Range | When to Use / Watch Out |
| :--- | :--- | :--- | :--- |
| **StandardScaler** | $$\frac{x - \mu}{\sigma}$$ | Unbounded (mean 0, std 1) | Default for linear/logistic regression, SVM, PCA, neural nets; sensitive to extreme outliers distorting $$\mu, \sigma$$. |
| **MinMaxScaler** | $$\frac{x - x_{\min}}{x_{\max} - x_{\min}}$$ | $$[0, 1]$$ (on train range) | Image pixels (`0..255 -> 0..1`), bounded neural inputs, preserving zeros in sparse data (with `MaxAbsScaler`); **very fragile to outliers** (one extreme point crushes all normal data into `[0, 0.01]`) and test values can fall outside `[0, 1]`. |
| **RobustScaler** | $$\frac{x - \text{median}}{\text{IQR}}$$ | Unbounded (median 0, IQR 1) | Datasets with **heavy tails or outliers** (income, transaction amounts) so extreme points don't compress the bulk of the data. |

**Numerical Example (`[10, 20, 30, 10000]`):**
* `MinMaxScaler` maps `10 -> 0.0`, `20 -> 0.001`, `30 -> 0.002`, `10000 -> 1.0`—squashing all normal observations within `0.002` of each other!
* `RobustScaler` (median `25`, IQR `~2500` or with `[10, 20, 25, 30, 10000]` where median=`25`, IQR=`30-20=10`) scales `10 -> -1.5, 20 -> -0.5, 30 -> +0.5`, keeping the core spread clean and readable.

</details>

<details>

<summary>[STANFORD] Why Feature Scaling Before Splitting Causes Data Leakage</summary>

Why is calling `scaler.fit_transform(X)` on the full dataset before `train_test_split` or cross-validation considered data leakage, and how do you prevent it?

**Answer**

If you compute the mean $$\mu$$, standard deviation $$\sigma$$, or min/max across the **entire** dataset before splitting, information from held-out validation/test observations leaks into the training transformation:

1. Extreme values or distribution shifts in the test set subtly alter the scaling parameters seen during training. *Example:* Suppose `train` incomes sit in `[$40K, $120K]`, while one `test` billionaire has `$500M`. Fitting `MinMaxScaler` on the combined data leaks that `$500M` max into training—squeezing every training income into `[0, 0.0002]` and inflating offline optimism if test distribution bounds were leaked!
2. In time-series or high-stakes benchmarks, this leads to overly optimistic offline CV scores that fail to hold on truly unseen production data.

**Fix:** Always encapsulate scaling inside a `scikit-learn` `Pipeline` (`Pipeline([('scaler', StandardScaler()), ('clf', LogisticRegression())])`) so `fit_transform()` runs **strictly on each training fold** and only `transform()` runs on validation/test folds.

</details>

---

## Related Chapters

* [Regression](../../algorithms/regression.md)
* [Clustering](../../algorithms/clustering.md)
* [Outlier Handling](outlier.md)
