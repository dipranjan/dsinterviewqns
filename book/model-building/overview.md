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

## The 10-Step End-to-End ML System Design Blueprint

When an interviewer asks an open-ended question like *"How would you design Uber's surge pricing model?"* or *"How would you build a fraud detector?"*, resist the urge to shout `"XGBoost!"` in the first 30 seconds! Instead, walk methodically through these **10 interview-ready stages**:

1. **Clarify the Business Problem & System Constraints:**
   * Nail down the target definition (e.g., what exact inactivity window counts as "churn"?), existing heuristic baselines, legal/ethical boundaries (no protected demographic features in lending!), and business cost of false positives vs. false negatives.
   * Lock down technical constraints: real-time latency SLA (autocomplete needs `< 50 ms`, batch email targeting can wait overnight), throughput, and deployment footprint (cloud GPU vs. on-device). *(Keep questions crisp and relevant—don't interrogate the interviewer like a toddler asking 57 questions!)*
2. **Establish Evaluation Metrics:**
   * Align technical ML metrics with business KPIs. Pick **one primary north-star metric** (or an **Overall Evaluation Criterion (OEC)** / satisficing constraint like *"maximize Precision at Recall $$\ge 0.95$$"*) for clear model ranking, while mentioning secondary guardrail metrics to show nuance.
3. **Understand & Source Your Data:**
   * Beyond internal product logs, think creatively when data is scarce: user onboarding prompts, human annotation/crowdsourcing, third-party datasets, data augmentation, or synthetic simulation (standard in autonomous driving). Always audit freshness, schemas, and collection/selection bias!
4. **Explore Your Data (EDA):**
   * Profile shapes, missingness rates, zero-variance columns, summary quantiles, skewness, target correlations, and class balance. Plot distributions and scatter/correlation views—pictures catch weird logging bugs that summary tables hide.
5. **Clean & Munge Your Data:**
   * Deduplicate broken merges, enforce schema sanity checks, investigate *why* values are missing (MCAR/MAR/NMAR) before choosing imputation + missingness flags, and inspect both **univariate** and **multivariate** outliers (a 4-year-old is normal and a 5-foot person is normal, but a 5-foot 4-year-old is probably a typo!).
6. **Engineer Features:**
   * **Quantitative:** Log/power transforms for skew, binning/discretization, interaction ratios, and scaling (z-score standardization for distance/linear/neural models).
   * **Categorical:** One-hot encoding for low cardinality; hashing or out-of-fold target/frequency encoding for high cardinality.
   * **Text / Unstructured:** Tokenization, stop-word/lemmatization cleaning, TF-IDF/n-grams, or pretrained embeddings.
7. **Select Candidate Models:**
   * Start with a fast, interpretable baseline (Logistic/Linear Regression or simple heuristics), then escalate deliberately considering training/inference latency, compute budget, data volume/dimensionality, feature types (trees love mixed tabular data), and regulatory explainability requirements.
8. **Train, Validate & Tune:**
   * Use leakage-free splits (**chronological** splits for time-varying behavior, grouped splits by user/account ID so entities don't leak across folds), $$k$$-fold CV on smaller datasets, learning curves to diagnose bias vs. variance, and targeted resampling/class-weighting for imbalanced targets.
9. **Deploy (Online vs. Batch) & Monitor Drift:**
   * Choose **online real-time inference** (with low-latency feature stores/caching) vs. **periodic batch scoring** (great for overnight recommendations).
   * Watch out for **training–serving skew** and **data/concept drift** (a fashion model trained in winter cheerfully recommending winter parkas in July!). Add automated logging, drift alerts, and scheduled/triggered retraining.
10. **Iterate via Error Analysis:**
    * Deployment is the starting line, not the finish line! Manually inspect worst validation/production mistakes, bucket errors by root cause (e.g., *"traffic-light detector fails mostly in heavy rain"*), and prioritize high-ROI data or feature upgrades next.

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

<details>

<summary>[PAYPAL] Handling Missing Values in Fraud Transaction Data</summary>

You have a large payment transactions dataset to predict the likelihood of fraud, and many columns contain missing values across lots of rows. How would you diagnose and handle these missing values?

**Answer**

In fraud detection, missing values aren't just an annoying data-cleaning chore—**sometimes an empty field is the biggest clue in the room!** (A fraudster masking their browser might leave `device_id` or `ip_geolocation` blank far more often than a normal shopper.) Walk through the problem systematically:

**1. Clarify & Diagnose Missingness Mechanisms**

First inspect *where* and *why* data is missing:
* Is missingness concentrated in specific columns (e.g., `middle_name` vs. `billing_zip`), specific geographies, or specific payment channels?
* Classify the mechanism:
  * **MCAR (Missing Completely at Random):** Unrelated to both observed features and fraud (e.g., random logging drop).
  * **MAR (Missing at Random):** Depends on observed columns (e.g., legacy mobile app v1.2 didn't log a field).
  * **MNAR / NMAR (Missing Not at Random):** Missingness depends on the unobserved value or the fraud label itself (e.g., fraudsters deliberately blocking device fingerprinting!).

**2. Always Preserve the Missingness Signal & Build a Baseline**

* **Add binary missingness indicator flags** (`is_missing_ip`, `missing_field_count`) *before* imputing! Even if you fill in a value later, the model still sees that the field was absent.
* **Train a fast baseline first:** Check whether missing columns even carry signal. Drop completely useless columns (high missingness + zero lift), or test **Gradient Boosted Trees (XGBoost / LightGBM / CatBoost)**, which natively learn optimal default split directions for `NaN`s without requiring manual imputation!

**3. Imputation Strategies (Strictly Inside Train Splits!)**

If using models that cannot tolerate `NaN`s (Logistic Regression, Neural Nets, SVMs):
* **Simple baseline imputation:** Median/mean for numerical features, `"Missing"` category (better than mode!) for categoricals. *(Caveat: univariate median imputation ignores cross-feature correlations—a luxury electronics purchase shouldn't get imputed with the global 12-dollar median ticket!)*
* **Group-conditional or Model-based imputation:** Impute using group medians (e.g., by merchant category & country), **KNN imputation**, or **IterativeImputer (MICE)** fit strictly on the training set.

**4. Validate & Enrich Externally**

* Use **cross-validation** (measured via PR-AUC and Log-Loss) to verify whether a fancy imputation actually beats simple median + missingness flags—never assume complex imputation helps!
* **Think outside the table:** If merchant category is missing but merchant name or address is present, enrich from internal merchant registries or third-party geo/business APIs (being careful not to introduce serving-time latency bottlenecks!).

</details>

<details>

<summary>[DOORDASH] Is 10,000 Beta Deliveries Enough for a Singapore ETA Model?</summary>

DoorDash is expanding into Singapore and wants to predict delivery Estimated Time of Arrival (ETA) from order placement to doorstep drop-off. You have **10,000 deliveries** from an earlier Singapore beta test. Is that enough training data to build an accurate ETA model?

**Answer**

*"Is 10,000 rows enough?"* is a classic trap—the honest answer is **"It depends on your accuracy bar, feature dimensionality, and what learning curves tell us!"** Structure your answer in four crisp steps:

**1. Clarify What "Accurate Enough" Means for the Business**

* **How is the ETA used?** Dispatch/courier batching algorithms often need tight, unbiased minute-level accuracy, whereas customer-facing display ETAs care deeply about **asymmetric error costs**: arriving 5 minutes *early* delights hungry diners, while arriving 15 minutes *late* triggers angry support tickets (yet wildly padding ETAs upward scares customers into abandoning checkout!).
* **Benchmark against comparable markets:** Check historical MAE/RMSE and cancellation sensitivity in dense, high-rise cities with similar traffic/elevator dynamics (e.g., Hong Kong, Tokyo, or dense Manhattan) to set a concrete target SLA (say, MAE $$\le 4$$ minutes).

**2. Build a Simple Heuristic Baseline on the 10,000 Rows**

* Before training complex models, construct a lean baseline:
  $$\widehat{\text{ETA}} = \text{historical restaurant prep time (by hour)} + \text{maps routing travel time} + \text{pickup/drop-off buffer}$$
* Evaluate chronologically (train on earlier beta weeks, test on the latest week) using **MAE**, **RMSE**, and **tail error (P90/P95 error)**. Notice that 10,000 rows is actually quite healthy for a low-dimensional tabular baseline with ~15–30 strong features!

**3. Diagnose Data Sufficiency Using Sample-Size Learning Curves**

* Train the model on progressively larger slices of the 10,000 deliveries—say 20%, 40%, 60%, 80%, 100%—and plot **Validation Error vs. Training Set Size**:
  * **If the validation curve has already plateaued** between 7,500 and 10,000 rows, collecting 100,000 more rows *with the same features* won't magically fix accuracy—your bottleneck is **missing signal/features** (or high irreducible noise)!
  * **If the validation curve is still dropping steeply at 10,000 rows** (and a wide gap remains between train and validation error), more training data will genuinely help!

**4. What to Do If 10,000 Rows Isn't Enough**

* **Control complexity / prevent overfitting:** Keep feature count compact (avoid 5,000 sparse one-hot restaurant IDs when many restaurants only have 2 beta orders—use hierarchical/smoothed target encoding by cuisine and neighborhood instead), and favor regularized linear/GLM models or shallow GBDTs over data-hungry deep nets.
* **Engineer high-leverage domain features:** Live maps traffic ETA, rain/weather flags, courier supply-to-demand ratio in the zone, merchant order backlog, and high-rise/mall parking flags.
* **Transfer Learning / Multi-City Pretraining:** Pretrain a global ETA model on millions of deliveries from comparable international cities, using the 10,000 Singapore rows to fine-tune city-specific residual offsets and local restaurant prep times.
* **Iterative Launch:** If baseline accuracy beats simple heuristics and clears safety guardrails, ship at launch with continuous weekly retraining—real post-launch traffic will turn 10,000 rows into 100,000+ in no time!

</details>

<details>

<summary>[SALESFORCE] Designing an Enterprise Lead Scoring Model</summary>

How would you design and deploy a **lead scoring algorithm** to predict whether a prospective B2B company will convert into an enterprise customer?

**Answer**

Lead scoring predicts $$P(\text{convert} = 1 \mid \text{lead } i, \text{time } t)$$ so sales and marketing teams stop chasing cold spreadsheets and focus their human hours on high-intent prospects.

**1. Clarify Business Scope & Constraints**

* **Internal tool vs. configurable SaaS feature?** Building for Salesforce's own sales org lets us hand-craft deep CRM/marketing features; building a multi-tenant Einstein Lead Scoring product means pipelines must generalize automatically across diverse customer schemas.
* **Explainability & actionability:** Account Executives won't trust a mysterious `0.78` score unless they see *why* ("VP of Engineering attended demo + 3 pricing-page visits this week").
* **Conversion definition & time horizon:** Define conversion crisply (e.g., closed-won enterprise contract within 90 days of lead creation / MQL qualification) and clarify whether we score *all* inbound leads or only accounts already inside the CRM.

**2. Feature Engineering (With Strict Leakage Guards!)**

Compute all features strictly as of scoring timestamp $$t$$—never let post-conversion contract fields leak backward!

* **Firmographics:** Industry vertical, employee headcount, estimated annual revenue, funding stage, geography, and existing tech stack signals.
* **Marketing Engagement (Recency & Velocity):** Email opens/clicks, webinar attendance, whitepaper downloads, high-intent web visits (pricing/security pages), and 7-day vs. 30-day activity spikes.
* **Sales Touchpoints:** Number of discovery calls, demo completions, email reply latency, and executive/decision-maker seniority involved.
* **Deal Context:** Product line interest, requested license seats, and acquisition channel (inbound demo request converts very differently from a cold tradeshow badge scan!).

**3. Model Selection, Calibration & Explainability**

* **Baseline:** **L1/L2 Logistic Regression**—fast, naturally well-calibrated probabilities, and transparent feature weights.
* **Primary Production Model:** **Gradient Boosted Decision Trees (XGBoost / LightGBM)**—handles missing firmographics cleanly, captures non-linear interactions (e.g., `enterprise headcount × pricing-page visit`), and pairs effortlessly with **TreeSHAP** to surface per-lead reason codes right inside the CRM UI.
* **Evaluation & Calibration:** Split **chronologically** (grouped by parent company account so subsidiaries don't leak). Evaluate **PR-AUC / ROC-AUC**, **Precision@Top-K%** (since sales capacity can only call the top $$K$$ leads/week!), and **Brier Score / reliability curves** if scores feed expected pipeline forecasting (`score × deal_size`).

**4. Deployment, Feedback Loops & Drift Monitoring**

* **Scoring Cadence:** Score in near real time (or hourly mini-batches) so hot inbound demo requests reach reps within minutes.
* **Watch Selection Bias & Concept Drift:** Once reps act on high scores and ignore low scores, future training labels suffer from **selection bias** (low-scored leads never get called, so they look like "0 conversions"!). Preserve a small randomized exploration slice or propensity weighting, and monitor **feature/concept drift** continuously—an enterprise buyer profile from 5 years ago rarely matches today's product mix and market cycle!

</details>



