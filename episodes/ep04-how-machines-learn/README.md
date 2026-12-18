# 🎓 Ep 04 · How machines learn from data

<p>
<a href="https://youtu.be/MPj_eMNuDDw"><img src="https://img.shields.io/badge/▶️_watch-Ep_04_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 04 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-1_·_AI_Foundations-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/MPj_eMNuDDw"><img src="https://i.ytimg.com/vi/MPj_eMNuDDw/maxresdefault.jpg" alt="Ep 04 thumbnail: How machines learn from data" width="560"/></a>

> **In one line:** learning = **adjusting knobs** until the model's guesses stop being wrong: **guess, check, nudge, repeat.**

## 🚕 One example: predicting a cab fare

A model is a **guessing machine with knobs** (its **parameters**). For a cab fare, two knobs are enough: a **starting charge** and a **price per km**. At first the knobs are random, so the guesses are bad.

## 🔁 The loop

```mermaid
flowchart LR
    G["🎯 Guess<br/>the fare"] --> C["✅ Check<br/>against the real fare"] --> N["🔧 Nudge<br/>the knobs a little"] --> R["🔁 Repeat<br/>on the next trip"] --> G
    style G fill:#0B3440,stroke:#00E5FF,color:#fff
    style N fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

## 📏 The loss: measuring how wrong

The **loss** is one number that says how wrong the guesses are overall. Learning means pushing the loss **down** (more in Ep 16).

## 🔢 From 2 knobs to 175 billion

The cab model has 2 knobs. **GPT-3 had 175 billion.** Same idea: guess, check, nudge, repeat, just at a huge scale.

## 🧩 Learning vs memorising

| Memorising | Learning |
|:--|:--|
| Remembers the exact trips it saw | Finds the pattern behind them |
| Fails on a new trip | Works on trips it has never seen |

## ⚙️ Training vs using

- **Training:** the knobs move (the learning loop runs).
- **Using** (inference): the knobs are fixed; the model just makes guesses.

## 🧠 Key terms

| Term | In plain words |
|:--|:--|
| **Model** | The guessing machine. |
| **Parameters** | Its knobs (also called weights). |
| **Loss** | One number for how wrong it is. |
| **Training** | Running guess → check → nudge → repeat. |

## 💬 Question for the comments

A weather app predicts whether it will rain tomorrow. What are its knobs learning from?

<sub>Facts as of November 2026. The cab fares and knob values in the video are made-up examples.</sub>

---

⬅️ [Ep 03 · AI vs ML vs deep learning vs GenAI](../ep03-ai-vs-ml-vs-deep-learning-vs-genai/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 05 · The 4 ways machines learn](../ep05-ways-machines-learn/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
