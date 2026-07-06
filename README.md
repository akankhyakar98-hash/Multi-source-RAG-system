# Multi-source-RAG-system
Multi-Source Knowledge Retrieval and Answer Generation System is a Streamlit-based application that enables users to interactively ask questions about the content of uploaded documents (PDF, DOCX, TXT) or web URLs. It leverages Retrieval-Augmented Generation (RAG) techniques, vector embeddings, and LLMs to provide accurate, context-aware answers.

---
## Features
- **Multi-source RAG**: Query across multiple uploaded files or URLs.
- **Supported formats**: PDF, DOCX, TXT, and web pages.
- **Modern UI**: Built with Streamlit for an interactive chat experience.
- **Vector Search**: Uses sentence-transformers for efficient retrieval.
- **LLM Integration**: Uses Together AI's llama-3.3-70b-versatile for answer generation.
- **Session Memory**: Maintains chat history for context.

---
## Installation
1. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```
2. **Set up environment variables:**
   - Create a `.env` file in the root directory with the following keys:
     ```env
     GROQ_API_KEY=your_Groq_api_key
     
 ```
## Usage

1. **Start the Streamlit app:**
   Access the Live Demo (Fastest)
If the backend server is currently running, you can access the interactive interface directly via the public Cloudflare tunnel URL: Your tunnel url https://lane-sku-claimed-thumb.trycloudflare.com

2. **Interact with the chatbot:**
   - Upload files or enter URLs in the sidebar.
   - Ask questions in the main chat window.
   - View answers and chat history.

---
---

## How It Works

1. **Load Documents**: Upload files or enter URLs. Documents are loaded and parsed using Llmaindex loaders.
2. **Create Vector Store**: Documents are split into chunks and embedded using HuggingFace models. FAISS is used for fast similarity search.
3. **Ask Questions**: User queries are matched to relevant document chunks via vector search.
4. **Generate Answers**: The LLM (llama-3.3-70b-versatile) generates answers using the retrieved context.

---

## Requirements

- Python 3.8+
- [Groq AI API Key](https://www.groq.ai/)
---
## Troubleshooting

- **API errors**: Check your secret API keys .
- **Vector store issues**: Delete the `data/vector_store/` folder to reset embeddings.
- **streamlit running issues**: Delete the streamlit created file and restart the streamlit independencies.

---
