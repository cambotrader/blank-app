# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single-service **Streamlit** app (entry point: `streamlit_app.py`). Standard run/install commands are in `README.md`.

- **Running the app**: `pip` installs the `streamlit` console script into `~/.local/bin`, which is not on `PATH` by default. Invoke it as a module to avoid PATH issues: `python3 -m streamlit run streamlit_app.py --server.headless true --server.port 8501`. It serves on port `8501`; health check is `GET http://localhost:8501/_stcore/health` (returns `ok`).
- **Tests / lint**: none are configured in this repo (no test suite, no linter config).
- Dependencies are declared in `requirements.txt` and installed by the update script, so a fresh Cloud Agent already has them.
