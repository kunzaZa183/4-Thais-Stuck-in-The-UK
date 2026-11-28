# ClearHealth

Local prototype with a Python backend. The backend keeps the OpenAI API key out of browser code and uses the Responses API with web search for cited research.

## Connect your OpenAI API credit

1. Create an API key in your OpenAI API account. ChatGPT subscriptions and API billing are separate; the key must belong to an API account with billing/credit enabled.
2. Open a terminal in this project folder and set the key for that terminal session:

   ```sh
   export OPENAI_API_KEY="your-api-key"
   ```

3. Start the app:

   ```sh
   python3 server.py
   ```

4. Open http://localhost:8000. The key stays in the server process and is sent only to the OpenAI API. Do not paste it into `index.html`, commit it, or share it with teammates. Each research request uses API credit, including web search.

To use a different available model, set `OPENAI_MODEL` before starting the server, for example `export OPENAI_MODEL="gpt-4.1-mini"`.

## Demo mode

Without an API key the API-backed research action returns a setup message. The three prepared example claims remain in the source as demo material, but arbitrary claims are not presented as verified. Image upload currently previews the file; OCR and image analysis are not implemented.

## Hosting

This backend is intended for local use. Do not deploy it publicly with your personal API key. A shared deployment needs a protected server-side secret, request limits/authentication, and an agreed billing owner.
