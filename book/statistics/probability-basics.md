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

* Joint Probability is the probability of two independent events occurring: $$P(A \cap B) = P(A)*P(B)$$
* Conditional probability tells the probability of $$B$$ given $$A$$ has occurred, it allows us to account for information we have about our system of interest: $$P(B|A) = \frac{P(A \cap B)}{P(A)}$$

**If both are same, then A and B are independent events.**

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
