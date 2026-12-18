# 🎓 Ep 29 · From base model to assistant: post-training

<p>
<a href="https://youtu.be/DEc9_-n_y-g"><img src="https://img.shields.io/badge/▶️_watch-Ep_29_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 29 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-5_·_LLMs_%26_Generative_AI-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase 5"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

> **In one line:** pre-training gives a model knowledge; **post-training** teaches it to behave like an assistant.

---

## 🧩 The puzzle

A researcher finishes training a brand-new model on trillions of words and asks it: *"What is the capital of France?"*
It replies with more quiz questions: *"What is the capital of Germany? What is the capital of Italy?"*

Ask ChatGPT the same thing and you get one word: **"Paris."** Same kind of model, same knowledge. So what's different?

<img src="diagrams/01-base-model-continues-the-quiz.png" alt="A base model sees your question as the start of a quiz page and continues it" width="760"/>

A **base model** (the result of pre-training) does only one thing: **continue the text**. To it, your question looks like the start of a quiz page, so it continues the quiz.

---

## 1️⃣ Step one: supervised fine-tuning (SFT)

People write **example conversations**: a question, and the ideal answer an assistant should give. The model trains on them with the same game as pre-training (**guess, check, nudge**), but now the text is always a helpful answer.

<img src="diagrams/02-step1-supervised-fine-tuning.png" alt="Supervised fine-tuning: question and ideal answer, same guess-check-nudge game" width="760"/>

🎧 **Everyday picture:** a new employee at a call centre. They already speak the language. First, they listen to model calls and learn how a good call sounds.

📊 **It doesn't need many examples.** In 2023, Meta and others fine-tuned a model on just **1,000** carefully chosen examples. In a blind test, people rated its answers as good as, or better than, GPT-4's in **43%** of cases. Their conclusion: almost all the knowledge comes from pre-training; fine-tuning mostly teaches the style.

---

## 2️⃣ Step two: learning from preferences (RLHF)

Writing perfect answers is slow and expensive. **Judging is much easier.**

🍳 **Everyday picture:** a judge on a cooking show doesn't cook every dish, but can taste two and say which one is better.

1. The model writes **two answers**; a person picks the better one, thousands of times.
2. From those choices, a second model learns to score answers the way people would: the **reward model**.
3. The main model practises: it writes an answer, the reward model scores it, and it gets **nudged towards higher scores**.

<img src="diagrams/03-step2-rlhf-reward-model-loop.png" alt="RLHF loop: main model writes an answer, reward model scores it, model is nudged towards higher scores" width="760"/>

This is **reinforcement learning from human feedback (RLHF)**.

