# 🧠 GPT From Scratch

A clean, from-first-principles implementation of a **Generative Pretrained Transformer (GPT)** model built entirely from scratch.
This project is designed to deeply understand *how transformers actually work*, rather than just using high-level libraries.

---

## 🚀 Motivation

Most people *use* large language models.
Very few truly understand what’s happening under the hood.

This project answers the following:

* How does attention actually compute relationships?
* Why do we need positional encoding?
* What does "next token prediction" really mean mathematically?
* How does training lead to coherent text generation?

Everything here is built step-by-step to make those answers **intuitive and concrete**.

---

## ✨ Features

* 🔤 Byte/character-level tokenization (minimal and transparent)
* 🧮 Manual implementation of:

  * Self-attention
  * Multi-head attention (Flash Attention)
  * Feedforward layers
  * Layer normalization
* 🧱 Stacked transformer blocks
* 🎯 Autoregressive training objective (next-token prediction)
* 📉 Training loop with loss tracking
* ✍️ Text generation from scratch (no pretrained weights)

---

## 🏗️ Architecture Overview

The model follows the standard GPT-style decoder-only transformer:

```
Input → Token Embedding + Positional Encoding
      → [Transformer Block × N]
          → Multi-Head Self Attention
          → Feedforward Network
      → Linear Projection
      → Softmax → Next Token
```

### Key Idea (First Principles)

At its core, the model learns:

> “Given previous tokens, what is the probability of the next token?”

Mathematically:

```
P(x_t | x_1, x_2, ..., x_{t-1})
```

Everything in the architecture exists to better approximate this probability.

---



## 🧠 Key Learnings

* Attention is just **weighted information routing**
* Transformers remove recurrence and rely on **parallel computation**
* Positional encoding injects **order into a permutation-invariant system**
* Training is simply **probability matching via gradient descent**

---

## 📈 Future Improvements

* [ ] Add Byte Pair Encoding (BPE)
* [ ] Implement rotary positional embeddings (RoPE)
* [ ] Add KV caching for faster inference
* [ ] Scale to larger datasets
* [ ] Add mixed precision training

---

## 📚 References

* "Attention Is All You Need" (Vaswani et al.)
* GPT architecture papers
* Various open-source implementations
* Andrej karapthy's various vlogs

---

## 🤝 Contributing

Pull requests are welcome. If you find a bug or want to improve clarity, feel free to open an issue.

---

## ⚠️ Disclaimer

This is a **learning-focused implementation**, not optimized for production or large-scale training.

---

## 🧩 Final Thought

Building GPT from scratch forces you to confront every assumption.

That’s where the real understanding begins.
