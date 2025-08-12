# RAG Chatbot - Chat with Multiple PDFs

A Retrieval-Augmented Generation (RAG) chatbot built with Streamlit that allows users to upload multiple PDF documents and ask questions about their content. The application uses the following tools and technologies:

- **Streamlit** for the interactive frontend
- **PyPDF2** for PDF text extraction
- **FAISS** for vector-based document search
- **Google Generative AI** for embeddings and chat responses
- **LangChain** for orchestration and framework support
- **RecursiveCharacterTextSplitter** for efficient text chunking

These tools work together to enable document processing, semantic search, and conversational AI within the app.

![App Screenshot](images/app.png)

## Features

- 📚 Upload and process multiple PDF files simultaneously
- 🤖 Chat with your documents using Google's Gemini AI
- 💾 Download conversation history as CSV
- 🔍 Vector-based document search using FAISS
- 💬 Interactive chat interface with conversation history
- 🔄 Reset and rerun functionality

## Requirements

- Python 3.8 or higher
- Google API Key for Generative AI

## Installation

1. Clone or download this repository
2. Create a virtual environment:

   ```bash
   python -m venv myenv
   ```

3. Activate the virtual environment:

   - On Windows:
     ```bash
     myenv\Scripts\activate
     ```

4. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

## Setup

1. Get a Google API Key:

   - Visit [Google AI Studio](https://ai.google.dev/)
   - Create an account and generate an API key

2. Run the application:
   ```bash
   streamlit run app.py
   ```

## Usage

1. **Enter API Key**: Input your Google API key in the sidebar
2. **Upload PDFs**: Upload one or multiple PDF files using the file uploader
3. **Process Documents**: Click "Submit & Process" to process the uploaded PDFs
4. **Ask Questions**: Type your questions in the text input field
5. **View Responses**: The AI will provide answers based on the content of your PDFs
6. **Download History**: Use the download button to save your conversation history as a CSV file

## Technology Stack

- **Frontend**: Streamlit
- **PDF Processing**: PyPDF2
- **Vector Store**: FAISS (Facebook AI Similarity Search)
- **Embeddings**: Google Generative AI Embeddings (embedding-001)
- **LLM**: Google Gemini 1.5 Flash
- **Framework**: LangChain
- **Text Splitting**: RecursiveCharacterTextSplitter

## Features Explained

### Document Processing

- Extracts text from uploaded PDF files
- Splits text into chunks for efficient processing
- Creates vector embeddings using Google's embedding model
- Stores embeddings in FAISS vector database

### Question Answering

- Uses similarity search to find relevant document chunks
- Employs Google's Gemini model for generating responses
- Provides context-aware answers based on document content
- Returns "answer not available in context" when information isn't found

### User Interface

- Clean, intuitive chat interface
- Conversation history with timestamps
- PDF file management
- Downloadable conversation logs

## Configuration

The application uses the following default settings:

- **Chunk Size**: 1000 characters
- **Chunk Overlap**: 1000 characters
- **Temperature**: 0.3 (for consistent responses)
- **Embedding Model**: models/embedding-001
- **Chat Model**: gemini-1.5-flash
