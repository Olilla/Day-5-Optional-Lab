# RAG OpenAI Native Lab

A RAG pipeline built using Cohere embeddings and generation, applied to the EU Trustworthy AI guidelines PDF.

## What it does

- Loads and chunks a PDF document into 434 chunks
- Generates embeddings using Cohere embed-english-v3.0
- Implements cosine similarity search to find relevant chunks
- Generates answers using Cohere command-r-08-2024 with source citations

## How to run

1. Add your API keys to a `.env` file with OPENAI_API_KEY and COHERE_API_KEY
2. Run all cells in `rag_openai_native.ipynb` in order

## File structure

| File | What it does |
|------|-------------|
| `rag_openai_native.ipynb` | Main notebook with complete RAG pipeline |