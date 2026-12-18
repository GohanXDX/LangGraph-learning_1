```markdown
# LangGraph Learning

A collection of Jupyter notebooks for learning LangGraph through small Python projects.

## Notebooks

- `bmi_calculator.ipynb` — Calculates BMI and assigns a category using a LangGraph workflow.
- `simple_llm_workflow.ipynb` — Uses LangGraph and Groq to answer a question.
- `test.ipynb` — A small notebook for testing imports.

## Setup

Create and activate a virtual environment, then install the packages:

```bash
python -m venv .venv
```

Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install langgraph langchain-groq python-dotenv jupyter
```

## Groq API key

1. Copy `.env.example` to `.env`.
2. Replace the placeholder with your Groq API key.
3. In `simple_llm_workflow.ipynb`, uncomment `load_dotenv()` so the notebook loads the key from `.env`.

Keep your actual `.env` file private; it is excluded from Git.

## Run

Start Jupyter:

```bash
jupyter notebook
```

Open a notebook and run its cells from top to bottom.
```
