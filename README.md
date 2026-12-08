# Document Q&A Assistant (RAG)

A Retrieval-Augmented Generation (RAG) application that answers questions from PDF documents using semantic search and a Large Language Model (LLM). Answers include page-level citations so users can trace information back to the original document.

## Demo

![RAG Application Demo](rag-demo.png)

## Features

- Extracts and processes text from PDF documents.
- Splits documents into overlapping chunks.
- Generates embeddings using BGE-small.
- Uses FAISS for semantic similarity search.
- Generates answers using Qwen2.5-3B-Instruct.
- Provides source-page citations.
- Includes a Gradio interface for interactive question answering.
- Evaluates retrieval performance and answer accuracy.

## Tech Stack

Python | PyMuPDF | Sentence Transformers | FAISS | Hugging Face Transformers | Qwen2.5 | Gradio | Pandas | Matplotlib

## Retrieval Experiment

Different chunk sizes were evaluated to identify the best retrieval configuration.

| Chunk Size | Hit@1 | Hit@4 |
|---|---:|---:|
| 100 words | 80% | 95% |
| 200 words | 85% | 100% |
| 300 words | 60% | 85% |

The 200-word chunk size was selected.

## Answer Evaluation

The system was evaluated using 20 manually selected questions.

| Metric | Baseline | Improved |
|---|---:|---:|
| Strict Answer Accuracy | 30% | 60% |
| Partial-or-Better Accuracy | 70% | 95% |

The improved system increased strict accuracy by 30 percentage points.

## How It Works

1. Extract text from PDF pages.
2. Divide text into overlapping chunks.
3. Convert chunks into vector embeddings.
4. Store embeddings in a FAISS index.
5. Retrieve relevant passages for a question.
6. Generate an answer using the retrieved context.
7. Return the answer with source-page citations.

## Dataset

The project was tested using the Constitution of Pakistan PDF.

**Important:** The PDF version used in this experiment was modified up to 31 May 2018. This project is an educational demonstration, not a source of current law or legal advice.

## Limitations

- Evaluation uses a manually selected set of 20 questions.
- Query expansion includes document-specific rules.
- Answer quality depends on retrieval and LLM generation.
- The model requires GPU resources for practical execution.

## Future Improvements

- Support multiple PDF documents.
- Improve citation verification.
- Expand the evaluation dataset.
- Add document upload functionality.
- Improve retrieval and answer quality.

## Author

Addan Ali

