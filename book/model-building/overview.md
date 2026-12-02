---
description: >-
  This page broadly summarizes the steps needed to go from data gathering to
  model building
---

# Overview

1. Gather the data
2. Import and understand the data: do things like the following to understand more about the data at hand
   1. check the shape of data
   2. check the number of unique values in each column, drop the ones which have the same value
   3. if it is a classification problem check for class imbalance
   4. check for column datatypes and fix if necessary
3. Check and fix for missing values: [Read more about this here](data/missing-value.md)
4. Perform feature engineering to build new columns from the existing ones, it can be YoY growth, etc.
5. Run univariate and multivariate analysis to understand more about the features
6. Detect and treat outliers: [Read more about this here](data/outlier.md)
7. Encode categorical variables: [Read more about this here](data/categorical-variable.md)
8. Standardize the data
9. If needed run different sampling techniques to reduce imbalance or run PCA etc.
10. Split the data to train, test and validation: Training data are collections of examples or samples that are used to 'teach' or 'train the machine learning model. In contrast, validation datasets contain different samples to evaluate trained ML models. It is still possible to tune and control the model at this stage. Working on validation data is used to assess the model performance and fine-tune the parameters of the model. This becomes an iterative process wherein the model learns from the training data and is then validated and fine-tuned on the validation set. Finally, a test data set is a separate sample, an unseen data set, to provide an unbiased final evaluation of a model fit.&#x20;

    **Cross-validation** involves one or more splits of the training data set and validation data set. In particular, K-fold cross-validation aims to maximize accuracy in testing by dividing the source data into several bins or groups. All except one of these are for training and validation purposes. The last is for testing.
11. Determine which metric you want to track
12. Run some basic algorithms to understand which models might give the best results, PYCARET is a good option to quickly prototype
13. Select the promising ones and deep dive on those
14. Check if there are any assumptions of the model --> Perform checks on Collinearity etc.
15. [Tune the model ](hyperparameter-optimization.md)--> Use regularization, Cross validation etc. to reduce overfitting
16. Check for feature importance using built in functions or SHAP

## Questions

<details>

<summary>[AIRBNB] Recommending Similar Listings</summary>

Suppose you need to build a model that recommends similar listings to an Airbnb user while they are viewing a particular listing. What modeling approach would you choose, what data would you need, and how would you evaluate the system?

**Answer**

**1. Modeling Approach (Two-Stage Retrieval + Ranking)**

* **Candidate Generation (Similarity / Retrieval):** Combine **content-based representations** (listing attributes, geo-location, text/image embeddings) with **behavioral co-interaction embeddings** (e.g., Skip-gram/Item2Vec trained on sequences of listings viewed or booked within the same user search session, or a Two-Tower neural network). Using Approximate Nearest Neighbors (ANN, such as FAISS or HNSW) over these embeddings quickly retrieves the top $$K$$ similar candidates that are genuinely substitutable in a user's trip.
* **Re-Ranking:** Pass the retrieved candidates through a supervised ranking model (e.g., **LightGBM / LambdaMART** or a neural ranker) trained to predict click-through or booking probability given the anchor listing, candidate listing, and live search context (dates, guests, availability, price difference).

**2. Data Needed**

* **Listing metadata:** Latitude/longitude, neighborhood, property and room type, capacity, bedrooms/bathrooms, nightly price, amenities, host rating/Superhost status, listing photos, and text descriptions.
* **User & session behavior:** Co-viewed, co-clicked, wishlisted, inquired, and booked listings within search sessions (behavioral co-occurrence captures real-world substitutability better than static attributes alone).
* **Real-time context:** Check-in/check-out dates, guest count, search filters, and live calendar availability (so unavailable listings are filtered out).

**3. Evaluation**

* **Offline metrics:** Evaluate on held-out search sessions using ranking metrics such as **Recall@K**, **NDCG@K**, **MRR**, and **Hit Rate@K** (e.g., whether the eventually booked or clicked listing appears in the top $$K$$ recommendations), alongside diversity and price/location coherence checks.
* **Online A/B testing:** Measure click-through rate (CTR) on the recommendations carousel, overall **search-to-booking conversion rate**, time-to-book, and guardrail metrics (ensuring recommendations generate incremental bookings rather than merely cannibalizing search results).

</details>

<details>

<summary>[AIRBNB] Modeling Yearly Revenue of New Listings</summary>

Suppose you want to predict the first-year revenue of newly listed Airbnb properties. What features would you engineer, what data preprocessing steps are required, and which models would you use?

**Answer**

**1. Target Definition & Key Nuances**

