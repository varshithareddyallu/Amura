# Amura - Voice Activated AI Assistant

Amura is a Python-based, wake-word-triggered voice assistant that combines speech recognition, AI language model capabilities, and text-to-speech to deliver a hands-free, conversational experience — similar to Alexa or Google Assistant.

---

## Features

- **Wake-word activation** — Listens passively and activates only when it hears **"Amura"**
- **Web navigation commands** — Opens popular websites via voice (Google, YouTube, Facebook, Instagram, WhatsApp Web, Flipkart, LinkedIn, and more)
- **Weather access** — Opens live weather information on command
- **AI-powered responses** — Handles general queries using the **Mistral-7B-Instruct** LLM via the AI/ML API
- **Natural Text-to-Speech** — Speaks responses aloud using Google TTS (`gTTS`) and `pygame`
- **Continuous listening loop** — Keeps running until manually stopped

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.x |
| Speech Recognition | `SpeechRecognition` + Google Speech API |
| Text-to-Speech | `gTTS` (Google Text-to-Speech) |
| Audio Playback | `pygame` |
| LLM Backend | Mistral-7B-Instruct via [AI/ML API](https://aimlapi.com) |
| Web Automation | `webbrowser` (stdlib) |

---

## Prerequisites

- Python 3.8 or higher
- A working **microphone**
- Internet connection (for Speech Recognition and AI/ML API calls)

---

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/amura.git
   cd amura
   ```

2. **Install dependencies**
   ```bash
   pip install openai speechrecognition gtts pygame pyaudio requests
   ```

   > **Note:** On Windows, installing `pyaudio` may require:
   > ```bash
   > pip install pipwin
   > pipwin install pyaudio
   > ```

3. **Configure your API key**

   Open the script and replace the placeholder API key with your own from [AI/ML API](https://aimlapi.com):
   ```python
   api_key="your_api_key_here"
   ```


---

## Usage

Run the assistant:

```bash
python amura.py
```

1. Amura will initialize and greet you: *"Hello, how can I help you today?"*
2. Say **"Amura"** to activate it.
3. After it responds with *"Ya"*, speak your command.

### Example Commands

| Voice Command | Action |
|---|---|
| `"Open Google"` | Opens google.com |
| `"Open YouTube"` | Opens youtube.com |
| `"Open WhatsApp Web"` | Opens web.whatsapp.com |
| `"Open today's weather"` | Opens weather.com |
| `"Open Instagram"` | Opens instagram.com |
| `"What is the capital of France?"` | AI generates and speaks the answer |
| `"Tell me a joke"` | AI generates and speaks a joke |

---

## Project Structure

```
amura/
│
├── amura.py        # Main assistant script
└── README.md       # Project documentation
```

---

## How It Works

```
[Microphone Input]
       │
       ▼
[Google Speech Recognition]
       │
       ├──► Wake word "Amura" detected?
       │              │ YES
       │              ▼
       │       [Listen for command]
       │              │
       │    ┌─────────┴──────────┐
       │    ▼                    ▼
       │ [Known URL command]  [Unknown command]
       │    │                    │
       │    ▼                    ▼
       │ [webbrowser.open()]  [Mistral-7B via AI/ML API]
       │                          │
       └──────────────────────────┘
                      │
                      ▼
              [gTTS + pygame speaks response]
```

---
## Known Limitations

- Requires a stable internet connection for STT and AI responses
- Wake-word detection relies on Google Speech API (not fully offline)
- Response length is capped at 128 tokens for speed

---

## Future Enhancements

- [ ] Integrate real-time weather API (e.g., OpenWeatherMap)
- [ ] Add calendar and reminder functionality
- [ ] Support multi-turn conversations with memory
- [ ] Add offline TTS fallback using `pyttsx3`
- [ ] Build a GUI or system tray interface

---



