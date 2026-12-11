# PDF Insights Agent

Ask questions about any PDF and get answers from an LLM that runs **entirely on your machine**.
There are no API keys, and the document never leaves your laptop.

Upload a PDF in the Streamlit app. Its text is chunked, embedded and indexed in FAISS, and a
LangChain agent backed by **Mistral (via Ollama)** answers your questions from the most
relevant passages. Follow-up questions work, and the conversation is shown as a chat.

## How it works

```
PDF ──pdfplumber──► text ──chunk (1000 chars, 100 overlap)──► MiniLM embeddings ──► FAISS index
                                                                                     │
question ──► LangChain ReAct agent ──calls tool──► QueryPDFDatabase ── top-k chunks ─┘
                       │                                   │
                       └──────── answer ◄── Mistral (Ollama) ◄── prompt = context + question
```

| Step | Implementation |
|---|---|
| Text extraction | `pdfplumber`, page by page (`utils/pdf_utils.py`) |
| Chunking | LangChain `RecursiveCharacterTextSplitter` |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` (runs locally) |
| Vector store | FAISS, persisted to `vector_store/` (`rag_tools.py`) |
| Retrieval as a tool | the retriever is wrapped as a LangChain `Tool` so the agent decides when to look things up |
| LLM | Mistral 7B served by Ollama |
| UI | Streamlit with chat history in session state (`app.py`) |

## Run it

Prerequisites: Python 3.10+ and [Ollama](https://ollama.com/download).

```bash
ollama pull mistral

python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

streamlit run app.py          # web UI at http://localhost:8501
# or
python main.py                # terminal Q&A over sample.pdf (simple RetrievalQA chain)
```

## Project structure

```
app.py              Streamlit UI: upload, index, agent, chat
rag_tools.py        FAISS create/load + retrieval tool for the agent
qa_agent.py         Minimal RetrievalQA chain used by the CLI
main.py             Command-line entry point
utils/pdf_utils.py  PDF → text
```

## How it evolved

The project was built in phases on feature branches and merged through pull requests:

1. **Text extraction:** pdfplumber pipeline
2. **QA with an LLM:** first on the OpenAI API, then **moved to a local Mistral model via
   Ollama** for privacy and zero cost
3. **Streamlit UI:** upload a PDF and ask questions in the browser
4. **RAG phase 2:** persistent FAISS index, retrieval exposed as an agent tool, multi-turn chat

## Next steps

- Show the source page numbers alongside each answer
- Index several PDFs at once, with per-document filtering
- Cache the index per file so a PDF isn't re-embedded on every rerun
- Add an evaluation set to measure answer quality across chunk sizes and models
