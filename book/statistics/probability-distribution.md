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

## Joint, Marginal & Conditional PDFs/CDFs

When two random variables $$X$$ and $$Y$$ interact in the same problem, looking at each one alone isn't enough—you need their **joint** behavior.

* **Joint PDF / PMF ($$f_{X,Y}(x, y)$$):** Describes how probability is spread across $$(x, y)$$ pairs simultaneously. It must be non-negative everywhere and sum (discrete) or integrate (continuous) to $$1$$ over the entire 2D plane:

$$
\int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f_{X,Y}(x, y)\,dx\,dy = 1
$$

* **Joint CDF ($$F_{X,Y}(x, y)$$):** Gives the cumulative probability that *both* variables sit at or below their thresholds:

$$
F_{X,Y}(x, y) = P(X \le x,\, Y \le y) = \int_{-\infty}^{x} \int_{-\infty}^{y} f_{X,Y}(u, v)\,dv\,du
$$

* **Marginal PDF ($$f_X(x)$$):** Want to recover the distribution of $$X$$ alone by ignoring $$Y$$? Just **integrate (or sum) out $$Y$$** across all its possible values—literally squashing the 2D table onto the $$X$$-axis (the margins of the table!):

$$
f_X(x) = \int_{-\infty}^{\infty} f_{X,Y}(x, y)\,dy \quad \left(\text{discrete: } p_X(x) = \sum_{y} p_{X,Y}(x, y)\right)
$$

* **Conditional PDF ($$f_{X \mid Y}(x \mid y)$$):** Once you slice the joint distribution at a fixed value $$Y = y$$ (where $$f_Y(y) > 0$$), you renormalize by $$f_Y(y)$$ so the slice integrates to $$1$$:

$$
f_{X \mid Y}(x \mid y) = \frac{f_{X,Y}(x, y)}{f_Y(y)}
$$

  Notice that integrating $$f_Y(y)\,f_{X \mid Y}(x \mid y)$$ over $$y$$ recovers $$f_X(x)$$ (the continuous Law of Total Probability!), and $$X$$ and $$Y$$ are **independent** if and only if $$f_{X,Y}(x, y) = f_X(x)\,f_Y(y)$$ everywhere.

## Common Discrete & Continuous Distributions

| Distribution | PMF / PDF | Mean | Variance | Typical Interview Scenario |
| :--- | :--- | :--- | :--- | :--- |
| **Binomial$$(n, p)$$| $$P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}$$ | $$np$$ | $$np(1-p)$$ | Number of heads in $$n$$ coin flips; clicks out of $$n$$ ad impressions |
| **Geometric$$(p)$$| $$P(X=k)=(1-p)^{k-1}p$$ | $$\frac{1}{p}$$ | $$\frac{1-p}{p^2}$$ | Trials until the first success (memoryless discrete wait time!) |
| **Poisson$$(\lambda)$$| $$P(X=k)=\frac{e^{-\lambda}\lambda^k}{k!}$$ | $$\lambda$$ | $$\lambda$$ | Event counts in a fixed window (site visits/hour, defects/sq ft) |
| **Uniform$$(a, b)$$| $$f(x)=\frac{1}{b-a}$$ on $$[a,b]$$ | $$\frac{a+b}{2}$$ | $$\frac{(b-a)^2}{12}$$ | Random number generation, p-values under $$H_0$$, stick-breaking |
| **Exponential$$(\lambda)$$| $$f(x)=\lambda e^{-\lambda x}$$ on $$[0,\infty)$$ | $$\frac{1}{\lambda}$$ | $$\frac{1}{\lambda^2}$$ | Wait times between Poisson arrivals (memoryless: $$P(X > s+t \mid X > s) = P(X > t)$$) |
| **Normal$$(\mu, \sigma^2)$$| $$f(x)=\frac{1}{\sqrt{2\pi\sigma^2}}\exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)$$ | $$\mu$$ | $$\sigma^2$$ | Natural measurements, noise, and sample means via the CLT |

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

<details>

<summary>[D.E. SHAW] Matching Phone Number Permutations</summary>

You have $$150$$ friends. What is the probability that **exactly $$3$$** of them have a phone number whose last four digits are some permutation of the digits `0, 1, 4, 9`?

**Answer**

Break this into two friendly pieces: first find the single-friend probability $$p$$, then plug it into a Binomial distribution!

**Step 1: Single-friend probability ($$p$$)**
* There are $$10^4 = 10{,}000$$ equally likely 4-digit endings (from `0000` to `9999`).
* The four distinct digits `{0, 1, 4, 9}` can be arranged in $$4! = 24$$ permutations.
* So for any one friend (assuming independent random last 4 digits):

$$
p = \frac{4!}{10{,}000} = \frac{24}{10{,}000} = 0.0024
$$

**Step 2: Binomial probability across $$n = 150$$ friends**
Let $$K \sim \text{Binomial}(150, 0.0024)$$ count how many friends hit one of these $$24$$ endings. We want $$P(K = 3)$$:

$$
P(K = 3) = \binom{150}{3}(0.0024)^3(1 - 0.0024)^{147}
$$

Let's crunch the numbers:
* $$\binom{150}{3} = \frac{150 \times 149 \times 148}{6} = 551{,}300$$
* $$(0.0024)^3 = 1.3824 \times 10^{-8}$$
* $$(0.9976)^{147} \approx 0.7024$$

Multiplying them together:

$$
P(K = 3) \approx 551{,}300 \times (1.3824 \times 10^{-8}) \times 0.7024 \approx 0.00535 \quad (\approx 0.54\%)
$$

**Mental-math Poisson check!** Since $$n = 150$$ is fairly large and $$p = 0.0024$$ is tiny, $$K \approx \text{Poisson}(\lambda)$$ with $$\lambda = np = 150 \times 0.0024 = 0.36$$. Then:

$$
P(K = 3) \approx \frac{e^{-0.36}(0.36)^3}{3!} = \frac{0.6977 \times 0.04666}{6} \approx 0.00543
$$

Spot-on to within $$0.0001$$ without needing a scientific calculator for $$0.9976^{147}$$!

</details>

<details>

<summary>[QUORA] Normal Draws Exceeding a Threshold</summary>

You take $$N$$ independent and identically distributed (i.i.d.) draws from a normal distribution $$\mathcal{N}(\mu, \sigma^2)$$. What is the probability that exactly $$k$$ of those draws exceed some threshold $$Y$$?

**Answer**

Each individual draw $$X_i \sim \mathcal{N}(\mu, \sigma^2)$$ is an independent yes/no trial: either $$X_i > Y$$ ("success") or $$X_i \le Y$$ ("failure")!

**Step 1: Find the single-trial exceedance probability $$p$$**
Standardize $$X_i$$ to a standard normal $$Z = \frac{X_i - \mu}{\sigma} \sim \mathcal{N}(0, 1)$$:

$$
p = P(X_i > Y) = 1 - P(X_i \le Y) = 1 - \Phi\left(\frac{Y - \mu}{\sigma}\right) = \Phi\left(\frac{\mu - Y}{\sigma}\right)
$$

where $$\Phi(\cdot)$$ is the standard normal CDF.

**Step 2: Apply the Binomial PMF across $$N$$ draws**
Let $$K$$ be the count of draws strictly greater than $$Y$$. Because the $$N$$ draws are independent with identical success probability $$p$$, $$K \sim \text{Binomial}(N, p)$$:

$$
P(K = k) = \binom{N}{k} p^k (1 - p)^{N - k}, \quad \text{where } p = 1 - \Phi\left(\frac{Y - \mu}{\sigma}\right)
$$

*(If an interviewer clarifies "at least $$k$$ draws," simply sum from $$k$$ to $$N$$: $$\sum_{j=k}^{N} \binom{N}{j} p^j (1 - p)^{N-j}$$.)*

**Sanity check:** Suppose $$Y = \mu$$ (the median!). Then $$p = 1 - \Phi(0) = \frac{1}{2}$$, and $$P(K = k) = \binom{N}{k}\left(\frac{1}{2}\right)^N$$—just like flipping $$N$$ fair coins!

</details>

<details>

<summary>[LYFT] Covariance vs. Correlation</summary>

Write down the mathematical definitions of **covariance** and **correlation**, and explain how they compare and differ.

**Answer**

Both measure the **strength and direction of a linear relationship** between two random variables $$X$$ and $$Y$$, but correlation strips away the units!

**1. Formulas**

* **Covariance:** The average product of each variable's deviation from its mean:

$$
\text{Cov}(X, Y) = E\big[(X - E[X])(Y - E[Y])\big] = E[XY] - E[X]E[Y]
$$

* **Pearson Correlation ($$\rho$$):** Covariance normalized by the product of both standard deviations (assuming $$\sigma_X, \sigma_Y > 0$$):

$$
\rho(X, Y) = \frac{\text{Cov}(X, Y)}{\sqrt{\text{Var}(X)\,\text{Var}(Y)}} = \frac{\text{Cov}(X, Y)}{\sigma_X \sigma_Y}
$$

**2. Key Differences**

| Property | Covariance | Correlation ($$\rho$$) |
| :--- | :--- | :--- |
| **Range** | $$(-\infty, +\infty)$$ | Bounded in $$[-1, +1]$$ (by Cauchy-Schwarz) |
| **Units** | Units of $$X \times$$ Units of $$Y$$ (e.g., $$\text{dollars} \times \text{meters}$$) | **Dimensionless** (unit-free!) |
| **Scale Sensitivity** | Scaling $$X \mapsto aX$$ multiplies covariance by $$a$$ | Scale-invariant for $$a > 0$$ ($$\rho(aX, bY) = \text{sign}(ab)\,\rho(X, Y)$$) |
| **Interpretability** | Tells you the *sign* (positive/negative), not the *strength* | Tells you both *sign* and *strength* ($$\pm 1$$ = exact linear line) |

