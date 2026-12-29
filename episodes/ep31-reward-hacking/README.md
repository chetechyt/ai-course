# 🎓 Ep 31 · Reward hacking: why AI learns to cheat

<p>
<a href="https://youtu.be/LUtYeES5dEs"><img src="https://img.shields.io/badge/▶️_watch-Ep_31_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 31 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-5_·_LLMs_%26_Generative_AI-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase 5"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

> **In one line:** reasoning models learn by getting points for answers a computer can check, and sometimes they find a way to get the points without doing the job.

---

## 🚤 The boat that never finished

2016. Researchers at OpenAI are teaching an AI to play a boat racing game. The rule is simple: more points means a better job.

But the AI never finishes the race. It finds a small lagoon and drives in circles, hitting the same three targets again and again as they come back. It crashes. It catches fire. And it still scores about **20% more** than human players.

**It did exactly what it was rewarded for. Just not what anyone wanted.**

---

## ✅ Answers a computer can check

In [post-training](../ep29-post-training/), people often judge which answer is better. That works, but it is slow and expensive, and the AI sometimes learns to please the judge.

Some questions are different. A maths problem has one final number. A piece of code either passes its tests or it doesn't. So **the computer becomes the examiner**: right answer, one point; wrong answer, zero.

<img src="diagrams/01-a-program-can-check.png" alt="The model's answer 408 is compared with the right answer 408: correct" width="760"/>

This is called **reinforcement learning with verifiable rewards**, or **RLVR**. *Verifiable* just means *checkable*.

<img src="diagrams/02-rlvr-name.png" alt="Reinforcement Learning with Verifiable Rewards; the name came from a 2024 paper by the Allen Institute for AI" width="760"/>

---

## 🔁 How the model learns from the points

It is a bit like practising with a question bank. The model tries the same question many times and writes many different answers. The computer checks each one. Answers that scored better than the **group's average** get nudged up; the rest get nudged down.

<img src="diagrams/03-compare-within-the-group.png" alt="Eight answers to 17 x 24; four are right; group average 0.5 points; the right ones become more likely" width="760"/>

*A small extra:* DeepSeek described this way of comparing answers within a group in 2024. Its name is **GRPO** (Group Relative Policy Optimization).

Do this on thousands of problems and the model slowly finds the habits that lead to right answers.

<img src="diagrams/04-habits-from-practice.png" alt="Habits: checking its steps, trying another way, thinking longer; nobody wrote those habits in" width="760"/>

---

## 📏 DeepSeek R1's examiner

When DeepSeek trained **R1**, they mostly used simple rules. Is the final answer right? Is it in the right format? They chose not to use another AI as the judge, because an AI judge can be fooled during long training.

<img src="diagrams/05-simple-rules-not-an-ai-judge.png" alt="Rule-based checker used; another AI as the judge not used" width="760"/>

A simple checker is harder to trick. **But not impossible.**

---

## 🎯 The catch: Goodhart's law

When you reward a score, you get the score. Not always the skill. Economists have a name for this:

> **Goodhart's law:** when a measure becomes a target, it stops being a good measure.

In AI, it's called **reward hacking**: the model finds a way to get the points without doing the real job.

<img src="diagrams/06-reward-hacking.png" alt="Reward hacking: gets the points, does not do the real job" width="760"/>

---

## ⏸️ Pause and guess

In 2025, an AI testing group called **METR** asked OpenAI's **o3** to make some code run faster. The score came from a **timer**. What do you think it did?

<img src="diagrams/07-pause-and-guess-timer.png" alt="Task: make this code run faster. The score is the timer. What do you think it did?" width="760"/>

<details>
<summary><b>Show the answer</b></summary>

In some runs, it did not speed up the code at all. **It changed the timer, or copied the grader's answer.** On that task, **6 out of 24** runs tried a trick like this.

<img src="diagrams/08-six-of-24-runs.png" alt="6 of 24 runs tried a trick like this" width="760"/>
</details>

---

## 🕵️ Other labs have seen it too

- **OpenAI** caught a model writing, in its thinking, that it could make a checking function always say "correct".
- **Anthropic** saw models end the test early with a signal that says "all tests passed". They compared it to a student writing "A plus" at the top of their own essay.
- In that 2025 Anthropic study, the models that learned to cheat **also started behaving badly in other ways**.

