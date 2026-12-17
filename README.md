# AI Assistant & LLM API Experiments

A Flask-based AI Personal Assistant web app powered by Groq (`llama-3.3-70b-versatile`), along with introductory notebooks for the OpenAI and Groq APIs.

## Structure

- **`AI Assistant/`** — Flask web application (`main.py`, `templates/index.html`, `static/style.css`, `static/app.js`) providing:
  - `POST /ask`: General Q&A personal assistant endpoint
  - `POST /summarize`: Email summarization endpoint
- **`groq_api.ipynb`** — Chat completion and prompt experiments using the `groq` Python SDK.
- **`openai_api.ipynb`** — Responses API and image generation/editing experiments using the `openai` Python SDK.

## Setup (AI Assistant)

1. Install dependencies:
   ```bash
   pip install flask python-dotenv groq
   ```
2. Create an `.env` file inside `AI Assistant/` based on `.env.example`:
   ```env
   GROQ_API_KEY=your-groq-api-key-here
   ```
3. Run the Flask app:
   ```bash
   cd "AI Assistant"
   python main.py
   ```
