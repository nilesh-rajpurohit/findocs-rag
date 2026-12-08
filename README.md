# FinDocs RAG (work in progress)

A PDF Q&A assistant built with Gemini embeddings and ChromaDB.

## Pipeline

1. Extract text from a PDF page by page (pypdf)
2. Split into overlapping chunks (800 characters, 150 overlap)
3. Create embeddings (Gemini)
4. Store in ChromaDB with page numbers
5. Answer questions using the retrieved chunks, with source citations

## Status

Steps 1 and 2 done (PDF text extraction, chunking). Embeddings, ChromaDB and Q&A in progress.

## Run

Open findocs_rag.ipynb in Google Colab, add GEMINI_API_KEY to Colab Secrets, and upload your own PDF as report.pdf.
