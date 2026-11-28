# ClearHealth

ClearHealth is a family-friendly health-claim explainer: it assesses evidence without forcing a true/false answer, explains uncertainty, and offers a kind reply people can share. It is designed around health posts that move through family chats in Thailand.

The local prototype works without an API key for its three prepared examples. With an API key, the Python backend uses the OpenAI Responses API and web search to research other claims and return cited sources.

## Connect your OpenAI API credit

1. Create an API key in your OpenAI API account. ChatGPT subscriptions and API billing are separate; the key must belong to an API account with billing/credit enabled.
2. Open PowerShell in this project folder and install or update the YouTube processing packages:

   ```powershell
   python -m pip install --upgrade -r requirements.txt
   ```

3. Start the app:

   ```powershell
   python server.py
   ```

4. If `OPENAI_API_KEY` is not already set in that terminal, the server asks for it securely at startup. Type the key at the prompt; input is hidden. Press Enter on an empty prompt to use demo mode. The key stays in the server process and is not saved in the project. Do not paste it into `index.html`, commit it, or share it. Each research request uses API credit, including web search.
5. Open http://localhost:8000.

To use a different available model, set `OPENAI_MODEL` before starting the server, for example `$env:OPENAI_MODEL = "gpt-4.1-mini"` in PowerShell.

Paste a YouTube Shorts, watch, or `youtu.be` link into the claim box. The app tries available captions first, then transcribes the audio. If neither is available, it samples up to eight frames and asks the vision model to read visible text and describe relevant health content. You can also attach a JPG, PNG, WEBP, GIF, or PDF and optionally type a question about it. When you press Analyze, the file is sent to OpenAI with the claim for visual and text analysis. Uploaded image and PDF contents use API credit in addition to claim research. Private, age-restricted, or unavailable videos may still fail; frame sampling can also miss fast changes or small text.

YouTube download support also needs Node.js 22 or newer available in PowerShell so `yt-dlp` can solve YouTube's current JavaScript challenge. The server uses Node automatically when it is on `PATH`.

## Demo mode

Without an API key, the three prepared example claims demonstrate the evidence assessment, uncertainty, source links, and copyable kind reply. Other claims and image uploads require a configured API key. For the hackathon demo, paste the claim text from the post or use a prepared example.

## Hosting

This backend is intended for local use. Do not deploy it publicly with your personal API key. A shared deployment needs a protected server-side secret, request limits/authentication, and an agreed billing owner.
