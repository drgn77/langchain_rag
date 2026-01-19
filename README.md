LangChain RAG – PDF Question Answering

This project demonstrates a simple Retrieval-Augmented Generation (RAG) pipeline built with LangChain.

The application:

loads PDF documents,

splits them into text chunks,

stores embeddings in a Chroma vector database,

allows querying documents using an LLM.
Requirements

Python 3.9+

OpenAI API key (required for querying)

Internet connection (for model download on first run)

Environment Variables

Create a .env file in the project root:

OPENAI_API_KEY=your_api_key_here
OPENAI_MODEL=gpt-4o-mini

Installation

Install all required dependencies:

pip install -r requirements.txt

Usage
1. Build the vector database

This step loads all PDF files from the data/ directory, splits them into chunks and stores embeddings in Chroma.

python build_vector_db.py

2. Query the documents

This step retrieves relevant chunks from the vector database and sends them to the LLM.

python query_rag.py

Notes

PDF files must contain selectable text (not scanned images).

The vector database is persisted locally using Chroma.

HuggingFace embeddings are generated locally.

The project follows the modern LangChain approach (LCEL instead of legacy RetrievalQA).

Disclaimer

This project is for educational and learning purposes.

Author

Created as a learning project for working with LangChain and Retrieval-Augmented Generation (RAG).