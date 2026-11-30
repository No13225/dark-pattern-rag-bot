# Dark Pattern RAG Bot

A retrieval-augmented chatbot that identifies dark patterns in website and app interfaces, with cited sources and actionable recommendations.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/No13225/dark-pattern-rag-bot/blob/main/notebooks/RAG02_dark_pattern_bot.ipynb)
![Gradio](https://img.shields.io/badge/Gradio-6.30-3f5f1f)
![FAISS](https://img.shields.io/badge/FAISS-IndexFlatIP-3f5f1f)
![LLM](https://img.shields.io/badge/LLM-GPT--OSS%20120B-3f5f1f)

![Demo](docs/screenshots/demo.png)

## Features

- **Three response modes**: scenario analysis, design review, and knowledge Q&A
- **Traceable citations**: answers reference document IDs (e.g. `[doc_007]`), with retrieval results and original sources viewable in the UI
- **Risk scoring**: severity rating derived from each document's `danger_level` metadata (1–5)
- **Grounded refusals**: explicitly states when the knowledge base lacks relevant information instead of guessing
- **Multi-turn context**: keeps the last 3 turns; short follow-up questions are merged with prior context for retrieval

## Architecture

```mermaid
flowchart LR
    A[Documents] --> B[EmbeddingGemma 2]
    B --> C[(FAISS Index)]
    Q[Query] --> D[EmbeddingGemma 2]
    D --> E{Top-k Retrieval}
    C --> E
    E --> F[Prompt + Context]
    F --> G[GPT-OSS 120B<br/>Groq via AIsuite]
    G --> H[Gradio UI]
```

| Component | Stack |
|---|---|
| Embedding | `google/embeddinggemma-2` (Sentence Transformers) |
| Vector Store | FAISS `IndexFlatIP`, cosine similarity |
| LLM | `groq:openai/gpt-oss-120b` via AIsuite |
| UI | Gradio 6 Blocks |

## Knowledge Base

29 documents (Traditional Chinese) covering 18 dark pattern types, regulations (FTC staff report, EU DSA Article 25), 3 enforcement cases, plus an evaluation checklist and a consumer self-protection guide. See [`data/docs/`](data/docs/).

## Project Structure

```
├── notebooks/
│   ├── RAG01_build_knowledge_base.ipynb   # Embed documents and build the FAISS index
│   └── RAG02_dark_pattern_bot.ipynb       # Retrieval, generation, and Gradio UI
├── data/
│   ├── docs/                              # Knowledge base documents (TXT)
│   ├── dark_patterns_docs.zip             # Source document archive
│   └── rag-data.zip                       # Prebuilt vector index
└── docs/screenshots/
```

## Quick Start

1. Open `RAG02_dark_pattern_bot.ipynb` in Colab
2. Add a `Groq` entry to Colab Secrets ([get an API key](https://console.groq.com/keys))
3. Run all cells and use the Gradio interface

To rebuild the index, run `RAG01_build_knowledge_base.ipynb` with `data/dark_patterns_docs.zip` as input.

## Disclaimer

For educational and research purposes only. Responses do not constitute legal advice. Risk scores are subjective assessments by the author.

## References

- [Deceptive Patterns](https://www.deceptive.design/types)
- [FTC — Bringing Dark Patterns to Light (2022)](https://www.ftc.gov/system/files/ftc_gov/pdf/P214800%20Dark%20Patterns%20Report%209.14.2022%20-%20FINAL.pdf)
- [EU Digital Services Act](https://eur-lex.europa.eu/eli/reg/2022/2065/oj)
