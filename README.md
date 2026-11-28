# ClearHealth

ClearHealth is a family-friendly health-claim explainer: it assesses evidence without forcing a true/false answer, explains uncertainty, and offers a kind reply people can share. It is designed around health posts that move through family chats in Thailand.

The local prototype works without an API key for its three prepared examples. With an API key, the Python backend uses the OpenAI Responses API and web search to research other claims and return cited sources.

## Connect your OpenAI API credit

1. Create an API key in your OpenAI API account. ChatGPT subscriptions and API billing are separate; the key must belong to an API account with billing/credit enabled.
2. Open a terminal in this project folder and start the app:

   ```sh
   python3 server.py
   ```

3. When prompted, paste the key into the terminal. Input is hidden as you type. Press Enter on an empty prompt to use demo mode instead.
4. Open http://localhost:8000. The key stays in the server process and is sent only to the OpenAI API. It is not saved in the project. Do not paste it into `index.html`, commit it, or share it with teammates. Each research request uses API credit, including web search.

To use a different available model, set `OPENAI_MODEL` before starting the server, for example `export OPENAI_MODEL="gpt-4.1-mini"`.

## Demo mode

Without an API key, the three prepared example claims demonstrate the evidence assessment, uncertainty, source links, and copyable kind reply. Other claims are not assigned a verdict. Image upload currently previews the file; OCR and video/social-link extraction are not implemented. For the hackathon demo, paste the claim text from the post or use a prepared example.

## Hosting

This backend is intended for local use. Do not deploy it publicly with your personal API key. A shared deployment needs a protected server-side secret, request limits/authentication, and an agreed billing owner.
