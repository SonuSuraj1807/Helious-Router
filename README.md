# Helious Router v2.0 🚀

Helious Router is a smart AI routing system designed to manage and switch between multiple Large Language Model (LLM) providers seamlessly. It provides a unified interface for interacting with Gemini, OpenAI, and Groq (Llama 3), along with advanced session management and real-time diagnostic logs.

## ✨ Features

- **Multi-Provider Routing**: Automatically routes queries between:
  - **Google Gemini** (1.5 Flash, 1.5 Pro)
  - **OpenAI** (GPT-4o mini, GPT-3.5 Turbo)
  - **Groq** (Llama 3.3 70b, Llama 3 8b)
- **Real-time Monitoring**: Integrated HUD log panel to track router logic and API status.
- **Session Management**: Create, switch, and delete multiple chat sessions.
- **Modern UI**: Full-featured chat interface built with React, Vite, and Framer Motion.
- **Diagnostic Tools**: Built-in API diagnostic scripts to verify provider connectivity.

## 🛠️ Tech Stack

- **Frontend**: React, Vite, Framer Motion, Lucide React, Axios.
- **Backend**: Node.js, Express, dotenv.
- **AI Integration**: Google Generative AI SDK, OpenAI SDK, Groq API.

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- API Keys for Gemini, OpenAI, and/or Groq.

### Setup Instructions

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/SonuSuraj1807/Helious-Router.git
   cd Helious-Router
   ```

2. **Backend Configuration**:
   - Navigate to the backend directory:
     ```bash
     cd backend
     ```
   - Install dependencies:
     ```bash
     npm install
     ```
   - Create a `.env` file from the template:
     ```bash
     cp .env.template .env
     ```
   - Add your API keys to the `.env` file.

3. **Frontend Configuration**:
   - Navigate to the frontend directory:
     ```bash
     cd ../frontend
     ```
   - Install dependencies:
     ```bash
     npm install
     ```
   - Start the development server:
     ```bash
     npm run dev
     ```

4. **Run the Application**:
   - Start the backend server (from the `backend` folder):
     ```bash
     node server.js
     ```
   - Open your browser to the URL provided by Vite (usually `http://localhost:5173`).

## 📂 Project Structure

```
Helious-Router/
├── backend/            # Express server and API logic
│   ├── data/           # Persistent session storage
│   ├── server.js       # Main server entry point
│   └── diagnose_api.js # Connectivity diagnostics
├── frontend/           # React application
│   ├── src/            # Components and logic
│   └── public/         # Static assets and architecture diagrams
└── README.md           # This file
```

## 📄 License

This project is licensed under the ISC License.

---
Developed by [Sonu Suraj](https://github.com/SonuSuraj1807)
