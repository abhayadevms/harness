# 🧠 The Raw Model Problem

> **One line:** A model only *describes* things. An agent *does* things.
> The **harness** fills the gap between them. 🦺

---

## 1️⃣ What an LLM actually does

```mermaid
flowchart LR
    A["🔤 Input tokens"] --> B["🤖 Model<br/>(Text Transformer)"]
    B --> C["📊 Probability distribution<br/>(over all possible next tokens)"]
    C --> S["🎲 Sample / pick<br/>1 next token"]
    S --> D["🔤 Output token"]
    D -. "append to input & repeat<br/>until the response is done" .-> B
```

| Goes in | Comes out |
|:-:|:-:|
| 🔤 Tokens | 🔤 Tokens |

💡 **Tokens in ➜ tokens out. That's all.**
It can *tell* you how to do something, but it **can't do it** itself.

---

## 2️⃣ What is a harness? 🦺

```mermaid
flowchart LR
    P["🧗 Climber"] --- H["🦺 Harness"] --- R["🪢 Rope / Safety"]
```

| 🧗 Real world | 🤖 AI world |
|---|---|
| A climber wears a **safety harness** | The model is wrapped in a **harness** |
| It **supports** the climber | It **supports** the model |
| It **guides** them | It **guides** the model |
| It keeps them **safe** | It keeps things **safe and correct** |

👉 **Harness = support system**

---

## 3️⃣ The gap 🕳️

```mermaid
flowchart LR
    M["🤖 MODEL<br/>💬 describes things"] ==> H["🦺 HARNESS<br/>support system"] ==> AG["🦾 AGENT<br/>⚡ does things"]

    style M fill:#ffe0e0,stroke:#d33,color:#000
    style H fill:#fff4c2,stroke:#e0a800,color:#000
    style AG fill:#d9f7d9,stroke:#2a2,color:#000
```

| 🤖 Model | 🦾 Agent |
|---|---|
| "Run `ls` to see the files" 💬 | *actually runs* `ls` ✅ |
| Talks | Acts |

🔑 **Even with "tool calling":** the model only **writes** the request (e.g. `{"tool": "shell", "cmd": "ls"}`).
The **harness** is what actually **runs** it and sends the result back.

```mermaid
sequenceDiagram
    participant M as 🤖 Model
    participant H as 🦺 Harness
    participant W as 🌍 Real world
    M->>H: 💬 "call tool: ls"
    H->>W: ⚡ runs ls
    W-->>H: 📄 file list
    H-->>M: 📄 result as tokens

---

## 4️⃣ The 5 things a raw model **can't** do ❌

```mermaid
mindmap
  root((🤖 Raw Model))
    ⚙️ No execution
    💾 No durable state
    📰 No fresh knowledge
    🔍 No self-verification
    🌍 No environment
```

| # | ❌ Problem | 🤔 What it means | 🦺 Harness fix |
|:-:|---|---|---|
| 1 | ⚙️ **No execution** | Can't run code or commands | Tools: shell, code runner, APIs |
| 2 | 💾 **No durable state** | Forgets everything between calls (only "remembers" what's in the current prompt / context window) | Memory, files, databases |
| 3 | 📰 **No fresh knowledge** | Only knows its training data | Web search, RAG, docs |
| 4 | 🔍 **No self-verification** | Can re-read its answer, but can't check it against reality (e.g. actually run the code/tests) | Tests, linters, feedback loops |
| 5 | 🌍 **No environment** | Has no world to act in | Sandbox, file system, OS |

---

## 🎯 Summary

```
🤖 Model  +  🦺 Harness  =  🦾 Agent
(talks)      (support)      (does)
```

---

<details>
<summary>📝 Original notes</summary>

sequence token -> Model(text transformer) Describing doing things, actually do thing they just decsribing things ->  token(problility distribution create next set of tokens) and generate full response
LLm are doing tokens are in and out
harnes is a basicall a support system, eg we wear sfety equiment abd that equipement is call a harness it is support us it guid us . it helps us to staay safe . so basically a harness is support system

model -> discribe things
agent -> doing things
between those gaps is where the harness then comes in as the support system that help model do things

1) no execution
2) no durable state
3) no fresh knowledge
4) no self-verification
5) no Environment

</details>
