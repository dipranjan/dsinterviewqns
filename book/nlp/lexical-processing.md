---
description: Learn NLP lexical processing for interviews: Zipf's law, tokenization, stemming, lemmatization, stop words, TF-IDF, and phonetic Soundex matching.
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
