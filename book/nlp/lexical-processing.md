---
description: "Learn NLP lexical processing for interviews: Zipf's law, tokenization, stemming, lemmatization, stop words, TF-IDF, and phonetic Soundex matching."
---

# Lexical Processing

In any large text document (say, a hundred thousand words), the word frequencies follow Zipf distribution:

<figure><img src="../.gitbook/assets/image1.png" alt="Zipf distribution"><figcaption><p>Zipf distribution</p></figcaption></figure>

* Remove **STOP words** as they have high frequency and is most cases does not provide anything important
* **Tokenize** or break the corpus by words, sentences, etc.
*   **Canonicalisation** or Reduce the words into their base forms:

    * **Stemming:** a rule-based technique that just chops off the suffix of a word to get its root form which is called the ‘stem’. For example converts driving, drive etc. to driv. But is not good for words like feet, drove etc.
    * **Lemmatization:** a more sophisticated technique, it doesn’t just chop off the suffix of a word. Instead, it takes an input word and searches for its base word by going recursively through all the variations of dictionary words. The base word, in this case, is called the ‘lemma’. It is more resource intensive and you need to pass the POS tag of the word along with the word to be lemmatized.
    * **Phonetic Hashing:** certain words which have different pronunciations in different languages. As a result, they end up being spelt differently. Example being Delhi and Dilli

    <figure><img src="../.gitbook/assets/image2 (1).png" alt="Soundex Algorithm for Phonetic Hashing ( Source"><figcaption><p>Soundex Algorithm for Phonetic Hashing (<a href="https://www.sqlservercentral.com/articles/soundex-experiments-with-sqlclr-part-2">Source</a>)</p></figcaption></figure>

    * **Edit Distance:** Edit distance is a way of quantifying how dissimilar two strings are to one another by counting the minimum number of operations required to transform one string into the other. There are different methodologies for doing it, e.g. Hamming distance,Levenshtein distance, Jaro-Winkler etc.
    * **Pointwise Mutual Information(PMI):** Words like "Massachusetts Institute of Technology" are essentially one word but tokenization reduces these into individual words which is not desireable. PMI is used to determine whether this term should be represented by a single token or not.
* Convert the data into tabular form:
  * **Bag of Words(BoW):** A table containing which word is present in which document, can be either count or binary
  * **tf-idf:** is a numerical statistic that is intended to reflect how important a word is to a document in a collection or corpus. The tf–idf value increases proportionally to the number of times a word appears in the document and is offset by the number of documents in the corpus that contain the word, which helps to adjust for the fact that some words appear more frequently in general. $$tf-idf = \frac{\text{freq of term 't' in doc 'd'}}{\text{total terms in 'd'}} * log \frac{\text{total number of docs}}{\text{total number of docs having term 't'}}$$

## Questions

<details>

<summary>[GOOGLE] Identifying Synonyms in a Large Corpus</summary>

Given a very large text corpus, how would you automatically identify pairs or groups of synonymous words?

**Answer**

The foundational idea is the **distributional hypothesis**: words that occur in similar surrounding contexts tend to share similar meanings. Identifying synonyms at scale typically involves generating distributional representations, retrieving nearest neighbors, and filtering out non-synonymous neighbors (such as antonyms).

**1. Generating Word Representations**

* **Count-based Co-occurrence + PPMI + SVD:** Construct a sparse word-context matrix counting how often words co-occur within a fixed window (e.g., $$\pm 5$$ tokens). Weight entries using **Positive Pointwise Mutual Information (PPMI)** so frequent stop words do not dominate, reduce dimensionality with truncated SVD (LSA), and compare word vectors using **cosine similarity**.
* **Static Dense Embeddings (Word2Vec / GloVe / FastText):** Train Skip-gram/CBOW (Word2Vec) or global co-occurrence embeddings (GloVe) on the corpus. Synonyms map to nearby vectors under cosine similarity. **FastText** further incorporates subword character $$n$$-grams, helping capture rare words and morphological variants.
* **Contextualized Embeddings & Masked Language Models (e.g., BERT):** Static embeddings merge multiple senses of polysemous words (e.g., _"bank"_ as finance vs. river) into one vector. Contextual models generate sense-specific vectors from surrounding sentences or evaluate **mutual substitutability**: two words are strong synonym candidates if a masked language model assigns high probability to substituting one for the other across many contexts.

**2. Separating True Synonyms from Antonyms and Related Words**

Pure distributional similarity treats **antonyms** (e.g., _"hot"_ / _"cold"_) and **co-hyponyms** (e.g., _"coffee"_ / _"tea"_) as very similar because they appear in nearly identical contexts. To isolate true synonyms:

