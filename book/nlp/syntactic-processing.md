---
description: "Master NLP syntactic processing: POS tagging, Hidden Markov Models, Viterbi decoding, constituency parsing, dependency parsing, and CRF concepts."
---

# Syntactic Processing

Syntactic processing is widely used in applications such as question answering systems, information extraction, sentiment analysis, grammar checking etc. There are 3 broad levels of syntactic processing:

* (Parts-of-Speech) POS tagging
* Constituency parsing
* Dependency parsing

POS tagging is a crucial task in syntactic processing and is used as a preprocessing step in many NLP applications

## POS tagging

The four main techniques used for POS tagging:

* **Lexicon-based** approach uses the following simple statistical algorithm: for each word, it assigns the POS tag that most frequently occurs for that word in some training corpus. For example, it will assign the tag "verb" to any occurrence of the word "run" if "run" is used as a verb more often than any other tag.
* **Rule-based** taggers first assign the tag using the lexicon method and then apply predefined rules. Some examples of rules are: Change the tag to VBG for words ending with ‘-ing’, Changes the tag to VBD for words ending with ‘-ed’, etc.
* **Probabilistic (or stochastic)** techniques don't naively assign the highest frequency tag to each word, instead, they look at slightly longer parts of the sequence and often use the tag(s) and the word(s) appearing before the target word to be tagged. The commonly used probabilistic algorithm for POS tagging is Hidden Markov Model (HMM)
* **Deep-learning based** POS tagging: Recurrent Neural Networks (RNNs) are used for sequential modeling processes

### Hidden Markov Models

Markov processes are commonly used to model sequential data, such as text and speech. The first-order Markov assumption states that the probability of an event (or state) depends only on the previous state. The Hidden Markov Model, an extension to the Markov process, is used to model phenomena where the states are hidden, and they emit observations. The transition and the emission probabilities specify the probabilities of transition between states and emission of observations from states, respectively. In POS tagging, the states are the POS tags while the words are the observations. To summarise, a Hidden Markov Model is defined by the initial state, emission, and the transition probabilities.

<figure><img src="../.gitbook/assets/image3 (2).png" alt="Hidden Markov Models diagram in Syntactic Processing"><figcaption></figcaption></figure>

The POS tag $$T_i$$ for given word $$W_i$$ depends on two things: POS tag of the previous word and the word itself.

$$P(T_i| W_i) = P(W_i|T_i) * P(T_i-1|T_i)$$

So, the probability of a tag sequence $$(T_1, T_2, T_3,$$ …$$, T_n)$$ for a given the word sequence $$(W_1, W_2, W_3,$$ …$$, W_n)$$ can be defined as:

$$P(T|W) = (P(W_1|T_1) * P(T_1|start)) * (P(W_2|T_2) * P(T_2|T_1)) * ...* (P(W_n|T_n) * P(T_n|T_{n-1}))$$

**For a sequence of** $$n$$ **words and** $$t$$ **tags, a total of** $$t_n$$ **tag sequences are possible.**

### Viterbi Heuristic

Viterbi Heuristic can deal with this problem by taking a greedy approach. The basic idea of the Viterbi algorithm is as follows - given a list of observations (words) $$O_1,O_2....O_n$$ to be tagged, rather than computing the probabilities of all possible tag sequences, you assign tags sequentially, i.e. assign the most likely tag to each word using the previous tag.

More formally, you assign the tag $$T_i$$ to each word $$W_i$$ such that it maximises the likelihood:

$$P(T_i| W_i) = P(W_i|T_i) * P(T_i-1|T_i)$$

where $$T_i-1$$ is the tag assigned to the previous word. The probability of a tag $$T_i$$ is assumed to be dependent only on the previous tag $$T_{i-1}$$, and hence the term $$P(T_i|T_{i-1})$$ - Markov Assumption.

**Viterbi algorithm is an example of a dynamic programming algorithm.** In general, algorithms which break down a complex problem into subproblems and solve each subproblem optimally are called dynamic programming algorithms.