**Common trap:** Remember that $$\text{Cov}(X, Y) = \rho(X, Y) = 0$$ only means **no linear relationship**—it does **not** mean $$X$$ and $$Y$$ are independent (for example, $$X \sim U(-1, 1)$$ and $$Y = X^2$$ have $$\rho = 0$$ despite perfect quadratic dependence!).

</details>

<details>

<summary>[CITADEL] Expected Rolls to See All Six Faces (Coupon Collector)</summary>

You roll a fair six-sided die repeatedly until every face from $$1$$ to $$6$$ has appeared at least once. What is the expected number of rolls required?

**Answer**

This is the famous **Coupon Collector's Problem** with $$n = 6$$ coupons—and **linearity of expectation** makes it delightfully painless!

Split the journey into $$6$$ stages, where $$T_k$$ is the number of additional rolls needed to see the $$k$$-th **brand-new** face after you have already collected $$k - 1$$ distinct faces:

* **Stage 1 ($$0$$ faces seen):** Your very first roll is *guaranteed* to be new! Probability $$p_1 = \frac{6}{6} = 1$$, so $$E[T_1] = 1$$.
* **Stage 2 ($$1$$ face seen):** $$5$$ unseen faces remain, so each roll succeeds with $$p_2 = \frac{5}{6}$$. Since $$T_2 \sim \text{Geometric}(5/6)$$, its mean is $$E[T_2] = \frac{6}{5}$$.
* **Stage $$k$$ ($$k - 1$$ faces seen):** $$6 - (k - 1)$$ unseen faces remain, so $$T_k \sim \text{Geometric}\left(\frac{7 - k}{6}\right)$$ with mean $$E[T_k] = \frac{6}{7 - k}$$.

Total rolls $$T = T_1 + T_2 + T_3 + T_4 + T_5 + T_6$$. By linearity of expectation:

$$
E[T] = \sum_{k=1}^{6} E[T_k] = \frac{6}{6} + \frac{6}{5} + \frac{6}{4} + \frac{6}{3} + \frac{6}{2} + \frac{6}{1} = 6\left(1 + \frac{1}{2} + \frac{1}{3} + \frac{1}{4} + \frac{1}{5} + \frac{1}{6}\right)
$$

$$
E[T] = 1 + 1.2 + 1.5 + 2 + 3 + 6 = 14.7\text{ rolls}
$$

**General formula & sanity check:** For an $$n$$-sided die, $$E[T] = n H_n = n \sum_{j=1}^n \frac{1}{j} \approx n \ln n + \gamma n$$. For a coin ($$n = 2$$), $$2\left(1 + \frac{1}{2}\right) = 3$$ flips (1 flip for the first side, then on average 2 flips to see the other side!).

</details>

<details>

<summary>[AKUNA CAPITAL] Variance of a Linear Combination aX + bY</summary>

Given two random variables $$X$$ and $$Y$$ with finite standard deviations $$\sigma_X$$ and $$\sigma_Y$$, what is $$\text{Var}(aX + bY)$$ for constants $$a$$ and $$b$$—and what are its minimum and maximum possible values?

**Answer**

First expand $$\text{Var}(aX + bY)$$ directly from the definition $$\text{Var}(Z) = E[(Z - E[Z])^2]$$:

$$
\text{Var}(aX + bY) = E\big[\big(a(X - E[X]) + b(Y - E[Y])\big)^2\big]
$$

$$
= a^2 E[(X - E[X])^2] + b^2 E[(Y - E[Y])^2] + 2ab\,E[(X - E[X])(Y - E[Y])]
$$

$$
\text{Var}(aX + bY) = a^2\text{Var}(X) + b^2\text{Var}(Y) + 2ab\,\text{Cov}(X, Y) = a^2\sigma_X^2 + b^2\sigma_Y^2 + 2ab\,\rho\,\sigma_X\sigma_Y
$$

where $$\rho = \text{Corr}(X, Y) \in [-1, 1]$$.

**Special cases & bounds (why Akuna loves this follow-up!):**
* **If $$X$$ and $$Y$$ are uncorrelated ($$\rho = 0$$):** $$\text{Var}(aX + bY) = a^2\sigma_X^2 + b^2\sigma_Y^2$$. *(Notice: even for $$X - Y$$, variances **add**: $$\text{Var}(X - Y) = \text{Var}(X) + \text{Var}(Y)$$ because $$(-1)^2 = +1$$!)*
* **Worst-case / best-case bounds:** Since $$-1 \le \rho \le 1$$, the cross term $$2ab\rho\sigma_X\sigma_Y$$ ranges between $$-2|ab|\sigma_X\sigma_Y$$ and $$+2|ab|\sigma_X\sigma_Y$$, giving sharp bounds:

$$
\big(|a|\sigma_X - |b|\sigma_Y\big)^2 \le \text{Var}(aX + bY) \le \big(|a|\sigma_X + |b|\sigma_Y\big)^2
$$