* **Lexical / pattern filtering:** Cross-reference external knowledge bases (like WordNet synsets) or use lexico-syntactic patterns (e.g., _"X, also known as Y"_ vs. contrasting patterns like _"neither X nor Y"_ or _"X vs. Y"_).
* **Symmetric substitutability & retrofitting:** Check whether replacing $$w_1$$ with $$w_2$$ preserves sentence likelihood/meaning under a language model, or apply post-processing (e.g., retrofitting or antonym-repulsion constraints) to pull synonyms closer and push antonyms apart.

**3. Scaling to a Large Vocabulary**

Preprocess the corpus (tokenization, normalization, filtering overly rare tokens and stop words), compute embeddings, and index them with an **Approximate Nearest Neighbors (ANN)** library (e.g., FAISS or HNSW) to retrieve top-$$k$$ synonym candidates in sub-linear time.

</details>

<details>

<summary>[OPENAI] Subword Tokenization: BPE, WordPiece, and OOV Handling</summary>

Why did modern NLP replace word-level tokenization with subword tokenizers like Byte-Pair Encoding (BPE) and WordPiece? How does BPE build its vocabulary and eliminate out-of-vocabulary (OOV) tokens?

**Answer**

**Problems with Word-Level and Character-Level Tokenization:**

* **Word-level:** Requires a huge vocabulary to cover inflections (`run`, `running`, `ran`) and still fails completely on typos, new slang, code identifiers, or rare compound words (mapping them to `<UNK>`).
* **Character-level:** Zero OOV, but creates very long sequences that force attention ($$O(T^2)$$) to do extra work just to reconstruct basic word meaning.

**How Byte-Pair Encoding (BPE) Works:**

1. Start from base symbols (characters, or in **byte-level BPE**, the 256 raw UTF-8 bytes—so *any* Unicode string, emoji, or code symbol can be represented with **zero** `<UNK>` tokens!).
2. Repeatedly count all adjacent symbol pairs `(a, b)` in the training corpus and merge the most frequent pair into a single new token `ab`.
3. Stop once the vocabulary reaches target size $$V$$ (e.g., 32K–128K tokens).

**WordPiece vs. BPE:** BPE merges the pair with the highest raw **frequency**, whereas WordPiece merges the pair `(a, b)` maximizing the likelihood/PMI ratio $$\frac{\text{freq}(ab)}{\text{freq}(a)\cdot\text{freq}(b)}$$, favoring pairs that co-occur far more often than chance.

</details>

<details>

<summary>[GOOGLE] Word2Vec: Skip-Gram vs. CBOW and Negative Sampling</summary>

Compare Skip-Gram and Continuous Bag-of-Words (CBOW) in Word2Vec, and explain why Negative Sampling is used instead of full softmax over the vocabulary.

**Answer**

* **CBOW (Continuous Bag-of-Words):** Sums/averages context word embeddings within window $$\pm c$$ to predict the **center target word** (e.g., given `["the", "cat", "on", "mat"]` $$\to$$ predict `"sat"`). Faster to train and smooths over frequent words well.
* **Skip-Gram:** Takes a single **center word** and predicts each surrounding **context word** independently (e.g., given `"sat"` $$\to$$ predict `"the"`, `"cat"`, `"on"`, `"mat"`). Performs better on **rare words** and smaller corpora because each context occurrence generates a separate gradient update for the center word.

**Why Full Softmax Fails & How Negative Sampling Fixes It:**

Computing the denominator $$\sum_{w' \in V} \exp(v_{w'}^T v_c)$$ across a vocabulary of $$V = 100,000+$$ words for every training pair is prohibitively slow ($$O(V)$$).

**Negative Sampling** converts multiclass prediction into $$1 + K$$ binary logistic regressions: push the true `(center, context)` pair score up while pushing $$K$$ randomly sampled "noise" words (drawn from $$P_n(w) \propto U(w)^{3/4}$$) down:

$$\mathcal{L}_{\text{SGNS}} = -\log \sigma(v_o^T v_c) - \sum_{k=1}^{K} \mathbb{E}_{w_k \sim P_n}\big[\log \sigma(-v_{w_k}^T v_c)\big]$$

This shrinks per-step cost from $$O(V)$$ to $$O(K)$$ (typically $$K = 5\text{–}20$$).

</details>

<details>

<summary>[AMAZON] When Removing Stop Words Hurts NLP Models</summary>

Standard NLP preprocessing tutorials often recommend stripping stop words (`not`, `no`, `for`, `to`, `more`). Give concrete scenarios where removing stop words actually degrades model performance.