### Learning HMM Model Parameters

The process of learning the probabilities from a tagged corpus is called **training an HMM model**. The emission and the transition probabilities can be learnt as follows:

*   **Emission Probability** of a word $$w$$ for tag $$t$$: $$P(w|t)$$ = Number of times $$w$$ has been tagged $$t$$/Number of times $$t$$ appears

    Example: $$P(dog|N)$$ = Number of times 'dog' appears as Noun/ Number of times Noun is appearing
*   **Transition Probability** of tag $$t_1$$ followed by tag $$t_2$$: $$P(t_2|t_1)$$ = Number of times $$t_1$$ is followed by tag $$t_2$$/ Number of times $$t_1$$ appears

    Example: $$P(Noun|Adj)$$ = number of times adjective is followed by Noun/ Number of times Adjective is appearing

## Constituency Parsing

shallow parsing is not sufficient. Shallow parsing, as the name suggests, refers to fairly shallow levels of parsing such as POS tagging, chunking, etc. But such techniques would not be able to check the grammatical structure of the sentence, i.e. whether a sentence is grammatically correct, or understand the dependencies between words in a sentence.

Two most commonly used paradigms of parsing - constituency parsing and dependency parsing, which would help to check the grammatical structure of the sentence.

In constituency parsing, you learnt the basic idea of constituents as grammatically meaningful groups of words, or phrases, such as noun phrase, verb phrase etc. You also learnt the idea of context-free grammars or CFGs which specify a set of production rules. Any production rule can be written as A -> B C, where A is a non-terminal symbol (NP, VP, N etc.) and B and C are either non-terminals or terminal symbols (i.e. words in vocabulary such as flight, man etc.).

Example a CFG is:

* S -> NP VP
* NP -> DT N| N| N PP
* VP -> V| V NP
* N -> ‘woman’| ‘bear’
* V -> ‘ate’
* DT -> ‘the’| ‘a’

There are two broad approaches to constituency parsing:

* **Top-down parsing:** starts with the start symbol $$S$$ at the top and uses the production rules to parse each word one by one. And, you continue to parse until all the words have been allocated to some production rule.

Top-down parsers have a specific limitation- Left Recursion.

Example of a left recursion: VP -> VP NP. Whenever a top-down parser encounters such a rule, it runs into an infinite loop, thus no parse tree is obtained. Following is the illustration of top-down parse:

<figure><img src="../.gitbook/assets/image4 (1).png" alt="Top-down parse"><figcaption><p>Top-down parse</p></figcaption></figure>

* **Bottom-up parsing:** reduces each terminal word to a production rule, i.e. reduces the right-hand-side of the grammar to the left-hand-side. It continues the reduction process until the entire sentence has been reduced to the start symbol S. Shift-Reduce Parser algorithm, which parses the words of the sentence one-by-one either by shifting a word to the stack or reducing the stack by using the production rules. Below is an example of bottom-up parse tree.

<figure><img src="../.gitbook/assets/image5 (1).png" alt="Bottom-up parse"><figcaption><p>Bottom-up parse</p></figcaption></figure>

### Probabilistic CFG

Since natural languages are inherently ambiguous, there are often cases where multiple parse trees are possible. In such cases, we need a way to make the algorithms figure out the most likely parse tree. Probabilistic Context-Free Grammars (PCFGs) are used when we want to find the most probable parsed structure of the sentence. PCFGs are grammar rules, similar to what you have seen before, along with probabilities associated with each production rule. An example production rule is as follows:

NP -> Det N (0.5) | N (0.3) |N PP (0.2)

It means that the probability of an NP breaking down to a ‘Det N’ is 0.50, to an 'N' is 0.30 and to an ‘N PP’ is 0.20. Note that the sum of probabilities is 1.00. Overall probability for a parsed structure of the sentence is probabilities of all rules used in that parsed structure. The parsed tree with maximum probability is best possible interpretation of the sentence.

### Chomsky Normal Form

