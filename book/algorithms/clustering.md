---
description: "Explore unsupervised clustering algorithms for DS interviews: K-Means, hierarchical clustering, DBSCAN, GMMs, elbow method, and silhouette score."
---

# Clustering

Clustering analysis is a method used in unsupervised machine learning to group similar data points together in a dataset. Its primary objective is to identify inherent patterns or structures within the data without any prior labels. Here's a summary of the different types of clustering along with their pros and cons:

1. **K-means Clustering**:
   * **Description**: K-means clustering partitions the data into a predetermined number of clusters, where each cluster is represented by its centroid. It iteratively assigns data points to the nearest centroid and updates the centroids until convergence.
   * **Pros**:
     * Simple and computationally efficient.
     * Scales well to large datasets.
   * **Cons**:
     * Sensitive to initial centroid selection.
     * Assumes spherical clusters and struggles with non-linear boundaries.
2. **Hierarchical Clustering**:
   * **Description**: Hierarchical clustering creates a tree-like hierarchy of clusters by recursively merging or splitting clusters based on their similarity.
   * **Pros**:
     * No need to specify the number of clusters beforehand.
     * Provides insights into the relationships between clusters through dendrograms.
   * **Cons**:
     * Computationally expensive for large datasets.
     * Less suitable for high-dimensional data.
3. **Density-based Clustering (DBSCAN)**:
   * **Description**: DBSCAN groups together densely packed data points as clusters based on a specified minimum number of points within a given distance threshold.
   * **Pros**:
     * Can discover clusters of arbitrary shapes.
     * Robust to outliers and noise.
   * **Cons**:
     * Sensitive to parameter settings.
     * May struggle with datasets of varying densities.
4. **Gaussian Mixture Models (GMM)**:
   * **Description**: GMM assumes that the data is generated from a mixture of several Gaussian distributions. It models each cluster as a Gaussian distribution and estimates the parameters (mean and covariance) using expectation-maximization (EM) algorithm.
   * **Pros**:
     * Flexible in capturing complex cluster shapes.
     * Provides probabilistic cluster assignments.
   * **Cons**:
     * Sensitive to initialization and local optima.
     * Requires a sufficient amount of data to estimate parameters accurately.

Each type of clustering algorithm has its own strengths and weaknesses, making them suitable for different types of datasets and applications. Choosing the appropriate clustering method depends on factors such as the nature of the data, the desired number of clusters, and computational resources available.

<figure><img src="../.gitbook/assets/image (8).png" alt="Source"><figcaption><p>(<a href="https://www.linkedin.com/newsletters/the-ai-vanguard-7043488558778626048/">Source</a>)</p></figcaption></figure>

## K-Means Intuition & Choosing $$k$$

Because K-Means requires you to pick the number of clusters $$k$$ before seeing the answer (no target labels to rescue you!), understanding both what K-Means optimizes and how to select $$k$$ is an interview staple:

* **How K-Means Thinks (Lloyd's Algorithm):** K-Means seeks centroids $$\mu_1, \dots, \mu_k$$ that minimize **Within-Cluster Sum of Squares (WCSS / Inertia)**: $$W_k = \sum_{j=1}^{k} \sum_{x_i \in C_j} \|x_i - \mu_j\|_2^2$$ It alternates between assigning each point to its nearest centroid and recomputing each centroid as the cluster mean. Because it uses Euclidean distance, **always standardize your features** first (otherwise a feature in dollars dwarfs one in years!), and prefer **K-Means++** initialization (spreading starting centroids apart) so you don't land in a poor local minimum.
* **1. The Elbow Method:** Plot WCSS $$W_k$$ against $$k = 1, 2, 3, \dots$$. Adding clusters _always_ reduces WCSS (at $$k = n$$, WCSS hits $$0$$—one tiny cluster per point, completely useless!). Look for the "elbow" bend where adding another cluster suddenly delivers tiny marginal variance reduction. _(Catch: real-world curves are often smooth bananas rather than sharp hockey sticks!)_
* **2. Silhouette Score:** Measures how cozy each point $$i$$ is inside its own cluster compared to its nearest neighboring cluster: $$s(i) = \frac{b(i) - a(i)}{\max\big(a(i),\, b(i)\big)} \in [-1, 1]$$ where $$a(i)$$ is the mean distance from point $$i$$ to other points in its _own_ cluster, and $$b(i)$$ is the mean distance to points in the _nearest neighboring_ cluster. Near $$+1$$ means well-clustered; near $$0$$ means sitting on a border; negative means probably assigned to the wrong cluster! Pick $$k$$ maximizing average silhouette score (note: $$\mathcal{O}(n^2)$$ pairwise distances get slow on huge datasets—subsample first!).
* **3. The Gap Statistic:** Compares the log-WCSS on your real dataset against the expected log-WCSS on $$B$$ random uniform reference datasets (with no true cluster structure): $$\text{Gap}(k) = \mathbb{E}_n^*\big[\log W_k^*\big] - \log W_k$$ Choose the smallest $$k$$ where $$\text{Gap}(k) \ge \text{Gap}(k+1) - s_{k+1}$$ (within one simulation standard error). Unlike the Elbow method, the Gap statistic can even tell you when $$k = 1$$ (your data is actually just one homogeneous blob!).

***

## Questions

<details>

<summary>Significance Testing</summary>

Why do you need to perform significance testing for Clustering?

**Answer**

* **Significance testing** addresses an important aspect of cluster validation. Many cluster analysis methods will deliver clusterings even for homogeneous data. They assume implicitly that clustering has to be found, regardless of whether this is meaningful or not.

A critical and challenging question in cluster analysis is whether the identified clusters represent important underlying structure or are artifacts of natural sampling variation.

* **Significance testing** is performed to distinguish between a clustering that reflects meaningful _heterogeneity_ in the data and an artificial clustering of _homogeneous_ data.
* Significance testing is also used for more specific tasks in cluster analysis, such as; estimating the number of clusters, and for interpreting some or all of the individual clusters, to show the significance of the individual clusters.

</details>

<details>

<summary>Jaccard index</summary>

Can you explain Jaccard index?

**Answer**

Jaccard Index, also known as the Jaccard similarity coefficient, is a measure used to understand the similarity between two sets of data.

Imagine you have two baskets of fruits. One basket has apples, bananas, and cherries, while the other has bananas, cherries, and dates. The Jaccard Index helps us determine how similar these two baskets are.

Here’s how it works:

1. **Intersection**: First, we look at the common items in both baskets. In our case, it’s bananas and cherries.
2. **Union**: Next, we consider all unique items across both baskets. Here, it’s apples, bananas, cherries, and dates.
3. **Jaccard Index**: We then divide the number of common items (intersection) by the total number of unique items (union). So, our Jaccard Index would be 2 (bananas and cherries) divided by 4 (apples, bananas, cherries, dates), which equals 0.5.

So, the Jaccard Index for our two fruit baskets is 0.5, indicating they are 50% similar. If the baskets were identical, the Jaccard Index would be 1 (or 100%), and if they had no common items, the index would be 0.

This concept is widely used in data science and machine learning, especially in clustering and recommendation systems, to measure the similarity between different sets of data.

</details>

<details>

<summary>MeanShift vs <strong>Similarity-Based</strong> Clustering</summary>

Can you explain the difference between MeanShift vs **Similarity-Based** clustering?

**Answer**

**MeanShift Clustering** and **Similarity-Based Clustering** are two different approaches to clustering data. Here’s a comparison of the two:

**MeanShift Clustering**:

* MeanShift is a non-parametric, density-based clustering algorithm.
* It does not require the number of clusters to be specified in advance.
* The algorithm works by finding regions of high density and iteratively shifting data points towards the highest density of points.
* MeanShift aims to discover “blobs” in a smooth density of samples. It is a centroid-based algorithm, which works by updating candidates for centroids to be the mean of the points within a given region.

**Similarity-Based Clustering**:

* Similarity-Based Clustering, also known as distance-based clustering, groups data points based on their similarity or distance from each other.
* The similarity or distance can be calculated using various metrics such as Euclidean distance, Manhattan distance, cosine similarity, etc.
* K-means is a popular example of similarity-based clustering where data points are grouped based on their distance from the centroid of the clusters.
* The number of clusters needs to be specified in advance in similarity-based clustering methods like K-means.

In summary, the choice between MeanShift and Similarity-Based Clustering depends on the specific requirements of your task, such as whether the number of clusters is known in advance and the nature of the data you are working with.

</details>

<details>

<summary>Gaussian Mixture Model (GMM)</summary>

Explain Gaussian Mixture Model (GMM) in easy to understand terms.

**Answer**

Sure, let’s think of a Gaussian Mixture Model (GMM) as a recipe for making a fruit smoothie.

Imagine you have different types of fruits like apples, bananas, and strawberries. Each type of fruit represents a Gaussian (or normal) distribution. The taste of each fruit is unique, just like each Gaussian distribution in a GMM has its own mean (average) and variance (spread).

Now, when you make a smoothie, you don’t use the same amount of each fruit. You might use more strawberries and fewer apples. This is similar to how a GMM assigns different weights to each Gaussian distribution, indicating their importance in the overall model.

When you blend all the fruits together, you get a smoothie that has a combined flavor of all the fruits. Similarly, a GMM is a mixture of multiple Gaussian distributions to form a more complex distribution.

One of the key features of GMMs is their ability to assign a “membership score” to each data point for each cluster (like asking how much a sip of the smoothie tastes like apple or strawberry). This is different from some other clustering algorithms that simply assign each data point to one cluster.

Remember, just like adjusting the amount of each fruit changes the taste of your smoothie, changing the parameters (mean, variance, and weight) of a GMM changes the shape of the resulting distribution.

</details>

<details>

<summary>Types of hierarchical clustering</summary>

Explain the types of hierarchical clustering and the difference between them?

**Answer**

Hierarchical clustering is a method of cluster analysis that seeks to build a hierarchy of clusters. There are two main types of hierarchical clustering: Agglomerative Clustering and Divisive Clustering.

**Agglomerative Clustering**:

* This is a “bottom-up” approach.
* Each observation starts in its own cluster, and pairs of clusters are merged as one moves up the hierarchy.
* The algorithm merges the closest (or most similar) clusters together, based on a specified measure of distance or similarity (like Euclidean distance).
* This process continues until all data points are merged into a single cluster.

**Divisive Clustering:**

* This is a “top-down” approach.
* All observations start in one cluster, and splits are performed recursively as one moves down the hierarchy.
* The algorithm starts with one large cluster and divides it into smaller ones based on the data’s structure.
* This process continues until each data point forms its own individual cluster.

The choice between agglomerative and divisive clustering depends on the specific requirements of your task, such as the size of your dataset and the nature of the data you are working with.

</details>

<details>

<summary>Latent Class Model</summary>

What is latent class model?

**Answer**

A Latent Class Model (LCM) is a statistical model used for clustering multivariate discrete data. Here’s an easy way to understand it:

Imagine you’re a teacher with a classroom full of students. You want to group these students based on their performance in different subjects like Math, English, and Science. However, you don’t know their exact capabilities in these subjects, which are “latent” or hidden.

In an LCM, each student represents a data point, and their capabilities in different subjects are the latent classes. The model assumes that the students’ grades arise from a mixture of these latent classes. For example, a student doing well in Math and Science but not in English might belong to a latent class of “STEM-oriented” students.

The LCM will try to detect these latent classes based on the observed data (the students’ grades). The goal is to find a model where, within each latent class, the observed variables (grades in this case) are statistically independent. This means that knowing a student’s grade in Math doesn’t give any information about their grade in English, given that we know the latent class to which they belong.

This model is used in various fields like market research, healthcare, and social sciences to uncover hidden groupings in data.

</details>

<details>

<summary>Outlier Analysis</summary>

Can you use clustering for outlier analysis?

**Answer**

Clustering can be a powerful tool for outlier analysis. The idea is that normal data objects will belong to clusters, while outliers will either belong to small or sparse clusters, or not belong to any clusters at all.

Here are a few ways clustering is used for outlier detection:

1. **DBSCAN Clustering**: DBSCAN (Density-Based Spatial Clustering of Applications with Noise) is a density-based clustering algorithm that can handle outliers. It works by identifying groups such that members of each group are densely packed together and then identifies outliers as data points that fall outside of any densely packed cluster.
2. **Cluster and Outlier Analysis (Anselin Local Moran’s I)**: This method identifies statistically significant hot spots, cold spots, and spatial outliers using the Anselin Local Moran’s I statistic. A high positive z-score for a feature indicates that the surrounding features have similar values (either high values or low values). A low negative z-score (for example, less than -3.96) for a feature indicates a statistically significant spatial data outlier.

Remember, the choice of clustering algorithm and the parameters used can greatly affect the results of outlier detection. It’s always a good idea to understand the nature of your data and the assumptions of the algorithm before applying it for outlier analysis.

</details>

<details>

<summary>[NETFLIX] K-Means Loss Function and Gradient Updates</summary>

For $$K$$ clusters and $$n$$ data points, what is the loss function minimized by K-means clustering? Derive the update rule for the centroid $$\mu_k$$ of cluster $$k$$ using a learning rate $$\varepsilon$$ under:

1. Batch gradient descent (BGD)
2. Stochastic gradient descent (SGD)

**Answer**

**1. K-Means Loss Function (Within-Cluster Sum of Squares)**

Given data points $$x_1, x_2, \dots, x_n \in \mathbb{R}^d$$, cluster centroids $$\mu_1, \dots, \mu_K \in \mathbb{R}^d$$, and binary assignment indicators $$r_{ik} \in \{0, 1\}$$ (where $$r_{ik} = 1$$ if $$x_i$$ is assigned to cluster $$k$$ and $$0$$ otherwise, with $$\sum_{k=1}^K r_{ik} = 1$$), K-means minimizes the total squared Euclidean distance from each point to its assigned centroid:

$$J(\{r_{ik}\}, \{\mu_k\}) = \sum_{i=1}^{n} \sum_{k=1}^{K} r_{ik} \|x_i - \mu_k\|_2^2$$

(Some texts include a $$\frac{1}{2}$$ or $$\frac{1}{n}$$ scaling factor for convenience, which simply scales the gradient by a constant and can be absorbed into the learning rate $$\varepsilon$$.)

Let $$C_k = \{i : r_{ik} = 1\}$$ denote the set of indices of points assigned to cluster $$k$$. Holding the assignments $$r_{ik}$$ fixed during the centroid-update step, compute the partial derivative with respect to each coordinate $$\mu_{kj}$$ of $$\mu_k$$ using the chain rule:

$$\frac{\partial}{\partial \mu_{kj}} \left[\sum_{m=1}^{d} (x_{im} - \mu_{km})^2\right] = 2(x_{ij} - \mu_{kj})(-1) = -2(x_{ij} - \mu_{kj})$$

Stacking all $$d$$ coordinates back into a vector gives the gradient of $$J$$ with respect to $$\mu_k$$:

$$\nabla_{\mu_k} J = \sum_{i=1}^{n} r_{ik} \nabla_{\mu_k} \|x_i - \mu_k\|_2^2 = -2 \sum_{i \in C_k} (x_i - \mu_k)$$

_(Geometric intuition:_ $$x_i - \mu_k$$ _is the vector pointing **from** centroid_ $$\mu_k$$ _**toward** data point_ $$x_i$$_, so moving in the negative gradient direction_ $$-\nabla_{\mu_k} J$$ _pulls_ $$\mu_k$$ _closer to the points in its cluster.)_

**2. Batch Gradient Descent (BGD) Update**

In batch gradient descent, we compute the gradient over all $$n$$ points (equivalently, all points currently in $$C_k$$) and take a step in the negative gradient direction:

$$\mu_k^{(t+1)} = \mu_k^{(t)} - \varepsilon \nabla_{\mu_k} J = \mu_k^{(t)} + 2\varepsilon \sum_{i \in C_k} \big(x_i - \mu_k^{(t)}\big)$$

_Note:_ If the loss is written with a $$\frac{1}{2}$$ factor, $$J = \frac{1}{2}\sum_{i=1}^n \sum_{k=1}^K r_{ik}\|x_i - \mu_k\|_2^2$$, the factor of $$2$$ cancels and the update becomes $$\mu_k^{(t+1)} = \mu_k^{(t)} + \varepsilon \sum_{i \in C_k} (x_i - \mu_k^{(t)})$$. Furthermore, setting $$\nabla_{\mu_k} J = 0$$ gives the standard closed-form Lloyd's update $$\mu_k = \frac{1}{|C_k|}\sum_{i \in C_k} x_i$$, which is equivalent to one BGD step with exact step size $$\varepsilon = \frac{1}{2|C_k|}$$.

**3. Stochastic Gradient Descent (SGD) Update**

In stochastic gradient descent, we pick a single data point $$x_i$$ at each iteration with per-sample loss:

$$J_i = \sum_{j=1}^{K} r_{ij} \|x_i - \mu_j\|_2^2$$

Only the centroid of the cluster $$k$$ to which $$x_i$$ is assigned ($$r_{ik} = 1$$) has a non-zero gradient:

$$\nabla_{\mu_k} J_i = -2(x_i - \mu_k)$$

Thus, for the assigned cluster $$k$$, the SGD update is:

$$\mu_k^{(t+1)} = \mu_k^{(t)} - \varepsilon \nabla_{\mu_k} J_i = \mu_k^{(t)} + 2\varepsilon \big(x_i - \mu_k^{(t)}\big)$$

while all other centroids $$\mu_j$$ ($$j \neq k$$) remain unchanged. (Under the $$\frac{1}{2}$$-scaled loss, this is $$\mu_k^{(t+1)} = \mu_k^{(t)} + \varepsilon(x_i - \mu_k^{(t)})$$. In online/sequential K-means, setting $$\varepsilon_t = \frac{1}{2 n_k}$$ where $$n_k$$ is the cumulative count of points assigned to cluster $$k$$ keeps $$\mu_k$$ equal to the exact running mean.)

</details>

<details>

<summary>[FACEBOOK] Choosing k in K-Means Clustering</summary>

When running K-Means clustering on an unlabeled dataset, how do you decide on the right number of clusters $$k$$?

**Answer**

Since clustering has no ground-truth labels to cross-validate against directly, picking $$k$$ combines **quantitative diagnostics**, **cluster stability**, and **business/domain sanity checks**:

**1. The Elbow Method (WCSS / Inertia Curve)**

* Train K-Means for a range of $$k$$ values (e.g., $$k = 1, \dots, 15$$) and plot the **Within-Cluster Sum of Squares (WCSS)**: $$\text{WCSS}(k) = \sum_{j=1}^{k} \sum_{x_i \in C_j} \|x_i - \mu_j\|_2^2$$
* Because adding more centroids _always_ shrinks WCSS monotonically (all the way down to $$0$$ at $$k = n$$), look for the **elbow**—the inflection point where the curve shifts from a steep drop to a flat plateau, signaling diminishing returns.
* _Limitation:_ Real noisy datasets often produce a smooth curve with no obvious kink, making the elbow subjective.

**2. Silhouette Analysis**

* For each observation $$i$$, compute its silhouette coefficient: $$s(i) = \frac{b(i) - a(i)}{\max\big(a(i),\, b(i)\big)}$$ where $$a(i)$$ is the average distance from $$i$$ to points in the **same** cluster (cohesion) and $$b(i)$$ is the average distance to points in the **nearest other** cluster (separation).
* Values near $$+1$$ indicate tight, well-separated clusters; values near $$0$$ signal overlapping boundaries; values $$< 0$$ suggest misassigned points. Choose the $$k$$ that maximizes the mean silhouette score (while inspecting per-cluster silhouette widths so no cluster is degenerate).
* _Caveat:_ Computing pairwise distances costs $$\mathcal{O}(n^2)$$, so compute on a stratified/random sample if $$n$$ is large.

**3. The Gap Statistic (Checking Against Random Uniform Noise)**

* Compare $$\log(\text{WCSS}_k)$$ on your data to the expected $$\log(\text{WCSS}_k^*)$$ generated from $$B$$ uniform random reference datasets spanning the same bounding box: $$\text{Gap}(k) = \mathbb{E}^*\big[\log W_k^*\big] - \log W_k$$
* Pick the smallest $$k$$ such that $$\text{Gap}(k) \ge \text{Gap}(k+1) - s_{k+1}$$. Bonus: unlike Elbow or Silhouette, the Gap statistic works for $$k = 1$$ too, catching when your data has no meaningful clusters at all!

**4. Stability, Interpretability & Business Intuition**

* **Cluster stability:** Subsample or bootstrap the data multiple times—does a given $$k$$ consistently rediscover the same clusters?
* **Domain & product constraints:** If a marketing team can only tailor 4–5 customer personas, $$k = 47$$ is mathematically cute and operationally useless! Always profile cluster centroids/feature distributions and confirm each segment makes actionable domain sense.

</details>

<details>

<summary>[STRIPE] Gaussian Mixture Models (GMM) for Fraud &#x26; Anomaly Detection</summary>

Suppose you use a Gaussian Mixture Model (GMM) with $$K$$ latent components to model incoming payment transactions for anomaly/fraud detection. Write down the model setup, posterior cluster responsibilities, and log-likelihood, and explain how you would flag a new transaction as potentially fraudulent.

**Answer**

Think of a GMM as soft, probabilistic clustering: instead of forcing every point into one rigid box like K-means, each transaction is assumed to come from one of $$K$$ multivariate Gaussian "behavioral profiles" (for instance, everyday groceries, SaaS subscriptions, travel purchases).

**1. Generative Model Setup & Likelihood**

Let $$\pi_k$$ be the mixing weight of cluster $$k$$ (with $$\pi_k \ge 0$$ and $$\sum_{k=1}^{K} \pi_k = 1$$), $$\mu_k \in \mathbb{R}^d$$ its mean vector, and $$\Sigma_k \in \mathbb{R}^{d \times d}$$ its covariance matrix. The probability density of an observation $$x \in \mathbb{R}^d$$ is the weighted sum of all $$K$$ Gaussian components:

$$p(x \mid \theta) = \sum_{k=1}^{K} \pi_k \,\mathcal{N}(x \mid \mu_k, \Sigma_k)$$

For $$N$$ i.i.d. transactions $$X = \{x_1, \dots, x_N\}$$, taking the logarithm turns the product of densities into a sum (much nicer to optimize and numerically stable!):

$$\log p(X \mid \theta) = \sum_{i=1}^{N} \log \left(\sum_{k=1}^{K} \pi_k \,\mathcal{N}(x_i \mid \mu_k, \Sigma_k)\right)$$

**2. Posterior Responsibilities (The E-Step)**

Using Bayes' rule, the posterior probability that transaction $$x_i$$ belongs to component $$k$$—known as the **responsibility** $$\gamma_{ik}$$—is:

$$\gamma_{ik} = P(z_i = k \mid x_i, \theta) = \frac{\pi_k \,\mathcal{N}(x_i \mid \mu_k, \Sigma_k)}{\sum_{j=1}^{K} \pi_j \,\mathcal{N}(x_i \mid \mu_j, \Sigma_j)}$$

Because there is no closed-form solution when summing inside a logarithm, parameters $$\theta = \{\pi_k, \mu_k, \Sigma_k\}_{k=1}^K$$ are learned iteratively via **Expectation–Maximization (EM)**: compute responsibilities $$\gamma_{ik}$$ (E-step), then update $$\pi_k$$, $$\mu_k$$, and $$\Sigma_k$$ using weighted averages under $$\gamma_{ik}$$ (M-step) until log-likelihood converges.

**3. Flagging a New Transaction as Fraud**

1. **Compute mixture density (or log-density):** Evaluate $$s_{\text{new}} = \log p(x_{\text{new}} \mid \hat{\theta})$$ using the fitted GMM.
2. **Threshold low-density anomalies:** Normal transactions sit comfortably inside one of the $$K$$ Gaussian regions (high density). Suspicious transactions fall far in the tails of _every_ component (very negative log-likelihood). Flag transactions where $$\log p(x_{\text{new}} \mid \hat{\theta}) < \tau$$, choosing $$\tau$$ from a validation percentile (e.g., bottom $$1\%$$) or precision–recall / manual-review capacity trade-offs!
3. _(Practical safeguard):_ Standardize features first, add small diagonal regularization ($$\Sigma_k + \epsilon I$$) so rare clusters don't collapse to singular matrices, and monitor whether "rare" actually means a legitimate VIP purchase rather than fraud!

</details>

---

## Related Chapters

* [Dimensionality Reduction & PCA](dimensionality-reduction.md)
* [Anomaly Detection](anomaly-detection.md)
* [Feature Scaling](../model-building/data/scaling.md)
