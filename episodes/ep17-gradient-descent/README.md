# 🎓 Ep 17 · Gradient descent

<p>
<a href="https://youtu.be/0En_1WyTxwY"><img src="https://img.shields.io/badge/▶️_watch-Ep_17_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 17 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-3_·_Deep_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/0En_1WyTxwY"><img src="https://i.ytimg.com/vi/0En_1WyTxwY/maxresdefault.jpg" alt="Ep 17 thumbnail: Gradient descent" width="560"/></a>

> **In one line:** gradient descent is **walking downhill in thick fog**: feel the slope under your feet, take a step down, repeat.

## ⛰️ The hill in fog

- **Height** = the loss (Ep 16).
- **Slope** = the **gradient**: which way is downhill, and how steep.
- **Descent** = step downhill, again and again.

## 🚕 One knob, step by step

Tuning the taxi **price per km** (the best value is ₹20):

```mermaid
xychart-beta
    title "Price per km after each step (made-up example)"
    x-axis "Step" [0, 1, 2, 3, 4, 5]
    y-axis "₹ per km" 0 --> 22
    line [8, 14, 17, 18.5, 19.25, 20]
```

Steps get **smaller** near the bottom, because the slope gets gentler.

## 🚿 Step size: the learning rate

Like an old shower tap: turn it **too little** and you wait forever; turn it **too much** and you swing from freezing to boiling. The largest GPT-3 model used a peak learning rate of just **0.00006**.

## 🎛️ Millions of knobs at once

Every weight gets its own little nudge, like a mixing desk with millions of sliders moving together.

## 📦 Small random batches

A teacher checks **5 of 60** notebooks to see how the class is doing. Models do the same: each step uses a small random **mini-batch** (**stochastic** gradient descent, Robbins & Monro, **1951**). GPT-3 used about **3.2 million tokens** per step.

## 🕳️ "What if it gets stuck in a dip?"

In very high dimensions, most bad spots are **saddle points** or flat stretches, not true traps (Dauphin et al., 2014). Tricks like **momentum** (Polyak, 1964) and **Adam** (Kingma & Ba, 2014) help it roll on. Low enough is good enough.

## 🏷️ History

**Augustin-Louis Cauchy** described the method in a three-page note in **Paris, 1847**.

## 🧠 Key terms

| Term | In plain words |
|:--|:--|
| **Gradient** | The slope: which way is downhill. |
| **Learning rate** | How big each step is. |
| **Mini-batch** | A small random sample used for one step. |
| **Momentum / Adam** | Ways to keep moving smoothly. |

## 💬 Question for the comments

Think of a skill you learned by small corrections (cooking, driving, cricket). Big steps or tiny steps at the start?

## 📚 Sources (facts as of November 2026)

- A.-L. Cauchy, Comptes Rendus (1847). Robbins & Monro (1951). B. Polyak (1964).
- Kingma & Ba, Adam (2014). Dauphin et al., saddle points (2014).
- Brown et al., *Language Models are Few-Shot Learners* (2020): GPT-3 learning rate and batch size.

<sub>Taxi-fare numbers are made-up examples.</sub>

---

⬅️ [Ep 16 · Loss functions](../ep16-loss-functions/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 18 · Backpropagation](../ep18-backpropagation/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
