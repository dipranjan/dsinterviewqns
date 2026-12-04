---
description: >-
  With the rise of Foundational Models, Vector Databases skyrocketed in
  popularity. Vector Database is also useful outside of a Large Language Model
  context.
---

# Vector Database

([Source](https://towardsdatascience.com/explaining-vector-databases-in-3-levels-of-difficulty-fc392e48ab78)) ([Source](https://www.linkedin.com/feed/update/urn:li:activity:7092611326891470849/))

The vector embedding takes a word or object and converts it into a bunch of numbers in a special way. This conversion is done in such a manner that similar words or objects end up having similar numbers in their embeddings. For instance, the embeddings of "cat" and "dog" would be close to each other because they share some similarities, both being animals. On the other hand, the embeddings of "cat" and "apple" would be far apart because they are very different things.

Vector embeddings help us understand relationships and similarities between different words or objects in a way that computers can easily handle and analyze. It's like giving words or objects a unique digital fingerprint, making them easier for computers to work with and compare. This concept is commonly used in natural language processing and various machine learning tasks.

The numerical representations enable us to apply mathematical calculations to objects, such as words, which are usually not suited for calculations. For example, the following calculation will not work unless you replace the words with their embeddings:

```
drink - food + hungry = thirsty
```

And because we are able to use the embeddings for calculations, we can also calculate the distances between a pair of embedded objects. The closer two embedded objects are to one another, the more similar they are.

### How does Vector Database work?

Vector databases are able to retrieve similar objects of a query quickly because they have already pre-calculated them. The underlying concept is called Approximate Nearest Neighbor (ANN) search, which uses different algorithms for indexing and calculating similarities.

As you can imagine, calculating the similarities between a query and every embedded object you have with a simple k-nearest neighbors (kNN) algorithm can become time-consuming when you have millions of embeddings. With ANN, you can trade in some accuracy in exchange for speed and retrieve the approximately most similar objects to a query.

**Indexing** — For this, a vector database **indexes** the vector embeddings. This step maps the vectors to a data structure that will enable faster searching. We will not go into the technical details of indexing algorithms, but if you are interested in further reading, you might want to start by looking up Hierarchical Navigable Small World (HNSW).

**Similarity Measures —** To find the nearest neighbors to the query from the indexed vectors, a vector database applies a similarity measure. Common similarity measures include cosine similarity, dot product, Euclidean distance, Manhattan distance, and Hamming distance.

### Database Operations

Let’s look into how one would interact with a Vector Database:

#### Writing/Updating Data

1. Choose a ML model to be used to generate Vector Embeddings.
2. Embed any type of information: text, images, audio, tabular. Choice of ML model used for embedding will depend on the type of data.
3. Get a Vector representation of your data by running it through the Embedding Model.
4. Store additional metadata together with the Vector Embedding. This data would later be used to pre-filter or post-filter ANN search results.
5. Vector DB indexes Vector Embedding and metadata separately. There are multiple methods that can be used for creating vector indexes, some of them: Random Projection, Product Quantization, Locality-sensitive Hashing.
6. Vector data is stored together with indexes for Vector Embeddings and metadata connected to the Embedded objects.

#### Reading Data

7. A query to be executed against a Vector Database will usually consist of two parts:

➡️ Data that will be used for ANN search. e.g. an image for which you want to find similar ones. ➡️ Metadata query to exclude Vectors that hold specific qualities known beforehand. E.g. given that you are looking for similar images of apartments - exclude apartments in a specific location.

8. You execute Metadata Query against the metadata index. It could be done before or after the ANN search procedure.
9. You embed the data into the Latent space with the same model that was used for writing the data to the Vector DB.
10. ANN search procedure is applied and a set of Vector embeddings are retrieved. Popular similarity measures for ANN search include: Cosine Similarity, Euclidean Distance, Dot Product.

Some popular Vector Databases: Qdrant, Pinecone, Weviate, Milvus, Faiss, Vespa.

<figure><img src="../.gitbook/assets/image (22).png" alt="Source"><figcaption><p>(<a href="https://www.linkedin.com/feed/update/urn:li:activity:7092611326891470849/">Source</a>)</p></figcaption></figure>

## Questions

<details>

<summary>[PINECONE] Designing an End-to-End RAG Pipeline</summary>

Walk through how you would design, evaluate, and debug an end-to-end Retrieval-Augmented Generation (RAG) system using a vector database.

**Answer**

**1. Offline Ingestion Pipeline:**

* **Extract & Clean:** Parse PDFs/HTML/Markdown while preserving tables, headings, and document hierarchy.
* **Chunk & Enrich:** Split documents into semantically coherent chunks with metadata (`source_id`, `updated_at`, `access_acl`, `section_title`).
* **Embed & Index:** Encode chunks using a strong embedding model and store vectors + metadata in a vector index (supporting **pre-filtering** for ACLs/permissions so unauthorized chunks are never retrieved).

**2. Online Query Pipeline:**

* **Query Understanding:** Optionally rewrite follow-up queries with conversation history or generate hypothetical/expanded queries (HyDE / multi-query).
* **Hybrid Retrieval:** Combine dense vector search + sparse lexical search (BM25) over top-$$K$$ candidates (e.g., $$K = 50\text{–}100$$).
* **Reranking:** Score the top-$$K$$ candidates with a **cross-encoder** and pass only the top-$$N$$ (e.g., $$N = 5\text{–}8$$) chunks into the LLM prompt.
* **Grounded Generation:** Prompt the LLM to answer strictly from the retrieved context and output inline citations.

**3. Decoupled Evaluation (The RAG Triad):**

Always debug **retrieval** and **generation** separately:

* **Context Recall / MRR@K:** Did the retriever actually fetch the ground-truth chunk? (If not, fix chunking, metadata filtering, or hybrid search.)
* **Context Precision:** Are the top-$$N$$ chunks mostly relevant signal rather than noise?
* **Faithfulness & Answer Relevance:** Did the generator stick to the retrieved context without hallucinating, and did it answer the user's question?

</details>

<details>

<summary>[OPENAI] Chunking Strategies and Overlap Trade-offs for RAG</summary>

Why does chunk size and chunk overlap matter so much in RAG? Compare fixed-size, recursive/structural, and semantic chunking strategies.

**Answer**

Chunking controls the **granularity–context trade-off** in vector retrieval:

* **Chunks too small (e.g., 50 tokens):** High vector specificity, but snippets lack surrounding context (missing subjects, table headers, or qualifiers), causing the LLM to misread facts.
* **Chunks too large (e.g., 2,000 tokens):** Embedding vectors average over multiple unrelated topics ("embedding dilution"), reducing cosine similarity to specific queries and wasting context window budget.

**Common Strategies:**

1. **Fixed-Size Character/Token Chunking with Overlap:** Simple (e.g., 512 tokens with 10–15% / 50–75 token overlap) so facts split across boundaries appear intact in at least one chunk.
2. **Recursive / Structure-Aware Chunking (Default Production Choice):** Splits hierarchically along Markdown headers, paragraphs, then sentences—and keeps tables or code blocks intact while prepending parent heading titles (`[Pricing > Refunds]`) to each chunk.
3. **Parent-Document / Small-to-Big Retrieval:** Index small child chunks (e.g., 150 tokens) for sharp embedding matching, but retrieve their larger parent section (e.g., 800 tokens) to give the LLM full context.

</details>

<details>

<summary>[COHERE] Bi-Encoder vs. Cross-Encoder Reranking</summary>

Compare bi-encoders and cross-encoders in semantic search. Why do production RAG systems pair a bi-encoder retriever with a cross-encoder reranker?

**Answer**

* **Bi-Encoder (Two-Tower):** Encodes the query $$q$$ and each document $$d$$ **independently** into fixed-size vectors $$u = f(q)$$ and $$v = f(d)$$, scoring relevance via cosine similarity or dot product: $$\text{sim}(u, v)$$.
  * *Pros:* All document embeddings can be precomputed offline; querying millions of vectors via ANN takes milliseconds.
  * *Cons:* No token-level cross-attention between query words and document words, limiting fine-grained nuance. *Example:* For the query `"flights not departing from Boston"`, a bi-encoder compresses `"not"`, `"departing"`, and `"Boston"` into one flat vector and easily matches `"flights departing from Boston"` with high cosine similarity, whereas a cross-encoder attends directly from `"not"` to `"departing"` and downranks it!
* **Cross-Encoder:** Concatenates `[CLS] query [SEP] document [SEP]` and runs full Transformer self-attention across all pairs of query and document tokens jointly, outputting a scalar relevance score.
  * *Pros:* Substantially higher ranking accuracy because every query token directly attends to every document token.
  * *Cons:* Cannot precompute document representations; running a Transformer forward pass over 1,000,000 documents per query is prohibitively slow.

**Two-Stage Architecture:** Use a fast **bi-encoder** (plus BM25) to recall the top 50–100 candidates in ~10 ms, then pass only those 50–100 `(query, chunk)` pairs in a single batched pass through a **cross-encoder reranker** (~30–80 ms) to surface the top 5–8 chunks for the LLM.

</details>

<details>

<summary>[ELASTIC] Hybrid Search (BM25 + Dense Vectors) and Reciprocal Rank Fusion</summary>

When do dense vector embeddings fail compared to BM25 lexical search, and how does Reciprocal Rank Fusion (RRF) combine both?

**Answer**

**Where Dense Embeddings Struggle:**

Dense semantic vectors excel at synonyms and paraphrasing (*"cancel subscription"* $$\leftrightarrow$$ *"end membership"*), but often underperform lexical search on:
* Exact identifiers, error codes, SKUs, and part numbers (e.g., `ERR_SSL_0x804` or `SKU-99412B`).
* Rare out-of-domain acronyms, proper nouns, and negated queries.

**Hybrid Search with RRF:**

Run **BM25** (sparse keyword scoring) and **ANN dense vector search** in parallel to get two ranked lists, then merge them without needing to calibrate incompatible score scales (BM25 scores are unbounded; cosine similarity is in $$[-1, 1]$$) using **Reciprocal Rank Fusion (RRF)**:

$$\text{RRF}(d) = \sum_{r \in \text{rankers}} \frac{1}{k + \text{rank}_r(d)}$$

where $$k = 60$$ is a standard smoothing constant.

* **Toy Example:** Document `D1` ranks #1 in BM25 and #10 in vector search; `D2` ranks #3 in both:
  * $$\text{RRF}(D_1) = \frac{1}{61} + \frac{1}{70} \approx 0.0307$$
  * $$\text{RRF}(D_2) = \frac{1}{63} + \frac{1}{63} \approx 0.0317$$
  * `D2` wins slightly because it scored consistently high across both modalities, while an item ranking #1 in exact SKU search still stays near the top!

</details>

<details>

<summary>[META] Approximate Nearest Neighbor (ANN) Indexing: HNSW vs. IVF-PQ</summary>

Compare HNSW (Hierarchical Navigable Small World) and IVF-PQ (Inverted File with Product Quantization) vector indexes in terms of recall, latency, and RAM footprint.

**Answer**

Exact k-NN scan is $$O(N \cdot d)$$, which becomes too slow at millions or billions of vectors. ANN indexes trade a tiny amount of recall for sub-linear latency:

1. **HNSW (Graph-Based Index):**
   * Builds a multi-layer proximity graph where upper layers have sparse long-range links (highway) and the bottom layer contains all vectors with dense local neighbors. Search greedily descends from coarse layers to the fine layer using beam size `efSearch`.
   * *Pros:* State-of-the-art **recall-vs-latency** (often 95–99% recall in single-digit milliseconds) and supports incremental inserts without full rebuilds.
   * *Cons:* High **RAM usage**, since all full-precision vectors plus multi-layer adjacency lists (`M` edges per node) typically live in memory.
2. **IVF-PQ (Partitioning + Compression):**
   * **IVF:** Clusters vectors into $$K$$ Voronoi cells (via k-means) and searches only the nearest `nprobe` centroids at query time.
   * **PQ (Product Quantization):** Splits each $$d$$-dimensional vector into $$m$$ sub-vectors and quantizes each sub-vector to a 1-byte centroid ID (codebook of 256). *Memory Example:* A 1536-D FP32 vector takes $$1536 \times 4 = 6{,}144$$ bytes raw; splitting into $$m = 96$$ sub-vectors of 16 dims each shrinks it to just **96 bytes**—a **64x memory reduction**!
   * *Pros:* Dramatically **lower memory footprint**, ideal for billion-scale or RAM-constrained workloads.
   * *Cons:* Quantization introduces approximation error (lower recall unless paired with rescoring raw vectors from disk/NVMe).

</details>