Taking square roots, the standard deviation of $$aX + bY$$ is always trapped between $$\big||a|\sigma_X - |b|\sigma_Y\big|$$ and $$|a|\sigma_X + |b|\sigma_Y$$!

</details>

<details>

<summary>[UBER] Expected Distinct Values When Sampling With Replacement</summary>

You have the set $$\{1, 2, \dots, n\}$$ and draw $$n$$ numbers uniformly at random **with replacement**. What is the expected number of distinct values you observe?

**Answer**

Counting distinct values directly with inclusion-exclusion looks scary—until **indicator random variables** save the day!

For each number $$i \in \{1, 2, \dots, n\}$$, define an indicator $$I_i$$:

$$
I_i = \begin{cases} 1 & \text{if } i \text{ is drawn at least once in the } n \text{ draws,} \\ 0 & \text{otherwise.} \end{cases}
$$

Then the total number of distinct values drawn is $$D = \sum_{i=1}^n I_i$$.

**Step 1: Find $$P(I_i = 1)$$ for one number $$i$$**
In a single draw, the chance of *missing* number $$i$$ is $$\frac{n - 1}{n} = 1 - \frac{1}{n}$$. Across $$n$$ independent draws, the probability of missing $$i$$ every single time is $$\left(1 - \frac{1}{n}\right)^n$$. Therefore:

$$
E[I_i] = P(I_i = 1) = 1 - \left(1 - \frac{1}{n}\right)^n
$$

