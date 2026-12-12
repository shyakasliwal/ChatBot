# PDF Chatbot using Streamlit, LangChain, Gemini & FAISS

This project is an AI-powered PDF Chatbot built using **Streamlit, LangChain, Google Gemini, and FAISS**. It allows users to upload one or multiple PDF documents and ask questions based on their content.

The application uses Google's Gemini Embedding Model to convert text into vector representations and FAISS for efficient similarity-based retrieval. The retrieved document chunks are then passed to Google's Gemini Flash model to generate context-aware answers.

## Features

- **Multiple PDF Uploads:** Upload multiple PDF documents through the Streamlit interface.
- **PDF Text Extraction:** Extract textual content from uploaded PDF files using PyPDF2.
- **Text Chunking:** Split extracted text into smaller chunks using RecursiveCharacterTextSplitter.
- **Vector Embeddings:** Generate embeddings using Google's `gemini-embedding-001` model.
- **Vector Database:** Store and retrieve document embeddings using FAISS.
- **Semantic Search:** Retrieve the top 5 most relevant document chunks based on user queries.
- **AI-Powered Responses:** Generate answers using Google's Gemini Flash model.
- **Context-Based Answering:** Answers are generated using retrieved PDF content. If the answer is unavailable in the context, the chatbot returns an appropriate message.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Streamlit | Interactive web interface |
| PyPDF2 | PDF text extraction |
| LangChain | LLM application orchestration |
| Google Gemini | Text embeddings and AI responses |
| FAISS | Vector storage and similarity search |
| RecursiveCharacterTextSplitter | Text chunking |
| Python-dotenv | Environment variable management |

## Project Architecture

The application follows a Retrieval-Augmented Generation (RAG) architecture.

1. **PDF Upload:** Users upload PDF documents through the Streamlit sidebar.
2. **Text Extraction:** PyPDF2 extracts text from the uploaded PDF pages.
3. **Text Splitting:** RecursiveCharacterTextSplitter divides the extracted text into chunks of 1000 characters with an overlap of 200 characters.
4. **Embedding Generation:** Google Gemini Embeddings converts each text chunk into a numerical vector.
5. **Vector Storage:** FAISS stores the generated embeddings locally in the `faiss_index` directory.
6. **Query Processing:** When a user asks a question, the query is converted into an embedding.
7. **Similarity Search:** FAISS retrieves the top 5 most relevant chunks using semantic similarity.
8. **Response Generation:** The retrieved context and user question are passed to Gemini Flash through a LangChain prompt chain.
9. **Answer Display:** The generated response is displayed in the Streamlit interface.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd pdfchatBot
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Google Gemini API Key

Create a `.env` file in the project root directory:

```env
GOOGLE_API_KEY=your_google_gemini_api_key
```

Get your API key from [Google AI Studio](https://aistudio.google.com/apikey).

### 5. Run the Application

```bash
streamlit run app.py
```

The application will start locally at:

```text
http://localhost:8501
```

## Project Structure

```text
pdfchatBot/
│
├── app.py                 # Main Streamlit application
├── requirements.txt       # Project dependencies
├── .env                   # Gemini API key
├── .gitignore             # Files excluded from Git
│
├── faiss_index/           # Locally persisted FAISS vector database
│   ├── index.faiss
│   └── index.pkl
│
└── venv/                  # Python virtual environment
```

The `faiss_index` directory is generated automatically after processing the uploaded PDFs. It is not included in the Git repository.

## How to Use

1. Start the Streamlit application.
2. Upload one or multiple PDF documents using the sidebar.
3. Click the **Submit & Process** button.
4. Wait until the application extracts text, generates embeddings, and creates the FAISS vector index.
5. Enter your question in the input field.
6. The application retrieves relevant information from the uploaded PDFs.
7. Gemini generates and displays an answer based on the retrieved context.

## Environment Variables

| Variable | Description |
|---|---|
| `GOOGLE_API_KEY` | API key used to access Google Gemini services |

## Future Improvements

- Maintain conversational history using Streamlit Session State.
- Support persistent chat sessions.
- Improve document retrieval using metadata filtering.
- Add source citations and page numbers to generated answers.
- Implement caching to optimize embedding and vector database loading.
- Support additional document formats.

## Conclusion

This project demonstrates the implementation of a Retrieval-Augmented Generation (RAG) pipeline using Streamlit, LangChain, Google Gemini, and FAISS.

By combining semantic search with Large Language Models, the application enables users to interact with PDF documents through natural language questions and receive context-aware responses.
