---
description: >-
  Knowing the distribution of data helps us better model the world around us. It
  helps us to determine the likeliness of various outcomes or make an estimate
  of the variability of an occurrence.
---

# Probability Distribution

## Random Variable

**Random Variable maps the outcome of sample space into real numbers.**

Example: How many heads when we toss 3 coins?

$$X$$ could be $$0, 1, 2$$ or $$3$$ randomly, and they might each have a different probability. $$X$$ **= "The number of Heads" is the Random Variable.**

In this case, there could be 0 Heads (if all the coins land Tails up), 1 Head, 2 Heads or 3 Heads. So, the Sample Space = $${0, 1, 2, 3}$$ But this time the outcomes are NOT all equally likely. The three coins can land in eight possible ways:

Looking at the table we see just 1 case of Three Heads, but 3 cases of Two Heads, 3 cases of One Head, and 1 case of Zero Heads. So:

* $$P(X = 3) = 1/8 = {HHH}$$
* $$P(X = 2) = 3/8 = {HHT,HTH,THH}$$
* $$P(X = 1) = 3/8 = {TTH,THT,TTH}$$
* $$P(X = 0) = 1/8 = {TTT}$$

And this is what becomes the **probability distribution.**

<figure><img src="../.gitbook/assets/image2 (4).png" alt=""><figcaption></figcaption></figure>

**Frequency distribution** comes from actually doing the experiment $$n$$ number of times as $$n->\infty$$ the shape comes closer and closer to the Probability distribution

Now the probability distribution can be of $$2$$ types, **discrete and continuous**. An example of Discrete is shown above.

* When we use a probability function to describe a discrete probability distribution, we call it a **probability mass function (PMF)**. The probability mass function, $$f$$, just returns the probability of the outcome. Therefore, the probability of rolling a $$3$$ is $$f(3) = 1/6$$.
* When we use a probability function to describe a continuous probability distribution, we call it a **probability density function (PDF)**.

Now depending on the problem type one can choose the corresponding distribution and find the probability for some value of the random variable.

## Types of Distribution

Some common types of probability distribution are as follows:

<figure><img src="../.gitbook/assets/image3 (4).png" alt=""><figcaption><p>Types of Probability Distribution</p></figcaption></figure>

## Normal (Gaussian) Distribution

The normal distribution is the most important probability distribution in statistics because it fits many natural phenomena. For example, heights, blood pressure, measurement error, and IQ scores follow the normal distribution.

Despite the different shapes, all forms of the normal distribution have the following characteristic properties.

* They’re all symmetric. The normal distribution cannot model skewed distributions.
* The mean, median, and mode are all equal.
* Half of the population is less than the mean and half is greater than the mean.
* The Empirical Rule, which describes the percentage of the data that fall within specific numbers of standard deviations from the mean for bell-shaped curves.

| Mean +/- standard deviations | Percentage of data contained |
| ---------------------------- | ---------------------------- |
| 1                            | 68%                          |
| 2                            | 95%                          |
| 3                            | 99.7%                        |