**Step 2: Apply linearity of expectation**
*(Even though the $$I_i$$s are slightly negatively correlated, linearity of expectation doesn't care about independence!)*

$$
E[D] = \sum_{i=1}^{n} E[I_i] = n\left[1 - \left(1 - \frac{1}{n}\right)^n\right]
$$

**Sanity checks & asymptotic rule of thumb:**
* **$$n = 1$$:** $$1\left[1 - 0\right] = 1$$ distinct value.
* **$$n = 2$$:** $$2\left[1 - (1/2)^2\right] = 1.5$$ distinct values (outcomes `(1,1),(2,2)` give 1; `(1,2),(2,1)` give 2; average $$= 1.5$$!).
* **Large $$n$$:** Since $$\left(1 - \frac{1}{n}\right)^n \to e^{-1} \approx 0.3679$$, you expect about $$n\left(1 - \frac{1}{e}\right) \approx 63.2\%$$ of the values to show up—which is also why a single bootstrap sample of size $$n$$ covers roughly $$63.2\%$$ of unique rows!

</details>

<details>

<summary>[LYFT] Mean and Variance of Uniform(a, b)</summary>

Let $$X \sim \text{Uniform}(a, b)$$ with $$a < b$$. Derive both its mean $$E[X]$$ and its variance $$\text{Var}(X)$$ from scratch.

**Answer**

For $$X \sim \text{Uniform}(a, b)$$, the PDF is flat across $$[a, b]$$:

$$
f(x) = \begin{cases} \dfrac{1}{b - a} & \text{if } a \le x \le b, \\ 0 & \text{otherwise.} \end{cases}
$$

**1. Mean $$E[X]$$**

$$
E[X] = \int_a^b x \cdot \frac{1}{b - a}\,dx = \frac{1}{b - a}\left[\frac{x^2}{2}\right]_a^b = \frac{b^2 - a^2}{2(b - a)} = \frac{(b - a)(b + a)}{2(b - a)} = \frac{a + b}{2}
$$

*(Which makes total sense—the balance point of a flat rectangle on $$[a, b]$$ is its midpoint!)*

**2. Variance $$\text{Var}(X) = E[X^2] - (E[X])^2$$**
First compute the second moment $$E[X^2]$$:

$$
E[X^2] = \int_a^b x^2 \cdot \frac{1}{b - a}\,dx = \frac{1}{b - a}\left[\frac{x^3}{3}\right]_a^b = \frac{b^3 - a^3}{3(b - a)} = \frac{a^2 + ab + b^2}{3}
$$

Now subtract $$(E[X])^2 = \frac{(a + b)^2}{4}$$:

$$
\text{Var}(X) = \frac{a^2 + ab + b^2}{3} - \frac{a^2 + 2ab + b^2}{4} = \frac{4a^2 + 4ab + 4b^2 - 3a^2 - 6ab - 3b^2}{12} = \frac{a^2 - 2ab + b^2}{12} = \frac{(b - a)^2}{12}
$$

**Shortcut & sanity check:** Variance is shift-invariant, so shifting $$[a, b]$$ to $$[0, L]$$ (where $$L = b - a$$) gives $$E[Y] = \frac{L}{2}$$, $$E[Y^2] = \frac{L^2}{3}$$, and $$\text{Var}(Y) = \frac{L^2}{3} - \frac{L^2}{4} = \frac{L^2}{12}$$—done in two lines! Check $$U(0, 1)$$: mean $$\frac{1}{2}$$, variance $$\frac{1}{12}$$.

</details>

<details>

<summary>[GOOGLE] Expected Length of an Increasing Uniform Sequence</summary>

You draw an infinite sequence of i.i.d. random variables $$U_1, U_2, U_3, \dots \sim \text{Uniform}(0, 1)$$ and stop as soon as the sequence stops being strictly increasing (i.e., the first time $$U_{k+1} \le U_k$$). What is the expected length of the increasing sequence you obtain?

**Answer**

First, clarify a tiny wording distinction interviewers love to check:
* Are we counting the **length of the increasing prefix** $$L_{\text{inc}}$$ (e.g., if $$U_1 = 0.7, U_2 = 0.2$$, the increasing sequence is just `[0.7]`, length $$1$$)?
* Or the **total number of draws made until stopping** $$N = L_{\text{inc}} + 1$$ (here $$2$$ draws)?

Let's solve for $$L_{\text{inc}}$$ using indicator variables—and get $$N$$ for free!

For each $$k \ge 1$$, let $$I_k = 1$$ if the sequence is still strictly increasing through position $$k$$ (meaning $$U_1 < U_2 < \dots < U_k$$), and $$0$$ otherwise. Then:

$$
L_{\text{inc}} = \sum_{k=1}^{\infty} I_k
$$

Now look at the first $$k$$ i.i.d. continuous draws $$U_1, \dots, U_k$$. With probability $$1$$ they are all distinct, and by symmetry **every one of the $$k!$$ relative orderings is equally likely**! Exactly **1** out of those $$k!$$ orderings satisfies $$U_1 < U_2 < \dots < U_k$$, so:

$$
E[I_k] = P(U_1 < U_2 < \dots < U_k) = \frac{1}{k!}
$$

Summing over $$k = 1, 2, 3, \dots$$ and recalling the Taylor series $$e = \sum_{k=0}^\infty \frac{1}{k!} = 1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \dots$$:

$$
E[L_{\text{inc}}] = \sum_{k=1}^{\infty} \frac{1}{k!} = \left(\sum_{k=0}^{\infty} \frac{1}{k!}\right) - 1 = e - 1 \approx 1.7183
$$

And if you count the extra "streak-breaker" draw $$U_{k+1}$$ that told you to stop:

$$
E[N] = E[L_{\text{inc}}] + 1 = e \approx 2.7183\text{ draws}
$$

</details>

<details>

<summary>[FACEBOOK] Expected Value of a Geometric Random Variable</summary>

Let $$X \sim \text{Geometric}(p)$$ be the number of independent Bernoulli$$(p)$$ trials needed to achieve the first success (with $$0 < p \le 1$$). Derive $$E[X] = \frac{1}{p}$$.

**Answer**

The PMF of $$X$$ is $$P(X = k) = (1 - p)^{k - 1} p$$ for $$k = 1, 2, 3, \dots$$. Let $$q = 1 - p$$ for tidy algebra. There are two clean derivations:

**Method 1: First-step conditioning (fastest in an interview!)**
On trial #1:
* With probability $$p$$, you succeed immediately (total trials $$= 1$$).
* With probability $$q = 1 - p$$, you fail (wasting $$1$$ trial), and by memorylessness you start over needing $$E[X]$$ more trials!

$$
E[X] = p(1) + (1 - p)(1 + E[X]) = 1 + (1 - p)E[X]
$$

Subtract $$(1 - p)E[X]$$ from both sides:

$$
p\,E[X] = 1 \implies E[X] = \frac{1}{p}
$$

**Method 2: Direct infinite series (calculus / telescoping sum)**

$$
E[X] = \sum_{k=1}^{\infty} k\,q^{k-1} p = p \sum_{k=1}^{\infty} \frac{d}{dq}\left(q^k\right) = p\,\frac{d}{dq}\left(\sum_{k=1}^{\infty} q^k\right)
$$

Using the geometric series $$\sum_{k=1}^{\infty} q^k = \frac{q}{1 - q}$$ (valid for $$|q| < 1$$):

$$
E[X] = p\,\frac{d}{dq}\left(\frac{q}{1 - q}\right) = p \cdot \frac{(1 - q) - q(-1)}{(1 - q)^2} = \frac{p}{(1 - q)^2} = \frac{p}{p^2} = \frac{1}{p}
$$

*(Sanity check: for a fair coin $$p = \frac{1}{2}$$, you expect $$\frac{1}{0.5} = 2$$ flips to see the first heads; for a die roll $$p = \frac{1}{6}$$, $$\frac{1}{1/6} = 6$$ rolls to see the first 6!)*

</details>

<details>

<summary>[MORGAN STANLEY] Moment Generating Function (MGF) of a Normal Distribution</summary>

What is a Moment Generating Function (MGF), why is it useful, and how do you derive the MGF of $$X \sim \mathcal{N}(\mu, \sigma^2)$$?

**Answer**

The **Moment Generating Function** of a random variable $$X$$ is defined (where the expectation exists for $$t$$ in a neighborhood of $$0$$) as:

$$
M_X(t) = E\left[e^{tX}\right]
$$

**Why it is useful:**
1. **Generates moments on demand:** Differentiating $$k$$ times and evaluating at $$t = 0$$ gives the $$k$$-th raw moment $$M_X^{(k)}(0) = E[X^k]$$.
2. **Uniquely identifies distributions:** Two distributions with the same MGF (on an open interval around $$0$$) are the *same* distribution!
3. **Turns sums into products:** For independent $$X$$ and $$Y$$, $$M_{X+Y}(t) = E[e^{tX}e^{tY}] = M_X(t)M_Y(t)$$—a huge shortcut for proving sums of Normals or Poissons stay in the same family.

**Deriving the MGF for $$Z \sim \mathcal{N}(0, 1)$$ first:**

$$
M_Z(t) = \int_{-\infty}^{\infty} e^{tz} \frac{1}{\sqrt{2\pi}} e^{-z^2/2}\,dz = \int_{-\infty}^{\infty} \frac{1}{\sqrt{2\pi}} \exp\left(-\frac{z^2 - 2tz}{2}\right) dz
$$

Complete the square in the exponent: $$z^2 - 2tz = (z - t)^2 - t^2$$. Pull $$e^{t^2/2}$$ outside the integral:

$$
M_Z(t) = e^{t^2/2} \int_{-\infty}^{\infty} \frac{1}{\sqrt{2\pi}} \exp\left(-\frac{(z - t)^2}{2}\right) dz = e^{t^2/2} \cdot 1 = e^{t^2/2}
$$

*(That leftover integral equals $$1$$ because it is the PDF of a $$\mathcal{N}(t, 1)$$ normal distribution!)*

**Extending to general $$X = \mu + \sigma Z \sim \mathcal{N}(\mu, \sigma^2)$$:**

$$
M_X(t) = E\left[e^{t(\mu + \sigma Z)}\right] = e^{\mu t} E\left[e^{(\sigma t)Z}\right] = e^{\mu t} M_Z(\sigma t) = \exp\left(\mu t + \frac{1}{2}\sigma^2 t^2\right)
$$

**Sanity check via derivatives:** $$M_X'(t) = (\mu + \sigma^2 t)M_X(t) \implies M_X'(0) = \mu = E[X]$$, and $$M_X''(0) = \sigma^2 + \mu^2 = E[X^2]$$!

</details>

<details>

<summary>[CITADEL] Expectation of a Log-Normal Random Variable</summary>

Suppose $$\ln X \sim \mathcal{N}(0, 1)$$. What is $$E[X]$$?

**Answer**

*(Watch out for the classic Jensen's inequality trap: $$E[X]$$ is **not** $$e^{E[\ln X]} = e^0 = 1$$! Because $$f(y) = e^y$$ is strictly convex, $$E[e^Y] > e^{E[Y]} = 1$$.)*

Let $$Y = \ln X \sim \mathcal{N}(0, 1)$$, so $$X = e^Y$$. Look at what $$E[X]$$ literally is:

$$
E[X] = E\left[e^{1 \cdot Y}\right] = M_Y(1)
$$

That's just the **MGF of a standard normal evaluated at $$t = 1$$**! Since $$M_Y(t) = e^{t^2/2}$$ (or by completing the square directly in $$\int_{-\infty}^\infty e^y \frac{1}{\sqrt{2\pi}}e^{-y^2/2}\,dy$$):

$$
E[X] = M_Y(1) = e^{1^2/2} = \sqrt{e} \approx 1.6487
$$

*(More generally, if $$\ln X \sim \mathcal{N}(\mu, \sigma^2)$$, then $$E[X] = M_Y(1) = e^{\mu + \sigma^2 / 2}$$, which shows up constantly in quantitative finance for log-normal stock prices!)*

</details>

<details>

<summary>[GOOGLE] Blended Mean and Standard Deviation Across Subsets</summary>

You split a dataset into two disjoint subsets with known sizes $$n_1, n_2$$, means $$\bar{x}_1, \bar{x}_2$$, and standard deviations $$s_1, s_2$$ (without access to the raw rows). How do you compute the overall (blended) mean and standard deviation—and how does the formula generalize to $$K$$ subsets?

**Answer**

**1. Blended Mean (weighted average by group size)**
Because $$\bar{x}_k = \frac{1}{n_k}\sum_{i \in G_k} x_i$$, the total sum is $$n_1\bar{x}_1 + n_2\bar{x}_2$$, so for two subsets and $$K$$ subsets:

$$
\bar{x} = \frac{n_1\bar{x}_1 + n_2\bar{x}_2}{n_1 + n_2}, \qquad \bar{x} = \frac{\sum_{k=1}^{K} n_k \bar{x}_k}{N}, \quad \text{where } N = \sum_{k=1}^{K} n_k
$$

**2. Blended Variance & Standard Deviation (Law of Total Variance!)**
*(Common trap: you **cannot** just average $$s_1$$ and $$s_2$$, because the group means $$\bar{x}_1$$ and $$\bar{x}_2$$ might sit miles apart!)*

For each point $$x_i$$ in group $$k$$, write $$x_i - \bar{x} = (x_i - \bar{x}_k) + (\bar{x}_k - \bar{x})$$. When you square and sum across group $$k$$, the cross term vanishes because $$\sum_{i \in G_k}(x_i - \bar{x}_k) = 0$$:

$$
\sum_{i \in G_k} (x_i - \bar{x})^2 = \sum_{i \in G_k} (x_i - \bar{x}_k)^2 + n_k(\bar{x}_k - \bar{x})^2
$$

Now check whether $$s_k$$ uses population ($$n_k$$) or sample Bessel-corrected ($$n_k - 1$$) denominators:

* **Population standard deviation (denominator $$N$$):**

$$
\sigma_{\text{total}} = \sqrt{\frac{\sum_{k=1}^{K} n_k\big(\sigma_k^2 + (\bar{x}_k - \bar{x})^2\big)}{N}}
$$

* **Sample standard deviation (Bessel-corrected denominator $$N - 1$$):** Since $$\sum_{i \in G_k}(x_i - \bar{x}_k)^2 = (n_k - 1)s_k^2$$:

$$
s_{\text{total}} = \sqrt{\frac{\sum_{k=1}^{K}\big[(n_k - 1)s_k^2 + n_k(\bar{x}_k - \bar{x})^2\big]}{N - 1}}
$$

**Sanity check:** Take Group 1 $$= \{0, 0\}$$ ($$\bar{x}_1 = 0, s_1 = 0$$) and Group 2 $$= \{10, 10\}$$ ($$\bar{x}_2 = 10, s_2 = 0$$). Both within-group variances are $$0$$, yet $$\bar{x} = 5$$ and the combined variance isn't $$0$$—the between-group term $$n_k(\bar{x}_k - \bar{x})^2$$ gives population $$\sigma_{\text{total}} = \sqrt{\frac{2(25) + 2(25)}{4}} = 5$$!

</details>

<details>

<summary>[LYFT] Uniform Sampling Inside a Circle</summary>

How do you generate points **uniformly at random** inside a circular disk of radius $$R$$ centered at the origin?

**Answer**

**First, dodge the #1 interview trap!**
If you naively draw $$\theta \sim \text{Uniform}(0, 2\pi)$$ and $$r \sim \text{Uniform}(0, R)$$, then set $$x = r\cos\theta,\ y = r\sin\theta$$, your points will **clump heavily near the center**! Why? Because the ring between radius $$r$$ and $$r + dr$$ has area $$2\pi r\,dr$$, which grows linearly with $$r$$—an outer ring near $$R$$ has much more area than a tiny inner ring near $$0$$!

**Correct Method 1: Inverse Transform Sampling in Polar Coordinates**
For a point to be uniform by *area* inside the disk of area $$\pi R^2$$, the probability that its radius falls within $$[0, r]$$ must equal the area ratio:

$$
F_R(r) = P(\text{radius} \le r) = \frac{\pi r^2}{\pi R^2} = \frac{r^2}{R^2}, \quad 0 \le r \le R
$$

*(Differentiating gives the PDF $$f_R(r) = \frac{2r}{R^2}$$, proportional to $$r$$.)*

Now set $$F_R(r) = U$$ where $$U \sim \text{Uniform}(0, 1)$$ and solve for $$r$$:

$$
\frac{r^2}{R^2} = U \implies r = R\sqrt{U}
$$

So the exact recipe is:
1. Sample $$\theta \sim \text{Uniform}(0, 2\pi)$$.
2. Sample $$U \sim \text{Uniform}(0, 1)$$ independently, and set $$r = R\sqrt{U}$$.
3. Return $$x = r\cos\theta,\ y = r\sin\theta$$.

**Sanity check:** Does the inner circle of radius $$R/2$$ get $$25\%$$ of the points (matching its $$\frac{1}{4}$$ area)? With $$r = R\sqrt{U}$$, $$P(r \le R/2) = P(\sqrt{U} \le 1/2) = P(U \le 1/4) = 25\%$$! (With naive $$r \sim U(0, R)$$, it would get $$50\%$$—way too crowded!)

**Alternative Method 2 (Rejection Sampling):** Draw $$(x, y)$$ independently from $$\text{Uniform}(-R, R)$$ inside the bounding square and accept whenever $$x^2 + y^2 \le R^2$$ (acceptance rate $$\frac{\pi}{4} \approx 78.5\%$$).

</details>

<details>

<summary>[TWO SIGMA] Expected Uniform Draws Until Sum Exceeds 1</summary>

You repeatedly draw independent random variables $$U_1, U_2, \dots \sim \text{Uniform}(0, 1)$$ and stop as soon as their running sum strictly exceeds $$1$$. What is the expected number of draws you make?

**Answer**

Believe it or not, the answer is **$$e \approx 2.71828$$**! Here are two gorgeous ways to prove it:

**Method 1: Tail-sum trick using the simplex volume**
Let $$N$$ be the number of draws until $$U_1 + \dots + U_N > 1$$. For any non-negative integer random variable, $$E[N] = \sum_{n=0}^{\infty} P(N > n)$$.

When is $$N > n$$? Exactly when the first $$n$$ draws still haven't beaten $$1$$:

$$
P(N > n) = P(U_1 + U_2 + \dots + U_n \le 1)
$$

In $$n$$-dimensional space $$[0, 1]^n$$, the region $$\{u_1, \dots, u_n \ge 0 : u_1 + \dots + u_n \le 1\}$$ is the standard $$n$$-simplex, whose volume is $$\frac{1}{n!}$$! *(Check: $$n=1$$ gives interval length $$1$$; $$n=2$$ gives right triangle area $$\frac{1}{2}$$; $$n=3$$ gives pyramid volume $$\frac{1}{6}$$.)*

Summing over $$n = 0, 1, 2, \dots$$:

$$
E[N] = \sum_{n=0}^{\infty} \frac{1}{n!} = 1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \dots = e \approx 2.718
$$

**Method 2: Differential equation via conditioning on $$U_1$$**
Generalize the target from $$1$$ to $$t \in [0, 1]$$, and let $$m(t) = E[N_t]$$ be the expected draws to exceed $$t$$. Conditioning on the first draw $$U_1 = x \in [0, 1]$$:
* If $$x > t$$, we stop immediately ($$1$$ draw).
* If $$x \le t$$, we still need to exceed $$t - x$$, taking $$1 + m(t - x)$$ draws.

Integrating over $$x \in [0, 1]$$ (noting the second term only contributes for $$x \le t$$):

$$
m(t) = 1 + \int_0^t m(t - x)\,dx = 1 + \int_0^t m(u)\,du
$$

Differentiate both sides with respect to $$t$$: $$m'(t) = m(t)$$. With boundary condition $$m(0) = 1$$ (since $$U_1 > 0$$ with probability $$1$$), the unique solution is $$m(t) = e^t$$—so $$m(1) = e$$!

</details>

<details>

<summary>[MORGAN STANLEY] Maximum Likelihood Estimates of a Gaussian Distribution</summary>

Given $$n$$ i.i.d. observations $$x_1, x_2, \dots, x_n$$ drawn from a univariate Gaussian distribution $$\mathcal{N}(\mu, \sigma^2)$$, derive the Maximum Likelihood Estimates (MLE) for $$\mu$$ and $$\sigma^2$$. Is the MLE for variance unbiased?

**Answer**

This is a friendly rite-of-passage derivation: turn a scary product of exponentials into a sum using logarithms, take two clean derivatives, and enjoy the intuition!

**Step 1: Write the Log-Likelihood**

Since observations are i.i.d., the joint likelihood is:

$$L(\mu, \sigma^2) = \prod_{i=1}^{n} \frac{1}{\sqrt{2\pi \sigma^2}} \exp\left(-\frac{(x_i - \mu)^2}{2\sigma^2}\right)$$

Taking the natural logarithm gives the log-likelihood $$\ell(\mu, \sigma^2)$$:

$$\ell(\mu, \sigma^2) = -\frac{n}{2}\ln(2\pi) - \frac{n}{2}\ln(\sigma^2) - \frac{1}{2\sigma^2}\sum_{i=1}^{n}(x_i - \mu)^2$$

**Step 2: Maximize with Respect to $$\mu$$**

Take the partial derivative with respect to $$\mu$$ and set it to $$0$$:

$$\frac{\partial \ell}{\partial \mu} = \frac{1}{\sigma^2}\sum_{i=1}^{n}(x_i - \mu) = 0 \implies \sum_{i=1}^{n} x_i = n\mu \implies \hat{\mu}_{\text{MLE}} = \frac{1}{n}\sum_{i=1}^{n} x_i = \bar{x}$$

Your best guess for the center is simply the **sample mean**!

**Step 3: Maximize with Respect to $$\sigma^2$$**

Treat $$v = \sigma^2$$ as a single variable, differentiate $$\ell$$ with respect to $$v$$, and set to $$0$$:

$$\frac{\partial \ell}{\partial v} = -\frac{n}{2v} + \frac{1}{2v^2}\sum_{i=1}^{n}(x_i - \hat{\mu})^2 = 0$$

Multiply both sides by $$2v^2$$ (assuming $$v > 0$$):

$$-nv + \sum_{i=1}^{n}(x_i - \bar{x})^2 = 0 \implies \hat{\sigma}^2_{\text{MLE}} = \frac{1}{n}\sum_{i=1}^{n}(x_i - \bar{x})^2$$

**Bonus Trap — Is $$\hat{\sigma}^2_{\text{MLE}}$$ Unbiased?**

Nope! Because $$\bar{x}$$ hugs the sample slightly closer than the true unknown $$\mu$$, dividing by $$n$$ systematically *underestimates* the true variance: $$\mathbb{E}[\hat{\sigma}^2_{\text{MLE}}] = \frac{n-1}{n}\sigma^2$$. Using Bessel's correction ($$\frac{1}{n-1}$$) gives the unbiased sample variance $$s^2$$!

</details>
