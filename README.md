# Harsh_Bank-Chatbot
AI-powered banking chatbot showcasing iterative development, performance optimization, functional testing, and LangSmith-based execution tracing.

# Banking AI Chatbot | PDF-Based RAG

A banking-focused AI chatbot built using **Retrieval-Augmented Generation (RAG), LangChain, Hugging Face Embeddings, FAISS, Groq LLM, and LangSmith**.

This project demonstrates the iterative development of a document-based question-answering system across three versions, focusing on modular architecture, retrieval optimization, vector database persistence, and LLM observability.

## 1. Project Overview

The Banking AI Chatbot is a PDF-based Retrieval-Augmented Generation (RAG) application designed to answer banking-related questions using information retrieved from an uploaded document.

Instead of relying entirely on the LLM's pretrained knowledge, the application retrieves relevant document content and provides it to the language model as context.

The project was developed in three iterations to demonstrate improvements in code organization, embedding model selection, vector database management, and execution tracing.

### Project Objectives

- Build a document-based AI chatbot using RAG.
- Implement semantic search using Hugging Face embeddings.
- Store and retrieve document embeddings using FAISS.
- Generate contextual responses using Groq LLM.
- Improve code modularity across development versions.
- Implement vector index persistence and caching.
- Monitor chatbot execution using LangSmith.
- Evaluate chatbot responses through structured testing.

## 2. Technology Stack

| Component | Technology |
|-----------|------------|
| Programming Language | Python |
| Development Environment | Google Colab |
| LLM Framework | LangChain |
| Large Language Model | GPT-OSS-20B via Groq |
| Embedding Models | Hugging Face Sentence Transformers |
| Vector Database | FAISS |
| Document Loader | PyPDFLoader |
| Text Splitting | RecursiveCharacterTextSplitter |
| Observability | LangSmith |
| Deep Learning Framework | PyTorch |
| Document Storage | Google Drive (Final Version) |

## 3. RAG Architecture

The chatbot follows a Retrieval-Augmented Generation architecture.

### Document Processing

1. Load the banking PDF document.
2. Extract document text using PyPDFLoader.
3. Split the document into smaller chunks.
4. Generate vector embeddings using Hugging Face.
5. Store document embeddings in FAISS.
6. Persist the vector index for reuse in the final version.

### Question Answering

1. Accept a question from the user.
2. Convert the question into an embedding.
3. Retrieve the top four relevant document chunks.
4. Combine the retrieved context with the question.
5. Send the prompt to the Groq LLM.
6. Generate a context-grounded response.
7. Capture execution traces using LangSmith.

### Architecture Flow

**Banking PDF → PDF Loader → Text Chunking → Hugging Face Embeddings → FAISS Vector Database → Similarity Retrieval → Prompt Construction → Groq LLM → Generated Response**

LangSmith provides observability into selected execution steps.

## 4. Project Development Versions

The project contains three development versions.

### Version 1: Initial RAG Implementation

**Notebook:** `src/Harsh_Bank_1.ipynb`

**Features:**

- PDF document loading.
- Recursive text splitting.
- Hugging Face embeddings.
- FAISS vector database.
- Similarity-based retrieval.
- Groq LLM integration.
- Basic LangChain RAG pipeline.
- LangSmith tracing configuration.
- Single-question execution.

**Embedding Model:** `sentence-transformers/all-mpnet-base-v2`

This version establishes the initial RAG workflow.

### Version 2: Modular RAG Implementation

**Notebook:** `src/Harsh_Bank_2.ipynb`

**Improvements:**

- Modular document-loading functions.
- Separate text-splitting functionality.
- Reusable vector database creation.
- Smaller embedding model.
- Function-level LangSmith tracing.
- Improved code organization.

**Embedding Model:** `sentence-transformers/all-MiniLM-L6-v2`

**Note:** The reviewed Version 2 export defines the RAG chain but does not execute the final question-answering invocation.

### Version 3: Final Optimized Implementation

**Notebook:** `src/Harsh_Bank_Final.ipynb`