{% embed url="https://media.licdn.com/dms/document/media/D561FAQEhP422gUwoXA/feedshare-document-pdf-analyzed/0/1691029309693?e=1695859200&t=kQbuxjFthLaefzSxbieXPgK1FVGR6IsboKub-kyAUM8&v=beta" %}
Thanks to[ Reza Bagheri](https://www.linkedin.com/in/reza-bagheri-71882a76/)
{% endembed %}

## Measures to understand a distribution:

There are 3 variety of measures, required to understand a distribution:

* Measure of Central tendency
* Measure of dispersion
* Measure to describe shape of curve

### Measure of Central Tendency

Measures of central tendencies are measures, which help you describe a population, through a single metric. For example, if you were to compare Saving habits of people across various nations, you will compare average Savings rate in each of these nations. Following are the measures of central tendency:

* **Mean:** or the average
* **Median:** the value, which divides the population in two half
* **Mode:** the most frequent value in a population

<figure><img src="../.gitbook/assets/image4 (5).png" alt=""><figcaption></figcaption></figure>

### Measure of Dispersion

Measures of dispersion reveal how is the population distributed around the measures of central tendency.

* **Range:** Difference in the maximum and minimum value in the population
* **Quartiles:** Values, which divide the population in 4 equal subsets (typically referred to as first quartile, second quartile and third quartile)
* **Inter-quartile range:** The difference in third quartile (Q3) and first quartile (Q1). By definition of quartiles, 50% of the population lies in the inter-quartile range.
* **Variance:** The average of the squared differences from the Mean.
* **Standard Deviation:** is square root of Variance

<figure><img src="../.gitbook/assets/image5 (4).png" alt=""><figcaption><p>2 Distribution with different standard deviation</p></figcaption></figure>

### Measure to describe shape of distribution

* **Skewness:** Skewness is a measure of the asymmetry. Negatively skewed curve has a long left tail and vice versa.
* **Kurtosis:** Kurtosis is a measure of the “peaked ness”. Distributions with higher peaks have positive kurtosis and vice-versa

<figure><img src="../.gitbook/assets/image6 (2).png" alt=""><figcaption></figcaption></figure>

### Box Plots

Box plots are one of the easiest and most intuitive way to understand distributions. They show mean, median, quartiles and Outliers on single plot.

<figure><img src="../.gitbook/assets/image7 (3).png" alt=""><figcaption></figcaption></figure>

## Unbiased Estimator

An unbiased estimator is an accurate statistic that’s used to approximate a population parameter. “Accurate” in this sense means that it’s neither an overestimate nor an underestimate. If an overestimate or underestimate does happen, the mean of the difference is called a “bias.” That’s just saying if the estimator (i.e., the sample mean) equals the parameter (i.e., the population mean), then it’s an unbiased estimator.

## Maximum Likelihood Estimation (MLE)

**Reference:** [Discussion](https://stats.stackexchange.com/questions/112451/maximum-likelihood-estimation-mle-in-layman-terms), [Explanation](https://www.kdnuggets.com/2019/11/probability-learning-maximum-likelihood.html), [Implementation](https://analyticsindiamag.com/maximum-likelihood-estimation-python-guide/)

Say you have some data. Say you're willing to assume that the data comes from some distribution -- perhaps Gaussian. There are an infinite number of different Gaussians that the data could have come from (which correspond to the combination of the infinite number of means and variances that a Gaussian distribution can have). MLE will pick the Gaussian (i.e., the mean and variance) that is "most consistent" with your data (the precise meaning of consistent is explained below).

So, say you've got a data set of $$y={−1,3,7}$$. The most consistent Gaussian from which that data could have come has a mean of $$3$$ and a variance of $$32/3$$. It could have been sampled from some other Gaussian. But one with a mean of $$3$$ and variance of $$32/3$$ is most consistent with the data in the following sense: the probability of getting the particular $$y$$ values you observed is greater with this choice of mean and variance, than it is with any other choice.

Will show the calculation step by step:

We have a dataset: $$y = \{-1, 3, 7\}$$

Assuming the data follows a normal distribution $$\mathcal{N}(\mu, \sigma^2)$$, the likelihood function is:

$$
L(\mu, \sigma^2) = \prod_{i=1}^{n} \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{(y_i - \mu)^2}{2\sigma^2}\right)
$$

Taking the **log-likelihood**:

$$
\log L(\mu, \sigma^2) = -\frac{n}{2} \log (2\pi \sigma^2) - \frac{1}{2\sigma^2} \sum_{i=1}^{n} (y_i - \mu)^2
$$

The MLE for the mean of a Gaussian is the **sample mean**:

$$
\hat{\mu} = \frac{1}{n} \sum_{i=1}^{n} y_i
$$

Substituting the values: $$\hat{\mu} = \frac{-1 + 3 + 7}{3} = \frac{9}{3} = 3$$

The MLE for variance is: $$\hat{\sigma}^2 = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{\mu})^2$$&#x20;

Substituting the values: $$\hat{\sigma}^2 = \frac{( -1 - 3)^2 + (3 - 3)^2 + (7 - 3)^2}{3}$$

However, if the **population variance formula** was used instead of the true MLE formula: $$\hat{\sigma}^2 = \frac{1}{n-1} \sum_{i=1}^{n} (y_i - \hat{\mu})^2$$ $$= \frac{32}{2} = 16$$

This would be the **unbiased variance estimator**, not the true MLE.

Maximum Likelihood Estimation can be applied to both regression and classification problems.

## Questions

<details>

<summary>[LIME] Example of unbiased estimator</summary>

