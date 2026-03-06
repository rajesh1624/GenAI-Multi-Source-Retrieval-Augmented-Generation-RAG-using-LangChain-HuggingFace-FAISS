# GenAI | Multi-Source Retrieval-Augmented Generation (RAG) using LangChain, HuggingFace & FAISS

## Project Overview

This project demonstrates the implementation of a multi-source Retrieval-Augmented Generation (RAG) pipeline that retrieves knowledge from multiple data sources and generates grounded responses using a Large Language Model.

The system ingests information from:

• Text files  
• PDF documents  
• Web pages  

These documents are converted into embeddings and stored in a FAISS vector database, enabling semantic retrieval of relevant information to support LLM responses.

---

## Architecture

Document Sources (TXT + PDF + Web)  
↓  
Document Loaders  
↓  
Metadata Tagging  
↓  
Text Chunking  
↓  
Embedding Generation (HuggingFace BGE-M3)  
↓  
FAISS Vector Database  
↓  
Retriever  
↓  
Context Retrieval  
↓  
Prompt Construction  
↓  
LLM Response Generation (LLaMA 3.1 via Groq)  
↓  
Answer + Source Attribution

---

## Key Features

• Multi-source document ingestion (TXT, PDF, Web)

• Semantic document chunking using RecursiveCharacterTextSplitter

• Embedding generation using HuggingFace BGE-M3

• Vector similarity search using FAISS

• Context retrieval for relevant knowledge

• Prompt augmentation for grounded response generation

• LLM inference using Groq-hosted LLaMA 3.1

• Source attribution for explainable responses

---

## Tech Stack

Python  
LangChain  
HuggingFace Embeddings  
FAISS Vector Database  
Groq  
LLaMA 3.1  
Generative AI  
Retrieval-Augmented Generation (RAG)

---

## Project Workflow

1. Install dependencies and configure the environment  
2. Load documents from text, PDF, and web sources  
3. Add metadata tags to identify document origin  
4. Merge documents into a unified corpus  
5. Split documents into semantic chunks  
6. Generate embeddings using HuggingFace models  
7. Store embeddings in FAISS vector database  
8. Configure retriever for semantic search  
9. Accept user queries  
10. Retrieve relevant document chunks  
11. Build context-aware prompt  
12. Generate response using LLaMA 3.1  
13. Display answer with source attribution  

---

## Conclusion

This project demonstrates a complete Retrieval-Augmented Generation pipeline integrating document ingestion, semantic retrieval, and LLM-based response generation.

By combining HuggingFace embeddings, FAISS vector storage, and Groq-hosted LLaMA models, the system enables context-grounded question answering across multiple knowledge sources, reflecting real-world AI system design patterns used in enterprise knowledge assistants and intelligent document search systems.
