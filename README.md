# ClearHealth

**Check the claim. Keep the connection.**

ClearHealth is a health-claim explainer designed for claims and health advice shared in family chats in Thailand. It helps people explore what reliable sources say, understand uncertainty, and respond with care. Instead of reducing complex evidence to a true-or-false score, it gives a plain-language assessment, links to sources, and a kind reply that can be shared.

## What you can do

- Explore prepared examples in demo mode, with no API key.
- Research a health claim with live web search and cited sources using the OpenAI Responses API.
- Analyze a YouTube video using available captions, audio transcription, or sampled frames.
- Upload an image or PDF containing a claim, with an optional question.
- Read the experience in English or Thai, and copy a brief or suggested reply.

The interface and prepared examples are in `index.html`. `server.py` provides the local API and keeps the API key on the server. The `api/` directory exposes the same handlers as Vercel Python functions.

## Run locally

**Requirements:** Python 3.10 or newer. Node.js 22 or newer is needed for YouTube download support; pasted claims and uploaded files do not require Node.js.

1. Install the Python dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

2. Start the server:

   ```powershell
   python server.py
   ```

   If `OPENAI_API_KEY` is not set, the server offers a hidden prompt for a key. Press Enter to start in demo mode. The key is held by the server process and is not saved to the project.

3. Open [http://localhost:8000](http://localhost:8000).

Choose one of the prepared examples to explore demo mode. For live research, provide an API key for an OpenAI API account with billing enabled. ChatGPT subscriptions and API billing are separate. Each live analysis uses API credit, including web search and any image, document, transcription, or video analysis.

To select another available model, set `OPENAI_MODEL` before starting the server:

```powershell
$env:OPENAI_MODEL = "gpt-4.1-mini"
python server.py
```

## Deploy to Vercel

The project serves `index.html` as a static site and provides `/api/status` and `/api/research` as Python functions.

1. Import the repository into [Vercel](https://vercel.com/new).
2. Add `OPENAI_API_KEY` under **Project Settings > Environment Variables** for the environments where you want live research.
3. Deploy. No build command or output directory is required.

The research function has a 60-second limit. Uploads are capped at 3 MB to fit the function request limit. On Vercel, YouTube caption retrieval may work, but audio transcription and sampled-frame analysis depend on external media tools that may not be available. Pasted claims and image/PDF analysis are the most reliable hosted inputs.

## Limits and responsible use

- Demo mode displays prepared examples only; it does not perform live research or assess arbitrary claims.
- Live research summarizes sources returned for a specific request. It can be incomplete, and an evidence assessment is not a diagnosis or a personal treatment recommendation.
- YouTube videos that are private, age-restricted, unavailable, or difficult to process may not be readable. Frame sampling can miss small text or fast changes.
- Uploaded files must be JPG, PNG, WEBP, GIF, or PDF and no larger than 3 MB.
- For personal symptoms or health decisions, consult a qualified health professional.

Never put an API key in `index.html`, commit it, or share it. Configure it through the local server environment or Vercel's environment-variable settings.
