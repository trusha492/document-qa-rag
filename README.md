
# 📚 Document AI Assistant - RAG Based Chatbot

An intelligent document question-answering application powered by
Retrieval-Augmented Generation (RAG), Google Gemini, LangChain,
Hugging Face Embeddings, and ChromaDB.

The application allows users to upload multiple documents, ask
questions in natural language, receive context-aware answers,
and view source citations through an interactive chatbot interface.

## 🚀 Features

- Multiple PDF and TXT document uploads
- AI-powered document question answering
- Retrieval-Augmented Generation (RAG)
- Semantic similarity search
- Local Hugging Face embeddings
- Persistent vector storage using ChromaDB
- Google Gemini LLM integration
- Conversational memory for follow-up questions
- Session-based chat history
- Source citations with filenames and page numbers
- Interactive Streamlit chatbot interface
- Clear chat history functionality

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Programming language |
| LangChain | RAG pipeline and LLM integration |
| Google Gemini | Answer generation |
| Hugging Face | Local embedding models |
| Sentence Transformers | Text embeddings |
| ChromaDB | Vector database |
| Streamlit | User interface |
| PyPDF | PDF text extraction |
| Python-dotenv | Environment configuration |
| Git & GitHub | Version control |

## 🧠 System Architecture

```text
PDF / TXT Documents
        |
        v
Document Loading
        |
        v
Text Extraction & Chunking
        |
        v
Hugging Face Embeddings
        |
        v
ChromaDB Vector Database
        |
        v
Similarity-Based Retrieval
        |
        v
Google Gemini LLM
        |
        v
Answer + Source Citations
        |
        v
Streamlit Chat Interface
```

## 📁 Project Structure

```text
document-qa-rag/
|
|-- data/
|   |-- documents/
|   |-- chroma_db/
|
|-- src/
|   |-- document_loader.py
|   |-- text_splitter.py
|   |-- embeddings.py
|   |-- vector_store.py
|   |-- retriever.py
|   |-- qa_chain.py
|
|-- app.py
|-- ingest.py
|-- requirements.txt
|-- .env.example
|-- .gitignore
|-- README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/document-qa-rag.git
cd document-qa-rag
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

For Linux or macOS:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root.

```env
GOOGLE_API_KEY=your_gemini_api_key
```

Get your Gemini API key from:

https://aistudio.google.com/apikey

An optional Hugging Face token can also be configured:

```env
HF_TOKEN=your_huggingface_token
```

Never commit your actual API keys to GitHub.

### 5. Run the application

```bash
streamlit run app.py
```

Open the application in your browser:

http://localhost:8501

## 📖 How to Use

1. Launch the Streamlit application.
2. Upload one or more PDF or TXT documents.
3. Click Process Documents.
4. Enter a question related to the documents.
5. Receive an AI-generated answer.
6. Expand View Sources to inspect document references.
7. Ask follow-up questions using conversation memory.
8. Clear chat history to start a new conversation.

## 🔍 How RAG Works

Retrieval-Augmented Generation combines information retrieval
with large language models to generate document-grounded answers.

1. Documents are loaded and converted into text.
2. Text is divided into smaller overlapping chunks.
3. Hugging Face converts the chunks into vector embeddings.
4. ChromaDB stores the vector embeddings.
5. Relevant chunks are retrieved using semantic similarity.
6. Retrieved context is passed to Google Gemini.
7. Gemini generates an answer with source references.

## 🤖 AI Models

### Embedding Model

- sentence-transformers/all-MiniLM-L6-v2
- Runs locally on the CPU
- Generates 384-dimensional embeddings
- Supports semantic similarity search

### Large Language Model

- Google Gemini 2.5 Flash
- Context-aware answer generation
- Follow-up question rewriting
- Document-grounded question answering

## 💬 Example Questions

- What is the main topic of this document?
- Summarize the uploaded PDF.
- What are the key findings of the research paper?
- Compare the two uploaded documents.
- Can you explain that in more detail?
- Which document contains this information?

## 📸 Application Screenshots

Add screenshots of the chatbot interface here.

<!--
![Application Interface](screenshots/dashboard.png)
![Document Question Answering](screenshots/chat.png)
![Source Citations](screenshots/sources.png)
-->

## ⚠️ Current Limitations

- Chat history is stored in the active Streamlit session.
- Scanned PDFs require OCR for text extraction.
- Gemini API usage is subject to quota limits.
- Generated answers and citations should be verified.
- Replacing indexed documents may require rebuilding the database.
- Retrieved document text is sent to the Gemini API.

## 🔮 Future Enhancements

- Persistent chat history using SQLite
- OCR support for scanned documents
- Individual document deletion
- Advanced retrieval and reranking
- RAG evaluation using Ragas
- User authentication
- Downloadable chat conversations
- Docker containerization
- Cloud deployment

## 🎯 Learning Outcomes

This project demonstrates practical knowledge of:

- Generative AI
- Large Language Models
- Retrieval-Augmented Generation
- Natural Language Processing
- Vector Embeddings
- Semantic Search
- Vector Databases
- Prompt Engineering
- Conversational AI
- Python Application Development

## 👨‍💻 Author

**Your Name**

- GitHub: https://github.com/trusha492
- LinkedIn: https://linkedin.com/in/trusha-tembhurne

## ⭐ Support

If you find this project useful, consider giving the
repository a star.