The Chomsky Normal Form (CNF), proposed by the linguist Noam Chomsky, is a normalized version of the CFG with a standard set of rules defining how production rule must be written. The three forms of CNF rules can be written:

* A -> B C
* A -> a
* S -> ε

A, B, C are non-terminals (POS tags), a is a terminal (term), S is the start symbol of the grammar and ε is the null string. The table below shows some examples for converting CFGs to the CNF:

\| CFG | VP -> V NP PP | VP -> V | | CNF | VP -> V (NP1) | VP -> V (VP1) | | | NP1 -> NP PP | VP1 -> ε |

## Dependency Parsing

In dependency grammar, constituencies (such as NP, VP etc.) do not form the basic elements of grammar, but rather dependencies are established between the words themselves.

Free word order languages such as Hindi, Bengali are difficult to parse using constituency parsing techniques. This is because, in such free-word-order languages, the order of words/constituents may change significantly while keeping the meaning exactly the same. It is thus difficult to fit the sentences into the finite set of production rules that CFGs offer. Dependencies in a sentence are defined using the elements Subject-Verb-Object (SVO). The following table shows SVO dependencies in three types of sentences - declarative, interrogative, and imperative

<figure><img src="../.gitbook/assets/image6 (1).png" alt="Dependency Parsing diagram in Syntactic Processing"><figcaption></figcaption></figure>

Apart from dependencies defined in the form of subject-verb-object, there's a non-exhaustive list of dependency relationships, which are called **universal dependencies**.

Dependencies are represented as labelled arcs of the form $$h → d(l)$$ where '$$h$$' is called the “head” of the dependency, '$$d$$' is the “dependent” and $$l$$ is the “label” assigned to the arc. In a dependency parse, we start from the root of the sentence, which is often a verb. And then start to establish dependencies between root and other words.

## Information Extraction

Information Extraction (IE) system can extract entities relevant for booking flights (such as source and destination cities, time, date, budget constraints etc.) in a structured format from unstructured user-generated input. IE is used in many applications such as chatbots, extracting information from websites, etc.

A generic pipeline for Information Extraction is as follows:

* **Preprocessing:**
  * Sentence Tokenization: sequence segmentation of text
  * Word Tokenization: breaks down sentences into tokens
  * POS tagging: assigning Parts of Speech tags to the tokens. The POS tags can be helpful in defining what words could form an entity
* **Entity Recognition:**
  * Rule-based models
  * Probabilistic models

Most IE pipelines start with the usual text preprocessing steps - sentence segmentation, word tokenisation and POS tagging. After preprocessing, the common tasks are **Named Entity Recognition (NER)**, and optionally relation recognition and record linkage. NER is arguably the most important and non-trivial task in the pipeline. There are various techniques and models for building Named Entity Recognition (NER) system, which is a key component in information extraction systems:

* **Rule-based techniques**
  * Regular expression-based techniques
  * Chunking
* **Probabilistic models**
  * Unigram & Bigram models
  * Naive Bayes Classifier
  * Decision trees
  * Conditional Random Fields (CRFs)

IOB (or BIO) method tags each token in the sentence with one of the three labels: **I - inside (the entity), O- outside (the entity) and B - beginning (of entity).** You saw that IOB labeling is especially helpful if the entities contain multiple words. For example: words like ‘_Delta Airlines_’, ‘_New York'_, etc., are single entities.

### Rule-based method for NER

Chunking is a common shallow parsing technique used to chunk words that constitute some meaningful phrase in the sentence. A noun phrase chunk (NP chunk) is commonly used in NER tasks to identify groups of words that correspond to some 'entity'.

**Sentence:** She bought _a new car_ from _the BMW showroom_.

**Noun phrase chunks:** _a new car_, _the BMW showroom_

The idea of chunking in the context of entity recognition is simple - most entities are nouns and noun phrases, so rules can be written to extract these noun phrases and hopefully extract a large number of named entities. Example of chunking done using regular expressions:

