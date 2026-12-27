# Agentic AI — Python + LangChain + LangGraph 101

A hands-on training program covering **Python** (8 hours) and **Agentic AI with LangChain & LangGraph** (24 hours). This repository holds the source code and exercises built during the sessions.

---

## 📚 Program Structure

| Track | Duration | Focus |
| --- | --- | --- |
| **Python Foundations** | 8 hours | Core Python for AI engineering |
| **LangChain & LangGraph** | 24 hours | Building agentic AI applications |

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/hereandnowai/agentic-ai-python-langchain-langgraph-101.git
cd agentic-ai-python-langchain-langgraph-101

# Create a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# Install dependencies
pip install uv
uv sync
```

Copy `.env.example` to `.env` and add your own OpenRouter API key before running
the LLM examples. Never commit `.env` or any other credentials.

---

## 🗂️ Repository Layout

Content is added progressively during class. The main folders are:

```
day_1_python/      # Python foundations — part 1 + first project
day_2_python/      # Python foundations — part 2 + contact book project
day_3_agentic_ai/  # LLM mechanics and tool calling
day_4_langchain/   # LangChain, vector stores, and RAG
day_5_langgraph/   # LangGraph building blocks and capstone
assessments/       # Coding assessment and capstone materials
```

The dependency manifest is [pyproject.toml](pyproject.toml), and the committed
`uv.lock` provides reproducible dependency resolution.

---

## 📄 License

Released under the [MIT License](LICENSE).
