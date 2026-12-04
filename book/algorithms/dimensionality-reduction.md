---
description: >-
  This page covers the Curse of Dimensionality, Principal Component Analysis
  (PCA), SVD, and nonlinear manifold methods like t-SNE and UMAP.
---

# Dimensionality Reduction

Imagine walking into an interview dataset with 5,000 rows and 20,000 columns—half of them correlated, a quarter mostly zeros, and the rest screaming for help. Trying to fit a distance-based model or visualize patterns directly in 20,000 dimensions is like trying to meet a friend in a 20,000-story skyscraper with no elevator directory! **Dimensionality reduction** compresses high-dimensional features into a compact, informative lower-dimensional representation while throwing away redundant noise.

## The Curse of Dimensionality

As the number of features $$p$$ climbs, geometric intuition from 2D and 3D breaks down fast:

* **Exponential Volume Explosion:** Dividing a 1D line into 10 bins gives 10 cells; in 2D it's $$10^2 = 100$$; in 20D it's $$10^{20}$$ cells! Keeping the same sample density requires exponentially more training data.
* **Distance Concentration:** In very high dimensions, the Euclidean distance to your *nearest* neighbor approaches the distance to your *farthest* neighbor—making distance-based models like k-NN, RBF SVMs, and K-Means lose their discriminative edge.
* **Overfitting & Compute Bloat:** With $$p \gg n$$, models happily memorize spurious correlations in the noise, while matrix inversions and tree scans slow to a crawl.

There are two broad remedies: **Feature Selection** (dropping uninformative raw columns, keeping interpretability) and **Feature Extraction / Projection** (combining features into dense new coordinates—enter PCA, t-SNE, and UMAP!).

## Principal Component Analysis (PCA)

**PCA** is the workhorse of linear dimensionality reduction. Instead of picking a subset of original axes, PCA rotates your coordinate system to align with the directions along which the data spreads out the most.

### Core Intuition & Preprocessing Rules

1. **Always Center the Data:** Subtract each feature's sample mean ($$X \leftarrow X - \bar{X}$$) so the cloud sits around the origin.
2. **Usually Standardize to Unit Variance:** Because PCA maximizes *variance*, features measured on huge scales (e.g., annual salary in dollars vs. age in years) will hijack the first principal component unless all features are standardized ($$z$$-scored to mean $$0$$, variance $$1$$). *(Only skip scaling if all columns already share the exact same physical unit and you intentionally want high-variance dimensions to carry more weight!)*
3. **Orthogonal Projections:**
   * **PC1** is the unit direction $$w_1$$ maximizing the variance of the projected points $$z_1 = X w_1$$ (equivalently, minimizing the sum of squared orthogonal distances from points onto that line!).
   * **PC2** is the unit direction $$w_2$$ **orthogonal** to $$w_1$$ ($$w_2^T w_1 = 0$$) capturing the largest remaining variance—making PC scores uncorrelated!
   * Keep the top $$k \ll p$$ components.

### Mathematical Formulation (Covariance Eigendecomposition & SVD)

Let $$X \in \mathbb{R}^{n \times p}$$ be the **mean-centered** data matrix (rows = samples, columns = features). The sample covariance matrix is:

$$\Sigma = \frac{1}{n - 1} X^T X \in \mathbb{R}^{p \times p}$$

For any unit vector $$w \in \mathbb{R}^p$$ ($$\|w\|_2 = 1$$), the sample variance of the projection $$z = X w$$ is:

$$\text{Var}(X w) = \frac{1}{n - 1} (X w)^T (X w) = w^T \left(\frac{1}{n - 1} X^T X\right) w = w^T \Sigma w$$

To find $$w_1$$, we solve the constrained maximization via a **Lagrange multiplier** $$\lambda$$:

$$\mathcal{L}(w, \lambda) = w^T \Sigma w - \lambda (w^T w - 1)$$

Taking the gradient with respect to $$w$$ and setting it to zero gives:

$$\nabla_w \mathcal{L} = 2\Sigma w - 2\lambda w = 0 \quad \Longleftrightarrow \quad \Sigma w = \lambda w$$

Every stationary point is an **eigenvector** of the covariance matrix $$\Sigma$$! Plugging $$\Sigma w = \lambda w$$ back into the variance gives:

$$w^T \Sigma w = w^T (\lambda w) = \lambda (w^T w) = \lambda$$

So the variance along eigenvector $$w_j$$ equals its **eigenvalue** $$\lambda_j$$! Sorting eigenvalues $$\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_p \ge 0$$ immediately hands us the principal directions $$w_1, w_2, \dots, w_k$$.

{% hint style="info" %}
**The SVD Connection (What `scikit-learn` Actually Computes!):** Instead of explicitly squaring $$X^T X$$ (which squares the condition number and costs extra precision), modern libraries compute the **Singular Value Decomposition (SVD)** of centered $$X$$:
$$X = U S V^T$$
Here, the right singular vectors in the columns of $$V$$ **are** the principal directions (eigenvectors of $$X^T X = V S^2 V^T$$), the eigenvalues satisfy $$\lambda_j = \frac{s_j^2}{n - 1}$$, and the reduced $$k$$-dimensional coordinates are simply $$Z_k = X V_k = U_k S_k$$!
{% endhint %}

### Choosing $$k$$: Proportion of Variance Explained (PVE)

Because $$\text{tr}(\Sigma) = \sum_{j=1}^{p} \lambda_j$$ is the total variance across all features, the fraction of variance captured by the $$j$$-th component and the top $$k$$ components are:

$$\text{PVE}_j = \frac{\lambda_j}{\sum_{m=1}^{p} \lambda_m}, \qquad \text{Cumulative PVE}_k = \frac{\sum_{j=1}^{k} \lambda_j}{\sum_{m=1}^{p} \lambda_m}$$

Practitioners pick $$k$$ using a cumulative variance threshold (commonly **90%–95%**), looking for an elbow on a **Scree plot** ($$\lambda_j$$ vs. $$j$$), or optimizing downstream cross-validation error.

### Common PCA Pitfalls

* **Linearity assumption:** PCA only captures linear correlations; curved manifolds (like a Swiss roll) get squashed awkwardly.
* **Outlier sensitivity:** Variance squares deviations, so a few wild outliers can tilt the principal axes toward themselves.
* **Unsupervised blindness:** PCA maximizes *feature* variance, ignoring target $$Y$$! Sometimes a tiny-variance direction holds the strongest predictive signal for classification/regression (where **PLS** or **LDA** shines).
* **Loss of raw interpretability:** Each PC blends all $$p$$ original variables together.

## Beyond Linear Projections: PCA vs. t-SNE vs. UMAP

When your goal is **2D/3D visualization** of intricate non-linear clusters (like single-cell RNA profiles or image embeddings), linear PCA often piles clusters on top of each other. That is where manifold learners step in:

| Method | Linear? | Deterministic? | What It Preserves Best | Speed & Out-of-Sample Projection |
| :--- | :--- | :--- | :--- | :--- |
| **PCA** | Yes | Yes | **Global** variance & Euclidean distances | Blazingly fast ($$\mathcal{O}(\min(np^2, n^2p))$$ or randomized SVD); native `.transform(X_new)` |
| **t-SNE** | No | No (random init) | **Local** neighborhoods (via Gaussian $$\to$$ Student-t probabilities) | Slow on huge $$n$$; does **not** preserve global inter-cluster distances or cluster sizes; no native `.transform()` |
| **UMAP** | No | No (stochastic) | **Local** topology + much better **global** structure than t-SNE | Significantly faster than t-SNE; supports projecting unseen test points |

*(Rule of thumb in production pipelines: use **PCA** for denoising/compression before feeding downstream models, and use **t-SNE / UMAP**—often after an initial PCA step down to ~50 dimensions—for exploratory cluster visualization!)*

