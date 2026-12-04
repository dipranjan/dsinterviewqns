---
description: "Master regression algorithms for data science interviews: linear regression, OLS assumptions, multicollinearity, Ridge/Lasso regularization, and SVR."
---

# Regression

Regression models predict continuous target values from input features by learning functional relationships and minimizing prediction error. This chapter covers linear regression assumptions, ordinary least squares, regularization (Ridge and Lasso), feature selection, and support vector regression.

## Linear Regression

<figure><img src="../.gitbook/assets/image8.png" alt="Linear Regression diagram in Regression"><figcaption><p><a href="https://xkcd.com/605/">Source</a></p></figcaption></figure>

$$Y = b_0 + b_1 * x_1 + b_2 * x_2 + \epsilon$$

The idea is to find the line or plane which best fits the data. Collectively, $$b_0, b_1, b_2$$ are called regression coefficients. $$\epsilon$$ is the error term, the part of $$Y$$ the regression model is unable to explain.

<figure><img src="../.gitbook/assets/image2 (2).png" alt="Linear Regression diagram in Regression"><figcaption><p><a href="https://www.shutterstock.com/image-illustration/annotated-diagram-explaining-components-graph-showing-1406041139">Source</a></p></figcaption></figure>

1. **Loss Function:** The loss function in linear regression quantifies how well the model's predictions match the actual target values. In linear regression, the most common loss function is the Mean Squared Error (MSE). The MSE calculates the average squared difference between the predicted values and the actual target values for all data points.
2. **Optimization Criterion:** The optimization criterion is the goal of finding the best-fitting line (or hyperplane in higher dimensions) that minimizes the chosen loss function. In the case of linear regression, the goal is to find the coefficients (slope and intercept) of the linear equation that minimize the MSE. This involves adjusting the coefficients to minimize the overall squared difference between the predicted and actual values.
3. **Optimization Routine:** To find the optimal coefficients that minimize the MSE, an optimization routine is used. Gradient Descent is a widely used optimization algorithm for linear regression.

### Metrics

Now once you have the model fit, next come the metrics to measure how good the fit is. Every linear regression evaluation boils down to decomposing how much variation in $$Y$$ your line actually captures versus how much is left behind as residuals:

* **Total Sum of Squares (**$$TSS$$**):** Total variation of the target around its sample mean $$\bar{y}$$, i.e. the error of a baseline "predict the average for everyone" model: $$TSS = \sum_{i=1}^{n} (y_i - \bar{y})^2$$
* **Explained Sum of Squares (**$$ESS$$**):** Variation captured by the regression line relative to the mean: $$ESS = \sum_{i=1}^{n} (\hat{y}_i - \bar{y})^2$$
* **Residual Sum of Squares (**$$RSS$$**):** Unexplained variation left over in the prediction errors (residuals): $$RSS = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$
* **The Variance Decomposition Identity:** For OLS regression with an intercept, total variation splits cleanly into explained plus unexplained pieces: $$TSS = ESS + RSS$$
* **Coefficient of Determination (**$$R^2$$**):** Fraction of total target variance explained by the model ($$0 \le R^2 \le 1$$ on training data with an intercept): $$R^2 = \frac{ESS}{TSS} = 1 - \frac{RSS}{TSS}$$ _Watch out!_ Adding _any_ extra feature—even pure random noise—never increases training $$RSS$$, so $$R^2$$ monotonically creeps upward. That is why interviewers love **Adjusted** $$R^2$$, which penalizes extra predictors $$p$$: $$R^2_{\text{adj}} = 1 - \frac{(1 - R^2)(n - 1)}{n - p - 1}$$
* **Residual Standard Error (**$$RSE$$**):** Estimates the standard deviation of the irreducible noise $$\epsilon$$ in the original units of $$Y$$: $$RSE = \sqrt{\frac{RSS}{n - p - 1}}$$ (for simple linear regression with $$p = 1$$ feature, degrees of freedom $$= n - 2$$).

### Feature selection

