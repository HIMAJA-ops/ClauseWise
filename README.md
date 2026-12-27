# ClauseWise – AI-Powered Contract and Agreement Explainer

**ClauseWise** is an AI-powered contract understanding platform designed to simplify complex legal documents and make contractual information accessible to everyone.

It enables users to upload agreements, understand legal clauses, identify important obligations, detect potential risks, compare document versions, and interact with an AI assistant to obtain context-aware explanations.

The platform combines Natural Language Processing (NLP), Large Language Models (LLMs), document processing, and Retrieval-Augmented Generation (RAG) to transform complicated contractual language into clear and understandable insights.

> **Note:** ClauseWise is designed to support contract understanding and does not replace professional legal advice.

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Deployment](#deployment)
- [Security Considerations](#security-considerations)
- [Future Enhancements](#future-enhancements)
- [Disclaimer](#disclaimer)

---

## Overview

Legal agreements such as rental agreements, employment contracts, business agreements, service contracts, and Non-Disclosure Agreements (NDAs) often contain complex terminology and lengthy clauses.

Understanding these documents can be challenging for individuals without a legal background. Important details such as payment obligations, penalties, renewal conditions, termination procedures, and confidentiality requirements may be overlooked.

**ClauseWise** addresses this challenge through an intelligent document-understanding system that helps users:

- Understand complex contractual language.
- Generate simplified contract summaries.
- Identify important clauses and obligations.
- Detect potentially unclear or missing provisions.
- Compare different versions of agreements.
- Ask questions and receive document-based answers.
- Access contract explanations in multiple languages.

---

## Problem Statement

Traditional contracts are often difficult to understand because of complicated legal terminology, lengthy paragraphs, and conditions distributed across multiple sections.

Individuals may struggle to identify their rights, responsibilities, financial obligations, penalties, and termination conditions.

The objective of **ClauseWise** is to develop an intelligent platform that processes legal documents and converts their contents into simplified, structured, and actionable information using AI, NLP, and RAG-based document retrieval.

---

## Key Features

### 1. Document Upload and Processing

- Upload PDF and DOCX contract documents.
- Extract text from digital documents.
- Support scanned documents through OCR-based text extraction.
- Identify and organize document sections.
- Process uploaded documents for AI-powered analysis.

### 2. AI-Powered Contract Summarization

- Generate comprehensive contract summaries.
- Translate complex legal terminology into simple language.
- Identify the parties involved in an agreement.
- Summarize important contractual conditions.
- Highlight significant dates, obligations, and responsibilities.

### 3. Clause and Obligation Extraction

Identify and explain important contractual information, including:

- Responsibilities and obligations of each party.
- Payment terms, penalties, and additional charges.
- Contract duration and renewal conditions.
- Termination procedures and notice periods.
- Confidentiality and non-disclosure clauses.
- Important restrictions and conditions.

### 4. Risk and Missing Clause Identification

- Identify potentially unclear contractual provisions.
- Detect missing or commonly expected clauses.
- Highlight conditions that may require additional attention.
- Generate a checklist of important contractual terms to review.

### 5. Document Comparison

Compare two versions of an agreement to understand changes.

- Identify newly added clauses.
- Highlight deleted content.
- Detect modified terms and conditions.
- Present document differences in an understandable format.

### 6. AI Assistant with Retrieval-Augmented Generation (RAG)

- Ask questions about uploaded contracts.
- Retrieve relevant information from document content.
- Generate context-aware responses using RAG.
- Provide references to relevant document sections where supported.
- Reduce reliance on generic answers by grounding responses in uploaded documents.

### 7. Multilingual Support

- Generate contract explanations in supported languages.
- Improve accessibility for users with different language preferences.
- Help users understand contractual information in their preferred language.

### 8. Downloadable Reports

- Generate simplified contract explanation reports.
- Organize extracted clauses and obligations.
- Include important payment details and contractual dates.
- Allow users to download processed reports.

---

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML, CSS |
| Frontend Build Tool | Vite |
| Backend | Python, FastAPI |
| Database | MongoDB Atlas |
| AI and NLP | Large Language Models, NLP |
| LLM Integration | Groq API |
| Document Processing | PDF and DOCX processing |
| OCR | Tesseract OCR, Pytesseract |
| RAG Framework | LangChain (where implemented) |
| Vector Search | FAISS / Embeddings |
| Embedding Model | Sentence Transformers |
| Authentication | JWT Authentication |
| API Communication | REST APIs |
| Version Control | Git and GitHub |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |

---

## System Architecture

**ClauseWise** follows a modular client-server architecture in which the frontend, backend, database, and AI processing components work together.

### Architecture Workflow

```text
                 USER
                   |
                   v
          REACT FRONTEND (VITE)
              (VERCEL)
                   |
                   | REST API
                   v
           FASTAPI BACKEND
               (RENDER)
                   |
          +--------+---------+
          |        |         |
          v        v         v
       MongoDB   Document   Authentication
       Atlas     Processing    (JWT)
                    |
             +------+------+
             |             |
             v             v
          Text/OCR      Embeddings
        Extraction          |
                            v
                       FAISS Vector
                         Search
                            |
                            v
                     RAG Pipeline
                            |
                            v
                       GROQ API
                            |
                            v
                    AI-Generated
                      Responses
                            |
                            v
                     REACT FRONTEND
```

### Architecture Components

**1. Presentation Layer**

- React-based user interface.
- User authentication and document upload.
- Contract summaries and AI chatbot interface.
- Display of extracted clauses and reports.

**2. Backend Layer**

- FastAPI REST API endpoints.
- User authentication and authorization.
- Document upload and processing.
- AI-powered contract analysis.
- RAG-based question answering.

**3. Database Layer**

- MongoDB Atlas for application data and user information.
- Document metadata and other persistent application records.

**4. AI and Retrieval Layer**

- Document text extraction and preprocessing.
- Embedding generation using Sentence Transformers.
- Vector retrieval using FAISS.
- Context-aware response generation through the Groq API.

---

## Project Structure

```text
ClauseWise/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── assets/
│   │   └── ...
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   └── .env.example
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── auth/
│   │   ├── documents/
│   │   ├── ai/
│   │   └── ...
│   ├── requirements.txt
│   ├── .env.example
│   └── ...
│
├── .gitignore
└── README.md
```

*The directory names above illustrate the project organization; adjust them to match the actual repository.*

---

## Installation and Setup

### Prerequisites

Ensure that the following tools are installed:

- Python 3.10 or later (use the version supported by your dependencies).
- Node.js and npm.
- Git.
- MongoDB Atlas account.
- Groq API key.

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Navigate into the project directory:

```bash
cd ClauseWise
```

### 2. Backend Setup

Navigate to the backend folder:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the environment.

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install the frontend dependencies:

```bash
npm install
```

---

## Environment Configuration

Create local environment files using the provided examples.

### Backend Environment Variables

Create `backend/.env`:

```env
APP_ENV=development

MONGODB_URI=your_mongodb_connection_string
DATABASE_NAME=contract_explainer

JWT_SECRET=your_jwt_secret
JWT_ALGORITHM=HS256

ENCRYPTION_KEY=your_encryption_key

GROQ_API_KEY=your_groq_api_key

FRONTEND_URL=http://localhost:5173
COOKIE_SECURE=false
```

Include any additional variables required by your backend configuration.

### Frontend Environment Variables

Create `frontend/.env`:

```env
VITE_API_BASE_URL=http://localhost:8000/api
VITE_USE_MOCK_API=false
```

**Important:** Never commit actual `.env` files or expose API keys, database credentials, JWT secrets, or encryption keys in the frontend.

---

## Running the Application

### Start the Backend

From the backend directory, activate your virtual environment and execute:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Backend URL:

```text
http://localhost:8000
```

### Start the Frontend

From the frontend directory:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

Once both servers are running, open the frontend URL in your browser to access ClauseWise.

---

## API Documentation

FastAPI provides interactive API documentation.

After starting the backend, access:

- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

These interfaces allow developers to explore and test the available API endpoints.

---

## Deployment

ClauseWise uses separate deployment services for the frontend and backend.

### Frontend Deployment – Vercel

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Select the `frontend` directory as the Root Directory.
4. Configure the build command as `npm run build`.
5. Set the output directory to `dist`.
6. Configure the required frontend environment variables.
7. Deploy the application.

### Backend Deployment – Render

1. Connect the GitHub repository to Render.
2. Create a new Web Service.
3. Select the `backend` directory as the Root Directory.
4. Configure the build command:

```bash
pip install -r requirements.txt
```

5. Configure the start command:

```bash
uvicorn app.main:app --host 0.0.0.0 --port $PORT
```

6. Add the required backend environment variables.
7. Deploy the backend service.

### Database Deployment – MongoDB Atlas

- Create a MongoDB Atlas cluster.
- Configure database access credentials.
- Configure network access for the deployed backend.
- Add the MongoDB connection string to the backend environment variables.

**Important:** Configure the deployed frontend URL in the backend CORS settings and ensure the frontend uses the deployed backend API URL.

---

## Security Considerations

- Store sensitive credentials in environment variables.
- Never expose API keys or database credentials in frontend code.
- Use secure authentication and authorization mechanisms.
- Validate uploaded files before processing.
- Restrict access to user-specific documents.
- Configure production CORS settings carefully.
- Use HTTPS for deployed services.

---

## Future Enhancements

- Support additional document formats.
- Improve multilingual document processing.
- Enhance clause classification and risk identification.
- Add advanced document comparison capabilities.
- Improve AI response accuracy and document references.
- Introduce additional accessibility features.

---

## Disclaimer

ClauseWise is an AI-powered tool designed to help users understand legal agreements through simplified explanations and document-based insights.

The information generated by the platform is intended for educational and informational purposes only. It does not constitute professional legal advice, and users should consult a qualified legal professional before making legal decisions.

---

**ClauseWise – Making Legal Agreements Easier to Understand Through AI.**