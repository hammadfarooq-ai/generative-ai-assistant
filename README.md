# Generative AI Assistant with RAG, LLMs, and Multimodal Inputs

## Overview
This project demonstrates how to build a **Generative AI Assistant** that integrates:

- **Retrieval-Augmented Generation (RAG)** using FAISS
- **Large Language Models (LLMs)** for context-aware responses
- **Structured output generation** (JSON)
- **Multimodal input support** (image embeddings via CLIP)

The assistant can retrieve relevant documents, generate grounded responses, and optionally process images to create embeddings.

---

## Features

1. **Retrieval Layer**
   - Embeddings generated using `SentenceTransformer`
   - Efficient similarity search with FAISS
2. **LLM Response Generation**
   - GPT-2 used for generating responses
   - Context from retrieval is added to the prompt
3. **Structured Output**
   - JSON formatted responses containing:
     - `question`
     - `context`
     - `response`
4. **Multimodal Input Processing**
   - Uses OpenAI CLIP model to process images
   - Generates embeddings for visual understanding

---

## Installation

```bash
# Clone the repo
git clone https://github.com/YourUsername/generative-ai-assistant.git
cd generative-ai-assistant

# Create virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt
