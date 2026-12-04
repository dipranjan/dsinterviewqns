---
description: >-
  In the realm of data analysis, categorical variables play a vital role in
  representing non-numeric data. To utilize these variables effectively it is
  essential to convert them into numerical form.
---

# Categorical Variable

In the realm of data analysis and machine learning, categorical variables play a vital role in representing non-numeric data, such as gender, color, or country of origin. To utilize these variables effectively in statistical models and algorithms, it is essential to convert them into numerical form through a process called encoding.

### Common types of Encoding

1. **One-Hot Encoding:** One-hot encoding is one of the most popular methods for handling categorical variables. In this technique, each category is transformed into a binary vector, with a "1" representing the presence of a category and "0" indicating absence. One-hot encoding is simple, intuitive, and particularly useful for nominal categorical variables (categories without an inherent order).

Pros:

* Preserves distinct categories effectively.
* Suitable for nominal variables.
* Intuitive representation.

Cons:

* Increases dimensionality for high-cardinality variables.
* Requires additional memory and computational resources.

2. **Ordinal Encoding:** Ordinal encoding is used for ordinal categorical variables where the categories have a specific order or rank. In this method, the categories are assigned integer values based on their order. While this approach preserves the ordinal relationship between categories, it assumes a linear relationship, which might not always be appropriate for all datasets.

Pros:

* Preserves ordinal relationship between categories.
* Simple to implement.

Cons:

* Assumes a linear relationship that might not hold in all cases.

3. **Label Encoding:** Label encoding is a straightforward technique where each category is assigned a unique integer label. It is commonly used for binary categorical variables or when working with ordinal variables where a linear relationship can be assumed. However, this method may introduce unintended ordinal relationships when used inappropriately.

Pros:

* Simple and quick to apply.
* Suitable for binary and ordinal variables.

Cons:

* Introduces artificial ordinal relationships.
* Not suitable for nominal variables.

4. **Binary Encoding:** Binary encoding is a compromise between one-hot encoding and label encoding. In this method, each category is represented by a binary code, which reduces dimensionality compared to one-hot encoding while still capturing distinct categories.

Pros:

* Reduces dimensionality compared to one-hot encoding.
* Preserves distinct categories effectively.

Cons:

* May introduce artificial relationships if not used carefully.

5\. **Hash Encoder:** Just like one-hot encoding, the Hash encoder represents categorical features using the new dimensions. Here, the user can fix the number of dimensions after transformation using _**n\_component**_ argument. Here is what I mean – A feature with 5 categories can be represented using N new features similarly, a feature with 100 categories can also be transformed using N new features. Doesn’t this sound amazing?

By default, the Hashing encoder uses **the md5** hashing algorithm but a user can pass any algorithm of his choice. Since Hashing transforms the data in lesser dimensions, it may lead to loss of information. Another issue faced by hashing encoder is the **collision.** Since here, a large number of features are depicted into lesser dimensions, hence multiple values can be represented by the same hash value, this is known as a collision.

Moreover, hashing encoders have been very successful in some Kaggle competitions. It is great to try if the dataset has high cardinality features.

***

Encoding categorical variables is a crucial step in data preprocessing for effective data analysis and machine learning. One-hot encoding, ordinal encoding, label encoding, and binary encoding each have their pros and cons, and the choice of method depends on the nature of the categorical data and the specific requirements of the analysis or model. Data scientists and machine learning practitioners must carefully consider these factors when selecting the appropriate encoding method to ensure accurate and reliable results in their applications.

## Questions

<details>

<summary>[AIRBNB] Encoding High-Cardinality Categorical Variables</summary>

You have a categorical feature like `zip_code` or `merchant_id` with 25,000 distinct values. Why does one-hot encoding fail here, and what encoding strategies work best?

**Answer**

One-hot encoding 25,000 categories explodes feature dimensionality into 25K ultra-sparse columns—causing memory bloat, curse of dimensionality, noisy coefficient estimates on rare categories, and very slow tree split searches.

**Practical Alternatives:**

