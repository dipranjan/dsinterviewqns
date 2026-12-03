---
description: >-
  This page covers Recommender Systems: Content-Based vs. Collaborative
  Filtering, Matrix Factorization (SVD/ALS), Cold-Start strategies, and
  ranking evaluation metrics.
---

# Recommender Systems

Every time Netflix queues up a binge-worthy thriller, Spotify nails your Monday morning playlist, or Amazon whispers *"Customers who bought this espresso tamper also bought..."*, a **recommender system** is quietly doing heavy lifting behind the scenes. Recommender system design is one of the highest-frequency ML system design topics in tech interviews—testing whether you can blend linear algebra, product intuition, and large-scale engineering trade-offs.

## Two-Stage Industrial Architecture

At real-world scale (millions of users $$\times$$ millions of items), scoring every single item with a heavy neural network on every page load would melt the servers. Production recommenders therefore use a **two-stage funnel**:

1. **Candidate Generation (Retrieval):** Ultra-fast coarse filtering (matrix factorization dot products, Two-Tower embeddings + Approximate Nearest Neighbors via FAISS/HNSW, item-item co-occurrence) narrows millions of items down to a few hundred plausible candidates in milliseconds.
2. **Ranking & Re-Ranking:** A richer supervised model (GBDTs like LightGBM/XGBoost or deep ranking nets) scores those ~500 candidates using fine-grained user, item, and live context features (time of day, device, recent clicks), followed by business-rule re-ranking (diversity, freshness, deduplication, inventory filters).

## Content-Based vs. Collaborative Filtering

| Paradigm | How It Works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Content-Based Filtering** | Matches a user's history against **item metadata/attributes** (genres, artists, price, text/image embeddings) | Zero item cold-start (needs only item features); explains *why* ("because you like sci-fi"); works for niche items | **Filter bubble / low serendipity** (never recommends outside past genres); relies on rich, clean metadata |
| **Collaborative Filtering (CF)** | Learns purely from the **user-item interaction matrix** $$R$$ ("people who liked what you liked also liked X") | Discovers unexpected cross-genre tastes; needs no item metadata; improves as traffic grows | **Cold-start problem** for brand-new users/items; suffers from **sparsity** & **popularity bias** |

### Memory-Based (Neighborhood) Collaborative Filtering

* **User-User CF:** Find users $$v$$ whose interaction vectors resemble user $$u$$ (using Cosine Similarity or Pearson Correlation), then predict $$u$$'s rating on unseen item $$i$$ as a similarity-weighted average of neighbors' ratings. *(Struggles at scale when users outnumber items and tastes shift rapidly.)*
* **Item-Item CF:** Measure similarity between items $$i$$ and $$j$$ based on users who interacted with both. Because item relationships stay much more stable over time than individual user moods—and you can precompute an item-item similarity table offline—Item-Item CF scales cleanly (classic Amazon product-page recommendations!).

## Model-Based CF: Matrix Factorization (SVD & ALS)

Instead of memorizing massive sparse user-item tables, **Matrix Factorization** compresses users and items into a shared $$k$$-dimensional **latent taste space** (think hidden dimensions like "upbeat vs. chill", "mainstream vs. indie", or "action vs. romance"—learned automatically from behavior!).

Given an interaction matrix $$R \in \mathbb{R}^{M \times N}$$ ($$M$$ users, $$N$$ items), we approximate $$R \approx P Q^T$$, where user $$u$$ has latent vector $$p_u \in \mathbb{R}^k$$ and item $$i$$ has $$q_i \in \mathbb{R}^k$$:

$$\hat{r}_{ui} = \mu + b_u + b_i + p_u^T q_i$$

where $$\mu$$ is the global average and $$b_u, b_i$$ capture user generosity and item popularity biases.

### Objective Function & Optimization (SGD vs. ALS)

For **explicit ratings** (e.g., 1–5 stars observed on pairs $$(u, i) \in \mathcal{K}$$), we minimize regularized squared error:

$$\min_{P, Q, b} \sum_{(u, i) \in \mathcal{K}} \big(r_{ui} - \hat{r}_{ui}\big)^2 + \lambda \Big(\|p_u\|_2^2 + \|q_i\|_2^2 + b_u^2 + b_i^2\Big)$$

*(Note: Unlike classical linear algebra SVD, which breaks on missing entries, ML matrix factorization sums **only over observed interactions** $$\mathcal{K}$$—or uses confidence weights across all pairs for implicit feedback!)*

