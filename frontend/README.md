# ClauseWise – Frontend

## Overview

The ClauseWise frontend is developed using **React.js and Vite**. It provides an interactive user interface that allows users to upload legal agreements, view simplified contract summaries, explore important clauses, compare documents, and communicate with an AI assistant.

The frontend communicates with the ClauseWise FastAPI backend through REST APIs.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend Framework | React.js |
| Programming Language | JavaScript |
| Build Tool | Vite |
| Markup | HTML |
| Styling | CSS |
| API Communication | Axios / REST APIs |
| Authentication | JWT-based authentication |
| Internationalization | i18next / react-i18next, where configured |
| Package Manager | npm |

## Frontend Features

### 1. User Authentication
- User registration.
- User login.
- Authentication-aware application access.
- Logout functionality.

### 2. Document Upload
- Upload PDF and DOCX contract documents.
- Send documents to the backend for processing.
- Display uploaded document information.

### 3. Contract Summarization
- Display simplified contract summaries.
- Present important contractual information.
- Help users understand complex legal terminology.

### 4. Clause and Obligation Analysis
- Display extracted clauses.
- Present payment terms and obligations.
- Highlight important dates and conditions.
- Display potentially unclear or missing clauses where supported.

### 5. Document Comparison
- Allow users to compare agreement versions.
- Display added, deleted, and modified content.

### 6. AI Chat Assistant
- Provide an interface for asking questions about uploaded contracts.
- Display document-based AI responses.
- Support context-aware contract discussions.

### 7. Multilingual Support
- Provide language selection where configured.
- Display supported contract explanations in the selected language.

### 8. Reports
- Display generated contract reports.
- Allow users to access downloadable reports where supported.

## Project Structure

```text
frontend/
│
├── public/
│
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── ...
│   │
│   ├── App.jsx
│   └── main.jsx
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── .env.example
└── README.md
```

*The structure is representative. Refer to the actual frontend source code for the complete directory layout.*

## Prerequisites

Install the following:

- Node.js.
- npm.
- Git.
- A running ClauseWise backend or its deployed API URL.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/HIMAJA-ops/ClauseWise.git
```

Navigate to the frontend directory:

```bash
cd ClauseWise/frontend
```

### 2. Install Dependencies

```bash
npm install
```

## Environment Configuration

Create a `.env` file inside the frontend directory.

```env
VITE_API_BASE_URL=http://localhost:8000/api
VITE_USE_MOCK_API=false
```

### Environment Variables

| Variable | Description |
|---|---|
| `VITE_API_BASE_URL` | Base URL of the backend API |
| `VITE_USE_MOCK_API` | Enables or disables mock API mode |

**Important:**
- Set `VITE_USE_MOCK_API=false` to use the actual backend.
- Never store private API keys, database passwords, JWT secrets, or encryption keys in frontend environment variables.
- Vite exposes variables prefixed with `VITE_` to browser code.

## Running the Frontend

Start the development server:

```bash
npm run dev
```

The frontend will be available at:

```text
http://localhost:5173
```

## Building for Production

To generate a production build:

```bash
npm run build
```

The optimized production files will be generated inside:

```text
dist/
```

## Preview Production Build

To preview the production build locally:

```bash
npm run preview
```

## Backend Integration

The frontend communicates with the FastAPI backend using REST API requests.

The configured API base URL is:

```env
VITE_API_BASE_URL=http://localhost:8000/api
```

The frontend API service supports application operations such as:

- Authentication.
- Document upload and management.
- Contract analysis.
- AI chat.
- Document comparison.
- Report access.

The exact routes and request formats are defined by the frontend API service and backend implementation.

Ensure that the backend is running before testing features that require server communication.

## Deployment

The frontend can be deployed independently using Vercel.

### Vercel Deployment

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Select `frontend` as the Root Directory.
4. Choose Vite as the framework preset.
5. Configure the build command:

```bash
npm run build
```

6. Set the output directory:

```text
dist
```

7. Add the production environment variable:

```env
VITE_API_BASE_URL=https://your-backend-service.onrender.com/api
VITE_USE_MOCK_API=false
```

8. Deploy the application.

Replace the example backend URL with the actual deployed backend URL.

## Troubleshooting

### 1. Backend Connection Error

- Verify that the backend is running.
- Check `VITE_API_BASE_URL`.
- Confirm that the backend allows the frontend origin through CORS.

### 2. Dependencies Not Found

Run:

```bash
npm install
```

### 3. Environment Variable Changes Not Applied

Restart the Vite development server after modifying `.env`.

### 4. Production API Errors

- Verify the deployed backend URL.
- Confirm that `VITE_USE_MOCK_API=false`.
- Check browser developer tools and backend logs.

## Security Considerations

- Never expose private credentials in frontend code.
- Use HTTPS for production API communication.
- Validate user inputs.
- Handle authentication securely.
- Do not store sensitive contract information unnecessarily in browser storage.

## Disclaimer

ClauseWise is designed to help users understand legal agreements through AI-powered explanations. It does not replace professional legal advice.

---

**ClauseWise – Frontend Application**