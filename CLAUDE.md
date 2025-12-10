# CLAUDE.md - AI Agent GPT Codebase Guide

## Project Overview

This is an autonomous AI agent application that combines **BabyAGI** with **SerpAPI** to create dynamic todo lists and execute tasks for users. The agent can search the web, create plans, and work through multi-step objectives autonomously.

**Live App**: https://agentgpt.streamlit.app/

## Tech Stack

- **Frontend/UI**: Streamlit
- **AI Framework**: LangChain (v0.0.147)
- **LLM**: OpenAI GPT models (default: gpt-3.5-turbo)
- **Embeddings**: OpenAI text-embedding-ada-002
- **Vector Store**: FAISS (in-memory)
- **Web Search**: SerpAPI
- **Python**: 3.11 (recommended via devcontainer)

## Project Structure

```
agent-gpt/
├── streamlit_app.py      # Main entry point - Streamlit UI
├── constants.py          # Model configuration constants
├── requirements.txt      # Python dependencies
├── src/
│   ├── agent.py              # Agent orchestration and tool setup
│   ├── baby_agi.py           # BabyAGI controller - core autonomous loop
│   ├── task_creation_chain.py # LLM chain for creating new tasks
│   └── task_prio_chain.py    # LLM chain for prioritizing tasks
├── .devcontainer/
│   └── devcontainer.json     # VS Code/Codespaces container config
└── .gitignore
```

## Key Components

### streamlit_app.py
- Main application entry point
- Handles API key input via sidebar
- Configures advanced settings (iterations, model names)
- Triggers agent execution and provides result download

### src/agent.py
- Sets up the agent with tools (Search, TODO)
- Initializes FAISS vector store for context
- Creates the BabyAGI instance with proper configuration

### src/baby_agi.py
- Core autonomous agent loop implementing BabyAGI pattern
- Uses Pydantic BaseModel for configuration
- Main loop: execute task -> create new tasks -> prioritize -> repeat
- Stores task results in vector store for context retrieval
- Outputs results to `output.txt`

### src/task_creation_chain.py
- LLMChain that generates new tasks based on execution results
- Avoids overlap with existing incomplete tasks

### src/task_prio_chain.py
- LLMChain that reprioritizes the task list
- Returns numbered list format

## Development Setup

### Quick Start

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
streamlit run streamlit_app.py
```

### Using Dev Container (Recommended)

The project includes a `.devcontainer` configuration for VS Code/GitHub Codespaces:
- Uses Python 3.11 on Debian Bullseye
- Auto-installs requirements
- Starts Streamlit server on port 8501

### Required API Keys

Set these via the Streamlit sidebar or environment variables:
- `OPENAI_API_KEY` - OpenAI API access
- `SERPAPI_API_KEY` - SerpAPI for web searches

## Configuration

Model constants in `constants.py`:

| Constant | Default Value | Purpose |
|----------|---------------|---------|
| `EMBEDDING_MODEL_NAME` | text-embedding-ada-002 | Vector embeddings |
| `EMBEDDING_SIZE` | 1536 | Embedding dimension |
| `TODO_CHAIN_MODEL_NAME` | gpt-3.5-turbo | Task generation |
| `BABY_AGI_MODEL_NAME` | gpt-3.5-turbo | Main agent reasoning |

## Code Conventions

### LangChain Patterns
- Use `LLMChain` with `PromptTemplate` for LLM interactions
- Inherit from `LLMChain` for specialized chains (see task_creation_chain.py)
- Use `@classmethod from_llm()` factory pattern for chain initialization

### Pydantic Usage
- `BabyAGI` class uses Pydantic `BaseModel` with `Field()` definitions
- Set `arbitrary_types_allowed = True` in Config for complex types

### Streamlit Integration
- Use `st.write()` for displaying task progress
- Use `st.session_state` for persisting API keys
- Use sidebar for configuration inputs

### Naming Conventions
- Files: snake_case (e.g., `baby_agi.py`)
- Classes: PascalCase (e.g., `BabyAGI`, `TaskCreationChain`)
- Functions: snake_case (e.g., `run_agent`, `get_next_task`)
- Constants: UPPER_SNAKE_CASE (e.g., `EMBEDDING_MODEL_NAME`)

## Important Notes for AI Assistants

### When Modifying Code

1. **LangChain Version**: Uses v0.0.147 - imports and APIs may differ from newer versions
2. **Vector Store**: FAISS is in-memory only; results are not persisted between sessions
3. **Output File**: Results are written to `output.txt` which is gitignored
4. **Streamlit State**: API keys persist via `st.session_state`

### Known Limitations

- Prompts may need refinement for more precise task generation (noted in README TODO)
- Results quality depends heavily on objective clarity
- No caching implemented (explicitly removed per commit history)

### Files to Never Commit

- `.env` - Contains API keys
- `output.txt` - Generated output
- `venv/` - Virtual environment
- `*.pyc` - Python bytecode

## Running Tests

No test suite currently exists. When adding tests:
- Place in a `tests/` directory
- Use pytest as the testing framework
- Mock OpenAI and SerpAPI calls for unit tests

## Deployment

The app is deployed on Streamlit Cloud. For deployment:
1. Push changes to the repository
2. Streamlit Cloud auto-deploys from the main branch
3. Ensure `requirements.txt` is up to date

## Architecture Flow

```
User Input (Objective)
        ↓
    run_agent()
        ↓
   BabyAGI Loop:
   ┌─────────────────────────────┐
   │ 1. Pop task from queue     │
   │ 2. Execute with agent      │
   │    (uses Search/TODO tools)│
   │ 3. Store result in FAISS   │
   │ 4. Create new tasks        │
   │ 5. Prioritize task list    │
   │ 6. Repeat until max_iter   │
   └─────────────────────────────┘
        ↓
   Results saved to output.txt
        ↓
   Download available in UI
```
