# LangGraph Playground 🦜🔗

A collection of Jupyter notebooks exploring LangGraph agents and evaluation frameworks. This repository serves as a learning playground for building and evaluating AI agents using modern tools and techniques.

## 📚 Contents

| Notebook | Description |
|----------|-------------|
| [simple_gpa_evaluation.ipynb](./simple_gpa_evaluation.ipynb) | A comprehensive demo of evaluating LangGraph agents using **TruLens GPA (Goal-Plan-Act)** framework |
| [bedtime_story_agent.ipynb](./bedtime_story_agent.ipynb) | A **Bedtime Story Generator** for parents — showcases conditional branching (by child age), a safety-review cycle, and a deterministic safe fallback, all evaluated with TruLens GPA |

---

## 🗂️ Notebook Descriptions

### simple_gpa_evaluation.ipynb

**TruLens GPA Evaluation Demo**

This notebook demonstrates how to build a simple LangGraph agent and evaluate it using TruLens' GPA framework. The GPA methodology measures alignment between what the user wants (Goal), what the agent plans (Plan), and what the agent actually does (Act).

**What's Covered:**

1. **Building a Simple LangGraph Agent**
   - A Task Assistant with a 3-node pipeline:
     - `planner` — Creates a step-by-step plan based on user queries
     - `executor` — Executes each step of the plan
     - `summarizer` — Summarizes the results

2. **Setting Up TruLens GPA Evaluation**
   - Configures 4 built-in evaluation metrics:
     - **Plan Quality** — Is the plan specific and goal-aligned?
     - **Plan Adherence** — Did the agent follow its plan?
     - **Execution Efficiency** — Any redundant work?
     - **Logical Consistency** — Any contradictions in the trace?

3. **Running Evaluations**
   - Records agent runs with automatic GPA scoring
   - Uses an LLM judge (GPT-4o-mini) for evaluation
   - Stores results in SQLite for analysis

4. **Visualizing Results**
   - Interactive TruLens dashboard for exploring evaluation results
   - Detailed reasoning from the LLM judge for each metric

5. **Direct GPA Testing**
   - Examples of testing GPA metrics directly on sample traces
   - Comparison between good and bad plans/executions

---

### bedtime_story_agent.ipynb

**Bedtime Story Generator for Parents (LangGraph + TruLens GPA)**

A LangGraph agent that helps parents generate calming, age-appropriate bedtime stories. Pass a child's name, age, theme, and a gentle lesson — get back a polished, bedtime-ready story. Goes beyond a linear pipeline to demonstrate LangGraph's **conditional edges** and **cycles**.

**What's Covered:**

1. **A Multi-Node LangGraph Agent** with seven nodes:
   - `setup` — validates the request and initializes all working state
   - `planner` — drafts a 4-part calming arc (cozy setup → small wonder → soft challenge → soothing ending); on replans, incorporates safety feedback
   - `gentle_scene_writer` — for ages ≤ 3 (sensory, repetitive, short sentences)
   - `playful_scene_writer` — for ages 4+ (richer vocabulary, a tiny suspense beat, gentle moral)
   - `safety_check` — deterministic paragraph-count check, then a `temperature=0` LLM safety review
   - `bedtime_polish` — smooths transitions and adds a "Goodnight, ..." closing
   - `safe_fallback` — deterministic safe template used when the safety cycle exhausts retries

2. **LangGraph Features Beyond a Linear Pipeline**
   - **Conditional edge** — `planner` routes to `gentle_*` or `playful_*` writer based on child age
   - **Cycle** — unsafe drafts loop back to `planner` with reviewer notes (capped at `MAX_PLANS = 3`)
   - **Deterministic safety net** — `safe_fallback` guarantees we never serve unsafe content

3. **TruLens GPA Evaluation** — the same 4 metrics applied to bedtime stories:
   - **Plan Quality** — Is the arc cozy, specific, age-appropriate?
   - **Plan Adherence** — Do the scenes follow the planned arc step by step?
   - **Execution Efficiency** — Any redundant scenes or off-topic detours?
   - **Logical Consistency** — Do characters and the world stay consistent?

4. **Direct GPA Sanity Checks** on hand-crafted good vs. bad bedtime traces (e.g., a teddy bear that vanishes and reappears).

**Dashboard:** runs on port `8506` so it can coexist with `simple_gpa_evaluation.ipynb` on `8505`. Results are stored in `bedtime_story_demo.sqlite`.

**Sample requests included:**
- *Mia, age 2* — "a sleepy moon and friendly clouds", lesson: "it is okay to rest when you are tired" (gentle path)
- *Leo, age 5* — "a little fox who plants a wishing seed", lesson: "patience grows beautiful things" (playful path)

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- OpenAI API key

### Installation

```bash
pip install trulens trulens-providers-openai trulens-apps-langgraph langgraph langchain-openai python-dotenv
```

### Environment Setup

Create a `.env` file in the root directory:

```
OPENAI_API_KEY=your-api-key-here
```

### Running the Notebooks

1. Clone this repository
2. Install dependencies
3. Set up your environment variables
4. Launch Jupyter and open the desired notebook

```bash
jupyter notebook
```

---

## 🛠️ Tech Stack

- **[LangGraph](https://github.com/langchain-ai/langgraph)** — Framework for building stateful, multi-actor agents
- **[TruLens](https://github.com/truera/trulens)** — Evaluation and observability for LLM applications
- **[LangChain](https://github.com/langchain-ai/langchain)** — Foundation for LLM application development
- **OpenAI GPT-4o-mini** — LLM for both the agent and evaluation

---

## 📖 Resources

- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [TruLens Documentation](https://www.trulens.org/docs/)
- [TruLens GPA Evaluation Guide](https://www.trulens.org/docs/)

---

## 📝 License

This project is licensed under the MIT License.