## Questions

<details>

<summary>[UBER] Mathematical Formulation and Derivation of PCA</summary>

Explain the core idea behind **Principal Component Analysis (PCA)**, write its optimization objective in matrix form, and derive why the principal components are the eigenvectors of the covariance matrix.

**Answer**

**1. High-Level Goal**

Given $$n$$ observations in $$p$$ dimensions stacked in a **mean-centered** matrix $$X \in \mathbb{R}^{n \times p}$$, PCA seeks $$k \ll p$$ orthogonal unit weight vectors $$w_1, \dots, w_k \in \mathbb{R}^p$$ such that the linear projections $$z_j = X w_j$$ capture as much variance as possible while remaining uncorrelated with one another.

**2. Constrained Optimization for the First Principal Component**

The sample covariance matrix of centered $$X$$ is:

$$\Sigma = \frac{1}{n - 1} X^T X$$

Projecting every data point onto a direction $$w_1$$ produces scalar scores $$z_1 = X w_1$$ whose sample variance is:

$$\text{Var}(z_1) = \frac{1}{n - 1} z_1^T z_1 = \frac{1}{n - 1} w_1^T X^T X w_1 = w_1^T \Sigma w_1$$

Without a length constraint on $$w_1$$, we could blow up $$w_1^T \Sigma w_1 \to \infty$$ simply by multiplying $$w_1$$ by 1,000! So we restrict $$w_1$$ to unit length:

$$\max_{w_1 \in \mathbb{R}^p} w_1^T \Sigma w_1 \quad \text{subject to} \quad w_1^T w_1 = 1$$

**3. Solving via Lagrange Multipliers**

Form the Lagrangian with multiplier $$\lambda_1$$:

$$\mathcal{L}(w_1, \lambda_1) = w_1^T \Sigma w_1 - \lambda_1 (w_1^T w_1 - 1)$$

Differentiate with respect to $$w_1$$ (using symmetry $$\Sigma^T = \Sigma$$) and set to zero:

$$\frac{\partial \mathcal{L}}{\partial w_1} = 2\Sigma w_1 - 2\lambda_1 w_1 = 0 \implies \Sigma w_1 = \lambda_1 w_1$$

This is the classic **eigenvalue equation**! Left-multiplying both sides by $$w_1^T$$ and using $$w_1^T w_1 = 1$$ reveals the achieved variance:

$$w_1^T \Sigma w_1 = \lambda_1 w_1^T w_1 = \lambda_1$$

To **maximize** variance, we must select the eigenvector $$w_1$$ paired with the **largest eigenvalue** $$\lambda_1$$!

**4. Finding Subsequent Components**

For the second component $$w_2$$, we add an orthogonality constraint $$w_2^T w_1 = 0$$ (which also guarantees zero covariance between scores: $$\text{Cov}(X w_1, X w_2) = w_1^T \Sigma w_2 = \lambda_1 w_1^T w_2 = 0$$). Setting up the expanded Lagrangian yields $$\Sigma w_2 = \lambda_2 w_2$$—meaning $$w_2$$ is the eigenvector corresponding to the **second-largest eigenvalue** $$\lambda_2$$, and so on down to $$w_k$$!

*(In practice, we compute these cleanly via SVD $$X = U S V^T$$ so $$w_j$$ are the top columns of $$V$$ and $$\lambda_j = \frac{s_j^2}{n-1}$$.)*

</details>

<details>

<summary>[GOOGLE] Practical Pitfalls of PCA in Production ML</summary>

Before applying PCA to a tabular dataset for a predictive modeling task, what common pitfalls should you watch out for?

**Answer**

PCA looks effortless in `scikit-learn` (`PCA(n_components=10).fit_transform(X)`), which makes it dangerously easy to misuse in four classic ways:

1. **Forgetting Feature Scaling (Unit Sensitivity):**
   * Because PCA chases maximum variance, unscaled features measured in large units (e.g., home price in dollars vs. number of bedrooms) completely dominate PC1. Always standardize features (zero mean, unit variance) unless all features share identical units—and fit the scaler **only on the training fold** to prevent data leakage!
2. **Assuming High Variance Equals High Predictive Power:**
   * PCA is **unsupervised**—it never looks at the target label $$Y$$. If 95% of your feature variance comes from background noise (e.g., lighting variation in photos or macro seasonality), PCA will happily preserve that noise and discard the subtle 2% variance direction that actually predicts fraud or disease! For supervised compression, consider **Partial Least Squares (PLS)**, **Linear Discriminant Analysis (LDA)**, or regularized models directly on raw features.
3. **Data Leakage During Cross-Validation:**
   * Fitting `PCA` on the entire dataset *before* splitting train/validation folds leaks test-set covariance structure into training representations. Wrap scaling + PCA inside a `Pipeline` fit strictly on each training fold.
4. **Distortion from Outliers & Non-Linearity:**
   * Squaring deviations means extreme outliers pull principal axes toward themselves (consider robust PCA or outlier clipping first), and purely non-linear relationships won't be captured by flat linear rotations.

</details>

<details>

<summary>[META] Relationship Between PCA, Eigendecomposition, and SVD</summary>

Explain how Singular Value Decomposition (SVD) relates to eigendecomposition and why `scikit-learn`'s PCA uses SVD on the centered data matrix $$X$$ rather than forming and eigendecomposing the covariance matrix $$X^T X$$.

**Answer**

Let $$X \in \mathbb{R}^{n \times d}$$ be the **column-centered** data matrix. Its SVD is:

$$X = U \Sigma V^T$$

where $$U \in \mathbb{R}^{n \times n}$$ (left singular vectors) and $$V \in \mathbb{R}^{d \times d}$$ (right singular vectors) are orthogonal, and $$\Sigma$$ holds singular values $$\sigma_1 \ge \sigma_2 \ge \dots \ge 0$$.

**Exact Equivalence to Covariance Eigendecomposition:**

Compute the sample covariance matrix $$C = \frac{1}{n-1} X^T X$$:

$$X^T X = (V \Sigma^T U^T)(U \Sigma V^T) = V (\Sigma^T \Sigma) V^T \implies C = V \left(\frac{\Sigma^2}{n-1}\right) V^T$$

* The **principal axes** (eigenvectors of $$C$$) are identically the **right singular vectors** (columns of $$V$$)!
* The **eigenvalues** of $$C$$ are $$\lambda_j = \frac{\sigma_j^2}{n-1}$$.
* The **projected principal component scores** are $$X V = U \Sigma$$.

**Why Prefer SVD Over Forming $$X^T X$$?**

1. **Numerical Stability:** Forming $$X^T X$$ **squares the condition number** ($$\kappa(X^T X) = \kappa(X)^2$$), losing floating-point precision on collinear features; SVD works directly on $$X$$. *(For example, if feature columns differ in scale by $$10^8$$, $$X$$ has condition number $$10^8$$—still solvable in FP64—whereas $$X^T X$$ hits $$10^{16}$$, wiping out all 16 digits of FP64 precision!)*
2. **Works on Rectangular Matrices:** Eigendecomposition only applies to square matrices, whereas SVD exists for **every** matrix $$X \in \mathbb{R}^{n \times d}$$ (even when $$d \gg n$$!).

</details>

<details>

<summary>[GOOGLE] Vanilla PCA vs. Randomized PCA vs. Incremental PCA vs. Kernel PCA</summary>

When would you choose Vanilla PCA, Randomized PCA, Incremental PCA, or Kernel PCA in practice?

**Answer**

