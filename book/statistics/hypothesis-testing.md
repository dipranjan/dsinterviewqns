---
description: >-
  Hypothesis testing is the process used to evaluate the strength of evidence
  from the sample and provides a framework for making determinations related to
  the population
---

# Hypothesis Testing

## Inferential Statistics

Sometimes, you may require a very large amount of data for your analysis which may need too much time and resources to acquire. In such situations, you are forced to work with a smaller sample of the data, instead of having the entire data to work with.

Situations like these arise all the time at big companies like Amazon. For example, say the Amazon QC department wants to know what proportion of the products in its warehouses are defective. Instead of going through all of its products (which would be a lot!), the Amazon QC team can just check a small sample of 1,000 products and then find, for this sample, the defect rate (i.e. the proportion of defective products). Then, based on this sample's defect rate, the team can "infer" what the defect rate is for all the products in the warehouses. **This process of “inferring” insights from sample data is called “Inferential Statistics”.**

## Hypothesis Testing

Hypothesis testing is used to confirm your conclusions about the population parameter. Through this we can conclude if there is enough evidence to confirm the hypothesis about the population.

* $$H_0 =$$ null hypothesis, what is already present; always has the following signs: = OR ≤ OR ≥
* $$H_1 =$$ alternate hypothesis, a challenge to the null hypothesis; always has the following signs: ≠ OR > OR <

### Steps

