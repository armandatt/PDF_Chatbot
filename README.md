# 📄 Ollama PDF Chatbot with ChromaDB

An AI-powered chatbot that lets you **chat with your PDFs**.  
This project uses:

- [Ollama](https://ollama.ai/) — for running LLMs locally (e.g., `llama3`, `mistral`, etc.).
- [LangChain](https://python.langchain.com/) — for building the PDF question-answering pipeline.
- [ChromaDB](https://www.trychroma.com/) — as the vector database to store and retrieve embeddings.
- [PyPDF2](https://pypi.org/project/PyPDF2/) — for extracting text from PDFs.

---

## 🚀 Features
- Upload one or more PDF documents.
- Store document embeddings in **ChromaDB** for fast retrieval.
- Ask questions in natural language about the PDFs.
- Get context-aware responses powered by Ollama.

---

## 🛠️ Installation

### 1️⃣ Clone the repo
```bash
git clone https://github.com/yourusername/pdf-chatbot.git
cd pdf-chatbot