**Sentence:** John booked the hotel.

**Noun phrase chunks:** 'John', 'the hotel'

**Grammar:** $$\text{NP_chunk: {<DT>?<NN>}}$$

**Probabilistic method for NER**

The following two probabilistic models to get the most probable IOB tags for word:

* **Unigram chunker** computes the unigram probabilities P(IOB label | pos) for each word and assigns the label that is most likely for the POS tag.
* **Bigram chunker** works similar to a unigram chunker, the only difference being that now the probability of a POS tag having an IOB label is computed using the current and the previous POS tags, i.e., P(label | pos, prev\_pos).

**Gazetteer Lookup**, another way to identify named entities (like cities and states) is to look up a dictionary or a gazetteer. A gazetteer is a geographical directory which stores data regarding the names of geographical entities (cities, states, countries) and some other features related to the geographies.

**Naive Bayes and Decision Tree classifier can also be used in NER.**

**Conditional Random Fields**

HMMs can be used for any sequence classification task, such as NER. However, many NER tasks and datasets are far more complex than tasks such as POS tagging, and therefore, more sophisticated sequence models have been developed and widely accepted in the NLP community. One of these models is Conditional Random Fields (CRFs).

CRFs are used in a wide variety of sequence labelling tasks across various domains - POS tagging, speech recognition, NER, and even in computational biology for modelling genetic patterns etc. CRFs model the **conditional probability** $$P(Y|X)$$, where $$Y$$ is the vector of output sequence (IOB labels here) and $$X$$ is the input sequence (words to be tagged), which are similar to Logistic Regression classifier. Broadly, there are two types of classifiers in ML:

* **Discriminative classifiers** learn the boundary between classes by modelling the conditional probability distribution $$P(Y|X)$$, where $$Y$$ is the vector of class labels and $$X$$ represents the input features. Examples are Logistic Regression, SVMs etc.
* **Generative classifiers** model the joint probability distribution $$P(Y|X)$$. Examples of generative classifiers are Naive Bayes, HMMs etc.

CRFs use ‘feature functions’ rather than the input word sequence $$x$$ itself. The idea is similar to how features are extracted for building the naive Bayes and decision tree classifiers in a previous section. Some example ‘word-features’ (each word has these features) are:

* Word and POS tag-based features: word\_is\_city, word\_is\_digit, pos, previous\_pos, etc.
* Label-based features: previous\_label

A feature function takes the following four inputs:

* The input sequence of words: $$x$$
* The position of a word in the sentence (whose features are to be extracted)
* The label $$y_i$$ of the current word (the target label)
* The label $$y_{i-1}$$ of the previous word

Let's see an example of a feature function:

A feature function $$f_1$$ which returns $$1$$ if the word $$x_i$$ is a city and the corresponding label $$y_i$$ is ‘I-location’, else $$0$$. This can be represented as:

$$f_{1}(x,i,y_i,y_{i-1})= [[x_i \text{ is in city last name}] \text{ and } [y_i \text{ is I-location}]]$$

The feature function returns $$1$$ only if both the conditions are satisfied, i.e. when the word is a city name and is tagged as ‘I-location’ (e.g. Tokyo/I-location).

Every feature function $$f_i$$ has a weight $$w_i$$ associated with it, which represents the ‘importance’ of that feature function. This is almost exactly the same as logistic regression where coefficients of features represent their importance. Training a CRF means to compute the optimal weight vector $$w$$ which best represents the observed sequences $$y$$ for the given word sequences $$x$$. In other words, we want to find the set of weights $$w$$ which maximises $$P(y|x,w)$$.

In CRFs, the conditional probabilities $$P(y|x,w)$$ are modeled using a scoring function. If there are $$k$$ feature functions (and thus $$k$$ weights), for each word $$i$$ in the sequence $$x$$, a scoring function for a word is defined as follows:

$$score_i = exp(w_1.f_1 + w_2.f_2 ... + w_k.f_k) = exp(w.f(y_i,x_i,y_{i-1},i))$$

