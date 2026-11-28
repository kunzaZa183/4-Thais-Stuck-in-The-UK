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

## Deploy on Vercel

The repository includes Vercel Python function routes for `/api/status` and `/api/research`; Vercel serves `index.html` as the static site. To deploy:

1. Push this repository to GitHub and import it from [Vercel](https://vercel.com/new).
2. In the Vercel project's **Settings → Environment Variables**, add `OPENAI_API_KEY` for Production (and Preview if you want preview deployments to run live research). Enter your key in Vercel's secret field; never put it in a project file or frontend code. The key is kept on the server, and each analysis uses your OpenAI API credit.
3. Deploy or redeploy the project. No build command or output directory is needed.

Uploads are limited to 3 MB so the base64 encoded file and JSON request fit Vercel's standard function request limit. Research functions are configured for up to 60 seconds; unusually slow API or video requests may time out. YouTube caption retrieval may work, but audio transcription and sampled-frame fallback depend on external download and media tools that Vercel may not provide, so pasted claims and image/PDF analysis are the reliable hosted features.
