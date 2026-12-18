# 🎓 Ep 28 · Decoding & temperature

<p>
<a href="https://youtu.be/ptRCaBlKmLU"><img src="https://img.shields.io/badge/▶️_watch-Ep_28_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 28 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-5_·_LLMs_%26_Generative_AI-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/ptRCaBlKmLU"><img src="https://i.ytimg.com/vi/ptRCaBlKmLU/maxresdefault.jpg" alt="Ep 28 thumbnail: Decoding & temperature" width="560"/></a>

> **In one line:** a model writes **one token at a time**, with a chance for every token. **How** it picks (greedy, sampling, temperature, top-k, top-p) decides whether answers are bland, creative or random.

## 🎲 A chance for every token

After *"I'd like a cup of…"*, the model might give **chai 60%, tea 25%, coffee 15%** (illustrative).

## 🥇 Greedy: always the top pick

Always taking the most likely token sounds safe, but text gets **bland and repetitive**, even stuck in loops (Holtzman et al., 2019).

## 🎰 Sampling: a weighted die

Roll a die weighted by the chances: chai most often, but sometimes tea or coffee. That's why the **same question can give different answers**.

## 🌡️ Temperature

| Temperature | Effect |
|:--|:--|
| Low (near 0) | Sharper: top choice almost always wins |
| 1 (default) | The model's own chances |
| High (up to 2) | Flatter: rare tokens get picked more |

(OpenAI's API: temperature from **0 to 2**, default **1**.)

## ✂️ Top-k and top-p

- **Top-k:** keep only the **k** most likely tokens, then sample.
- **Top-p** (nucleus sampling): keep the smallest set whose chances add up to **p** (e.g. 90%), then sample.

```mermaid
flowchart LR
    P["🎲 Chances for every token"] --> T["🌡️ Temperature<br/>reshape"] --> K["✂️ Top-k / top-p<br/>cut the tail"] --> S["🎰 Sample one token"] --> N["➕ Add it, repeat"]
    style S fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

## 🧭 Which setting?

**Low** for facts, code and maths; **higher** for brainstorming and creative writing.

## 🤔 Why temperature 0 still varies online

Thinking Machines Lab (**September 2025**) ran the same prompt **1,000 times at temperature 0** and got **80 different completions**, because results depend on how requests are **batched together** on the server.

## 🛑 Stopping

Generation stops at a special **end token** or a length limit.

## ⚠️ Myth

A **higher temperature doesn't make a model smarter**: it only makes it more random.

## 💬 Question for the comments

If you could set ChatGPT's temperature yourself, would you keep it low or high? And for what?

## 📚 Sources (facts as of December 2026)

- Holtzman et al., *The Curious Case of Neural Text Degeneration* (2019; ICLR 2020).
- OpenAI API reference: temperature.
- Thinking Machines Lab, *Defeating Nondeterminism in LLM Inference* (September 2025).

<sub>The chai/tea/coffee percentages are illustrative.</sub>

---

⬅️ [Ep 27 · Scaling laws](../ep27-scaling-laws/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 29 · Post-training](../ep29-post-training/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
