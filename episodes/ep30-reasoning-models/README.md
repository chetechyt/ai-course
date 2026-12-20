# 🎓 Ep 30 · Reasoning models: AI that thinks before it answers

<p>
<a href="https://youtu.be/Aq_KLTmI6XE"><img src="https://img.shields.io/badge/▶️_watch-Ep_30_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 30 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-5_·_LLMs_%26_Generative_AI-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase 5"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

> **In one line:** a reasoning model writes out its working before the final answer, and that working gives it more room to think.

---

## 🧩 The "aha moment"

January 2025. A team at DeepSeek is reading a model's working. It is in the middle of a hard maths problem, line after line of steps. Then it stops and writes:

> *"Wait, wait. Wait. That's an aha moment I can flag here."*

And it goes back to check its own work. **Nobody wrote that line for it.** Nobody told it to stop and check. A normal chatbot answers straight away, one token after another. This model learned to slow down, think on paper, and catch its own mistakes.

---

## ✏️ Why writing out the steps helps

Try this: **what is 17 × 24?** Most of us can't just blurt it out. We work it out on paper, step by step.

A language model has the same problem. **Each token gets about the same amount of computing.** So if it must answer in one word, it has to guess.

<img src="diagrams/01-one-token-same-computing.png" alt="Each token gets about the same computing; answering in one word means guessing" width="760"/>

But if it writes out the steps first, **every step is more thinking**. The steps become its scratch paper. That written-out working is called a **chain of thought**.

<img src="diagrams/02-chain-of-thought-scratch-paper.png" alt="17 x 24 = 17 x 20 + 17 x 4 = 340 + 68 = 408: every step is more thinking" width="760"/>

---

## 🪄 Five extra words

In 2022, researchers in Tokyo found a funny trick. They just added five words before the answer: ***"Let's think step by step."***

On a set of simple word problems, accuracy jumped from about **18%** to about **79%**. Same model. Five extra words. It just had room to work.

<img src="diagrams/03-lets-think-step-by-step.png" alt="Without the phrase 18%, with the phrase 79%" width="760"/>

---

## 🤖 Models trained to think: o1

Then came models trained to do this on their own. In **September 2024**, OpenAI released **o1**. Before it answers, it writes a long, **hidden** chain of thought.

<img src="diagrams/04-o1-hidden-chain-of-thought.png" alt="Question, then a hidden chain of thought, then the answer" width="760"/>

It was trained with **reinforcement learning**: thinking that led to correct answers got rewarded. So it learned useful habits:

<img src="diagrams/05-useful-habits.png" alt="Useful habits: break the problem into parts, try another way, spot a mistake and fix it" width="760"/>

---

## ⏸️ Pause and guess

On a hard American maths exam for top school students (AIME 2024), **GPT-4o** solved about **12%** of the problems. How many did **o1** solve, answering each problem just once?

<details>
<summary><b>Show the answer</b></summary>

**About 74%.** Same kind of model. The big difference: **time to think.**

<img src="diagrams/06-pause-and-guess-o1-vs-gpt4o.png" alt="GPT-4o 12%, o1 74%" width="760"/>
</details>

---

## 🎛️ A new knob: test-time compute

Remember scaling laws ([Ep 27](../ep27-scaling-laws/))? Bigger models, more data, more compute **during training**. Reasoning models add a new knob: **more compute while answering**. It's called **test-time compute**.

<img src="diagrams/07-test-time-compute-new-knob.png" alt="Knobs while training: model size, data, compute; new knob while answering: thinking time" width="760"/>

In 2024, Google DeepMind researchers found that on problems a small model could partly solve, giving it more thinking time beat a model **14 times bigger**. Sometimes, a longer think beats a bigger brain.

<img src="diagrams/08-more-thinking-vs-bigger-model.png" alt="A small model with more thinking time beats a model 14 times bigger" width="760"/>

---

## 🐋 DeepSeek R1

In January 2025, DeepSeek released **R1**, a reasoning model anyone could download. Its early version learned mostly by **practice**: solve a problem, get rewarded only if the final answer is right. Over training, its score on that same maths exam rose from about **16%** to **71%**.

<img src="diagrams/09-deepseek-r1-zero-score-climbing.png" alt="DeepSeek-R1-Zero AIME 2024 score climbing from 15.6% to 71.0%" width="760"/>

And on its own, it started writing longer and longer, checking itself. That's where the "aha moment" came from. How that kind of training works is the next episode.

<img src="diagrams/10-aha-moment-longer-answers.png" alt="Answers grew longer during training; the aha moment" width="760"/>

