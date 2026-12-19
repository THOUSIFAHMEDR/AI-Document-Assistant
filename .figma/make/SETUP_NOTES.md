# Make import setup

- **Entry point:** The README and Dockerfile identify `frontend.py` as the Streamlit dashboard to serve at `/`. It uses the FastAPI service at `app.main:app`; its documented local backend address defaults to `http://127.0.0.1:8000`.
- **Make inventory at import:** `.figma/make/mise.toml` and `.figma/make/site.json` were present. No install, dev, or deployment scripts were present.
- **Blocker:** `GEMINI_API_KEY` is required to initialize the backend's Gemini clients and to support PDF indexing and question answering. The secure configuration card was declined. There is no documented credential-free fallback that preserves those features.
- **Resume:** Obtain a key from Google AI Studio and configure `GEMINI_API_KEY` in Make settings → Environment variables. Then continue bootstrap and deployment verification. Those checks and live page and asset verification were not run.