What is an unbiased estimator and can you provide an example for a layman to understand?

**Answer**

One famous example of an unrepresentative sample is the literary digest voter survey, which predicted Alfred Landon would win the 1936 presidential election. The survey was biased, as it failed to include a representative sample of low income voters who were more likely to be democrat and vote for Theodore Roosevelt.

If the sampling had been done correctly then the estimator would have been unbiased as it would match with the actual output from the population, which was win for Theodore Roosevelt.

</details>

<details>

<summary>[GOOGLE] Median of Uniform Distribution</summary>

Given 3 i.i.d. variables from an uniform distribution of $$0$$ to $$4$$, what’s the chance the median is greater than $$3$$?

**Answer**

This will only be possible if atleast $$2$$ random variables are greater than $$3$$.

$$P(M>3) = P(GGL) + P(GLG) + P(LGG) + P(GGG) = 3 * (1/4)^2 * 3/4 + (1/4)^3 = 5/32$$ where, $$G$$ stands for probability of number $$> 3$$ which is probability of it being $$4$$ out of $$1,2,3,4 = 1/4$$; $$L$$ for probability of number $$< 3$$ which is probability of it being $$1,2,3$$ out of $$1,2,3,4 = 3/4$$

</details>

<details>

<summary>[SPOTIFY] MLE of Uniform Distribution</summary>

Suppose you draw n samples from a uniform distribution U(a, b). What is the MLE estimate of a and b?

**Answer**

