# LangGraph Playground 🦜🔗

A collection of Jupyter notebooks exploring LangGraph agents and evaluation frameworks. This repository serves as a learning playground for building and evaluating AI agents using modern tools and techniques.

## 📚 Contents

| Notebook | Description |
|----------|-------------|
| [simple_gpa_evaluation.ipynb](./simple_gpa_evaluation.ipynb) | A comprehensive demo of evaluating LangGraph agents using **TruLens GPA (Goal-Plan-Act)** framework |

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

