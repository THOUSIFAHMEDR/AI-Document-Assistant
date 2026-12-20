# Make import setup

- **Entry point:** The README and Dockerfile identify `frontend.py` as the Streamlit dashboard to serve at `/`. It uses the FastAPI service at `app.main:app`; its documented local backend address defaults to `http://127.0.0.1:8000`.
- **Make inventory at import:** `.figma/make/mise.toml` and `.figma/make/site.json` were present. No install, dev, or deployment scripts were present.
- **Make preview:** The supervised dev script launches the existing Streamlit entrypoint in dashboard-only mode. No backend is started, no PDFs are accepted, and AI answers are unavailable. Dashboard and My Documents navigation remain available.
- **Full app:** The normal workflow in the README is unchanged. `GEMINI_API_KEY` is still required for FastAPI to initialize the Gemini clients and for PDF indexing and question answering.