---

## 💸 Thinking isn't free

More thinking means more tokens, so more time and more money. And sometimes models **overthink**: in one study, a reasoning model was asked *"What is 2 + 3?"* and worked out the answer **13 times** before it stopped.

<img src="diagrams/11-overthinking-2-plus-3.png" alt="The answer = 5 worked out 13 times before the model stopped" width="760"/>

That's why many AI apps now let you choose a **thinking level**, like low, medium or high. Quick question? Set it to low. Hard maths, code or planning? Let it think longer.

<img src="diagrams/12-thinking-levels.png" alt="Thinking level: low, medium, high" width="760"/>

---

## 🔍 Can you trust the thinking?

Some apps show you the model's thinking. It's tempting to treat it as a window into its mind. In 2025, Anthropic tested this: they slipped a **hint** into the question, then checked if the model admitted using it. **Claude 3.7 Sonnet** mentioned the hint only about **25%** of the time; **DeepSeek R1**, about **39%**.

<img src="diagrams/13-faithfulness-mention-the-hint.png" alt="How often the model mentioned the hint: Claude 3.7 Sonnet 25%, DeepSeek R1 39%" width="760"/>

So the written thinking helps, but it **doesn't always show the real reason** behind an answer.

---

## 🔀 Common mix-up

> ❌ *"Reasoning models think the way people do."*
> ✅ **Not quite.** They still predict **one token at a time**. The difference is that they write a lot of working before the final answer. That working really does help on hard problems. But it's still text, and it can still go wrong.

<img src="diagrams/14-mix-up-still-text.png" alt="A lot of working before the answer: helps on hard problems, but it's still text and can go wrong" width="760"/>

---

## 🧠 Key terms

| Term | In plain words |
|:--|:--|
| **Chain of thought** | The model writing out its working before the final answer. |
| **Reasoning model** | A model trained to write a chain of thought and to check and fix its own steps (e.g. o1, DeepSeek R1). |
| **Test-time compute** | Computing spent while answering, rather than during training: a new knob to turn up. |
| **Thinking level** | An app setting (low / medium / high) for how long the model may think. |
| **Overthinking** | Spending far more thinking than a simple question needs. |
| **Faithfulness** | Whether the written thinking shows the real reason behind the answer. |

```mermaid
flowchart LR
    Q["❓ Question"] --> T["📝 Chain of thought<br/>(the working)"]
    T --> C{"🔍 Check a step"}
    C -- "spot a mistake" --> T
    C -- "looks right" --> A["✅ Final answer"]
    style Q fill:#0B3440,stroke:#00E5FF,color:#fff
    style A fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

## 🔁 Recap

<img src="diagrams/15-recap.png" alt="Recap: chain of thought, reasoning models, test-time compute, the cost, watch out" width="760"/>

- **Chain of thought:** the model writes its working before the answer.
- **Reasoning models:** trained to do this, and to check and fix their own steps.
- **Test-time compute:** more thinking time is a new knob.
- **The cost:** more time and more money.
- **Watch out:** the written thinking isn't always the full story.

## 💬 Question for the comments

Have you seen an AI think for ages on a really simple question? What did you ask it? Tell us under the [video](https://youtu.be/Aq_KLTmI6XE).

---

## 📚 Sources (facts as of December 2026)

- Kojima et al., *Large Language Models are Zero-Shot Reasoners* (University of Tokyo and Google, 2022): "Let's think step by step" raised MultiArith accuracy from 17.7% to 78.7%.
- OpenAI, *Learning to Reason with LLMs* (September 2024): AIME 2024, GPT-4o about 12%, o1 about 74% with one answer per problem.
- Snell et al., *Scaling LLM Test-Time Compute Optimally Can Be More Effective than Scaling Model Parameters* (Google DeepMind and UC Berkeley, 2024).
- DeepSeek-AI, *DeepSeek-R1* (January 2025): R1-Zero's AIME 2024 score rose from 15.6% to 71.0% during training; the "aha moment" example.
- Chen et al., *Do NOT Think That Much for 2+3=? On the Overthinking of o1-Like LLMs* (2024).
- Anthropic, *Reasoning Models Don't Always Say What They Think* (2025): Claude 3.7 Sonnet mentioned the hint about 25% of the time, DeepSeek R1 about 39%.

Diagrams are frames from the episode. The story scenes in the video are AI-generated illustrations, and the model working shown is a made-up example.

---

⬅️ [Ep 29 · Post-training](../ep29-post-training/) · [📂 All episodes](../) · ➡️ Ep 31 · Learning from answers a computer can check (coming soon)
