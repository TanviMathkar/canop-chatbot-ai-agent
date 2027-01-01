# 🌿🤖 Canop Chatbot AI Agent

A browser-based chatbot AI agent by **Tanvi Mathkar**.

**Live site:** https://tanvimathkar.github.io/canop-chatbot-ai-agent/

## Features

- Text chat with suggested question chips
- Voice input via Web Speech API (`SpeechRecognition`) with microphone button and listening indicator; voice output toggle via `speechSynthesis`
- Sentiment analysis on every user message (lexicon-based, positive/negative/neutral with score, emoji and dashboard meter)
- General knowledge/world answers from a built-in knowledge base plus Wikipedia API summary lookup for unknown topics (internet required)
- Current date/time, calculations, unit conversions, jokes and quotes
- Task agent: add/list/complete tasks stored in `localStorage`; timed reminders
- Open portfolio/GitHub/LinkedIn links; weather via Open-Meteo
- Chat history export/import (JSON), clear chat, dark/light mode

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Voice input needs microphone permission and a supported browser such as Chrome or Edge.

## Author

Tanvi Mathkar — [GitHub](https://github.com/TanviMathkar) · [Portfolio](https://tanvimathkar.github.io/tanvi-mathkar-portfolio/) · [LinkedIn](https://www.linkedin.com/in/tanvimathkar/)
