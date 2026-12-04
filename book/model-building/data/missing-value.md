---
description: "Handle missing data in ML interviews: MCAR, MAR, and MNAR mechanisms, mean/median imputation, KNN imputation, MICE, and tree-based native handling."
---

# Missing Value

[📖Source](https://www.analyticsvidhya.com/blog/2016/01/guide-data-exploration/)

Data can have missing values and it is very common. The reason of such missing data can be any of the following:

* **Data Extraction:** It is possible that there are problems with extraction process. In such cases, we should double-check for correct data with data guardians.
* **Data collection:** These errors occur at time of data collection and are harder to correct. They can be categorized in four types:
  * **Missing completely at random:** This is a case when the probability of missing variable is same for all observations
  * **Missing at random:** This is a case when variable is missing at random and missing ratio varies for different values / level of other input variables. For example: We are collecting data for age and female has higher missing value compare to male.
  * **Missing that depends on unobserved predictors:** This is a case when the missing values are not random and are related to the unobserved input variable. For example: In a medical study, if a particular diagnostic causes discomfort, then there is higher chance of drop out from the study. This missing value is not at random unless we have included “discomfort” as an input variable for all patients.
  * **Missing that depends on the missing value itself:** This is a case when the probability of missing value is directly correlated with missing value itself. For example: People with higher or lower income are likely to provide non-response to their earning.

There are many standard practices of dealing with missing data-

* **Deletion:** It is of two types: _List Wise Deletion_ and _Pair Wise Deletion_. In list wise deletion, we delete observations where any of the variable is missing. Simplicity is one of the major advantage of this method, but this method reduces the power of model because it reduces the sample size. In pair wise deletion, we perform analysis with all cases in which the variables of interest are present. Advantage of this method is, it keeps as many cases available for analysis. One of the disadvantage of this method, it uses different sample size for different variables.

**Deletion methods are used when the nature of missing data is “Missing completely at random” else non random missing values can bias the model output.**

* **Mean/ Mode/ Median Imputation:** Imputation is a method to fill in the missing values with estimated ones. The objective is to employ known relationships that can be identified in the valid values of the data set to assist in estimating the missing values. Mean/Mode/Median imputation is one of the most frequently used methods. It consists of replacing the missing data for a given attribute by the mean or median (quantitative attribute) or mode (qualitative attribute) of all known values of that variable. It can be of two types:-
  * **Generalized Imputation:** In this case, we calculate the mean or median for all non missing values of that variable then replace missing value with mean or median.
  * **Similar case Imputation:** In this case, for example, we calculate average for gender “Male” (29.75) and “Female” (25) individually of non missing values then replace the missing value based on gender. For “Male“, we will replace missing values of manpower with 29.75 and for “Female” with 25.
* **Prediction Model:** Prediction model is one of the sophisticated method for handling missing data. Here, we create a predictive model to estimate values that will substitute the missing data. In this case, we divide our data set into two sets: One set with no missing values for the variable and another one with missing values. First data set become training data set of the model while second data set with missing values is test data set and variable with missing values is treated as target variable. Next, we create a model to predict target variable based on other attributes of the training data set and populate missing values of test data set.We can use regression, ANOVA, Logistic regression and various modeling technique to perform this. There are 2 drawbacks for this approach:
  * The model estimated values are usually more well-behaved than the true values
  * If there are no relationships with attributes in the data set and the attribute with missing values, then the model will not be precise for estimating missing values
*   **KNN Imputation:** In this method of imputation, the missing values of an attribute are imputed using the given number of attributes that are most similar to the attribute whose values are missing. The similarity of two attributes is determined using a distance function.

    **Advantages:**

    * k-nearest neighbour can predict both qualitative & quantitative attributes
    * Creation of predictive model for each attribute with missing data is not required
    * Attributes with multiple missing values can be easily treated
    * Correlation structure of the data is taken into consideration

    **Disadvantage:**

    * KNN algorithm is very time-consuming in analyzing large database. It searches through all the dataset looking for the most similar instances.
    * Choice of k-value is very critical. Higher value of k would include attributes which are significantly different from what we need whereas lower value of k implies missing out of significant attributes.

## Questions

<details>

<summary>[AIRBNB] MCAR, MAR, and MNAR: Choosing an Imputation Strategy</summary>

In a housing dataset, 20% of listings are missing `square_feet`. How do you diagnose whether the missingness is MCAR, MAR, or MNAR, and how does that dictate your handling strategy?

**Answer**

Before imputing, test whether missingness correlates with observed features or the target (e.g., create an indicator `is_sqft_missing` and compare listing price, room type, and city across missing vs. non-missing rows):

1. **MCAR (Missing Completely at Random):** Missingness is unrelated to both observed and unobserved variables (e.g., random sensor drop). Listwise deletion is unbiased (though reduces power), and simple/model imputation works cleanly.
2. **MAR (Missing at Random):** Missingness depends on **observed** variables (e.g., studio apartments or listings in certain cities omit `square_feet` far more often).
   * *Strategy:* Conditional or model-based imputation using those observed covariates (e.g., median by `city + room_type + bedrooms`, or `IterativeImputer` / KNN), **plus a binary missingness indicator flag** `is_sqft_missing`.
3. **MNAR (Missing Not at Random):** Missingness depends on the **unobserved value itself** (e.g., hosts with unusually tiny rooms intentionally hide `square_feet`, or high-income respondents skip salary surveys).
   * *Strategy:* Standard imputation introduces **severe selection bias** because observed rows systematically overrepresent larger/average values. Always add an explicit **missingness indicator feature** (`is_sqft_missing`), model missingness jointly if needed, or use tree models (XGBoost/LightGBM) that learn an optimal default branch direction for `NaN`.

</details>

<details>

<summary>[STRIPE] Why Naive Mean/Median Imputation Distorts Variance and Selection Bias</summary>

Why is blindly filling missing numerical features with the column mean or median often harmful, and how do you avoid data leakage when imputing?

**Answer**

1. **Artificial Variance Shrinkage:** Replacing 20% of missing values with a single constant (the mean) creates a sharp spike at the center, artificially shrinking feature variance and biasing standard errors downward in statistical tests.
2. **Broken Feature Correlations:** Univariate mean/median imputation ignores relationships with other columns (e.g., imputing an average salary of \$80K for a 19-year-old intern breaks the true `age–salary` correlation).
3. **Worsening Selection Bias:** If values are MNAR (say, high-risk borrowers omit income), replacing missing entries with the *observed* mean masks the risk signal unless you retain an `is_missing` indicator column.
4. **Data-Leakage Prevention:** Always compute imputation statistics (mean, median, KNN neighbors, regression weights) **strictly inside each training fold** (using `sklearn.pipeline.Pipeline`), then apply them to validation/test folds—never compute the global mean across the entire dataset first!

</details>

<details>

<summary>[MICROSOFT] Tree Default-Branch Handling vs. KNN / Iterative Imputation (MICE)</summary>

Compare how modern GBDTs (XGBoost/LightGBM) handle missing values natively versus KNN Imputer and MICE (`IterativeImputer`). When would you use each?

**Answer**

* **Native Tree Split Routing (XGBoost / LightGBM / CatBoost):** At each candidate split, the tree evaluates placing all `NaN` rows into the **left** child vs. the **right** child and chooses whichever direction maximizes gain. *Example:* If borrowers who omit `income` default at 25% (vs. 3% overall), XGBoost automatically routes `income = NaN` down the high-risk branch alongside low-income applicants!
  * *Best for:* Tabular prediction with tree ensembles—zero extra preprocessing latency, natively preserves MNAR signal (*"missingness itself is informative"*), and avoids creating artificial values.
* **KNN Imputer:** Finds the $$k$$ nearest complete/partially observed neighbors (using masked Euclidean distance) and averages their values.
  * *Best for:* Small-to-medium datasets feeding distance-sensitive or linear/neural models; scales poorly ($$O(N^2)$$) on large tables and requires feature scaling first.
* **MICE (Multivariate Imputation by Chained Equations / `IterativeImputer`):** Iteratively models each column with missing values as a regression function of all other features in round-robin cycles until convergence.
  * *Best for:* Statistical inference and linear/neural pipelines on MAR tabular data where preserving cross-feature covariance matters.

</details>

---

## Related Chapters

* [Outlier Handling](outlier.md)
* [Feature Scaling](scaling.md)
* [Sampling](sampling.md)