* **Stochastic Gradient Descent (SGD):** Loops over observed pairs $$(u, i)$$ updating $$p_u$$ and $$q_i$$ step-by-step. Fast and simple for explicit ratings, though harder to parallelize cleanly across distributed machines.
* **Alternating Least Squares (ALS):** Exploits a neat trick—the objective is non-convex in $$(P, Q)$$ jointly, *but convex in $$P$$ if $$Q$$ is frozen, and convex in $$Q$$ if $$P$$ is frozen!* So ALS alternates between solving exact closed-form ridge regression for all $$p_u$$ in parallel, then solving for all $$q_i$$ in parallel.
  * **Why ALS shines for Implicit Feedback (clicks, views, song streams):** When users don't leave star ratings, non-clicks aren't guaranteed dislikes—maybe the user never saw the item! Implicit ALS (Hu, Koren & Volinsky) models binary preference $$p_{ui} = \mathbb{I}(r_{ui} > 0)$$ weighted by confidence $$c_{ui} = 1 + \alpha r_{ui}$$ (e.g., stream count or watch duration), efficiently factoring the entire $$M \times N$$ matrix without materializing billions of zeros.
* **Deep Learning Upgrade (Two-Tower Models):** Encode user features/history with one neural network tower $$f(x_u) \in \mathbb{R}^k$$ and item metadata/IDs with a second tower $$g(x_i) \in \mathbb{R}^k$$, scoring via dot product $$f(x_u)^T g(x_i)$$—unifying collaborative filtering with rich side features!

## Handling the Cold-Start Problem

Pure collaborative filtering goes blank whenever someone brand new walks through the door:

1. **New User Cold-Start:**
   * **Onboarding taste quiz:** Ask new users to pick 3–5 favorite artists, genres, or topics during signup.
   * **Contextual & demographic priors:** Fall back to regional/seasonal trending items or segment averages (without creeping users out!).
   * **Fast in-session adaptation:** Update candidate embeddings in real time from the very first few clicks/skips in session 1.
2. **New Item Cold-Start:**
   * **Hybrid / Content-Based Fallback:** Use audio/image/text embeddings or metadata tags to map the fresh item near established neighbors until interactions roll in.
   * **Explore–Exploit Bandits:** Allocate a small slice of impressions (via **Multi-Armed Bandits**, **Thompson Sampling**, or $$\epsilon$$-greedy exploration) to fresh items so they earn unbiased interaction data instead of starving behind legacy hits.

## Evaluation Metrics: Offline & Online

Evaluating recommenders requires matching the metric to what users actually experience (ranked slates, not isolated star ratings!):

