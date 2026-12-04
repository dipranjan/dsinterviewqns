---
description: >-
  An overview of large language models (LLMs), covering LLM prompting, LLM
  fine-tuning, and LLM application development.
---

# LLMs

{% hint style="info" %}
Check out these 2 brilliant resources [Source](https://www.kaggle.com/code/abireltaief/contemporary-large-language-models-llms) (more accessible) [Source](https://eugeneyan.com/writing/llm-patterns/)(detailed)
{% endhint %}

Large language models (LLMs) are AI models that are intended to comprehend and generate human language, code, and much more. They are typically derived from the Transformer architecture. This architecture was introduced by a team at Google Brain in 2017. Attention, transfer learning, and scaling up neural networks are the main principles that lay the groundwork for Transformers to flourish.

### Pretrained LLMs: Efficiency  <a href="#2.-pretrained-llms-efficiency" id="2.-pretrained-llms-efficiency"></a>

Pretrained LLMs, such as OpenAI's GPT-4 and GPT-3, Meta's LLaMA, Google's PaLM, Flacon, etc., are models with sizes of billions of parameters, and for some, the size exceeds 50 billion or even 100 billion parameters. This means we need a large memory capacity to train such models : tens of thousands of gigabytes. This is quite expensive and requires access to hundreds of GPUs (+ high carbon footprint).

Recent research studies have looked at the relationship between **model size** (number of parameters), **the dataset size** used to train the LLM model, and its **performance**. Is it true that the performance will be enhanced by increasing model parameters? How big is the dataset, exactly? What happens if the dataset size used to train the LLM is increased? What is the ideal ratio between these two key elements?

A team of academics from DeepMind conducted in-depth research on the performance of large language models with various model sizes (number of parameters) and training dataset sizes. The results were published in the paper "Training Compute-Optimal Large Language Models" in 2022 . The ideal model produced by the author's work is called "Chinchilla".

**The most important key lesson** from the Chinchilla research is that the best size of the training dataset for a given LLM model is about 20 times larger than the model's parameters number. The ideal training dataset (for the best compute optimal model Chinchilla) has 1.4 trillion tokens for 70 billion parameters, as depicted in Table-2, above.

**Important finding:**\
Just one year after the publication of the Chinchilla Paper, Meta AI makes available its state-of-the-art large language model, LLaMA-65B. This model was trained using a dataset that was roughly 1.4 trillion tokens in size, which is similar to Chinchilla's suggested number.

### Prompt Engineering

Sometimes using these state-of-the-art pretrained LLMs for inference leads to undesirable results right away. To get the model to behave in the desired manner, we might need to make multiple revisions to the language or format of our prompt. The process of creating and enhancing the prompt is referred to as prompt engineering.

#### Basic Methods: Zero-shot, one-shot & few-shot prompting

* **Zero-shot prompting:**

Zero-shot prompting refers to giving the model a prompt (task) that isn't part of the training data but can nonetheless lead to the desired output. For example, in the case of sentiment analysis, we are aware that the ideal method for classifying reviews is to train a machine learning model on labeled data in order to obtain the appropriate result for an as-yet-unseen review in inference. However, LLMs are not trained in this way or to perform this task, but if we ask them to perform classification tasks, they can still deliver the desired results. Here's an example of Zero-shot prompting:

> Classify this review:\
> I love red apples\
> Sentiment:

* **One-shot prompting & few-shot prompting**

Performance can be enhanced by one-shot prompting, where we can guide the LLM with an example of the desired behavior within the prompt.

> Classify this review:\
> I love red apples\
> Sentiment: positive
>
> Classify this review\
> I adore vegetables\
> Sentiment :

Sometimes providing one example is not enough. For the example of sentiment analysis, we can provide a prompt with two examples (or more): one positive and the other negative. This is few-shot prompting.

**Important finding**\
According to a study that was released in 2020, "Language Models are Few-Shot Learners", most large language models are quite good at inference with few-shot prompting. This paper examines the potential of few-shot prompting in LLMs.

#### Chain of Thought (CoT) <a href="#3.2-chain-of-thought-cot" id="3.2-chain-of-thought-cot"></a>

A prompting method used to assist LLMs in reasoning is Chain of Thought. Making the model think more like a human by breaking the task down into steps is one tactic that has shown some promise. When you use examples for one-shot or few-shot inference, it works by incorporating a number of intermediate reasoning steps.

The example below, which is derived from the paper "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models,2023", published by researchers at Google, demonstrates how the LLM's behavior was completely changed when a standard one-shot prompt (simply giving the answer) was replaced with a chain of thought prompt by including the reasoning steps that solve the problem. This helped the LLM succeed by implicitly asking him to mimic human behavior.

![Standard one-shot prompting vs Chain of Thought .Source: Chain-of-Thought Prompting Elicits Reasoning in Large Language Models,2023](https://imgur.com/ZF7jBfK.png)

#### Reasoning & Acting (ReAct)

ReAct was created by researchers from Google and Princeton, in 2022. It was proposed in the paper "ReAct: Synergizing Reasoning and Acting in Language Models, 2022". It is a cutting-edge prompting technique that is being used by frameworks that communicate with LLMs, such as LangChain. It is an iterative process that requires calling the LLM to get a **"thought"** and an **"action"** (trying to solve the task asked by the user). This action would be executed by accessing external sources via an implemented tool that communicates between the LLM, the user App (where you write the prompt), and the real world (external data from the web, for example, or external APIs). It's usual to refer to this intermediary tool as a technology implemented in the **orchestration library**. The outcome of this first action is called **"observation"**. The ensemble of the first thought, the first action, and the first observation will construct the context for the second LLM's iteration (call). As a matter of fact, depending on this context (Thought1 + Action1 + Observation1), the LLM will generate a second thought and a second action trying to solve the task (asked by the user), then it executes this newly generated second action using the orchestration tool to collect a second observation. If the problem (task) is not resolved by this second observation, the process of coming up with thoughts and actions (and carrying them out) will go on until the problem (the task) is resolved.

As you have certainly noticed, ReAct is a technique based on the capacity of human intelligence to integrate verbal reasoning with task-oriented actions (exactly mimicking human behavior when solving a problem).

Here is an example that was taken from the original paper that introduced the ReAct paradigm, published in 2022 (mentioned above).

![An example of how ReAct prompts the LLM through thoughts and actions and how it makes decisions about the manner of interacting with external data to collect observations](https://imgur.com/UQHxeic.png)

### Fine-tuning LLMs: Low-rank Adaptation LoRA <a href="#4.-fine-tuning-llms-low-rank-adaptation-lora" id="4.-fine-tuning-llms-low-rank-adaptation-lora"></a>

When creating an LLM-powered app, working with pre-trained LLMs can help us save a lot of time. However, if our target area employs uncommon terminology, we might find it necessary to fine-tune LLMs based on specialized data. For instance, if we have to create a medical app powered by LLMs, typically, medical terminology uses many rare phrases to describe medical diseases and procedures that may not be regularly found in the training datasets (web scrapes and book texts) used to train LLMs. Thus, fine-tuning LLMs with specialized data will result in better models for our LLM-powered apps.

A group of methods known as **parameter-efficient fine tuning** trains only a limited subset of task-specific layers and parameters while maintaining most of the weights of the original LLM (or even all the original weights with LoRa). Since all or the majority of the pre-trained weights remain constant, these methods exhibit greater resistance against the well-known catastrophic forgetting phenomenon, which happens when a fully finetuned LLM loses its primary capabilities after updating its weights. There are several parameter-efficient fine-tuning methods.

**How does Low-rank Adaptation (LoRA) work?**

LoRa simply adds a minimal number of new parameters and fine-tunes them, leaving the existing original model weights untouched (frozen). LoRa injects two low rank decomposition matrices. These two new small matrices should be designed with dimensions such that the resulting matrix (their multiplication) has the same dimensions as the original weights matrix. Then, as previously stated, we just train these two low-rank matrices on the new data (the new task) while maintaining the original weights of the LLM frozen.

For inference, these two trained low-rank matrices are multiplied in order to produce a matrix with the same dimensions as the frozen weights. After that, we add this to the initial weights and update the model to reflect these new values (the sum of the original weights and the new trained weights). This is the LoRA-fine-tuned model that can complete our particular task. Depending on our new task and data, we can train as many LoRA matrices as we need: all we have to do is add these updated weights to the initial frozen weights each time and run the inference with the new model.

The new LoRa variant **QLoRA**, which is LoRa fine-tuning method but based on quantization, is introduced in the paper "QLoRA: Efficient Finetuning of Quantized LLMs", which was just released (May 2023). Quantization transforms the model's weights to a lower precision representation.

The authors named their best QLoRa fine-tuned model **Guanaco**. On the Vicuna benchmark, "it exceeds all prior available models, achieving 99.3% of ChatGPT's performance level with only 24 hours of fine-tuning on a single GPU." (this sentence was taken from the paper). Impressive findings.\
QLoRA is definitely the most effective way to fine-tune large language models on a single GPU.

### Fine-tuning LLMs with Human Feedback (RLHF)  <a href="#5.-fine-tuning-llms-with-human-feedback-rlhf" id="5.-fine-tuning-llms-with-human-feedback-rlhf"></a>

Making LLMs function in accordance with human preferences is the goal of the process known as "fine-tuning LLMs with Human Feedback". For example, we want LLMs to behave as helpful, harmless, and honest assistants. These three values harmlessness-helpfulness-honesty, are the key ones cited in most research articles when discussing fine-tuning with human feedback. As an illustration, the authors of the paper "Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback, 2022" \[10], discuss these 3 criteria and refer to them by the acronym "HHH".

Naturally, we may specify additional values that we want the LLMs to adhere to, in order to conform to human preferences (ensuring that the LLM generates completions that maximize or minimize any criteria set out by us). As an illustration, I would like the LLM to be particularly tolerant (not prejudiced or racist).

Reinforcement learning from human feedback (RLHF) is the most popular method for fine-tuning LLMs with human feedback.

**RLHF** is a process for fine-tuning LLMs to match human preferences. It is an iterative process (like other tuning processes). There are two central components in this process: the **reward model** and the **reinforcement learning algorithm**. The reward model outputs a reward value to the completions generated by the LLM and passes this value to the RL algorithm, which will iteratively adjust the weights of the LLM to maximize the reward obtained from human feedback, pushing the LLM to produce texts that are more aligned with the criteria we defined (for example, tolerance).

**How does RLH really work?**

* 1st step: Construct a dataset of many prompts and completions (generated by the LLM we want to fine-tune with RLHF).
* 2nd step: We collect feedback from humans labers that will score these completions according to the criterion we defined, let's say, tolerance, by classifying them as tolerant or non-tolerant (racist) generated texts. In fact, this step is more complicated (not straightforward, assigning many labers for each completion, etc.), and it is actually time-consuming and very expensive. At the end of this step, we get the dataset that will be used to build the reward model (one of the central components of the RLHF process), which will replace the human labers in the fine-tuning stage.
* 3rd step: Building the reward model (using a supervised learning model: a classifier).
* 4th step: The reinforcement learning finetuning process begins by passing prompts to the LLM, which generates completions. The reward model assigns a reward value to the completions (high for more tolerant text or low for less tolerant text). Then, it passes this value to the RL algorithm, which will update the weights of the LLM, pushing it to generate more aligned text with the criterion defined (tolerance in this case) to maximize the reward obtained from the reward model. This is a single iteration.
* 5th step : Step 4 will be repeated in an iterative manner, updating the weights of the LLM model at each iteration, until reaching a threshold already defined (for the criterion or number of iterations).

The final version of the fine-tuned LLM with Human feedback (using RL) is called **human-aligned LLM**: It is our ultimate goal to ensure that our LLM behaves in an aligned manner in deployment!

There are several different RL algorithms that can be used in the RLHF process. The most common one is proximal policy optimization (PPO).

Here is an illustration of the main steps of fine-tuning an LLM with human feedback using RL, derived from the paper "Learning to summarize from human feedback, 2022" \[12]

![Steps of fine-tuning an LLM with human feedback using RL (RLHF)Source: Learning to summarize from human feedback, 2022](https://imgur.com/OYGkdpn.png)

### Augmenting LLMs to create LLM-powered Apps : RAG <a href="#6.-augmenting-llms-to-create-llm-powered-apps-rag" id="6.-augmenting-llms-to-create-llm-powered-apps-rag"></a>

Regularly retraining LLMs with new data is ineffective as a solution. The significant carbon footprint caused by the enormous number of GPUs running continuously will make it not only incredibly expensive but also a burden for the environment and the planet.\
Implementing technologies that give LLMs access to external data during inference time is a more flexible and affordable technique to get around knowledge cutoffs. The best example of this, is **RAG** framework: **Retrieval Augmented Generation.**

Actually, RAG is a framework for **creating LLM-powered apps** that use outside data sources and get beyond the LLM's drawbacks, like information that is missing from the pre-training phase, known in some publications as the knowledge cutoff phenomenon. But not only that, RAG also gives access to external APIs and even confidential information kept in the private databases of companies and organizations (to restrict the access just to them). This is made possible through an orchestration library. This layer has the potential to enable certain potent technologies that will enhance LLM's performance.\
Simply said, RAG is an excellent approach to assist the LLM model in updating and broadening its view of the world !

RAG has many implementations, varying in complexity from simple to complicated. LangChain is one popular RAG implementation. The advanced prompting strategies, like ReAct, that I mentioned in paragraph-3, are effectively implemented in LangChain.

I'll be talking about the straightforward general architecture of RAG framework, that was suggested in the paper "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks, 2021" \[13], One of the earliest papers published about RAG.

The **retriever** is the main component of this architecture. It is a combination of a query encoder and an external data source.

**How does it work ?**

* 1st step: The encoder takes the user's prompt and converts it into a format that the external data source (which could be a database, for example) can use. In the paper, it is a vector store (vector stores allow for a quick and effective similarity-based search and are also a good data format for the LLMs because they use the same format to generate text).
* 2nd step: Then, it searches for relevant information, in the external sources, that matches the query (the encoded user's prompt).
* 3rd step: When appropriate information is discovered in the external sources, the retriever adds the new data to the initial prompt.
* 4th: The new enhanced prompt (the original prompt + new extracted information) is passed to the LLM, which generates the final output (completion) for the user.

This general diagram (Figure-4, below) is an illustration of the straightforward architecture of the Retrieval Augmented Generation framework (RAG).

![Retrieval Augmented Generation framework (RAG)Source](https://imgur.com/yg8qK0p.jpg)

### Caching: To reduce latency and cost

Caching is a technique to store data that has been previously retrieved or computed. This way, future requests for the same data can be served faster. In the space of serving LLM generations, the popularized approach is to cache the LLM response keyed on the embedding of the input request. Then, for each new request, if a semantically similar request is received, we can serve the cached response.

For some practitioners, this sounds like “[a disaster waiting to happen.](https://twitter.com/HanchungLee/status/1681146845186363392)”

Caching can significantly reduce latency for responses that have been served before. In addition, by eliminating the need to compute a response for the same input again and again, we can reduce the number of LLM requests and thus save cost. Also, there are certain use cases that do not support latency on the order of seconds. Thus, pre-computing and caching may be the only way to serve those use cases.

An example of caching for LLMs is [GPTCache](https://github.com/zilliztech/GPTCache).

![Overview of GPTCache](https://eugeneyan.com/assets/gptcache.jpg)

When a new request is received:

* Embedding generator: This embeds the request via various models such as OpenAI’s `text-embedding-ada-002`, FastText, Sentence Transformers, and more.
* Similarity evaluator: This computes the similarity of the request via the vector store and then provides a distance metric. The vector store can either be local (FAISS, Hnswlib) or cloud-based. It can also compute similarity via a model.
* Cache storage: If the request is similar, the cached response is fetched and served.
* LLM: If the request isn’t similar enough, it gets passed to the LLM which then generates the result. Finally, the response is served and cached for future use.

Redis also shared a [similar example](https://www.youtube.com/live/9VgpXcfJYvw?feature=share\&t=1517), mentioning that some teams go as far as precomputing all the queries they anticipate receiving. Then, they set a similarity threshold on which queries are similar enough to warrant a cached response.

### Guardrails: To ensure output quality

In the context of LLMs, guardrails validate the output of LLMs, ensuring that the output doesn’t just sound good but is also syntactically correct, factual, and free from harmful content. It also includes guarding against adversarial input.

#### Why guardrails?

First, they help ensure that model outputs are reliable and consistent enough to use in production. For example, we may require output to be in a specific JSON schema so that it’s machine-readable, or we need code generated to be executable. Guardrails can help with such syntactic validation.

Second, they provide an additional layer of safety and maintain quality control over an LLM’s output. For example, to verify if the content generated is appropriate for serving, we may want to check that the output isn’t harmful, verify it for factual accuracy, or ensure coherence with the context provided.

There are many approaches to setting up guardrails, check the second source mentioned in the beginning of this page incase you are interested in learning more.

## Questions

<details>

<summary>[OPENAI] Pre-Training vs. SFT vs. Alignment (RLHF & DPO)</summary>

Explain the three major stages of training a modern chat Large Language Model: pre-training, supervised fine-tuning (SFT), and preference alignment (RLHF / DPO). Why is pre-training alone insufficient for an assistant?

**Answer**

1. **Pre-Training (Self-Supervised Next-Token Prediction):**
   * Trained on trillions of raw tokens to minimize cross-entropy loss over the next token:

$$\mathcal{L}_{\text{PT}}(\theta) = -\sum_{t=1}^{T} \log P_\theta(x_t \mid x_{<t})$$

   * **Why it is not enough:** A pre-trained base model learns world knowledge and language fluency, but its objective is simply to *complete* documents—not follow instructions. Prompted with `"Explain gravity to a 5-year-old"`, a base model might append `"Explain gravity to a 10-year-old"` like an exam worksheet.
2. **Supervised Fine-Tuning (SFT):**
   * Trained on curated `(instruction, high-quality response)` pairs using the same cross-entropy loss, typically masked so loss is computed only on assistant tokens.
   * **Role:** Teaches instruction following, formatting, and conversational structure without needing massive compute.
3. **Preference Alignment (RLHF vs. DPO):**
   * **RLHF (PPO):** Collects pairwise human preferences $$(y_w \succ y_l \mid x)$$, trains a Bradley-Terry reward model $$r_\phi(x, y)$$, and optimizes the policy $$\pi_\theta$$ with a KL-divergence penalty toward the SFT reference model $$\pi_{\text{ref}}$$ to prevent reward hacking:

$$\max_{\theta} \mathbb{E}_{x, y \sim \pi_\theta}\big[r_\phi(x, y)\big] - \beta \, D_{\text{KL}}\big(\pi_\theta(\cdot \mid x) \,\|\, \pi_{\text{ref}}(\cdot \mid x)\big)$$

   * **DPO (Direct Preference Optimization):** Eliminates the separate reward model and RL loop by reparameterizing the optimal KL-constrained reward directly in terms of $$\pi_\theta$$ and $$\pi_{\text{ref}}$$, yielding a simple binary-classification-like objective over chosen vs. rejected completions:

$$\mathcal{L}_{\text{DPO}}(\theta) = -\mathbb{E}_{(x, y_w, y_l)}\left[\log \sigma\left(\beta \log \frac{\pi_\theta(y_w \mid x)}{\pi_{\text{ref}}(y_w \mid x)} - \beta \log \frac{\pi_\theta(y_l \mid x)}{\pi_{\text{ref}}(y_l \mid x)}\right)\right]$$

*Concrete Example:* Given prompt `"Write a concise SQL query for top 3 products"`, **Pre-training** might append `"Solution: ... Exercise 2: ..."`; **SFT** teaches it to answer with one clean SQL query; **RLHF/DPO** teaches it to prefer a clean `DENSE_RANK()` CTE ($$y_w$$) over a verbose, slow subquery ($$y_l$$).

</details>

<details>

<summary>[NVIDIA] KV Cache in Autoregressive LLM Inference</summary>

What is the KV cache in Transformer decoding, why does it speed up autoregressive generation, and how do you compute its memory footprint?

**Answer**

During autoregressive generation, each new token attends to **all** previous tokens via causal self-attention. Without caching, generating token $$t$$ would recompute Key ($$K$$) and Value ($$V$$) projections for tokens $$1, \dots, t-1$$ at every step, making total generation cost $$O(T^2)$$ in sequence length (and redundant matrix multiplications per token).

**How KV Caching Works:**

* Since causal masking prevents earlier tokens from attending to future tokens, the $$K$$ and $$V$$ vectors for tokens $$1, \dots, t-1$$ **never change** once computed.
* We store them in GPU HBM (`[batch, num_layers, num_kv_heads, seq_len, head_dim]`), so at decoding step $$t$$ we project **only the single new token** into $$q_t, k_t, v_t$$, append $$k_t, v_t$$ to the cache, and attend $$q_t$$ over the cached keys/values. This reduces per-step compute from $$O(t \cdot d^2)$$ to $$O(t \cdot d)$$, turning decoding from compute-bound into **memory-bandwidth-bound**.

**Memory Footprint Formula:**

$$\text{KV Cache Bytes} = 2 \times B \times L \times n_{\text{kv}} \times d_h \times S \times \text{bytes\_per\_elem}$$

where $$2$$ accounts for K and V, $$B$$ is batch size, $$L$$ is layers, $$n_{\text{kv}}$$ is KV heads, $$d_h$$ is head dimension, and $$S$$ is sequence length.

* **Numerical Example:** For a 70B-style model with $$L = 80$$ layers, $$d_{\text{model}} = 8192$$, standard Multi-Head Attention ($$n_{\text{kv}} = 64, d_h = 128$$) in FP16 (2 bytes) at $$S = 4096$$ and $$B = 1$$:
  $$2 \times 1 \times 80 \times 64 \times 128 \times 4096 \times 2 \approx 10.7\text{ GB}$$ for **one** request!
* **How Modern LLMs Shrink KV Cache:** Grouped-Query Attention (**GQA**) or Multi-Query Attention (**MQA**) shares KV heads across query heads (e.g., $$n_{\text{kv}} = 8$$ cuts the 10.7 GB down by $$8\times$$ to ~1.34 GB), alongside **PagedAttention** (eliminating fragmentation) and FP8/INT8 KV cache quantization.

</details>

<details>

<summary>[ANTHROPIC] Decoding Strategies: Temperature, Top-k, Top-p, and Beam Search</summary>

Compare greedy decoding, beam search, temperature scaling, top-k sampling, and top-p (nucleus) sampling for LLM text generation. When would you choose each?

**Answer**

Given logits $$z_i$$ for vocabulary token $$i$$, softmax converts logits to probabilities with **temperature** $$T > 0$$:

$$P(x_i) = \frac{\exp(z_i / T)}{\sum_j \exp(z_j / T)}$$

* **Temperature ($$T$$):**
  * $$T \to 0$$ sharpens the distribution toward $$\arg\max$$ (deterministic, high precision, repetitive).
  * $$T = 1$$ preserves the trained distribution; $$T > 1$$ flattens probabilities, increasing creativity and hallucination risk.
* **Greedy Decoding:** Picks $$\arg\max_i P(x_i)$$ at every step. Fast and deterministic, ideal for structured JSON/SQL extraction or math verification, but can miss higher-probability sequences and loop on open-ended text.
* **Beam Search:** Maintains the top $$B$$ highest cumulative log-probability sequences at each step. Great for **translation** and **speech recognition** where exact fidelity matters, but in open-ended generation it tends to produce generic, overly safe, repetitive text.
* **Top-$$k$$ Sampling:** Truncates to the $$k$$ highest-probability tokens and renormalizes. Simple, but a fixed $$k$$ is too narrow when the true distribution is flat (e.g., brainstorming story openings) and too wide when one token should dominate (e.g., completing `"San ___"` → `"Francisco"`), letting noisy tail tokens slip through.
* **Top-$$p$$ (Nucleus) Sampling:** Selects the smallest set of top tokens whose cumulative probability exceeds $$p$$ (e.g., $$p = 0.9$$). Dynamically adapts the candidate pool size: picks 1–2 tokens when the model is confident and dozens when uncertainty is high.

**Practical Rule of Thumb:** Use $$T = 0$$ (greedy) for deterministic coding, extraction, and grading; use $$T \in [0.6, 0.8]$$ with `top_p = 0.9` for creative writing or conversational diversity.

</details>

<details>

<summary>[GOOGLE] Hallucinations in LLMs: Root Causes and Mitigation</summary>

Why do Large Language Models hallucinate plausible-sounding but factually false statements, and what systematic techniques reduce hallucinations in production?

**Answer**

**Root Causes:**

1. **Generative Objective Mismatch:** Pre-training rewards predicting fluent, likely next tokens rather than calibrated truth or saying *"I don't know."*
2. **Parametric Knowledge Gaps & Staleness:** Rare facts or post-cutoff events are weakly compressed in weights, causing the model to interpolate plausible patterns.
3. **Exposure Bias & Snowballing:** During autoregressive decoding, one fabricated early token shifts the conditional distribution so subsequent tokens stay self-consistent with the error. *Example:* If an LLM accidentally starts citing *"In the 2019 paper by Smith et al..."* when no such paper exists, the next tokens auto-complete a fake journal name, volume, and DOI to stay grammatically consistent with the opening!
4. **Sycophancy:** RLHF human raters often prefer confident, agreeable answers over cautious refusals.

**Production Mitigation Stack:**

* **Grounding via RAG:** Retrieve authoritative documents at inference time and instruct the model to cite verbatim chunk IDs and abstain when context is missing.
* **Post-Training Calibration & Abstention:** Fine-tune on unanswerable prompts so the model learns explicit refusal boundaries, and train with truthfulness preference pairs (RLHF/DPO).
* **Decoding & Verification Controls:** Lower temperature ($$T \le 0.2$$) for factual tasks, enforce structured schemas, or run **self-consistency / NLI-based claim verification** against retrieved evidence before returning responses to users.

</details>

<details>

<summary>[META] LoRA and QLoRA: Parameter Math and Inference Overhead</summary>

How do LoRA (Low-Rank Adaptation) and QLoRA reduce GPU memory during LLM fine-tuning? Calculate the trainable parameter count for a concrete matrix, and explain whether LoRA adds inference latency.

**Answer**

**Core Mechanism:** Instead of updating a dense weight matrix $$W_0 \in \mathbb{R}^{d \times k}$$, LoRA freezes $$W_0$$ and learns a low-rank residual update parameterized by two small matrices $$B \in \mathbb{R}^{d \times r}$$ and $$A \in \mathbb{R}^{r \times k}$$ with rank $$r \ll \min(d, k)$$:

$$h = W_0 x + \frac{\alpha}{r} B A x$$

where $$A$$ is initialized with Gaussian noise and $$B = 0$$ so $$\Delta W = BA = 0$$ at step 0.

**Parameter Count Example:**

Suppose $$W_0$$ is a $$4096 \times 4096$$ attention projection ($$16,777,216$$ parameters) and we use rank $$r = 16$$:

$$\text{LoRA params} = (d \times r) + (r \times k) = (4096 \times 16) + (16 \times 4096) = 131,072$$

That is only **0.78%** of the original parameters! Because optimizer states (AdamW stores FP32 momentum and variance = 8–12 bytes per trainable parameter) dominate training memory, reducing trainable parameters by ~100x dramatically cuts VRAM.

**How QLoRA Goes Further:**

QLoRA quantizes the frozen base weights $$W_0$$ to **4-bit NormalFloat (NF4)** with **double quantization** (quantizing the quantization constants) and **paged optimizers** (offloading optimizer spikes to CPU RAM), while performing forward/backward computations in BF16—enabling 65B–70B fine-tuning on a single 48 GB GPU.

**Inference Latency:**

* **Zero overhead for single-adapter serving:** After training, merge $$W_{\text{merged}} = W_0 + \frac{\alpha}{r} B A$$ once offline so inference runs identically to the base model.
* **Multi-tenant serving:** Keep $$W_0$$ shared in VRAM and dynamically compute $$BA x$$ per request for different customer adapters with minimal extra FLOPs.

</details>

<details>

<summary>[COHERE] Evaluating LLMs: Perplexity, Benchmarks, and LLM-as-a-Judge Pitfalls</summary>

How do you evaluate an LLM system end-to-end? Explain perplexity, static benchmarks, and the biases of LLM-as-a-Judge (along with how to mitigate them).

**Answer**

No single metric captures LLM quality; strong evaluation combines intrinsic, task-specific, and human/judge evaluations:

1. **Perplexity (Intrinsic Language Modeling):** Measures how surprised the model is by a held-out sequence $$X = (x_1, \dots, x_T)$$:

$$\text{PPL}(X) = \exp\left(-\frac{1}{T}\sum_{t=1}^{T} \log P_\theta(x_t \mid x_{<t})\right)$$

* **Intuition & Numerical Example:** Think of perplexity as the model's **"effective branching factor"** while reading text. If a model assigns probability $$P = 0.25$$ on average to each next token, its perplexity is $$\exp(-\ln 0.25) = 4.0$$—meaning it is roughly as uncertain at each token as choosing uniformly among 4 candidates.
* *Limitation:* Lower perplexity does not guarantee better instruction following, factual accuracy, or safety, and perplexity cannot be compared directly across models with different tokenizers.
2. **Task-Specific & Deterministic Metrics:** Unit-test pass@k for code generation, exact-match/F1 for extraction, and RAG faithfulness/context-recall checks for grounded Q&A.
3. **Static Benchmarks (MMLU, GSM8K, HumanEval):** Useful for regression checks, but vulnerable to **data contamination** (test sets leaking into web-scale pre-training corpora).
4. **LLM-as-a-Judge & Its Biases:** Using a strong model to grade outputs scales well and correlates with human preference, but suffers from:
   * **Position bias:** Preferring whichever answer appears first (or second) in pairwise comparisons. *Fix:* Swap A/B positions and average or require agreement in both orders.
   * **Verbosity bias:** Favoring longer, formatted responses over concise correct ones. *Fix:* Explicit rubric length-neutrality instructions and reference answers.
   * **Self-enhancement bias:** Models rating outputs from their own model family higher. *Fix:* Calibrate against a golden human-labeled validation set (measuring Cohen's $$\kappa$$ or Spearman correlation) and use diverse judge models.

</details>

<details>

<summary>[OPENAI] Long Context, Lost-in-the-Middle, and FlashAttention</summary>

Why does standard Transformer self-attention struggle with long contexts, what is the "Lost in the Middle" phenomenon, and how does FlashAttention accelerate long-context attention without approximation?

**Answer**

1. **Quadratic Bottleneck:** Standard self-attention computes $$S = QK^T / \sqrt{d_k} \in \mathbb{R}^{T \times T}$$, requiring $$O(T^2)$$ FLOPs and $$O(T^2)$$ GPU HBM memory to materialize the attention matrix. At $$T = 128\text{K}$$, a single FP16 attention matrix per head would exceed 32 GB.
2. **Lost in the Middle:** Empirical evaluations show LLMs retrieve facts accurately when relevant information appears at the **beginning** (primacy) or **end** (recency) of a long prompt, while accuracy drops sharply when key evidence is buried in the middle—driven by positional encoding decay and attention sink effects. *(For example, placing the winning answer chunk at position 1 or 20 out of 20 retrieved RAG documents can yield ~75% accuracy, while placing that exact same chunk at position 10 drops accuracy toward ~55%!)*
3. **How FlashAttention Solves the Memory Bottleneck (Exact Attention):**
   * FlashAttention does **not** approximate attention; it computes the **exact** same output mathematically while avoiding ever writing the $$T \times T$$ attention matrix to slow GPU HBM.
   * Using **tiling** and **online softmax** (maintaining running row-wise max $$m(x)$$ and normalization sum $$\ell(x)$$ across blocks), it loads small tiles of $$Q, K, V$$ into fast on-chip **SRAM**, computes attention block-by-block, and writes only the final output $$O$$ back to HBM.
   * This reduces attention memory from $$O(T^2)$$ to $$O(T)$$ and cuts HBM memory-IO traffic dramatically, yielding $$2\times\text{–}4\times$$ wall-clock speedups.

</details>

<details>

<summary>[GOOGLE] Speculative Decoding for Faster LLM Serving</summary>

How does speculative decoding speed up autoregressive LLM inference without changing the output distribution?

**Answer**

Autoregressive decoding with a large target model $$M_q$$ is **memory-bandwidth-bound**: generating 1 token requires loading billions of model weights from HBM for a single vector operation, leaving GPU Tensor Cores underutilized. Verifying $$K$$ tokens in parallel, however, takes nearly the same wall-clock time as generating 1 token!

**Algorithm (Draft-Then-Verify):**

1. **Draft:** A fast, small draft model $$M_p$$ (e.g., a 1B model or EAGLE head) autoregressively proposes $$\gamma$$ candidate tokens $$x_1, \dots, x_\gamma$$ along with probabilities $$p(x_i)$$.
2. **Parallel Verify:** The large target model $$M_q$$ runs **one** single forward pass over the prefix plus all $$\gamma$$ draft tokens simultaneously, yielding $$q(x_1), \dots, q(x_{\gamma+1})$$.
3. **Exact Rejection Sampling:** For each position $$i = 1, \dots, \gamma$$ sequentially:
   * If $$q(x_i) \ge p(x_i)$$, **accept** $$x_i$$.
   * Otherwise, accept $$x_i$$ with probability $$\frac{q(x_i)}{p(x_i)}$$. Upon first rejection at step $$i$$, sample a corrected token from the normalized residual distribution $$\text{norm}(\max(0, q(x) - p(x)))$$ and discard remaining draft tokens.
   * If all $$\gamma$$ tokens are accepted, also sample bonus token $$x_{\gamma+1} \sim q$$.

Because this rejection-sampling scheme guarantees the **exact** marginal distribution of $$M_q$$, speculative decoding is completely lossless while achieving $$2\times\text{–}3\times$$ lower latency when draft acceptance rates are high (e.g., code completion and RAG summarization).

</details>

<details>

<summary>[ANTHROPIC] Function Calling, Structured Outputs, and Tool Use</summary>

How do function calling (tool use) and constrained structured outputs work in LLM applications, and what failure modes must you guard against in production?

**Answer**

**How Tool Use Works:**

1. The application passes JSON Schema tool definitions (`name`, `description`, `parameters`) inside the prompt/system context.
2. Rather than executing anything itself, the LLM decides whether to answer directly or emit a structured tool-call object (e.g., `{"tool": "get_order", "args": {"order_id": "12345"}}`).
3. The orchestration runtime parses and validates the call, executes the external API/database query, and appends the **tool result** back into the message history so the model can synthesize a final response (the **ReAct** thought–action–observation loop).

**Enforcing Valid JSON Schemas:**

* **Grammar-Constrained / FSM Decoding:** Compiles the JSON Schema or regex into a finite-state machine that masks invalid tokens at every decoding step (setting non-conforming token logits to $$-\infty$$), guaranteeing 100% syntactically valid JSON without retries.

**Key Production Failure Modes & Guards:**

* **Prompt Injection via Tool Outputs:** Untrusted web/email text returned by a tool may contain adversarial instructions trying to trigger unauthorized write actions. *Fix:* Treat tool outputs as untrusted data, apply least-privilege scopes, and require explicit human confirmation before destructive or external write actions.
* **Infinite Loops & Latency Spikes:** Put hard caps on `max_tool_calls`, enforce per-tool timeouts, and validate arguments with Pydantic before execution.

</details>

<details>

<summary>[DATABRICKS] Prompt Engineering vs. RAG vs. Fine-Tuning Decision Framework</summary>

Your team needs to adapt a general-purpose LLM to answer proprietary enterprise support questions accurately. How do you decide between prompt engineering, Retrieval-Augmented Generation (RAG), and fine-tuning?

**Answer**

Evaluate the problem along two axes: **Does the model lack new/dynamic knowledge?** and **Does the model lack a specific style, format, or domain reasoning skill?**

| Approach | Best For | Pros | Limitations |
| :--- | :--- | :--- | :--- |
| **Prompt Engineering** (Few-shot, CoT, System Prompts) | Fast baselines, formatting, task framing, logic decomposition | Zero training cost, instant iteration | Context window limits, brittle on huge knowledge bases |
| **RAG** | Dynamic, proprietary, or verifiable facts requiring citations & access control | Up-to-date without retraining, traceable citations, lower hallucination | Adds retrieval latency; fails if chunking/retrieval misses context |
| **Fine-Tuning** (SFT / LoRA / DPO) | Consistent tone/format, specialized classification/routing, low-latency small models, domain jargon | Shorter prompts (lower token cost), higher latency efficiency on small models | Poor for rapidly changing facts; requires clean labeled datasets & evals |

**Recommended Progression:**

1. Start with **prompt engineering + evaluation dataset** to establish a baseline in days.
2. Add **RAG** for enterprise documentation, policies, and live ticket records where freshness and source attribution matter.
3. Layer **fine-tuning (LoRA/DPO)** only when RAG + prompting plateaus on domain tone, complex multi-step tool routing, or when distilling a large prompt into a smaller, cheaper serving model.

</details>
