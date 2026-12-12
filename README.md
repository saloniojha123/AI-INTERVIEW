# IntervYou AI — AI Interview Platform 🎙️

An AI-powered interview platform that conducts voice-based interviews using a candidate's resume. Users can upload their resume, answer adaptive interview questions, view live transcripts, and receive feedback on their interview performance.

## 🛠️ Tech Stack

- **Frontend:** React.js, Vite
- **Backend:** Node.js, Express.js
- **Database:** MongoDB, Mongoose
- **Voice & Real-Time Communication:** Agora RTC, RTM, Conversational AI, WebSocket
- **Authentication:** JWT, bcrypt
- **File Processing:** Multer, pdf-parse, Mammoth

## ✨ Features

- Upload resumes in PDF, DOCX, or TXT format.
- Generate interview questions based on resume content.
- Conduct voice interviews with different interviewer personas.
- View the live interview transcript.
- Use a collaborative whiteboard for system-design discussions.
- Receive interview assessments and feedback.
- View interview history and export reports in JSON or PDF format.

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- MongoDB
- Agora credentials for voice interview functionality

### Installation

```bash
git clone <repository-url>
cd IntervYou-AI
```

Install dependencies:

```bash
cd client
npm install

cd ../server
npm install
```

### Environment Setup

Create environment files for the frontend and backend and configure the required values, such as:

- MongoDB connection string
- JWT secret
- Agora credentials
- LLM API key, if required
- Frontend API URL

Do not commit your `.env` files or expose secret keys.

### Run the app

Start the backend and frontend in separate terminals using the scripts defined in their respective `package.json` files.

## 📱 Main Features

### 📄 Resume Upload
- Upload PDF, DOCX, or TXT resumes.
- Extract resume information to personalize interview questions.

### 🎤 AI Voice Interview
- Answer questions through a voice-based interview.
- Choose from different interviewer personas.
- Follow adaptive questions based on the interview conversation.

### 📝 Live Interview Experience
- View the interview transcript.
- Collaborate on system-design discussions using a whiteboard.

### 📊 Assessment & Reports
- Receive evidence-based interview feedback.
- Review previous interview sessions.
- Export interview reports as JSON or PDF.

## 🌐 Deployment

- **Frontend:** https://ai-interview-41hm.vercel.app
- **Backend:** https://ai-interview-5pna.onrender.com

## 👤 Author

**Saloni Kumari**

- LinkedIn: [Saloni Kumari](https://www.linkedin.com/in/saloni-kumari-960a44329/)
- GitHub: [saloniojha123](https://github.com/saloniojha123)
