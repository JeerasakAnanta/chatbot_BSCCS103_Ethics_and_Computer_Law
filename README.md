# chatbot_BSCCS103_Ethics_and_Computer_Law

Chatbot project for the course BSCCS103 Ethics and Computer Law (จริยธรรมและกฎหมายคอมพิวเตอร์).

## Current status

The repository currently contains only configuration files: a dev container definition, an `.env.example` and a `.gitignore`. The application source is not present. The dev container is set up to run a Streamlit app (`app.py`), but that file does not exist yet.

TODO: add the application code, describe its features and document usage.

## Tech stack (from configuration)

- Python 3.11 (dev container image `mcr.microsoft.com/devcontainers/python:1-3.11-bullseye`)
- [Streamlit](https://streamlit.io/)
- OpenAI API (`OPENAI_API_KEY` in `.env.example`)

## Project structure

```
.
├── .devcontainer/devcontainer.json   # Python 3.11 + Streamlit, forwards port 8501
├── .env.example                      # example environment variables
└── .gitignore
```

## Setup

1. Copy the example environment file and add your own key (never commit it):

   ```bash
   cp .env.example .env
   ```

2. Open the repository in a dev container or GitHub Codespaces. The container installs `requirements.txt` (if present) and Streamlit, and on attach runs `streamlit run app.py`, serving on port 8501. This will work once `app.py` is added.
