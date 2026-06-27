<div align="center">

# 🎬 AI Video Assistant

### Transform Any Video into an Intelligent Conversational Knowledge Base using Generative AI, LangChain & Retrieval-Augmented Generation (RAG)

<p align="center">

<img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=600&size=24&duration=3500&pause=1000&color=6C63FF&center=true&vCenter=true&width=900&lines=AI+Video+Assistant;Speech-to-Text+%7C+Video+Summarization;RAG+Powered+Conversational+AI;Built+with+LangChain+%2B+Mistral+AI+%2B+Whisper" />

</p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![LangChain](https://img.shields.io/badge/LangChain-Framework-success?style=for-the-badge)
![Mistral](https://img.shields.io/badge/Mistral-AI-orange?style=for-the-badge)
![Whisper](https://img.shields.io/badge/OpenAI-Whisper-black?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/VectorDB-ChromaDB-purple?style=for-the-badge)
![HuggingFace](https://img.shields.io/badge/HuggingFace-Embeddings-yellow?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Frontend-Streamlit-red?style=for-the-badge)

</p>

</div>

---

# 📌 Overview

AI Video Assistant is an enterprise-grade Generative AI application that transforms long-form videos into structured, searchable knowledge.

The system automatically extracts audio from YouTube videos or local files, generates accurate transcripts using Whisper, summarizes the content using Large Language Models, extracts actionable insights, and enables users to chat with the processed video using Retrieval-Augmented Generation (RAG).

Designed using modern LLM architecture, this project combines LangChain, Mistral AI, HuggingFace Embeddings, and ChromaDB to create an intelligent conversational assistant capable of understanding video content contextually.

---

# ✨ Key Features

✅ YouTube Video Processing

✅ Local Video Processing

✅ Automatic Audio Extraction

✅ Whisper Speech-to-Text

✅ Hinglish → English Translation

✅ AI Generated Video Title

✅ Intelligent Summarization

✅ Action Item Extraction

✅ Key Decision Detection

✅ Open Question Identification

✅ ChromaDB Vector Database

✅ HuggingFace Embeddings

✅ LangChain RAG Pipeline

✅ Conversational Video Chat

✅ Modern Streamlit Dashboard

---

# 🏗 System Architecture

```text
                    ┌──────────────────────┐
                    │  YouTube / Local Video │
                    └──────────┬───────────┘
                               │
                               ▼
                    Audio Extraction Layer
                               │
                               ▼
                   Whisper Speech Recognition
                               │
                               ▼
                    Transcript Generation
                               │
               ┌───────────────┼───────────────┐
               ▼               ▼               ▼
         AI Summary      Action Items    Key Decisions
               │               │               │
               └───────────────┼───────────────┘
                               ▼
                 HuggingFace Embedding Model
                               │
                               ▼
                     ChromaDB Vector Store
                               │
                               ▼
                     LangChain RAG Pipeline
                               │
                               ▼
                Conversational AI Assistant
```

---

# ⚙ AI Pipeline

```text
Video Input

      │

      ▼

Audio Processing

      │

      ▼

Speech Recognition (Whisper)

      │

      ▼

Transcript

      │

      ▼

LLM Processing

      │

      ├── Title Generation

      ├── Summary Generation

      ├── Action Items

      ├── Key Decisions

      └── Open Questions

      │

      ▼

Embedding Generation

      │

      ▼

Vector Database

      │

      ▼

Retrieval-Augmented Generation

      │

      ▼

Interactive AI Chat
```

---

# 🧠 Tech Stack

## Programming

- Python

## Large Language Models

- Mistral AI

## AI Framework

- LangChain

## Speech Recognition

- OpenAI Whisper

## Vector Database

- ChromaDB

## Embeddings

- HuggingFace Sentence Transformers

## Translation

- Deep Translator

## Frontend

- Streamlit

## Audio Processing

- FFmpeg
- yt-dlp
- pydub

---

# 📂 Project Structure

```text
AI-Video-Assistant

│

├── app.py

├── main.py

├── requirements.txt

├── .env

│

├── core/

│ ├── transcriber.py

│ ├── summarizer.py

│ ├── extractor.py

│ ├── rag_engine.py

│

├── utils/

│ └── audio_processor.py

│

└── README.md
```

---

# 🚀 Installation

```bash
git clone https://github.com/YourUsername/AI-Video-Assistant.git

cd AI-Video-Assistant

pip install -r requirements.txt
```

Run the application

```bash
streamlit run app.py
```

---

# 💬 Example Workflow

1. Paste YouTube URL

2. Click Analyse

3. Audio is extracted

4. Whisper generates transcript

5. AI summarizes content

6. Action items are detected

7. Key decisions are extracted

8. Open questions are identified

9. ChromaDB stores embeddings

10. Ask questions naturally using RAG Chat

---

# 🎯 Real World Applications

- Meeting Intelligence

- Educational Video Analysis

- Interview Review

- Corporate Knowledge Management

- Training Video Assistant

- Lecture Summarization

- Research Video Analysis

- Content Understanding

---

# 🔮 Future Enhancements

- Multi-language Support

- Speaker Diarization

- Live Meeting Assistant

- Voice-to-Voice AI Chat

- Cloud Deployment

- Authentication

- Team Collaboration

- Export to PDF / DOCX

---

# 👨‍💻 Author

## Om Chavan

**Machine Learning | Data Science | Generative AI Developer**

---

<div align="center">

### ⭐ If you found this project useful, consider giving it a Star ⭐

Building intelligent AI applications with LangChain, LLMs and Retrieval-Augmented Generation.

</div>
