---
description: Practice end-to-end data science case studies covering marketplace pricing, churn prediction, search ranking, fraud detection, and experiment design.
---

# Case Studies

Data scientists don't ship SQL queries or isolated models in a vacuum—they solve messy, end-to-end business problems alongside Product Managers, Engineers, and Finance partners. That's why top tech firms and quantitative funds save their trickiest round for **open-ended case studies** (or **take-home data challenges**), testing whether you can connect product sense, statistics, machine learning, and engineering judgment into one coherent narrative.

Think of a case interview as a collaborative whiteboard session with a future teammate—not an oral exam where you have to guess a secret textbook answer.

---

## The Open-Ended Case Study Playbook

1. **Clarify before you build (always!):** Jumping straight into XGBoost without knowing the business goal, target granularity, or latency budget is the #1 way strong candidates derail. Spend the first 2–3 minutes aligning on *why* we're solving this and *what success looks like*.
2. **Be conversational and coachable:** When an interviewer says *"What if we only had 3 years of data?"* or *"Have you thought about boosting?"*, they are handing you a lifeline toward what they care about. **Agree, adapt, and build on their hint** rather than defending your first idea stubbornly.
3. **Stay pragmatic (Occam's Razor wins):** Start with a clean, interpretable baseline (linear regression, logistic regression, collaborative filtering, or business heuristic) before layering neural nets or complex embeddings.
4. **Surface trade-offs proactively:** Every choice trades something off—accuracy vs. latency, false positives vs. false negatives, freshness vs. compute cost. Name the alternatives briefly and ask which branch the interviewer wants to unpack.
5. **Timebox yourself:** Don't burn 10 minutes explaining missing-value imputation when system architecture and evaluation are still untouched. Give a crisp overview, then check in: *"Happy to go deeper on feature engineering or jump to online evaluation—which would you prefer?"*

### Take-Home Data Challenge Best Practices
* **Tell a crisp story backed by real numbers:** Hiring managers consistently grade take-homes on **clarity of recommendation**, not just model leaderboard score. Lead with an **executive summary** (question $$\rightarrow$$ headline finding $$\rightarrow$$ recommended action and estimated dollar/metric impact).
* **Keep visuals self-explanatory:** Every chart needs a clear title stating the *takeaway* (not just *"Histogram of Revenue"*), labeled axes, and clean formatting.
* **Show engineering hygiene:** Structure notebooks/scripts cleanly, prevent data leakage in splits, state assumptions and data-quality caveats honestly, and close with concrete next steps.

---

## Case Study Questions

> **Note:** Real case interviews unfold interactively round by round. Try pausing after each **Interviewer** prompt below to sketch your own response before reading the breakdown!

<details>

<summary>[CITADEL] Estimating Retail Store Revenue from Mobile Foot Traffic</summary>

**Prompt:** Suppose you want to estimate physical store sales for a publicly traded U.S. retail chain using third-party store foot-traffic data derived from an anonymized GPS panel of 10 million mobile phones. Walk through how you would model revenue and handle real-world data traps.

**Answer**

**Round 1 — Clarifying Business Context & Data Schema**

* **Interviewer Context:** The investment team wants quarterly physical-store revenue estimates ahead of earnings releases to inform long/short equity positions (e-commerce sales are already modeled separately). The third-party dataset provides daily raw (unnormalized) detected store visits per `store_id` and `date`.
* **Candidate Plan:** Roll daily store-level traffic up to the **chain-level quarterly granularity** matching SEC filings, normalize visits to adjust for panel size shifts, and model quarterly revenue as a function of normalized foot traffic.

**Round 2 — Avoiding Overfitting with Only 12 Quarters of History**

* **Interviewer Follow-Up:** *The GPS panel only goes back 3 years—just 12 quarterly data points for this retailer. How do you avoid overfitting?*
* **Solution:**
  * **Keep model complexity low:** Use simple linear regression (or Ridge/Lasso if adding seasonal/macro controls) rather than high-variance non-parametric models—and communicate **95% prediction intervals** so portfolio managers price in forecast uncertainty.
  * **Pool across comparable retailers:** Instead of fitting on 12 rows for Target alone, build a **pooled panel regression** (with retailer fixed effects or store-count scaling) incorporating comparable big-box chains like Walmart and Costco. Sharing slope information across peers dramatically stabilizes parameter estimates.

**Round 3 — Recovering "True" Store Visits from a Changing Panel**

* **Interviewer Follow-Up:** *The panel size changes over time. How do you estimate true store visits?*
* **Solution:**
  * Naive national scaling divides store panel visits by total panel size and multiplies by U.S. population:

$$\hat{V}_{\text{store}} = \frac{V_{\text{panel, store}}}{N_{\text{panel, US}}} \times N_{\text{pop, US}}$$

  * **Even better — localized census-level normalization:** Smartphone panel penetration varies dramatically across cities and rural counties. Estimate each device's home **Census Block Group (CBG) or ZIP code** (where it rests stationary overnight), compute local panel coverage, and weight visits by true local census population:

$$\hat{V}_{\text{store}} = \sum_{g} \frac{V_{\text{panel, } g \rightarrow \text{store}}}{N_{\text{panel, } g}} \times N_{\text{pop, } g}$$

**Round 4 — Diagnosing & Auditing Sampling Bias**

* **Interviewer Follow-Up:** *What sampling biases exist in mobile GPS panels, and how would you audit them?*
* **Solution:**
  * **Sources of bias:** Smartphone ownership skews away from very low-income or elderly populations; only certain apps carry location SDKs; and OS privacy prompts cause non-random location opt-out differences across iOS/Android.
  * **Audit method:** Infer device home CBGs via nighttime dwell patterns and compare panel geographic density, median neighborhood income, age, and demographic distributions against **U.S. Census** ground truth. Large deviations signal where post-stratification reweighting is mandatory.

**Round 5 — Debugging Regression Failures**

* **Interviewer Follow-Up:** *(a) Your linear regression throws an error saying infinitely many coefficient solutions exist. (b) On different data subsets, a feature's $$\beta$$ coefficient swings wildly. What's happening?*
* **Solution:**
  * **(a) Non-unique solution (rank deficiency):** Either features exceed observations ($$p > n$$—huge risk with 12 quarters!) or features exhibit **perfect multicollinearity** (e.g., including both store visits and a linear combination of regional visits). Fix via feature pruning, VIF checks, PCA, or $$L_2$$ (Ridge) regularization.
  * **(b) Unstable $$\beta$$ across subsets (heterogeneity):** Underlying regimes differ sharply across store formats or time periods (e.g., urban flagship stores vs. rural supercenters, or holiday vs. off-peak quarters). Cluster stores into homogeneous segments with separate models, include interaction terms, or use regularized/tree-based models if sample size permits.

**Round 6 — Third-Party Alternative Data Risks & Complements**

* **Interviewer Follow-Up:** *What are the structural risks of relying on third-party mobile location data, and what complementary data would you look for?*
* **Solution:**
  * **Vendor & measurement risks:** Upstream apps join or leave the SDK network silently, changing panel composition; vendors tweak **geofencing / visit-attribution algorithms**, breaking historical backtests; and **a store visit $$\neq$$ a purchase** (average basket size and conversion rate can shift with inflation or promos).
  * **Complements:** Triangulate foot traffic against **credit/debit card transaction panels, consumer receipt panels, or point-of-sale data**—checking cross-source correlation after normalizing both streams.

</details>

<details>

<summary>[AMAZON] Designing the Prime Video Show Recommender</summary>

**Prompt:** Design a recommendation system suggesting what shows and movies a user should watch on Amazon Prime Video. What data, algorithms, evaluation checks, and production considerations would you cover?

**Answer**

**Round 1 — Core Approach & Data Representation**

* **Approach:** Anchor the retrieval/scoring foundation in **Collaborative Filtering (CF)**—surfacing titles enjoyed by viewers with similar taste—augmented with content metadata.
* **Preference Matrix:** Construct an $$m \times n$$ matrix $$R$$ where rows represent $$m$$ Prime Video accounts and columns represent $$n$$ titles. Entries hold explicit ratings (e.g., 1–5 stars) or, far more abundantly in streaming, **implicit feedback** (qualified plays, completion percentage, rewatch count). Most cells are missing (sparse).

**Round 2 — Measuring User Similarity & Ranking Candidates**

* **Interviewer Follow-Up:** *How do you compute similarity between two users and turn that into ranked recommendations?*
* **Solution:**
  * **Normalize first:** Some viewers rate everything 5 stars while harsh critics cap at 3. Mean-center each user's ratings ($$r_{u,i} - \bar{r}_u$$) before computing **cosine similarity** (or Pearson correlation) across co-watched titles.
  * **Score & rank:** For an unseen title $$j$$, predict user $$u$$'s preference as a similarity-weighted average of ratings from user $$u$$'s $$K$$ nearest neighbors (or use **matrix factorization / Alternating Least Squares** to scale to tens of millions of accounts):

$$\hat{r}_{u,j} = \bar{r}_u + \frac{\sum_{v \in \mathcal{N}_K(u)} \text{sim}(u, v)\,(r_{v,j} - \bar{r}_v)}{\sum_{v \in \mathcal{N}_K(u)} |\text{sim}(u, v)|}$$

**Round 3 — Solving User & Item Cold Start**

* **Interviewer Follow-Up:** *How do you handle brand-new shows with zero watch history and brand-new users with empty histories?*
* **Solution:**
  * **New shows (item cold start):** Feature them in a dedicated *"New on Prime"* editorial/merchandising rail to gather initial interaction data, and compute **content-based similarity** using show metadata (genre, cast, director, language, plot embeddings) to match them with fans of similar titles.
  * **New users (user cold start):** Leverage onboarding taste pickers, account-level context (region, language), and strong **trending/popular baselines** segmented by market until early plays populate their taste vector.

**Round 4 — Going Beyond Collaborative Filtering**

* **Interviewer Follow-Up:** *What complementary modeling techniques would you add?*
* **Solution:** Combine collaborative signals with **content-based filtering** and a **two-stage neural / GBDT ranker** that blends user embeddings, title metadata, sequential watch context (what they just binged tonight), and device type (TV vs. mobile commute).

**Round 5 — Interpreting a $$p = 0.04$$ A/B Test & Guardrails**

* **Interviewer Follow-Up:** *You test the new model using total watch time as the primary metric and get an increase with $$p = 0.04$$. Do you ship immediately? What counter-metrics do you inspect?*
* **Solution:**
  * **Don't blindly ship on $$p = 0.04$$ alone:** Verify the test ran **at least 2 full weeks** (covering weekend binge patterns and letting novelty settle), confirm **no Sample Ratio Mismatch (SRM)**, and check **practical significance**—is the lift worth the compute and engineering maintenance?
  * **Ranking & satisfaction counter-metrics:**
    * **Precision@K & Recall@K:** Are viewers actually clicking/finishing what we recommend, and how much of their total viewing came from recommendations?
    * **Recommended vs. self-selected quality:** Compare average ratings and **early drop-off rate** (<5-minute abandonments) on recommended plays vs. organic searches—ensuring the model isn't baiting users into flashy thumbnails they hate!

**Round 6 — Production & Product Strategy Considerations**

* **Interviewer Follow-Up:** *What deployment and business-policy questions come up before launch?*
* **Solution:** Training compute cost and **retraining cadence** (as catalog and tastes evolve), refresh triggers when a user scrolls past stale recommendations without clicking, editorial curation vs. personalization balance, and transparent business rules on whether/how to promote **Amazon Originals** without hurting viewer trust.

</details>

<details>

<summary>[WALMART] In-Store Physical Product Pricing Algorithm</summary>

**Prompt:** Design an algorithm to price physical products across Walmart's brick-and-mortar stores. Walk through scale, update cadence, demand modeling, richer ML features, and safe experimentation.

**Answer**

**Round 1 — Scoping Scale & Pricing Cadence ("Atoms, Not Bits")**

* **Back-of-the-envelope scale:** ~5,000 North American stores $$\times$$ ~100,000 SKUs per store $$\approx$$ **500 million store-item prices**.
* **Update frequency trade-offs:** Unlike Amazon online, updating 500M physical prices daily isn't free:
  * *Why update more often:* Respond to perishability/expiration dates in grocery, seasonal clearance (e.g., holiday decor on Dec 26), and local demand shifts.
  * *Why NOT daily:* Heavy compute cost, real **physical store-labor & tag-printing costs** to swap shelf labels, and **brand erosion**—Walmart's **"Every Day Low Price" (EDLP)** promise makes shoppers wait out volatile price swings if tags bounce constantly.
  * *Pragmatic cadence:* Hold stable everyday prices and reserve algorithmic updates for **periodic regional resets and structured markdown stages** (initial price $$\rightarrow$$ clearance markdown tiers).

**Round 2 — Baseline Profit-Maximization via Price Elasticity**

* **Interviewer Follow-Up:** *Assume the goal is maximizing item profit. How do you construct a simple supply-and-demand pricing curve?*
* **Solution:**
  * Profit is $$\Pi(p) = (p - c) \cdot Q(p)$$, where $$c$$ is unit procurement cost and $$Q(p)$$ is quantity demanded at price $$p$$.
  * Fit a historical regression per item/category predicting units sold $$Q$$ from selling price $$p$$ (controlling for seasonality/store traffic). The slope $$\beta_p = \frac{\partial Q}{\partial p}$$ measures **price sensitivity**:
    * **Large negative $$\beta_p$$ (elastic):** Easily substitutable goods (e.g., specific beer brands, snacks) where small hikes crush volume.
    * **Small negative $$\beta_p$$ (inelastic):** Staples and necessities (medicine, toilet paper) where volume barely moves. *(Rare luxury goods can occasionally show positive status effects, though uncommon at Walmart.)*
  * **Validation check:** Verify estimated elasticities align sensibly across sibling SKUs (e.g., competing shampoo brands or paper goods should share similar elasticity ranges).

**Round 3 — Limitations of Simple Per-Item Linear Demand**

* **Interviewer Follow-Up:** *Where does per-item linear regression break down?*
* **Solution:** It ignores **cross-price cannibalization and halo effects** (discounting one soda brand steals volume from another or lifts chips), treats all price drops identically regardless of promotion channel (circular ad vs. shelf rollback vs. coupon), and breaks under non-linear thresholds (\$9.97 vs. \$10.02) and shifting local seasons.

**Round 4 — Features for a Richer ML Pricing System**

* **Interviewer Follow-Up:** *What additional data would power a modern gradient-boosted or ML pricing model?*
* **Solution:**
  * **Product & merchandising:** Unit procurement cost, pack size (40 oz vs. 120 oz), brand tier (Great Value vs. national), and eye-level vs. bottom-shelf placement.
  * **Competitive landscape:** Real-time local & e-commerce competitor prices (Target, Amazon, regional grocers).
  * **Inventory & supply chain:** Current on-hand stock, incoming replenishment schedule, and days-to-spoilage/end-of-season.
  * **Historical sell-through velocity:** Past sales rates at this store and demographically similar nearby stores.

**Round 5 — Designing a Safe Brick-and-Mortar A/B Test**

* **Interviewer Follow-Up:** *How do you A/B test the new pricing algorithm in physical stores?*
* **Solution:**
  * **Category- or store-matched design:** If splitting by category within stores, pick **comparable elasticity/revenue categories with zero basket interaction** (e.g., pricing *toilet paper* with the new algorithm vs. *toothpaste* on status quo—never *video game consoles* vs. *video games*, where pricing one distorts the other!). Even cleaner: **matched-store cluster randomization** pairing comparable markets to avoid cross-category distortion.
  * **Duration & metrics:** Run across **multiple inventory-turnover cycles (several months)** and track **gross profit, revenue, sell-through rate, waste/markdown loss**, and customer price-perception surveys as guardrails.

</details>

<details>

<summary>[ACCENTURE] Social Listening, Sentiment & Topic Analytics for a Hotel Chain</summary>

**Prompt:** Help a major hotel chain analyze public brand chatter across Facebook, Twitter/X, and Reddit. Why does this add value beyond star-rating sites, and how would you build the NLP sentiment and topic-routing pipeline?

**Answer**

**Round 1 — Business Value Beyond Explicit Review Sites**

* **Interviewer Context:** Cleaned public posts/comments from major social platforms are already stored in a database.
* **Why social listening matters:** Star-rated sites like TripAdvisor and Google Reviews miss unprompted real-time conversations—and in the social era, a single viral Reddit thread or tweet can swing brand perception overnight. Tracking organic social chatter gives an early-warning **brand-health pulse**, uncovers recurring guest pain points to lift **Net Promoter Score (NPS)**, and captures feedback from guests who never fill out post-stay surveys.

**Round 2 — Turning Insights into Property-Level Action**

* **Interviewer Follow-Up:** *How does the hotel chain actually act on sentiment outputs?*
* **Solution:**
  * **Proactive service recovery:** Flag high-reach or severe negative posts in near real time so customer care can apologize, investigate, or issue credits before complaints snowball.
  * **Property-level alerts & root-cause fixes:** Aggregate sentiment trends by hotel location and issue type so regional managers catch creeping problems (e.g., recurring AC outages or slow weekend check-ins) immediately.

**Round 3 — Building the Sentiment Classification Pipeline**

* **Interviewer Follow-Up:** *Walk through text preprocessing, feature representation, modeling, and evaluation.*
* **Solution:**
  * **Preprocessing:** Fix text encodings, strip HTML/URLs/handles, normalize case/punctuation carefully (keep `"!"` or negation words like `"not"`—blindly removing stopwords can flip `"not clean"` into `"clean"`!), and apply lemmatization if using classical models.
  * **Vectorization & models:**
    * *Classical baseline:* **Bag-of-Words, $$n$$-grams (bigrams catch *"not good"*), or TF-IDF** fed into **Logistic Regression, Linear SVM, or Random Forest**.
    * *Modern transfer learning:* Fine-tune pretrained transformer models (e.g., **RoBERTa / DeBERTa** via Hugging Face) or zero/few-shot LLM classifiers, which handle sarcasm and context far better than Bag-of-Words.
  * **Evaluation:** Inspect the **confusion matrix, Precision, Recall, and F1**—prioritizing **negative-class recall** so urgent guest complaints aren't silently missed.

**Round 4 — Topic Categorization for Departmental Routing**

* **Interviewer Follow-Up:** *Why group posts by topic, and how would you implement it?*
* **Solution:**
  * **Operational routing:** Automatically tagging posts as *Check-In / Front Desk*, *Room Cleanliness*, *Wi-Fi / Tech*, or *Dining / Room Service* routes issues straight to Housekeeping, IT, or Kitchen leadership instead of dumping thousands of posts in one generic inbox.
  * **Techniques:** Run **Latent Dirichlet Allocation (LDA)** (modeling documents as mixtures of topics and topics as distributions over words), **embedding-based clustering** (sentence-transformer vectors + $$K$$-Means/HDBSCAN), or multi-label supervised classification using a small human-labeled seed set.

</details>

<details>

<summary>[FACEBOOK] Designing "People You May Know" (PYMK)</summary>

**Prompt:** Design Facebook's friend recommendation feature, "People You May Know" (PYMK). Walk through candidate generation, ranking features, modeling, new-user cold start, and product growth ideas.

**Answer**

**Round 1 — Clarifying the Goal & Candidate Sources**

* **Goal:** Maximize **meaningful accepted connections** (friends who actually interact and stick around—not hollow friend-count padding).
* **Two primary candidate pipelines:**
  1. **Contact-book matching:** Prompting users (especially at signup) to upload phone/email contacts and suggesting bidirectional matches.
  2. **Social-graph traversal:** Generating **2nd-degree (friends-of-friends)** and selective **3rd-degree** candidates from the existing friendship graph.

**Round 2 — Signals & Features for Predicting Friendship Likelihood**

* **Interviewer Follow-Up:** *What features predict whether User $$X$$ and Candidate $$Y$$ are likely to become friends?*
* **Solution:**
  * **Graph & mutual-tie features:** Count of mutual friends, **Adamic-Adar / Jaccard similarity** (weighting rare mutual friends higher than mutual mega-connectors), and triadic closure recency.
  * **Profile overlap:** Shared hometown, current city, high school/college, graduation year, employer, and age proximity.
  * **In-app behavioral overlap:** Attending the same Events/Groups, commenting on the same posts, being tagged in photos together, or mutual profile visits.
  * **Ecosystem & permitted context:** Messaging on Messenger/WhatsApp, Instagram mutuals, or coarse location co-occurrence (where consented).

**Round 3 — Ranking Models (Supervised & Unsupervised)**

* **Interviewer Follow-Up:** *Which algorithms would you use to rank candidates?*
* **Solution:**
  * **Supervised binary/multi-stage ranker:** Train Logistic Regression, **GBDTs (XGBoost/LightGBM)**, or neural rankers predicting $$P(\text{send request}) \times P(\text{accept} \mid \text{request})$$ (and even downstream 30-day interaction probability) using positive accepted pairs and negative ignored/dismissed impressions.
  * **Unsupervised / graph embeddings:** Use **Node2Vec, graph embeddings, or PCA/clustering** over adjacency structures to surface structurally close non-friends as high-recall retrieval candidates.

**Round 4 — The New-User Cold Start & Why It's Existential**

* **Interviewer Follow-Up:** *What breaks for new users who skip contact uploads, and why does Facebook obsess over new-user friending?*
* **Solution:**
  * **The cold-start problem:** Without uploaded contacts or existing friends, graph features are empty—making PYMK blind.
  * **Why it's existential:** Unlike YouTube or Reddit (where strangers provide endless watchable content on minute one), **Facebook's News Feed is empty until you add friends**. If new users don't hit a critical friend threshold early (e.g., *X friends in Y days*), they churn permanently—weakening Facebook's core social-graph moat.

**Round 5 — Product Brainstorm to Accelerate New-User Friending**

* **Interviewer Follow-Up:** *Brainstorm PYMK and non-PYMK product ideas to help new users build connections faster.*
* **Solution:**
  * **Boost new users in existing users' PYMK:** Flip the direction—surface the new user (matched via school/city/employer) inside *tenured* users' PYMK feeds so the newcomer receives warm **inbound friend requests**.
  * **Friend chaining:** Immediately after a user accepts a request, pop up PYMK suggestions of mutual friends right in that momentum window.
  * **Train on implicit negative feedback:** Use *"Remove / Hide suggestion"* clicks as sharp negative training labels to clean up noisy recommendations fast.
  * **Onboarding pacing & gamification:** Allocate more Feed PYMK units during Weeks 1–2 until the user reaches their activation friend count, paired with a profile-completion progress bar (adding a photo and hometown dramatically increases outbound request acceptance!).

</details>

<details>

<summary>[STRIPE] Small Business Loan Approval & Risk Modeling</summary>

**Prompt:** You are building a small-business loan approval model at Stripe (Stripe Capital). How do you evaluate the model, price asymmetric error costs, engineer features, handle selection bias, and interpret a borderline A/B test?

**Answer**

**Round 1 — Framing & Evaluation Metrics Under Class Imbalance**

* **Scope:** Businesses apply for a fixed requested loan amount $$L$$; simplify outcomes to binary **paid back in full** ($$y = 0$$) vs. **default** ($$y = 1$$).
* **Why accuracy fails:** Most small-business loans don't default (say, 3%–5% default rate). A useless model predicting *"approve everyone"* gets 95%+ accuracy while hemorrhaging capital.
* **Right evaluation metrics:** Output calibrated default probabilities $$\hat{p} = P(\text{default} \mid x)$$ and evaluate across thresholds using **Precision, Recall, Precision-Recall AUC (PR-AUC)**, and probability **calibration** (e.g., Brier score / reliability curves).

**Round 2 — Asymmetric Cost Weighting (10:1 Loss Ratio)**

* **Interviewer Follow-Up:** *Should False Positives and False Negatives be weighted equally?*
* **Solution:** Absolutely not! Define **positive = predicted default (reject)** and **negative = predicted safe (approve)**:
  * **False Negative (approve a future defaulter):** Stripe loses the entire principal $$L$$ (ignoring partial collections recovery for simplicity).
  * **False Positive (reject a creditworthy business):** Stripe only misses out on net interest/fee profit—say, $$10\%$$ of principal ($$0.10 L$$).
  * **10:1 Cost Asymmetry:** A False Negative is **$$10\times$$ costlier** than a False Positive! Choose the approval cutoff $$p^*$$ by minimizing expected dollar loss rather than defaulting to $$0.50$$:

$$\text{Approve iff } \hat{p} \cdot L < (1 - \hat{p}) \cdot r \cdot L \iff \hat{p} < \frac{r}{1 + r}$$

For $$r = 0.10$$, the break-even default threshold is $$\hat{p} < \frac{0.10}{1.10} \approx 9.1\%$$!

**Round 3 — Handling Borderline & High-Risk Edge Cases**

* **Interviewer Follow-Up:** *How do you manage high-uncertainty or sensitive loans?*
* **Solution:** Build a **tiered decisioning pipeline**: auto-approve clear low-risk loans, auto-reject clear high-risk applications, and route **borderline probabilities near $$p^*$$**, abnormally large loan requests, or compliance/regulatory edge cases to **human underwriters**—explicitly factoring underwriter review cost into total ROI.

**Round 4 — Features, Reject Inference & Anomaly Detection**

* **Interviewer Follow-Up:** *What features would you include, and how do you improve the model over time?*
* **Solution:**
  * **Features:**
    * *Business / Applicant health:* Stripe payment-processing volume, GMV growth & volatility, refund/chargeback rates, bank balance & cashflow trends, credit score, and liens/judgments (strictly compliant with fair-lending laws—never use prohibited protected attributes!).
    * *Application signals:* Requested loan amount relative to trailing revenue, stated purpose, collateral, and application completeness/consistency (plus fraud signals like IP/device anomalies).
  * **Reject inference (fixing selection bias):** If you train only on previously *approved* loans, your model never observes what *rejected* applicants would have done. Use **reject inference** (leveraging credit-bureau outcomes, parceling/weighting, or controlled small-scale exploration) to debias the training distribution.
  * **Anomaly detection:** Pair supervised default models with anomaly detection to catch novel fraud rings or macro shocks quickly—while tuning thresholds carefully to avoid false-alarm overload in high dimensions.

**Round 5 — Testing & Interpreting a $$p = 0.06$$ A/B Result**

* **Interviewer Follow-Up:** *(a) How do you validate a new loan model against baseline? (b) An A/B test increases loan revenue with $$p = 0.06$$. What do you do?*
* **Solution:**
  * **(a) Evaluation challenge:** Loan defaults take months to materialize, making quick A/B readouts tough. Combine **offline backtesting & paired model comparisons** on historical vintages, **shadow scoring**, and **short-term leading risk proxies** (first-30-day payment velocity / early delinquency) before waiting for full maturity.
  * **(b) Handling $$p = 0.06$$:** Do **not** treat $$0.05$$ as a magical cliff! Inspect the **effect size, 95% confidence interval, and risk/default counter-metrics**. If net risk-adjusted margin looks promising and the test is simply underpowered due to slow loan volume, **extend the experiment duration** to gather more data and watch whether the estimate stabilizes or regresses.

</details>

<details>

<summary>[INSTAGRAM] Ranking & Serving Recommendations for Instagram Explore</summary>

**Prompt:** Design the recommendation system powering Instagram Explore (personalized photos, Reels, and posts from accounts a user does *not* yet follow). Cover architecture, embeddings, multi-task ranking, online serving, drift monitoring, and A/B anomalies.

**Answer**

**Round 1 — Clarifying Surface, Real-Time SLAs & Scale**

* **Surface:** Unlike the home Feed (followed accounts), Explore surfaces fresh discovery content from across ~1B+ Monthly Active Users and billions of media items.
* **Latency:** Recommendations must refresh in real time (on the order of 1M+ concurrent refreshes/minute), meaning end-to-end retrieval + ranking must execute within **tens to a couple hundred milliseconds**.

**Round 2 — Two-Stage Account-First Retrieval**

* **High-level insight:** Ranking billions of newly uploaded posts every second from scratch is intractable, and individual posts have short lifespans. Instead, build a **two-stage funnel**:
  1. **Account-level Candidate Retrieval:** Identify **accounts** topically similar to accounts the user already likes/saves/engages with, then pull recent high-quality media from those candidate accounts—shrinking billions of items down to a few hundred/thousand candidates in milliseconds.
  2. **Pointwise Media Ranking:** Score and rank those candidate posts in real time for the specific user.

**Round 3 — Embeddings & Nearest-Neighbor Retrieval (`ig2vec`)**

* **Interviewer Follow-Up:** *What representations power candidate retrieval?*
* **Solution:**
  * **Session sequence embeddings (`ig2vec`):** Treat accounts a user interacts with (likes, saves, shares, profile visits) within a session like words in a sentence and train **Word2Vec / Skip-gram** (or Two-Tower neural embeddings). Accounts co-engaged in similar contexts land close together in embedding space.
  * *(Alternative)* **Matrix factorization** over user-account interaction matrices.
  * **Fast retrieval:** Measure similarity via **cosine similarity or dot product** and serve **top-$$K$$ Approximate Nearest Neighbors (ANN)** via FAISS/HNSW.

**Round 4 — Multi-Task Neural Ranking**

* **Interviewer Follow-Up:** *How should the final ranking stage score candidate posts?*
* **Solution:**
  * Train a **multi-task neural network** (e.g., DLRM / MMoE-style ranker) predicting probabilities of multiple distinct actions rather than a single binary click: $$P(\text{like})$$, $$P(\text{comment})$$, $$P(\text{share})$$, $$P(\text{save})$$, $$P(\text{hide})$$, and $$P(\text{report})$$.
  * Combine them into a calibrated **expected utility score**:

$$S(u, m) = \sum_{a \in \text{positive}} w_a \hat{p}_a(u, m) - \sum_{b \in \text{negative}} w_b \hat{p}_b(u, m)$$

  * **Why this rocks:** Weights $$w_a, w_b$$ are grounded via historical retention regression and allow product teams to tune ecosystem goals (e.g., emphasizing saves/shares over passive taps) without retraining the entire network.

**Round 5 — Online Serving, Feature Stores & Rollout Strategy**

* **Interviewer Follow-Up:** *Batch or online inference? And how do you roll it out safely?*
* **Solution:**
  * **Online inference is mandatory** so recommendations adapt immediately to what the user liked 10 seconds ago. Precompute heavy user/account embeddings offline, but store fresh real-time features in **low-latency key-value stores (e.g., Cassandra / Redis / feature store)** rather than querying batch HDFS at request time.
  * **Rollout comparison:**
    1. *Big-bang single deployment:* Fast, but dangerous if bugs or latency spikes hit 100% of users.
    2. *Controlled / canary ramp:* Safer blast radius, harder to isolate causal metrics without randomization.
    3. *Shadow ("silent") deployment:* Great for validating latency/crash stability in production without touching UX, though it gives zero user behavioral signal.
    4. **Online A/B flighting (Best Choice):** After shadow latency checks pass, run randomized A/B flights to measure true engagement and guardrail impact cleanly.

**Round 6 — Monitoring Model Drift & The "Too-Good Model" Paradox**

* **Interviewer Follow-Up:** *(a) How do you detect model staleness? (b) Your offline ranking AUC jumps, yet online A/B engagement stays flat or dips—why?*
* **Solution:**
  * **(a) Drift monitoring:** Track online engagement/calibration over time and compute **KL divergence** (or PSI) between live input feature distributions $$Q$$ and training baselines $$P$$:

$$D_{\text{KL}}(P \parallel Q) = \sum_x P(x)\,\log\frac{P(x)}{Q(x)}$$

Significant drift triggers **scheduled or automated retraining** (in practice, high-velocity consumer feeds combine frequent scheduled retraining with drift alerts).
  * **(b) Why better offline ranking can fail online:**
    1. **Saturation / diminishing returns:** Relevance is already "good enough"—nudging NDCG slightly higher doesn't change session length.
    2. **Offline-online metric mismatch:** Optimizing short-term clicks can amplify repetitive clickbait or rabbit-hole fatigue, reducing diversity.
    3. **The "creepy" over-personalization effect:** If recommendations become *eerily* hyper-specific too abruptly, users feel tracked (fueling the classic *"Instagram is listening to my mic!"* reaction) and pull back.

</details>

---

## Related Chapters

* [Business Scenarios](business-scenarios.md)
* [Industry Application](industry-application.md)
* [Recommender Systems](../algorithms/recommender-systems.md)
