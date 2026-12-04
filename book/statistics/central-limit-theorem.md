---
description: >-
  The theorem gives us the ability to quantify the likelihood that our sample
  will deviate from the population without having to take any new sample to
  compare it with.
---

# Central Limit Theorem

## Sampling distribution

Let's start with an example, suppose from the SAT math scores

* You take a sample of $$10$$ random students from a population of $$100$$. You might get a mean of $$502$$ for that sample.
* Then, you do it again with a new sample of $$10$$ students. You might get a mean of $$480$$ this time.
* Then, you do it again. And again. And again...... and get the following means for each of those three new samples of $$10$$ people: $$550$$, $$517$$, $$472$$

<figure><img src="../.gitbook/assets/image8 (1).png" alt="Sampling distribution diagram in Central Limit Theorem"><figcaption></figcaption></figure>

The sampling distribution, which is basically the distribution of sample means of a population, has some interesting properties which are collectively called the **central limit theorem**, _which states that no matter how the original population is distributed, the sampling distribution will follow these three properties_ –

* Sampling Distribution’s Mean $$(\mu_{\bar{x}}) =$$ Population Mean $$(\mu)$$
* Sampling Distribution’s Standard Deviation (Standard Error) $$= \sigma\sqrt{n}$$, where $$\sigma$$ is the population’s standard deviation and $$n$$ is the sample size
* For $$n > 30$$, the sampling distribution becomes a normal distribution. Strongly skewed distributions can require larger sample sizes.

To prove the thrid point let's take a uniform distribution, in the image below $$500,000$$ times for each sample size $$(5, 20, 40)$$ have been drawn and their mean plotted. We’d expect the average to be $$(1 + 2 + 3 + 4 + 5 + 6 / 6 = 3.5)$$. The sampling distributions of the means center on this value. Just as the central limit theorem predicts, as we increase the sample size, the sampling distributions more closely approximate a normal distribution and have a tighter spread of values.

<figure><img src="../.gitbook/assets/image9.png" alt="Sampling distribution diagram in Central Limit Theorem"><figcaption></figcaption></figure>

### Confidence Interval <a href="#what_is_confidence_interval" id="what_is_confidence_interval"></a>