_Solution recieved from the community via_ [_merge request_](https://github.com/dipranjan/dsinterviewqns/pull/4)

Let $$x_1, x_2, \ldots , x_n$$ be the $$n$$ samples drawn.

Recall the pdf for the uniform distribution function is:

$$f(x)=\frac{1}{b-a}$$

Thus, the likelihood function $$\mathcal{L}$$ is simply the product of the pdf n times, which is:

$$f(x)=\frac{1}{(b-a)^n}.$$

The MLE will occur at the values of $$a$$ and $$b$$ for which that quantity is maximized. Since $$(b-a)^n$$ is in the denominator, and $$b-a$$ must always be positive because $$b>a$$, the likelihood is maximized when $$b-a$$ is minimized. This means we want $$a$$ as big as possible, and $$b$$ as small as possible. But for one of the $$x_i$$ to be sampled, $$a$$ must be smaller than that value, (and $$b$$ must be larger), so the maximum likelihood estimation is $$a=\min(x_1, x_2, \ldots , x_n)$$ and $$b=\max(x_1, x_2, \ldots , x_n)$$

</details>

<details>

<summary>[MCKINSEY] Flipping 576 Times</summary>

You flip a fair coin 576 times. Without using a calculator, calculate the probability of flipping at least 312 heads.

**Answer**

Fair coin, $$p(H)=0.5$$ Since this experiment has only $$2$$ outcomes hence we can use a binomial distribution,

mean = $$np$$ = $$576*0.5 = 288$$, var= $$np(1-p)= 576*0.5*0.5 = 144$$, stddev = sqrt(var) = $$12$$.

For normal distribution, _68% of the data falls within one standard deviation, 95% percent within two standard deviations, and 99.7% within three standard deviations from the mean._

$$312= 288$$(mean)$$+2*12$$(stddev), which means the probability of flipping at least $$312$$ heads or tails is $$5%$$. Since we are only looking at the probability of at least $$321$$ heads, it is the right tail area of the distribution, which is $$5%/2= 2.5%$$. So the probability of flipping at least $$312$$ heads is $$2.5%$$.

</details>

<details>

<summary>[GOOGLE] Non-normal Probability Distribution</summary>

Explain how a probability distribution could be not normal and give an example scenario.

**Answer**

[Source](https://www.interviewquery.com/questions/non-normal-probability-distribution?ref=question_email)

Normal probability distributions are characterized by their famous bell shaped probability density function. The observations are centered around the mean and are equally spread around as per the standard deviation of the distribution, in case the probability distribution is a standard normal. They occur frequently in the nature, for e.g. distribution of heights

There are other types of distributions which are not normal; since normal distributions are for continuous random variable, all discrete random variables do not follow normal distributions.

There can be many examples of Non-Normal distribution:

* Flip a coin ten times and count the number of heads you get. That follows a binomial distribution
* Flip a coin until you get five heads and count the number of flips. That follows a negative binomial distribution
* Take a well-shuffled deck of cards and count how many red cards there are in the first ten. That follows a hypergeometric distribution

</details>

<details>

<summary>[DROPBOX] Server Wait Time</summary>

A newly launched website routes each incoming user randomly to one of two servers: a faster server or a slower server. The wait time on the faster server follows an exponential distribution with rate $$\lambda_1$$, and the wait time on the slower server follows an exponential distribution with rate $$\lambda_2$$. What is the probability density function (PDF) of a randomly selected user's wait time?

**Answer**

Let $$T$$ denote a user's wait time, and suppose the router sends users to the fast server with probability $$p$$ and to the slow server with probability $$1 - p$$ (with $$p = \frac{1}{2}$$ if chosen equally at random).

**Step 1: Recall the Exponential CDF and PDF**
For an exponential random variable with rate $$\lambda$$, for $$t \ge 0$$:

$$F_{\text{Exp}(\lambda)}(t) = 1 - e^{-\lambda t}, \qquad f_{\text{Exp}(\lambda)}(t) = \lambda e^{-\lambda t}$$

**Step 2: Apply the Law of Total Probability to find the overall CDF**
A randomly chosen user goes through the fast server (probability $$p$$) or the slow server (probability $$1 - p$$). For $$t \ge 0$$:

$$
F_T(t) = P(T \le t) = p\,P(T \le t \mid \text{fast}) + (1 - p)\,P(T \le t \mid \text{slow}) = p\left(1 - e^{-\lambda_1 t}\right) + (1 - p)\left(1 - e^{-\lambda_2 t}\right)
$$

**Step 3: Differentiate the CDF with respect to $$t$$ to obtain the PDF**

$$
f_T(t) = \frac{d}{dt}F_T(t) = p\lambda_1 e^{-\lambda_1 t} + (1 - p)\lambda_2 e^{-\lambda_2 t}, \quad t \ge 0
$$

and $$f_T(t) = 0$$ for $$t < 0$$.

In the special case where both servers are equally likely ($$p = \frac{1}{2}$$):

$$
f_T(t) = \frac{1}{2}\left(\lambda_1 e^{-\lambda_1 t} + \lambda_2 e^{-\lambda_2 t}\right), \quad t \ge 0
$$

**Intuition & Pitfall:** $$T$$ follows a **two-component mixture of exponentials** (a hyperexponential distribution), which is **not** a single exponential distribution whenever $$\lambda_1 \neq \lambda_2$$ (for example, if $$\lambda_1 = 2$$ and $$\lambda_2 = 1$$, a user who has already waited a long time is more likely to have been routed to the slower server, so the mixture is no longer memoryless).

</details>

<details>

<summary>[AIRBNB] Customer Churn MLE</summary>

Suppose customer lifetimes (in months) are modeled as independent and identically distributed draws from an exponential distribution with rate parameter $$\lambda > 0$$. Given observed lifetimes $$x_1, x_2, \dots, x_n$$ for $$n$$ customers, what is the Maximum Likelihood Estimate (MLE) of $$\lambda$$?

**Answer**

For $$X \sim \text{Exp}(\lambda)$$, the PDF is $$f(x \mid \lambda) = \lambda e^{-\lambda x}$$ for $$x \ge 0$$. Assuming i.i.d. observations $$x_1, \dots, x_n$$, the likelihood function is:

$$
L(\lambda) = \prod_{i=1}^{n} \lambda e^{-\lambda x_i} = \lambda^n \exp\left(-\lambda \sum_{i=1}^{n} x_i\right)
$$

Taking the natural logarithm gives the log-likelihood:

$$
\ell(\lambda) = n \ln \lambda - \lambda \sum_{i=1}^{n} x_i
$$

Differentiating with respect to $$\lambda$$ and setting the derivative to zero:

$$
\frac{d\ell}{d\lambda} = \frac{n}{\lambda} - \sum_{i=1}^{n} x_i = 0 \implies \hat{\lambda}_{\text{MLE}} = \frac{n}{\sum_{i=1}^{n} x_i} = \frac{1}{\bar{x}}
$$

Checking the second derivative, $$\frac{d^2\ell}{d\lambda^2} = -\frac{n}{\lambda^2} < 0$$ for all $$\lambda > 0$$, which confirms that $$\hat{\lambda}_{\text{MLE}} = \frac{1}{\bar{x}}$$ is the unique global maximum—matching the intuition that the mean of an exponential distribution is $$\frac{1}{\lambda}$$.

</details>

<details>

<summary>[LYFT] Area of a Circle</summary>

A circle's radius $$R$$ is drawn from a $$\text{Uniform}(0, 1)$$ distribution. Find the probability density function (PDF) of the circle's area $$A = \pi R^2$$.

**Answer**

Since $$R \in (0, 1)$$, the area $$A = \pi R^2$$ takes values in $$(0, \pi)$$. First find the CDF of $$A$$ for $$a \in (0, \pi)$$:

$$
F_A(a) = P(A \le a) = P(\pi R^2 \le a) = P\left(R \le \sqrt{\frac{a}{\pi}}\right)
$$

Because $$R \sim \text{Uniform}(0, 1)$$ and $$0 < \sqrt{a/\pi} < 1$$, its CDF is $$F_R(r) = r$$, so:

$$
F_A(a) = \sqrt{\frac{a}{\pi}}, \quad 0 < a < \pi
$$

Differentiating with respect to $$a$$ gives the PDF:

$$
f_A(a) = \frac{d}{da}\left(\sqrt{\frac{a}{\pi}}\right) = \frac{1}{2\sqrt{\pi a}}, \quad 0 < a < \pi
$$

and $$f_A(a) = 0$$ outside $$(0, \pi)$$. As a check, $$\int_0^\pi \frac{1}{2\sqrt{\pi a}}\,da = \left[\sqrt{\frac{a}{\pi}}\right]_0^\pi = 1$$.

</details>

<details>

<summary>[STATISTICS] Distribution of F(X) (Probability Integral Transform)</summary>

Suppose $$X$$ is a random variable drawn from an arbitrary distribution with cumulative distribution function (CDF) $$F(x) = P(X \le x)$$. What is the distribution of the random variable $$Y = F(X)$$?

**Answer**

**Intuition First:** Think of $$F(x)$$ as a **percentile rank** between $$0$$ and $$1$$ (e.g., if $$F(x) = 0.70$$, then $$70\%$$ of the population lies at or below $$x$$). If you pick a random person $$X$$ from a continuous population, their percentile rank $$F(X)$$ has a $$10\%$$ chance of being below $$0.10$$, a $$50\%$$ chance of being below $$0.50$$, and in general a $$u$$ chance of being $$\le u$$—which is the exact definition of a $$\text{Uniform}(0, 1)$$ distribution!

The formal answer depends on whether $$X$$ is continuous or has discrete point masses:

* **Continuous $$X$$ (Probability Integral Transform):** If $$F$$ is continuous (and strictly increasing on its support, with generalized inverse $$F^{-1}(u) = \inf\{x : F(x) \ge u\}$$), then for every $$u \in (0, 1)$$:

$$
P(Y \le u) = P(F(X) \le u) = P\left(X \le F^{-1}(u)\right) = F\left(F^{-1}(u)\right) = u
$$

Because $$F_Y(u) = u$$ for $$u \in [0, 1]$$, we conclude:

$$
Y = F(X) \sim \text{Uniform}(0, 1)
$$

(This also holds if $$F$$ is continuous with flat regions, since flat segments occur with probability zero. Its converse—sampling $$X = F^{-1}(U)$$ from $$U \sim \text{Uniform}(0, 1)$$—is **inverse transform sampling**.)

* **Discrete or mixed $$X$$:** If $$X$$ has jumps in its CDF, $$Y = F(X)$$ is **not** $$\text{Uniform}(0, 1)$$. Instead, $$Y$$ only takes values in the image of $$F$$ (a discrete set of probabilities when $$X$$ is discrete), and its CDF satisfies $$P(F(X) \le u) \le u$$ for $$u \in (0, 1)$$, meaning $$F(X)$$ stochastically dominates $$\text{Uniform}(0, 1)$$.

</details>

<details>

<summary>[NETFLIX] Covariance of Uniform and Its Square</summary>

Let $$X \sim \text{Uniform}(-1, 1)$$ and define $$Y = X^2$$. What is $$\text{Cov}(X, Y)$$?

**Answer**

$$\text{Cov}(X, Y) = 0$$.

By the definition of covariance:

$$
\text{Cov}(X, Y) = E[XY] - E[X]E[Y]
$$

* Because $$X \sim \text{Uniform}(-1, 1)$$ is symmetric around $$0$$, $$E[X] = 0$$.
* Substituting $$Y = X^2$$ gives $$E[XY] = E[X^3]$$:

$$
E[X^3] = \int_{-1}^{1} x^3 \cdot \frac{1}{2}\,dx = \frac{1}{2}\left[\frac{x^4}{4}\right]_{-1}^{1} = 0
$$

(which is zero immediately because $$x^3$$ is an odd function integrated over the symmetric interval $$[-1, 1]$$).

Therefore:

$$
\text{Cov}(X, Y) = 0 - 0 \cdot E[X^2] = 0
$$

Note that even though $$X$$ and $$Y$$ have zero covariance (and zero correlation), they are completely dependent because $$Y = X^2$$ is a deterministic function of $$X$$.

</details>

<details>

<summary>[STRIPE] Independent vs. Uncorrelated Random Variables</summary>

What does it mean for two random variables $$X$$ and $$Y$$ to be independent, versus uncorrelated? Provide an example where $$X$$ and $$Y$$ are uncorrelated yet not independent.

**Answer**

* **Independence:** $$X$$ and $$Y$$ are independent if knowing the value of one provides no information about the distribution of the other. Formally, for all $$x, y \in \mathbb{R}$$:

$$
P(X \le x, Y \le y) = P(X \le x)\,P(Y \le y)
$$

(equivalently, their joint PDF or PMF factors as $$f_{X,Y}(x, y) = f_X(x)f_Y(y)$$).

* **Uncorrelatedness:** Assuming finite variances, $$X$$ and $$Y$$ are uncorrelated if their covariance (and hence Pearson correlation) is zero:

$$
\text{Cov}(X, Y) = E[XY] - E[X]E[Y] = 0
$$

Uncorrelatedness only captures the absence of a **linear** relationship. Independence always implies uncorrelatedness (when second moments exist), because independence gives $$E[XY] = E[X]E[Y]$$, but the converse does not hold.

* **Counterexample (uncorrelated but dependent):** Let $$X \sim \text{Uniform}(-1, 1)$$ (or discrete $$X \in \{-1, 0, 1\}$$ with equal probabilities $$\frac{1}{3}$$) and set $$Y = X^2$$.
  * By symmetry, $$E[X] = 0$$ and $$E[XY] = E[X^3] = 0$$, so $$\text{Cov}(X, Y) = 0$$—they are uncorrelated.
  * However, $$Y$$ is completely determined by $$X$$: for instance, $$P(Y > 0.5 \mid X = 0) = 0 \neq P(Y > 0.5)$$, so they are strongly dependent.

</details>

<details>

<summary>[NETFLIX] MLE vs. MAP</summary>

What are Maximum Likelihood Estimation (MLE) and Maximum A Posteriori (MAP) estimation, and how do they differ?

**Answer**

Given observed data $$D$$ and model parameter(s) $$\theta$$:

* **Maximum Likelihood Estimation (MLE)** treats $$\theta$$ as a fixed unknown quantity and chooses the value that maximizes the likelihood of observing $$D$$:

$$
\hat{\theta}_{\text{MLE}} = \arg\max_{\theta} P(D \mid \theta) = \arg\max_{\theta} \log P(D \mid \theta)
$$

* **Maximum A Posteriori (MAP)** estimation adopts a Bayesian perspective by placing a prior distribution $$P(\theta)$$ over $$\theta$$ and maximizing the posterior distribution $$P(\theta \mid D) \propto P(D \mid \theta)P(\theta)$$:

$$
\hat{\theta}_{\text{MAP}} = \arg\max_{\theta} P(\theta \mid D) = \arg\max_{\theta} \left[\log P(D \mid \theta) + \log P(\theta)\right]
$$

**Key differences:**

1. **Use of prior / regularization:** MAP adds the $$\log P(\theta)$$ term, which acts as a regularizer. For example, in linear regression, a zero-mean Gaussian prior on weights yields L2 (Ridge) regularization, while a Laplace prior yields L1 (Lasso) regularization.
2. **Flat prior equivalence:** When the prior $$P(\theta)$$ is uniform (constant over the parameter space), $$\log P(\theta)$$ does not depend on $$\theta$$ and MAP reduces exactly to MLE.
3. **Sample size sensitivity:** With small datasets, MLE can overfit (e.g., predicting probability $$1$$ after seeing 3 heads in 3 coin flips), whereas MAP shrinks estimates toward the prior. As sample size $$n \to \infty$$, the log-likelihood term scales with $$n$$ and dominates the prior, so MAP and MLE generally converge.

</details>

<details>

<summary>[QUORA] Expected Days to Exceed Two Standard Deviations</summary>

Once per day, you draw an independent observation from a standard normal distribution $$X \sim \mathcal{N}(0, 1)$$. Approximately how many days do you expect it to take until you observe a value greater than $$2$$?

**Answer**

By the **68–95–99.7 Empirical Rule**, roughly $$95\%$$ of a standard normal distribution falls within $$\pm 2$$ standard deviations of the mean (between $$-2$$ and $$2$$). The remaining $$5\%$$ is split equally across both tails, so:

$$
p = P(X > 2) \approx \frac{0.05}{2} = 0.025
$$

(Using exact standard normal tables, $$p = 1 - \Phi(2) \approx 0.02275$$.)

Because each daily draw is independent with constant success probability $$p$$, the number of days $$N$$ until the first draw exceeding $$2$$ follows a **Geometric distribution** with mean $$\frac{1}{p}$$:

* **Mental-math approximation (Empirical Rule):** $$E[N] \approx \frac{1}{0.025} = 40\text{ days}$$.
* **Exact calculation:** $$E[N] = \frac{1}{0.02275} \approx 44\text{ days}$$ ($$43.96$$).

</details>

<details>

<summary>[GOOGLE] Unbiased vs. Consistent Estimators</summary>

What does it mean for an estimator $$\hat{\theta}_n$$ of a parameter $$\theta$$ to be unbiased? What does it mean for it to be consistent? Give an example of an estimator that is unbiased but not consistent, and another that is biased but consistent.

**Answer**

* **Unbiasedness** is a **finite-sample** property: for a given sample size $$n$$, the expected value of the estimator equals the true parameter:

$$
E[\hat{\theta}_n] = \theta
$$

* **Consistency** is an **asymptotic** property: as the sample size $$n \to \infty$$, the estimator converges in probability to the true parameter:

$$
\lim_{n \to \infty} P\left(|\hat{\theta}_n - \theta| > \varepsilon\right) = 0 \quad \text{for every } \varepsilon > 0
$$

(A sufficient condition for consistency is that both the bias and variance approach zero as $$n \to \infty$$, i.e., $$\text{MSE}(\hat{\theta}_n) \to 0$$.)

**Examples:**

1. **Unbiased but NOT consistent:** Let $$X_1, \dots, X_n$$ be i.i.d. with mean $$\mu$$ and variance $$\sigma^2 > 0$$, and define $$\hat{\mu}_n = X_1$$ (ignoring all samples except the first).
   * $$E[\hat{\mu}_n] = E[X_1] = \mu$$, so it is unbiased for every $$n$$.
   * However, $$\text{Var}(\hat{\mu}_n) = \sigma^2$$ never shrinks as $$n \to \infty$$, so $$\hat{\mu}_n$$ does not converge to $$\mu$$ and is not consistent.

2. **Biased but consistent:**
   * *MLE of normal variance:* $$\hat{\sigma}_n^2 = \frac{1}{n}\sum_{i=1}^n (X_i - \bar{X})^2$$. Its expectation is $$E[\hat{\sigma}_n^2] = \frac{n-1}{n}\sigma^2 \neq \sigma^2$$, so it is biased downward for finite $$n$$. Yet as $$n \to \infty$$, $$\frac{n-1}{n} \to 1$$ and $$\text{Var}(\hat{\sigma}_n^2) \to 0$$, so $$\hat{\sigma}_n^2 \xrightarrow{p} \sigma^2$$.
   * *(Simpler alternative):* $$\hat{\mu}_n = \bar{X}_n + \frac{1}{n}$$ has nonzero bias $$\frac{1}{n}$$ for every finite $$n$$, but both its bias $$\frac{1}{n} \to 0$$ and variance $$\frac{\sigma^2}{n} \to 0$$ as $$n \to \infty$$, making it consistent.

</details>