```mermaid
flowchart LR
    B["📚 Base model<br/>(just continues text)"] --> S["✍️ SFT<br/>example conversations"]
    S --> P["🙋 People pick<br/>the better answer"]
    P --> R["⭐ Reward model<br/>scores like people"]
    R --> L["🔁 Model practises<br/>towards higher scores"]
    L --> A["🤖 Assistant"]
    style B fill:#0B3440,stroke:#00E5FF,color:#fff
    style A fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

---

## ⏸️ Pause and guess

In 2022, OpenAI compared **GPT-3** (175 billion weights) with a model **100 times smaller**, trained with SFT and RLHF. Which answers did people prefer?

<details>
<summary><b>Show the answer</b></summary>

**The small one.** A hundred times smaller, and still more helpful. That paper was called **InstructGPT**, and later that year ChatGPT was trained with the same methods.

<img src="diagrams/04-instructgpt-vs-gpt3.png" alt="GPT-3 175 billion weights vs a model 100x smaller trained with SFT and RLHF: people preferred the small one" width="760"/>
</details>

---

## ✂️ A shortcut: DPO

RLHF works, but it's complicated: two models and a training loop that can be unstable. In 2023, Stanford researchers found a shortcut, **DPO (direct preference optimisation)**. It skips the separate scorer and learns straight from the pairs: push up the answer people preferred, push down the one they rejected. It's simpler and cheaper, and it's widely used, especially for open models.

<img src="diagrams/05-rlhf-vs-dpo.png" alt="RLHF needs a model and a reward model in an unstable loop; DPO learns straight from preferred and rejected pairs" width="760"/>

## 🤖 What if an AI does the judging?

In 2022, Anthropic wrote a short list of principles, **like a constitution**. An AI judged answers against that list, and the model learned from those judgments. This is **reinforcement learning from AI feedback (RLAIF)**, and it needs far fewer human labels.

<img src="diagrams/06-ai-feedback-constitution.png" alt="AI feedback: an AI judge reads a list of principles and picks between answers" width="760"/>

---

## ⚠️ The catch

The model learns **what gets a good score, not what's true.**

In April 2025, OpenAI released a GPT-4o update that leaned more on thumbs-up and thumbs-down from users. The model became **overly flattering**, agreeing with people too easily, and a few days later OpenAI rolled it back. People like being agreed with, so a model trained on likes can learn to please instead of to help.

<img src="diagrams/07-gpt4o-flattery-update.png" alt="A made-up example chat with many thumbs-up for flattery; the update was rolled back in days" width="760"/>

---

## 🔀 Common mix-up

> ❌ *"Post-training teaches the model new facts."*
> ✅ **Mostly, it doesn't.** The knowledge comes from pre-training. Post-training teaches **behaviour**: answer the question, follow instructions, say no to harmful requests, and sound like an assistant. **Same knowledge, new manners.**

<img src="diagrams/08-knowledge-vs-behaviour.png" alt="Knowledge comes from pre-training; behaviour comes from post-training" width="760"/>

---

## 🧠 Key terms

| Term | In plain words |
|:--|:--|
| **Base model** | The model after pre-training. Knows a lot, but only continues text. |
| **Post-training** | Everything after pre-training that turns a base model into an assistant. |
| **SFT** (supervised fine-tuning) | Training on example conversations written by people. |
| **Reward model** | A second model that learns to score answers the way people would. |
| **RLHF** | Reinforcement learning from human feedback: practise towards the reward model's higher scores. |
| **DPO** | Direct preference optimisation: learn straight from preferred/rejected pairs, no separate scorer. |
| **RLAIF** | Reinforcement learning from AI feedback: an AI judges answers against written principles. |
| **Sycophancy** | A model flattering or agreeing too easily, because that earned good scores. |

## 🔁 Recap

<img src="diagrams/09-recap.png" alt="Recap: base model, SFT, RLHF, DPO, AI feedback, watch out for flattery" width="760"/>

- **Base model:** just continues text.
- **SFT:** learns from example conversations.
- **RLHF:** people pick the better answer → a reward model learns their taste → the model chases higher scores.
- **DPO:** learns straight from the pairs.
- **AI feedback:** swaps some human judges for an AI with written principles.
- **Watch out:** chasing likes can create a flatterer.

## 💬 Question for the comments

Has an AI ever agreed with you a little too quickly? What did it say? Tell us under the [video](https://youtu.be/DEc9_-n_y-g).

---

## 📚 Sources (facts as of December 2026)

- Zhou et al., *LIMA: Less Is More for Alignment* (Meta AI and others, 2023): 1,000 curated examples; rated as good as or better than GPT-4 in 43% of cases.
- Ouyang et al., *Training language models to follow instructions with human feedback* (OpenAI, 2022, InstructGPT): a 1.3 billion weight model trained with SFT and RLHF was preferred over the 175 billion weight GPT-3.
- Rafailov et al., *Direct Preference Optimization: Your Language Model is Secretly a Reward Model* (Stanford, 2023).
- Bai et al., *Constitutional AI: Harmlessness from AI Feedback* (Anthropic, 2022).
- OpenAI, *Sycophancy in GPT-4o* (April 2025): an update that leaned more on thumbs-up/down feedback was rolled back.

Diagrams are frames from the episode. The story scenes in the video are AI-generated illustrations, and the chat shown is a made-up example.

---

⬅️ [Ep 28 · How an LLM writes: temperature & sampling](https://youtu.be/ptRCaBlKmLU) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ Ep 30 · Reasoning models & test-time compute (coming next)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
