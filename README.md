# Voice Assistant with Twilio and OpenAI

A voice assistant that uses [Twilio ConversationRelay](https://www.twilio.com/docs/voice/twiml/connect/conversationrelay) and [OpenAI GPT-4o-mini](https://platform.openai.com/docs/api-reference/introduction) to enable natural language phone conversations with AI.

## Prerequisites

- Python 3.10+
- [Twilio Account](https://www.twilio.com/try-twilio) with a [voice-enabled phone number](https://support.twilio.com/hc/en-us/articles/223180928-How-to-Buy-a-Twilio-Phone-Number)
- [OpenAI API key](https://platform.openai.com/api-keys)
- [ngrok](https://ngrok.com/) for local development

## Quick Start

1. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure environment**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and set:
   - `OPENAI_API_KEY`: Your OpenAI API key
   - `NGROK_URL`: Your ngrok domain (without `https://`)

3. **Start ngrok tunnel**
   ```bash
   ngrok http 3000
   ```
   Copy the ngrok URL and update `NGROK_URL` in `.env`

4. **Run the application**
   ```bash
   python main.py
   ```

5. **Configure Twilio webhook**
   - Go to your Twilio phone number settings
   - Set the voice webhook to: `https://your-ngrok-url/twiml`
   - Call your Twilio number to start chatting with the AI assistant

## How It Works

The application uses a FastAPI server with two endpoints:
- **`POST /twiml`**: Returns TwiML to connect calls to the WebSocket
- **`WebSocket /ws`**: Handles real-time conversation between Twilio and OpenAI

User speech → Twilio → WebSocket → OpenAI → WebSocket → Twilio → ElevenLabs TTS → User
