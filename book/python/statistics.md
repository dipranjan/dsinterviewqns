---
description: "Practice Python statistics and probability coding interview questions: bootstrapping, Monte Carlo simulation, sampling, and hypothesis testing."
---

# Statistics

Python statistics coding questions combine probability, random sampling, bootstrapping, and numerical simulation to verify statistical intuition in code.

## Questions

<details>

<summary>JOIN Dataframes</summary>

Can you tell me the ways in which 2 pandas data frames can be joined?

**Answer**

* merge() is used to combine two (or more) dataframes on the basis of values of common columns (indices can also be used, use left\_index=True and/or right\_index=True)
* concat() is used to append one (or more) dataframes one below the other (or sideways, depending on whether the axis option is set to 0 or 1).
* join() is used to merge 2 dataframes on the basis of the index; instead of using merge() with the option left\_index=True we can use join().

</details>

<details>

<summary>[GOOGLE] Normal Distribution</summary>

Write a function to generate N samples from a normal distribution and plot the histogram.

**Answer**

```python
import numpy as np
import numpy as np
import matplotlib.pyplot as plt

def generate_samples(n, mean, std):
  """Generates N samples from a normal distribution with mean `mean` and standard deviation `std`."""
  return np.random.normal(mean, std, n)

def plot_histogram(samples):
  """Plots a histogram of the given samples."""
  plt.hist(samples, bins=100)
  plt.show()

# Generate 100 samples from a normal distribution with mean 0 and standard deviation 1.
samples = generate_samples(1000, 0, 1)

# Plot the histogram of the samples.
plot_histogram(samples)
```

</details>

<details>

<summary>[UBER] Bernoulli trial generator</summary>

Given a random Bernoulli trial generator, write a function to return a value sampled from a normal distribution.

**Answer**

```python
# *Solution recieved from the community via [merge request](https://github.com/dipranjan/dsinterviewqns/pull/5)*

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# straightforward using the central limit theorem.

p = .5
n = 10000

# returns standard normal output via the central limit theorem
def standard_normal_output(p,n):
    bernoulli_mean = p
    bernoulli_variance = p*(1-p)
    bernoulli_std = abs(np.sqrt(bernoulli_variance))
    sample = np.random.binomial(size = n, n = 1, p = p)
    return (sample.mean() - bernoulli_mean)/(bernoulli_std/np.sqrt(n))

# now we plot this output 10000 times to indeed show it is a standard normal distribution
def plot_output():
    outputs=[]
    for i in range(0,n):
        outputs.append(standard_normal_output(p=p,n=n))
    num_bins = 20
    plt.hist(outputs, bins=num_bins, facecolor='blue', alpha=0.5)
    plt.show() 
plot_output()
```

</details>

<details>

<summary>[PINTEREST] Interquartile Distance</summary>

Given an array of unsorted random numbers (decimals) find the interquartile distance.

**Answer**

```python
# Interquartile distance is the difference between first and third quartile

# first let's generate a list of random numbers

import random
import numpy as np

li = [round(random.uniform(33.33, 66.66), 2) for i in range(50)]
print(li)

qtl_1 = np.quantile(li,.25)
qtl_3 = np.quantile(li,.75)

print("Interquartile distance: ", qtl_1 - qtl_3)
```

</details>

<details>

<summary>[GENENTECH] Imputing the median</summary>

Write a function cheese\_median to impute the median price of the selected California cheeses in place of the missing values. You may assume at least one cheese is not missing its price.

**Answer**

```python
import pandas as pd

cheeses = {"Name": ["Bohemian Goat", "Central Coast Bleu", "Cowgirl Mozzarella", "Cypress Grove Cheddar", "Oakdale Colby"], "Price" : [15.00, None, 30.00, None, 45.00]}

df_cheeses = pd.DataFrame(cheeses)
```

</details>

<details>

<summary>Show the Central Limit Theorem</summary>

In order to do this we will start with a non-normal distribution example the uniform distribution. Next, we will sample that distribution and get the mean of the sample, we will do this repeatedly. As per the central limit theorem the plot of the means will resemble a normal distribution.

**Answer**

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

def sampling(n):
    # Create sample from uniform distribution
    sample = np.random.uniform(size=n, low = 1, high = 6)
    return sample.mean() #3.5 subtract the population mean if you want mean=0 for the normal distribution

# now we sample this 10000 times to indeed show it is a standard normal distribution
def plot_output(n):
    outputs=[]
    for i in range(0,n):
        outputs.append(sampling(30))
    num_bins = 20
    plt.hist(outputs, bins=num_bins, facecolor='blue', alpha=0.5)
    plt.title("Sample")
    plt.show() 

plot_output(10000)

