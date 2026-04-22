# FarmStock Voice Module — Installation Guide
## Files in this package

```
src/
├── App.jsx                    ← REPLACE your existing App.jsx
├── pages/
│   ├── Predict.jsx            ← REPLACE your existing Predict.jsx
│   ├── Forecast.jsx           ← REPLACE your existing Forecast.jsx
│   └── CropHealth.jsx         ← REPLACE your existing CropHealth.jsx
└── voice/                     ← NEW FOLDER — copy entirely
    ├── voiceEngine.js         ← Speech recognition + TTS core
    ├── commandParser.js       ← Tamil/English NLP command parser
    ├── useVoiceAssistant.js   ← Global mic React hook
    ├── useVoiceChat.js        ← Help chat + Claude AI hook
    ├── VoiceMic.jsx           ← 🎤 Global mic button (bottom-right)
    └── VoiceHelpChat.jsx      ← 💬 Need Help? chat (bottom-left)
```

## Installation Steps

1. Copy the `src/voice/` folder into your `frontend/src/` directory
2. Replace `frontend/src/App.jsx` with the new one
3. Replace `frontend/src/pages/Predict.jsx` with the new one
4. Replace `frontend/src/pages/Forecast.jsx` with the new one
5. Replace `frontend/src/pages/CropHealth.jsx` with the new one
6. Run `npm run dev` — no new packages needed!

## How to Use (Farmer Guide)

### 🎤 Global Mic (bottom-right green button)

| Say this (English)         | Say this (Tamil)           | Action                     |
|----------------------------|----------------------------|----------------------------|
| "Tomato"                   | "தக்காளி"                  | Fill crop name             |
| "Price is 45"              | "விலை 45"                  | Fill current price         |
| "Tamil Nadu"               | "தமிழ் நாடு"               | Select state               |
| "Predict price"            | "கணிக்கவும்"               | Run price prediction       |
| "Go to forecast"           | "முன்னறிவிப்பு"            | Navigate to Forecast page  |
| "Go to home"               | "முகப்பு"                  | Go to Home                 |
| "Go to crop health"        | "பயிர் ஆரோக்கியம்"         | Go to Crop Health          |
| "Switch to Tamil"          | —                          | Change app language        |
| "Temperature is 32"        | "வெப்பநிலை 32"             | Fill temperature           |
| "Rainfall is 120"          | "மழை 120"                  | Fill rainfall              |
| "Generate forecast"        | "முன்னறிவிப்பு கணி"        | Run forecast               |

### 💬 Need Help? Chat (bottom-left)

- Tap "Need Help?" to open chat
- Type or tap the mic 🎤 inside the chat
- Ask in Tamil or English — Claude AI answers
- Reply is read aloud in your language

## Browser Requirements

✅ Google Chrome (RECOMMENDED — best Tamil voice)
✅ Microsoft Edge
⚠️ Firefox — voice limited
❌ Safari iOS — not supported

## Technology Used

| Feature              | Technology              | Cost  |
|----------------------|-------------------------|-------|
| Voice Recognition    | Web Speech API          | Free  |
| Text-to-Speech       | Web SpeechSynthesis API | Free  |
| Tamil Detection      | Unicode range check     | Free  |
| Command Parsing      | Custom NLP (JS)         | Free  |
| AI Help Chat         | Anthropic Claude API    | Paid* |

*The help chat uses your existing Anthropic API key (same one used for Crop Health).
