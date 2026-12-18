# 🎓 Ep 16 · Loss functions

<p>
<a href="https://youtu.be/8m1LhQI2cRM"><img src="https://img.shields.io/badge/▶️_watch-Ep_16_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 16 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-3_·_Deep_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/8m1LhQI2cRM"><img src="https://i.ytimg.com/vi/8m1LhQI2cRM/maxresdefault.jpg" alt="Ep 16 thumbnail: Loss functions" width="560"/></a>

> **In one line:** the **loss** is a strict examiner: one number that says **how wrong** the model is. Lower is better, and the model learns **exactly what the loss measures**.

## 🗺️ Why we need it

A new network's weights are random, so its answers are random. Before it can improve, it needs a score for *how wrong*.

## 🚕 Squared error: for numbers

Miss a taxi fare by **₹40** → penalty **40² = 1,600**. Miss by 4× as much → **16×** the penalty. (Least squares again, Legendre 1805, Ep 07.)

**Two weather apps:**

| App | Misses | Total squared penalty |
|:--|:--|:--:|
| A | four misses of 10° | 4 × 100 = **400** |
| B | one miss of 40° | **1,600** |

One big miss hurts more than many small ones.

## 📧 Cross-entropy: for choices

How sure was the model of the **right** answer?

| Chance it gave the right answer | Loss (rounded) |
|:--:|:--:|
| 90% | **0.1** |
| 50% | **0.7** |
| 10% | **2.3** |
| 1% | **4.6** |

Confident and wrong = a huge penalty. (A weather app that said *90% rain* on a dry day.) The idea comes from **Claude Shannon**'s information theory (Bell Labs, **1948**).

```mermaid
flowchart LR
    Q{"What are we<br/>predicting?"} -->|"a number"| SE["📏 Squared error<br/>big misses hurt most"]
    Q -->|"a choice / next word"| CE["🎯 Cross-entropy<br/>confident mistakes hurt most"]
    style CE fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

## 💬 The same loss trains chatbots

Next word after *"I drink my tea with milk and…"*: the model is scored with cross-entropy on the word that really came next.

## ❓ Why not just count correct answers?

The **hot-and-cold game**: *found / not found* gives no direction; *warmer / colder* does. A smooth loss tells the model **which way** to change.

## 🎯 You get what you measure

A call centre that rewards **short calls** gets rushed, unhelpful calls. The hospital system in Ep 13 predicted **cost** instead of **need**. Choose the loss carefully.

## ⚠️ Common mix-up

A **low training loss** doesn't mean a good model: it may be memorising (Ep 11). Check the hidden test.

## 🏷️ The name

**Abraham Wald** used the word *loss* in his decision theory (1939 paper; 1950 book).

## 💬 Question for the comments

Think of a rule at school or work that measured the wrong thing. What did people do to score well?

## 📚 Sources (facts as of November 2026)

- Legendre (1805). C. Shannon, *A Mathematical Theory of Communication* (1948).
- A. Wald (1939; *Statistical Decision Functions*, 1950).
- Obermeyer et al., Science (2019).

<sub>Cross-entropy values are natural-log losses, rounded. Taxi, weather-app, call-centre and next-word numbers are made-up examples.</sub>

---

⬅️ [Ep 15 · Neural networks, layers & ReLU](../ep15-neural-networks-layers-relu/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 17 · Gradient descent](../ep17-gradient-descent/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
