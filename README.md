# FileBrain 🧠

A self-hosted, offline-first personal knowledge repository.

FileBrain acts as your second brain, letting you ingest documents, PDFs, webpages, tweets, and emails into a central SQLite/ChromaDB store. Local LLM agents (powered by Ollama) run in the background to automatically tag and summarize your knowledge. You can then chat with the Librarian agent to retrieve information from your library using RAG.

## Features
- **Ingestion**: Web Upload, URL scraper, Telegram Bot listener, Email IMAP Poller.
- **Auto-Tagging & Summarization**: Agents run in the background (configurable via APScheduler) to summarize and tag everything.
- **Librarian Chat**: Ask questions and chat with your files directly.
- **Obsidian Sync**: Export your entire library into formatted Markdown files with YAML frontmatter straight into your Obsidian Vault.
- **100% Local**: Powered by `llama3.2` running via Ollama. No APIs required.

## Getting Started (Docker)

1. Rename `.env.example` to `.env` and fill in any optional values (Telegram token, Email password, Obsidian Path).
2. Start the stack:
   ```bash
   docker compose up --build -d
   ```
3. Open `http://localhost:8000` to access the web UI.

Note: Upon first boot, Ollama will automatically pull the configured model `llama3.2` when the agents attempt to query it. This might take a few minutes depending on your internet connection.

## Manual Setup (Dev Mode)

1. Make sure Ollama is running (`ollama serve`).
2. Install Python dependencies:
   ```bash
   pip install -e .
   ```
3. Run the development server:
   ```bash
   uvicorn filebrain.main:app --host 0.0.0.0 --port 8000 --reload
   ```
# filebrain
