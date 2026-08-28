# 🎧 AI Audio Transcriber

An AI-powered **audio-to-text transcription web application** that converts spoken audio into text using a modern **React frontend** and **Spring Boot backend**.

Users can upload audio files, which are processed through an AI-powered speech-to-text service to generate accurate transcriptions through a simple and responsive web interface.

## 🚀 Features

* 🎙️ **Audio File Upload** — Upload audio files for transcription.
* 🤖 **AI-Powered Transcription** — Convert speech into text using AI speech recognition.
* ⚡ **REST API Integration** — Seamless communication between the React frontend and Spring Boot backend.
* ⏳ **Processing Indicator** — Displays a loading state while the audio is being processed.
* 📱 **Responsive UI** — Clean interface optimized for different screen sizes.
* 🏗️ **Full-Stack Architecture** — Separate React frontend and Spring Boot backend.
* 🔗 **AI API Integration** — Supports integration with speech-to-text APIs such as Whisper, Groq, or OpenAI.

## 🏗️ Project Architecture

```text
┌──────────────────────┐
│    React Frontend    │
│     (Vite + Axios)   │
└──────────┬───────────┘
           │
           │ HTTP / REST API
           ▼
┌──────────────────────┐
│   Spring Boot API    │
│      (Java)          │
└──────────┬───────────┘
           │
           │ API Request
           ▼
┌──────────────────────┐
│ Speech-to-Text API   │
│  Whisper / Groq /    │
│       OpenAI         │
└──────────┬───────────┘
           │
           │ Transcription
           ▼
┌──────────────────────┐
│  Transcription Text  │
│    → React UI        │
└──────────────────────┘
```

## 🛠️ Tech Stack

### Frontend

* **React** — User interface
* **Vite** — Frontend build tool
* **Axios** — HTTP client for API communication
* **CSS** — Styling and responsive design

### Backend

* **Java** — Backend programming language
* **Spring Boot** — REST API and application framework
* **Maven** — Dependency and build management
* **REST API** — Frontend/backend communication

### AI Integration

* **Whisper / Groq / OpenAI Speech-to-Text API** — AI-powered audio transcription

## 📂 Project Structure

```text
ai-audio-transcriber/
│
├── README.md
│
├── Audio-Transcriber/
│   ├── mvnw
│   ├── mvnw.cmd
│   ├── pom.xml
│   │
│   ├── .mvn/
│   │   └── wrapper/
│   │       └── maven-wrapper.properties
│   │
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   │   └── com/
│       │   │       └── audioTranscriber/
│       │   │           ├── Application.java
│       │   │           ├── TranscriptionController.java
│       │   │           └── WebConfig.java
│       │   │
│       │   └── resources/
│       │       └── application.properties
│       │
│       └── test/
│           └── java/
│               └── com/
│                   └── audioTranscriber/
│                       └── ApplicationTests.java
│
└── audio-transcriber-frontend/
    ├── README.md
    ├── eslint.config.js
    ├── index.html
    ├── package.json
    ├── vite.config.js
    │
    └── src/
        ├── App.css
        ├── App.jsx
        ├── AudioUploader.jsx
        ├── index.css
        └── main.jsx
```

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/himanshux19/ai-audio-transcriber.git
cd ai-audio-transcriber
```

### 2️⃣ Start the Backend

Navigate to the Spring Boot backend:

```bash
cd Audio-Transcriber
```

Start the application:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

The backend will be available at:

```text
http://localhost:8080
```

### 3️⃣ Start the Frontend

Open a new terminal and navigate to the frontend:

```bash
cd audio-transcriber-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend will be available at:

```text
http://localhost:5173
```

## 🔐 Environment Variables

API credentials are **not included in this repository** for security reasons.

Configure the required API key in your environment according to the speech-to-text provider you are using.

For OpenAI:

```text
OPENAI_API_KEY=your_api_key_here
```

For Groq:

```text
GROQ_API_KEY=your_api_key_here
```

> ⚠️ Never commit API keys, credentials, or other sensitive configuration to GitHub.

## 📸 Demo

The application provides a simple workflow:

```text
Upload Audio
     ↓
Audio Processing
     ↓
AI Speech Recognition
     ↓
Generated Transcription
```

### Application Preview

<img width="1365" height="626" alt="AI Audio Transcriber" src="https://github.com/user-attachments/assets/2c02c5f3-cf71-4827-9fd9-a9afb8e3db6b" />

## 🔮 Future Improvements

Planned enhancements include:

* 🎤 **Real-Time Microphone Transcription**
* 📥 **Download Transcript**
* 📋 **Copy-to-Clipboard**
* 🌍 **Multi-Language Transcription**
* 🖱️ **Drag-and-Drop Audio Upload**
* 🎧 **Improved Audio Format Support**

## 👨‍💻 Author

**Himanshu Singh**

[![GitHub](https://img.shields.io/badge/GitHub-Profile-black?logo=github)](https://github.com/himanshux19)