[📖Explanation](https://towardsdatascience.com/log-book-practical-guide-to-linear-polynomial-regression-in-r-e0ed2e7f8031)

* Hypothesis testing and using p-values to understand if the feature is important or not
* Using metrics like $$\text{Adjusted} R^2$$, $$AIC$$, $$BIC$$, etc. which takes into consideration the number of features used to build the model and penalizes accordingly
* How do we find the model that minimizes a metric like $$AIC$$? One approach is to search through all possible models, called all **subset regression**. This is computationally expensive and is not feasible for problems with large data and many variables. An attractive alternative is to use **stepwise regression** about which we learned above, this successively adds and drops predictors to find a model that lowers $$AIC$$. Simpler yet are **forward selection** and **backward selection**. In forward selection, you start with no predictors and add them one-by-one, at each step adding the predictor that has the largest contribution to , stopping when the contribution is no longer statistically significant. In backward selection, or backward elimination, you start with the full model and take away predictors that are not statistically significant until you are left with a model in which all predictors are statistically significant.
*   **Penalized Regression** or **Regularization**:

    [📖Explanation](https://www.analyticsvidhya.com/blog/2016/01/ridge-lasso-regression-python-complete-tutorial/)

    Penalized regression is similar in spirit to AIC. Instead of explicitly searching through a discrete set of models, the model-fitting equation incorporates a constraint that penalizes the model for too many variables (parameters). Rather than eliminating predictor variables entirely — as with stepwise, forward, and backward selection — penalized regression applies the penalty by reducing coefficients, in some cases to near zero. Common penalized regression methods are ridge regression and lasso regression. Regularization is nothing but adding a penalty term to the objective function and control the model complexity using that penalty term. It can be used for many machine learning Algorithms. Both Ridge and Lasso regression uses $$L2$$ and $$L1$$ regularizations.

<figure><img src="../.gitbook/assets/image23.png" alt="Feature selection diagram in Regression"><figcaption><p><a href="https://stanford.edu/~shervine/teaching/cs-229/cheatsheet-machine-learning-tips-and-tricks">Source</a></p></figcaption></figure>

{% hint style="info" %}
Ridge brings the coefficients close to $$0$$ but not exactly to $$0$$ which results in the model retaining all the features. Lasso on the other hand brings the coefficients to $$0$$ hence results in reduced features. Lasso shrinks the coefficients by same amount whereas Ridge shrinks them by same proportion.

Elastic Net is another useful technique which combines both L1 and L2 regularization.
{% endhint %}

### Assumptions

* The relationship between $$X$$ and $$Y$$ is **linear**. Because we are fitting a linear model, we assume that the relationship really is linear, and that the errors, or residuals, are simply random fluctuations around the true line.
* The error terms are **normally distributed**. This can be checked with a Q-Q plot
* Error terms are independent of each other. This can be checked with a ACF plot. This can be used while checking independence while using a time-series data
* Error terms are **homoscedastic**, i.e. they have constant variance. Residulas Vs Fitted graph should be flat. This means that the variability in the response is changing as the predicted value increases. This is a problem, in part, because the observations with larger errors will have more pull or influence on the fitted model.
* The independent variables are not multicollinear. **Multicollinearity** is when a variable can be explained as a combination of other variables. This can be checked by using **VIF(Variance inflation factor)** $$= \frac{1}{1-R_i^2}$$.
  * A VIF score of $$>10$$ indicates there there is a problem
  * If a multicollinear variable is present the coefficients swing wildly thereby affecting the interpretability of the model. P-vales are not reliable. But it doesnot affect prediction or the goodness of fit statistics.
  * To deal with multicollinearity
    * drop variables
    * create new features from existing ones
    * PCA/PLS

{% hint style="info" %}
One very important point to remember is that Generalized Linear Regression is called so because $$Y$$ is linear w.r.t its coefficients $$b_0, b_1, b_2$$, etc. it is irrespective of whether the features $$x_1, x_2$$, etc. are linear or not. Meaning $$x_1$$ can actually be $$x_1^2$$ and it won't matter.
{% endhint %}

### OLS Stats Model (Ordinary Least Square)

OLS is a stats model, which will help us in identifying the more significant features that can has an influence on the output. OLS model in python is executed as: lm = smf.ols(formula = 'Sales \~ am+constant', data = data).fit() lm.conf\_int() lm.summary() And we get the output as below

<figure><img src="../.gitbook/assets/image (27).png" alt="The higher the t-value for the feature, the more significant the feature is to the output variable. And also, the p-value pla"><figcaption><p>The higher the t-value for the feature, the more significant the feature is to the output variable. And also, the p-value plays a rule in rejecting the Null hypothesis(Null hypothesis stating the features has zero significance on the target variable.). If the p-value is less than 0.05(95% confidence interval) for a feature, then we can consider the feature to be significant.</p></figcaption></figure>

### Diagnostics: Heteroscedasticity & Q-Q Plots

Before trusting any p-value or prediction interval from OLS, inspect your residuals—they act like the check-engine light for your regression:

1. **Heteroscedasticity (Non-Constant Error Variance):**
   * OLS assumes every observation's noise has the same variance $$\text{Var}(\epsilon_i \mid X) = \sigma^2$$. When variance grows or shrinks across predictions (say, luxury mansions vary wildly in price compared to studio apartments), you have **heteroscedasticity**.
   * **How to spot it:** Plot **Residuals vs. Fitted Values** (look for a megaphone/fan/cone shape widening to the right) or a **Scale-Location plot** ($$\sqrt{|\text{standardized residual}|}$$ vs. fitted values—anything other than a roughly flat band signals trouble). Formal tests include **Breusch-Pagan** and **White's test**.
   * **Why it matters & fixes:** OLS coefficients $$\hat{\beta}$$ remain unbiased, _but_ standard errors, $$t$$-stats, and confidence intervals become unreliable! Fix it by transforming $$Y$$ (e.g., $$\log(Y)$$ or $$\sqrt{Y}$$), using **Weighted Least Squares (WLS)**, or computing **Huber-White heteroscedasticity-consistent (HC) robust standard errors**.
2. **Normality & Q-Q Plots:**
   * Finite-sample $$t$$-tests, $$F$$-tests, and prediction intervals assume residuals follow a Normal distribution.
   * **How to read a Q-Q (Quantile-Quantile) Plot:** It plots your standardized residual quantiles (y-axis) against theoretical standard Normal quantiles (x-axis):
     * **Points hug the** $$45^\circ$$ **straight line:** Residuals look wonderfully Normal!
     * **S-shape bending above at the right and below at the left:** **Heavy tails** (more extreme outliers than a Normal curve expects).
     * **Inverted S-shape:** **Light tails** (fewer extremes than Normal).
     * **U-shape (both ends curve upward) / Inverted U-shape (both ends curve downward):** **Right skew** / **Left skew**—often cured by applying a $$\log$$ or Box-Cox transform to $$Y$$.

### Confounding Variables & Omitted Variable Bias

Correlation is cheeky—it loves tricking linear models into telling tall tales when a hidden third factor pulls the strings behind the scenes.

* A **confounding variable** $$Z$$ influences _both_ a predictor $$X$$ and the target $$Y$$, creating a spurious link between $$X$$ and $$Y$$. Classic example: summer ice-cream sales strongly correlate with sunburns—not because waffle cones weaken your epidermis, but because **ambient temperature** drives both ice-cream cravings and beach time!
* **Omitted Variable Bias (OVB):** If you leave a true confounder $$Z$$ out of your regression when $$Z$$ affects $$Y$$ and correlates with $$X$$, OLS silently dumps $$Z$$'s effect onto $$\hat{\beta}_X$$. That makes $$\hat{\beta}_X$$ both **biased and inconsistent** (even infinite rows won't rescue it!).
* **How to handle confounders:** Include measured confounders as control variables in the model, use **stratification** (comparing $$X \to Y$$ within subgroups where $$Z$$ is roughly constant), match comparable subjects (propensity score matching), or run a **randomized controlled experiment** so treatment $$X$$ is independent of $$Z$$.

### Generalized Linear Models (GLMs) & Link Functions

Standard OLS works great when $$Y \in (-\infty, \infty)$$ has symmetric Normal errors, but what if you're predicting binary clicks ($$0/1$$), monthly app crashes ($$0, 1, 2, \dots$$), or strictly positive insurance claims? **Generalized Linear Models (GLMs)** extend linear regression to the entire exponential family of distributions via three building blocks:

1. **Random Component:** The probability distribution assumed for the target $$Y \mid X$$ (e.g., Normal, Bernoulli, Poisson, Gamma).
2. **Systematic Component:** The good old linear predictor $$\eta = X\beta = \beta_0 + \beta_1 x_1 + \dots + \beta_p x_p$$.
3. **Link Function** $$g(\cdot)$$**:** A smooth, invertible function mapping the conditional mean $$\mu = \mathbb{E}[Y \mid X]$$ to the unrestricted linear predictor: $$g(\mu) = X\beta \quad \Longleftrightarrow \quad \mu = g^{-1}(X\beta)$$

| GLM Variant                 | Target Type                      | Distribution | Canonical Link $$g(\mu)$$                      | Mean Function $$\mu = g^{-1}(\eta)$$  |
| --------------------------- | -------------------------------- | ------------ | ---------------------------------------------- | ------------------------------------- |
| **Linear Regression (OLS)** | Continuous $$(-\infty, \infty)$$ | Gaussian     | Identity: $$\mu$$                              | $$\eta$$                              |
| **Logistic Regression**     | Binary $$\{0, 1\}$$              | Bernoulli    | Logit: $$\ln\!\left(\frac{\mu}{1-\mu}\right)$$ | $$\frac{1}{1 + e^{-\eta}}$$ (Sigmoid) |
| **Poisson Regression**      | Counts $$\{0, 1, 2, \dots\}$$    | Poisson      | Log: $$\ln(\mu)$$                              | $$e^{\eta}$$                          |
| **Gamma Regression**        | Positive skewed $$(0, \infty)$$  | Gamma        | Inverse / Log                                  | $$1/\eta$$ or $$e^{\eta}$$            |

## SVR (Support Vector Regression)

In simple linear regression, try to minimize the error rate. But in SVR, we try to fit the error within a certain threshold.

Our best fit line is the one where the hyperplane has the maximum number of points. We are trying to do here is trying to decide a decision boundary at ‘e’ distance from the original hyperplane such that data points closest to the hyperplane or the support vectors are within that boundary line.

<figure><img src="../.gitbook/assets/image (28).png" alt="SVR (Support Vector Regression) diagram in Regression"><figcaption></figcaption></figure>

## Non-Linear Regression

In some cases, the true relationship between the outcome and a predictor variable might not be linear. There are different solutions extending the linear regression model for capturing these nonlinear effects, some of these are covered below.

### Polynomial Regression

The equation of polynomial becomes something like this.

$$Y = b_0 + b_1 * x_1 + b_2 * x_1^2 + b_n * x_1^n$$and so on...

The degree of order which to use is a Hyperparameter, and we need to choose it wisely. But using a high degree of polynomial tries to overfit the data and for smaller values of degree, the model tries to underfit so we need to find the optimum value of a degree. **Polynomial Regression on datasets with high variability chances to result in over-fitting.**

### Regression Splines

[📖Explanation](https://www.analyticsvidhya.com/blog/2018/03/introduction-regression-splines-python-codes/)

In order to overcome the disadvantages of polynomial regression, we can use an improved regression technique which, instead of building one model for the entire dataset, divides the dataset into multiple bins and fits each bin with a separate model. Such a technique is known as Regression spline.

In polynomial regression, we generated new features by using various polynomial functions on the existing features which imposed a global structure on the dataset. To overcome this, we can divide the distribution of the data into separate portions and fit linear or low degree polynomial functions on each of these portions. The points where the division occurs are called **Knots**. Functions which we can use for modelling each piece/bin are known as Piecewise functions. There are various piecewise functions that we can use to fit these individual bins.

### Generalized additive models

It does the same thing as above but just removes the need to specifying the knots. It fits spline models with automated selection of knots.

## Questions

<details>

<summary>[UPSTART] Regression Coefficient</summary>

Suppose we have two variables, $$X$$ and $$Y$$, where $$Y = X +$$ some normal white noise.

1. What will our coefficient be of we run a regression of $$Y$$ on $$X$$?
2. What happens if we run a regression of $$X$$ on $$Y$$?

**Answer**

Let's start with $$Y = X$$, then the regression line is a perfect fit. The points of such a dataset is $$(1,1),(2,2),(3,3),(4,4),(5,5)$$

Adding some normal white noise to these points $$(1,1),(2,3),(3,5),(4,5),(5,5)$$. A regression line fit on these points will move up. Hence the coefficients of $$Y = mX+c$$, $$m$$ will increase, $$c$$ might still stay at $$0$$ or at max increase.

This movement will go in the negative direction if we predict $$X$$ based on $$Y$$

</details>

<details>

<summary>Linear Regression in Time Series</summary>

Do you think Linear Regression should be used in Time series analysis?

**Answer**

Linear Regression as per me can be used in Time Series but might not always give good results. Few reasons which come up are:

* Linear Regression is good for intrapolation but not for extrapolation so the results can vary wildly
* When Linear Regression is used but observations are correlated (as in time series data) you will have a biased estimate of the variance
* Moreover, time-series data have a pattern, such as during peak hours, festive seasons, etc., which would most likely be treated as outliers in the linear regression analysis

</details>

<details>

<summary>[AIRBNB] Booking Regression</summary>

Let's say we want to build a model to predict booking prices.

1. Explain the difference between a linear regression versus a random forest regression.
2. Which one would likely perform better?

**Answer**

Linear Regression is used to predict continuous outputs where there is a linear relationship between the features of the dataset and the output variable. It is used for regression problems where you are trying to predict something with infinite possible answers such as the price of a house.

In the case of regression, decision trees in random forest learn by splitting the training examples in a way such that the sum of squared residuals is minimized. To classify a new object based on attributes, each tree gives a classification and we say the tree “votes” for that class. The forest chooses the classification having the most votes (over all the trees in the forest) and in case of regression, it takes the average of outputs by different trees. It is useful when there are complex relationships between the features and the output variables. They also work well compared to other Algorithms when there are missing features, when there is a mix of categorical and numerical features and when there is a big difference in the scale of features.

It is difficult to tell which will perform better, it completely depends on the problem statement and the available data. Other than the points mentioned above some of the Key advantages of linear models over tree-based ones are:

* they can extrapolate (e.g., if labels are between 1-5 in train set, tree-based model will never predict 10, but linear will)
* could be used for anomaly detection because of extrapolation
* interpretability (yes, tree-based models have feature importance, but it's only a proxy, weights in linear model are better)
* need less data to get good results
* Random Forest is able to discover more complex relation at the cost of time

The first point becomes clearly important in this case as we would need booking price values which might not necessarily be in the training data range.

</details>

<details>

<summary>[GOOGLE] Adding Noise</summary>

Say we are running a probabilistic linear regression which does a good job modeling the underlying relationship between some $$y$$ and $$x$$. Now assume all inputs have some noise $$\epsilon$$ added, which is independent of the training data.

What is the new objective function? How do you compute it?

**Answer** ([Source)](https://www.nicksingh.com/posts/30-machine-learning-interview-questions-ml-interview-study-guide)

The objective function for linear regression where $$x$$ is set of input vectors and $$w$$ are the weights: $$L(w) = E[(w^Tx-y)^2]$$

Let's assume that the noise added is Gaussian as follows: $$\epsilon \sim N(0, \lambda I)$$, then the new objective function is given by:$$L(w) = E[(w^T(x + \epsilon)-y)^2]$$.

To compute it, we simplify: $$L'(w) = E[(w^T x -y + w^T\epsilon)^2]$$ $$L'(w) = E[(w^T x - y)^2 + 2(w^Tx-y)w^T\epsilon +w^T\epsilon \epsilon^Tw]$$ $$L'(w) = E[(w^T x - y)^2] + E[2(w^Tx-y)w^T\epsilon] + E[w^T\epsilon \epsilon^Tw]$$

We know that the expectation for $$\epsilon$$ is $$0$$ so, the middle term becomes $$0$$ and we are left with:$$L'(w) = L(w) + 0 + w^TE[\epsilon \epsilon^T]w$$

The last term can be simplified as: $$L'(w) = L(w) + w^T\lambda Iw$$

And therefore, the objective function simplifies to that of L2-regularization: $$L'(w) = L(w) + \lambda||w||^2$$

</details>

<details>

<summary>[UBER] L1 vs L2</summary>

What is L1 and L2 regularization? What are the differences between the two?

**Answer** [(Source)](https://www.nicksingh.com/posts/30-machine-learning-interview-questions-ml-interview-study-guide)

$$L1$$ and $$L2$$ regularization are both methods of regularization that attempt to prevent overfitting in machine learning. For a regular regression model assume the loss function is given by $$L$$. $$L1$$ adds the absolute value of the coefficients as a penalty term, whereas $$L2$$ adds the squared magnitude of the coefficients as a penalty term.

The loss function for the two are:

* $$Loss(L_1) = L + \lambda |w_i|$$
* $$Loss(L_2) = L + \lambda |w_i^2|$$

Where the loss function $$L$$ is the sum of errors squared, given by the following, where $$f(x)$$ is the model of interest, for example, linear regression with $$p$$ predictors:

$$L = \sum_{i=1}^{n} (y_i - f(x_i))^2 = \sum_{i=1}^{n} (y_i - \sum_{j=1}^{p}(x_{ij}w_j) )^2 \space \text{for linear regression}$$

If we run gradient descent on the weights $$w$$, we find that $$L1$$ regularization will force any weight closer to $$0$$, irrespective of its magnitude, whereas, for the $$L2$$ regularization, the rate at which the weight goes towards $$0$$ becomes slower as the rate goes towards $$0$$. Because of this, $$L1$$ is more likely to “zero” out particular weights, and hence removing certain features from the model completely, leading to more sparse models.

</details>

<details>

<summary>[TESLA] Choice of Cost Function</summary>

You're working with several sensors that are designed to predict a particular energy consumption metric on a vehicle. Using the outputs of the sensors, you build a linear regression model to make the prediction. There are many sensors, and several of the sensors are prone to complete failure.

What are some cost functions you might consider, and which would you decide to minimize in this scenario?

**Answer** [(Source)](https://www.nicksingh.com/posts/30-machine-learning-interview-questions-ml-interview-study-guide)

There are two potential cost functions here, one using the $$L1$$ norm and the other using the $$L2$$ norm. Below are two basic cost functions using an L1 and L2 norm respectively:

* $$J(w) = ||Xw-y||$$
* $$J(w) = |Xw-y|^2$$

It would be more sensible to use an $$L1$$ norm in this case since the $$L1$$ norm penalizes the outliers harder and thus gives less weight to the complete failures than the $$L2$$ norm does.

Additionally, it would be prudent to involve a regularization term to account for noise. If we assume that the noise added to each sensor uniformly as follows: $$\epsilon \sim N(0, \lambda I)$$ then using traditional $$L2$$ regularization, we would have the cost function: $$J(w) = ||Xw-y|| + \lambda||w||^2$$

However, given the fact that there are many sensors (and a broad range of how useful they are), we could instead assume that noise is added by: $$\epsilon \sim N(0, \lambda D)$$ where each diagonal term in the matrix D represents the error term used for each sensor (and hence penalizing certain sensors more than others). Then our final cost function is given by: $$J(w) = ||Xw-y|| + \lambda w^TDw$$

</details>

<details>

<summary>[AIRBNB] Prove that maximizing the likelihood is equivalent to minimizing the sum of squared residuals</summary>

Suppose you are running a linear regression and model the error terms as being normally distributed. Show that in this setup, maximizing the likelihood of the data is equivalent to minimizing the sum of squared residuals.

**Answer** [(Source)](https://cppcodingzen.com/?p=1609)

A mathematical derivation like this requires us to:

* Define correct Mathematical symbols and their relationships through equations
* Recall and use the definitions of the terms like **likelihood** and **normally distributed**
* Perform Mathematical manipulation to derive the required result

**Problem Setup:**

A linear regression model proposes that the output $$y$$ is linearly dependent on the input vector $$X$$ by the relation,

$$y = W^T X + \beta$$

Where, $$X$$ is an $$m$$-dimensional vector, and $$(W; \beta) = \{w_1, w_2, ..., w_m; \beta\}$$ are the parameters of the model.

Next, we are give a set of training data points, consisting of

* a set of input vectors, $$X = \{X_1, X_2, ..., X_n\}$$. Note that every input $$X_i$$ is a vector, $$X_i = \{X_{i1}, X_{i2}, ..., X_{im}\}$$
* and a set of outputs $$Y = \{y_1, y_2, ..., y_n\}$$

Given the values of the parameters $$W$$ and $$\beta$$, the estimate $$\hat{y}$$ is given by

$$\hat{y}_i = \sum_{j=1}^m X_{ij} * w_j + \beta = X_{i1} * w_1 + X_{i2} * w_2 + ... + X_{im} * w_m + \beta$$.

Finally, the error term for $$i^{th}$$ input is simply the difference between the observed value $$y$$ and the estimate $$\hat{y}$$.

$$\epsilon_i(W, \beta) = y_i - \hat{y}_i = y_i - \sum_{j=1}^m X_{ij} * w_j - \beta$$

Note that the error term depends on the parameters of the model $$W$$ and $$\beta$$, and hence is denoted as $$\epsilon_i(W, \beta)$$.

**Likelihood:**

Take a look at the problem statement again. We are assuming that the error terms are normally distributed. There is an implicit assumption that all the error terms are independent of each other. (Make sure you make this assumption explicit to your interviewer).

What does it mean for the error term to be normally distributed. It means that, by definition, the probability distribution function of the $$i^{th}$$ error term is given by

$$l(\epsilon_i|W; \beta) = \frac{1}{\sqrt{2\pi}\sigma}exp\{\frac{-\epsilon_i^2}{2\sigma^2}\}$$

This probability distribution function of the $$i^{th}$$ input is also called its likelihood function, and also depends on the parameters of the model, $$W$$ and $$\beta$$.

Since we are assuming that the error terms are also independent, their joint probability distribution, is given by the product of their likelihood.

$$l = \displaystyle \prod_{i=1}^n l(\epsilon_i|W; \beta)$$ $$= \displaystyle \prod_{i=1}^n \frac{1}{\sqrt{2\pi}\sigma}exp\{\frac{-\epsilon_i^2}{2\sigma^2}\}$$ $$= \displaystyle \frac{1}{(\sqrt{2\pi}\sigma)^n} \prod_{i=1}^n exp\{\frac{-\epsilon_i^2}{2\sigma^2}\}$$ $$= \displaystyle \frac{1}{(\sqrt{2\pi}\sigma)^n} \prod_{i=1}^n exp\{\frac{-(y_i - \sum_{j=1}^m X_{ij} * w_j - \beta)^2}{2\sigma^2}\}$$

**Maximum Likelihood Estimator:**

The maximum likelihood estimator seeks to maximize the likelihood function defined above. For the maximization,

* We can ignore the constant $$\frac{1}{(\sqrt{2\pi}\sigma)^n}$$
* We can also take the log of the likelihood function, converting the product into sum

The log likelihood function of the errors is given by

$$L = log(l)$$ $$= \displaystyle log(\prod_{i=1}^n exp\{\frac{-(y_i - \sum_{j=1}^m X_{ij} * w_j - \beta)^2}{2\sigma^2}\})$$ $$= \displaystyle \sum_{i=1}^n {\frac{-(y_i - \sum_{j=1}^m X_{ij} * w_j - \beta)^2}{2\sigma^2}}$$

As a final step, for the purpose of optimization, we can ignore the constant multiplier $$2\sigma^2$$ from the summation, giving us

$$L = \displaystyle \sum_{i=1}^n -(y_i - \sum_{j=1}^m X_{ij} * w_j - \beta)^2$$

But this is just the **negative of the sum of squared errors!**

Thus, if you want to maximize the likelihood (or log likelihood) of the errors, you better minimize the sum of squared errors of the estimates.

</details>

<details>

<summary>[GOOGLE] Linear Regression Assumptions and Diagnostics</summary>

What are the core assumptions of ordinary least squares (OLS) linear regression, and how can you diagnose whether each assumption is violated?

**Answer**

For a linear model $$Y = X\beta + \epsilon$$, the key assumptions and their corresponding diagnostic checks are:

1. **Linearity:** The true conditional mean $$\mathbb{E}[Y \mid X]$$ is a linear function of the parameters $$\beta$$.
   * **Diagnosis:** Plot **Residuals vs. Fitted values** (or residuals vs. individual predictors / partial residual plots). A random scatter around $$0$$ supports linearity, whereas a curved or U-shaped pattern signals non-linearity.
2. **Independence of Errors (No Autocorrelation):** Error terms $$\epsilon_i$$ are uncorrelated across observations ($$\text{Cov}(\epsilon_i, \epsilon_j) = 0$$ for $$i \neq j$$). This is frequently violated in time-series or clustered/spatial data.
   * **Diagnosis:** Inspect **Residuals vs. Time/Order**, plot the **Autocorrelation Function (ACF)** of residuals, or run the **Durbin-Watson test** (values far from $$2$$ indicate autocorrelation).
3. **Homoscedasticity (Constant Variance):** The variance of the error term is constant across all levels of the predictors, $$\text{Var}(\epsilon_i \mid X) = \sigma^2$$.
   * **Diagnosis:** Check the **Residuals vs. Fitted** or **Scale-Location** plot for a fan/cone shape (heteroscedasticity), or run formal tests such as **Breusch-Pagan** or **White's test**.
4. **Normality of Errors:** Residuals are approximately normally distributed, $$\epsilon_i \sim \mathcal{N}(0, \sigma^2)$$. (Note: OLS coefficients remain unbiased without normality, but finite-sample $$t$$-tests, $$F$$-tests, and prediction intervals rely on it.)
   * **Diagnosis:** Use a **Q-Q plot** (points should fall along the 45-degree reference line), histogram of residuals, or formal tests like **Shapiro-Wilk** or **Kolmogorov-Smirnov**.
5. **No Perfect Multicollinearity (Low Collinearity):** Predictors are linearly independent ($$X^T X$$ is invertible). High correlation among predictors inflates coefficient variance.
   * **Diagnosis:** Compute pairwise correlations and **Variance Inflation Factors** ($$\text{VIF}_j = \frac{1}{1 - R_j^2}$$); values above $$5$$–$$10$$ warrant attention.
6. **Exogeneity (Zero Conditional Mean):** $$\mathbb{E}[\epsilon \mid X] = 0$$, meaning errors are uncorrelated with the predictors (no omitted variable bias, simultaneity, or measurement error in $$X$$).
   * **Diagnosis:** Difficult to prove from residuals alone because OLS forces sample residuals to be orthogonal to $$X$$; rely on domain knowledge, omitted-variable checks, or instrumental variable diagnostics.

</details>

<details>

<summary>[GOOGLE] Multicollinearity in Multiple Linear Regression</summary>

Suppose you fit a multiple linear regression and suspect that several predictors are strongly correlated with one another. How does multicollinearity affect the regression results, and how can you address it?

**Answer**

**Effects on Regression Results**

* **Unbiasedness & Predictions Largely Intact:** Assuming the predictors are not _perfectly_ collinear (so $$X^T X$$ remains invertible), OLS estimates $$\hat{\beta}$$ are still unbiased, and overall model fit ($$R^2$$) and predictions $$\hat{y}$$ on data with the same correlation structure remain largely unaffected. (If predictors are _perfectly_ collinear, $$X^T X$$ is singular and no unique OLS solution exists.)
* **Inflated Coefficient Variance:** Because $$(X^T X)^{-1}$$ becomes ill-conditioned, the standard errors of the correlated coefficients grow by a factor of $$\sqrt{\text{VIF}_j}$$.
* **Unstable Estimates & Sign Flips:** Small changes in the training sample or adding/removing a feature can cause correlated coefficients to swing wildly or even flip signs, hurting interpretability.
* **Misleading Hypothesis Tests:** Inflated standard errors shrink $$t$$-statistics and raise $$p$$-values. Truly important predictors may look statistically insignificant individually, even when the overall $$F$$-test shows the model is highly significant.

**Detection**

* Compute the **Variance Inflation Factor (VIF)** for each predictor $$\text{VIF}_j = \frac{1}{1 - R_j^2}$$, where $$R_j^2$$ comes from regressing feature $$j$$ on all other predictors. A VIF $$> 5$$ or $$10$$ indicates problematic multicollinearity.
* Inspect the correlation matrix of predictors and the **condition number** of $$X^T X$$.

**Remedies**

1. **Remove Redundant Predictors:** Drop one or more highly correlated features guided by domain knowledge, VIF, or stepwise/subset selection.
2. **Combine Features:** Merge correlated variables into a single meaningful composite (e.g., averaging standardized scores or forming a ratio/difference).
3. **Dimensionality Reduction:** Transform predictors into orthogonal components using **Principal Component Analysis (PCA)** or **Partial Least Squares (PLS)** before fitting the regression (trading off raw feature interpretability).
4. **Regularization:** Use **Ridge Regression (**$$L_2$$**)**, which adds $$\lambda I$$ to $$X^T X$$ so $$(X^T X + \lambda I)^{-1}$$ is well-conditioned and shrinks correlated coefficients together smoothly, or **Elastic Net (**$$L_1 + L_2$$**)** to combine variance reduction with feature selection.

</details>

<details>

<summary>[SQUARE] Squared Error (L2) vs. Absolute Error (L1)</summary>

What are the key differences between training a regression model that minimizes squared error (MSE / L2 loss) versus one that minimizes absolute error (MAE / L1 loss)? When should you pick one over the other?

**Answer**

Both MSE ($$\frac{1}{n}\sum_{i=1}^n (y_i - \hat{y}_i)^2$$) and MAE ($$\frac{1}{n}\sum_{i=1}^n |y_i - \hat{y}_i|$$) measure prediction error and sit at $$0$$ for a perfect model—but they treat large mistakes, outliers, and optimization very differently:

**1. Outlier Sensitivity & Statistical Meaning**

* **MSE (L2) punishes big mistakes quadratically:** Being off by $$10$$ hurts $$100\times$$ more than being off by $$1$$. That makes MSE super sensitive to outliers—one wild data entry can drag your whole regression line across the room. Statistically, minimizing MSE estimates the **conditional mean** $$\mathbb{E}[Y \mid X]$$ (and corresponds to Maximum Likelihood Estimation under Gaussian noise).
* **MAE (L1) punishes mistakes linearly:** Being off by $$10$$ hurts only $$10\times$$ more than being off by $$1$$. Because every point's gradient has constant magnitude $$\pm 1$$ regardless of how huge its residual is, MAE is far more **robust to outliers**. Statistically, minimizing MAE estimates the **conditional median** $$\text{Median}(Y \mid X)$$ (corresponding to MLE under Laplace noise).

**2. Optimization & Smoothness**

* **MSE is smooth and differentiable everywhere:** Its gradient $$2(\hat{y}_i - y_i)$$ shrinks gracefully as predictions get close to the truth, and OLS even enjoys a closed-form solution $$\hat{\beta} = (X^T X)^{-1} X^T y$$.
* **MAE has a sharp "V" kink at zero error:** It is not differentiable at $$y_i = \hat{y}_i$$, requiring subgradient methods, linear programming, or smoothed approximations like **Huber loss** (quadratic near $$0$$, linear in the tails) to optimize smoothly.

**3. When to Choose Which?**

* **Pick MSE / RMSE** when large errors are genuinely catastrophic (e.g., ETA delays or financial risk where missing by 30 minutes is far worse than three 10-minute misses) and your data is relatively clean or normally distributed.
* **Pick MAE** when your dataset contains heavy tails or corrupted outliers (say, sensor glitches or skewed home prices), or when you want predictions aligned with the typical (median) outcome rather than being pulled by rare extremes.

</details>

<details>

<summary>[SALESFORCE] Making Models Robust to Outliers</summary>

Suppose your dataset has extreme outliers that are distorting model performance. What techniques can you use to make your modeling pipeline more robust to outliers?

**Answer**

Before reaching for a hammer, **investigate first!** Are the outliers measurement glitches (a negative age or a 999999 placeholder) or genuine high-value events (a whale enterprise customer or fraudulent spike)? Once you know what you're dealing with, you have a multi-layer toolkit:

1. **Choose Outlier-Resistant Loss Functions:**
   * Swap squared error (MSE) for **MAE (L1)** or **Huber Loss** (which behaves like MSE for small residuals and linear MAE beyond a threshold $$\delta$$), preventing single extreme residuals from dominating gradients.
2. **Pick Naturally Robust Model Families:**
   * **Tree-based models** (Random Forests, Gradient Boosted Trees) split on feature rank order/thresholds rather than raw Euclidean distances or dot products, making them largely insensitive to extreme feature outliers (though boosted trees can still chase extreme _target_ residuals unless using Huber/L1 loss!).
   * Consider **Quantile Regression** or **RANSAC** / **Theil-Sen** estimators for linear trends.
3. **Transform Features or Targets:**
   * Apply monotonic variance-stabilizing transforms like $$\log(1 + x)$$, square root, or **Box-Cox / Yeo-Johnson** to tame heavy right-skewed variables (income, revenue, dwell time).
4. **Winsorize (Clip) Extreme Values:**
   * Cap extreme values at chosen quantiles—for instance, 90% winsorization clips everything below the 5th percentile and above the 95th percentile to those boundary values (compute thresholds strictly on the _training_ split!).
5. **Regularize Parameters:**
   * Add **L1 / L2 regularization** so weights don't swing wildly chasing a handful of high-leverage points.
6. **Inspect & Selectively Remove True Errors (Last Resort):**
   * Use diagnostics like **Cook's distance** (combining residual size and leverage), IQR rules, or Isolation Forests. Only drop observations if you confirm they are genuine data-logging errors—blindly deleting real extremes throws away valuable variance and breaks production generalization!

</details>

<details>

<summary>[TWO SIGMA] Duplicating Every Row in Linear Regression</summary>

Suppose you fit an Ordinary Least Squares (OLS) linear regression on a dataset $$(X, y)$$, and then accidentally duplicate every single row so the dataset has twice as many observations. What happens to your estimated $$\hat{\beta}$$ coefficients—and does anything else change?

**Answer**

**1. What Happens to** $$\hat{\beta}$$**? Absolutely Nothing!**

Let the original design matrix be $$X \in \mathbb{R}^{n \times p}$$ and target vector be $$y \in \mathbb{R}^n$$. Recall the closed-form OLS estimator:

$$\hat{\beta} = (X^T X)^{-1} X^T y$$

When we duplicate every row once, the new dataset stacks $$X$$ and $$y$$ on top of themselves:

$$\tilde{X} = \begin{bmatrix} X \\ X \end{bmatrix}, \qquad \tilde{y} = \begin{bmatrix} y \\ y \end{bmatrix}$$

Now compute the new Gram matrix and cross-product:

$$\tilde{X}^T \tilde{X} = \begin{bmatrix} X^T & X^T \end{bmatrix} \begin{bmatrix} X \\ X \end{bmatrix} = X^T X + X^T X = 2 X^T X$$

$$\tilde{X}^T \tilde{y} = \begin{bmatrix} X^T & X^T \end{bmatrix} \begin{bmatrix} y \\ y \end{bmatrix} = 2 X^T y$$

Plug these straight into the OLS formula:

$$\hat{\beta}_{\text{dup}} = (\tilde{X}^T \tilde{X})^{-1} \tilde{X}^T \tilde{y} = (2 X^T X)^{-1} (2 X^T y) = \frac{1}{2} (X^T X)^{-1} \cdot 2 X^T y = (X^T X)^{-1} X^T y = \hat{\beta}$$

The factor of $$2$$ cancels cleanly! Intuitively, minimizing $$\sum_{i=1}^{n} 2(y_i - x_i^T \beta)^2$$ has the exact same minimizer as minimizing $$\sum_{i=1}^{n} (y_i - x_i^T \beta)^2$$.

**2. Bonus Follow-Up Interviewers Love: What&#x20;**_**Does**_**&#x20;Change?**

Even though $$\hat{\beta}$$ (and $$R^2$$) stays identical, your **statistical inference gets fooled**:

* **Standard errors shrink artificially:** OLS assumes all $$2n$$ rows are independent. Since $$(\tilde{X}^T \tilde{X})^{-1} = \frac{1}{2}(X^T X)^{-1}$$ while $$\hat{\sigma}^2 = \frac{2 \cdot RSS}{2n - p} \approx \frac{RSS}{n - p}$$, the estimated coefficient standard errors shrink by roughly $$\frac{1}{\sqrt{2}}$$!
* $$t$$**-statistics inflate and** $$p$$**-values drop:** Features start looking statistically significant just because you copy-pasted the spreadsheet! (And if you had regularized with a fixed penalty $$\lambda \|\beta\|_2^2$$ _without_ dividing the loss by $$n$$, duplicating rows doubles the data-fit term relative to $$\lambda$$, effectively halving regularization strength!)

</details>

<details>

<summary>[GOOGLE] Variance-Covariance Matrix of OLS Parameter Estimates</summary>

In multiple linear regression $$Y = X\beta + \varepsilon$$ with $$\mathbb{E}[\varepsilon \mid X] = 0$$ and homoscedastic, uncorrelated errors $$\operatorname{Var}(\varepsilon \mid X) = \sigma^2 I$$, derive the variance-covariance matrix $$\operatorname{Var}(\hat{\beta} \mid X)$$ of the OLS estimator $$\hat{\beta}$$.

**Answer**

This derivation is one of those matrix algebra classics that looks intimidating at line 1 and suddenly melts like butter once you substitute $$Y = X\beta + \varepsilon$$!

**Step 1: Write the Closed-Form OLS Estimator**

Assuming $$X \in \mathbb{R}^{n \times p}$$ has full column rank (so $$X^T X$$ is invertible):

$$\hat{\beta} = (X^T X)^{-1} X^T Y$$

**Step 2: Substitute the True Linear Model**

Plug $$Y = X\beta + \varepsilon$$ into $$\hat{\beta}$$:

$$\hat{\beta} = (X^T X)^{-1} X^T (X\beta + \varepsilon) = (X^T X)^{-1}(X^T X)\beta + (X^T X)^{-1} X^T \varepsilon = \beta + (X^T X)^{-1} X^T \varepsilon$$

Notice how clean that is: the true parameter $$\beta$$ is a fixed constant, so **all randomness in** $$\hat{\beta}$$ **comes purely from** $$A\varepsilon$$, where $$A = (X^T X)^{-1} X^T$$! (Bonus: since $$\mathbb{E}[\varepsilon \mid X] = 0$$, this also immediately proves $$\mathbb{E}[\hat{\beta} \mid X] = \beta$$—OLS is unbiased!)

**Step 3: Apply the Matrix Covariance Rule**

For any deterministic matrix $$A$$ (conditioning on $$X$$) and random vector $$\varepsilon$$, the covariance transforms quadratically as $$\operatorname{Var}(A\varepsilon) = A\,\operatorname{Var}(\varepsilon)\,A^T$$. Applying this here:

$$\operatorname{Var}(\hat{\beta} \mid X) = \operatorname{Var}\big((X^T X)^{-1} X^T \varepsilon \mid X\big) = \big((X^T X)^{-1} X^T\big) \,\operatorname{Var}(\varepsilon \mid X)\, \big((X^T X)^{-1} X^T\big)^T$$

**Step 4: Simplify Using** $$\operatorname{Var}(\varepsilon \mid X) = \sigma^2 I$$

Since $$(X^T X)^{-1}$$ is symmetric (so $$\big((X^T X)^{-1}\big)^T = (X^T X)^{-1}$$) and $$(AB)^T = B^T A^T$$:

$$\operatorname{Var}(\hat{\beta} \mid X) = (X^T X)^{-1} X^T (\sigma^2 I) X (X^T X)^{-1} = \sigma^2 (X^T X)^{-1} (X^T X) (X^T X)^{-1} = \sigma^2 (X^T X)^{-1}$$

**Why this formula matters in real interviews:**

* **Multicollinearity alert:** When predictors are strongly correlated, $$X^T X$$ is nearly singular, so $$(X^T X)^{-1}$$ blows up—directly inflating the diagonal variances (your coefficient estimates wobble wildly!).
* **Sample size intuition:** Doubling sample size roughly doubles $$X^T X$$, shrinking coefficient variance by half and standard errors by $$\frac{1}{\sqrt{2}}$$.

</details>

<details>

<summary>[YANDEX] Predicting Strictly Positive Targets: Which Models Can Extrapolate Negative?</summary>

Suppose all training target values satisfy $$y_i > 0$$. Among **Linear Regression**, **KNN Regression**, **Decision Tree**, **Random Forest**, **Gradient Boosted Trees (GBDT)**, and **Neural Networks**, which models can output a **negative** prediction $$\hat{y} < 0$$ on a new test point?

**Answer**

* **Models That CANNOT Predict $$< 0$$:**
  * **KNN Regression:** Outputs a weighted average of nearby training $$y_i > 0$$ values, so $$\hat{y} \in [\min y_i, \max y_i] > 0$$.
  * **Decision Tree & Random Forest:** Each leaf outputs the mean of training $$y_i$$ inside that leaf, and Random Forest averages leaf means—always strictly positive!
* **Models That CAN Predict $$< 0$$:**
  * **Linear Regression:** Extrapolates linearly along $$w^T x + b$$; moving outside the training region can easily cross zero into negative predictions.
  * **Gradient Boosted Decision Trees (GBDT)!** *(Classic interview trap!)* Even though a single tree outputs positive means, GBDT predicts $$F_0 + \eta \sum_m h_m(x)$$ where later trees fit **negative residuals** $$(y_i - \hat{y}_i) < 0$$! On an unseen combination of features where several negative residual corrections stack up, the sum can dip below zero unless constrained via a `log` link / Tweedie / Poisson objective!
  * **Neural Network (with linear output head):** Unless wrapped in `ReLU`, `softplus`, or `exp` at the output layer, a linear output $$w^T h + b$$ is unconstrained and can output negative numbers.

</details>

<details>

<summary>[GOOGLE] Closed-Form Normal Equation vs. Gradient Descent vs. SVD for OLS</summary>

Compare solving Ordinary Least Squares via the Normal Equation $$\hat{\beta} = (X^T X)^{-1} X^T y$$, SVD/QR decomposition, and Iterative Gradient Descent. When does each win?

**Answer**

1. **Normal Equation ($$\hat{\beta} = (X^T X)^{-1} X^T y$$):**
   * *Complexity:* Forming $$X^T X$$ takes $$O(n d^2)$$ and inverting it takes $$O(d^3)$$.
   * *Limitations:* Fails when $$X^T X$$ is singular (perfect multicollinearity or $$d > n$$), squares the matrix condition number $$\kappa(X^T X) = \kappa(X)^2$$ (hurting numerical precision), and becomes infeasible when $$d \ge 10^4\text{–}10^5$$.
2. **QR / SVD Decomposition (Used by `sklearn.LinearRegression` & `numpy.linalg.lstsq`):**
   * Avoids forming $$X^T X$$ explicitly, handles rank-deficient/underdetermined cases ($$d > n$$) by returning the **minimum-norm** Moore-Penrose pseudoinverse solution $$\hat{\beta} = X^+ y$$, and stays numerically stable at $$O(nd^2)$$ cost.
3. **Gradient Descent / SGD / Conjugate Gradient:**
   * Scales linearly in features $$O(n d)$$ per pass (or $$O(bd)$$ per mini-batch), requires no $$O(d^2)$$ matrix storage, and easily accommodates huge $$d$$ (e.g., 100K+ sparse TF-IDF columns), out-of-core streaming, or non-differentiable L1 penalties.

</details>

<details>

<summary>[OLX] Interpreting Linear Model Weights and the Intercept Safely</summary>

In a linear regression model $$\hat{y} = w_0 + w_1 x_1 + w_2 x_2$$, (1) what is the meaning of the intercept $$w_0$$, and (2) if $$|w_1| > |w_2|$$, can you conclude that feature $$x_1$$ is more important than $$x_2$$?

**Answer**

1. **Meaning of the Intercept ($$w_0$$):** The expected value of $$\hat{y}$$ when **all features equal zero** ($$x_1 = x_2 = 0$$).
   * *Caveat:* If `x = 0` is outside the domain (e.g., predicting house price when `sqft = 0` or medical risk when `age = 0`), $$w_0$$ is not physically meaningful on its own unless you first **mean-center** features (then $$w_0$$ equals the predicted outcome at the average sample!).
2. **Does $$|w_1| > |w_2|$$ Mean $$x_1$$ Is More Important? No—three traps!**
   * **Feature Scale:** Changing `distance` from meters to kilometers multiplies its weight by `1,000` without changing importance at all! You must standardize features (Z-score) to compare standardized $$\beta$$ weights.
   * **Multicollinearity:** If $$x_1$$ and $$x_2$$ are strongly correlated, OLS can split their combined effect arbitrarily (e.g., $$w_1 = +50, w_2 = -49$$), inflating magnitudes wildly.
   * **Range & Sparsity:** A rare binary indicator with large weight may explain far less total target variance across the population than a common continuous variable with a moderate weight.

</details>

---

## Related Chapters

* [Bias/Variance Tradeoff](bias-variance-tradeoff.md)
* [Classification](classification.md)
* [Linear Regression from Scratch](../python/algorithms-from-scratch/linear-regression.md)
* [Feature Scaling](../model-building/data/scaling.md)
