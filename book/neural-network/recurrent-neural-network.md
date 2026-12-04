---
description: "Understand Recurrent Neural Networks (RNNs) for sequence modeling: BPTT, vanishing gradients, LSTMs, GRUs, and sequence-to-sequence architectures."
---

# Recurrent Neural Network

{% hint style="warning" %}
This page is a Work In Progress
{% endhint %}

Normal neural network is insufficient to train sequence data. Some examples of sequence data are:

* Time series
* Music
* Videos
* Text

Sequential data contains multiple entities​ and the order in which these entities are present is important.

<figure><img src="../.gitbook/assets/image2.png" alt="In RNN each activation is dependent on two things: the activation in the previous layer l-1 at the current timestep t , and t"><figcaption><p>In RNN each activation is dependent on two things: the activation in the previous layer <span class="math">l-1</span> at the current timestep <span class="math">t</span>, and the activation in the same layer <span class="math">l</span> at the previous timestep <span class="math">t-1</span></p></figcaption></figure>

## Types of RNN

* **Many to One:** This architecture involves a sequence as an input and a single entity as an output​. E.g.: next word prediction
* **Many to Many:** Model data which involves sequences in the input as well as the output​. Both the input and output sequences must have a one-to-one correspondence ​and therefore the input and output sequences are equal in length​. E.g.: POS tagging of sentences
* **Encoder-decoder:** Here the length of the input and the output sequence is not equal​. It is used in problems such as language translation and document summarization. Here the errors are backpropagated from the decoder to the encoder. The encoder and decoder have a different set of weights and they are different RNNs altogether. The loss is calculated at each timestep which can either be backpropagated at each timestep, or the cumulative loss (sum of all the losses from all the timesteps of a sequence) can be backpropagated after the entire sequence is ingested. Generally, the errors are backpropagated once an RNN ingests an entire batch

<figure><img src="../.gitbook/assets/image3 (5).png" alt="Types of RNN diagram in Recurrent Neural Network"><figcaption></figcaption></figure>

* **One to Many:** This type of architecture has a single entity as an input and a sequence as the output​. It is used for generation such as music generation, creating drawings, generating text, etc.

## Backpropagation Through Time (BPTT)

Any given term in an RNN depends not only on the current input but also on the input from previous timesteps​. The gradients not only flow back from the output layer to the input layer, but they also flow back in time from the last timestep to the first timestep. Hence the name backpropagation through time.

## Exploding and Vanishing gradient:

* **Vanishing:** The vanishing gradient problem describes a situation encountered in the training of neural networks where the gradients used to update the weights shrink exponentially. As a consequence, the weights are not updated anymore, and learning stalls.
* **Exploding:** The exploding gradient problem describes a situation in the training of neural networks where the gradients used to update the weights grow exponentially. This prevents the backpropagation algorithm from making reasonable updates to the weights, and learning becomes unstable.

### How to understand

* **Vanishing:**
  * The parameters of the higher layers change significantly whereas the parameters of lower layers would not change much (or not at all)
  * The model weights may become 0 during training
  * The model learns very slowly and perhaps the training stagnates at a very early stage just after a few iterations
* **Exploding:**
  * There is an exponential growth in the model parameters
  * The model weights may become NaN during training
  * The model experiences avalanche learning

### How to rectify

* Use the ReLU Activation Function over the sigmoid activation function as it is prone to creating vanishing gradients, especially when several of them are chained together. This is due to the fact that the sigmoid function saturates towards 0 for large negative or towards 1 for large positive values.
* Another way to address vanishing and exploding gradients is through weight initialization techniques. In a neural network, we initialize the weights randomly. Certain techniques such as He initialization and Xavier initialization ensure that the weights are close to 1.
* Another simple option is gradient clipping. This way, you just define an interval within which you expected the gradients to fall. If the gradients exceed the permissible maximum, you automatically set them to the maximum upper bound of your interval. Similarly, if they fall below the permissible minimum, you automatically set them to the lower bound.
* To get rid of the vanishing gradients problem, the researchers came up with another type of cell that can be used inside an RNN layer, called the LSTM cell. We will take a look into that later.

## Bidirectional RNNs

There are two kinds of problems in sequences:

* **Offline sequences​:** These allow for a lookahead in time. The entire sequence is present for your perusal. For example, a document present in your local drive where you have access to the entire document.
* **Online sequences​:** These don’t allow for a lookahead. For example, a person is speaking and you need to transcribe the speech. In this case, you don’t know what is going to come next.

You can make use of offline sequences by looking ahead. You can feed the offline sequences to an RNN in regular order as well as the reverse order to get better results in whatever task you’re doing. Such an RNN is called a bidirectional RNN​. In a bidirectional RNN, the input at each timestep is a concatenation of the entity present in regular order and the entity present in reverse order. For example, for a sentence of length $100$, the input at the first timestep will be a concatenation of the first word $x\_1$ and the last word $x\_{100}$. A bidirectional RNN has $2$x number of parameters​ than a vanilla RNN.

## Questions

<details>

<summary>[GOOGLE] Why RNNs Are Especially Susceptible to Vanishing & Exploding Gradients</summary>

Why do Recurrent Neural Networks (RNNs) suffer more acutely from vanishing and exploding gradients across long sequences than feedforward networks of moderate depth, and what is the time/space complexity of Backpropagation Through Time (BPTT)?

**Answer**

In a vanilla RNN, the hidden state updates as $$h_t = \tanh(W_{hh} h_{t-1} + W_{xh} x_t + b)$$. When backpropagating a loss $$\mathcal{L}_T$$ from step $$T$$ back to step $$k$$, the chain rule multiplies the **same** recurrent Jacobian $$T - k$$ times:

$$\frac{\partial h_T}{\partial h_k} = \prod_{t=k+1}^{T} \frac{\partial h_t}{\partial h_{t-1}} = \prod_{t=k+1}^{T} \text{diag}\big(1 - h_t^2\big) W_{hh}^T$$

* Because the **exact same matrix** $$W_{hh}$$ is raised repeatedly to power $$(T - k)$$:
  * If the largest singular value $$\sigma_{\max}(W_{hh}) < 1$$ (or $$\tanh'$$ shrinks factors below 1), gradients decay **exponentially** as $$\lambda^{T-k} \to 0$$ (**vanishing gradients**), preventing the RNN from learning long-range dependencies. *(Numerical example: with factor `0.7` per step over a 50-word sentence, $$0.7^{50} \approx 1.8 \times 10^{-8}$$—token 50's loss effectively sends **zero** update back to token 1!)*
  * If $$\sigma_{\max}(W_{hh}) > 1$$, gradients grow **exponentially** (e.g., $$1.3^{50} \approx 498{,}000$$—**exploding gradients**), fixed practically via **gradient norm clipping** ($$\text{if } \|g\| > \tau,\; g \leftarrow \frac{\tau}{\|g\|} g$$).

**BPTT Complexity:** For sequence length $$T$$, hidden size $$d_h$$, and input size $$d_x$$:
* **Time:** $$O\big(T (d_h^2 + d_h d_x)\big)$$ per sequence.
* **Space:** $$O(T \cdot d_h)$$ to cache all intermediate hidden states (or $$O(K \cdot d_h)$$ with **Truncated BPTT** over window $$K$$).

</details>

<details>

<summary>[AMAZON] LSTM Gates and How They Mitigate Vanishing Gradients</summary>

Name the three gates in an LSTM cell, write their roles, and explain mathematically why the LSTM cell state prevents gradients from vanishing over long horizons.

**Answer**

An LSTM maintains both a short-term hidden state $$h_t$$ and a long-term **cell state** $$c_t$$ regulated by three sigmoid gates (values in $$(0, 1)$$):

1. **Forget Gate ($$f_t$$):** Decides what fraction of the previous cell memory $$c_{t-1}$$ to retain vs. erase:

$$f_t = \sigma(W_f [h_{t-1}, x_t] + b_f)$$

2. **Input Gate ($$i_t$$) & Candidate State ($$\tilde{c}_t$$):** Decides what new information to write into the cell state:

$$i_t = \sigma(W_i [h_{t-1}, x_t] + b_i), \quad \tilde{c}_t = \tanh(W_c [h_{t-1}, x_t] + b_c)$$

3. **Cell State Update (Additive Highway):**

$$c_t = f_t \odot c_{t-1} + i_t \odot \tilde{c}_t$$

4. **Output Gate ($$o_t$$):** Filters the cell state to expose the new hidden state:

$$o_t = \sigma(W_o [h_{t-1}, x_t] + b_o), \quad h_t = o_t \odot \tanh(c_t)$$

**Why Gradients Flow Without Vanishing:** Unlike a vanilla RNN where $$h_t$$ passes through matrix multiplication and $$\tanh$$ at every step, the cell state updates **additively** ($$c_t = f_t \odot c_{t-1} + \dots$$). Thus $$\frac{\partial c_t}{\partial c_{t-1}} \approx f_t$$ (element-wise!): when the forget gate stays open ($$f_t \approx 1$$), gradients travel backward almost untouched across hundreds of steps (the **Constant Error Carousel**). *Example:* When reading `"Alice grew up in France... [40 words later] ...she speaks ___"`, the forget gate keeps the `"France"` memory slot open ($$f_t \approx 0.99$$) so `"France"` reaches `"speaks"` intact instead of decaying away!

