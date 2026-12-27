# ClauseWise – Backend

## Overview

The ClauseWise backend is built using **Python and FastAPI**. It provides REST APIs for user authentication, contract document upload, document processing, AI-powered contract analysis, document comparison, and report generation.

The backend integrates MongoDB Atlas for data storage and Groq API for AI-powered responses. It also supports document retrieval using embeddings and FAISS where implemented.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Database | MongoDB Atlas |
| AI Integration | Groq API |
| NLP | Natural Language Processing |
| Document Processing | PDF and DOCX processing |
| OCR | Tesseract OCR / Pytesseract |
| RAG | Retrieval-Augmented Generation |
| Vector Search | FAISS |
| Embeddings | Sentence Transformers |
| Authentication | JWT |
| API Documentation | Swagger UI / ReDoc |

## Backend Features

### 1. User Authentication
- User registration and login.
- JWT-based authentication.
- Protected API access.
- User-specific application operations.

### 2. Document Upload and Processing
- Upload PDF and DOCX documents.
- Extract text from supported documents.
- Support scanned documents through OCR where configured.
- Process uploaded documents for further analysis.

### 3. AI-Powered Contract Analysis
- Generate simplified contract summaries.
- Explain complex legal terminology.
- Identify parties and contractual obligations.
- Extract payment conditions, penalties, and important dates.
- Identify termination and renewal conditions.

### 4. Risk and Clause Analysis
- Identify potentially unclear contractual provisions.
- Highlight important conditions.
- Identify missing or commonly expected clauses where supported.

### 5. Retrieval-Augmented Generation (RAG)
- Process document content for retrieval.
- Generate embeddings using the configured embedding model.
- Retrieve relevant document content using FAISS.
- Use retrieved context to generate document-based AI responses through Groq.

### 6. Document Comparison
- Compare uploaded agreement versions.
- Identify added, deleted, and modified content.
- Present differences for user review.

### 7. AI Chat Assistant
- Accept questions about uploaded contracts.
- Retrieve relevant document information.
- Generate context-aware answers.

### 8. Report Generation
- Organize contract summaries and extracted information.
- Generate downloadable reports where supported.

## Project Structure

```text
backend/
│
├── app/
│   ├── main.py
│   ├── auth/
│   ├── documents/
│   ├── ai/
│   │   ├── rag/
│   │   ├── analysis/
│   │   └── extraction/
│   └── ...
│
├── requirements.txt
├── .env.example
├── README.md
└── ...
```

*The directory structure is representative. Refer to the actual source repository for the complete implementation.*

## Prerequisites

Install the following before running the backend:

- Python 3.10 or later, subject to dependency compatibility.
- pip.
- MongoDB Atlas account.
- Groq API key.
- Git.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/HIMAJA-ops/ClauseWise.git
```

Navigate to the backend directory:

```bash
cd ClauseWise/backend
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

**Windows:**

```bash
.\venv\Scripts\Activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Upgrade pip

```bash
python -m pip install --upgrade pip
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

## Environment Configuration

Create a `.env` file inside the backend directory.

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

Replace the placeholder values with your actual configuration.

**Important:**
- Never commit the actual `.env` file.
- Keep API keys and database credentials private.
- Use secure production values when deploying.
- Add any additional environment variables required by the backend configuration.

## Running the Backend

From the backend directory, activate the virtual environment and execute:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The backend will be available at:

```text
http://localhost:8000
```

## API Documentation

FastAPI automatically provides interactive API documentation.

**Swagger UI:**

```text
http://localhost:8000/docs
```

**ReDoc:**

```text
http://localhost:8000/redoc
```

Use these interfaces to explore and test the API endpoints implemented in the application.

## Database Configuration

ClauseWise uses MongoDB Atlas for storing application data.

To configure the database:

1. Create a MongoDB Atlas cluster.
2. Create a database user.
3. Configure network access.
4. Copy the MongoDB connection string.
5. Add the connection string to `MONGODB_URI` in the backend `.env` file.
6. Set the database name using `DATABASE_NAME`.

## AI Configuration

The backend uses Groq API for AI-powered contract explanations and responses.

Configure the API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Document retrieval and embeddings should use the models and configuration defined in the backend implementation.

## Deployment

The backend can be deployed separately from the frontend.

### Render Deployment

Recommended configuration:

| Setting | Value |
|---|---|
| Service Type | Web Service |
| Root Directory | `backend` |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `uvicorn app.main:app --host 0.0.0.0 --port $PORT` |

Add the required environment variables in the Render dashboard.

Configure the deployed frontend URL in the backend CORS settings.

## Security Considerations

- Keep API keys and database credentials in environment variables.
- Use JWT authentication for protected resources.
- Validate uploaded documents.
- Restrict access to user-specific information.
- Avoid logging sensitive document contents or credentials.
- Configure CORS for trusted frontend origins.
- Use HTTPS in production.

## Disclaimer

ClauseWise provides AI-generated explanations to help users understand legal agreements. The generated information is for informational purposes and does not replace professional legal advice.

---

**ClauseWise – Backend Services**