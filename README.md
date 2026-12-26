# 🧠 StudyMind AI – Intelligent PDF Question Answering System

StudyMind AI is an AI-powered learning assistant that allows users to upload PDF documents and ask questions based on their content. It uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from documents and generate context-aware answers.

Instead of manually searching through lengthy study materials, users can interact with their documents through a simple conversational interface.

## 🚀 Features

- **PDF Upload:** Upload PDF documents and process their content.
- **Intelligent Question Answering:** Ask questions and receive answers based on uploaded documents.
- **Semantic Search:** Retrieve relevant document chunks using vector embeddings.
- **RAG Pipeline:** Combines document retrieval with Large Language Model (LLM) generation.
- **Context-Aware Responses:** Generates answers using retrieved document context.
- **Interactive Interface:** Simple and user-friendly interface built with Streamlit.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | User interface |
| Hugging Face Transformers | Text processing and model support |
| Sentence Transformers | Text embeddings, if used in the implementation |
| Pinecone | Vector database |
| Groq | LLM inference |
| PyPDF | PDF text extraction |

*The technology list should be adjusted to match the packages and services actually used in the source code.*

## 🏗️ System Architecture

```text
          PDF Document
                |
                v
        PDF Text Extraction
                |
                v
        Text Chunking
                |
                v
        Embedding Generation
                |
                v
       Pinecone Vector Database
                |
                v
       User Asks a Question
                |
                v
       Query Embedding
                |
                v
       Semantic Retrieval
                |
                v
       Relevant Context
                |
                v
         Groq LLM
                |
                v
       Generated Answer
                |
                v
        Streamlit Interface
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/StudyMind-AI.git
```

### 2. Navigate to the project directory

```bash
cd StudyMind-AI
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure environment variables

Create a `.env` file in the project root directory.

Add the API credentials required by the application:

```env
GROQ_API_KEY=your_groq_api_key
PINECONE_API_KEY=your_pinecone_api_key
```

Use the exact environment variable names expected by your source code. Never commit your `.env` file to GitHub.

### 7. Run the application

```bash
streamlit run app.py
```

Open the application in your browser at:

```text
http://localhost:8501
```

## 📂 Project Structure

```text
StudyMind-AI/
│
├── app.py
├── embedder.py
├── queryprocessor.py
├── llm.py
├── requirements.txt
├── README.md
├── .gitignore
│
└── ...
```

*Add the remaining actual project files and folders to this structure.*

## 🔮 Future Improvements

- Support for multiple PDF documents.
- Conversation history and follow-up questions.
- Improved retrieval accuracy.
- Document summarization.
- Source references for generated answers.
- Support for additional document formats.

## 👨‍💻 Author

**Vignesh Kumar Das**

B.Tech – Computer Science and Engineering  
Specialization: Big Data Analytics

GitHub: https://github.com/YOUR_USERNAME

---

⭐ If you find this project useful, consider giving it a star!