1. **Frequency / Rare-Bucket Grouping + OHE:** Group categories appearing fewer than $$T$$ times (or outside the top 50) into an `"Other"` bucket before one-hot encoding.
2. **Smoothed Out-of-Fold Target Encoding:** Replace each category $$c$$ with a regularized blend of its training target mean and the global prior mean (ideal for GBDTs and linear models).
3. **Feature Hashing (Hash Trick):** Map categories via a hash function into $$m$$ fixed buckets (e.g., `m = 256` or `1024`), keeping memory bounded at the cost of occasional collisions.
4. **Learned Dense Embeddings:** Map integer IDs through an `nn.Embedding(num_categories, d)` layer (e.g., $$d = 16\text{–}64$$) trained end-to-end in neural networks or Entity Embeddings.
5. **Native Categorical Splitting:** LightGBM and CatBoost handle raw categorical IDs directly (Fisher exact / ordered target statistics) without manual one-hot expansion.

</details>

<details>

<summary>[GOOGLE] One-Hot Encoding Pitfalls: Dummy Variable Trap and Trees</summary>

What is the "dummy variable trap" in linear regression with one-hot encoding, why should you set `drop='first'` for unregularized linear models but not necessarily for regularized models or trees, and why does OHE hurt deep decision trees?

**Answer**

* **The Dummy Variable Trap (Perfect Multicollinearity):** If a categorical feature has $$K$$ mutually exclusive levels encoded into $$K$$ binary columns $$x_1, \dots, x_K$$ and the linear model also includes an intercept (`1`), then:

$$x_1 + x_2 + \dots + x_K = 1$$

  The design matrix $$X$$ is rank-deficient ($$(X^T X)$$ is singular / non-invertible), making OLS coefficients non-unique and blowing up standard errors. *Toy Example:* With `color ∈ {Red, Blue}` plus intercept `1`, predicting `10 + 2*is_Red + 0*is_Blue` gives the **exact same predictions** as `12 + 0*is_Red - 2*is_Blue` (or `1010 - 998*is_Red - 1000*is_Blue`)! Setting `drop='first'` drops one reference level (`Red`) so the intercept holds `Red`'s baseline and the remaining coefficient measures `Blue - Red` uniquely.
* **Why Regularized Linear Models (Ridge/Lasso) Differ:** In Ridge/Lasso, dropping a level makes the penalty **asymmetric** (the omitted reference level pays zero penalty while all other levels are shrunk toward zero!). Keeping all $$K$$ columns with L2/L1 regularization is symmetric and invertible thanks to $$\lambda I$$.
* **Why OHE Can Hurt Decision Trees:** Splitting on a one-hot column isolates only **one** category per split (`is_CA == 1`), producing unbalanced, overly deep trees that dilute feature importance across $$K$$ sparse indicators.

</details>

<details>

<summary>[YANDEX] Target Encoding Data Leakage and Out-of-Fold Smoothing</summary>

Why does naive mean target encoding cause severe overfitting and data leakage, and how do out-of-fold target encoding and empirical-Bayes smoothing fix it?

**Answer**

**The Leakage Problem:** If you replace category `city = "Bozeman"` with the average target $$\bar{y}_{\text{Bozeman}}$$ computed on the same training rows—especially when `"Bozeman"` only appears 1 or 2 times—the encoded value memorizes row $$i$$'s own label $$y_i$$! The tree sees a nearly 100% correlation in training and collapses on unseen test rows.

**Two-Part Solution (Used in `sklearn.preprocessing.TargetEncoder` & CatBoost):**

1. **Out-of-Fold (Cross-Fitted) Encoding:** Partition training data into $$K$$ folds; encode rows in fold $$k$$ using target averages computed **only from the other $$K - 1$$ folds** (or CatBoost's online permutation-ordered prefix).
2. **Empirical-Bayes / Additive Smoothing:** Shrink rare categories toward the global target mean $$\bar{y}_{\text{global}}$$ using smoothing weight $$m$$ (e.g., $$m = 10$$):

$$\hat{\mu}_c = \frac{n_c \cdot \bar{y}_c + m \cdot \bar{y}_{\text{global}}}{n_c + m}$$

* *Example:* If global churn is `0.10`, a category with `n = 1` churn (`1.0`) gets smoothed to $$\frac{1(1.0) + 10(0.10)}{11} \approx 0.18$$ instead of `1.0`, while a category with `n = 1,000` trusts its own sample mean!

</details>
