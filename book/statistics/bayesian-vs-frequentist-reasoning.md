---
description: "Compare Bayesian vs. frequentist statistics for DS interviews: priors, posteriors, credible vs. confidence intervals, p-values, and A/B testing."
---

# Bayesian vs Frequentist Reasoning

Bayesian statistics concerns itself with trying to represent your beliefs in a DeFinetti consistent manner, simply put - you want a logically rigorous way of describing your initial (prior) belief and the update in your belief as you observe new data (thus creating posterior belief).

Frequentist statistics concerns itself with methods that have **long run** guarantees.

E.g., _If a person shoots bullseye of the target 9 times, the frequentist approach predicts that 10th shot will also be bullseye. Whereas, as a human we are prone to making some error. The Bayesian approach will take this prior behavior into account. It will not predict 1 as the probability of hitting bullseye in 10th shot. It will take into account prior shots in similar situations and predict accordingly._

_In case of Web data, if a person has liked something 9 times, frequentist will predict that the person will like it 10th time as well. Whereas, Bayesian approach knows that humans can get bored. Liking something 9 times does not guarantee that it will be liked 10th time as well._

## Questions

<details>

<summary>[GOOGLE] Frequentist vs. Bayesian Statistics and Confidence vs. Credible Intervals</summary>

Contrast Frequentist and Bayesian inference in terms of how they treat parameters, uncertainty intervals (Confidence Interval vs. Credible Interval), and decision-making under small sample sizes.

**Answer**

| Dimension | Frequentist Inference | Bayesian Inference |
| :--- | :--- | :--- |
| **View of Parameter $$\theta$$** | Unknown, **fixed constant**; randomness lives only in repeated sampling of data $$X$$. | **Random variable** described by a probability distribution $$P(\theta)$$. |
| **Inference Engine** | Maximize likelihood $$P(X \mid \theta)$$; evaluate tail probabilities (p-values) under $$H_0$$. | Update **prior** $$P(\theta)$$ with **likelihood** $$P(X \mid \theta)$$ via Bayes' theorem: $$P(\theta \mid X) = \frac{P(X \mid \theta) P(\theta)}{P(X)}$$. |
| **95% Interval Meaning** | **Confidence Interval (CI):** Under infinite repetitions of the experiment, 95% of constructed intervals cover the true fixed $$\theta$$. | **Credible Interval (CrI):** Given observed data $$X$$ and the prior, there is a 95% posterior probability that $$\theta$$ lies inside the interval. |
| **Small Sample Behavior** | Unstable estimates (e.g., 2/2 clicks $$\implies \hat{p} = 1.0$$). | Regularized naturally by the prior (empirical Bayes / shrinkage toward baseline). |

</details>

<details>