**Answer**

Stop-word lists commonly contain **negations, prepositions, intensifiers, and pronouns** that carry critical semantic or syntactic signal:

1. **Sentiment Analysis & Negation Flipping:** Removing `"not"` or `"no"` turns `"not good at all"` into `"good"`, completely inverting the sentiment label.
2. **Search & Question Answering:** Queries like `"flights to London from Paris"` vs. `"flights from London to Paris"` or `"to be or not to be"` lose their entire relational meaning if function words are stripped.
3. **Pre-Trained Transformers (BERT / GPT):** Modern contextual language models rely on prepositions, articles, and punctuation to parse grammatical dependencies and attention boundaries; removing stop words corrupts input syntax and hurts accuracy.

*Rule of thumb:* Only drop stop words for classical bag-of-words topic modeling (e.g., LDA) or inverted-index memory reduction—and even then, exclude negation words (`no`, `not`, `never`, `nor`) from the stop list.

</details>

<details>

<summary>[OLX] TF-IDF + Logistic Regression vs. GBDTs for Text Classification</summary>

You extracted 50,000-dimensional sparse TF-IDF features for a text classification task. Would you choose Logistic Regression (or Linear SVM) or Gradient Boosted Decision Trees (XGBoost/LightGBM), and why?

**Answer**

**Logistic Regression / Linear SVM** is almost always the stronger, faster baseline for high-dimensional sparse TF-IDF vectors:

1. **High Dimensionality & Linear Separability:** With $$50,000+$$ sparse n-gram features, positive and negative documents are often nearly linearly separable in bag-of-words space. Regularized linear models (L2/L1 Logistic Regression) assign direct weights to thousands of informative tokens simultaneously in seconds.
2. **Why GBDTs Struggle on Raw Sparse TF-IDF:** Decision trees split greedily on **one single word feature per node**. A single token (e.g., `tfidf("refund") > 0.12`) appears in only a small fraction of documents, forcing trees to grow very deep or miss weak signal spread across thousands of correlated synonyms—while evaluating split thresholds across 50K columns is dramatically slower and more prone to overfitting.

*(When GBDTs shine on text: when you first compress text into **dense features**—such as pre-trained sentence embeddings, topic probabilities, or out-of-fold linear classifier probability scores—and combine them with tabular metadata like user tenure or price!)*

</details>

<details>

<summary>[META] Levenshtein Edit Distance with Dynamic Programming</summary>

Define Levenshtein edit distance, trace a small example (e.g., `"kitten"` to `"sitting"` or `"doctor"` to `"bottle"`), and implement it cleanly in Python with $$O(\min(m, n))$$ space.

**Answer**

**Levenshtein distance** is the minimum number of single-character edits (**insert**, **delete**, or **substitute**) needed to transform string `s1` (length $$m$$) into string `s2` (length $$n$$).

**Recurrence:** Let `dp[i][j]` be the edit distance between `s1[:i]` and `s2[:j]`:

$$\text{dp}[i][j] = \begin{cases} i & \text{if } j = 0 \\ j & \text{if } i = 0 \\ \text{dp}[i-1][j-1] & \text{if } s_1[i-1] = s_2[j-1] \\ 1 + \min\big(\text{dp}[i-1][j],\; \text{dp}[i][j-1],\; \text{dp}[i-1][j-1]\big) & \text{otherwise} \end{cases}$$

**Trace for `"doctor"` $$\to$$ `"bottle"`:**
`d` $$\to$$ `b` (sub, 1), `o` matches, `c` $$\to$$ `t` (sub, 2), `t` matches, `o` $$\to$$ `l` (sub, 3), `r` $$\to$$ `e` (sub, 4) $$\implies$$ distance = **4**.

```python
def levenshtein_distance(s1: str, s2: str) -> int:
    """Compute Levenshtein edit distance in O(mn) time and O(min(m, n)) space."""
    if len(s1) < len(s2):
        s1, s2 = s2, s1  # ensure s2 is shorter

    prev = list(range(len(s2) + 1))
    for i, c1 in enumerate(s1, start=1):
        curr = [i]
        for j, c2 in enumerate(s2, start=1):
            cost = 0 if c1 == c2 else 1
            curr.append(min(
                prev[j] + 1,      # delete from s1
                curr[j - 1] + 1,  # insert into s1
                prev[j - 1] + cost # match or substitute
            ))
        prev = curr
    return prev[-1]


print(levenshtein_distance("doctor", "bottle"))  # 4
print(levenshtein_distance("kitten", "sitting")) # 3
```

</details>