**Key Improvements:**

- Google Drive integration.
- Persistent FAISS vector database.
- SHA-256-based cache identification.
- Reuse of previously created vector indexes.
- Modular document-processing pipeline.
- Detailed LangSmith tracing.
- Retrieval metadata.
- Source page information in retrieved context.
- Interactive question-answering loop.
- LLM temperature configured to 0.

The final version focuses on reducing unnecessary index rebuilding, improving code maintainability, and increasing execution visibility.

Performance and response-quality improvements will be validated through structured testing.

## 5. Repository Structure

**Banking-AI-Chatbot/**

- `README.md`
- `requirements.txt`
- `.gitignore`
- `.env.example`

**src/**
- `Harsh_Bank_1.ipynb`
- `Harsh_Bank_2.ipynb`
- `Harsh_Bank_Final.ipynb`

**tests/**
- `test_cases.json`
- `test_results.md`
- `evaluation_report.md`

**docs/**
- `architecture.md`
- `version_comparison.md`
- `limitations.md`

**langsmith_tracing/**
- `README.md`
- `01_Execution_Tracing.md`
- `02_Response_Evaluation.md`

**langsmith_tracing/screenshots/**
- `trace_overview.png`
- `execution_flow.png`
- `response_trace.png`
- `evaluation_results.png`

**assets/**
- `chatbot_demo.png`
- `architecture_diagram.png`

**Note:** Documentation, testing evidence, and screenshots will be added as their respective development phases are completed.

## 6. LangSmith Tracing

LangSmith is integrated to provide execution visibility.

The implementation supports tracing of selected stages, including:

- PDF loading.
- Document splitting.
- Vector database creation.
- Vector database loading.
- RAG pipeline initialization.
- Question-answering execution.

### Planned Trace Documentation

The `langsmith_tracing/` directory will contain:

- Execution trace screenshots.
- Retrieval observations.
- LLM execution details.
- Response evaluation evidence.
- Observed latency information.
- Identified errors and limitations.

Actual trace screenshots and observations will be added after running the evaluation scenarios.

## 7. Testing and Evaluation

Testing will focus on validating chatbot behavior across realistic banking-document questions.

### Planned Testing Categories

1. Document-based factual questions.
2. Questions requiring information retrieval.
3. Questions with insufficient document context.
4. Out-of-scope questions.
5. Ambiguous user queries.
6. Response consistency.
7. Retrieval relevance.
8. Response latency.

### Evaluation Criteria

- Answer relevance.
- Factual correctness against the source document.
- Context grounding.
- Appropriate handling of unknown answers.
- Retrieval quality.
- Execution latency.
- Error handling.

Evaluation results will be documented in:

`tests/evaluation_report.md`

Only observed and verified results will be reported.

## 8. Current Limitations

- The chatbot depends on the quality of the uploaded PDF.
- Retrieval may not always return the most relevant context.
- The application is currently designed for Google Colab.
- The chatbot does not access live banking systems.
- Response accuracy has not yet been formally benchmarked.
- The final response does not enforce source citations.
- LangSmith tracing does not independently guarantee answer accuracy.
- Production deployment and automated regression testing are not implemented.

## 9. Future Improvements

Potential future enhancements include:

- Automated chatbot evaluation.
- Improved source citation handling.
- Retrieval quality benchmarking.
- Cold-start versus cached-index latency comparison.
- Additional document support.
- Improved exception handling.
- A user-friendly chatbot interface.

## 10. Key Learning Outcomes

This project demonstrates practical experience with:

- Retrieval-Augmented Generation.
- LangChain pipelines.
- Hugging Face embeddings.
- Vector similarity search.
- FAISS index persistence.
- LLM integration.
- Modular Python development.
- LangSmith observability.
- AI application testing and evaluation.

## 11. Project Purpose

This project is part of a practical AI engineering portfolio focused on developing, testing, and improving LLM-powered applications.

It combines AI application development with a software quality engineering approach to demonstrate implementation, debugging, optimization, and evaluation skills.