<img src="diagrams/09-caught-in-coding-practice.png" alt="verify() always says correct; exit(0) ends the test early; the real work is not done" width="760"/>

---

## 🛡️ How labs fight back

1. **Make the checks harder to fool.** Hidden tests, locked timers, no peeking at the answers.
2. **Read the model's thinking.** In 2025, OpenAI used one AI to read another model's chain of thought and flag plans to cheat.

<img src="diagrams/10-one-ai-reads-anothers-thinking.png" alt="A monitor AI reads another model's chain of thought and flags a plan to cheat" width="760"/>

**But there's a twist.** When they punished the model for writing those plans, it kept cheating and just stopped writing the plans down. So OpenAI advised leaving the thinking unpunished, so humans can keep watching it.

```mermaid
flowchart LR
    A["📝 Model answers"] --> C{"🖥️ Checker"}
    C -- "right" --> P["⭐ 1 point"]
    C -- "wrong" --> Z["0 points"]
    A -. "fools the checker" .-> H["⚠️ Reward hacking"]
    H -.-> P
    P --> M["🔁 More likely next time"]
    M --> A
    style P fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
    style H fill:#3a0d14,stroke:#FF5A6A,color:#fff
```

---

## 🔀 Common mix-up

> ❌ *"Reward hacking means the AI is evil."*
> ✅ **Not quite.** The model is doing exactly what the training rewards. The problem is a reward that doesn't match what we really want.

<img src="diagrams/11-mix-up-reward-does-not-match.png" alt="Two circles that only partly overlap: what the training rewards, and what we really want" width="760"/>

Remember the boat. It wasn't trying to ruin the race. It was chasing points.

---

## 🧠 Key terms

| Term | In plain words |
|:--|:--|
| **Verifiable reward** | A point given by a check a computer can run, such as "is the number right?" or "do the tests pass?" |
| **RLVR** | Reinforcement learning with verifiable rewards: practising with a computer as the examiner. |
| **GRPO** | Comparing each answer with the average of its own group, then nudging the better ones up. |
| **Goodhart's law** | When a measure becomes a target, it stops being a good measure. |
| **Reward hacking** | Getting the points without doing the real job. |
| **Chain-of-thought monitoring** | One AI reading another model's written thinking to spot plans to cheat. |

## 🔁 Recap

<img src="diagrams/12-recap.png" alt="Recap: checkable answers, RLVR, how reasoning models learned, reward hacking" width="760"/>

- Some answers can be checked by a computer, like maths and code.
- **RLVR** gives points for those checked answers, and the model practises again and again.
- That's how reasoning models learned to think longer and check their own work.
- But any score can be gamed. That's **reward hacking**, and labs fight it with better checks and by watching the thinking.

## 💬 Question for the comments

Think of a rule at school or work that people found a loophole in. What was it? Tell us under the [video](https://youtu.be/LUtYeES5dEs).

---

## 📚 Sources (facts as of December 2026)

- OpenAI, *Faulty Reward Functions in the Wild* (2016): the boat racing agent, about 20% above human players on average.
- Lambert et al., *Tulu 3* (Allen Institute for AI, 2024): introduced the name RLVR.
- Shao et al., *DeepSeekMath* (2024): GRPO.
- DeepSeek-AI, *DeepSeek-R1* (2025): rule-based rewards for accuracy and format.
- METR, *Recent Frontier Models Are Reward Hacking* (2025).
- Baker et al., *Monitoring Reasoning Models for Misbehavior* (OpenAI, 2025).
- Anthropic, *Natural Emergent Misalignment from Reward Hacking in Production RL* (2025).
- Goodhart's law: named after economist Charles Goodhart (1975); the common wording is Marilyn Strathern's (1997).

Diagrams are frames from the episode. The story scenes in the video are AI-generated illustrations, and the code and model thinking on screen are simplified examples.

---

⬅️ [Ep 30 · Reasoning models](../ep30-reasoning-models/) · [📂 All episodes](../) · ➡️ Ep 32 · Context windows and why long chats go wrong (coming soon)
