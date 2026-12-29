<div align="center">

# 💧 AiCodeDrops

**I build tools that give developers more time to build.**

AI evaluation · Workflow automation · Creative interfaces

**[Visit AiCodeDrops](https://aicodedrops.github.io/)** &nbsp;·&nbsp; **[Try Pip Model Scout](https://aicodedrops.github.io/pip-model-scout.html)**

</div>

I like starting with a small frustration. Why am I checking the same three tabs again? Could a chart make this decision easier? And what would happen if a wolf explained it?

## 🐺 Featured project · Pip Model Scout

<a href="https://aicodedrops.github.io/pip-model-scout.html"><img src="./pip.png" alt="Open Pip Model Scout. Pip snacks on a carrot while a rabbit and a squirrel peek through his office window." width="100%"></a>

**Which language models are worth testing on your own data?**

I built Pip Model Scout to help developers narrow down that list. It brings [OpenRouter’s model catalog](https://openrouter.ai/api/v1/models) and [Vectara’s document summarization benchmark](https://github.com/vectara/hallucination-leaderboard) into one searchable dashboard.

Imagine you’re building a tool that summarizes long reports. Start with the **context window** to find models that can fit your documents. Then compare **hallucination rates** alongside **response rates**. A model that rarely answers deserves a closer look, even if its error rate looks great.

Pip turns those numbers into animated woodland trails. Each animal leaves a trail proportional to the selected value. For hallucinations, **follow the shortest trail**.

<details>
<summary><strong>See Pip’s dashboard and explore the data</strong></summary>

<br>

![Pip Model Scout ranking models by hallucination rate with animated animal trails](./dashboard.png)

- Select an animal to see its measurements.
- Check when each source was last refreshed. Pip matches exact model IDs and marks missing measurements with a dash.
- Export the filtered rankings as JSON to plan your own evaluation.

Pip checks both sources on launch and keeps a local snapshot for offline use. No API key or package installation is required.

</details>

## What I’m exploring

- **LLM evaluation** — Which measurements help developers pick a model for a specific task?
- **Automation** — How much repetitive research can a small browser tool take off your plate?
- **Interface design** — When does a playful interaction make a technical idea easier to remember?

---

<div align="center">

### 💧 One code drop at a time

</div>
