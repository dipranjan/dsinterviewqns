---
description: "Comprehensive A/B testing guide for data science interviews: hypothesis setup, sample size, statistical power, guardrail metrics, and peeking traps."
---

# A/B Test



A/B testing is the gold standard for causal product experimentation in data science, comparing a control experience against a treatment variant using randomized assignment and statistical hypothesis testing.

```mermaid
flowchart TD
A["`Business Problem`"] --> B["`Business Sponsor`"]
A --> C["`Engineering`"]
A --> D["`Data Science`"]
D --> E["`Understand the Business Problem`"]
E --> F["`**North Star Metric (NSM)/Overall Evaluation Criterion (OEC)**
This is the primary KPI that measures the performance of the company towards its goal. Every function of the company - marketing, engineering, etc. works on improving this KPI.
*ex. NSM of Meta would be to increase the total amount of time spent by users in their ecosystem.*`"]
E --> G["`**Driver Metric** 
NSM on a whole can be difficult to track in the shorter timeframe of the experiment we use driver metric instead. This is a product or feature level measure which is used as a proxy for the NSM in the AB tests.`"]
E --> H["`**Guardrails**
These are a set of metrics which measures the trade-offs in a business and ensures that the results are not skewed due to any bias`"]
E --> I["`**Secondary Metrics**
It is a set of metrics which measures the micro-interactions of a feature.`"]

subgraph State-the-Experiment
direction TB
K["Null (H0) and Alternate (H1) Hypothesis"]
K --> L["Significance of the test"]
L --> M["Statistical Power of the test"]
M --> N["MDE of the test"]
end

subgraph Design-the-Experiment
P["Sample Size Calculation"]
P --> Q["Experiment Duration"]
end
I --> State-the-Experiment
G --> State-the-Experiment
H --> State-the-Experiment
F --> State-the-Experiment
State-the-Experiment --> Design-the-Experiment
Design-the-Experiment --> R["`**Run the Experiment**`"]

subgraph Access-Validity-Threats
Sa["Stable Unit Treatment 
Value Assumption"]
Sb["Survivorship 
Bias"]
Sc["Sample Ratio 
Mismatch"]

Sd["Primacy Effect 
& Novelty Effect"]
Se["Holiday 
Effect"]
Sf["Other 
Effects"]
Sg["AA 
test"]
end
R --> Access-Validity-Threats
Access-Validity-Threats --> T["`**Statistical Inference**`"]
T --> U["`**Launch Decision**`"]


```

### Metrics

We should also understand a few key terms in A/B testing before diving in:

1. **North Star Metric (NSM):** It is also known as Overall Evaluation Criterion (OEC). This is the primary KPI that measures the performance of the company towards its goal. For example, the NSM of Meta would be to increase the total amount of time spent by users in their ecosystem. Every function of the company — marketing, engineering, etc. works on improving this KPI.
2. **Driver Metric:** Since NSM can be difficult to track in the shorter timeframe of the experiment we use driver metric instead. This is a product or feature level measure which is used as a proxy for the NSM in the AB tests.
3. **Guardrails:** These are a set of metrics which measures the trade-offs in a business and ensures that the results are not skewed due to any bias
4. **Secondary Metrics:** It is a set of metrics which measures the micro-interactions of a feature.

Let’s look at a few examples of the definitions that we just discussed.

<figure><img src="https://cdn-images-1.medium.com/max/1200/1*zqEgwqJVfYbo05LJub-Scw.png" alt="A B Test - Metrics: 1*zqEgwqJVfYbo05LJub Scw"><figcaption></figcaption></figure>

### **Effects**

**1. Network Effect:**

**Effect Explanation:** Network effect, also known as social influence or social network effect, occurs when the behavior or decisions of one user in a group influence the behavior of other users. In the context of A/B testing, it can affect user interactions and outcomes in ways that are not solely dependent on the changes being tested.

**Example:** Suppose you are testing a new recommendation algorithm on an e-commerce website. Users who see the new recommendations may be influenced by what other users are buying or viewing, impacting their behavior. This can create a network effect that affects the test results.

**Mitigation Strategy:** To mitigate the network effect in A/B testing, you can use the following strategies:

* **Use Random Assignment:** Ensure that users are randomly assigned to control and treatment groups to minimize the influence of social networks on group composition.
* **Sequential Testing:** Consider sequential testing methods like Bayesian Bandit algorithms that continuously adapt based on the ongoing results. These methods can adapt to changes in user behavior influenced by the network effect.

**2. Weekend Effect:**

**Effect Explanation:** The weekend effect refers to the phenomenon where user behavior or website performance significantly differs on weekends compared to weekdays. This effect can skew A/B test results if not properly accounted for.

**Example:** If you are testing changes to a financial news website, you might observe that user engagement is significantly higher during weekdays when the stock market is open compared to weekends. This can impact the test results, making it seem like the changes had a more significant effect than they actually did.

**Mitigation Strategy:** To mitigate the weekend effect in A/B testing, consider the following strategies:

* **Stratified Sampling:** Stratify your sample to ensure that both control and treatment groups have a similar distribution of weekends and weekdays.
* **Time-of-Day Segmentation:** Analyze the data separately for weekends and weekdays or during different time intervals to understand how user behavior varies.
* **Extend the Test Duration:** If possible, run the A/B test for a longer duration to capture both weekday and weekend patterns.

