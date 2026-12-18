# 🎓 Ep 14 · The artificial neuron

<p>
<a href="https://youtu.be/mBhBjaDuUcY"><img src="https://img.shields.io/badge/▶️_watch-Ep_14_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 14 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-3_·_Deep_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/mBhBjaDuUcY"><img src="https://i.ytimg.com/vi/mBhBjaDuUcY/maxresdefault.jpg" alt="Ep 14 thumbnail: The artificial neuron" width="560"/></a>

> **In one line:** an artificial neuron does three tiny steps: **multiply, add, decide.** Every neural network is built from it.

## 🧠 From brain to code

Your brain has about **86 billion** neurons. In **1943**, McCulloch and Pitts described a simple maths version: inputs in, a yes/no out.

## 📧 One neuron as a spam filter

| Input (1 = yes, 0 = no) | Weight |
|:--|:--:|
| Has money words | **+3** |
| Has links | **+2** |
| From a known sender | **−4** |
| **Bias** (starting nudge) | **−2** |

- **Stranger** with money words: 3 − 2 = **+1** → above zero → **spam**.
- **Friend** with money words: 3 − 4 − 2 = **−3** → **not spam**.

```mermaid
flowchart LR
    I1["💰 money words × 3"] --> S(("➕ add<br/>+ bias −2"))
    I2["🔗 links × 2"] --> S
    I3["👤 known sender × −4"] --> S
    S --> D{"decide:<br/>above zero?"}
    D -->|yes| Y["🚫 spam"]
    D -->|no| N["✅ not spam"]
    style S fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

(The **bias** here is just a starting nudge, not the unfairness from Ep 13.)

## 🔀 Activation function

The **decide** step. A hard switch (yes/no) or a smooth **S-curve** that gives a chance, like Ep 08.

## 📚 How a neuron learns: the perceptron

**Frank Rosenblatt**'s perceptron (**1958**) learned its own weights with the same loop: **guess, check, nudge, repeat**. The **Mark I Perceptron** had 400 light sensors and dials turned by motors. In **July 1958** the New York Times reported the Navy expected it to walk, talk, see and write one day.

## 📏 The limit: one straight line

One neuron can only split things with **one straight line**. It can't learn *"exactly one, not both"*. **Minsky and Papert** (*Perceptrons*, **1969**) showed such limits, and the fix (layers) is Ep 15.

## 🧠 Key terms

| Term | In plain words |
|:--|:--|
| **Inputs** | The clues going in. |
| **Weights** | How much each clue counts. |
| **Bias** | A starting nudge. |
| **Activation function** | The decide step. |

## 💬 Question for the comments

Think of a daily yes-or-no decision, like *"should I carry an umbrella?"* What are your inputs, and which has the biggest weight?

## 📚 Sources (facts as of November 2026)

- Azevedo et al., *Journal of Comparative Neurology* (2009), ~86 billion neurons.
- McCulloch & Pitts (1943). F. Rosenblatt, *The Perceptron* (1958), Mark I Perceptron; New York Times (July 1958).
- Minsky & Papert, *Perceptrons* (1969).

<sub>The spam-filter inputs, weights and bias are made-up numbers for illustration.</sub>

---

⬅️ [Ep 13 · Data quality & bias](../ep13-data-quality-bias/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 15 · Neural networks, layers & ReLU](../ep15-neural-networks-layers-relu/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
