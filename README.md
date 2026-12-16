# FinDocs RAG

A PDF Q&A assistant built with Gemini embeddings and ChromaDB. Ask a question about a financial PDF and get an answer with page citations.

## Pipeline

1. Extract text from a PDF page by page (pypdf)
2. Split into overlapping chunks (800 characters, 150 overlap), each chunk keeps its page number
3. Create embeddings for every chunk (Gemini, in batches with retry on rate limits)
4. Store chunks, embeddings, page numbers and a report-type label (Consolidated / Standalone / Unknown) in ChromaDB
5. Retrieve the top matching chunks for a question and answer with Gemini, citing pages and report type

## Status

- [x] PDF text extraction
- [x] Chunking with overlap
- [x] Embeddings in batches with rate-limit retry
- [x] Chunks stored in ChromaDB with page and report-type metadata
- [x] Question answering with page citations
- [x] Keep table column headers together with the numbers

## Known limitations

- PDF tables are flattened into text, so a model can misread columns. Always verify numbers against the cited page.
- Report type is detected from keywords on each page; pages with neither or both words are labelled Unknown.
- Only text-based PDFs work. Scanned PDFs have no text layer, so pages come back empty.

## Run

1. Open `findocs_rag.ipynb` in Google Colab.
2. Add `GEMINI_API_KEY` to Colab Secrets (never paste the key in the notebook).
3. Upload your PDF as `report.pdf`.
4. Run the cells from top to bottom. The embedding cell takes a few minutes because of free-tier rate limits.

## Tech

Python, pypdf, google-genai (Gemini embeddings), ChromaDB