```

![Statistics - Questions: image (4](<../.gitbook/assets/image (4).png>)

</details>

<details>

<summary>[STRIPE] Estimating Pi with Monte Carlo</summary>

Write a Python function to approximate $$\pi$$ using a Monte Carlo simulation based on throwing random darts at a square containing an inscribed circle.

**Answer**

**Intuition & Geometry (Step-by-Step)**

1. **Set up the bounding square and inscribed circle:** Place a circle of radius $$r = 1$$ centered at $$(0, 0)$$ inside a square spanning $$[-1, 1] \times [-1, 1]$$ (side length $$2$$):
   * Area of the square: $$\text{Area}_{\text{square}} = 2 \times 2 = 4$$
   * Area of the inscribed circle: $$\text{Area}_{\text{circle}} = \pi r^2 = \pi (1)^2 = \pi$$
2. **Relate dart throws to area ratio:** Because each dart $$(x, y)$$ is sampled uniformly inside the square ($$x \sim U(-1, 1)$$, $$y \sim U(-1, 1)$$), the probability it lands inside or on the circle ($$x^2 + y^2 \le 1$$) equals the ratio of the circle's area to the square's area:

$$P(\text{inside circle}) = \frac{\text{Area}_{\text{circle}}}{\text{Area}_{\text{square}}} = \frac{\pi}{4}$$

3. **Estimate** $$\pi$$ **from simulation:** Out of $$N$$ independent dart throws, if $$C$$ land inside the circle, then $$\frac{C}{N} \approx \frac{\pi}{4}$$. Multiplying by $$4$$ gives our Monte Carlo estimator:

$$\hat{\pi} = 4 \cdot \frac{C}{N}$$

_(Because_ $$\hat{p} = C/N$$ _is a sample proportion, its standard error shrinks at rate_ $$\text{SE}(\hat{\pi}) = 4\sqrt{\frac{p(1-p)}{N}} \propto \frac{1}{\sqrt{N}}$$_—meaning 100x more samples are needed for 10x better accuracy.)_

```python
import random


def estimate_pi(num_samples: int = 100_000, seed: int | None = None) -> float:
    """Approximate pi using Monte Carlo dart throws in [-1, 1] x [-1, 1]."""
    rng = random.Random(seed)
    inside_circle = 0

    for _ in range(num_samples):
        x = rng.uniform(-1.0, 1.0)
        y = rng.uniform(-1.0, 1.0)
        if x * x + y * y <= 1.0:
            inside_circle += 1

    return 4.0 * inside_circle / num_samples


# Example usage
print(estimate_pi(200_000, seed=42))  # ~3.1383
```

* **Time Complexity:** $$O(N)$$, where $$N$$ is `num_samples`.
* **Space Complexity:** $$O(1)$$, since points are streamed and counted without storing them.

</details>

<details>

<summary>[ROBINHOOD] Pearson Correlation from Scratch</summary>

Implement a function to compute the Pearson correlation coefficient between two numeric lists `x` and `y` without relying on third-party packages like NumPy or pandas (using only Python built-ins and the `math` module).

**Answer**

The **Pearson correlation coefficient** $$r \in [-1, 1]$$ measures the strength and direction of the **linear** relationship between two sequences $$x$$ and $$y$$:

$$r = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n} (x_i - \bar{x})^2} \cdot \sqrt{\sum_{i=1}^{n} (y_i - \bar{y})^2}} = \frac{\text{Cov}(x, y)}{s_x \, s_y}$$

**Step-by-Step Breakdown**

1. **Compute the sample means:** $$\bar{x} = \frac{1}{n}\sum_{i=1}^n x_i$$ and $$\bar{y} = \frac{1}{n}\sum_{i=1}^n y_i$$.
2. **Center both lists & compute the numerator:** Subtract $$\bar{x}$$ from each $$x_i$$ and $$\bar{y}$$ from each $$y_i$$, then sum their products $$\sum (x_i - \bar{x})(y_i - \bar{y})$$. When $$x_i$$ and $$y_i$$ move above/below their means together, the product is positive; when they move oppositely, it is negative.
3. **Normalize by the spreads (denominator):** Compute $$\sqrt{\sum (x_i - \bar{x})^2}$$ and $$\sqrt{\sum (y_i - \bar{y})^2}$$ so $$r$$ is unit-free and bounded in $$[-1, 1]$$ (note that the $$\frac{1}{n-1}$$ factors in covariance and standard deviations cancel out).
4. **Worked example:** For $$x = [1, 2, 3, 4]$$ and $$y = [2, 4, 6, 8]$$, $$\bar{x} = 2.5$$ and $$\bar{y} = 5$$.
   * Centered $$x$$: $$[-1.5, -0.5, 0.5, 1.5]$$ (sum of squares $$= 5$$)
   * Centered $$y$$: $$[-3, -1, 1, 3]$$ (sum of squares $$= 20$$)
   * Cross-product sum: $$(-1.5)(-3) + (-0.5)(-1) + (0.5)(1) + (1.5)(3) = 10$$
   * $$r = \frac{10}{\sqrt{5} \cdot \sqrt{20}} = \frac{10}{\sqrt{100}} = 1.0$$.

```python
import math