<summary>[META] Probability vs. Likelihood (and Why Likelihood Doesn't Sum to 1)</summary>

Explain the mathematical difference between **probability** and **likelihood**. Does the likelihood function integrate (or sum) to 1 over the parameter space?

**Answer**

Both use the same expression $$f(x \mid \theta)$$, but **what is held fixed vs. varied** flips completely:

* **Probability $$P(X = x \mid \theta)$$:** Parameter $$\theta$$ is **fixed**; $$x$$ varies over possible data outcomes. It measures how plausible an outcome is under a known model and **always sums/integrates to 1** over $$x$$: $$\int P(x \mid \theta)\,dx = 1$$.
* **Likelihood $$\mathcal{L}(\theta \mid X = x) = P(X = x \mid \theta)$$:** Observed data $$x$$ is **fixed**; parameter $$\theta$$ varies over hypotheses. It measures how well each parameter value explains the fixed dataset we actually observed.

**Does Likelihood Sum/Integrate to 1 Over $$\theta$$?**

**No!** For example, if we flip a coin once and observe Heads ($$x = H$$), the likelihood as a function of bias $$p \in [0, 1]$$ is $$\mathcal{L}(p \mid H) = p$$. Integrating over $$p$$ gives:

$$\int_0^1 p\,dp = \frac{1}{2} \neq 1$$

Because $$\mathcal{L}(\theta \mid x)$$ is not a probability distribution over $$\theta$$, only **ratios** of likelihoods (or turning likelihood into a posterior via Bayes' rule with a prior and evidence normalizer $$P(x)$$) yield valid probabilities over $$\theta$$.

</details>

<details>

<summary>[STRIPE] MLE vs. MAP vs. Method of Moments (and When MLE Fails)</summary>

Compare Maximum Likelihood Estimation (MLE), Maximum A Posteriori (MAP), and the Method of Moments (MoM). Give a concrete example where MLE does not exist or severely overfits.

**Answer**

1. **Method of Moments (MoM):** Equates sample moments ($$\frac{1}{n}\sum X_i^k$$) to theoretical population moments ($$\mathbb{E}[X^k \mid \theta]$$) and solves algebraically. Fast and requires no likelihood optimization, though generally less statistically efficient (higher variance) than MLE.
2. **Maximum Likelihood Estimation (MLE):** Picks $$\hat{\theta}_{\text{MLE}} = \arg\max_\theta \sum_{i=1}^n \log P(x_i \mid \theta)$$. Asymptotically unbiased and minimum-variance (achieves the Cramér–Rao bound under regularity conditions).
3. **Maximum A Posteriori (MAP):** Picks the posterior mode:

$$\hat{\theta}_{\text{MAP}} = \arg\max_\theta \Big[\sum_{i=1}^n \log P(x_i \mid \theta) + \log P(\theta)\Big]$$

   Notice the extra $$\log P(\theta)$$ term acts identically to **regularization**! A zero-mean Gaussian prior yields **L2 (Ridge)** regularization; a Laplace prior yields **L1 (Lasso)** regularization.

**When MLE Fails or Overfits:**

* **Extreme Small Samples:** Flipping a coin 3 times and getting `HHH` gives $$\hat{p}_{\text{MLE}} = 1.0$$ (predicting Tails is impossible!). MAP with a $$\text{Beta}(2, 2)$$ prior shrinks this sensibly to $$\frac{3 + 1}{3 + 2} = 0.8$$.
* **Unbounded Likelihoods (Gaussian Mixture Models):** In a GMM, if one Gaussian component collapses its mean onto a single data point ($$\mu_k = x_i$$) and sends $$\sigma_k \to 0$$, the likelihood shoots to **$$+\infty$$**, so global MLE does not exist without variance regularization or MAP priors!

</details>

<details>

<summary>[CITADEL] Conjugate Priors and Beta-Binomial Updating Walkthrough</summary>

What is a conjugate prior, why is it mathematically convenient in Bayesian online experiments, and how do you update a Beta prior with observed conversion data?

**Answer**

A prior distribution $$P(\theta)$$ is **conjugate** to a likelihood $$P(X \mid \theta)$$ if the resulting posterior $$P(\theta \mid X)$$ belongs to the **same parametric family** as the prior—giving a closed-form analytical update without MCMC or numerical integration.

**Worked Beta-Binomial Example (Ad CTR Estimation):**

Suppose a new ad's true click-through rate is $$\theta \in [0, 1]$$, modeled with a **Beta prior** $$\theta \sim \text{Beta}(\alpha_0, \beta_0)$$ (where $$\alpha_0, \beta_0$$ act as pseudo-counts of prior clicks and non-clicks):

$$P(\theta) \propto \theta^{\alpha_0 - 1}(1 - \theta)^{\beta_0 - 1}$$

If we observe $$k$$ clicks out of $$n$$ impressions (Binomial likelihood $$\propto \theta^k (1 - \theta)^{n - k}$$), multiplying prior $$\times$$ likelihood gives:

$$P(\theta \mid k, n) \propto \theta^{(\alpha_0 + k) - 1}(1 - \theta)^{(\beta_0 + n - k) - 1} \implies \theta \mid k, n \sim \text{Beta}(\alpha_0 + k,\; \beta_0 + n - k)$$

* *Numerical example:* Start with prior $$\text{Beta}(2, 98)$$ (mean $$2\%$$ CTR, equivalent weight of 100 historical impressions). Observe $$k = 5$$ clicks in $$n = 50$$ impressions.
* *Posterior:* $$\text{Beta}(2 + 5,\; 98 + 45) = \text{Beta}(7, 143)$$, yielding posterior mean $$\frac{7}{7 + 143} \approx 4.67\%$$ (smoothly shrunk between the 2% prior and noisy 10% sample rate).

</details>

---

## Related Chapters

* [Probability Basics](probability-basics.md)
* [Hypothesis Testing](hypothesis-testing.md)
* [A/B Testing](a-b-test.md)
