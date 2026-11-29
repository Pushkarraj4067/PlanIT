# 🌍 Plan-IT | AI-Powered Travel Planner

<p align="center">
  <strong>Plan smarter. Travel better. Explore more.</strong>
</p>

Plan-IT is a full-stack, AI-powered travel planning application that generates personalized, day-by-day travel itineraries using AI agents.

Users can enter their destination, travel dates, budget, preferred travel style, and interests to receive a structured travel plan with destinations, activity schedules, budget breakdowns, and local recommendations.

---

## ✨ Features

- **🤖 AI-Powered Itineraries:** Multi-agent pipeline involving Planner, Budget, Geo, Itinerary, and Expert agents.
- **📝 Smart Trip Form:** Structured inputs for destination, dates, budget, travel style, and interests.
- **💬 Real-Time AI Chat:** Conversational travel assistance with session-based memory.
- **🔐 User Authentication:** Email/password authentication with MongoDB and bcrypt.
- **🌐 Google Sign-In:** Google authentication using Firebase.
- **💾 Persistent Sessions:** Login state maintained across page refreshes using localStorage.
- **🎨 Modern UI:** Glassmorphism-inspired interface with Carbon Design System components and micro-animations.
- **📚 RAG Pipeline:** Retrieval-Augmented Generation using ChromaDB and Sentence Transformers for destination knowledge.

---

## 📸 Application Preview

> Screenshots will be added after the application interface is captured.

### Dashboard
![Plan-IT Dashboard](screenshots/dashboard.png)

### Trip Planner
![Plan-IT Trip Planner](screenshots/trip-planner.png)

### AI Chat Assistant
![Plan-IT AI Chat](screenshots/ai-chat.png)

---

## 🏗️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, Carbon Design System |
| Backend | Python, Flask, Flask-CORS |
| AI / LLM | Groq, Google Gemini |
| Database | MongoDB Atlas, PyMongo |
| Authentication | Firebase Authentication, bcrypt |
| RAG | ChromaDB, Sentence Transformers |
| Development | VS Code, Git, GitHub |

---

## 🧠 AI Agent Architecture

Plan-IT uses a multi-agent approach to divide travel planning into specialized tasks.

| Agent | Responsibility |
|---|---|
| Planner Agent | Coordinates the travel planning workflow |
| Budget Agent | Analyzes and organizes travel budgets |
| Geo Agent | Handles geographic and location-related information |
| Itinerary Agent | Generates day-by-day travel schedules |
| Expert Agent | Provides travel-related recommendations |
| Preference Agent | Extracts user preferences |
| ReAct Agent | Supports reasoning and tool-based interactions |

The agents work together to help produce a more structured and personalized travel experience.

---

## 📁 Project Structure

```text
PlanIT/
│
├── Frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── firebase.js
│   │   ├── App.jsx
│   │   └── App.css
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── Backend/
│   ├── api/
│   │   └── main.py
│   ├── agents/
│   │   ├── planner_agent.py
│   │   ├── budget_agent.py
│   │   ├── geo_agent.py
│   │   ├── itinerary_agent.py
│   │   ├── expert_agent.py
│   │   ├── preference_agent.py
│   │   ├── react_agent.py
│   │   └── tools.py
│   ├── memory/
│   ├── rag/
│   ├── auth.py
│   ├── config.py
│   ├── llm_client.py
│   └── requirements.txt
│
├── planit-mcp/
│
├── screenshots/
│   ├── dashboard.png
│   ├── trip-planner.png
│   └── ai-chat.png
│
├── .github/
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js 18 or later
- Python 3.10 or later
- MongoDB Atlas account
- Groq or Google Gemini API key
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Rudranshhhhh/PlanIT.git
cd PlanIT
```

### 2. Backend Setup

Navigate to the Backend directory:

```bash
cd Backend
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the `Backend/` directory.

Example configuration:

```env
LLM_PROVIDER=groq

GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=llama-3.3-70b-versatile

GOOGLE_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-2.0-flash

MONGO_URI=your_mongodb_connection_string

API_HOST=127.0.0.1
API_PORT=8000
DEBUG=true
```

Replace the placeholder values with your actual credentials.

**Important:** Never upload your `.env` file, API keys, database passwords, or other private credentials to GitHub.

### 4. Start the Backend

From the Backend directory:

```bash
python api/main.py
```

### 5. Frontend Setup

Open another terminal and navigate to the Frontend directory:

```bash
cd Frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

---

## 🔐 Authentication

Plan-IT supports two authentication methods.

| Method | Implementation |
|---|---|
| Email and Password | Password hashing with bcrypt and user storage in MongoDB |
| Google Sign-In | Firebase Authentication with backend user synchronization |
| Persistent Login | Authentication state maintained using localStorage |

---

## 📡 API Endpoints

The following endpoints are part of the backend API.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/signup` | Register a new user |
| POST | `/auth/login` | Authenticate an existing user |
| POST | `/auth/google` | Handle Google-authenticated users |
| POST | `/plan` | Generate a travel plan |
| POST | `/session/create` | Create a chat session |
| GET | `/session/<id>/history` | Retrieve chat history |
| POST | `/session/<id>/chat` | Send a chat message |
| GET | `/health` | Check backend health |

---

## 🚧 Development Status

Plan-IT is currently under development.

- [x] Frontend project setup
- [x] Backend dependency installation
- [x] Firebase authentication integration
- [x] AI agent modules included in the project
- [ ] MongoDB Atlas configuration
- [ ] Backend database connection testing
- [ ] Complete authentication testing
- [ ] End-to-end application testing
- [ ] Final application screenshots

Some features require external API credentials and a configured database before they can be fully tested.

---

## 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/amazing-feature
   ```

3. Commit your changes:

   ```bash
   git commit -m "Add amazing feature"
   ```

4. Push your branch:

   ```bash
   git push origin feature/amazing-feature
   ```

5. Open a Pull Request.

---

## 📄 License

This project is currently intended for educational and learning purposes. All rights reserved unless otherwise specified.

---

<p align="center">
  Built with ❤️ by <strong>Team Plan-IT</strong>
</p>

<p align="center">
  🌍 Plan your next journey with Plan-IT.
</p>