def pearson_correlation(x: list[float], y: list[float]) -> float:
    """Compute Pearson correlation coefficient using only built-ins and math."""
    if len(x) != len(y) or len(x) == 0:
        raise ValueError("Input lists must be non-empty and of equal length.")

    n = len(x)
    mean_x = sum(x) / n
    mean_y = sum(y) / n

    numerator = sum((xi - mean_x) * (yi - mean_y) for xi, yi in zip(x, y))
    denom_x = math.sqrt(sum((xi - mean_x) ** 2 for xi in x))
    denom_y = math.sqrt(sum((yi - mean_y) ** 2 for yi in y))

    if denom_x == 0 or denom_y == 0:
        raise ValueError("Correlation is undefined when standard deviation is zero.")

    return numerator / (denom_x * denom_y)


# Example usage
print(pearson_correlation([1, 2, 3, 4], [2, 4, 6, 8]))  # 1.0
print(pearson_correlation([1, 2, 3, 4], [8, 6, 4, 2]))  # -1.0
```

* **Time Complexity:** $$O(n)$$, where $$n$$ is the length of the input lists.
* **Space Complexity:** $$O(1)$$ auxiliary space (generator expressions iterate without allocating intermediate lists).

</details>

<details>

<summary>[LYFT] Weighted Category Sampling</summary>

Given a list of categories and associated probability weights (for example, `A: 0.20`, `B: 0.15`, `C: 0.35`, `D: 0.30`), how would you draw random samples according to those weights? How can you implement this cleanly for an arbitrary number of categories while keeping memory usage low?

**Answer**

A naive approach expands categories into a replicated array (e.g., 20 copies of `A`, 15 of `B`, etc. for 100 slots), which breaks down for arbitrary floating-point weights and wastes memory when denominators are large.

Instead, use **cumulative weights (prefix sums) + binary search** to partition the number line $$[0, W)$$ into contiguous sub-intervals proportional to each category's weight:

**Step-by-Step Walkthrough**

1. **Build the cumulative weight array (length** $$k$$**):** Ignore zero-weight categories and compute running sums $$c_j = \sum_{i=1}^{j} w_i$$, where $$W = c_k$$ is the total weight.
   * For `["A", "B", "C", "D"]` with weights `[0.20, 0.15, 0.35, 0.30]`:
     * `cum_weights = [0.20, 0.35, 0.70, 1.00]` (`W = 1.00`)
     * Each category owns an interval whose length equals its weight:
       * `A`: $$[0.00, 0.20)$$ (length $$0.20$$)
       * `B`: $$[0.20, 0.35)$$ (length $$0.15$$)
       * `C`: $$[0.35, 0.70)$$ (length $$0.35$$)
       * `D`: $$[0.70, 1.00)$$ (length $$0.30$$)
2. **Sample uniformly & binary search:** Draw $$u \sim \text{Uniform}(0, W)$$ and call `bisect.bisect_right(cum_weights, u)` to find the first bucket boundary strictly greater than $$u$$ in $$O(\log k)$$ time.
   * Example: if $$u = 0.52$$, `bisect_right([0.20, 0.35, 0.70, 1.00], 0.52)` returns index `2` (since $$0.35 \le 0.52 < 0.70$$), which maps to `"C"`.

_(Note: For repeated sampling over fixed weights, Python's built-in `random.choices(categories, weights=weights, k=m)` uses this same cumulative-weights + binary-search strategy, and the **Alias Method** can reduce per-sample time further to_ $$O(1)$$ _with_ $$O(k)$$ _preprocessing.)_

```python
import bisect
import random


class WeightedSampler:
    """Memory-efficient weighted sampler using prefix sums and binary search."""

    def __init__(self, categories: list, weights: list[float], seed: int | None = None):
        if len(categories) != len(weights) or not categories:
            raise ValueError("Categories and weights must be non-empty and of equal length.")

        self.categories = []
        self.cum_weights = []
        running_total = 0.0

        for cat, w in zip(categories, weights):
            if w < 0:
                raise ValueError("Weights must be non-negative.")
            if w > 0:
                running_total += w
                self.categories.append(cat)
                self.cum_weights.append(running_total)

        if running_total <= 0:
            raise ValueError("Total weight must be positive.")

        self.total_weight = running_total
        self.rng = random.Random(seed)

    def sample(self, k: int = 1) -> list:
        """Draw k independent samples according to the configured weights."""
        draws = []
        last_idx = len(self.categories) - 1
        for _ in range(k):
            u = self.rng.random() * self.total_weight
            idx = min(bisect.bisect_right(self.cum_weights, u), last_idx)
            draws.append(self.categories[idx])
        return draws


# Example usage
sampler = WeightedSampler(["A", "B", "C", "D"], [0.20, 0.15, 0.35, 0.30], seed=42)
draws = sampler.sample(20_000)
print({c: round(draws.count(c) / len(draws), 3) for c in ["A", "B", "C", "D"]})
```

* **Time Complexity:** $$O(k)$$ preprocessing for $$k$$ categories and $$O(\log k)$$ per sample ($$O(k + m \log k)$$ for $$m$$ draws).
* **Space Complexity:** $$O(k)$$, independent of weight precision or the number of draws.

</details>

---

## Related Chapters

* [Probability Basics](../statistics/probability-basics.md)
* [Central Limit Theorem](../statistics/central-limit-theorem.md)
* [Python Data Manipulation](data-manipulation.md)
