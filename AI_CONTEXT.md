# AI_CONTEXT — AI Task Manager
- **Stack:** Streamlit (`app.py`), LangGraph + Gemini (`agent.py`, `SqliteSaver`), SQLAlchemy + SQLite (`database.py`), NLP tools (`tools.py`).
- **Theme:** `.streamlit/config.toml` (gitignored) sets editorial dark palette (`#0d1520` / `#131e2d` / `#c99a45`).
- **Run:** `.\.env\Scripts\streamlit.exe run app.py`
- **Verify:** `.\.env\Scripts\python.exe -m py_compile app.py` | CI runs pytest (18 pass).
- **Secrets:** Only `.env.example` is tracked; `.env`/`.env.local` are gitignored.
- **Gotcha:** Local Windows venv pytest may hit WDAC block on `_pydantic_core`; rely on CI for full pytest if blocked. Offline fallback agent runs when API key is missing.
