# Open-source RAG stack for large-scale insurance PDFs

**Question:** Which chunking, embedding, LLM, and OCR to choose for *lakhs* (100k+) of
claims + policy PDFs — including cross-referencing ("interconnection") PDFs. **Open source only.**


> A quick note before the stack —
>
> Honestly, when you're dealing with lakhs of claims and policy PDFs, the model you pick
> matters far less than most people expect. I've seen teams obsess over which LLM to use
> and then get mediocre results, simply because the documents were parsed badly or the
> wrong clause was retrieved. So my advice is to spend your energy where it actually pays
> off: get the PDFs parsed cleanly first (tables and scans are where insurance docs fall
> apart), chunk along the document's own structure instead of blind token windows, and put
> a good hybrid search + reranker in front of the model. Do that, and even a mid-size open
> model gives you accurate, citable answers.
>
> On the "let the LLM do the chunking" idea — it's a good instinct and it genuinely helps
> on messy, unstructured files, but at your scale don't make it the default. Running an LLM
> across hundreds of thousands of documents just to decide chunk boundaries is slow and
> expensive; use it surgically on the hard ones and let structure-aware + hierarchical
> chunking handle the rest. For the interconnected PDFs, the trick isn't cramming linked
> docs together — it's capturing the references (policy no., endorsement no., doc id) as
> metadata at ingest so retrieval can follow the thread later.
>
> And keep cost sane by mixing model sizes: a small model for the bulk work (extraction,
> classification, metadata), a big one only for the final answer. Everything below is just
> this logic turned into concrete open-source choices.



**Short answer:** Docling/Marker (+ PaddleOCR for scans) → structure-aware hierarchical
chunking (LLM chunking only for messy docs) → **BGE-M3** embeddings with hybrid search →
**bge-reranker-v2-m3** → **Qwen2.5-72B / Llama 3.3 70B** for answers, a small model for
extraction.

---

## 1. OCR / parsing (most important for insurance docs)
Insurance docs are table-heavy and often scanned, so parsing quality sets the ceiling for everything downstream.

| Tool | Use it for |
|------|-----------|
| **Docling** (IBM) or **Marker** | Best open-source PDF → structured markdown; preserve layout, tables, headings, reading order |
| **PaddleOCR** | Scanned / image-only pages; strong on tables and multilingual (incl. Indian languages) |
| **Tesseract** | Fallback only — weak on tabular layouts |

**Route per document:** born-digital → Docling/Marker; scanned → PaddleOCR. Don't OCR everything blindly.

## 2. Chunking (refine "let the LLM do the chunks")
- **Structure-aware first:** split on the document's own structure (sections, clauses, tables), not fixed token windows. Insurance docs have clean clause boundaries — use them.
- **Hierarchical / parent-child:** embed small child chunks for precision, return the parent section for context. This is what makes clause-level Q&A accurate.
- **LLM-based semantic chunking only for the hard cases** (messy, unstructured docs). Running an LLM over hundreds of thousands of docs just to chunk is slow and costly — use it selectively, not as the default.
- **Interconnection PDFs:** capture cross-references as **metadata** (doc id, policy no., endorsement no.) at ingest so retrieval can follow links. A lightweight doc-relationship map beats stuffing linked docs into one chunk.

## 3. Embeddings (open source)
- **BGE-M3** — default here: multilingual, long-context, and emits **dense + sparse** vectors in one model, so you get **hybrid (keyword + semantic)** search for free. Great for legal/insurance terminology and mixed-language corpora.
- Alternatives: `multilingual-e5-large`, `gte-large`, `nomic-embed-text-v1.5`.

## 4. Reranker (don't skip — biggest quality lever)
- **bge-reranker-v2-m3** — rerank the top candidates before sending to the LLM. On clause-level questions this matters more than the LLM choice.

## 5. LLM (open source)
- **Qwen2.5-72B-Instruct** or **Llama 3.3 70B-Instruct** — final grounded answer; strong at extraction, citations, long context.
- **Smaller model (Qwen2.5-7B/14B or Llama 3.1 8B)** for high-volume cheap steps — metadata extraction, classification, the selective LLM-chunking. Reserve the 70B for generation. Mixing sizes keeps cost sane at lakhs scale.

## 6. Vector store (needed at this volume)
- **Qdrant** or **Milvus** — open source, hybrid search + metadata filtering.

---

## Pipeline at a glance
```
PDFs ──► parse/OCR (Docling/Marker | PaddleOCR)
      ──► structure-aware + hierarchical chunking (LLM only for messy docs)
      ──► metadata (doc id, policy no., cross-refs)
      ──► BGE-M3 embeddings (dense + sparse)
      ──► Qdrant/Milvus (hybrid search)
      ──► bge-reranker-v2-m3
      ──► Qwen2.5-72B / Llama 3.3 70B  → grounded, cited answer
```

## Why hybrid + reranker beats a bigger LLM
For insurance clause retrieval, the failure mode is almost always *retrieving the wrong
clause*, not *reasoning poorly over the right one*. Exact terms (policy numbers, section
codes, defined terms) need keyword matching; meaning needs vectors — hybrid gives both,
and the reranker fixes the final ordering. A larger LLM can't recover from a passage that
was never retrieved.
