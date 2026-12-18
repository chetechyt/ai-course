# 🎓 Ep 15 · Neural networks, layers & ReLU

<p>
<a href="https://youtu.be/n-pQfcREcFU"><img src="https://img.shields.io/badge/▶️_watch-Ep_15_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 15 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-3_·_Deep_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/n-pQfcREcFU"><img src="https://i.ytimg.com/vi/n-pQfcREcFU/maxresdefault.jpg" alt="Ep 15 thumbnail: Neural networks, layers & ReLU" width="560"/></a>

> **In one line:** connect neurons into **layers** and the one-straight-line limit breaks. **ReLU** adds the small bend that makes layers worth stacking.

## 🏗️ Three kinds of layer

```mermaid
flowchart LR
    subgraph IN["📥 Input layer"]
      i1(("clue 1")):::n
      i2(("clue 2")):::n
    end
    subgraph H["🧠 Hidden layer(s)"]
      h1(("h1")):::h
      h2(("h2")):::h
      h3(("h3")):::h
    end
    subgraph OUT["📤 Output layer"]
      o1(("answer")):::o
    end
    i1 --> h1 & h2 & h3
    i2 --> h1 & h2 & h3
    h1 & h2 & h3 --> o1
    classDef n fill:#0B3440,stroke:#00E5FF;
    classDef h fill:#116071,stroke:#00E5FF;
    classDef o fill:#FF7A1A,stroke:#FF7A1A;
```

**Input** takes the clues · **hidden** layers find in-between patterns · **output** gives the answer.

## 🧩 Three neurons solve "exactly one, not both"

One neuron can't (Ep 14). Three can:
1. Neuron A: **at least one** is yes?
2. Neuron B: **both** are yes?
3. Output: **A is yes and B is no** → exactly one. ✅

## 📏 Why layers need an activation function

Without a bend, stacking straight-line layers just makes… another straight line. A hundred layers would collapse into one.

## 📐 ReLU: one small bend

**ReLU** (Nair & Hinton, 2010): **below zero → zero; otherwise pass it through.** Add up many bent lines and you can draw curves of any shape. In **1989**, Cybenko and Hornik et al. showed that even one wide hidden layer can approximate almost any pattern, in principle.

## 🖼️ What the layers of an image network learn

Early layers: **edges** → middle: **corners and curves** → later: **parts** like eyes and wheels (Zeiler & Fergus, 2014).

## 🏔️ What "deep" means

**Deep learning** = networks with **many hidden layers**. **AlexNet (2012)** had **8** learned layers and about **60 million** weights, and kicked off the deep learning boom.

## 💬 Question for the comments

When you recognise a friend's face, do you notice small details first, or the whole face at once?

## 📚 Sources (facts as of November 2026)

- G. Cybenko (1989); Hornik, Stinchcombe & White (1989).
- Nair & Hinton, ReLU (2010).
- Krizhevsky, Sutskever & Hinton, AlexNet (2012).
- Zeiler & Fergus, *Visualizing and Understanding Convolutional Networks* (2014).

<sub>The small networks in the video are simplified for illustration.</sub>

---

⬅️ [Ep 14 · The artificial neuron](../ep14-artificial-neuron/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 16 · Loss functions](https://youtu.be/8m1LhQI2cRM)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
