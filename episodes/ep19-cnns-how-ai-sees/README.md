# 🎓 Ep 19 · CNNs: how AI sees

<p>
<a href="https://youtu.be/q7_phtWHOzU"><img src="https://img.shields.io/badge/▶️_watch-Ep_19_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 19 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-3_·_Deep_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/q7_phtWHOzU"><img src="https://i.ytimg.com/vi/q7_phtWHOzU/maxresdefault.jpg" alt="Ep 19 thumbnail: CNNs: how AI sees" width="560"/></a>

> **In one line:** a CNN slides **small filters** over a picture, reusing the **same nine numbers everywhere**, and builds up from edges to shapes to a whole cat.

## 🖼️ A photo is just numbers

A **12-megapixel** photo = 12 million pixels × 3 colour numbers each. A plain fully-connected layer on a 1000 × 1000 photo would need about **a billion** weights, and would have to relearn "ear" for every position.

## 🔦 A torch in a dark room

A CNN looks at one small patch at a time, like sweeping a torch across a dark room.

## 🔢 A 3 × 3 edge filter, by hand

Slide a 3 × 3 filter over the picture; at each spot, multiply and add. In the video's example, an edge patch scores **27**, a flat patch **0**, and the opposite edge **−27**. A big number = *"edge here!"*

## ♻️ Shared weights

The same **9 numbers** work everywhere in the image, instead of a million separate weights. Each layer learns many filters (e.g. **64**), and the numbers in each filter are learned by **backpropagation** (Ep 18).

## 🧱 Layers build up

```mermaid
flowchart LR
    P["🖼️ Pixels"] --> E["📐 Edges"] --> C["〰️ Curves & corners"] --> PA["👁️ Parts<br/>eyes, ears"] --> O["🐱 Cat"]
    style O fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

**Pooling** keeps the strongest signal in each small area, like stepping back from a painting.

## ⚠️ Common mix-up: shape or texture?

Show a CNN a **cat shape with elephant skin** and many say **"elephant"**: ImageNet-trained CNNs lean on **texture** more than people do (Geirhos et al., 2019).

## 📜 History

| Year | Milestone |
|:--|:--|
| 1959 | Hubel & Wiesel find cells in a cat's visual cortex that respond to edges at certain angles (Nobel Prize 1981) |
| 1980 | Fukushima's **Neocognitron** |
| 1989 | LeCun et al. read handwritten **postal codes** |
| 2012 | **AlexNet** cuts ImageNet error from about **26%** to about **15%** |

## 💬 Question for the comments

When you look for a friend in a crowd, what's the one small detail your eyes scan for first?

## 📚 Sources (facts as of December 2026)

- Hubel & Wiesel (1959); Nobel Prize in Physiology or Medicine (1981).
- K. Fukushima, Neocognitron (1980). LeCun et al. (1989).
- Krizhevsky, Sutskever & Hinton, AlexNet (2012).
- Geirhos et al., *ImageNet-trained CNNs are biased towards texture* (2019).

<sub>The filter and patch numbers are made-up examples.</sub>

---

⬅️ [Ep 18 · Backpropagation](../ep18-backpropagation/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 20 · RNNs & LSTMs](https://youtu.be/sQQqpoP4Td8)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
