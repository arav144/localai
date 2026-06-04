# LocalAI RAG Chat

LocalAI RAG Chat is a Python-based Retrieval-Augmented Generation (RAG) application that allows users to chat with their own documents using local AI models. The system can process PDFs, DOCX files, CSV datasets, text files, and large document collections by converting them into vector embeddings stored in ChromaDB.

Users can ask questions in natural language and receive context-aware responses generated from their uploaded documents. Since the entire workflow runs locally, no API key or cloud service is required, ensuring complete privacy and zero API costs.

## Features

* Chat with PDFs, DOCX, CSV, TXT, and other documents
* Retrieval-Augmented Generation (RAG)
* ChromaDB vector database integration
* Local AI model support
* No API key required
* Fully offline operation
* Fast semantic document search
* Private and secure document processing
* Supports large datasets and knowledge bases

## Requirements

* Python 3.10+
* pip
* Virtual Environment (Recommended)

## Installation

### Clone the Repository

```bash
git clone https://github.com/arav144/localai.git
cd localai
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## Running the Application

```bash
python app.py
```

or

```bash
python main.py
```

(Use the appropriate startup file available in the project.)

## How It Works

1. Upload PDF, DOCX, CSV, or TXT files.
2. Documents are processed and split into chunks.
3. Chunks are converted into embeddings.
4. Embeddings are stored in ChromaDB.
5. Relevant content is retrieved for each user query.
6. The local AI model generates answers based on retrieved context.

## Supported Formats

* PDF
* DOCX
* CSV
* TXT
* Markdown
* Large Text Documents

## Use Cases

* Research Assistant
* Enterprise Knowledge Base
* E-book Chat
* CSV Data Exploration
* Technical Documentation Search
* Offline AI Assistant

## Advantages

* No API costs
* Complete data privacy
* Offline functionality
* Fast document retrieval
* Local processing
* Scalable knowledge management

## Repository

https://github.com/arav144/localai

## Author

Developed by Arav Jha.