and the overall sequence score for the sentence can be defined as:

$$\text{sequence-score}(y|x) = \prod_{i=1}^n (exp(w.f(y_i,x_i,y_{i-1},i))) = exp(\sum_1^n(w.f(y_i,x_i,y_{i-1},i)))$$

The probability of observing the label sequence $$y$$ given the input sequence $$x$$ is given by:

$$P(y|x,w) = exp(\sum_1^n(w.f(y_i,x_i,y_{i-1},i)))/Z(x) = exp(w.f(x,y))/Z(x)$$

where $$Z(x)$$ is sum of scores of all possible tag sequences $$N$$ $$= \sum_1^N(exp(w.f(x,y)))$$

Training a CRF model means to compute the optimal set of weights $$w$$ which best represents the observed sequences $$y$$ for the given word sequences $$x$$. In other words, we want to find the set of weights $$w$$ which maximises the conditional probability $$P(y|x,w)$$ for all the observed sequences $$(x,y)$$, by taking log and simplifying the equations and adding a regularization term to prevent overfitting, the final equation comes out as:

$$L(w) = \sum_1^N[(w.f)-log(Z)] - \text{regularization term}$$

The inference task to assign the label sequence $$y^*$$ to $$x$$ which maximises the score of the sequence, i.e.

$$y^* = argmax(w.f(x,y))$$

The naive way to get $$y^*$$ is by calculating $$w.f(x,y)$$ for every possible label sequence , and then choose the label sequence that has maximum $$(w.f(x,y))$$ value. However, there are an exponential number of possible labels ($$t^n$$ for a tag set of size $$t$$ and a sentence of length $$n$$), and this task is computationally heavy.

## Questions

<details>

<summary>[GOOGLE] Named Entity Recognition: BIO Tagging and Case Sensitivity</summary>

When training a Named Entity Recognition (NER) model, explain how the BIO tagging scheme works and whether you should lowercase your corpus during preprocessing.

**Answer**

**1. BIO (Inside–Outside–Beginning) Tagging:**

BIO assigns a token-level tag so multi-word entities can be cleanly segmented without ambiguity:
* **`B-TYPE`**: First token of an entity of `TYPE` (e.g., `B-ORG`, `B-PER`).
* **`I-TYPE`**: Continuation token inside the same entity (`I-ORG`).
* **`O`**: Non-entity token.

*Example:* `"Apple CEO Tim Cook"` $$\to$$ `Apple/B-ORG  CEO/O  Tim/B-PER  Cook/I-PER`. Distinguishing `B-` from `I-` matters whenever two distinct entities of the same type appear adjacent to each other.

**2. Should You Lowercase the Corpus?**

**No—keep the model case-sensitive** (or add explicit capitalization features). In English and many European languages, capitalization is one of the strongest signals for proper nouns: `"apple"` (fruit) vs. `"Apple"` (company), `"us"` (pronoun) vs. `"US"` (country). Lowercasing destroys this signal and degrades entity recall.

</details>

<details>

<summary>[META] Perplexity in Language Models and Cross-Tokenizer Pitfalls</summary>

Define perplexity for an autoregressive language model, give a simple intuition for what a perplexity of 10 means, and explain why you cannot directly compare perplexity across models with different tokenizers.

**Answer**

For a test sequence of $$T$$ tokens $$x_1, \dots, x_T$$, perplexity is the exponentiated average negative log-likelihood per token:

$$\text{PPL}(X) = \exp\left(-\frac{1}{T}\sum_{t=1}^{T} \log P(x_t \mid x_{<t})\right) = \left(\prod_{t=1}^{T} P(x_t \mid x_{<t})\right)^{-1/T}$$

* **Intuition:** A perplexity of **10** means the model is, on average, as uncertain at each token step as if it were guessing uniformly among **10 equally likely tokens**. (Perfect prediction gives $$\text{PPL} = 1$$.)
* **Why Cross-Tokenizer Comparisons Are Invalid:**
  * Suppose a sentence has 10 words, tokenized into **10** word tokens by Model A (word-level entropy $$= 6$$ nats/word) and **30** character tokens by Model B (char-level entropy $$= 2$$ nats/char).
  * Total sequence cross-entropy is identical ($$10 \times 6 = 30 \times 2 = 60$$ nats), yet raw per-token perplexity differs wildly ($$e^6 \approx 403$$ vs. $$e^2 \approx 7.4$$)!
  * **Fix:** Normalize log-likelihood by **number of characters/bytes** (**bits-per-byte**, BPB) or **reference words**, never raw subword tokens, when comparing across different tokenizers.

</details>

<details>

<summary>[AMAZON] BLEU vs. ROUGE: Mechanics and Limitations</summary>

Compare BLEU and ROUGE metrics in NLP evaluation. What does each emphasize, and what are their main weaknesses?

**Answer**

* **BLEU (Bilingual Evaluation Understudy — Precision-Focused):** Used primarily in **machine translation**. Measures clipped $$n$$-gram precision (typically $$n = 1\dots 4$$) of the candidate translation against reference translations, multiplied by a **brevity penalty (BP)** to stop short fragments from gaming precision:

$$\text{BLEU} = \text{BP} \cdot \exp\left(\sum_{n=1}^{4} w_n \log p_n\right)$$

* **ROUGE (Recall-Oriented Understudy for Gisting Evaluation — Recall-Focused):** Used primarily in **summarization**. Variants include `ROUGE-N` ($$n$$-gram recall) and `ROUGE-L` (longest common subsequence F1/recall).

**Shared Limitations:**

1. **Surface-Form Matching Only:** Penalizes valid paraphrases or synonyms (`"car"` vs. `"automobile"`) while failing to detect subtle factual inversions. *Toy Example:* Against reference `"The cat sat on the mat"`, a gibberish candidate `"the the the the"` gets 100% unigram precision unless **clipped** to reference counts (which caps `"the"` at `2/4`), and a wrong factual flip `"The cat did not sit on the mat"` still gets high n-gram overlap!
2. **Tokenizer Sensitivity:** Scores change if punctuation or subword splitting changes.
3. **Modern Alternatives:** Pair or replace n-gram overlap with embedding-based metrics (**BERTScore**) or task-aligned **LLM-as-a-Judge** rubrics.

</details>

<details>

<summary>[GOOGLE] The Softmax Bottleneck in Large-Vocabulary Language Models</summary>

Why is computing a standard softmax output layer expensive for a language model with a massive vocabulary (e.g., $$V = 250,000$$), and what techniques mitigate it?

**Answer**

At every token position in a batch of size $$B \times T$$, computing the output logits $$Z = H W_{\text{out}}$$ and normalizing over $$V$$ classes costs $$O(B \cdot T \cdot d \cdot V)$$ FLOPs and materializes huge $$[B \cdot T, V]$$ logit tensors in GPU memory—often exceeding the cost of the Transformer layers themselves for large vocabularies.

**Mitigation Techniques:**

1. **Subword Tokenization (BPE / SentencePiece):** Keeps $$V$$ compact (e.g., 32K–128K instead of 1M+ whole words) without OOV issues.
2. **Sampled Softmax / Noise Contrastive Estimation (NCE):** During training, evaluate the true target token plus only a small subset of sampled negative tokens (reducing $$O(V)$$ to $$O(K)$$).
3. **Hierarchical Softmax / Adaptive Softmax:** Organizes the vocabulary into a Huffman tree or frequency-tiered clusters so frequent words sit behind short, cheap projections while rare words pay a two-step lookup only when needed.
4. **Chunked Cross-Entropy / Fused Kernels:** In modern LLM training (e.g., Liger Kernel / Cut Cross-Entropy), compute logits and cross-entropy loss in tiled chunks on SRAM so the full $$[B \cdot T, V]$$ FP32 tensor is never materialized in HBM.

</details>
