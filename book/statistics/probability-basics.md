---
description: >-
  Probability theory is the mathematical foundation of statistical inference,
  which is indispensable for analyzing data affected by chance, and thus
  essential for data scientists.
---

# Probability Basics

<figure><img src="../.gitbook/assets/prob basic cartoon (1)" alt=""><figcaption></figcaption></figure>

Probability theory is the mathematical framework that allows us to analyze chance events in a logically sound manner. The probability of an event is a number indicating how likely that event will occur.

Note that when we say the probability of a head is 1/2, we are not claiming that any sequence of coin tosses will consist of exactly 50% heads. If we toss a fair coin ten times, it would not be surprising to observe 6 heads and 4 tails, or even 3 heads and 7 tails. But as we continue to toss the coin over and over again, we expect the long-run frequency of heads to get ever closer to 50%.

**In general, it is important in statistics to understand the distinction between theoretical and empirical quantities. Here, the true (theoretical) probability of a head was 1/2, but any realized (empirical) sequence of coin tosses may have more or less than exactly 50% heads.**

## Common Terminologies

The **sample space is the set of all possible outcomes in the experiment**: for some dice $$Ω = {1, 2, 3, 4, 5, 6}$$.

Any **subset of Ω is a valid event**. we can speak of the event $$F$$ of rolling a 4, $$F = {4}$$.

Consider the outcome of a single die roll and call it $$X$$. A reasonable question one might ask is “What is the average value of $$X$$?". We define this notion of “average” as a weighted sum of outcomes. This is called the **expected value**, or expectation of $$X$$, denoted by $$E(X)$$,

$$
Weighted Average = \frac{1}{6} * (1 + 2 + 3 + 4 + 5 + 6) = 3.5
$$

If you play the game $$\infty$$ times the average value becomes $$E(X)$$

The **variance** of a random variable $$X$$ is a nonnegative number that summarizes on average how much $$X$$ differs from its mean, or expectation. The square root of the variance is called the **standard deviation.**

$$
Var(X) = \frac{(1−3.5)^2+(2−3.5)^2+(3−3.5)^2+(4−3.5)^2+(5−3.5)^2+(6−3.5)^2}{6} = \frac{17.5}{6}
$$

## Set

A set, broadly defined, is a collection of objects. In the context of probability theory, we use set notation to specify compound events. For example, we can represent the event roll an even number by the set {2, 4, 6}.

## Permutation and Combination

It can be surprisingly difficult to count the number of sequences or sets satisfying certain conditions. This is where **Premutation and Combination** comes in. For example, consider a bag of marbles in which each marble is a different color. If we draw marbles one at a time from the bag without replacement, how many different ordered sequences (permutations) of the marbles are possible? How many different unordered sets (combinations)?

* Permutation($$AB \neq BA$$ , order matters) = $$nPr = \frac{n!}{(n-r)!}$$
* Combination ($$AB = BA$$, order does not matter) = $$nCr = \frac{n!}{r!(n-r)!}$$

## Joint & Conditional Probability

* **Joint Probability:** The probability of both $$A$$ and $$B$$ occurring together is $$P(A \cap B) = P(A \mid B)P(B)$$. When $$A$$ and $$B$$ are independent, this simplifies to $$P(A \cap B) = P(A)P(B)$$.
* **Conditional Probability:** The probability of $$B$$ given that $$A$$ has already occurred (assuming $$P(A) > 0$$) lets us update our odds with new information: $$P(B \mid A) = \frac{P(A \cap B)}{P(A)}$$.
* **Independence vs. Conditional Independence:**
  * $$A$$ and $$B$$ are **independent** if knowing $$A$$ tells you nothing about $$B$$: $$P(B \mid A) = P(B)$$ (equivalently, $$P(A \cap B) = P(A)P(B)$$).
  * $$A$$ and $$B$$ are **conditionally independent given $$C$$** if, once you already know $$C$$ happened, learning about $$B$$ adds zero extra information about $$A$$:

$$
P(A \cap B \mid C) = P(A \mid C)\,P(B \mid C)
$$

  *(Watch out for the classic trap: two events can be dependent overall yet conditionally independent given a common cause—for example, seeing people carry umbrellas and seeing wet sidewalks are correlated in general, but once you know it is pouring rain, one doesn't add much surprise about the other!)*

## Law of Total Probability

Suppose $$B_1, B_2, \dots, B_k$$ partition the sample space $$\Omega$$—meaning they are mutually exclusive (no overlap) and collectively exhaustive (cover every possibility, so $$\sum_{i=1}^k P(B_i) = 1$$). Then you can compute the overall probability of any event $$A$$ by breaking the world into those $$k$$ scenarios and taking a weighted average:

$$
P(A) = \sum_{i=1}^{k} P(A \mid B_i)\,P(B_i)
$$

Think of it as a probability tree: add up the probabilities along every branch that ends in $$A$$. In interviews, this almost always shows up either in multi-step decision trees or right inside the denominator of Bayes' theorem!

## Bayes' Theorem

Bayes' theorem, named after 18th-century British mathematician Thomas Bayes, is a mathematical formula for determining conditional probability. **Conditional probability is the likelihood of an outcome occurring, based on a previous outcome occurring.**

<figure><img src="../.gitbook/assets/Baye&#x27;s theorem" alt=""><figcaption><p>Baye's Theorem</p></figcaption></figure>

An easy way of remembering it is using the below example:

What is the probability of a fruit being banana given that it is long and yellow?

$$
P(Banana|Long,Yellow) = \frac{P(Long|Banana)*P(Yellow|Banana)*P(Banana)}{P(Long)*P(Yellow)}
$$

## MAP vs MLE

The Maximum Aposteriori Probability (MAP) Estimation of the random variable y, given we have observed IID $$(x_1, x_2, x_3, ... )$$ here we try to accommodate our prior knowledge when estimating. In Maximum Likelihood Estimation (MLE), we assume we don’t have any prior knowledge of the quantity being estimated.

<figure><img src="../.gitbook/assets/MAP vs MLE (1)" alt=""><figcaption><p>MAP vs MLE</p></figcaption></figure>

## Markov Chains

A **Markov chain** models a system hopping between a set of states over discrete time steps where the future depends **only on where you are right now**, not how you got there. Formally, given the current state $$X_t$$, future states are conditionally independent of all past states (the **Markov property**):

$$
P(X_{t+1} = j \mid X_t = i, X_{t-1} = i_{t-1}, \dots, X_0 = i_0) = P(X_{t+1} = j \mid X_t = i) = P_{ij}
$$

* **Transition Matrix ($$P$$):** An $$m \times m$$ matrix whose entry $$P_{ij}$$ is the one-step probability of moving from state $$i$$ to state $$j$$. Because the system has to go *somewhere* (even if it stays put), every row sums to $$1$$: $$\sum_{j} P_{ij} = 1$$.
* **Recurrent vs. Transient States:**
  * A **recurrent state** is one you are guaranteed to visit again eventually (return probability $$= 1$$). Once you enter a closed loop of recurrent states, you never escape it—like getting stuck in a customer support phone tree.
  * A **transient state** has a strictly positive probability that, once you leave it, you will *never* come back again (for instance, a brand-new user signing up on day 1 before moving to "active" or "churned").
* **Stationary Distribution ($$\pi$$):** A probability vector $$\pi = (\pi_1, \dots, \pi_m)$$ with $$\sum_i \pi_i = 1$$ that stays unchanged after a transition step:

$$
\pi = \pi P
$$

  For well-behaved (irreducible, aperiodic) chains, $$\pi_i$$ gives the **long-run fraction of time** the process spends in state $$i$$, no matter where it started. In interviews, Markov chains shine whenever you model user lifecycle transitions (new $$\to$$ active $$\to$$ churned) or solve coin/dice pattern races via first-step conditioning.

## Questions

<details>

<summary>[UBER] Dice in increasing order</summary>

We throw 3 dice one by one. What is the probability that we obtain 3 points in strictly increasing order?

**Answer**

Suppose we get $$4$$ in the first roll then,

Total Probability = $$P(4) * P(5) * P(6) = 1/6 * 1/6 * 1/6 = 1/216$$

Similarly for $$3$$, $$P(3) * P(4,5 | 4,6 | 5,6) = 1/6 * (1/36 + 1/36 + 1/36) = 3/216$$

Taking into consideration $$P(1)$$ and $$P(2)$$ we have the total as $$= 10/216 + 6/216 + 3/216 + 1/216 = 20/216$$

</details>

<details>

<summary>[LINKEDIN] Cards in increasing order</summary>

Imagine a deck of 500 cards numbered from 1 to 500. If all the cards are shuffled randomly and you are asked to pick three cards, one at a time, what's the probability of each subsequent card being larger than the previous drawn card?

**Answer**

It is actually easy to solve this if you think on it a little. Let's pick any $$3$$ cards, now if you rearrange it there will only be $$1$$ way in which each subsequent card is larger the previous card. So, a total of $$6$$ \*\*\*\* ways to arrange the cards out of which only $$1$$ is valid. So the result is $$\frac{1}{6}$$.

</details>

<details>

<summary>[STATE FARM] Cards without replacement</summary>

Pull 2 cards from a deck without replacement what is probability _that both are of different colors._

There can be many variants to this question.

**Answer**

[Source](https://www.quora.com/Two-cards-are-drawn-for-a-pack-of-52-cards-What-is-the-probability-that-both-the-cards-are-of-the-same-colour)

Here it is not specified which color the cards should be - they can be either red or black.

The probability that the first card drawn is either red or black is $$1$$ since these two are the only possible outcomes.

After the first draw, the total number of cards remaining in the pack is $$51$$, out of which $$25$$ cards are of the same colour as that of the card that is already drawn. Hence the probability of drawing a card of the same colour as the first one is $$\frac{25}{51}$$.

⇒ The probability of drawing two cards of the same colour is $$1*\frac{25}{51}=\frac{25}{51}$$.

_Another approach to this can be:_

Two cards of a particular color can be drawn in $$C(26,2)$$ ways.

⇒ Two cards of either red or black can be drawn in $$2×C(26,2)$$ ways.

The total number of ways of drawing any two cards from the pack is $$C(52,2)$$.

⇒ The probability of drawing two cards of the same colour is $$\frac{2×C(26,2)}{C(52,2)} = \frac{2×26!}{2!×24!}\frac{2!×50!}{52!}=\frac{25}{51}$$

</details>

<details>

<summary>[FACEBOOK] N Dice</summary>

Suppose you're playing a dice game. You have 2 dice.

* What's the probability of rolling at least one 3?
* What's the probability of rolling at least one 3 given N die?

**Answer**

P(at least 1 three) = P(exactly 1 three) + P(2 three) = 1/6 \* 5/6 + 5/6 \* 1/6 + 1/36 = 11/36

_Solution received from the community via_ [_mail_](mailto:thedatascienceinterviewbook@gmail.com)

To count the number of ways to throw at least $$1$$ three for $$N$$ dice, you need to sum overall $$k$$, $$1<k<=N$$, where $$k$$ is the number of threes you throw. For each $$k$$, there are $$C(N,k)$$ possible combinations of dice that are three. For each of these combinations, there are $$5$$ possible values for the other $$N-K$$ dice. So, the number of ways to throw $$k$$ threes with $$N$$ dice is $$5^{(N-k)}*C(N,k)$$.

The total sum over $$1<k<=N$$ is $$\sum_{k=1}^N 5^{(N-k)} \begin{pmatrix} n\ k\ \end{pmatrix} = 6^N-5^N$$. Since there are $$6^N$$ ways to throw the dice, the probability is $$(6^N - 5^N)/6^N = 1 - (5/6)^N$$.

There is a simpler way to solve this problem: calculate the number of ways to not throw any threes, then subtract this number from the total number of ways to throw the dice. For $$N=2$$, this is $$1 - (5/6)^2 = 1 - 25/36 = 11/36$$. For $$N$$, it is $$1 - (5/6)^N$$ You can see that this is equivalent to the probability calculated using the above sum: $$1 - (5/6)^N$$.

**`Tip:`**` `` ``Check the general case for N=2 and see if the numbers match `

</details>

<details>

<summary>[FACEBOOK] 3 Zebras</summary>

Three zebras are chilling in the desert. Suddenly a lion attacks.

Each zebra is sitting on a corner of an equally length triangle. Each zebra randomly picks a direction and only runs along the outline of the triangle to either edge of the triangle.

What is the probability that none of the zebras collide?

**Answer**

Each zebra has 2 options of travel: clockwise or anticlockwise. So a total of $$2*2*2 = 8$$ options.

Out of this only way in which they donot collide is if all of them travel clockwise or anticlockwise. So a total of $$2$$.

Therefore the probability of no collision $$= 2/8 = 25%\$$

**Follow-up ($$k$$ zebras or ants on a $$k$$-sided regular polygon):** Every creature independently chooses clockwise or counter-clockwise ($$2^k$$ equally likely total outcomes). Again, only the $$2$$ all-clockwise and all-counter-clockwise configurations avoid collisions, so the probability generalizes to:

$$
P(\text{no collision}) = \frac{2}{2^k} = \left(\frac{1}{2}\right)^{k-1}
$$

*(Sanity check: $$k = 2$$ gives $$\frac{1}{2}$$, and $$k = 3$$ gives $$\frac{1}{4} = 25\%$$.)*

</details>

<details>

<summary>[POSTMATES] Four Person Elevator</summary>

There are four people on the ground floor of a building that has five levels not including the ground floor. They all get into the same elevator.

If each person is equally likely to get on any floor and they leave independently of each other, what is the probability that no two passengers will get off at the same floor?

**Answer**

The number of ways to assigning five floors to four different people is to get the total sample space. In this case it would be $$5 * 5 * 5 * 5$$.

The number of ways to assign five floors to four people without repetition of floors is $$5 * 4 * 3 * 2$$ because for the first passenger you have five different options. The second person has four, and so on. Note that this number counts all possible orders between passengers as well.

The result is then $$\frac{5 * 4 * 3 * 2}{5 * 5 * 5 * 5} = 0.192$$

</details>

<details>

<summary>[AMAZON] Found Item</summary>

Amazon has a warehouse system where items on the website are located at different distribution centers across a city. Let's say in one example city, the probability that a specific item X at location A is 0.6, and at location B the probability is 0.8.

Given you're a customer in this example city and the items are only found on the website if they exist in the distribution centers, what is the probability that the item X would be found on Amazon's website?

**Answer**

Probability of the item being present= $$1-$$ p(item NOT in A AND NOT in B) $$= 1-(0.4*0.2)=0.92$$

</details>

<details>

<summary>[SPOTIFY] Max Dice Roll</summary>

A fair die is rolled $$n$$ times. What is the probability that the largest number rolled is $$r$$, for each $$r$$ in $$1..6$$?

**Answer** If $$r(1≤r≤6)$$ is the largest number you have allowed for your $$n$$ rolls, then you forbid any number larger than $$r$$. That is, you forbid $$6−r$$ values. The probability that your single roll does not show any of these $$6−r$$ values is $$\frac{6−r}{6}$$ and the probability that this happens each time during a series of $$n$$ rolls is the obviously $$(\frac{6−r}{6})^n$$

There is a subtle nuance to this problem, in the above solution we have assumed the $$max<=r$$ which is different from $$max=r$$ or in other words if $$r=3$$, the above solution gives results for $$r= 1,2,3$$. The solution of $$r=3$$ is a little more involved:

Let's take $$r=3$$, for $$n$$ die rolls we should have atleast one $$r$$. The Probability of that is:

$$P(r=3)$$ $$= P(\text{of getting all n values as 1,2,3} * P(\text{atleast one 3}))$$ $$= (\frac{3}{6})^n * (1-P(\text{no 3's occuring}))$$$$= (\frac{3}{6})^n * (1-(\frac{\text{only getting 1,2}}{\text{out of 1,2,3}})^n)$$$$= (\frac{3}{6})^n * (1-(\frac{2}{3})^n)$$$$= \text{generalizing } (\frac{r}{6})^n * (1-(\frac{r-1}{r})^n)$$$$= \frac{r^n - (r-1)^n}{6^n}$$

</details>

<details>

<summary>[FACEBOOK] Labeling Content</summary>

Facebook has a content team that labels pieces of content on the platform as spam or not spam. $$90%\$$ of them are diligent raters and will label $$20%\$$ of the content as spam and $$80%\$$ as non-spam. The remaining $$10%\$$ are non-diligent raters and will label $$0%\$$ of the content as spam and $$100%\$$ as non-spam. Assume the pieces of content are labeled independently from one another, for every rater. Given that a rater has labeled $$4$$ pieces of content as good, what is the probability that they are a diligent rater?

**Answer**

This can be solved using Baye's theorem:

* Not Spam = $$NS$$
* Spam = $$S$$
* Diligent =$$D$$
* NotDiligent =$$ND$$

$$P(D|NS, NS, NS, NS) = \frac{P(NS, NS, NS, NS|D)*P(D)}{P(NS, NS, NS, NS|D)*P(D)+P(NS, NS, NS, NS|ND)*P(ND)}$$ $$P(D|NS, NS, NS, NS) = \frac{0.8^4*0.9}{0.8^4*0.9+1^4*0.1}$$ = \~$$0.787$$

</details>

<details>

<summary>[FACEBOOK] Raining</summary>

You are about to get on a plane to Seattle. You want to know if you should bring an umbrella. You call $$3$$ random friends of yours who live there and ask each independently if it's raining. Each of your friends has a $$2/3$$ chance of telling you the truth and a $$1/3$$ chance of messing with you by lying. All $$3$$ friends tell you that "Yes" it is raining.

What is the probability that it's actually raining in Seattle?

**Answer**

Even though the problem is straightforward one can interpret the problem in many ways. Taking a Bayesian approach is probably appropriate in a real world sense, but if you are told by the interviewer you have no ability to determine the priors, you can't use Bayesian. [Check this thread](https://math.stackexchange.com/questions/1335235/facebook-question-data-science) for a detailed discussion on this problem.

For it to be not raining, all friends must be lying. Therefore, the solution must be the inverse of the probability that all three are "messing with you." $$(1/3)*(1/3)*(1/3)=1/27$$ (3.7% chance they are all lying).

Since there is only a $$3.7%\$$ chance all three friends are messing with you, there is a $$96.3%\$$ chance it is raining.

</details>

<details>

<summary>[MICROSOFT] First to Six</summary>

Amy and Brad take turns in rolling a fair six-sided die. Whoever rolls a $$6$$ first wins the game. Amy starts by rolling first.

What's the probability that Amy wins?

**Answer**

Amy can win on the first roll, third roll, fifth roll, and so on.

Probability of Amy winning in the first roll = P(six rolled by her) = $$1/6$$

Probability of Amy winning in the third roll = P(six NOT rolled by her in first try) \* P(six NOT rolled by Brad in first try) \* P(six rolled by her in 2nd try) = $$(5/6) * (5/6) * (1/6) = 1/6 * (5/6)^2$$

Similarly, the probability of Amy winning in the fifth roll = $$(1/6) * (5/6)^4$$

Similarly, the probability of Amy winning in the seventh roll = $$(1/6) * (5/6)^6$$

Hence, total probability of Amy winning = Sum of all such events = $$(1/6) + (1/6 * (5/6)^2) + (1/6 * (5/6)^4) + (1/6 * (5/6)^6) + ...$$

The sum of such an infinite Geometric Progression series is = $$\frac{a}{1-r} = (1/6) / (1 - 25/36) = (1/6) / (11/36) = 6/11$$

Hence, probability of Amy winning in any of her turns = $$6/11$$

</details>

<details>

<summary>[GOOGLE][FACEBOOK] Double Sided Coin</summary>

A jar has $$1000$$ coins, of which $$999$$ are fair and $$1$$ is double headed. Pick a coin at random, and toss it $$10$$ times. Given that you see $$10$$ heads, what is the probability that the next toss of that coin is also a head?

**Answer**

There are two ways of choosing the coin. One is to pick a fair coin and the other is to pick the one with two heads.

* Probability of selecting fair coin $$= 999/1000 = 0.999$$
* Probability of selecting unfair coin $$= 1/1000 = 0.001$$

Selecting $$10$$ heads in a row = Selecting fair coin \* Getting 10 heads + Selecting an unfair coin

* P (A) $$= 0.999 * (1/2)^5 = 0.999 * (1/1024) = 0.000976$$
* P (B) $$= 0.001 * 1 = 0.001$$
* P( A / A + B ) $$= 0.000976 / (0.000976 + 0.001) = 0.4939$$
* P( B / A + B ) $$= 0.001 / 0.001976 = 0.5061$$

Probability of selecting another head $$= P(A/A+B) * 0.5 + P(B/A+B) * 1 = 0.4939 * 0.5 + 0.5061 = 0.7531$$

</details>

<details>

<summary>[GOOGLE] Forming a triangle</summary>

A 10 feet pole is randomly cut into 3 pieces. What is the probability that exactly form a triangle?

**Answer**

[Source](https://www.quora.com/A-10-feet-pole-is-randomly-cut-into-3-pieces-What-is-the-probability-that-exactly-form-a-triangle)

Suppose the pole is $$AB$$ and there are two points $$P$$ and $$Q$$ such that $$AP = x$$ and $$PQ = y$$, so that $$QB = 10 – x – y$$ as we know that sum of two sides of a triangle is greater than the 3rd side. Hence

$$x + y > (10 – x – y)$$ or $$x + y > 5$$

$$y + (10 – x – y) > x$$ or $$x < 5$$

$$(10 – x – y) > y$$ or $$y < 5$$

Also, we know that all the parts of pole must be greater than $$0$$,

or $$x > 0, y > 0, 10 – x – y > 0 or x > 0, y > 0, x + y < 10$$

Plotting the lines $$x + y = 10 x + y = 5, x = 5, y = 5$$. Now favorable area is the area of the middle red shaded triangle.

Required probability $$= 1/4$$

<img src="../.gitbook/assets/image13.png" alt="" data-size="original">

</details>

<details>

<summary>[LYFT] Flips until two heads</summary>

What is the expected number of coin flips needed to get two consecutive heads?

**Answer**

[Source](http://www.codechef.com/wiki/tutorial-expectation):

Let's first assume $$x$$ is the expected number of coin flips required for getting two heads in a row. Now:

* If the first flip turns out to be tail you need $$x$$ more flips since the events are independent. Probability of the event $$1/2$$. Since $$1$$ flip was wasted total number of flips required $$(1+x)$$.
* If the first flip becomes head, but the second one is tail($$HT$$) - $$2$$ flips are wasted, here total number flips required would be $$(2+x)$$. Probability of $$HT$$ out of $$HH, HT, TH, TT$$ is $$(1/4)$$
* The best case, the first two flips turn out to be heads both($$HH$$). Probability, $$1/4$$ i.e. $$HH$$ out of $$HH, HT, TH, TT$$. No of flips required $$2$$.

So from the above scenarios, $$x = 1/2(1+x) + 1/4(2+x) + (1/4 )* 2$$ $$= 1/2 [ (1+x) + 1/2(2+x) + 1 ]$$ $$= 1/2 [ 1 + x + 1 + x/2 + 1 ]$$

$$x / 4 = 3/2$$ $$x = 6$$

So the expected number of flips would be $$6$$

</details>

<details>

<summary>[LYFT] Number of cards before an ace</summary>

How many cards would you expect to draw from a standard deck before seeing the first ace?

**Answer**

[Source](https://aksoy.io/math/probability/book/2020/03/10/problem-40-first-ace.html):

Let $$X$$ represent the number of cards that are turned up to produce the $$1^{st}$$ ace. For this problem, we cannot apply the Geometric Distribution because cards are sampled without replacement.

Instead, we begin by considering the probabilities of drawing the $$1^{st}$$ ace on the $$1^{st}$$ card, $$2^{nd}$$ card, and so on:

$$P(1^{st} card)= \frac{4}{52}$$

$$P(2^{nd} card)= \frac{48}{52}\frac{4}{51}$$

$$P(3^{rd} card)= \frac{48}{52}\frac{47}{51}\frac{4}{50}$$

$$P(n^{th} card)= 4* \frac{48!}{(49-x)!}\frac{(52-x)!}{(52)!}$$

With this we can calculate the average number of cards by applying the definition of expected value:

$$E[X]= \sum\limits_{x=1}^{52} 4x \frac{48!}{(49-x)!}\frac{(52-x)!}{(52)!} = \frac{53}{5} = 10.6$$

</details>

<details>

<summary>[FACEBOOK] Ad Raters</summary>

Let’s say we use people to rate ads.

There are two types of raters. Random and independent from our point of view:

80% of raters are careful and they rate an ad as good (60% chance) or bad (40% chance). 20% of raters are lazy and they rate every ad as good (100% chance).

* Suppose we have 100 raters each rating one ad independently. What’s the expected number of good ads?
* Now suppose we have 1 rater rating 100 ads. What’s the expected number of good ads?
* Suppose we have 1 ad, rated as bad. What’s the probability the rater was lazy?

**Answer**

* 100 raters are divided into 2 groups according to probabilities:

$$20$$ lazy raters: $$100%\$$ good ads -> $$20$$ good ads; $$80$$ careful raters: $$60%\$$ good ads -> $$80 * 0.6 = 48$$ good ads. Total $$68$$ good ads.

* There could be 2 cases:

Random rater is careful with probability of $$0.8: 0.8 * 0.6 = 0.48$$ - probability or rating good ad Random rater is lazy with probability of $$0.2: 0.2 * 1 = 0.2$$ - probability or rating good ad Total probability of rating ad as good is $$0.48+0.2 = 0.68$$. The expected amount of good rates $$100*0.68 = 68$$.

* It’s $$0$$ probability that the rater is lazy because lazy raters always rate ads as good.

</details>

<details>

<summary>[INTUIT] Chances of Winning</summary>

Let’s say you can play a coin flipping guessing game either once or a 2 out of 3 game. What is the best strategy for winning?

**Answer**

**Scenario 1: Single Coin Flip Game**

* In this game, you have a 50% chance of winning on each flip because there are two possible outcomes (heads or tails), and you need one specific outcome (either heads or tails) to win.

Probability of winning a single coin flip = 0.5 (50%)

**Scenario 2: 2 out of 3 Coin Flip Game**

* In this game, you need to win at least two out of three coin flips to win the game. To calculate this probability, we can use the binomial probability formula.

Probability of winning two out of three coin flips:

* Calculate the probability of winning exactly two out of three flips:
  * P(Win 2 out of 3) = C(3, 2) \* (0.5)^2 \* (0.5)^(3-2) = 3 \* 0.25 \* 0.5 = 0.375
* Calculate the probability of winning all three flips:
  * P(Win 3 out of 3) = (0.5)^3 = 0.125

Now, sum these probabilities to get the overall probability of winning the 2 out of 3 game:

Probability of winning the 2 out of 3 game = P(Win 2 out of 3) + P(Win 3 out of 3) = 0.375 + 0.125 = 0.5 (50%)

So, the probability of winning in either a single coin flip game or a 2 out of 3 coin flip game is 50% for both scenarios.

</details>

<details>

<summary>[SNAPCHAT] Mutual Best Friends</summary>

Two disjoint groups $$A$$ and $$B$$ each contain $$n$$ users. Every user in $$A$$ independently and uniformly selects one person in $$B$$ as their best friend, and every user in $$B$$ independently and uniformly selects one person in $$A$$ as their best friend. Two people form a mutual best friendship if they select each other. What is the probability that no mutual best friendships occur?

**Answer**

Label the users in $$A$$ as $$a_1, \dots, a_n$$ and let $$E_i$$ be the event that user $$a_i$$ has a mutual best friend in $$B$$.

**Why isn't the answer simply $$\left(1 - \frac{1}{n^2}\right)^{n^2}$$?**
While any specific pair $$(a_i, b_j)$$ is mutual with probability $$\frac{1}{n} \cdot \frac{1}{n} = \frac{1}{n^2}$$, the events for different pairs are **not independent** (for instance, if $$a_1$$ and $$b_1$$ are mutual best friends, $$a_1$$ cannot also be mutual with $$b_2$$).

**Small Example ($$n = 2$$) Before Generalizing**
With $$n = 2$$ users in $$A = \{a_1, a_2\}$$ and $$B = \{b_1, b_2\}$$, there are $$2^2 = 4$$ ways for $$A$$ to choose and $$2^2 = 4$$ ways for $$B$$ to choose ($$16$$ equally likely total outcomes):
* If both users in $$A$$ pick the same person in $$B$$ (say $$b_1$$), then whoever $$b_1$$ picks in $$A$$ forms a mutual best friendship—so $$0$$ valid outcomes here.
* If users in $$A$$ pick **distinct** people in $$B$$ ($$2$$ ways: $$a_1 \to b_1, a_2 \to b_2$$ or $$a_1 \to b_2, a_2 \to b_1$$), each chosen person in $$B$$ must pick the *other* user in $$A$$ ($$1$$ way per configuration: e.g., $$b_1 \to a_2$$ and $$b_2 \to a_1$$).

That yields only $$2$$ valid outcomes out of $$16$$, so $$P = \frac{2}{16} = \frac{1}{8}$$.

**Exact General Formula (Inclusion-Exclusion Principle)**

We want $$P\left(\bigcap_{i=1}^n E_i^c\right)$$, which we compute using the **Inclusion-Exclusion Principle**.

Consider any $$k$$ specific users in $$A$$, say $$a_{i_1}, \dots, a_{i_k}$$, and the event $$E_{i_1} \cap \dots \cap E_{i_k}$$ that all $$k$$ of them have mutual best friends:

1. Because every user in $$B$$ chooses only **one** best friend in $$A$$, two distinct users in $$A$$ cannot share the same mutual best friend in $$B$$. Therefore, $$a_{i_1}, \dots, a_{i_k}$$ must choose $$k$$ **distinct** people in $$B$$. The probability that they choose $$k$$ distinct people in $$B$$ out of $$n^k$$ equally likely assignments is:

$$
\frac{n(n-1)\cdots(n-k+1)}{n^k} = \frac{n!}{(n-k)!\,n^k}
$$

2. Given those $$k$$ distinct chosen partners in $$B$$, each of those $$k$$ partners must independently choose the corresponding user in $$A$$, which happens with probability $$\left(\frac{1}{n}\right)^k = \frac{1}{n^k}$$. The choices of all remaining users do not affect this event.

Multiplying both parts gives the joint probability for any fixed subset of size $$k$$:

$$
P(E_{i_1} \cap \dots \cap E_{i_k}) = \frac{n!}{(n-k)!\,n^{2k}}
$$

Since there are $$\binom{n}{k}$$ subsets of size $$k$$ in $$A$$, Inclusion-Exclusion yields:

$$
P(\text{no mutual best friends}) = \sum_{k=0}^{n} (-1)^k \binom{n}{k} \frac{n!}{(n-k)!\,n^{2k}} = \sum_{k=0}^{n} (-1)^k \frac{(n!)^2}{k!\,((n-k)!)^2\,n^{2k}}
$$

* **Sanity checks:** For $$n=1$$, $$1 - 1 = 0$$. For $$n=2$$, $$1 - 1 + \frac{1}{8} = \frac{1}{8}$$. For $$n=3$$, $$1 - 1 + \frac{2}{9} - \frac{2}{243} = \frac{52}{243} \approx 0.214$$.
* **Asymptotic limit ($$n \to \infty$$):** Each of the $$n^2$$ pairs $$(a_i, b_j)$$ becomes mutual with probability $$\frac{1}{n^2}$$, so the expected number of mutual pairs is $$n^2 \cdot \frac{1}{n^2} = 1$$. The $$k$$-th term approaches $$\frac{(-1)^k}{k!}$$, so the probability converges to $$e^{-1} \approx 0.3679$$.

</details>

<details>

<summary>[ROBINHOOD] One Extra Coin Toss</summary>

Player A tosses $$n+1$$ fair coins and Player B tosses $$n$$ fair coins. What is the probability that Player A ends up with strictly more heads than Player B?

**Answer**

The probability is $$\frac{1}{2}$$ for every $$n \ge 0$$. There are two clean ways to see this:

**Method 1: Conditioning on the first $$n$$ flips**

Split A's tosses into the first $$n$$ coins (let $$A_n$$ be the number of heads) and the final coin $$X \in \{0, 1\}$$. Let $$B_n$$ be B's number of heads. By symmetry between A's first $$n$$ coins and B's $$n$$ coins:

$$
p = P(A_n > B_n) = P(A_n < B_n), \quad q = P(A_n = B_n), \quad \text{with } 2p + q = 1
$$

Now examine the three cases after A flips the $$(n+1)$$-th coin $$X$$:

* If $$A_n > B_n$$ (probability $$p$$): $$A_n + X > B_n$$ always holds (probability $$1$$).
* If $$A_n = B_n$$ (probability $$q$$): $$A_n + X > B_n$$ holds if and only if $$X = 1$$ (probability $$\frac{1}{2}$$).
* If $$A_n < B_n$$ (probability $$p$$): since $$A_n \le B_n - 1$$ and $$X \le 1$$, we have $$A_n + X \le B_n$$ (probability $$0$$).

Summing over all cases:

$$
P(A_{n+1} > B_n) = p(1) + q\left(\frac{1}{2}\right) + p(0) = \frac{2p + q}{2} = \frac{1}{2}
$$

**Method 2: Heads–Tails complement symmetry**

Let $$H_A, T_A$$ and $$H_B, T_B$$ denote the numbers of heads and tails for A and B. Since $$H_A + T_A = n + 1$$ and $$H_B + T_B = n$$:

$$
H_A \le H_B \iff (n + 1 - T_A) \le (n - T_B) \iff T_A \ge T_B + 1 \iff T_A > T_B
$$

Thus, the events $$\{H_A > H_B\}$$ and $$\{T_A > T_B\}$$ are exact complements, and because the coins are fair, they have equal probability. Therefore, $$P(H_A > H_B) = \frac{1}{2}$$.

</details>

<details>

<summary>[FACEBOOK] Flipping Game (HH vs TH)</summary>

You and a friend repeatedly toss a fair coin until either the consecutive pattern **HH** or **TH** appears. If **HH** appears first, you win; if **TH** appears first, your friend wins. What is the probability that you win?

**Answer**

Your probability of winning is $$\frac{1}{4}$$.

Think about the possible paths from the very first toss:

```text
Flip 1:
 ├── T ──► Game continues until the first H appears ──► creates "TH" ──► Friend wins (P = 0 for you)
 └── H (1/2)
      ├── H (1/2) ──► "HH" formed immediately ──► You win! (1/2 × 1/2 = 1/4)
      └── T (1/2) ──► "HT" on board; next H ever seen creates "TH" ──► Friend wins
```

* **Case 1 (Flip 1 is T):** **HH** has not occurred yet, and the sequence remains all **T**'s until the very first **H** appears—at which point **TH** is immediately formed and your friend wins.
* **Case 2 (Flip 1 is H, flip 2 is T):** You now have **HT**, which behaves identically to Case 1: there is a **T** right at the end with no **HH** yet, so the next **H** creates **TH** and your friend wins.
* **Case 3 (Flips 1 and 2 are both H):** You win immediately on toss 2.

Therefore, you win **if and only if** the first two tosses are **HH**, which occurs with probability:

$$
P(\text{you win}) = \frac{1}{2} \times \frac{1}{2} = \frac{1}{4}
$$

</details>

<details>

<summary>[LYFT] First to Roll Side k</summary>

Players A and B pick a target face $$k \in \{1, 2, 3, 4, 5, 6\}$$ and alternate rolling a fair six-sided die, with A rolling first. Whoever rolls $$k$$ first wins a prize of 100 dollars. How much is A willing to pay to go first?

**Answer**

First compute A's probability of winning when rolling first, denoted $$p$$:

* On the first roll, A rolls $$k$$ and wins immediately with probability $$\frac{1}{6}$$.
* With probability $$\frac{5}{6}$$, A misses and B gets a turn. If B also misses (probability $$\frac{5}{6}$$), the game returns to its starting state with A about to roll, so A's conditional win probability from that point is again $$p$$.

This gives the recurrence:

$$
p = \frac{1}{6} + \left(\frac{5}{6}\right)^2 p = \frac{1}{6} + \frac{25}{36}p
$$

Solving for $$p$$:

$$
\frac{11}{36}p = \frac{1}{6} \implies p = \frac{6}{11}
$$

Because the game always ends with a winner, A's win probability if B rolls first (i.e., A goes second) is $$1 - p = \frac{5}{11}$$.

Now compute the expected payouts for the 100-dollar prize:

* **Going first:** $$E[\text{first}] = 100 \times \frac{6}{11} = \frac{600}{11} \approx 54.55\text{ dollars}$$
* **Going second:** $$E[\text{second}] = 100 \times \frac{5}{11} = \frac{500}{11} \approx 45.45\text{ dollars}$$

Depending on how the question is framed:

* **Paying for the first-mover advantage** (switching from going second to going first): A would pay up to the difference in expected value, $$\frac{600}{11} - \frac{500}{11} = \frac{100}{11} \approx 9.09\text{ dollars}$$.
* **Paying to enter the game as the first player** (instead of not playing): A would pay up to $$E[\text{first}] = \frac{600}{11} \approx 54.55\text{ dollars}$$.

</details>

<details>

<summary>[AIRBNB] Fair Odds from Unfair Coin</summary>

You are given a coin with an unknown bias $$p \in (0, 1)$$ toward heads ($$p \neq \frac{1}{2}$$). How can you use this coin to produce an exact 50/50 outcome?

**Answer**

You can use **von Neumann's trick** by flipping the coin in independent pairs:

1. Toss the coin twice. The four possible outcomes have probabilities:
   * $$P(HH) = p^2$$
   * $$P(TT) = (1-p)^2$$
   * $$P(HT) = p(1-p)$$
   * $$P(TH) = (1-p)p$$
2. Notice that **HT** and **TH** have the exact same probability regardless of the unknown bias $$p$$.
3. Map the outcomes as follows:
   * If you observe **HT**, output **Heads** (or event 1).
   * If you observe **TH**, output **Tails** (or event 2).
   * If you observe **HH** or **TT**, discard both flips and repeat from step 1.

Conditioned on terminating (seeing either **HT** or **TH**), the probability of outputting Heads is:

$$
P(HT \mid HT \text{ or } TH) = \frac{p(1-p)}{p(1-p) + (1-p)p} = \frac{1}{2}
$$

Each pair succeeds with probability $$2p(1-p)$$, so the expected number of pairs needed is $$\frac{1}{2p(1-p)}$$ (or $$\frac{1}{p(1-p)}$$ individual flips).

</details>

<details>

<summary>[FACEBOOK] Picking Between Two Dice Games</summary>

Compare two games played with fair six-sided dice:

* **Game 1:** Roll two dice simultaneously and receive a payout in dollars equal to the product of the two rolls.
* **Game 2:** Roll one die and receive a payout in dollars equal to the square of the roll.

Which game has the larger expected payout, and why?

**Answer**

**Game 2** has the higher expected payout.

Let $$X$$ and $$Y$$ be independent uniform outcomes on $$\{1, 2, 3, 4, 5, 6\}$$, with $$E[X] = E[Y] = \frac{1+2+3+4+5+6}{6} = 3.5$$.

* **Game 1 (Product of two independent rolls):** Because $$X$$ and $$Y$$ are independent, expectation factors over the product:

$$
E[XY] = E[X]E[Y] = 3.5 \times 3.5 = 12.25
$$

* **Game 2 (Square of one roll):**

$$
E[X^2] = \frac{1^2 + 2^2 + 3^2 + 4^2 + 5^2 + 6^2}{6} = \frac{91}{6} \approx 15.17
$$

**Why Game 2 is strictly better:**

Using the variance identity $$\text{Var}(X) = E[X^2] - (E[X])^2$$, we have:

$$
E[X^2] = (E[X])^2 + \text{Var}(X) = E[XY] + \text{Var}(X)
$$

Because a die roll is not constant, $$\text{Var}(X) = \frac{35}{12} \approx 2.92 > 0$$, so $$E[X^2]$$ always exceeds $$(E[X])^2$$ (which also follows from Jensen's inequality for the strictly convex function $$f(x) = x^2$$). Thus Game 2 pays about $$2.92$$ dollars more in expectation ($$15.17 > 12.25$$).

</details>

<details>

<summary>[GOOGLE] Minimum of Two Uniform Random Variables</summary>

Let $$X \sim \text{Uniform}(0, 1)$$ and $$Y \sim \text{Uniform}(0, 1)$$ be independent random variables. What is $$E[\min(X, Y)]$$?

**Answer**

Let $$M = \min(X, Y)$$. For any $$m \in [0, 1]$$, the minimum exceeds $$m$$ if and only if **both** $$X$$ and $$Y$$ exceed $$m$$. By independence:

$$
P(M > m) = P(X > m)\,P(Y > m) = (1 - m)(1 - m) = (1 - m)^2
$$

Hence the CDF of $$M$$ is $$F_M(m) = 1 - (1 - m)^2$$ and the PDF is $$f_M(m) = 2(1 - m)$$ for $$m \in [0, 1]$$.

Using the tail-integral identity for non-negative random variables (or integrating $$m f_M(m)$$):

$$
E[M] = \int_0^1 P(M > m)\,dm = \int_0^1 (1 - m)^2\,dm = \left[-\frac{(1 - m)^3}{3}\right]_0^1 = \frac{1}{3}
$$

**Intuition:** Two independent points sampled uniformly on $$[0, 1]$$ divide the unit interval into three segments whose expected lengths are equal by symmetry, so the expected position of the smaller point is $$\frac{1}{3}$$ (and the larger point is $$\frac{2}{3}$$).

</details>

<details>

<summary>[GOOGLE] Best-of-7 Series Reaching Game 7</summary>

Two evenly matched teams play a best-of-7 championship series (first team to win $$4$$ games takes the trophy), where each game independently has a $$50\%$$ win probability for either side and ties are impossible. What is the probability that the series goes all the way to a Game 7?

**Answer**

A best-of-7 series reaches Game 7 **if and only if** neither team has clinched $$4$$ wins after the first $$6$$ games—which means the score after $$6$$ games must be tied at $$3\text{–}3$$!

*(Common trap: you don't need to calculate the outcome of Game 7 itself, because once the series is tied $$3\text{–}3$$, Game 7 is guaranteed to be played!)*

**Step-by-step calculation:**

1. Treat the first $$6$$ games as $$6$$ independent fair coin flips (each team wins with probability $$\frac{1}{2}$$).
2. Count the number of ways Team A wins exactly $$3$$ of the first $$6$$ games:

$$
\binom{6}{3} = \frac{6!}{3!\,3!} = \frac{720}{36} = 20
$$

3. Since there are $$2^6 = 64$$ equally likely win/loss sequences over $$6$$ games, the probability of a $$3\text{–}3$$ split is:

$$
P(\text{Game 7 is played}) = \binom{6}{3}\left(\frac{1}{2}\right)^3\left(\frac{1}{2}\right)^3 = \frac{20}{64} = \frac{5}{16} = 31.25\%
$$

**Sanity check (Best-of-3):** For a best-of-3 series (first to $$2$$ wins), reaching Game 3 requires a $$1\text{–}1$$ tie after $$2$$ games: $$\binom{2}{1}\left(\frac{1}{2}\right)^2 = \frac{2}{4} = 50\%$$. Sure enough, the only ways to dodge Game 3 are `WW` or `LL` ($$\frac{1}{4} + \frac{1}{4} = 50\%$$)!

</details>

<details>

<summary>[JP MORGAN] Two Consecutive Sixes in Three Rolls</summary>

You roll a fair six-sided die three times in a row. What is the probability that you observe two $$6$$s back-to-back?

**Answer**

There are $$6^3 = 216$$ equally likely ordered triples $$(d_1, d_2, d_3)$$. Let's count every sequence that contains at least one adjacent pair of $$6$$s, being careful **not to double-count** `(6, 6, 6)`!

**Partition into three disjoint cases:**

1. **`6, 6, not-6` (rolls 1 and 2 are $$6$$, roll 3 is $$1\text{–}5$$):** $$1 \times 1 \times 5 = 5$$ outcomes, probability $$\frac{5}{216}$$.
2. **`not-6, 6, 6` (roll 1 is $$1\text{–}5$$, rolls 2 and 3 are $$6$$):** $$5 \times 1 \times 1 = 5$$ outcomes, probability $$\frac{5}{216}$$.
3. **`6, 6, 6` (all three rolls are $$6$$):** $$1 \times 1 \times 1 = 1$$ outcome, probability $$\frac{1}{216}$$.

Adding the disjoint cases gives:

$$
P(\text{two consecutive 6s}) = \frac{5 + 5 + 1}{216} = \frac{11}{216} \approx 5.09\%
$$

*(Common trap: simply adding $$P(\text{rolls 1,2 are 6}) + P(\text{rolls 2,3 are 6}) = \frac{6}{216} + \frac{6}{216} = \frac{12}{216}$$ overcounts `(6, 6, 6)` twice! By inclusion-exclusion, you must subtract $$\frac{1}{216}$$, landing cleanly on $$\frac{11}{216}$$.)*

</details>

<details>

<summary>[ZENEFITS] One Card Double the Other</summary>

A deck contains $$100$$ cards numbered $$1$$ through $$100$$. If you draw two cards uniformly at random without replacement, what is the probability that one card's number is exactly twice the other's?

**Answer**

First, count the total number of unordered pairs of cards we can draw from $$100$$:

$$
\binom{100}{2} = \frac{100 \times 99}{2} = 4950
$$

Now count the valid unordered pairs $$\{x, 2x\}$$. Since both numbers must lie between $$1$$ and $$100$$, the smaller number $$x$$ can be anything from $$1$$ up to $$50$$:

$$
\{1, 2\},\ \{2, 4\},\ \{3, 6\},\ \dots,\ \{50, 100\}
$$

That gives exactly $$50$$ winning pairs! Dividing favorable pairs by total pairs:

$$
P(\text{one is double the other}) = \frac{50}{4950} = \frac{1}{99} \approx 1.01\%
$$

**Sanity check (small $$n = 4$$):** Cards $$\{1, 2, 3, 4\}$$ have $$\binom{4}{2} = 6$$ pairs, and the valid double pairs are $$\{1, 2\}$$ and $$\{2, 4\}$$ ($$2$$ pairs), giving $$\frac{2}{6} = \frac{1}{3}$$. More generally, for an even deck size $$2m$$, there are $$m$$ valid pairs out of $$\binom{2m}{2} = m(2m - 1)$$, which always simplifies to $$\frac{1}{2m - 1}$$—and for $$2m = 100$$, $$\frac{1}{99}$$!

</details>

<details>

<summary>[JP MORGAN] 3D Grid Paths</summary>

Starting at the origin $$(0, 0, 0)$$ in 3D space, how many distinct shortest paths reach $$(3, 3, 3)$$ if each step moves exactly $$+1$$ unit right ($$R$$), up ($$U$$), or forward ($$F$$)?

**Answer**

No matter which route you take from $$(0, 0, 0)$$ to $$(3, 3, 3)$$, you **must** make:

* $$3$$ steps right ($$R$$),
* $$3$$ steps up ($$U$$), and
* $$3$$ steps forward ($$F$$),

for a grand total of $$3 + 3 + 3 = 9$$ moves! Every valid path is simply a unique ordering of the $$9$$ letters `{R, R, R, U, U, U, F, F, F}`.

Using the multinomial coefficient (dividing $$9!$$ by $$3!$$ for each group of indistinguishable moves):

$$
\text{Number of paths} = \frac{9!}{3!\,3!\,3!} = \frac{362{,}880}{6 \times 6 \times 6} = \frac{362{,}880}{216} = 1680
$$

**Sanity check ($$(1, 1, 1)$$):** You need one $$R$$, one $$U$$, and one $$F$$, giving $$\frac{3!}{1!\,1!\,1!} = 6$$ routes—just list them (`RUF`, `RFU`, `URF`, `UFR`, `FRU`, `FUR`) to confirm!

</details>

<details>

<summary>[AMAZON] Rare Disease Test (Bayes' Rule)</summary>

A rare condition affects $$1$$ in $$1{,}000$$ people. A diagnostic test correctly flags someone who has the disease $$98\%$$ of the time (sensitivity), while producing a false positive $$1\%$$ of the time for healthy people. If a randomly chosen person tests positive, what are the odds (and probability) that they actually have the disease?

**Answer**

Even a "98% accurate" test can fool your intuition when the base rate is tiny! Let $$D$$ be the event that the person has the disease and $$T^+$$ be a positive test result:

* Prior: $$P(D) = 0.001$$, so $$P(D^c) = 0.999$$
* True positive rate: $$P(T^+ \mid D) = 0.98$$
* False positive rate: $$P(T^+ \mid D^c) = 0.01$$

**Step 1: Compute total probability of testing positive (Law of Total Probability)**

$$
P(T^+) = P(T^+ \mid D)P(D) + P(T^+ \mid D^c)P(D^c) = (0.98)(0.001) + (0.01)(0.999) = 0.00098 + 0.00999 = 0.01097
$$

**Step 2: Apply Bayes' Theorem**

$$
P(D \mid T^+) = \frac{P(T^+ \mid D)P(D)}{P(T^+)} = \frac{0.00098}{0.01097} = \frac{98}{1097} \approx 8.93\%
$$

And in **odds** form (sick : healthy given a positive test):

$$
\text{Posterior odds} = 98 : 999 \approx 1 : 10.19
$$

**Intuition check (Imagine 100,000 people):** Out of $$100{,}000$$ folks, $$100$$ actually have the disease and $$98$$ test positive. Meanwhile, $$99{,}900$$ are healthy, and $$1\%$$ of them—about $$999$$ people!—also test positive. So among the $$98 + 999 = 1{,}097$$ positive tests, only $$98$$ truly have the disease ($$\approx 8.93\%$$).

</details>

<details>

<summary>[FACEBOOK] Fair vs. Double-Tailed Coin</summary>

A bag holds two coins: one is fair (heads and tails), and the other is double-tailed (tails on both sides). You pull one coin out at random, flip it $$5$$ times, and get tails on every single flip. What is the probability that you grabbed the double-tailed coin?

**Answer**

Let $$U$$ be picking the unfair (double-tailed) coin, $$F$$ be picking the fair coin, and $$5T$$ be observing $$5$$ tails in a row:

* Prior probabilities: $$P(U) = P(F) = \frac{1}{2}$$
* Likelihoods: $$P(5T \mid U) = 1$$ (a double-tailed coin *never* disappoints at flipping tails) and $$P(5T \mid F) = \left(\frac{1}{2}\right)^5 = \frac{1}{32}$$

By Bayes' theorem:

$$
P(U \mid 5T) = \frac{P(5T \mid U)P(U)}{P(5T \mid U)P(U) + P(5T \mid F)P(F)} = \frac{1 \cdot \frac{1}{2}}{1 \cdot \frac{1}{2} + \frac{1}{32} \cdot \frac{1}{2}} = \frac{1}{1 + \frac{1}{32}} = \frac{32}{33} \approx 96.97\%
$$

**Sanity check ($$1$$ flip instead of $$5$$):** After just $$1$$ tail, $$P(U \mid 1T) = \frac{1}{1 + \frac{1}{2}} = \frac{2}{3}$$ (since the unfair coin has two tail faces and the fair coin has one tail face—$$2$$ out of $$3$$ equally likely tail faces belong to the unfair coin!).

</details>

<details>

<summary>[GOLDMAN SACHS] Alternating Biased Coin Toss</summary>

Players A and B take turns flipping a biased coin that lands on heads with probability $$p \in (0, 1]$$. Player A flips first, and the first player to flip heads wins immediately. What is the probability that Player A wins?

**Answer**

Let $$w = P(\text{A wins})$$. Instead of summing an infinite series (though you certainly can!), use **first-step conditioning** over one full round of up to two flips:

1. **A flips Heads on turn 1** (probability $$p$$): A wins right away (probability $$1$$).
2. **A flips Tails ($$1-p$$), then B flips Heads ($$p$$):** B wins immediately, so A gets $$0$$.
3. **A flips Tails ($$1-p$$), and B also flips Tails ($$1-p$$):** Both players missed, so we are right back at square one with A about to flip! From here, A wins with probability $$w$$.

Putting all three outcomes together:

$$
w = p(1) + (1 - p)p(0) + (1 - p)^2 w = p + (1 - 2p + p^2)w
$$

Move the $$w$$ terms to the left side and solve:

$$
w\left[1 - (1 - 2p + p^2)\right] = p \implies w(2p - p^2) = p \implies w = \frac{p}{p(2 - p)} = \frac{1}{2 - p}
$$

**Sanity checks:**

* **Fair coin ($$p = \frac{1}{2}$$):** $$w = \frac{1}{2 - 0.5} = \frac{2}{3}$$.
* **Rolling a 6 on a fair die ($$p = \frac{1}{6}$$):** $$w = \frac{1}{2 - \frac{1}{6}} = \frac{6}{11}$$—matching `[MICROSOFT] First to Six`!
* **Almost impossible coin ($$p \to 0^+$$):** $$w \to \frac{1}{2}$$ (first-mover advantage vanishes when neither player expects to win anytime soon).

</details>

<details>

<summary>[MICROSOFT] Raining in Seattle (Bayesian Prior)</summary>

You call three friends living in Seattle to ask if it is currently raining, and all three answer "Yes." Each friend independently lies with probability $$\frac{1}{3}$$ and tells the truth with probability $$\frac{2}{3}$$. Unlike a prior-free version of this riddle, suppose you also know that it rains in Seattle on $$25\%$$ of days. Given their unanimous "Yes," what is the probability that it is actually raining?

**Answer**

Notice how adding a realistic base rate changes everything compared to `[FACEBOOK] Raining`! Let $$R$$ mean it is raining, $$R^c$$ mean it is dry, and $$YYY$$ mean all three friends say "Yes":

* Prior: $$P(R) = \frac{1}{4}$$, $$P(R^c) = \frac{3}{4}$$
* If it *is* raining, all three tell the truth: $$P(YYY \mid R) = \left(\frac{2}{3}\right)^3 = \frac{8}{27}$$
* If it is *not* raining, all three are fibbing: $$P(YYY \mid R^c) = \left(\frac{1}{3}\right)^3 = \frac{1}{27}$$

Apply Bayes' theorem:

$$
P(R \mid YYY) = \frac{P(YYY \mid R)P(R)}{P(YYY \mid R)P(R) + P(YYY \mid R^c)P(R^c)} = \frac{\frac{8}{27} \cdot \frac{1}{4}}{\frac{8}{27} \cdot \frac{1}{4} + \frac{1}{27} \cdot \frac{3}{4}} = \frac{8}{8 + 3} = \frac{8}{11} \approx 72.73\%
$$

**Why it differs from `96.3%`:** Without a prior (or assuming a 50/50 prior), the probability would be $$\frac{8}{8 + 1} = \frac{8}{9} \approx 88.9\%$$ (or $$1 - \frac{1}{27} = 96.3\%$$ if you only compute $$1 - P(\text{all lie})$$). Once Seattle's $$25\%$$ rain base rate enters the denominator, the false-alarm branch gets $$3\times$$ the prior weight, pulling your belief down to $$\frac{8}{11}$$.

</details>

<details>

<summary>[BLOOMBERG] Intersecting Chords on a Circle</summary>

Draw a circle and pick two chords uniformly at random by selecting four distinct random points along its circumference and pairing them up into two chords. What is the probability that the two chords intersect inside the circle?

**Answer**

*(Quick note: just like Bertrand's paradox, "random chord" can mean different sampling procedures; in interview problems, the standard model is choosing $$4$$ independent uniform endpoints on the circle, where by symmetry only their cyclic ordering matters!)*

Label the $$4$$ points around the circle in clockwise order as $$1, 2, 3, 4$$. Now count every way to pair those $$4$$ points into two chords:

1. **Pairing `(1-2, 3-4)`:** Chords sit on opposite sides—**do not intersect**.
2. **Pairing `(1-4, 2-3)`:** Chords sit side by side—**do not intersect**.
3. **Pairing `(1-3, 2-4)`:** Endpoints alternate around the rim (`1, 2, 3, 4`), forcing the chords to cross—**intersect!**

*(Equivalently, out of $$\frac{1}{2}\binom{4}{2} = 3$$ ways to split $$4$$ points into two unordered pairs, point `1` can pair with `2`, `3`, or `4`, and only pairing with the opposite vertex `3` makes the chords cross.)*

Because all $$3$$ pairings are equally likely by symmetry:

$$
P(\text{chords intersect}) = \frac{1}{3} \approx 33.33\%
$$

</details>

<details>

<summary>[JP MORGAN] Two-Roll Dice Stopping Game</summary>

You play a game with a fair six-sided die. You roll once and see the result: you may either stop right there and pocket that dollar amount, or forfeit the first roll and roll a second (final) time, keeping whatever dollar amount shows on the second roll. Assuming you play optimally, what is a fair price to pay to play this game?

**Answer**

The fair price equals your **expected payout under optimal play**. Work backward from the second roll!

1. **If you decide to roll a second time:** Your expected payout is simply the average of a single fair die roll:

$$
E[\text{Roll 2}] = \frac{1 + 2 + 3 + 4 + 5 + 6}{6} = 3.5\text{ dollars}
$$

2. **Decision rule after Roll 1:** Compare what you see on Roll 1 against the $$3.5$$-dollar value of re-rolling:
   * If Roll 1 is **$$1, 2, \text{ or } 3$$** (probability $$\frac{3}{6} = \frac{1}{2}$$): re-roll! Expected payout is $$3.5$$ dollars.
   * If Roll 1 is **$$4, 5, \text{ or } 6$$** (probability $$\frac{3}{6} = \frac{1}{2}$$): stop and take the money! Conditional expected payout is $$\frac{4 + 5 + 6}{3} = 5$$ dollars.

3. **Combine using the Law of Total Expectation:**

$$
E[\text{Payout}] = \frac{1}{2}(3.5) + \frac{1}{2}(5) = 1.75 + 2.5 = 4.25\text{ dollars}
$$

So you should be willing to pay up to **4.25 dollars** to play (and if you have $$3$$ rolls instead of $$2$$, you'd simply compare Roll 1 against $$4.25$$—only keeping $$5$$ or $$6$$!).

</details>

<details>

<summary>[D.E. SHAW] Two Children (One Is a Boy)</summary>

A family has two children (each equally likely to be a boy or a girl, independently). You learn that at least one of their children is a boy. What is the probability that the other child is also a boy?

**Answer**

First list the $$4$$ equally likely birth-order outcomes `(older, younger)`:

$$
\Omega = \{BB,\ BG,\ GB,\ GG\}
$$

Knowing that **at least one child is a boy** eliminates `GG`, shrinking the valid sample space to $$3$$ equally likely cases:

$$
\{BB,\ BG,\ GB\}
$$

Out of those $$3$$ surviving possibilities, only $$1$$ (`BB`) has the other child also being a boy. Therefore:

$$
P(\text{both boys} \mid \text{at least one boy}) = \frac{1}{3}
$$

**Watch out for the classic wording trap!** If instead the interviewer said *"The **older** child is a boy"* (or you randomly bump into one child and see he's a boy), the remaining sample space would be `{BB, BG}`, and the answer would jump to $$\frac{1}{2}$$. Conditioning on *"at least one"* removes `GG` while keeping both `BG` and `GB`, which is why the answer is $$\frac{1}{3}$$!

</details>

<details>

<summary>[JP MORGAN] Letter in the Eighth Drawer</summary>

A desk has $$8$$ drawers. There is a $$50\%$$ chance someone hid a letter inside one uniformly chosen drawer, and a $$50\%$$ chance no letter was placed in the desk at all. You open the first $$7$$ drawers and find every single one of them empty. What is the probability that the $$8$$th drawer contains the letter?

**Answer**

Intuition might whisper $$\frac{1}{2}$$ ("either it's in drawer 8 or there's no letter!"), but opening $$7$$ empty drawers is huge evidence against a letter being there at all! Let $$A$$ be the event that drawer $$8$$ holds the letter, and $$E_7$$ be the event that drawers $$1$$ through $$7$$ are all empty:

* **Prior:** $$P(\text{letter exists}) = \frac{1}{2}$$, $$P(\text{no letter}) = \frac{1}{2}$$.
* **Joint probability $$P(A \cap E_7)$$:** A letter exists ($$\frac{1}{2}$$) *and* lands in drawer $$8$$ ($$\frac{1}{8}$$), which automatically leaves drawers $$1\text{–}7$$ empty:

$$
P(A \cap E_7) = \frac{1}{2} \times \frac{1}{8} = \frac{1}{16}
$$

* **Total probability $$P(E_7)$$:** Either there is a letter in drawer $$8$$ ($$\frac{1}{16}$$) OR there is no letter in the desk at all ($$\frac{1}{2}$$):

$$
P(E_7) = \frac{1}{16} + \frac{1}{2} = \frac{9}{16}
$$

Dividing the two gives the conditional probability:

$$
P(A \mid E_7) = \frac{P(A \cap E_7)}{P(E_7)} = \frac{1/16}{9/16} = \frac{1}{9} \approx 11.11\%
$$

**Sanity check ($$2$$ drawers instead of $$8$$):** Before opening drawer 1, `letter in 2` has chance $$\frac{1}{4}$$ and `no letter` has chance $$\frac{1}{2}$$. Finding drawer 1 empty leaves those two possibilities with weights $$\frac{1}{4}$$ vs. $$\frac{1}{2}$$, so drawer 2 holds the letter with probability $$\frac{1/4}{1/4 + 1/2} = \frac{1}{3}$$—matching $$\frac{1}{n + 1}$$ for $$n = 2$$!

</details>

<details>

<summary>[OPTIVER][CITADEL] Tennis Match at Deuce (Win-by-Two Series)</summary>

Two players play independent rounds until one player leads by $$2$$ points (just like deuce in tennis). Player A wins each point with probability $$p$$, and Player B wins each point with probability $$q = 1 - p$$.

1. *(General — Citadel)* What is the probability that Player B wins the series?
2. *(Numerical — Optiver)* If Player A has a $$60\%$$ chance of winning each point ($$p = 0.6$$), what is the probability that Player A wins from deuce?

**Answer**

The magic trick here is to look **two points ahead** from a tied (`0-0` relative) state! After two points, the match either ends or returns right back to deuce (`1-1` relative):

* **A wins both points** (probability $$p^2$$): A wins immediately.
* **B wins both points** (probability $$q^2$$): B wins immediately.
* **Split `AB` or `BA`** (probability $$2pq$$): Back to deuce!

**1. Probability Player B wins ($$P_B$$):**

$$
P_B = q^2 \cdot 1 + 2pq \cdot P_B + p^2 \cdot 0 \implies P_B(1 - 2pq) = q^2 \implies P_B = \frac{q^2}{1 - 2pq}
$$

Using $$1 = (p + q)^2 = p^2 + 2pq + q^2$$, we can rewrite $$1 - 2pq = p^2 + q^2$$, giving the super clean formula:

$$
P_B = \frac{(1 - p)^2}{p^2 + (1 - p)^2}, \qquad P_A = \frac{p^2}{p^2 + (1 - p)^2}
$$

**2. Plugging in $$p = 0.6, q = 0.4$$ (Optiver case):**

$$
P_A = \frac{0.6^2}{0.6^2 + 0.4^2} = \frac{0.36}{0.36 + 0.16} = \frac{36}{52} = \frac{9}{13} \approx 69.23\%
$$

*(Sanity check: when $$p = 0.5$$, $$P_A = \frac{0.25}{0.5} = 50\%$$. When $$p = 0.6$$, needing a 2-point lead magnifies A's single-point edge from $$60\%$$ up to $$69.23\%$$!)*

</details>

<details>

<summary>[FACEBOOK] Distinct Color and Number Cards</summary>

A custom deck has $$50$$ cards: $$5$$ different colors, with cards numbered $$1$$ through $$10$$ in each color. You draw two cards at random without replacement. What is the probability that they share **neither** the same color **nor** the same number?

**Answer**

After you draw the first card (say, Red 7), there are $$49$$ cards left in the deck. Let's count how many of those $$49$$ remaining cards would *spoil* the condition:

* **Same color (Red, other numbers):** $$9$$ cards (`Red 1–6, 8–10`).
* **Same number (7 in the other 4 colors):** $$4$$ cards (`Blue 7, Green 7, ...`).
* **Overlap?** Zero! No other card can be *both* Red and 7, since every card in the deck is unique.

So $$9 + 4 = 13$$ cards share either the color or the number, leaving $$49 - 13 = 36$$ completely distinct cards. Therefore:

$$
P(\text{different color and different number}) = \frac{36}{49} \approx 73.47\%
$$

*(Alternative conditional check: first pick one of the $$40$$ cards of a different color with probability $$\frac{40}{49}$$; among those $$40$$ cards, $$4$$ have the forbidden number, leaving $$36$$ valid choices with probability $$\frac{36}{40}$$. Multiplying gives $$\frac{40}{49} \times \frac{36}{40} = \frac{36}{49}$$.)*

</details>

<details>

<summary>[SIG] Sum of Ten Dice Divisible by 6</summary>

You roll $$10$$ fair six-sided dice simultaneously. What is the probability that the sum of all $$10$$ top faces is divisible by $$6$$?

**Answer**

Don't reach for generating functions or brute-force counting—look at the **last die**!

Imagine rolling the first $$9$$ dice and adding them up to get some remainder $$r \in \{0, 1, 2, 3, 4, 5\}$$ modulo $$6$$. Now look at the $$10$$th die, which takes each value $$\{1, 2, 3, 4, 5, 6\}$$ with equal probability $$\frac{1}{6}$$:

* If the first $$9$$ dice sum to $$0 \pmod 6$$, only rolling a $$6$$ makes the total divisible by $$6$$.
* If they sum to $$1 \pmod 6$$, only rolling a $$5$$ works.
* In general, for *any* remainder $$r$$, **exactly one** face of the $$10$$th die makes the grand total a multiple of $$6$$!

Therefore, conditioned on any outcome of the first $$9$$ dice, the probability is $$\frac{1}{6}$$, which means the unconditional probability is also:

$$
P(\text{sum is divisible by } 6) = \frac{1}{6}
$$

*(Bonus sanity check: this works for **any** $$n \ge 1$$ dice! Even with $$1$$ die, only rolling a $$6$$ is divisible by $$6$$—probability $$\frac{1}{6}$$.)*

</details>

<details>

<summary>[SIG] Painted 3x3x3 Cube</summary>

A solid white $$3 \times 3 \times 3$$ cube has all $$6$$ outer faces painted green and is then sliced into $$27$$ identical $$1 \times 1 \times 1$$ mini-cubes. You pick one mini-cube at random, place it on a table, and observe that all $$5$$ visible faces (top and four sides) are white. What is the probability that the hidden bottom face is also white?

**Answer**

Let's inspect the $$27$$ mini-cubes by how many green faces they have:

* **$$8$$ corners:** $$3$$ green faces, $$3$$ white faces
* **$$12$$ edges:** $$2$$ green faces, $$4$$ white faces
* **$$6$$ face-centers:** $$1$$ green face, $$5$$ white faces
* **$$1$$ hidden core cube:** $$0$$ green faces, $$6$$ white faces

To show $$5$$ white visible faces on the table, the chosen mini-cube must be either the **core cube** or one of the **$$6$$ face-centers**:

1. **Core cube** (probability $$\frac{1}{27}$$): All $$6$$ ways to set it down show $$5$$ white faces (probability $$1$$), and the bottom face is **white**.
2. **Face-center cube** (probability $$\frac{6}{27}$$): Only $$1$$ out of its $$6$$ orientations hides its lone green face on the bottom (probability $$\frac{1}{6}$$), and in that case the bottom face is **green**!

Using Bayes' theorem, let $$V_5$$ be seeing $$5$$ white visible faces and $$W_{\text{bot}}$$ be a white bottom face:

$$
P(W_{\text{bot}} \mid V_5) = \frac{\frac{1}{27} \cdot 1}{\frac{1}{27} \cdot 1 + \frac{6}{27} \cdot \frac{1}{6}} = \frac{\frac{1}{27}}{\frac{2}{27}} = \frac{1}{2}
$$

**Intuition check:** Think in terms of *hidden faces*! There are $$27 \times 6 = 162$$ equally likely placements. Exactly $$6$$ placements of the core cube and $$6$$ placements of the $$6$$ face-centers hide the right face to leave $$5$$ white faces visible—so $$6$$ out of $$12$$ valid placements have a white bottom!

</details>

<details>

<summary>[LYFT] HHT Before HTT</summary>

You repeatedly flip a fair coin. What is the probability that the pattern **HHT** appears before the pattern **HTT**?

**Answer**

Compare this with `[FACEBOOK] Flipping Game (HH vs TH)`! Here the probability is **not** $$\frac{1}{2}$$—it is **$$\frac{2}{3}$$**!

Any initial streak of **T**s doesn't start either pattern, so wait until the **first H** appears and define $$p = P(\text{HHT before HTT} \mid \text{just saw first H})$$:

1. **Next flip is H** (probability $$\frac{1}{2}$$): You now have **HH**. From **HH**, can **HTT** ever beat **HHT**? Never! Even if you flip ten more **H**s, the very first **T** you eventually flip finishes **HHT** immediately! So from **HH**, your win probability is $$1$$.
2. **Next flip is T** (probability $$\frac{1}{2}$$): You now have **HT**. Flip one more time:
   * If **T** (probability $$\frac{1}{2}$$): You hit **HTT** and lose (win probability $$0$$).
   * If **H** (probability $$\frac{1}{2}$$): You have **HTH**, which puts you right back in the "just saw a fresh **H**" state (win probability $$p$$).

Set up the first-step equation for $$p$$:

$$
p = \frac{1}{2}(1) + \frac{1}{2}\left[\frac{1}{2}(0) + \frac{1}{2}p\right] = \frac{1}{2} + \frac{1}{4}p
$$

Solving for $$p$$:

$$
\frac{3}{4}p = \frac{1}{2} \implies p = \frac{2}{3}
$$

**Why isn't it 50/50?** Symmetry fails because once you reach **HH**, you're invincible (a **T** wins, an **H** keeps you at **HH**), whereas from **HT**, an **H** sends you back to **H** instead of sealing the deal!

</details>

<details>

<summary>[UBER] Two Heads Conditioning Comparison</summary>

You toss a coin twice. Is it more likely that both tosses are heads given **(a)** at least one toss is heads, or **(b)** the second toss is heads? Does your answer change if the coin is biased with heads probability $$p \in (0, 1)$$?

**Answer**

**(b) is always strictly more likely**, whether the coin is fair or biased!

Let $$H_1$$ and $$H_2$$ be the events that toss 1 and toss 2 land heads, each with probability $$p \in (0, 1)$$:

* **Case (a) — At least one head ($$H_1 \cup H_2$$):**

$$
P(H_1 \cap H_2 \mid H_1 \cup H_2) = \frac{P(HH)}{1 - P(TT)} = \frac{p^2}{1 - (1 - p)^2} = \frac{p^2}{2p - p^2} = \frac{p}{2 - p}
$$

* **Case (b) — Second toss is heads ($$H_2$$):**

$$
P(H_1 \cap H_2 \mid H_2) = \frac{P(HH)}{P(H_2)} = \frac{p^2}{p} = p
$$

Compare the two denominators: for any $$p \in (0, 1)$$, we have $$2 - p > 1$$, which immediately forces:

$$
\frac{p}{2 - p} < p
$$

* **Fair coin check ($$p = \frac{1}{2}$$):** Case (a) gives $$\frac{0.5}{1.5} = \frac{1}{3}$$, while Case (b) gives $$\frac{1}{2}$$.
* **Intuition:** Case (b) pins down *which* coin landed heads, leaving only one coin uncertain (`HH` vs. `TH`). Case (a) leaves more non-`HH` possibilities alive (`HH` vs. `HT`, `TH`), diluting the conditional probability!

</details>

<details>

<summary>[ROBINHOOD] Even Number of Heads Recurrence</summary>

A biased coin with probability $$p$$ of landing heads is flipped $$n$$ times. Write a recurrence relation for $$P_n$$, the probability that the total number of heads after $$n$$ flips is even (and find its closed form if you're feeling fancy!).

**Answer**

Let $$P_n = P(\text{even number of heads in } n \text{ flips})$$. Naturally, with $$0$$ flips we have $$0$$ heads (even!), so $$P_0 = 1$$.

Now condition on the $$n$$-th flip using the Law of Total Probability:

* **$$n$$-th flip is Tails** (probability $$1 - p$$): The parity doesn't change, so the first $$n - 1$$ flips must already have an **even** number of heads (probability $$P_{n-1}$$).
* **$$n$$-th flip is Heads** (probability $$p$$): The parity flips, so the first $$n - 1$$ flips must have an **odd** number of heads (probability $$1 - P_{n-1}$$).

Combining both branches gives the recurrence:

$$
P_n = (1 - p)P_{n-1} + p(1 - P_{n-1}) = p + (1 - 2p)P_{n-1}, \quad P_0 = 1
$$

**Bonus closed form & sanity checks:** Notice that $$P_n - \frac{1}{2} = (1 - 2p)\left(P_{n-1} - \frac{1}{2}\right)$$, so unrolling from $$P_0 - \frac{1}{2} = \frac{1}{2}$$ gives:

$$
P_n = \frac{1 + (1 - 2p)^n}{2}
$$

* **$$n = 1$$:** $$P_1 = p + (1 - 2p)(1) = 1 - p$$ (must get Tails!).
* **$$n = 2$$:** $$P_2 = \frac{1 + (1 - 2p)^2}{2} = p^2 + (1 - p)^2$$ (`HH` or `TT`!).
* **Fair coin ($$p = \frac{1}{2}$$):** $$P_n = \frac{1}{2}$$ for every $$n \ge 1$$—no matter how biased or wild the first $$n-1$$ flips were, a single fair coin at the end evens out the parity 50/50!

</details>

<details>

<summary>[GOLDMAN SACHS] Amoeba Extinction Probability</summary>

A jar starts with $$1$$ amoeba. Every minute, each living amoeba independently does one of four equally likely things (each with probability $$\frac{1}{4}$$): **(1)** dies, **(2)** does nothing, **(3)** splits into $$2$$ amoebas, or **(4)** splits into $$3$$ amoebas. What is the probability that the jar eventually becomes completely empty?

**Answer**

Let $$p$$ be the probability that a lineage starting from **one** amoeba eventually dies out. Because each amoeba evolves independently after minute $$1$$, a lineage starting with $$k$$ amoebas dies out if and only if **all $$k$$** independent sub-lineages die out—which happens with probability $$p^k$$!

Conditioning on what happens to our lone starter amoeba after minute $$1$$:

$$
p = \frac{1}{4}(1) + \frac{1}{4}(p) + \frac{1}{4}(p^2) + \frac{1}{4}(p^3)
$$

Multiply by $$4$$ and rearrange:

$$
p^3 + p^2 - 3p + 1 = 0
$$

Notice $$p = 1$$ is an obvious root (if extinction were guaranteed, $$1 = \frac{1}{4}(1+1+1+1)$$). Factor out $$(p - 1)$$:

$$
(p - 1)(p^2 + 2p - 1) = 0
$$

Solving the quadratic $$p^2 + 2p - 1 = 0$$ via the quadratic formula:

$$
p = \frac{-2 \pm \sqrt{4 + 4}}{2} = -1 \pm \sqrt{2}
$$

Since a probability cannot be negative, our two candidate answers in $$[0, 1]$$ are $$p = \sqrt{2} - 1 \approx 0.4142$$ and $$p = 1$$.

**Which root is the true extinction probability—and why?**
Look at the expected number of offspring per amoeba in one minute:

$$
\mu = \frac{0 + 1 + 2 + 3}{4} = 1.5 > 1
$$

Because $$\mu > 1$$, this is a **supercritical branching process**—the population tends to grow exponentially, so extinction is *not* certain! By branching-process theory, the extinction probability is always the **smallest** nonnegative solution to $$G(p) = p$$, which is:

$$
p = \sqrt{2} - 1 \approx 41.42\%
$$

</details>

<details>

<summary>[LYFT] First Toss Heads Given k Total Heads</summary>

A fair coin is tossed $$n$$ times. Given that there were exactly $$k$$ heads in total (with $$0 \le k \le n$$), what is the probability that the very first toss was heads?

**Answer**

By symmetry, given that $$k$$ out of $$n$$ tosses landed heads, every subset of $$k$$ positions out of $$\{1, 2, \dots, n\}$$ is equally likely!

* **Total outcomes with $$k$$ heads:** $$\binom{n}{k}$$
* **Outcomes where toss #1 is heads (leaving $$k - 1$$ heads among the remaining $$n - 1$$ tosses):** $$\binom{n - 1}{k - 1}$$ (for $$k \ge 1$$)

Dividing the two counts and simplifying the factorials:

$$
P(\text{first toss is H} \mid k\text{ heads}) = \frac{\binom{n-1}{k-1}}{\binom{n}{k}} = \frac{\frac{(n-1)!}{(k-1)!(n-k)!}}{\frac{n!}{k!(n-k)!}} = \frac{k}{n}
$$

*(And for $$k = 0$$, the probability is $$0$$, which still matches $$\frac{0}{n} = 0$$!)*

**Intuition & sanity check:** Each of the $$k$$ heads has an equal $$\frac{1}{n}$$ chance of occupying slot #1 (or equivalently, by **linearity of expectation**, $$k = E[\sum_{i=1}^n I_i \mid \sum I_i = k] = n \cdot P(I_1 = 1 \mid \sum I_i = k)$$, immediately giving $$\frac{k}{n}$$!). Check $$n = 2, k = 1$$: outcomes are `{HT, TH}`, and `HT` occurs $$\frac{1}{2}$$ of the time.

</details>

<details>

<summary>[AKUNA CAPITAL] Triangle on a Circle Containing the Center</summary>

Three points are chosen independently and uniformly at random along the circumference of a unit circle and connected to form a triangle. What is the probability that the center of the circle lies inside that triangle?

**Answer**

The probability is **$$\frac{1}{4}$$**, and there are two lovely ways to see it!

**Method 1: Polar-angle integration**
By rotational symmetry, fix Point 1 at angle $$0$$. Let Points 2 and 3 sit at angles $$\theta, \phi \in [0, 2\pi)$$. By mirror symmetry, assume Point 2 lies on the upper semicircle ($$\theta \in (0, \pi)$$).

For the triangle to enclose the center $$(0, 0)$$, no single arc between points can exceed $$\pi$$—which happens if and only if Point 3 falls in the wedge directly opposite the arc from $$0$$ to $$\theta$$, namely:

$$
\pi < \phi < \pi + \theta
$$

That winning arc has length $$\theta$$ out of $$2\pi$$, so conditioned on $$\theta$$, the probability is $$\frac{\theta}{2\pi}$$. Averaging uniformly over $$\theta \in [0, \pi]$$:

$$
P(\text{center inside}) = \frac{1}{\pi}\int_0^\pi \frac{\theta}{2\pi}\,d\theta = \frac{1}{2\pi^2}\left[\frac{\theta^2}{2}\right]_0^\pi = \frac{1}{4}
$$

**Method 2: The 3-diameter symmetry trick (zero calculus!)**
Instead of picking 3 points directly, draw 3 random diameters through the center (each diameter gives two opposite endpoints). For each diameter, flip a fair coin to choose one of its two endpoints ($$2^3 = 8$$ equally likely triangles). Exactly **2** of those $$8$$ endpoint combinations put the origin inside the triangle (check by drawing 3 diameters!), giving $$\frac{2}{8} = \frac{1}{4}$$ immediately!

</details>

<details>

<summary>[CITADEL] Running Out of White Balls First</summary>

A bag contains $$r$$ red balls and $$w$$ white balls (with $$r, w \ge 1$$). You draw balls one by one without replacement until the bag contains balls of only one color. What is the probability that you run out of white balls first?

**Answer**

Stop and look at the **last** ball remaining! Running out of white balls before red balls means that when the final white ball is pulled out, **at least one red ball is still left**—which happens **if and only if** the very last ball in a full shuffle of all $$r + w$$ balls is **red**!

Since every one of the $$r + w$$ balls is equally likely to sit in the final position of a random draw order:

$$
P(\text{run out of white first}) = P(\text{last ball is red}) = \frac{r}{r + w}
$$

**Combinatorial verification:** To end with a red ball in slot $$r + w$$, choose which of the $$r$$ red balls goes last ($$r$$ ways) and arrange the remaining $$r + w - 1$$ balls in front of it ($$(r + w - 1)!$$ ways):

$$
\frac{r \cdot (r + w - 1)!}{(r + w)!} = \frac{r}{r + w}
$$

**Sanity check ($$r = 1, w = 1$$):** With $$1$$ red and $$1$$ white ball, you run out of white first iff the first draw is white ($$\frac{1}{2}$$), matching $$\frac{1}{1+1} = \frac{1}{2}$$!

</details>

<details>

<summary>[AKUNA CAPITAL] Expected Rolls for Two Consecutive Fives</summary>

You repeatedly roll a fair six-sided die. What is the expected number of rolls until you observe two $$5$$s in a row?

**Answer**

Notice how this mirrors `[LYFT] Flips until two heads`, except with probability $$\frac{1}{6}$$ instead of $$\frac{1}{2}$$!

Let $$E$$ be the expected number of rolls starting from scratch, and let $$E_5$$ be the expected **remaining** rolls given that your previous roll was a $$5$$:

1. **From scratch:** On your first roll, either you roll a $$5$$ (probability $$\frac{1}{6}$$, moving to state $$E_5$$) or you roll something else (probability $$\frac{5}{6}$$, wasting a roll and staying at $$E$$):

$$
E = 1 + \frac{1}{6}E_5 + \frac{5}{6}E
$$

2. **From one $$5$$ ($$E_5$$):** On the next roll, either you roll another $$5$$ and finish immediately (probability $$\frac{1}{6}$$, $$0$$ more rolls), or you miss and reset back to scratch (probability $$\frac{5}{6}$$, $$E$$ more rolls):

$$
E_5 = 1 + \frac{1}{6}(0) + \frac{5}{6}E = 1 + \frac{5}{6}E
$$

Substitute $$E_5$$ into the first equation:

$$
E = 1 + \frac{1}{6}\left(1 + \frac{5}{6}E\right) + \frac{5}{6}E = \frac{7}{6} + \frac{35}{36}E
$$

Subtract $$\frac{35}{36}E$$ from both sides:

$$
\frac{1}{36}E = \frac{7}{6} \implies E = 36 \times \frac{7}{6} = 42\text{ rolls}
$$

**General pattern & sanity check:** For two consecutive successes of an event with probability $$p$$, the expected wait is always $$\frac{1}{p} + \frac{1}{p^2}$$! Check: for $$p = \frac{1}{2}$$ (two heads), $$2 + 4 = 6$$; for $$p = \frac{1}{6}$$ (two 5s), $$6 + 36 = 42$$!

</details>

<details>

<summary>[GOLDMAN SACHS] Expected Loops From Tying 100 Noodles</summary>

A bowl holds $$100$$ long spaghetti noodles. At each step, you reach in blindfolded, grab two loose noodle ends uniformly at random, and tie them together—continuing until no loose ends remain. What is the expected number of closed loops formed?

**Answer**

Start small and look at one step when $$n$$ noodles (and therefore $$2n$$ loose ends) remain! Pick the first end arbitrarily; now $$2n - 1$$ other ends remain in the bowl:

* **Probability of forming a new loop ($$\frac{1}{2n - 1}$$):** You grab the *other end of the very same noodle*. That noodle closes into a standalone loop, reducing the remaining open strands from $$n$$ to $$n - 1$$ and adding $$+1$$ to the loop count!
* **Probability of merging two different noodles ($$\frac{2n - 2}{2n - 1}$$):** You tie two distinct strands together into one longer strand. Total loops created on this step is $$0$$, and the number of open strands *still* drops from $$n$$ to $$n - 1$$!

Wait—either way, $$n$$ drops to $$n - 1$$! That means the indicator $$I_k$$ for whether step $$k$$ (when $$k$$ strands remain) creates a loop has $$E[I_k] = \frac{1}{2k - 1}$$. By **linearity of expectation** (or telescoping the recurrence $$E[L_n] = \frac{1}{2n-1} + E[L_{n-1}]$$ with $$E[L_1] = 1$$):

$$
E[L_{100}] = \sum_{k=1}^{100} \frac{1}{2k - 1} = 1 + \frac{1}{3} + \frac{1}{5} + \dots + \frac{1}{199} \approx 3.284\text{ loops}
$$

**Sanity check ($$n = 2$$ noodles):** With $$4$$ ends, step 1 forms a loop with probability $$\frac{1}{3}$$ (leaving $$1$$ noodle that *must* form a 2nd loop), or merges both noodles into one giant strand with probability $$\frac{2}{3}$$ (leaving $$1$$ strand that forms $$1$$ loop). Total expected loops $$= \frac{1}{3}(2) + \frac{2}{3}(1) = \frac{4}{3} = 1 + \frac{1}{3}$$!

</details>

<details>

<summary>[MORGAN STANLEY] Expected Maximum of Two Dice Rolls</summary>

You roll two fair six-sided dice independently. What is the expected value of the larger of the two numbers rolled?

**Answer**

Let $$X_1, X_2 \in \{1, 2, 3, 4, 5, 6\}$$ be the two rolls, and let $$M = \max(X_1, X_2)$$. For each $$k \in \{1, \dots, 6\}$$, we can count how many of the $$36$$ pairs $$(X_1, X_2)$$ have a maximum equal to $$k$$:

* $$M = k$$ happens when both dice are $$\le k$$ ($$k^2$$ pairs), minus the pairs where both are $$\le k - 1$$ ($$(k-1)^2$$ pairs):
  * $$k^2 - (k - 1)^2 = 2k - 1$$ pairs!
* Checking counts across $$k = 1, \dots, 6$$: $$1 + 3 + 5 + 7 + 9 + 11 = 36$$ pairs.

Now compute the expectation directly:

$$
E[M] = \sum_{k=1}^{6} k \cdot P(M = k) = \frac{1(1) + 2(3) + 3(5) + 4(7) + 5(9) + 6(11)}{36}
$$

$$
E[M] = \frac{1 + 6 + 15 + 28 + 45 + 66}{36} = \frac{161}{36} \approx 4.472
$$

**Sanity check using $$\min$$ + $$\max$$:** Because $$\min(X_1, X_2) + \max(X_1, X_2) = X_1 + X_2$$, we know $$E[\min] + E[\max] = 3.5 + 3.5 = 7$$. So $$E[\min] = 7 - \frac{161}{36} = \frac{91}{36} \approx 2.528$$—symmetrically spaced around $$3.5$$ by $$\pm 0.972$$!

</details>
