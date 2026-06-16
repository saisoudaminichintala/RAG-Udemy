# Advanced RAG Techniques

A comprehensive learning resource for mastering advanced Retrieval-Augmented Generation (RAG) techniques, including data ingestion, vector embeddings, vector stores, advanced chunking strategies, hybrid search, and query enhancement methods.

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Module Descriptions](#module-descriptions)
- [Installation](#installation)
- [Usage](#usage)
- [Technologies & Tools](#technologies--tools)

## 🎯 Overview

This repository provides hands-on learning materials for implementing and understanding RAG systems. Each module contains Jupyter notebooks with explanations, code examples, and practical implementations of various RAG components.

### What is RAG?

Retrieval-Augmented Generation (RAG) is a technique that combines information retrieval with large language models to provide accurate, contextual responses. This course covers:

- **Data Ingestion**: Multiple file format parsing (PDF, DOC, CSV, Excel, JSON, Databases)
- **Vector Embeddings**: Creating and managing embeddings using OpenAI and other providers
- **Vector Stores**: Storing and retrieving embeddings efficiently (ChromaDB, FAISS, Pinecone, DataStax)
- **Advanced Chunking**: Semantic and context-aware text chunking strategies
- **Hybrid Search**: Combining dense and sparse retrieval methods
- **Query Enhancement**: Query expansion, decomposition, and HyDE techniques

## 📁 Project Structure

```
Advanced-RAG-Techniques/
├── 0-dataingestion/                    # Core data ingestion modules
│   ├── 1-dataingestion.ipynb           # Introduction to data ingestion
│   ├── 2-dataparsingpdf.ipynb          # PDF parsing techniques
│   ├── 3-dataparsingdoc.ipynb          # Word document parsing
│   ├── 4.csvexcelparsing.ipynb         # CSV and Excel file handling
│   ├── 5-jsonparsing.ipynb             # JSON and JSONL parsing
│   ├── 6-databaseparsing.ipynb         # Database query and parsing
│   │
│   └── data/                           # Raw data files for examples
│       ├── databases/                  # Database samples
│       ├── json_files/                 # JSON/JSONL samples
│       ├── pdf/                        # PDF files
│       ├── structured_files/           # CSV, Excel files
│       └── text_files/                 # Plain text documents
│
├── 1-vectorEmbedingsAndDatabases/      # Embedding generation
│   ├── embedings.ipynb                 # Basic embedding concepts
│   └── openAIembeddings.ipynb          # OpenAI embedding integration
│
├── 2-vectostores/                      # Vector storage solutions
│   ├── 1-chromadb.ipynb                # ChromaDB implementation
│   ├── 2-fiass.ipynb                   # FAISS vector store
│   ├── 3-othervectostores.ipynb        # Additional vector store options
│   ├── 4-datastaxdb.ipynb              # DataStax Astra DB
│   ├── 5-pinecone.ipynb                # Pinecone cloud service
│   ├── chroma_db/                      # ChromaDB stored data
│   ├── faiss_index/                    # FAISS index files
│   └── data/                           # Sample documents for testing
│
├── 3-advacnedchunking/                 # Advanced text chunking methods
│   ├── 1-semanticchunking.ipynb        # Semantic-aware chunking
│   └── langgraph_itro.txt              # LangGraph introduction
│
├── 4-hybridSearchStrategies/           # Hybrid search implementation
│   ├── 1-denseSparse.ipynb             # Dense + Sparse retrieval
│   ├── 2-reranking.ipynb               # Reranking strategies
│   ├── 3-mmr.ipynb                     # Maximal Marginal Relevance
│   ├── langchain_rag_dataset.txt       # RAG dataset documentation
│   └── langchain_sample.txt            # Sample implementations
│
├── 5-queryEnhancement/                 # Query optimization techniques
│   ├── 1-queryexpansion.ipynb          # Query expansion methods
│   ├── 2-querydecomposition.ipynb      # Breaking down complex queries
│   ├── 3-HyDE.ipynb                    # Hypothetical Document Embeddings
│   ├── output/                         # Generated output and results
│   └── langchain_crew_dataset.txt      # Crew AI dataset info
│
├── src/                                # Source code modules
│   └── codespaces_blank/
│       └── __init__.py
│
├── pyproject.toml                      # Project configuration
├── requirements.txt                    # Python dependencies
├── uv.lock                             # Dependency lock file
└── README.md                           # This file
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- pip or uv package manager
- Jupyter Notebook or JupyterLab
- API keys for external services (OpenAI, Pinecone, etc.) - optional for specific modules

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/saisoudaminichintala/Advanced-RAG-Techniques.git
   cd Advanced-RAG-Techniques
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
   
   Or using uv:
   ```bash
   uv pip install -r requirements.txt
   ```

4. **Set up environment variables**:
   Create a `.env` file in the root directory with your API keys:
   ```
   OPENAI_API_KEY=your_key_here
   PINECONE_API_KEY=your_key_here
   # Add other API keys as needed
   ```

5. **Launch Jupyter**:
   ```bash
   jupyter notebook
   # or
   jupyter lab
   ```

## 📚 Module Descriptions

### 0-1: Data Ingestion
Covers fundamental techniques for reading and parsing various data formats:
- **1-dataingestion.ipynb**: Introduction and overview
- **2-dataparsingpdf.ipynb**: Extract text from PDF files
- **3-dataparsingdoc.ipynb**: Parse Word documents
- **4-csvexcelparsing.ipynb**: Handle tabular data
- **5-jsonparsing.ipynb**: Process JSON and JSONL files
- **6-databaseparsing.ipynb**: Query and extract from databases

### 0-2: Vector Embeddings & Databases
Create numerical representations of text for semantic understanding:
- **embedings.ipynb**: Core embedding concepts and techniques
- **openAIembeddings.ipynb**: Using OpenAI's embedding API

### 0-3: Vector Stores
Learn different approaches to storing and querying embeddings:
- **chromadb.ipynb**: Lightweight open-source option
- **fiass.ipynb**: Facebook's similarity search library
- **othervectostores.ipynb**: Alternative implementations
- **datastaxdb.ipynb**: Enterprise database solution
- **pinecone.ipynb**: Cloud-based vector database

### 0-4: Advanced Chunking
Intelligent text splitting strategies:
- **semanticchunking.ipynb**: Chunking based on semantic meaning
- Preserves context and meaning across chunks

### 0-5: Hybrid Search Strategies
Combining multiple retrieval approaches:
- **denseSparse.ipynb**: Dense (semantic) + Sparse (keyword) retrieval
- **reranking.ipynb**: Ranking and filtering search results
- **mmr.ipynb**: Maximal Marginal Relevance for diversity

### 0-6: Query Enhancement
Improving search query effectiveness:
- **queryexpansion.ipynb**: Expanding queries with related terms
- **querydecomposition.ipynb**: Breaking complex queries into simpler ones
- **HyDE.ipynb**: Hypothetical document embeddings

## 🛠️ Technologies & Tools

### Core Libraries
- **LangChain**: LLM framework and RAG utilities
- **OpenAI**: GPT models and embeddings API
- **nbformat**: Jupyter notebook processing

### Vector Stores & Search
- **ChromaDB**: Embedded vector store
- **FAISS**: Similarity search library
- **Pinecone**: Cloud vector database
- **DataStax Astra**: Cassandra-based vector database

### Data Processing
- **pandas**: Data manipulation
- **PyPDF2/pdfplumber**: PDF parsing
- **python-docx**: Word document parsing
- **openpyxl**: Excel file handling

### LLM & NLP
- **LangGraph**: Graph-based LLM workflows
- **CrewAI**: Multi-agent collaboration

## 📖 Usage Examples

### Basic RAG Pipeline Example

```python
# 1. Load documents
from langchain.document_loaders import TextLoader
loader = TextLoader("path/to/document.txt")
documents = loader.load()

# 2. Split into chunks
from langchain.text_splitter import RecursiveCharacterTextSplitter
splitter = RecursiveCharacterTextSplitter(chunk_size=1000)
chunks = splitter.split_documents(documents)

# 3. Create embeddings
from langchain.embeddings import OpenAIEmbeddings
embeddings = OpenAIEmbeddings()
embedded_chunks = embeddings.embed_documents(chunks)

# 4. Store in vector database
from langchain.vectorstores import Chroma
vectorstore = Chroma.from_documents(chunks, embeddings)

# 5. Query
results = vectorstore.similarity_search("Your query here", k=3)
```

## 📝 Learning Path

**Recommended order of modules:**

1. Start with **Data Ingestion** (Module 0-1) to understand how to load various data types
2. Learn **Vector Embeddings** (Module 0-2) to create semantic representations
3. Explore **Vector Stores** (Module 0-3) to persist and retrieve embeddings
4. Master **Advanced Chunking** (Module 0-4) for better context preservation
5. Study **Hybrid Search** (Module 0-5) for improved retrieval
6. Optimize with **Query Enhancement** (Module 0-6) for better results

## 🔧 Configuration

Edit `pyproject.toml` to manage project settings and dependencies:
```toml
[project]
name = "Advanced-RAG-Techniques"
version = "1.0.0"
```

## 📦 Dependencies

All dependencies are listed in `requirements.txt`. Key packages include:
- langchain
- openai
- chromadb
- faiss-cpu (or faiss-gpu)
- pinecone-client
- pandas
- jupyter

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Submit issues and bug reports
- Suggest improvements
- Add new modules or examples
- Improve documentation

## 📄 License

This educational material is provided for learning purposes.

## 🎓 Learning Resources

- **LangChain Documentation**: https://python.langchain.com/
- **OpenAI API**: https://platform.openai.com/docs/
- **ChromaDB**: https://docs.trychroma.com/
- **FAISS**: https://faiss.ai/
- **Pinecone**: https://docs.pinecone.io/

## 📞 Support

For questions or issues:
1. Check existing notebooks for similar examples
2. Review the documentation in `.txt` files
3. Refer to external library documentation
4. Open an issue on GitHub

---

**Happy Learning! 🚀**

Last Updated: June 2026
