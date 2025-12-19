# Calendar Assistant

A voice-powered calendar assistant that converts spoken Chinese commands into Google Calendar events. The system uses automatic speech recognition (ASR), natural language processing (NLP), and browser automation to create calendar events seamlessly.

## 🎯 Features

- **Voice Input**: Record audio directly from your browser
- **Chinese Speech Recognition**: Powered by Vosk for accurate Chinese transcription
- **Intelligent Entity Extraction**: Uses Ollama LLM to extract event details (title, date, time, location) from natural language
- **Automatic Calendar Creation**: Automatically creates events in Google Calendar using Playwright
- **Natural Date/Time Parsing**: Understands relative dates like "tomorrow", "next Friday", and time expressions

## 🏗️ Architecture

The system follows a three-stage pipeline:

```
Audio Input → ASR (Vosk) → NLP (Ollama) → Calendar Creation (Playwright)
```

1. **ASR Stage**: Converts audio to text using Vosk Chinese model
2. **NLP Stage**: Extracts structured event information (title, date, time, location) using Ollama LLM
3. **Calendar Stage**: Automates Google Calendar event creation using Playwright

## 📋 Prerequisites

### Backend Requirements

- Python 3.8+
- [Vosk Chinese Model](https://alphacephei.com/vosk/models) (small Chinese model recommended)
- [Ollama](https://ollama.ai/) running locally with a compatible model (e.g., `llama3.2:3b` or `qwen2.5:0.5b`)
- Chrome browser (for Playwright automation)
- ffmpeg (for audio format conversion)

### Frontend Requirements

- Node.js 16+
- npm or yarn

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd calendar_assistant
```

### 2. Backend Setup

```bash
cd backend

# Install Python dependencies
pip install -r requirements.txt

# Install Playwright browsers
playwright install chromium

# Download Vosk Chinese model (if not already downloaded)
# The model should be placed at: ~/.cache/vosk/vosk-model-small-cn-0.22
# Or update the path in backend/app/config.py
```

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install
```

### 4. Configuration

Edit `backend/app/config.py` to configure:

- `VOSK_MODEL_PATH`: Path to your Vosk Chinese model
- `OLLAMA_URL`: Ollama API endpoint (default: `http://localhost:11434/api/chat`)
- `OLLAMA_MODEL`: Model name to use (default: `llama3.2:3b`)

### 5. Start Ollama (if not running)

```bash
# Make sure Ollama is running and the model is available
ollama serve
# In another terminal, pull the model if needed:
ollama pull llama3.2:3b
```

## 🎮 Usage

### 1. Start the Backend

```bash
cd backend

# Recommended: Run as a module
python -m app.main

# Or use uvicorn directly (with hot reload)
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The backend will start on `http://localhost:8000`

### 2. Start the Frontend

```bash
cd frontend
npm run dev
```

The frontend will start on `http://localhost:5173` (or another port if 5173 is occupied)

### 3. First-Time Google Login

Before creating calendar events, you need to authenticate with Google:

1. Open the frontend in your browser
2. Check the login status indicator
3. If not logged in, the backend will open a Chrome browser window for manual login
4. Complete the Google login process
5. The authentication state will be saved automatically

Alternatively, you can trigger login via API:

```bash
curl -X POST http://localhost:8000/login
```

### 4. Create Calendar Events

1. Open the frontend application
2. Click "Start Recording"
3. Speak your calendar event, for example:
   - "帮我添加一个google日程，明天上午10点和团队开会"
   - "帮我添加一个google日程，明早10点订一张飞温哥华的机票"
   - "帮我添加一个google日程，明天十点和老板开会一个小时"
4. Click "Stop Recording"
5. The system will:
   - Transcribe your speech
   - Extract event details
   - Create the event in Google Calendar
   - Display the result

## 📁 Project Structure

```
calendar_assistant/
├── backend/                    # FastAPI backend
│   ├── app/
│   │   ├── asr/               # Automatic Speech Recognition
│   │   │   ├── vosk_engine.py    # Vosk transcription engine
│   │   │   └── formatter.py      # Audio format conversion
│   │   ├── nlp/               # Natural Language Processing
│   │   │   ├── extractor.py      # Entity extraction using Ollama
│   │   │   └── date_parser.py     # Date parsing utilities
│   │   ├── calendar/          # Calendar automation
│   │   │   └── create_event.py   # Google Calendar event creation
│   │   ├── routers/           # API routes
│   │   │   ├── speech_routes.py  # Speech recognition endpoint
│   │   │   └── login_routes.py   # Google login endpoint
│   │   ├── config.py          # Configuration settings
│   │   └── main.py            # FastAPI application entry point
│   ├── auth/                  # Authentication storage
│   │   ├── google_storage.json    # Saved Google auth state
│   │   └── user_data/            # Browser user data directory
│   ├── tests/                 # Test files
│   │   └── test_speech_routes.py
│   ├── requirements.txt       # Python dependencies
│   └── README.md             # Backend-specific README
│
├── frontend/                  # React frontend
│   ├── src/
│   │   ├── App.jsx           # Main React component
│   │   ├── main.jsx          # React entry point
│   │   └── ...
│   ├── package.json          # Node.js dependencies
│   └── README.md            # Frontend-specific README
│
└── README.md                 # This file
```

## 🔧 API Endpoints

### POST `/recognize`
Transcribes audio and creates a calendar event.

**Request:**
- `file`: Audio file (multipart/form-data)

**Response:**
```json
{
  "text": "转录的文本",
  "entities": {
    "title": "事件标题",
    "date": "2025-11-27",
    "time": "10:00",
    "location": "地点（可选）"
  },
  "status": "success" | "error"
}
```

### POST `/login`
Initiates Google Calendar authentication flow.

**Response:**
```json
{
  "logged": 0 | 1,
  "message": "Status message"
}
```

### GET `/`
Health check endpoint.

## 🧪 Testing

Run backend tests:

```bash
cd backend
pytest tests/
```

## 🔐 Security Notes

- The CORS middleware currently allows all origins (`allow_origins=["*"]`). For production, restrict this to your frontend domain.
- Google authentication state is stored locally. Keep `auth/google_storage.json` secure.
- The system uses Playwright with persistent browser context for authentication.

## 🛠️ Technologies Used

### Backend
- **FastAPI**: Modern Python web framework
- **Vosk**: Offline speech recognition engine
- **Ollama**: Local LLM inference server
- **Playwright**: Browser automation for Google Calendar
- **dateparser**: Natural language date parsing
- **pydub/soundfile**: Audio processing

### Frontend
- **React**: UI framework
- **Vite**: Build tool and dev server
- **MediaRecorder API**: Browser audio recording

## 📝 Example Usage

### Example 1: Meeting with Team
**Input (spoken):** "帮我添加一个google日程，明天上午10点和团队开会"

**Result:**
- Title: "和团队开会"
- Date: Tomorrow's date
- Time: 10:00
- Status: Event created successfully

### Example 2: Flight Booking
**Input (spoken):** "帮我添加一个google日程，明早10点订一张飞温哥华的机票"

**Result:**
- Title: "订一张飞温哥华的机票"
- Date: Tomorrow's date
- Time: 10:00
- Status: Event created successfully

## 🐛 Troubleshooting

### Vosk Model Not Found
- Ensure the Vosk Chinese model is downloaded and the path in `config.py` is correct
- Default path: `~/.cache/vosk/vosk-model-small-cn-0.22`

### Ollama Connection Error
- Verify Ollama is running: `curl http://localhost:11434/api/tags`
- Check the model is available: `ollama list`
- Update `OLLAMA_URL` and `OLLAMA_MODEL` in `config.py` if needed

### Google Calendar Authentication Issues
- Delete `auth/google_storage.json` and run the login flow again
- Ensure Chrome is installed and accessible
- Check that the browser window completes the login process

### Audio Format Issues
- Ensure ffmpeg is installed: `ffmpeg -version`
- The system automatically converts audio to WAV format

## 📄 License

[Add your license information here]

## 🤝 Contributing

[Add contribution guidelines here]

## 👤 Author

[Add author information here]

