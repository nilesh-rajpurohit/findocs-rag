# FinDocs RAG (work in progress)

A PDF Q&A assistant built with Gemini embeddings and ChromaDB. Ask questions about a financial PDF and get answers with page citations.

## Pipeline

1. Extract text from a PDF page by page (pypdf)
2. Split into overlapping chunks (800 characters, 150 overlap), each chunk keeps its page number
3. Create embeddings for every chunk (Gemini, in batches with retry on rate limits)
4. Store chunks, embeddings and page numbers in ChromaDB
5. Answer questions using the closest chunks, with source citations

## Status

- [x] PDF text extraction
- [x] Chunking with overlap
- [x] Embeddings in batches with rate-limit retry
- [x] ChromaDB collection tested on sample chunks
- [ ] Store all real chunks in ChromaDB
- [ ] Question answering with page citations

## Run

Open findocs_rag.ipynb in Google Colab, add GEMINI_API_KEY to Colab Secrets, upload your own PDF as report.pdf, and run the cells from top to bottom.

## Tech

Python, pypdf, google-genai (Gemini embeddings), ChromaDB
