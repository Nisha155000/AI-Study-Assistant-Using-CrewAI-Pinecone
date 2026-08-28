# 🎓 AI Study Assistant Using CrewAI & Pinecone

An AI-powered **Study Assistant** that allows users to upload study materials (PDF, TXT, DOCX, Markdown), index document embeddings into **Pinecone** vector database, and perform reliable Q&A using a 3-agent **CrewAI** team.

![System Architecture](https://img.shields.io/badge/CrewAI-Multi--Agent-orange)
![Pinecone](https://img.shields.io/badge/Pinecone-VectorDB-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-WebUI-red)

---

## 🌟 Key Features

- **Document Processing & Vector Search**:
  - Ingests `.pdf`, `.txt`, `.md`, and `.docx` study materials.
  - Chunks text and generates vector embeddings.
  - Indexes chunks into **Pinecone** vector database with cosine similarity search (with local memory fallback).

- **Multi-Agent CrewAI Architecture**:
  - 🔍 **Research Agent**: Queries Pinecone for relevant source context, quotes, and excerpts.
  - 🧠 **Analysis Agent**: Synthesizes retrieved evidence into a structured, educational study response.
  - 🛡️ **Review Agent**: Fact-checks and checks grounding against source documents to prevent hallucination.

- **Dual Interfaces**:
  - 🌐 **Streamlit Web UI** (`app.py`): Drag-and-drop document upload, live indexing, interactive chat Q&A, and vector search tester.
  - 💻 **Command Line Interface** (`main.py`): Command-line tool for indexing files and running queries.

---

## 🛠️ Installation & Setup

### 1. Clone or Navigate to Project Directory
```bash
cd "c:/Users/DELL/Desktop/AI Study Assistant Using CrewAI & Pinecone"
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables
Copy `.env.example` to `.env` and fill in your API keys:

```ini
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=study-assistant-index
OPENAI_API_KEY=your_openai_api_key
# Or GEMINI_API_KEY=your_gemini_api_key
```

---

## 🚀 How to Run

### Option A: Streamlit Web UI
To launch the interactive web application:

```bash
streamlit run app.py
```

Open `http://localhost:8501` in your web browser.

### Option B: Command Line Interface (CLI)
Index a study material document:
```bash
python main.py --file path/to/study_guide.pdf
```

Ask a question:
```bash
python main.py --question "What are the core concepts covered in Chapter 2?"
```

Interactive shell mode:
```bash
python main.py --interactive
```

---

## 🤖 Agent Workflow Overview

```
[User Document Upload] ➔ [Chunking & Embedding] ➔ [Pinecone Vector DB]
                                                          │
[User Question] ➔ [Research Agent] ◄──────────────────────┘
                       │
                       ▼
               [Analysis Agent] ➔ [Review Agent] ➔ [Verified Output]
```

1. **Research Agent**: Invokes the `PineconeSearchTool` to retrieve top matching text chunks.
2. **Analysis Agent**: Transforms raw text excerpts into a clear, structured study explanation.
3. **Review Agent**: Cross-checks facts against retrieved source text and confirms accuracy before presenting the answer.
