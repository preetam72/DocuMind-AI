# DocuMind AI

An AI-powered document Q&A application that allows users to upload PDF files and ask questions about their contents. DocuMind AI uses the Google Gemini API to generate answers grounded in the uploaded document.

**Status:** In Progress  
**Live Demo:** Coming Soon

## Overview

Reading lengthy documents to find specific information can be time-consuming. DocuMind AI aims to make this easier by letting users ask questions in natural language and receive answers based on the content of their PDFs.

## Features

- [ ] Upload PDF documents and extract text
- [ ] Split extracted text into manageable chunks
- [ ] Retrieve relevant chunks based on user questions
- [ ] Generate document-grounded answers using Gemini API
- [ ] Display supporting source passages
- [ ] Interactive React chat interface
- [ ] Handle invalid and oversized PDF uploads
- [ ] Deploy the application

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | Python, Flask |
| AI Integration | Google Gemini API |
| Deployment | Vercel, Render |

## How It Works

1. The user uploads a PDF document.
2. The Flask backend extracts the document's text.
3. The extracted text is divided into smaller chunks.
4. When the user asks a question, relevant chunks are retrieved.
5. The question and retrieved context are sent to the Gemini API.
6. The generated answer and supporting source passage are returned to the React interface.

## Project Structure

```text
documind-ai/
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   └── package.json
├── docs/
│   └── screenshots/
└── README.md
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- Python 3.10 or newer
- Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/preetam72/DocuMind-AI.git
cd DocuMind-AI
```

### 2. Set up the backend

```bash
cd backend
python -m venv venv
```

Activate the virtual environment:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file using `.env.example` as a template and add your Gemini API key.

Start the backend:

```bash
flask run
```

### 3. Set up the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

## Environment Variables

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key |

**Security:** Never commit your `.env` file or expose your API key in frontend code.

## What I'm Learning

- PDF file handling and text extraction
- Text chunking and retrieval
- Prompt engineering and AI API integration
- Backend API development with Flask
- Error handling and application security

## Author

**Lolugu Guna Preetam Naidu**

- GitHub: https://github.com/preetam72
- LinkedIn: https://www.linkedin.com/in/guna-preetam-naidu-lolugu