* **Rating Error (Explicit Only):** **RMSE** and **MAE** check how close $$\hat{r}_{ui}$$ is to true ratings—useful for explicit calibration, poor for top-10 ranking quality.
* **Precision@K & Recall@K:** For a top-$$K$$ recommendation list:
  $$\text{Precision@K} = \frac{|\text{Recommended}_{1:K} \cap \text{Relevant}|}{K}, \qquad \text{Recall@K} = \frac{|\text{Recommended}_{1:K} \cap \text{Relevant}|}{|\text{Relevant}|}$$
  *(Neither cares whether the user's favorite item sits at rank #1 or rank #10!)*
* **MRR & MAP@K:** **Mean Reciprocal Rank** rewards placing the *first* relevant hit high up; **Mean Average Precision** averages precision at every relevant hit rank.
* **NDCG@K (Normalized Discounted Cumulative Gain):** The gold-standard ranking metric supporting graded relevance ($$\text{rel}_i \in \{0, 1, 2, 3\}$$, e.g., skip vs. stream vs. save) and penalizing lower positions logarithmically:
  $$\text{DCG}@K = \sum_{i=1}^{K} \frac{2^{\text{rel}_i} - 1}{\log_2(i + 1)}, \qquad \text{NDCG}@K = \frac{\text{DCG}@K}{\text{IDCG}@K} \in [0, 1]$$
  where $$\text{IDCG}@K$$ is the DCG of the ideal oracle ordering.
* **Beyond-Accuracy & Online Guardrails:** Offline metrics miss feedback loops! Track **Catalog Coverage**, **Intra-List Diversity**, **Novelty**, and validate in **Online A/B Tests** using CTR, stream completion rate, dwell time, playlist saves, and long-term retention (watching out for clickbait!).

## Questions

<details>

<summary>[SPOTIFY] Designing a Music Recommendation System</summary>

How would you design a music recommendation system for a platform like Spotify (for example, personalized home recommendations or a weekly discovery playlist)? What makes music different from movie recommendations, what data and modeling approach would you use, and how would you evaluate it?

**Answer**

**1. Clarify Product Goals & Why Music Is Unique**

Before sketching architectures, clarify the product surface: are we building a **Home discovery feed**, **Radio/Autoplay**, or a weekly playlist like **Discover Weekly** (balancing familiar comfort vs. pushing musical horizons)? Compared to classic movie recommenders like Netflix, music brings four distinct quirks:

* **Implicit feedback dominates:** Listeners rarely rate songs 1–5 stars; instead we observe rich implicit signals—full streams, 5-second skips, replays, playlist adds, and thumbs-up/down.
* **Repeat consumption is huge:** You might watch *Inception* twice in a decade, yet happily loop your favorite track 40 times in one week!
* **Massive, fast-moving catalog:** Tens of millions of tracks (versus thousands of movies), spanning hyper-niche subgenres where long-tail curation makes or breaks user delight.
* **Strong contextual & sequential dependence:** Gym motivation at 7 AM needs very different BPM than focus music at 2 PM or lullabies at midnight.

**2. Data & Features**

* **User–Track / User–Artist Interactions:** Play counts, completion ratio (did they finish 90% of the track or skip at 12 seconds?), skip velocity, playlist co-occurrences, and recency-weighted listening logs.
* **Content & Audio Signals:** Audio embeddings extracted directly from waveforms/spectrograms (tempo/BPM, energy, valence, acousticness, instrumentation) plus metadata (artist, album, release year, genre tags).
* **Context & User Profile:** Time of day, device (mobile vs. smart speaker), listening session history, and broad geography/language.

**3. Modeling Architecture (Hybrid Two-Stage System)**

* **Stage 1 — Candidate Generation (Implicit Collaborative Filtering + Content):**
  * Construct a massive sparse **user–track** (or user–artist) matrix storing implicit confidence scores derived from play counts and completion rates (not raw binary flags alone!).
  * Factorize $$R \approx P Q^T$$ via **Weighted Alternating Least Squares (ALS)**—which parallelizes cleanly in distributed frameworks (e.g., Spark) and handles unobserved entries gracefully—yielding latent user vectors $$p_u$$ and song vectors $$q_i$$.
  * Pair this with **content/audio embeddings** (from CNNs/transformers over audio spectrograms) and **playlist co-occurrence embeddings** (Word2Vec/Item2Vec treating playlists as sentences and songs as tokens) in a **Two-Tower retrieval index** queried via Approximate Nearest Neighbors (ANN) to pull ~500 diverse candidates in milliseconds, solving cold-start for brand-new tracks!
* **Stage 2 — Contextual Re-Ranking & Exploration:**
  * Rank the candidate pool with a supervised model (e.g., **GBDT / Neural Ranker**) predicting $$P(\text{stream completion or save} \mid u, i, \text{context})$$.
  * Layer on **Explore–Exploit (Contextual Bandits)** and diversity constraints (e.g., avoid recommending 6 songs from the exact same artist in a 30-song Discover Weekly slate!).

**4. Deployment & Evaluation**

* **Serving Cadence:** Precompute heavy weekly/daily playlists (like Discover Weekly) in **batch** across user cohorts to save compute, while keeping real-time session signals and skip feedback updating **online** rankings. Retrain frequently as music trends shift weekly.
* **Offline Evaluation:** Evaluate on chronological holdout listening windows using **Recall@K**, **NDCG@K** (with graded relevance: save > full listen > partial listen > skip), catalog coverage, and novelty.
* **Online A/B Testing:** Measure incremental listening hours, track completion rate, skip rate, playlist save rate, and 28-day user retention—ensuring discovery playlists deepen long-term engagement rather than merely shifting streams from existing favorites.

</details>

<details>

<summary>[NETFLIX] Solving the Cold-Start Problem in Recommender Systems</summary>

A pure collaborative filtering recommender struggles whenever a brand-new user signs up or a brand-new item launches with zero interactions. How would you systematically tackle both **new-user** and **new-item** cold start?

**Answer**

Cold start hits every recommender in two flavors—missing user history and missing item history—and solving it cleanly requires blending **content side-information**, **smart UX**, and **structured exploration**:

**1. New-User Cold Start (Zero History for User $$u$$)**

* **Interactive Onboarding:** Prompt new users to select 3–5 favorite genres, creators, or seed titles during signup so you can immediately initialize a rough taste vector $$p_u$$.
* **Contextual & Cohort Priors:** Until behavior arrives, initialize predictions using lightweight context (geography, device, time of day, referral campaign) blended with globally popular and high-retention titles.
* **Session-Based Fast Adaptation:** Update user representations dynamically within the very first session—even 3–4 clicks, skips, or dwell-time signals let a sequential or Two-Tower user encoder pivot rapidly away from generic popularity.

**2. New-Item Cold Start (Zero History for Item $$i$$)**

* **Hybrid / Content-Aware Models:** Instead of learning item vectors $$q_i$$ solely from IDs, replace or augment ID embeddings with **content features** (title/description NLP embeddings, cover image embeddings, genre, cast, price, creator) via **Factorization Machines** or **Two-Tower Neural Networks**. Even with 0 clicks, a brand-new item inherits a meaningful vector in the shared latent space!
* **Explore–Exploit Allocation (Multi-Armed Bandits):** Pure greedy ranking creates a "rich-get-richer" trap where new items never get impressions to earn collaborative data. Reserve a small exploration budget (using **Thompson Sampling** or **UCB**, where items with high uncertainty get an exploration bonus) to surface promising new releases to targeted seed audiences, gather unbiased CTR/completion feedback, and smoothly hand off to collaborative filtering once interaction counts cross a confidence threshold.

</details>

---

## Related Chapters

* [Dimensionality Reduction & PCA](dimensionality-reduction.md)
* [Clustering](clustering.md)
* [Case Studies](../analytical-thinking/case-studies.md)