First-year revenue can be defined as total booking payout (or $$\text{nights booked} \times \text{nightly rate}$$) over a listing's first 365 days on the platform. This target is typically **right-skewed**, **zero-inflated** (many new listings receive zero bookings), and **right-censored** for listings created fewer than 12 months ago.

**2. Feature Engineering**

* **Listing attributes:** Property/room type, bedrooms, bathrooms, maximum guests, amenities (pool, parking, Wi-Fi, kitchen), initial base price, minimum-stay rules, cancellation policy, and instant-book setting.
* **Location & market supply:** Geographic coordinates, distance to transit/landmarks, neighborhood historical occupancy and average daily rate (ADR), and local competitor density (computed strictly prior to the listing's launch date to avoid leakage).
* **Listing quality signals:** Number of photos, image aesthetics/resolution scores (from a vision model), description length/completeness, and host track record (tenure, response rate, and average rating if the host manages other listings).
* **Seasonality & timing:** Launch month/quarter and local seasonal demand index.

**3. Data Processing Steps**

* **Target & censoring handling:** Restrict training to listings with at least 12 months of maturity (or model monthly/survival-adjusted revenue so recent listings can be included without bias).
* **Cleaning & outliers:** Filter out inactive/spam listings or placeholder prices (e.g., $$\text{\$}9999$$/night), and impute missing attributes along with missingness indicator flags.
* **Encoding & scaling:** Apply target or frequency encoding for high-cardinality location features (e.g., city/neighborhood) inside cross-validation folds to prevent leakage, and consider log-transforming the target ($$\log(1 + y)$$) to stabilize variance.
* **Leakage-free splitting:** Split train/validation/test sets chronologically by launch date (and group by host ID if hosts have multiple listings).

**4. Model Selection & Evaluation**

* **Baseline:** Regularized linear regression (Ridge/Lasso on $$\log(1 + y)$$) or a **Tweedie / Gamma GLM** to handle skewed, non-negative, zero-inflated revenue with interpretable coefficients.
* **Primary model:** **Gradient Boosted Decision Trees (LightGBM / XGBoost / CatBoost)**, which capture non-linear interactions (e.g., price $$\times$$ neighborhood $$\times$$ capacity) and handle mixed feature types well. Optionally use a **two-stage hurdle model**: a classifier predicting $$P(\text{revenue} > 0)$$ paired with a regressor predicting revenue magnitude given $$> 0$$.
* **Evaluation:** Track RMSE and MAE (on both raw dollar and log scales) and inspect error calibration across geographies and price tiers.

</details>

<details>

<summary>[ROBINHOOD] Building a User Churn Prediction Model</summary>

What is user churn, and how would you build a model to predict it? Which features would you include, and how would you assess feature importance?

**Answer**

**1. Defining User Churn**

**User churn** occurs when a user stops using a product or closes their relationship with the platform. For a non-contractual fintech/brokerage app like Robinhood (where there is no fixed monthly subscription), churn must be defined operationally—for example, **zero app opens, trades, or deposits over a 60- or 90-day inactivity window**, or an explicit account closure / outgoing asset transfer (ACATS).

**2. Modeling Pipeline**

* **Observation & prediction windows:** Choose a reference cutoff date $$T$$. Compute all features strictly from behavior before $$T$$ (preventing future data leakage), and assign label $$y = 1$$ if the user becomes inactive throughout $$(T, T + W]$$.
* **Baseline & primary models:** Start with **Logistic Regression** for an interpretable, well-calibrated baseline, then train **Gradient Boosted Trees (XGBoost / LightGBM)** to capture non-linear behavioral interactions. Address class imbalance via class weights or threshold tuning, and evaluate using **ROC-AUC**, **PR-AUC**, and probability calibration.

**3. Key Features**

* **RFM & engagement velocity:** Days since last app open/trade (recency), session and trade counts over trailing 7/30/90 days (frequency), and **trend ratios** (e.g., 30-day activity divided by prior 30-day activity to detect declining engagement).
* **Portfolio & financial signals:** Account value/AUM, net deposits vs. withdrawals, realized/unrealized P&L, and asset diversification.
* **Product adoption & friction:** Usage of specific features (recurring investments, options, crypto, cash management), customer support tickets, failed bank transfers/order errors, and notification opt-outs.
* **User profile:** Account tenure and acquisition channel.

**4. Assessing Feature Importance**

* **Linear models:** Inspect standardized coefficient magnitudes and odds ratios (after checking for multicollinearity via VIF).
* **Tree models:** Use **SHAP values** (for both global feature rankings and per-user churn drivers) and **Permutation Importance** on a held-out validation set (avoiding built-in Gini/split importance, which biases toward high-cardinality continuous features).
* **Ablation tests:** Drop entire feature groups and measure validation AUC/PR-AUC loss to confirm true incremental signal.

</details>