**3. Novelty Effect:**

**Effect Explanation:** The novelty effect occurs when users initially respond positively to a change simply because it is new, but their behavior may revert to the baseline over time. In A/B testing, this effect can lead to inaccurate conclusions about the long-term impact of changes.

**Example:** Imagine you redesign the user interface of a mobile app, and users in the treatment group initially engage more because they find the new design exciting. However, this enthusiasm may wear off after some time.

**Mitigation Strategy:** To mitigate the novelty effect in A/B testing, you can employ these strategies:

* **Monitor Over Time:** Analyze user behavior over an extended period to determine if the effect is sustained or diminishes over time.
* **Segmentation:** Segment users based on their interaction history to identify whether the effect is more pronounced in certain user groups.
* **Retest Over Time:** Consider conducting follow-up A/B tests to validate the long-term impact of changes.

**4. Seasonality Effect:**

**Effect Explanation:** Seasonality effect occurs when user behavior or performance metrics vary predictably due to external factors like holidays, weather, or cultural events. Failing to account for seasonality can lead to misleading A/B test results.

**Example:** If you run an A/B test for a travel booking website during the holiday season, user behavior may be significantly different compared to non-holiday periods. This can impact the interpretation of test results.

**Mitigation Strategy:** To mitigate the seasonality effect in A/B testing, consider these strategies:

* **Use Historical Data:** Analyze historical data to identify and account for seasonal patterns.
* **Control for Seasonal Factors:** Use statistical methods like time series analysis to control for seasonal effects in the data.
* **Extend Test Duration:** Run the A/B test over a longer period that covers multiple seasons to balance out seasonal variations.

In A/B testing, it's crucial to be aware of these effects and implement appropriate mitigation strategies to ensure accurate and actionable results. Additionally, robust statistical analysis and a clear understanding of user behavior are essential for drawing meaningful conclusions from A/B tests.

### Launch Decisions & Post-Launch Monitoring

Getting a clean p-value at the end of an experiment feels like reaching the summit—until you realize real-world product decisions happen *after* the dashboard turns green. Here are three practical nuances interviewers love probing once the basic stats check out.

#### 1. Novelty Effect vs. Long-Term Lift (and Primacy Bias)

Short experiments (7–14 days) often mistake **initial curiosity** or **initial confusion** for permanent user value:

* **Novelty Effect (False Positive Risk):** Curious users flock to a shiny new button, reaction icon, or feed module simply because it's new—temporarily inflating engagement before regressing back toward baseline once the novelty wears off.
* **Primacy / Change-Aversion Effect (False Negative Risk):** Tenured power users build muscle memory around existing layouts. Even a genuinely cleaner redesign can temporarily dip metrics because long-time users feel disoriented before adapting.
* **How to Diagnose True Long-Term Lift:**
  * **Plot treatment lift by experiment day or week:** True product value stays flat or compounds over time; pure novelty decays toward zero.
  * **Compare new users vs. tenured users:** New users have zero prior muscle memory, so if treatment lifts new users consistently while tenured users dip early and recover, primacy is likely at play. *Caution:* before generalizing from new users alone, verify they resemble your core audience (new signups in emerging markets often behave very differently from tenured cohorts in mature markets).

#### 2. Launch Decision Tradeoffs (Beyond $$p < 0.05$$)

Shipping an experiment is a **business and engineering decision**, not a mechanical reflex triggered whenever $$p < 0.05$$:

* **Statistical vs. Practical Significance:** At consumer-internet scale (tens of millions of users), even a tiny $$0.02\%$$ lift can clear $$p < 0.01$$. Always compare the **effect size and confidence interval** against your **Minimum Detectable Effect (MDE)**—does the gain actually move the needle?
* **Guardrail & Counter-Metric Tradeoffs:** When a primary metric improves while a guardrail degrades (e.g., higher ad revenue alongside lower retention or higher bounce rate), align with PMs and leadership on whether to **(a) ship as-is**, **(b) iterate to soften the downside** (e.g., better targeting or user controls), or **(c) kill the feature**.
* **Hidden Deployment & Maintenance Costs:** Every shipped variant adds code complexity, potential edge-case bugs, and extra customer-support tickets from confused users. A marginal gain rarely justifies permanent engineering debt.
* **Knowing When *Not* to A/B Test:** Skip formal A/B tests when you lack traffic (underpowered for months), lack isolation (e.g., a company-wide rebrand or logo change), lack engineering instrumentation, or lack plausible impact—and lean on user research, log analysis, or careful before-and-after evaluation instead.

#### 3. Post-Launch A/B Holdout Groups

Once stakeholders greenlight a launch, you don't always ship to 100% of users immediately. Instead, teams often keep a **small post-launch holdout group** (typically **1%–5%** of users) on the old experience for weeks or an entire quarter:

* **Quantifying Long-Term Lift:** Holdouts reveal whether a winning 2-week test actually holds its gain over 60–90 days—or quietly fades once novelty evaporates.
* **Measuring Cumulative Team Impact:** Growth and ranking teams often share a **quarterly team-wide holdout** so leadership can measure the combined causal impact of dozens of shipped experiments (especially when individual features interact).
* **When *Not* to Keep a Holdout:** Never leave users in a holdout for **critical bug fixes, security patches, or Trust & Safety / harmful-content models**. Once an offline evaluation or short test confirms a safety classifier stops severe abuse without hurting healthy content, you ship to 100% immediately rather than knowingly leaving 2% of users unprotected.

### Case Study

([Source](https://towardsdatascience.com/cracking-a-b-testing-data-science-interviews-bc66e399b109))

#### Question <a href="#3a35" id="3a35"></a>

<mark style="color:red;">INTERVIEWER —</mark> Doordash is expanding into other categories such as convenience store delivery. Their notifications have had good success in the past and they are considering sending an in app notification to promote this newly launched category.

How would you design and analyze an experiment to decide if they should roll out the notification?

#### Solution <a href="#c7ff" id="c7ff"></a>

**Part 1 — Ask clarifying questions to understand business goals and product feature details well**

_What Interviewer is looking for -_

* _Did you begin by stating the product/business goal before diving into the experiment details? Talking about the experiment without knowing the product goal is a red flag._

<mark style="color:green;">INTERVIEWEE —</mark> Before we begin with the experiment details, I would like to make sure my understanding of the background is clear. There could be multiple goals with a feature like this one — <mark style="background-color:yellow;">such as increasing new user acquisition, increase conversion for this category, increasing # of orders in the category or increasing total order value. Can you help me understand what the</mark> <mark style="background-color:yellow;"></mark><mark style="background-color:yellow;">**goal**</mark> <mark style="background-color:yellow;"></mark><mark style="background-color:yellow;">is here?</mark>

<mark style="color:red;">INTERVIEWER —</mark> That’s a fair question. With the in-app notification, we are primarily trying to increase the conversion rate for the new category — i.e. % of users that place an order in the new category out of all users that login to the app.

<mark style="color:green;">INTERVIEWEE —</mark> Ok, that’s helpful. Now I would like to also understand more about the notification — what is the messaging and who is the intended audience?

<mark style="color:red;">INTERVIEWER —</mark> We are not offering any discount at this point. The messaging is simply going to be to let them know we have a new category that they can start ordering from. If the experiment is successful, we intend to roll out the notification to all users.

<mark style="color:green;">INTERVIEWEE —</mark> Ok. Thanks for that background. I am now ready to dive into the experiment details.

**Part 2 — State Business Hypothesis, Null Hypothesis & define metrics to be evaluated**

_What Interviewer is looking for -_

* _That you think through secondary metrics and guardrail metrics in addition to the primary metrics_

<mark style="color:green;">INTERVIEWEE —</mark> So to state the **business hypothesis** -we expect that if we send in-app notification, then the daily number of orders in the new category will increase. That means our <mark style="background-color:yellow;">**Null Hypothesis (Ho)**</mark> <mark style="background-color:yellow;"></mark><mark style="background-color:yellow;">is that there is no change in the conversion rate due to the notification.</mark>

Now let me state the different metrics that we will want to include for the experiment — Since the goal of the notifications is to increase the conversion rate in the new category. That will be our **primary metric**. In terms of **Secondary metrics,** we should also watch the average order value to see what the impact is. It is possible that the conversion rate increases but the average order value decreases such that the resulting impact is lower overall revenue. That is something we may want to watch out for.

We should also consider **guardrail metrics** — these are metrics that are critical to the business that we do not want to impact through the experiment such as time spent on app or app uninstalls for example. Are there any such metrics that we should include in this case?

<mark style="color:red;">INTERVIEWER —</mark> I agree with your choice of primary metric but you can ignore the secondary metrics for this exercise. And you are spot on in terms of guardrail metrics — Doordash wants to be judicious about any features or releases when it comes to their app because we know that the LTV of a customer who has installed the app is much higher. We want to be careful so as not to drive users to uninstall the app.

<mark style="color:green;">INTERVIEWEE —</mark> Ok — that’s good to know. So we will include % of uninstalls as our guardrail metric.

**Part 3 — Choose significance level, power, MDE and calculate the required sample size and duration for the test**

_What Interviewer is looking for -_

* _Your knowledge of the statistical concepts and the calculation for sample size and duration_
* _Whether you consider factors such as network effect (common in two sided marketplaces such as Doordash, Uber, Lyft, Airbnb or social networks such as FB, LinkedIn), day of week effect, seasonality or novelty effect that may affect the validity of the test and need to be considered while arriving at the experiment design_

<mark style="color:green;">INTERVIEWEE —</mark> Now I would like to get into the design of the experiment.

Let’s first see if we need to consider **network effects** — these occur when the behavior of the control is influenced by the treatment given to the test group. Since Doordash is a double sided marketplace, it is more prone to seeing network effects. In this specific case, it is possible that if the treatment given to the test increases the demand from the test group, that may result in a deficit of supply (i.e. dashers) which could in-turn affect the performance of the control group.

To account for network effects, we will need to choose the **randomization unit** differently than we would normally do. There are many ways to do this — we could do **geo-based randomization or time-based randomization or network-cluster randomization or network ego-centric randomization.** Would you like me to go into the details for these?

<mark style="color:red;">INTERVIEWER —</mark> I am glad you brought up network effects as it is in fact something we carefully look for for our experiments in Doordash. In the interest of time, let’s assume there are no network effects in play here and move on.

<mark style="color:green;">INTERVIEWEE —</mark> So if we are assuming there are no network effects to be accounted for, the **randomization unit** for the experiment is simply the user — i.e. we will randomly select users and assign them to treatment and control. Treatment will receive notifications while control will not receive any notifications. Next, I would like to calculate the sample size and duration. For this I need a few inputs.

* **Baseline conversion** — which is the existing conversion of the control before changes are made
* **Minimum detectable difference or MDE** — which is the smallest change in conversion rate we are interested in detecting. A smaller change than this will not be practically significant to the business — it is typically chosen such that the improvement in the desired outcome will justify the cost of implementing and maintaining the feature
* **Statistical Power** — the statistical power can be thought of as the probability of accepting an alternative hypothesis, when the alternative hypothesis is true.
* **Significance Level** — which is the probability of rejecting a null hypothesis when it is true

A 5% significance level and power of 80% are usually chosen and I will assume these unless you say otherwise. Also I will assume a 50–50 split between the control and treatment. Once I have these inputs finalized, I will use power analysis to calculate the sample size.

<mark style="color:red;">INTERVIEWER —</mark> Yes, let’s say based on the analysis we get a sample size of 10,000 users per variation needed. How will you calculate the duration for the test?

<mark style="color:green;">INTERVIEWEE —</mark> Sure, for this we will need the daily number of users that login to the app.

<mark style="color:red;">INTERVIEWER —</mark> Assume we have 10,000 users that login to the app daily.

<mark style="color:green;">INTERVIEWEE —</mark> Ok, in that case, we would need at a minimum 2 days to run the experiment — I arrived at this by taking the total sample size of Control & Treatment and dividing by daily user count. However, there are other factors we should consider when finalizing the duration -

* **Day of week effect —** You may have a different population of users on weekend than weekdays — hence it is important to run long enough to capture weekly cycles.
* **Seasonality —** There can be times when users behave differently that are important to consider, such as holidays.
* **Novelty effect** — When you introduce a new feature, especially one that’s easily noticed, initially it attracts users to try it. A test group may appear to perform well at first, but the effect will quickly decline over time.
* **External effects —** for e.g. let’s say the market is doing really well and more people are likely to ignore the notification with the expectation of making high returns. This will lead us to draw spurious conclusions from the experiment

Due to the above, I would recommend running the experiment for at least one week.

<mark style="color:red;">INTERVIEWER —</mark> Ok, that’s fair. How would you analyze the test results?

**Part 4 — Analyze the results and draw valid conclusions**

_What interviewer is looking for -_

* _Your knowledge of the appropriate statistical tests to be used in different scenarios (for e.g. t-test for sample mean and z-test for sample proportions)_
* _You check for randomization — this will get you some brownie points_
* _You provide a final recommendation (or a framework to get there)_

<mark style="color:green;">INTERVIEWEE —</mark> Sure. There are two key parts to the analysis -

* **Check for randomization** — As best practice, we should check that the randomization was done correctly when assigning test and control. For this, we can look at some baseline metrics that we do not expect to be influenced by the test and compare them for the two groups. We can do this comparison by comparing the histograms or density curves for these metrics between the two groups. If there is no difference, we can conclude that randomization was done correctly.
* **Significance test for all metrics** (including primary and guardrail metrics) — Both our primary metric (conversion rate) and guardrail metric (uninstall rate) are proportions. We can use the z-test to test for statistical significance. We can do this using a programming language such as R or Python.

If there is a statistically significant increase in conversion rate, and uninstall rate is not impacted negatively, I would recommend implementing the test.

If there is a statistically significant increase in conversion rate, and uninstall rate is impacted negatively, I would recommend not implementing the test.

And lastly, if there is no statistically significant increase in conversion rate — I would recommend not implementing the test.

<mark style="color:red;">INTERVIEWER —</mark> That all sounds good. Thanks for your response.

## Questions

<details>

<summary>[LYFT] Driver App Feature Experiment</summary>

Suppose Lyft adds new UI capabilities to its driver-facing app with the goal of increasing the number of completed rides. How would you design and analyze an experiment to determine whether the updated app outperforms the original version?

**Answer**

**1. Clarify Goal & Formulate Hypotheses**

First, clarify what "better" means operationally—e.g., increasing completed rides per active driver hour without hurting reliability or driver retention.

* $$H_0$$: There is no difference in average completed rides per active driver between the updated driver app and the original version.
* $$H_1$$: The updated driver app changes average completed rides per active driver.

**2. Define Metrics & Guardrails**

* **Primary (Driver) Metric:** Completed rides per active driver (or ride acceptance rate / dispatch-to-trip conversion).
* **Secondary Metrics:** Online hours per driver, time-to-accept a ride request, driver navigation completion time, and driver cancellation rate.
* **Guardrail Metrics:** App crash rate and latency, driver churn/app uninstalls, driver earnings per hour, and rider pickup ETA (ensuring extra UI elements do not distract drivers or slow down pickups).

**3. Experiment Design & Marketplace Edge Cases**

* **Network Effects (SUTVA Violation):** In a two-sided ride-sharing marketplace, drivers in the same city compete for the same pool of rider requests. If treatment drivers accept trips faster, they can cannibalize rides from control drivers, inflating the apparent treatment lift.
  * *Mitigation:* If interference is expected to be high, avoid naive driver-level randomization and instead use **geo/city cluster randomization** or **time-based switchback testing** (alternating treatment and control across city-hour windows). If driver-level randomization is used for a localized UI change, stratify by city and driver tenure and explicitly monitor control-group utilization drops.
* **Power, Sample Size & Duration:** Set significance level $$\alpha = 0.05$$, power $$1 - \beta = 0.80$$, and a practically meaningful Minimum Detectable Effect (MDE) that justifies engineering and rollout costs. Run the test for at least **1–2 full weeks** to cover weekday/weekend demand differences and allow **novelty or learning-curve effects** (drivers adapting to new UI controls) to stabilize.

**4. Analysis & Rollout Decision**

* **Sanity Checks:** Verify assignment balance with a Sample Ratio Mismatch (SRM) chi-square test and confirm pre-experiment metrics (e.g., historical rides per hour) are balanced across arms.
* **Statistical Test:** Use a two-sample *t*-test (or cluster-robust / switchback variance estimators if geo- or time-clustered; apply CUPED with pre-period ride volume to reduce variance). Check guardrails with appropriate multiple-testing awareness.
* **Decision:** Ship only if completed rides show a statistically and practically significant lift with no meaningful degradation in app stability, ETAs, or driver retention.

</details>

<details>

<summary>[NETFLIX] Streaming Platform A/B Testing</summary>

When running A/B tests on a subscription video streaming service like Netflix, which data and metrics should you track, and how does experimentation in streaming differ from traditional web or e-commerce A/B testing?

**Answer**

**1. Key Data & Metrics to Track**

* **Engagement / Driver Metrics:** Qualified plays (e.g., viewing beyond a minimum threshold such as 5 minutes to filter accidental clicks), total streaming hours per account, series/title completion rate, and recommendation click-through rate (CTR).
* **Long-Term Business Metrics:** Monthly subscription retention / churn rate, plan upgrades/downgrades, and active days per month.
* **Guardrail Metrics:** Playback startup delay, rebuffering/error rate, browse-without-play abandonment rate, and customer support contacts.

**2. How Streaming A/B Testing Differs from Traditional Web/E-Commerce Testing**

* **Delayed Revenue Outcomes & Surrogate Metrics:** In e-commerce, checkout conversion occurs within minutes of exposure. In subscription streaming, renewal or cancellation happens weeks or months later. Experiments must therefore rely on validated short-term **proxy metrics** (e.g., qualified watch hours, repeat viewing) known to correlate with long-term retention.
* **Account-Level (Household) Randomization:** Multiple family members and devices often share one subscription. Cookie- or session-level randomization causes inconsistent UX across devices and profile spillover, so randomization is typically done at the **account level**.
* **Skewed, Zero-Inflated Distributions:** Watch time is heavily right-skewed (some binge-watch 10+ hours/day while others stream rarely). Standard mean *t*-tests lose power; teams commonly use **log transforms, capping/winsorization, non-parametric tests, or CUPED** using pre-experiment viewing history.
* **Catalog Cannibalization & Seasonality:** A major title premiere or holiday weekend can overwhelm UI effects. Furthermore, boosting clicks on one show may simply shift watch time away from another (**catalog cannibalization**) rather than growing total engagement.
* **Cold Start & Feedback Loops:** Personalization and ranking models need interaction history to adapt, so short tests can understate or distort long-term model behavior, requiring longer holdouts or interleaved ranking evaluations.

</details>

<details>

<summary>[QUORA] Signup Funnel Experiment</summary>

Suppose you want to test whether a new product feature increases user signups on a Q&A platform like Quora. How would you design this experiment, and which statistical test(s) would you apply?

**Answer**

**1. Clarify Goal & State Hypotheses**

Confirm the exact definition of a signup (e.g., account creation vs. completed topic onboarding) and restrict eligibility to **logged-out visitors** landing on entry pages so already-signed-in users do not dilute the denominator.

* $$H_0: p_{\text{treatment}} = p_{\text{control}}$$ (the feature has no effect on signup rate)
* $$H_1: p_{\text{treatment}} \neq p_{\text{control}}$$ (two-sided, to detect both gains and unexpected regressions)

**2. Metrics & Guardrails**

* **Primary Metric:** Visitor-to-signup conversion rate ($$\text{completed signups} / \text{unique eligible visitors}$$).
* **Secondary Metrics:** Onboarding completion rate, Day-1 and Day-7 activation (e.g., first answer read, upvote, or question posted).
* **Guardrail Metrics:** Immediate page bounce rate, page load latency, organic SEO traffic health, and spam/low-quality account rate (ensuring aggressive prompts do not drive fake signups or push visitors away).

**3. Experiment Design**

* **Randomization Unit:** Anonymous visitor / device ID, triggered only at the point where the user becomes eligible to see the feature.
* **Sample Size & Duration:** Using baseline conversion $$p_0$$, Minimum Detectable Effect $$\delta$$, significance level $$\alpha = 0.05$$, and power $$1 - \beta = 0.80$$, compute sample size per group:

$$n \approx \frac{2\bar{p}(1 - \bar{p})(z_{1-\alpha/2} + z_{1-\beta})^2}{\delta^2}$$

Run for at least **1–2 full weeks** to capture weekday/weekend traffic mixes and allow novelty effects to settle.
* **Validity Checks:** Check for Sample Ratio Mismatch (SRM) via a chi-square goodness-of-fit test on the traffic split, filter known bot traffic, and watch for cross-device cookie fragmentation.

**4. Statistical Tests**

* **Two-Proportion *z*-Test (or Pearson Chi-Square Test):** Since signup is a binary outcome across independent visitors, test the difference in proportions using the pooled standard error:

$$z = \frac{\hat{p}_t - \hat{p}_c}{\sqrt{\hat{p}(1 - \hat{p})\left(\frac{1}{n_t} + \frac{1}{n_c}\right)}}$$

* **Edge Cases:** Use **Fisher's exact test** if expected conversion counts are very small, or **logistic regression** if adjusting for pre-assignment covariates (traffic source, device, country). When evaluating multiple secondary metrics, control false positives using Benjamini-Hochberg (FDR) or Bonferroni correction.

</details>

<details>

<summary>[AIRBNB] Marketplace Experimentation Challenges</summary>

What factors make designing A/B tests and interpreting metrics particularly challenging on a two-sided lodging marketplace like Airbnb?

**Answer**

* **Two-Sided Network Interference (SUTVA Violations):** Guests and hosts share constrained, unique inventory—each listing can only be booked once for a given set of dates. If a treatment helps treatment guests book faster, they remove inventory from control guests (**supply cannibalization**), biasing guest-level tests upward. Conversely, host-side treatments compete for the same pool of guest demand. Mitigations include **geo/market cluster randomization**, **switchback experiments**, or **bipartite graph randomization**.
* **Low Frequency & Long Conversion Windows:** Travel happens infrequently; guests often search across weeks before booking, and stays occur months later. Downstream outcomes (check-in completion, cancellations, host reviews) suffer from long feedback loops and attrition.
* **High Variance & Skewed Metrics:** Booking value (GMV) and nights booked span orders of magnitude (a one-night single room vs. a month-long luxury villa), lowering statistical power unless teams use **CUPED**, capping/winsorization, or non-parametric methods.
* **Cross-Device & Multi-Person Journeys:** Travelers frequently research logged out on mobile and book later on desktop—or coordinate within a group—causing **identity fragmentation** and treatment leakage across sessions.
* **Strong Seasonality & Geographic Heterogeneity:** Demand fluctuates heavily around holidays, local events, and weather; results in one city or season may fail to generalize, requiring stratified sampling and multi-week test horizons.
* **Small Host Sample Sizes & Delayed Adoption:** Host-facing experiments have far fewer units per market than guest tests and often depend on hosts noticing and adopting a new tool.

</details>

<details>

<summary>[AIRBNB] Experiment Duration & P-Value Pitfalls</summary>

How do you determine how long to run an A/B test? What problems arise from relying solely on a fixed p-value threshold, and how can you work around them?

**Answer**

**1. Determining Experiment Duration**

* **Power Analysis:** Calculate the required sample size $$N$$ per arm from the baseline metric variance $$\sigma^2$$ (or baseline rate $$p_0$$), desired Minimum Detectable Effect $$\delta$$, significance level $$\alpha$$ (commonly 0.05), and power $$1 - \beta$$ (commonly 0.80):

$$N \approx \frac{2\sigma^2 (z_{1-\alpha/2} + z_{1-\beta})^2}{\delta^2}$$

Divide total required samples ($$2N$$ for a 50/50 split) by daily eligible traffic to get the minimum number of days.
* **Cycles & Lag Windows:** Even if traffic reaches $$2N$$ in two days, run for at least **1–2 full weeks** to cover day-of-week behavior, **novelty/primacy effects**, and the full conversion/booking lag window.

**2. Problems with Relying Only on a Fixed P-Value Threshold**

* **Peeking / Optional Stopping:** Continuously checking p-values and stopping as soon as $$p < 0.05$$ inflates the true false-positive rate well above 5%.
* **Multiple Testing Inflation:** Evaluating many metrics or user segments at $$\alpha = 0.05$$ produces spurious hits by chance (with 20 independent tests, $$1 - 0.95^{20} \approx 64\%$$ chance of at least one false positive).
* **Statistical vs. Practical Significance:** High-traffic experiments can turn negligible effects into $$p < 0.05$$, while underpowered tests can yield $$p > 0.05$$ for meaningful gains (*absence of evidence is not evidence of absence*).
* **Misinterpretation & Binary Thinking:** A p-value measures $$P(\text{data as extreme} \mid H_0)$$, not $$P(H_0 \text{ is true})$$, and strips away effect magnitude and uncertainty.

**3. Practical Workarounds**

* **Control Stopping Rules:** Commit to a fixed sample/time horizon before launch, or use valid **sequential testing** frameworks (e.g., alpha-spending / O'Brien-Fleming boundaries or always-valid p-values via mSPRT) when early stopping is required.
* **Control Multiplicity:** Pre-register one primary OEC, and adjust secondary/slice comparisons using **Bonferroni** (FWER) or **Benjamini-Hochberg** (FDR).
* **Use Confidence Intervals & MDE:** Check whether the confidence interval excludes zero *and* meets the business MDE rather than checking $$p < 0.05$$ alone.
* **Consider Bayesian Methods:** Compute posterior probabilities such as $$P(\text{lift} > 0 \mid \text{data})$$ and expected loss, which support continuous monitoring without fixed-horizon p-value inflation.

</details>

<details>

<summary>[MICROSOFT] Sample Ratio Mismatch (SRM): Diagnosis & Chi-Square Test</summary>

You launch a 50/50 A/B test. After one week, Control has `100,450` users and Treatment has `98,950` users. How do you test whether this split is broken (Sample Ratio Mismatch), and what engineering bugs usually cause SRM?

**Answer**

Even a tiny ~0.75% imbalance at large scale is a massive red flag! Run a **Pearson Chi-Square Goodness-of-Fit Test** against the expected 50/50 counts ($$E_C = E_T = \frac{100450 + 98950}{2} = 99,700$$):

$$\chi^2 = \frac{(100450 - 99700)^2}{99700} + \frac{(98950 - 99700)^2}{99700} = \frac{750^2 + (-750)^2}{99700} = \frac{1,125,000}{99700} \approx 11.28$$

With $$\text{df} = 1$$, the critical value at $$\alpha = 0.001$$ is $$10.83$$ (here $$p \approx 0.0008 \ll 0.001$$)—confirming a **severe SRM**! **Never trust or ship** an experiment with SRM, because any observed metric lift is likely confounded by selection bias.

**Common Root Causes of SRM:**

1. **Differential Latency / Redirect Drop-off:** Treatment adds a heavy client redirect or crashes on older iOS/Android versions before logging the exposure event. *(For example, if 1% of Treatment users on slow mobile connections bounce during a redirect before firing the exposure ping, Treatment loses its lowest-engagement users—making Treatment's conversion rate look artificially **higher** even if the feature is terrible!)*
2. **Triggering After vs. Before Assignment:** Logging exposure only when a user opens a treatment-specific modal that doesn't exist in control.
3. **Bot Filtering / Hashing Collisions:** Reusing a user-ID hash salt from a previous overlapping test, or bots disproportionately hitting one variant and getting stripped downstream.

</details>

<details>

<summary>[GOOGLE] Why Run an A/A Test?</summary>

Why would a product team intentionally spend time and traffic running an **A/A test** where both Control and Treatment receive the exact same experience?

**Answer**

An A/A test acts as a **sanity check and calibration probe** for the entire experimentation platform—since the true treatment effect is guaranteed to be zero ($$\Delta = 0$$):

1. **Verifies Randomization & Telemetry Pipelines:** Catches Sample Ratio Mismatch (SRM), broken logging hooks, caching bugs, and cross-bucket contamination before high-stakes product tests launch.
2. **Checks Empirical False Positive Rate:** Under $$\alpha = 0.05$$, roughly 5% of repeated A/A tests should show $$p < 0.05$$. If you see 15–20% false positives, your variance estimator is wrong (e.g., you randomized by **user**—say 1,000 users generating 20 page views each—but plugged $$N = 20{,}000$$ page views into the standard error formula instead of clustering by user, artificially shrinking SE by $$\sqrt{20} \approx 4.5\times$$!).
3. **Estimates Baseline Variance & Historical Covariates:** Measures empirical metric variance for future power calculations and validates variance-reduction pipelines (like CUPED).

</details>

<details>

<summary>[LINKEDIN] Designing an A/B Test for an Opt-In Feature</summary>

You want to evaluate the causal impact of a new **opt-in** feature (say, a new AI writing assistant that users must voluntarily enable). If you simply compare users who turned it on vs. those who didn't, your estimate is severely biased. How do you test it properly?

**Answer**

Comparing self-selected opt-in users against non-adopters suffers from **selection bias** (power users opt in more often and would already retain higher without the feature!).

**Correct Experimental Design (Encouragement / Intent-to-Treat Design):**

1. **Randomize Eligibility, Not Adoption:** Randomly assign eligible users 50/50 into Treatment (can see/enable the feature, optionally nudged with a banner) vs. Control (feature unavailable).
2. **Primary Analysis — Intent-to-Treat (ITT):** Compare **all** Treatment users against **all** Control users regardless of whether Treatment users opted in. Because randomization is preserved, ITT gives an **unbiased** estimate of launching the feature to the population (diluted if adoption is low).
3. **Effect Among Compliers — CACE / LATE (Instrumental Variables):** Assuming Control users cannot access the feature (zero crossovers) and Treatment assignment affects the outcome only through feature usage (exclusion restriction), scale the ITT lift by the adoption rate $$r_{\text{adopt}}$$:

$$\widehat{\text{CACE}} = \frac{\bar{Y}_{\text{treat}} - \bar{Y}_{\text{ctrl}}}{r_{\text{adopt}}}$$

*Example:* If Treatment overall retention rises `+1.0%` and `25%` of Treatment users opted in, the causal lift among adopters is `+1.0% / 0.25 = +4.0%`!

</details>

<details>

<summary>[UBER] Handling Extremely Right-Skewed Metrics in A/B Tests (CUPED & Bootstrap)</summary>

Metrics like user spend, ride bookings, or session duration are heavily right-skewed with many zeros and a few extreme whales—crushing statistical power. How do you analyze A/B tests on such metrics?

**Answer**

1. **CUPED (Controlled-Experiment Using Pre-Experiment Data):** Subtract out predictable pre-experiment variance using a pre-test covariate $$X_i$$ (e.g., user spend in the 14 days *before* the test starts):

$$Y_i^{\text{cuped}} = Y_i - \theta (X_i - \bar{X}), \qquad \theta = \frac{\text{Cov}(Y, X)}{\text{Var}(X)}$$

   Because $$X_i$$ is strictly pre-assignment, $$\mathbb{E}[Y^{\text{cuped}}] = \mathbb{E}[Y]$$ (zero bias!), while variance drops by a factor of $$(1 - \rho^2)$$—often shrinking required sample size by **30–50%**!
2. **Metric Transformation / Outlier Capping:**
   * **Winsorize / Cap** extreme whale values at a fixed threshold (e.g., 99th percentile pooled across variants) so one billionaire purchase doesn't flip the test result.
   * Test **log-transformed** outcomes ($$\log(1 + Y)$$) or binary **conversion / threshold indicators** (`spend > $50`), noting that log-transform tests geometric mean/median shifts rather than arithmetic total revenue!
3. **Non-Parametric / Bootstrap Tests:** Use **Mann-Whitney U** for rank/median shifts or **percentile/studentized bootstrap** (keeping user-level clustering intact) when sample sizes aren't large enough for CLT normality.

</details>

<details>

<summary>[META] Testing Overlapping Experiments Simultaneously (Orthogonal Layers)</summary>

You want to run two A/B tests at the same time that both modify the signup funnel (e.g., Button Color test and Headline Copy test). How can you run them concurrently without corrupting each other?

**Answer**

1. **Independent Hashing (Orthogonal Layers):** Assign users to Experiment A using `hash(user_id + "salt_A")` and to Experiment B using `hash(user_id + "salt_B")`. Because the hashes are independent, users split evenly across all $$2 \times 2$$ cells (`A0B0`, `A0B1`, `A1B0`, `A1B1`), keeping marginal comparisons unbiased **if there is no interaction effect**.
2. **Watch for Interaction Effects (Factorial Analysis):** If Button Color and Headline Copy interfere (say, white text on a white button!), check for interaction in a regression:

$$Y = \beta_0 + \beta_1 T_A + \beta_2 T_B + \beta_3 (T_A \cdot T_B) + \epsilon$$

   If $$\beta_3$$ is significant or the two changes physically collide on the same UI component, place both tests inside the **same mutually exclusive layer** (splitting traffic 33/33/33 across Control, A-only, B-only, or testing full $$2 \times 2$$ combinations).

</details>

<details>

<summary>[NETFLIX] Multi-Variant Testing (20+ Variants) and Multiple Comparison Control</summary>

You want to test 20+ landing page variations simultaneously. Why does standard pairwise testing at $$\alpha = 0.05$$ fail, and how do you run this cleanly?

**Answer**

**The Multiple Testing Trap:** With 20 variants compared against Control (20 independent null tests), even if every single variant has zero true effect, the probability of seeing **at least one** false positive at $$\alpha = 0.05$$ is:

$$P(\ge 1\text{ false positive}) = 1 - (1 - 0.05)^{20} \approx 64.2\%$$

**Best Practices:**

1. **Statistical Multiplicity Corrections:**
   * **Bonferroni (Controls Family-Wise Error Rate — FWER):** Test each comparison at $$\alpha / m = 0.05 / 20 = 0.0025$$. Very conservative (hurts power).
   * **Benjamini–Hochberg (Controls False Discovery Rate — FDR):** Ranks p-values $$p_{(1)} \le \dots \le p_{(m)}$$ and compares against $$\frac{k}{m}\alpha$$—far better power when screening many candidates. *(Example: With 20 variants and $$\alpha = 0.05$$, Bonferroni demands every winner clear `p < 0.0025`; under Benjamini-Hochberg, the top-ranked variant needs `0.0025`, the 2nd needs `0.005`, the 3rd needs `0.0075`, preserving far more discoveries while capping expected false discoveries at 5%.)*
   * **Omnibus F-test / Chi-Square + Dunnett's Test:** First test whether *any* difference exists globally, then compare variants against the single Control arm.
2. **Power & Architecture Fix:** Splitting traffic 20 ways leaves $$1/20$$ traffic per arm (requiring $$20\times$$ longer runtime!). Screen down to 3–4 strongest hypotheses first, or use **Multi-Armed Bandits (Thompson Sampling)** if the goal is fast winner selection rather than measuring exact lifts for all 20 arms.

</details>

---

## Related Chapters

* [Hypothesis Testing](hypothesis-testing.md)
* [Central Limit Theorem](central-limit-theorem.md)
* [Bayesian vs. Frequentist Reasoning](bayesian-vs-frequentist-reasoning.md)
* [Business Scenarios & Product Sense](../analytical-thinking/business-scenarios.md)