</details>

<details>

<summary>[META] LSTM vs. GRU: Architectural and Parameter Differences</summary>

Compare Long Short-Term Memory (LSTM) and Gated Recurrent Unit (GRU) cells. How do they differ structurally, which has fewer parameters, and when would you pick each?

**Answer**

| Aspect | LSTM | GRU |
| :--- | :--- | :--- |
| **States** | Separate cell state $$c_t$$ and hidden state $$h_t$$ | Single unified hidden state $$h_t$$ |
| **Gates** | **3 gates** (Forget $$f_t$$, Input $$i_t$$, Output $$o_t$$) + candidate $$\tilde{c}_t$$ | **2 gates** (Update $$z_t$$, Reset $$r_t$$) + candidate $$\tilde{h}_t$$ |
| **Parameter Count** | $$4 \times d_h(d_x + d_h + 1)$$ (~33% more) | $$3 \times d_h(d_x + d_h + 1)$$ (~25% fewer) |
| **Update Equation** | $$c_t = f_t \odot c_{t-1} + i_t \odot \tilde{c}_t$$ (independent forget & input) | $$h_t = (1 - z_t) \odot h_{t-1} + z_t \odot \tilde{h}_t$$ (coupled update) |

*Concrete Parameter Example ($$d_x = 128, d_h = 256$$):* One LSTM layer has $$4 \times 256 \times (128 + 256 + 1) = 394,240$$ parameters vs. $$3 \times 256 \times (128 + 256 + 1) = 295,680$$ for a GRU!

**When to Choose Which:**

* **GRU:** Faster per step, fewer parameters, less prone to overfitting on **smaller datasets** or edge/real-time streaming tasks with tight latency budgets.
* **LSTM:** Slightly more expressive on **very long, complex sequences** where decoupling memory retention ($$f_t$$) from exposure ($$o_t$$) helps.

</details>

<details>

<summary>[DEEP LEARNING] How to Apply Dropout Correctly in RNNs</summary>

Why does applying standard independent dropout on the recurrent hidden-to-hidden connections hurt RNN training, and how does Variational (Recurrent) Dropout solve this?

**Answer**

If you sample a **brand-new** random dropout mask at every timestep $$t = 1, \dots, T$$ on the recurrent connection $$h_{t-1} \to h_t$$, a signal propagating across $$T$$ timesteps gets multiplied by $$T$$ independent masks—exponentially destroying long-term memory and adding severe noise to BPTT gradients! *(For example, with keep probability `0.8` over just 20 steps, the odds of a memory dimension surviving un-zeroed across all 20 steps drop to $$0.8^{20} \approx 1.1\%$$!)*

**Correct Approaches:**

1. **Non-Recurrent Dropout (Zaremba et al.):** Apply standard dropout **only on the non-recurrent connections** (input-to-hidden and layer-to-layer depth connections), leaving the recurrent $$h_{t-1} \to h_t$$ loop untouched.
2. **Variational / Locked Recurrent Dropout (Gal & Ghahramani):** Sample **one fixed dropout mask per sequence** at $$t = 0$$ and reuse that exact same mask across all timesteps $$t = 1, \dots, T$$ inside the sequence—regularizing the recurrent weights cleanly without corrupting temporal memory.

</details>

<details>

<summary>[GOOGLE] Transformers vs. RNNs/LSTMs for Sequence Modeling</summary>

Why have Transformers largely replaced RNNs and LSTMs for NLP and large-scale sequence modeling, and are there still scenarios where recurrent / state-space models are preferred?

**Answer**

**Why Transformers Replaced RNNs:**

1. **Training Parallelization:** An RNN must compute $$h_1 \to h_2 \to \dots \to h_T$$ sequentially ($$O(T)$$ sequential steps), leaving GPUs underutilized on long sequences. Transformers process all $$T$$ tokens in parallel during training in $$O(1)$$ sequential depth.
2. **Constant Path Length for Long-Range Dependencies:** In an RNN, information between token 1 and token $$T$$ must survive $$O(T)$$ recurrent steps. In self-attention, **any two tokens interact directly in $$O(1)$$ hops**.

**Where RNNs / State-Space Models Still Shine:**

* **Streaming / Constant-Memory Inference:** An RNN or modern SSM (e.g., Mamba / RWKV) summarizes the entire history into a fixed-size state ($$O(1)$$ memory per step and $$O(1)$$ compute per token), whereas Transformer KV caches grow linearly ($$O(T)$$) with context length and attention compute grows quadratically during prefill. Ideal for ultra-low-power on-device edge audio/sensor streams or ultra-long streaming telemetry.

</details>
