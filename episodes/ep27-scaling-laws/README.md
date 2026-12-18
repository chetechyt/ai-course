# 🎓 Ep 27 · Scaling laws

<p>
<a href="https://youtu.be/wx6_ZSZ1LWU"><img src="https://img.shields.io/badge/▶️_watch-Ep_27_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 27 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-4_·_Language_%26_Transformers-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/wx6_ZSZ1LWU"><img src="https://i.ytimg.com/vi/wx6_ZSZ1LWU/maxresdefault.jpg" alt="Ep 27 thumbnail: Scaling laws" width="560"/></a>

> **In one line:** **scaling laws** let labs predict how good a model will be **before building it**, from three knobs: **model size, data and compute**. Each equal step better costs about **10× more**.

## 🎛️ Three knobs

| Knob | Meaning |
|:--|:--|
| **Model size** | Number of weights |
| **Data** | Number of training tokens |
| **Compute** | Total computing used to train |

## 📉 Predictable curves

Kaplan et al. (OpenAI, **2020**) found the loss falls along **smooth, predictable curves** as the knobs grow. OpenAI predicted GPT-4's final loss from models trained with about **1,000–10,000×** less compute.

## 🏏 Diminishing returns

Like practising cricket: you improve fast at first, then slower. Each **equal step** of improvement costs about **ten times** more.

## 🐭 Chinchilla beat a giant

On the same budget:

```mermaid
flowchart LR
    G["🦣 Gopher<br/>280B weights · 300B tokens"] -->|"same compute"| VS{"Which is better?"}
    C["🐭 Chinchilla<br/>70B weights · 1.4T tokens"] -->|"same compute"| VS
    VS --> W["🏆 Chinchilla<br/>4× smaller, more data"]
    style W fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

Rule of thumb: about **20 tokens per weight** (DeepMind, 2022). Since then, labs often train even longer: Llama 3 used over **15 trillion** tokens.

## ✨ "Sudden" abilities?

Some abilities seem to appear suddenly at a certain size. A NeurIPS 2023 paper argued much of this can be a **scoring effect**: all-or-nothing scores hide steady progress underneath.

## 🧱 Limits

Epoch AI (2024) estimates about **300 trillion** tokens of public human text, likely used up between **2026 and 2032**. Cost and energy are limits too.

## ⚠️ Common mix-up

Bigger isn't automatically better: a **smaller model trained on more data** can win on the same budget.

## 💬 Question for the comments

Think of a skill where you improved fast at first, then slower and slower. What was it?

## 📚 Sources (facts as of December 2026)

- Kaplan et al., *Scaling Laws for Neural Language Models* (OpenAI, 2020). OpenAI, GPT-4 Technical Report (2023).
- Hoffmann et al., Chinchilla (DeepMind, 2022). Meta, Llama 3 (April 2024).
- Schaeffer, Miranda & Koyejo, NeurIPS 2023. Epoch AI, *Will We Run Out of Data?* (2024).

<sub>The cricket, cooking and exam scenes are analogies.</sub>

---

⬅️ [Ep 26 · Pre-training](../ep26-pre-training/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 28 · Temperature & sampling](../ep28-decoding-temperature/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