1. **Vanilla (Exact Full) PCA:** Computes full SVD in $$O(\min(nd^2, n^2 d))$$. Best for small-to-medium datasets that fit comfortably in RAM where exact components are needed.
2. **Randomized PCA:** Uses random projections (Halko's algorithm) to approximate only the top $$k \ll d$$ principal components in $$O(ndk)$$ time. Dramatically faster when $$n, d$$ are large and you only keep the first 10–100 components (`svd_solver='randomized'`).
3. **Incremental PCA (`IncrementalPCA`):** Processes data in mini-batches without loading the full matrix into memory—ideal for **out-of-core / streaming datasets** larger than RAM.
4. **Kernel PCA:** Applies the **kernel trick** (RBF, polynomial) to project linearly inseparable data into an implicit high-dimensional space before extracting linear components—capturing **nonlinear manifolds** (e.g., concentric circles or Swiss roll) at $$O(n^3)$$ cost in sample count $$n$$.

</details>

<details>

<summary>[STANFORD] t-SNE vs. UMAP vs. PCA: Mechanics and Pitfalls</summary>

Compare PCA, t-SNE, and UMAP for dimensionality reduction and visualization. Why shouldn't you blindly interpret cluster sizes or inter-cluster distances in a t-SNE plot?

**Answer**

* **PCA:** Global, linear, deterministic projection maximizing variance. Preserves global distances and provides an explicit linear transform (`transform(X_new)`) for downstream ML features.
* **t-SNE:** Nonlinear visualization method that converts Euclidean distances in high-D into Gaussian conditional probabilities $$p_{j \mid i}$$, and embeds points in 2D/3D using heavy-tailed **Student-t** probabilities $$q_{ij}$$ (preventing the "crowding problem"), minimizing $$\text{KL}(P \| Q)$$.
* **UMAP:** Builds a fuzzy topological k-NN graph and optimizes a cross-entropy layout using force-directed attraction/repulsion. Preserves **more global structure** than t-SNE, runs much faster at large $$n$$, and supports transforming new unseen points.

**Critical t-SNE Pitfalls:**

1. **Cluster sizes & inter-cluster gaps are meaningless:** Perplexity normalizes local neighborhood density, so dense and sparse clusters expand/contract to look equally sized! For example, if Cluster A has radius `0.1` and Cluster B has radius `10`, t-SNE draws both as similar-sized blobs, and the whitespace between blobs does not tell you whether Cluster A and B are `2x` or `100x` farther apart than Cluster C!
2. **Visualizations only (not for test-time features):** Standard t-SNE is non-parametric (cannot embed new unseen test points) and stochastic across seeds/perplexities—hyperparameter sweeps can hallucinate fake clusters even in pure random noise.

</details>

<details>

<summary>[MICROSOFT] Linear Discriminant Analysis (LDA) vs. PCA</summary>

Compare Linear Discriminant Analysis (LDA) and Principal Component Analysis (PCA) as linear dimensionality reduction techniques.

**Answer**

Both project data onto lower-dimensional orthogonal or linear axes, but optimize fundamentally different objectives:

* **PCA (Unsupervised — Maximum Total Variance):** Ignores class labels $$Y$$ and finds directions maximizing total feature variance. If the largest variance axis runs parallel to class boundaries (pure noise across classes), PCA collapses the classes onto each other!
* **LDA (Supervised — Maximum Class Separability):** Uses class labels $$Y \in \{1, \dots, C\}$$ to find projections maximizing the **Fisher criterion**: the ratio of **between-class scatter** ($$S_B$$) to **within-class scatter** ($$S_W$$):

$$J(w) = \frac{w^T S_B w}{w^T S_W w}$$

* **Dimensionality Limit:** PCA can extract up to $$\min(n-1, d)$$ components; LDA can extract **at most $$C - 1$$** discriminant axes (e.g., at most **1** axis for binary classification!).
* **Assumptions:** LDA assumes classes share approximately Gaussian distributions with equal covariance matrices; if class means coincide (e.g., concentric rings), LDA fails.

</details>

---

## Related Chapters

* [Clustering](clustering.md)
* [Feature Scaling](../model-building/data/scaling.md)
* [Algorithms Overview](overview.md)