[📖Source](https://en.wikipedia.org/wiki/Statistical_hypothesis_testing)

* There is an initial research hypothesis of which the truth is unknown.
* The first step is to state the relevant null and alternative hypotheses. This is important, as mis-stating the hypotheses will muddy the rest of the process.
* The second step is to consider the statistical assumptions being made about the sample in doing the test; for example, assumptions about the statistical independence or about the form of the distributions of the observations. This is equally important as invalid assumptions will mean that the results of the test are invalid.
* Decide which test is appropriate, and state the relevant test statistic $$T$$.
* Derive the distribution of the test statistic under the null hypothesis from the assumptions. In standard cases this will be a well-known result. For example, the test statistic might follow a Student's t distribution with known degrees of freedom, or a normal distribution with known mean and variance. If the distribution of the test statistic is completely fixed by the null hypothesis, we call the hypothesis simple, otherwise it is called composite.
* Select a significance level ($$\alpha$$), a probability threshold below which the null hypothesis will be rejected. Common values are $$5%$$ and $$1%$$.
* The distribution of the test statistic under the null hypothesis partitions the possible values of T into those for which the null hypothesis is rejected—the so-called critical region—and those for which it is not. The probability of the critical region is $$\alpha$$. In the case of a composite null hypothesis, the maximal probability of the critical region is $$\alpha$$.
* Compute from the observations the observed value $$t_{obs}$$ of the test statistic $$T$$.
* Decide to either reject the null hypothesis in favor of the alternative or not reject it. The decision rule is to reject the null hypothesis $$H_0$$ if the observed value $$t_{obs}$$ is in the critical region, and not to reject the null hypothesis otherwise.

A common alternative formulation of this process goes as follows:

* Compute from the observations the observed value $$t_{obs}$$of the test statistic $$T$$.
* Calculate the $$p$$-value. This is the probability, under the null hypothesis, of sampling a test statistic at least as extreme as that which was observed (the maximal probability of that event, if the hypothesis is composite).
* Reject the null hypothesis, in favor of the alternative hypothesis, if and only if the $$p$$-value is less than (or equal to) the significance level (the selected probability) threshold ($$\alpha$$), for example $$0.05$$ or $$0.01$$.

The former process was advantageous in the past when only tables of test statistics at common probability thresholds were available. It allowed a decision to be made without the calculation of a probability. It was adequate for classwork and for operational use, but it was deficient for reporting results. The latter process relied on extensive tables or on computational support not always available. The explicit calculation of a probability is useful for reporting. The calculations are now trivially performed with appropriate software.

The difference in the two processes applied to the Radioactive suitcase example (below):

* "The Geiger-counter reading is $$10$$. The limit is $$9$$. Check the suitcase."
* "The Geiger-counter reading is high; $$97%$$ of safe suitcases have lower readings. The limit is $$95%$$. Check the suitcase."

The former report is adequate, the latter gives a more detailed explanation of the data and the reason why the suitcase is being checked.

### Example

A manufacturer claims that the average life of its products is $$36$$ months. An auditor selects a sample of $$49$$ units of the product and calculates the average life to be $$34.5$$ months. The population standard deviation is $$4$$ months. Test the manufacturer's claim at $$3%$$ significance level.

So as per the above problem:

* $$H_0 : \mu = 36$$ months
* $$H_1 : \mu ≠ 36$$ months

$$\alpha = 3%$$ or $$0.03$$ $$\sigma = 4$$ $$N = 49$$

First, we will take a look into the Critical-value method:

In this case we will have critical region at both sides with total area of $$0.03$$.

So, the area to the right = $$0.015$$, which means that area till UCV (cumulative probability till that point) $$= 1-0.015=0.985$$

$$z$$-score of cumulative probability of UCV ($$Z\_c$$ in this case) $$= z$$-score of $$0.985 = 2.17$$

Calculating the critical values UCV/LCV $$= \mu \pm Z_c * \frac{\sigma}{\sqrt{N}}$$

UCV/LCV $$= 36 \pm 2.17 * \frac{4}{\sqrt{49}} = 37.24 \text{ and } 34.76$$

Now as the sample mean $$34.5$$ is not between UCV and LCV hence we reject the null hypothesis.

<figure><img src="../.gitbook/assets/image10 (1).png" alt=""><figcaption></figcaption></figure>

Now let's solve it using the $$p$$-value method:

Calculate the $$z$$-score of $$34.5 = \frac{\bar{x} -\mu}{\frac{\sigma}{\sqrt{N}}} = -2.62$$

Calculate the p-value from [table](https://goodcalculators.com/p-value-calculator/) $$= 0.0044$$, which is cumulative area till sample point

As this it is in the left-hand side hence there is no need to subtract from $$1$$.

Now this will be a 2-tailed test as we are checking for inequality, we need to multiply by $$2 = 0.0088$$, _remember 1-tailed test provides more power to detect an effect because the entire weight is allocated to one direction only._

As $$p$$-value is $$< \alpha$$ so, we reject null-hypothesis.

### Errors in Hypothesis Testing

<figure><img src="../.gitbook/assets/image11.png" alt=""><figcaption><p>Types of Error in Hypothesis Testing (<a href="https://www.sixsigmadaily.com/type-i-and-type-ii-errors-in-hypothesis-testing/">SOURCE</a>)</p></figcaption></figure>

### Types of Test

1. **Z-Test**:
   * **Purpose**: Used to test hypotheses about a population mean when the population standard deviation is known.
   * **Example**: Suppose you want to test if the average weight of a sample of 50 apples is significantly different from 150 grams (population mean). You know the population standard deviation is 10 grams.
2. **T-Test**:
   * **Purpose**: Used to test hypotheses about a population mean when the population standard deviation is unknown or when dealing with small sample sizes.
   * **Example**: You want to test if a new drug has a statistically significant effect on blood pressure. You collect data from 30 patients before and after treatment and perform a t-test to compare the means.
3. **Chi-Square Test**:
   * **Purpose**: Used to test the independence of categorical variables or goodness-of-fit of observed data to an expected distribution.
   * **Example**: You want to determine if there is an association between smoking habits (smoker, non-smoker) and the incidence of lung cancer (yes, no) in a population. You create a contingency table and perform a chi-square test for independence.
4. **ANOVA (Analysis of Variance)**:
   * **Purpose**: Used to compare means of more than two groups to determine if there are statistically significant differences among them.
   * **Example**: You have data on test scores from three different teaching methods (A, B, C). You want to determine if there is a significant difference in mean test scores between the methods.
5. **Paired T-Test**:
   * **Purpose**: Used to compare the means of two related groups (e.g., before and after treatment) to determine if there is a significant difference.
   * **Example**: You measure the blood pressure of the same group of patients before and after a 6-week exercise program to see if there is a significant change.
6. **Wilcoxon Rank-Sum Test (Mann-Whitney U Test)**:
   * **Purpose**: Used to compare two independent groups when the data is not normally distributed or when ordinal data is involved.
   * **Example**: You want to determine if there is a significant difference in test scores between students who received tutoring and those who did not. The data is not normally distributed.
7. **Fisher's Exact Test**:
   * **Purpose**: Used to test the independence of two categorical variables in a 2x2 contingency table, especially when sample sizes are small.
   * **Example**: You want to determine if there's an association between gender (male, female) and the success of a medical treatment (success, failure) in a small sample of patients.
8. **K-Sample Anderson-Darling Test**:
   * **Purpose**: Used to compare the distribution of multiple independent samples to determine if they come from the same population.
   * **Example**: You have three different groups of people, and you want to test if their ages are drawn from the same population distribution.

These are just a few examples of hypothesis tests, and there are many more specific tests designed for different types of data and research questions. The choice of which test to use depends on the nature of your data, the research question, and the assumptions of the test.

### Z-Test vs. t-Test

Both tests evaluate hypotheses about a mean (or proportion for the Z-test) when the sampling distribution is normal—either because the underlying population is normal or because $$n \ge 30$$ lets the Central Limit Theorem kick in.

* **Z-Test (Known population variance $$\sigma^2$$, or proportions):**

$$
Z = \frac{\bar{X} - \mu_0}{\sigma / \sqrt{n}} \sim \mathcal{N}(0, 1)
$$

  For a **population proportion** $$p_0$$ (such as an A/B test conversion rate), provided $$np_0 \ge 10$$ and $$n(1 - p_0) \ge 10$$, we use the proportion Z-test:

$$
Z = \frac{\hat{p} - p_0}{\sqrt{p_0(1 - p_0) / n}}
$$

* **t-Test (Unknown population variance $$\sigma^2$$):** Replace $$\sigma$$ with the sample standard deviation $$s = \sqrt{\frac{1}{n-1}\sum_{i=1}^n (X_i - \bar{X})^2}$$. That extra uncertainty from estimating $$s$$ thickens the tails, giving a Student's *t*-distribution with $$n - 1$$ degrees of freedom:

$$
t = \frac{\bar{X} - \mu_0}{s / \sqrt{n}} \sim t_{n-1}
$$

  *(Rule of thumb: once $$n$$ gets large—say $$n > 100\text{–}200$$—the $$t_{n-1}$$ curve becomes practically indistinguishable from $$\mathcal{N}(0, 1)$$, though running a t-test is always safe when $$\sigma$$ is unknown.)*

### Chi-Squared Tests

The **Chi-squared ($$\chi^2$$) test** evaluates counts across discrete categories by comparing **Observed** frequencies $$O_i$$ against **Expected** frequencies $$E_i$$ under $$H_0$$:

$$
\chi^2 = \sum_{i} \frac{(O_i - E_i)^2}{E_i}
$$

* **Goodness-of-Fit Test:** Checks whether one categorical variable matches a target distribution (e.g., testing if a 6-sided die is fair, or running a **Sample Ratio Mismatch (SRM)** check on a 50/50 A/B split). With $$k$$ categories, degrees of freedom $$= k - 1$$.
* **Test of Independence:** Uses a two-way contingency table ($$r$$ rows $$\times$$ $$c$$ columns) to test whether two categorical variables are independent (e.g., device type vs. churn). Expected count in cell $$(i, j)$$ is $$E_{ij} = \frac{(\text{row } i \text{ total})(\text{col } j \text{ total})}{N}$$, with degrees of freedom $$= (r - 1)(c - 1)$$. *(Rule of thumb: aim for $$E_i \ge 5$$ in each cell; for tiny 2$$\times$$2 counts, switch to Fisher's Exact Test.)*

### Statistical Power & Confidence Intervals

* **Type I Error ($$\alpha$$ — False Positive):** Rejecting $$H_0$$ when $$H_0$$ is actually true (crying wolf when nothing changed).
* **Type II Error ($$\beta$$ — False Negative):** Failing to reject $$H_0$$ when $$H_1$$ is true (missing a real effect).
* **Confidence Level ($$1 - \alpha$$) & Statistical Power ($$1 - \beta$$):** Power is the probability of correctly detecting a true effect of a given size (often set to $$80\%$$ alongside $$\alpha = 0.05$$). Increasing **sample size $$n$$** or looking for a larger **Minimum Detectable Effect (MDE)** raises power; higher noise $$\sigma$$ lowers power.
* **Confidence Intervals (CI):** A $$(1 - \alpha)$$ confidence interval gives a plausible range for the true parameter—if you repeated the experiment many times, $$(1 - \alpha)$$ of those intervals would trap the true value:

$$
\bar{x} \pm z_{1-\alpha/2}\frac{\sigma}{\sqrt{n}} \quad \text{(or } t_{n-1, 1-\alpha/2}\frac{s}{\sqrt{n}}\text{)}, \qquad \hat{p} \pm z_{1-\alpha/2}\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}
$$

  Notice the handy duality: for a two-sided test at level $$\alpha$$, we reject $$H_0: \theta = \theta_0$$ if and only if $$\theta_0$$ falls **outside** the $$(1 - \alpha)$$ confidence interval!
* **Multiple Testing Trap:** Running $$m$$ independent tests at $$\alpha = 0.05$$ gives roughly a $$1 - (1 - \alpha)^m$$ chance of at least one false alarm (for $$m = 100$$, you expect $$5$$ bogus "discoveries"!). Adjusting the per-test threshold to $$\alpha / m$$ (**Bonferroni correction**) controls the family-wise error rate, though at the cost of lower power (higher $$\beta$$).

## Questions

<details>

<summary>Limitations of p-value</summary>

Can you tell some limitations of p-value?

**Answer**

Some limitations of p-value are as follows:

* p-value does not give the probability of how true the null hypothesis was. It just gives a binary decision on if it can be rejected or not
* p-value does not consider how precise the effect is (as it assumes we know the sample size, does not tell much about sample size)

</details>

<details>

<summary>Considerations for t-test</summary>

You are testing hundreds of hypotheses with a t-test, what considerations should be made?

**Answer**

Type 1 error will scale the more the number of t-tests are run. If $$\alpha = 0.05$$ then there is $$5%$$ chance of Type 1 error on a single test, then across many tests $$p(Type I)$$ will increase. For example, with 2 tests:

$$P(\text{type I error}) = p(\text{type I error on A OR type I error on B})$$ $$= 2p(\text{type I error on single test}) - p(\text{type I error on A AND type I error on B})$$ $$= 2*.05 - .05^2 (\text{assuming independence of tests}) = 0.5 - .025 = .075$$

If you want your $$p(type I error)$$ across n-tests to remain at $$5%$$, you will need to decrease the $$\alpha$$ in each individual test. Bonferroni correction can be applied. Basically, alpha will be reduced to alpha/n. n is number of experiments you are running.

Otherwise, you can try and run an F-test to start in order to identify if a least $$1$$ test sees some significant effect. Then run a t-test on the specific experiment with the highest effect size. Granted, the p-value of the test will also depend on the variance of the sample in the given test, if we assume constant variance across tests, then the test with the highest effect size is in expectation the best performing test. Only running a single t-test will keep your p(type I error) low.

</details>

<details>

<summary>Explain selection bias</summary>

📖[Source](https://towardsdatascience.com/40-statistics-interview-problems-and-answers-for-data-scientists-6971a02b7eee)

Explain selection bias (with regard to a dataset, not variable selection). Why is it important? How can data management procedures such as missing data handling make it worse?

**Answer**

Selection bias is the phenomenon of selecting individuals, groups or data for analysis in such a way that proper randomization is not achieved, ultimately resulting in a sample that is not representative of the population. Understanding and identifying selection bias is important because it can significantly skew results and provide false insights about a particular population group. Types of selection bias include:

* sampling bias: a biased sample caused by non-random sampling
* time interval: selecting a specific time frame that supports the desired conclusion. e.g., conducting a sales analysis near Christmas.
* exposure: includes clinical susceptibility bias, protopathic bias, indication bias. Read more here.
* data: includes cherry-picking, suppressing evidence, and the fallacy of incomplete evidence.
* attrition: attrition bias is similar to survivorship bias, where only those that ‘survived’ a long process are included in an analysis, or failure bias, where those that ‘failed’ are only included
* observer selection: related to the Anthropic principle, which is a philosophical consideration that any data we collect about the universe is filtered by the fact that, in order for it to be observable, it must be compatible with the conscious and sapient life that observes it.

Handling missing data can make selection bias worse because different methods impact the data in different ways. For example, if you replace null values with the mean of the data, you are adding bias in the sense that you’re assuming that the data is not as spread out as it might actually be.

</details>

<details>

<summary>[LYFT] Coin Flips Needed to Detect Bias</summary>

Suppose you have a biased coin that lands on heads $$60\%$$ of the time. How many coin flips are required to detect that the coin is unfair?

**Answer**

Because coin flips are random, there is no single deterministic flip count that guarantees detection; instead, we frame this as a **statistical power / sample size** problem for testing a single proportion:

* **Null hypothesis:** $$H_0: p = p_0 = 0.50$$ (fair coin)
* **Alternative hypothesis:** $$H_1: p \neq 0.50$$ (two-sided test), where the true probability is $$p_1 = 0.60$$ (effect size $$\Delta = |p_1 - p_0| = 0.10$$)

To solve for sample size $$n$$, we choose standard thresholds:

* **Significance level:** $$\alpha = 0.05$$ (two-sided critical value $$z_{1-\alpha/2} \approx 1.96$$)
* **Statistical power:** $$1 - \beta = 0.80$$ (so $$\beta = 0.20$$ and $$z_{1-\beta} \approx 0.842$$)

Using the normal-approximation sample-size formula for a one-sample proportion test:

$$
n = \left(\frac{z_{1-\alpha/2}\sqrt{p_0(1-p_0)} + z_{1-\beta}\sqrt{p_1(1-p_1)}}{p_1 - p_0}\right)^2
$$

Substituting $$p_0(1-p_0) = 0.25$$ and $$p_1(1-p_1) = 0.24$$:

$$
n = \left(\frac{1.96\sqrt{0.25} + 0.842\sqrt{0.24}}{0.10}\right)^2 = \left(\frac{0.98 + 0.412}{0.10}\right)^2 \approx (13.92)^2 \approx 194\text{ flips}
$$

*(Note: Using the quick mental-math rule of thumb for one-sample tests at $$\alpha=0.05$$ and $$80\%$$ power, $$n \approx \frac{8\,p_0(1-p_0)}{\Delta^2} = \frac{8 \times 0.25}{0.01} = 200$$ flips. If you only ask when the expected count $$0.6n$$ crosses the $$95\%$$ significance boundary $$0.5n + 1.96\sqrt{0.25n}$$—corresponding to $$50\%$$ power—you get $$n \approx 96$$ flips.)*

</details>

<details>

<summary>[GOOGLE] Is the Coin Biased?</summary>

A coin is tossed $$1000$$ times and lands on heads $$550$$ times. Would you conclude that the coin is biased? Explain why or why not.

**Answer**

Yes—there is strong statistical evidence that the coin is biased.

Set up a two-sided hypothesis test for a proportion:

* $$H_0: p = 0.5$$ (the coin is fair)
* $$H_1: p \neq 0.5$$ (the coin is biased)

Under $$H_0$$, the number of heads $$X \sim \text{Binomial}(1000, 0.5)$$ has mean and standard deviation:

$$
\mu = np_0 = 1000 \times 0.5 = 500
$$

$$
\sigma = \sqrt{np_0(1 - p_0)} = \sqrt{1000 \times 0.5 \times 0.5} = \sqrt{250} \approx 15.81
$$

Because $$n$$ is large, $$X$$ is well-approximated by a normal distribution. Computing the $$z$$-score for observing $$550$$ heads:

$$
z = \frac{550 - 500}{\sqrt{250}} = \frac{50}{15.811} = \sqrt{10} \approx 3.16
$$

*(Equivalently, in terms of sample proportion $$\hat{p} = 0.55$$, the standard error under $$H_0$$ is $$\sqrt{\frac{0.25}{1000}} \approx 0.01581$$, giving $$z = \frac{0.55 - 0.50}{0.01581} \approx 3.16$$.)*

Since $$|z| \approx 3.16$$ exceeds both the $$\alpha = 0.05$$ critical value ($$1.96$$) and the $$\alpha = 0.01$$ critical value ($$2.58$$), the two-sided $$p$$-value is approximately $$0.0016$$ (exact binomial $$p \approx 0.0017$$). Therefore, we **reject the null hypothesis** and conclude the coin is very likely biased.

</details>

<details>

<summary>[UBER] Central Limit Theorem Explained</summary>

Explain the **Central Limit Theorem (CLT)** and why it is one of the most useful tools in data science.

**Answer**

**What the CLT says (in plain English + math):**
Pick almost *any* population distribution—symmetric, skewed, uniform, even binary coin flips—as long as it has a finite mean $$\mu$$ and finite variance $$\sigma^2$$. If you draw $$n$$ independent observations $$X_1, \dots, X_n$$ and compute their sample mean $$\bar{X}_n = \frac{1}{n}\sum_{i=1}^n X_i$$, then as $$n$$ grows large, the **distribution of $$\bar{X}_n$$ approaches a normal distribution**:

$$
\bar{X}_n \approx \mathcal{N}\left(\mu,\, \frac{\sigma^2}{n}\right) \qquad \Longleftrightarrow \qquad \frac{\bar{X}_n - \mu}{\sigma / \sqrt{n}} \xrightarrow{d} \mathcal{N}(0, 1)
$$

*(Note the magic $$\sqrt{n}$$ in the denominator: to cut your standard error in half, you need $$4\times$$ the sample size!)*

**Why data scientists rely on it every day:**
1. **A/B testing on non-normal metrics:** Individual user actions—like whether a rider books an Uber trip ($$0$$ or $$1$$) or how many dollars they spend (heavily right-skewed)—are definitely *not* Gaussian. Thanks to the CLT, the *average* conversion rate or mean spend across thousands of users *is* approximately normal, allowing us to run Z-tests, t-tests, and build confidence intervals!
2. **Uncertainty quantification without knowing the true distribution:** You don't need to guess the exact parametric shape of the raw data just to put error bars around a sample mean.

**Sanity check / caveat:** Heavily skewed or heavy-tailed metrics (like whale spenders in mobile games) need a larger $$n$$ than the textbook "$$n \ge 30$$" rule of thumb before $$\bar{X}_n$$ looks truly bell-shaped.

</details>

<details>

<summary>[FACEBOOK] Explaining Confidence Intervals to a Non-Technical Audience</summary>

How would you explain a **confidence interval** to a non-technical stakeholder (like a product manager or executive)?

**Answer**

Suppose you want to know the average daily time all users spend on an app, so you survey a random sample of $$1{,}000$$ users and get an average of $$24$$ minutes.

* **The point estimate ($$24$$ minutes)** is our single best guess—like throwing one dart at a target. Because we only sampled $$1{,}000$$ people instead of everyone on Earth, a different random sample of $$1{,}000$$ users might give $$23.5$$ or $$24.8$$ minutes.
* **The confidence interval (say, $$22.5$$ to $$25.5$$ minutes at $$95\%$$ confidence)** adds **honest error bars** around that guess. Think of it like a fishing net: if our data team ran this same sampling process $$100$$ separate times, about $$95$$ of the nets we cast would successfully capture the true population average!
* **Why stakeholders care:**
  * A **narrower** interval means higher precision (more data or less noisy behavior).
  * In an **A/B test**, if the $$95\%$$ confidence interval for our lift is $$[+1.2\%, +3.8\%]$$, we can be confident the feature actually helps because $$0\%$$ isn't even in the range. If it's $$[-0.5\%, +4.1\%]$$, the effect could still be zero—we need more data before popping the champagne!

*(Gentle precision note if pressed: for a fixed interval like $$[22.5, 25.5]$$, the true parameter is fixed—either inside or outside—so "$$95\%$$ confidence" describes the long-run reliability of the **method**, not a $$95\%$$ probability that the fixed parameter is wandering around!)*

</details>

<details>

<summary>[TWITTER] Common Pitfalls in A/B Testing</summary>

What are the most common pitfalls data scientists run into when running and analyzing A/B tests?

**Answer**

Even the cleanest statistical formula falls apart if the experiment itself goes sideways. Watch out for these classic traps:

1. **Unbalanced groups & Sample Ratio Mismatch (SRM):** If treatment and control differ in device type, geography, or user tenure—or if a 50/50 split mysteriously ends up 52/48—your "significant" lift may just be broken randomization. Always run pre-experiment balance checks and an SRM chi-square test!
2. **Peeking / stopping too early:** Checking the p-value every morning and launching the instant $$p < 0.05$$ inflates your false-positive rate far above $$5\%$$. Commit to a pre-calculated sample size (or use sequential testing) before peeking.
3. **Too short a test window (weekday/weekend & seasonality bias):** Running a test for 48 hours on Tuesday–Wednesday completely misses weekend behavior, holidays, or payroll cycles. Run for at least **1–2 full weeks** to cover weekly periodicity.
4. **Novelty & primacy effects:** Curious users often click a shiny new button just because it's new (inflating early treatment metrics), or resist a layout change out of muscle memory before adapting later.
5. **Multiple testing (fishing expedition):** Testing 20 variants or slicing by 20 user segments at $$\alpha = 0.05$$ practically guarantees a bogus winner (`1 - 0.95^20 ≈ 64%` chance of at least one false positive!). Use Bonferroni or FDR corrections, or designate one primary metric upfront.
6. **Network / interference effects (SUTVA violations):** On social platforms (like Twitter/X) or two-sided marketplaces (like Uber/Airbnb), treatment users can influence control users—making naive user-level randomization leak effects across arms.

</details>

<details>

<summary>[FACEBOOK] Coin Flip Hypothesis Test with Small Sample (n = 10)</summary>

You flip a coin $$10$$ times and get only $$1$$ head (and $$9$$ tails). What are your null hypothesis and $$p$$-value for testing whether the coin is fair?

**Answer**

**First, spot the trap:** Because $$n = 10$$ is tiny ($$np_0 = 5 < 10$$), you **cannot** invoke the Central Limit Theorem or use a normal Z-approximation! Instead, use the **exact Binomial distribution**!

**1. State the hypotheses**
* **Null hypothesis ($$H_0$$):** $$p = 0.5$$ (the coin is fair).
* **Alternative hypothesis ($$H_1$$):**
  * *One-sided* (testing specifically if the coin is biased toward tails): $$H_1: p < 0.5$$
  * *Two-sided* (testing if the coin is biased in *either* direction—usually safer unless specified beforehand!): $$H_1: p \neq 0.5$$

**2. Compute the exact $$p$$-value**
Remember: a $$p$$-value is the probability under $$H_0$$ of observing a result **at least as extreme** as what we saw—meaning $$0$$ heads *or* $$1$$ head (not just $$1$$ head alone!):

$$
P(X \le 1 \mid p = 0.5) = P(X = 0) + P(X = 1) = \frac{\binom{10}{0} + \binom{10}{1}}{2^{10}} = \frac{1 + 10}{1024} = \frac{11}{1024} \approx 0.0107 \quad (1.07\%)
$$

* **One-sided $$p$$-value:** $$\frac{11}{1024} \approx 0.0107$$
* **Two-sided $$p$$-value** (including the symmetric upper tail of $$9$$ or $$10$$ heads): $$2 \times \frac{11}{1024} = \frac{22}{1024} \approx 0.0215 \quad (2.15\%)$$

**Conclusion:** Under either a one-sided or two-sided test at $$\alpha = 0.05$$, since $$p < 0.05$$, we **reject $$H_0$$** and conclude there is statistically significant evidence that the coin is unfair (though at a stricter $$\alpha = 0.01$$, we would *fail* to reject!).

</details>

<details>

<summary>[UBER] Hypothesis Testing and P-Values in Plain English</summary>

How would you explain **hypothesis testing** and **p-values** in layman's terms?

**Answer**

Think of **hypothesis testing** like a courtroom trial!

1. **The Null Hypothesis ($$H_0$$) is "innocent until proven guilty":** It's our boring default assumption—for example, *"the new app checkout button makes zero difference"* or *"this coin is fair."*
2. **The Alternative Hypothesis ($$H_1$$)** is what we are trying to prove: *"the new checkout button actually changes conversion."*
3. **Collect evidence (run the experiment):** We randomly show the old button to Group A (control) and the new button to Group B (treatment) and measure the difference.
4. **The $$p$$-value is the "how surprised should I be?" meter:** It asks: *"Assuming the boring null hypothesis were actually true and the button did nothing, what is the probability of seeing a difference at least this big purely by random luck?"*
   * **Tiny $$p$$-value** (below our threshold $$\alpha$$, usually $$0.05$$): *"Whoa, seeing results this extreme by sheer luck is super unlikely—less than a 5% chance! Let's reject the boring null hypothesis and conclude the change is real."*
   * **Large $$p$$-value** ($$\ge 0.05$$): *"Honestly, this could easily happen by random noise alone. We don't have enough evidence to convict (reject $$H_0$$)."*

**Crucial reminder:** A $$p$$-value of $$0.03$$ does **not** mean there is a $$3\%$$ chance $$H_0$$ is true—it measures $$P(\text{data this extreme} \mid H_0 \text{ is true})$$!

</details>

<details>

<summary>[GROUPON] Type I vs. Type II Errors and Their Trade-Offs</summary>

What are **Type I** and **Type II** errors in hypothesis testing, and what is the trade-off between them?

**Answer**

Imagine a medical test or an A/B test where $$H_0$$ is *"no disease / no product lift"*:

| Reality \ Decision | Fail to Reject $$H_0$$ ("No effect") | Reject $$H_0$$ ("Effect detected!") |
| :--- | :--- | :--- |
| **$$H_0$$ is True** (no real effect) | Correct decision (confidence $$1 - \alpha$$) | **Type I Error ($$\alpha$$) — False Positive** |
| **$$H_1$$ is True** (real effect exists) | **Type II Error ($$\beta$$) — False Negative** | Correct decision (**Power** $$1 - \beta$$) |

* **Type I Error ($$\alpha$$, False Positive):** Declaring a difference when none exists (shipping a useless feature, or diagnosing a healthy patient as sick).
* **Type II Error ($$\beta$$, False Negative):** Missing a real difference (scrapping a great feature, or missing a real illness).

**The tug-of-war (trade-off) between $$\alpha$$ and $$\beta$$:**
For a **fixed sample size $$n$$**, lowering $$\alpha$$ (making your rejection bar much stricter, say $$\alpha = 0.001$$ instead of $$0.05$$) pushes the critical cutoff further out—which *automatically increases* $$\beta$$ (you miss more genuine effects, lowering power $$1 - \beta$$)! Conversely, raising $$\alpha$$ catches more real effects (lower $$\beta$$) at the cost of more false alarms.

* **How to choose:** Balance business costs! If a bad rollout risks crashing payments or harming patients, keep $$\alpha$$ very small. If missing a breakthrough feature is expensive and rolling back is cheap, tolerate a slightly higher $$\alpha$$ or raise power.
* **How to beat the trade-off:** The only way to shrink *both* $$\alpha$$ and $$\beta$$ simultaneously is to **increase the sample size $$n$$** (or reduce metric variance using techniques like CUPED)!

</details>

<details>

<summary>[MICROSOFT] Statistical Power Explained</summary>

Explain the statistical concept behind **power** and what factors control it.

**Answer**

**Statistical power** is the probability of correctly rejecting the null hypothesis $$H_0$$ when the alternative hypothesis $$H_1$$ is actually true—in plain English, your test's ability to **detect a real effect when one exists**:

$$
\text{Power} = P(\text{reject } H_0 \mid H_1 \text{ is true}) = 1 - \beta
$$

where $$\beta$$ is the Type II (false-negative) error rate. Industry standard usually targets **$$80\%$$ power** alongside $$\alpha = 0.05$$.

**What moves statistical power up or down?**
Think of separating two overlapping bell curves (the null distribution centered at $$\mu_0$$ and the alternative distribution centered at $$\mu_1 = \mu_0 + \Delta$$):

1. **Sample size ($$n$$) ↑ $$\implies$$ Power ↑:** Larger $$n$$ shrinks standard error $$\frac{\sigma}{\sqrt{n}}$$, making both curves skinnier so they overlap much less.
2. **Effect size / MDE ($$\Delta = |\mu_1 - \mu_0|$$) ↑ $$\implies$$ Power ↑:** Big differences (a 20% conversion jump) are way easier to spot than tiny ones (a 0.2% nudge).
3. **Population noise / variance ($$\sigma^2$$) ↑ $$\implies$$ Power ↓:** Noisier data blurs the curves together.
4. **Significance level ($$\alpha$$) ↑ $$\implies$$ Power ↑:** A looser rejection threshold catches more true positives, though it also lets in more false positives. *(Similarly, a one-tailed test has slightly more power in its chosen direction than a two-tailed test at the same $$\alpha$$.)*

**Why it matters in practice:** Before launching an A/B test, data scientists run a **power analysis** to solve for the minimum sample size $$n$$ needed to achieve $$80\%$$ power at a business-meaningful Minimum Detectable Effect (MDE).

</details>

<details>

<summary>[FACEBOOK] Z-Test vs. t-Test</summary>

What is a **Z-test**, and when should you use a **Z-test** versus a **t-test**?

**Answer**

A **Z-test** is a hypothesis test whose test statistic follows a **standard normal distribution $$\mathcal{N}(0, 1)$$** under $$H_0$$, whereas a **t-test** uses a **Student's *t*-distribution** (which looks like a bell curve with heavier tails to account for extra uncertainty).

**First check normality of the sample mean:**
For testing a population mean, either the raw population is approximately normal, OR the sample size is large enough (rule of thumb $$n \ge 30$$) for the **Central Limit Theorem** to make $$\bar{X}$$ approximately normal.

**When to pick Z-test vs. t-test:**

| Situation | Use | Test Statistic |
| :--- | :--- | :--- |
| **Population std dev $$\sigma$$ is KNOWN** | **Z-test** | $$Z = \frac{\bar{X} - \mu_0}{\sigma / \sqrt{n}} \sim \mathcal{N}(0, 1)$$ |
| **Population std dev $$\sigma$$ is UNKNOWN** (especially small $$n$$) | **t-test** | $$t = \frac{\bar{X} - \mu_0}{s / \sqrt{n}} \sim t_{n-1}$$ |
| **Testing a population proportion** (with $$np_0 \ge 10$$ and $$n(1-p_0) \ge 10$$) | **Z-test** | $$Z = \frac{\hat{p} - p_0}{\sqrt{p_0(1-p_0)/n}} \sim \mathcal{N}(0, 1)$$ |

**Why proportions get a Z-test:** For a Bernoulli proportion, the null variance $$p_0(1 - p_0)$$ is completely determined by $$H_0: p = p_0$$—there is no extra unknown $$\sigma$$ to estimate!

**Sanity check for large $$n$$:** When $$n$$ is very large (say $$n > 200$$), the $$t_{n-1}$$ distribution converges to $$\mathcal{N}(0, 1)$$ (its critical value at $$\alpha = 0.05$$ is $$1.97$$ at $$n=200$$ vs. $$1.96$$ for Z), so both tests give virtually identical p-values!

</details>

<details>

<summary>[GOOGLE] Confidence Interval for a Coin-Flip Proportion</summary>

You flip a coin $$n$$ times and observe $$k$$ heads, giving an empirical heads proportion $$\hat{p} = \frac{k}{n}$$. How do you derive a confidence interval for the coin's true probability of heads $$p$$?

**Answer**

Model each flip $$X_i \sim \text{Bernoulli}(p)$$ independently, so $$X_i \in \{0, 1\}$$ has mean $$E[X_i] = p$$ and variance $$\text{Var}(X_i) = p(1 - p)$$. The observed proportion is their sample average:

$$
\hat{p} = \frac{1}{n}\sum_{i=1}^{n} X_i
$$

**Step 1: Compute mean and variance of $$\hat{p}$$**

$$
E[\hat{p}] = p, \qquad \text{Var}(\hat{p}) = \frac{1}{n^2}\sum_{i=1}^n \text{Var}(X_i) = \frac{n\,p(1 - p)}{n^2} = \frac{p(1 - p)}{n}
$$

So the standard error is $$\text{SE}(\hat{p}) = \sqrt{\frac{p(1 - p)}{n}}$$.

**Step 2: Apply the Central Limit Theorem (large-sample normal approximation)**
When the sample is large enough (rule of thumb: at least $$10$$ heads and $$10$$ tails, i.e., $$n\hat{p} \ge 10$$ and $$n(1 - \hat{p}) \ge 10$$), the CLT tells us:

$$
\frac{\hat{p} - p}{\sqrt{p(1 - p)/n}} \approx \mathcal{N}(0, 1)
$$

**Step 3: Plug in $$\hat{p}$$ for the unknown $$p$$ in the standard error (Wald Confidence Interval)**
For a $$(1 - \alpha)$$ confidence level with critical value $$z_{1-\alpha/2}$$ (e.g., $$z = 1.96$$ for $$95\%$$ confidence):

$$
\hat{p} \pm z_{1-\alpha/2}\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}
$$

**Quick example & edge-case warning:**
* If you flip $$n = 400$$ times and see $$220$$ heads ($$\hat{p} = 0.55$$), the $$95\%$$ CI is $$0.55 \pm 1.96\sqrt{\frac{0.55 \times 0.45}{400}} \approx 0.55 \pm 0.049 = [0.501, 0.599]$$.
* **Small-sample / extreme-$$p$$ trap:** If $$k = 0$$ or $$k = n$$ (say $$3$$ heads in $$3$$ flips, $$\hat{p} = 1$$), the Wald formula collapses to $$1 \pm 0$$ (zero width!). For small $$n$$ or extreme proportions, use the **Wilson score interval** or exact **Clopper-Pearson** binomial interval instead.

</details>