([Source](https://www.simplilearn.com/tutorials/data-analytics-tutorial/confidence-intervals-in-statistics))

A confidence interval shows the probability that a parameter will fall between a pair of values around the mean. Confidence intervals show the degree of uncertainty or certainty in a sampling method. They are constructed using confidence levels of 95% or 99%.

<figure><img src="../.gitbook/assets/image (35).png" alt="Confidence Interval diagram in Central Limit Theorem"><figcaption></figcaption></figure>

The formula for CI is given by: (_mean – (z\* (std\_dev/sqrt(n))_

#### Calculating A Confidence Interval <a href="#calculating_a_confidence_interval" id="calculating_a_confidence_interval"></a>

Imagine a group of researchers who are trying to decide whether or not the oranges produced on a certain farm are large enough to be sold to a potential grocery chain. This will serve as an example of how to compute a confidence interval.

#### Step 1: Determine the sample size (n).

46 oranges are chosen at random by the researchers from farm trees. Consequently, n is 46.

#### Step 2: Determine the samples' means (x).

The researchers next determine the sample's mean weight, which comes out to be 86 grammes.

X = 86.

#### Step 3: Determine the standard deviation (s).

Although utilising the population-wide standard deviation is ideal, this data is frequently unavailable to researchers. If this is the case, the researchers should apply the sample's determined standard deviation.

Let's assume, for our example, that the researchers have chosen to compute the standard deviation from their sample. They get a 6.2-gramme standard deviation.

S = 6.2.

#### Step 4: Determine the confidence interval

In ordinary market research studies, 95% and 99% are the most popular selection for confidence intervals. For this example, let's assume that the researchers employ a 95% confidence interval.

#### Step 5: Find the Z value for the chosen confidence interval

The researchers would subsequently use the following table to establish their Z value:

Confidence Interval Z

80% 1.282

85% 1.440

90% 1.645

95% 1.960

99% 2.576

99.5% 2.807

99.9% 3.291

#### Step 6: Calculate the following formula

The next step would be for the researchers to enter their known values into the formula. Following our example, this formula would look like this:

86 ± 1.960 (6.2/6.782). This calculation yields a value of 86±1.79, which the researchers use as their confidence interval.

#### Step 7: Come to a decision.

According to the study's findings, the real mean of the larger population of oranges is probably (with a 95% confidence level) between 84.21 grammes and 87.79 grammes.

## Questions

<details>

<summary>[GOOGLE] Conditions for the Central Limit Theorem and When It Fails</summary>

What conditions must hold for the Central Limit Theorem (CLT) to apply, and give concrete real-world examples where the CLT fails even with very large $$n$$.

**Answer**

For i.i.d. random variables $$X_1, \dots, X_n$$ with finite mean $$\mu = \mathbb{E}[X_i]$$ and **finite, positive variance** $$0 < \sigma^2 = \text{Var}(X_i) < \infty$$, the standardized sample mean converges in distribution to $$\mathcal{N}(0, 1)$$:

$$\frac{\bar{X}_n - \mu}{\sigma / \sqrt{n}} \xrightarrow{d} \mathcal{N}(0, 1)$$

**When the CLT Breaks Down:**

1. **Infinite Variance / Extreme Heavy Tails:** If $$X_i$$ follows a **Cauchy distribution** or a **Pareto distribution** with tail exponent $$\alpha \le 2$$ (e.g., certain financial crash returns, extreme viral views, or city sizes), $$\text{Var}(X_i) = \infty$$. Averaging never converges to a Gaussian (Cauchy sample mean has the *exact same* distribution as a single sample regardless of $$n$$!).
2. **Strong Temporal / Spatial Dependence:** Autocorrelated time series (random walks, trending stocks) or clustered social-network users violate independence; effective sample size $$n_{\text{eff}}$$ is far smaller than raw row count $$n$$.
3. **Highly Skewed Data with Insufficient $$n$$:** For heavily right-skewed metrics (revenue per visitor with 99% zeros and 1% whales), $$n = 30$$ is nowhere near enough—skewness leaks into $$\bar{X}$$ until $$n$$ reaches thousands or tens of thousands.

</details>

<details>

<summary>[FACEBOOK] Law of Large Numbers vs. CLT (Small-Sample Variance Paradox)</summary>

A nationwide health study finds that the counties with the **lowest** kidney cancer rates in the U.S. are mostly sparsely populated rural counties (under 5,000 residents)—and paradoxically, the counties with the **highest** rates are *also* mostly small rural counties! Explain this mathematically using sampling variance.

**Answer**

This is a classic illustration of how **sample size controls estimator variance** (while the **Law of Large Numbers** ensures large samples converge tightly around the true underlying mean $$\mu$$).

Suppose every county shares the same true underlying cancer incidence $$p$$, and county $$i$$ has population $$n_i$$. The observed rate $$\hat{p}_i$$ has variance:

$$\text{Var}(\hat{p}_i) = \frac{p(1 - p)}{n_i}, \qquad \text{SE}(\hat{p}_i) = \sqrt{\frac{p(1 - p)}{n_i}}$$

* **Large cities ($$n_i = 1,000,000$$):** Standard error is tiny, so $$\hat{p}_i$$ hugs the true national average $$p$$ closely—they almost never land at extreme highs or extreme lows.
* **Small rural counties ($$n_i = 2,000$$):** Standard error is $$\sqrt{500} \approx 22\times$$ larger! Pure binomial noise creates huge swings: getting 0 cases puts a small county at the very bottom (lowest rate), while getting 2 unlucky extra cases shoots another small county to the very top (highest rate).

**Lesson for Data Scientists:** Never rank conversion rates, defect rates, or ratings by raw sample mean when group sizes vary—apply **Empirical Bayes shrinkage** or **Wilson score lower bounds**!

</details>

<details>

<summary>[LYFT] Confidence Interval vs. Prediction Interval</summary>

What is the difference between a 95% **Confidence Interval** for the mean and a 95% **Prediction Interval** for a future observation, and how do their widths behave as sample size $$n \to \infty$$?

**Answer**

Suppose we observe $$n$$ samples from $$\mathcal{N}(\mu, \sigma^2)$$ (with sample mean $$\bar{x}$$ and sample SD $$s$$):

1. **95% Confidence Interval (Uncertainty in the Population Mean $$\mu$$):**

$$\bar{x} \pm t_{n-1,\, 0.975} \cdot \frac{s}{\sqrt{n}}$$

   * Captures uncertainty about the **average** value $$\mu$$.
   * **As $$n \to \infty$$:** Width shrinks to **0** (because $$\frac{s}{\sqrt{n}} \to 0$$).
2. **95% Prediction Interval (Uncertainty in a Single New Observation $$X_{\text{new}}$$):**

$$\bar{x} \pm t_{n-1,\, 0.975} \cdot s \sqrt{1 + \frac{1}{n}}$$

   * Captures **both** parameter estimation uncertainty ($$\frac{1}{n}$$) **and** irreducible individual noise ($$1$$) in $$X_{\text{new}}$$.
   * **As $$n \to \infty$$:** Always **wider** than the CI, and converges to a **non-zero** width ($$\approx \mu \pm 1.96\sigma$$) because even knowing $$\mu$$ perfectly cannot eliminate natural observation-to-observation spread!

</details>

<details>

<summary>[ELECTION POLLING] Confidence Interval & Required Sample Size Calculation</summary>

You are running for office. In a random poll of $$n = 100$$ voters, $$60$$ plan to vote for you ($$\hat{p} = 0.60$$). At 95% confidence, can you be confident you will win (true share $$> 50\%$$)? How many voters would you need to poll to achieve a margin of error of $$\pm 3\%$$?

**Answer**

**1. Check the 95% Confidence Interval for $$n = 100, \hat{p} = 0.60$$:**

Compute the standard error of the sample proportion:

$$\text{SE}(\hat{p}) = \sqrt{\frac{\hat{p}(1 - \hat{p})}{n}} = \sqrt{\frac{0.60 \times 0.40}{100}} = \sqrt{0.0024} \approx 0.0490$$

With $$z_{0.975} = 1.96$$:

$$\text{CI}_{95\%} = 0.60 \pm 1.96(0.0490) = 0.60 \pm 0.096 = [0.504,\; 0.696]$$

* Technically, the entire 95% CI lies just barely above `0.50` (one-sided $$z = \frac{0.60 - 0.50}{\sqrt{0.25/100}} = 2.00 \implies p \approx 0.023$$), so under an ideal simple random sample it reaches statistical significance—**but** the lower bound `50.4%` sits on a razor's edge, and real-world polling non-response or turnout bias easily exceeds `0.4%`, so you should not celebrate yet!

**2. Sample Size for Margin of Error $$E = 0.03$$ (Conservative Worst-Case $$p = 0.50$$):**

$$n = \frac{z_{0.975}^2 \cdot p(1 - p)}{E^2} = \frac{1.96^2 \times 0.25}{0.03^2} = \frac{0.9604}{0.0009} \approx 1,068\text{ voters}$$

</details>

---

## Related Chapters

* [Probability Basics](probability-basics.md)
* [Probability Distributions](probability-distribution.md)
* [Hypothesis Testing](hypothesis-testing.md)
* [A/B Testing](a-b-test.md)
