# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Application

**Windows requires Git Bash** for all shell commands.

```bash
# Set up environment
cp .env.example .env   # then add your ANTHROPIC_API_KEY

# Start the server (handles deps automatically via uv)
bash run.sh
# or manually:
cd backend && uv run uvicorn app:app --reload --port 8000
```

- Web UI: `http://localhost:8000`
- API docs: `http://localhost:8000/docs`

On first startup, all `.txt` files in `docs/` are automatically loaded into ChromaDB. Already-indexed courses are skipped on subsequent starts.

## Architecture

This is a full-stack RAG system. The **backend** is a FastAPI app in `backend/`; the **frontend** is static HTML/JS/CSS in `frontend/`, served by FastAPI at `/`.

### Query Flow

1. `frontend/script.js` POSTs `{ query, session_id }` to `/api/query`
2. `app.py` creates a session if needed, then delegates to `RAGSystem.query()`
3. `rag_system.py` fetches conversation history, then calls `AIGenerator.generate_response()` with the `search_course_content` tool available
4. Claude makes **two API calls**: first to decide whether to search (tool_choice: auto), second to synthesize the final answer from search results
5. `search_tools.py` → `vector_store.py` → ChromaDB performs semantic search when Claude invokes the tool
6. Sources and response are returned to the frontend; sources render in a collapsible `<details>` block

### Key Design Decisions

- **Two ChromaDB collections**: `course_catalog` (course titles/metadata for fuzzy name resolution) and `course_content` (chunked lesson text for semantic search). When Claude passes a `course_name`, it is first resolved to an exact title via vector search on `course_catalog` before filtering `course_content`.
- **Tool-based RAG**: Claude decides whether to search at all. General knowledge questions are answered directly without hitting ChromaDB.
- **Session history is injected into the system prompt** (not as message history), formatted as `"User: ...\nAssistant: ..."` strings. Only the last 2 exchanges are kept (`MAX_HISTORY = 2`).
- **Chunking is sentence-aware**: chunks target 800 chars with ~100 char sentence-level overlap. The first chunk of each lesson is prefixed with `"Lesson N content: ..."` to preserve retrieval context.

### Configuration

All tunable parameters live in `backend/config.py` as a single `Config` dataclass: model name, chunk size/overlap, max search results, history length, ChromaDB path.

### Adding New Tools

Subclass `Tool` (ABC) in `search_tools.py`, implement `get_tool_definition()` (Anthropic tool schema) and `execute()`, then register with `ToolManager.register_tool()` in `rag_system.py`. The tool will automatically be passed to Claude on every query.

### Adding New Course Documents

Drop `.txt` files into `docs/` following the format:
```
Course Title: ...
Course Link: ...
Course Instructor: ...

Lesson 0: Introduction
Lesson Link: ...
<lesson content>

Lesson 1: ...
```
Restart the server — new courses are detected and indexed automatically.
