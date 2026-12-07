# EPUB to audiobook for Android Auto

A personal project that turns EPUB e-books into audiobooks, so they can be listened to in the car instead of read. You send an EPUB to a Telegram bot; a Python backend splits it into chapters, converts them to MP3 with text-to-speech, stores them in Cloudflare R2, and an Android app streams them.

## How it works

```mermaid
flowchart LR
  TG[Telegram bot] -->|EPUB| API[Flask backend]
  API --> TTS[Text to speech]
  TTS --> R2[Cloudflare R2]
  R2 --> APP[Android player app]
```

- **Telegram bot** (`carbookreader_bot.py`): receives EPUB files and sends them to the backend; `/start`, `/help` and `/status` commands.
- **Backend** (`main.py`, Flask, run with Gunicorn): parses the EPUB with `ebooklib`, converts chapters to audio in a background job, uploads them to R2 and serves the library and audio. Main endpoints:
  - `POST /api/process-epub`: convert a new EPUB
  - `GET /api/job-status/<job_id>`: conversion progress
  - `GET /api/audiobooks/<user_id>`: a user's library
  - `GET /api/stream/<user_id>/<job_id>/<chapter_file>`: stream a chapter
  - `GET /api/generate-auth-qr/<user_id>` and `GET /api/verify-auth-token/<token>`: link the app to a Telegram user with a QR code
- **Text-to-speech**: Coqui XTTS-v2 when it is installed, otherwise Microsoft Edge TTS (`coqui_tts_service.py`, `edge_tts_service.py`). An Azure Speech client is in `azure_tts.py` but is not used by `main.py`.
- **Android app** (`AudiobookPlayer/`, Kotlin): library list, player built on Media3 ExoPlayer with resume position, bookmarks and sleep timer, and QR-code login.

## Tech stack

Python 3, Flask, Gunicorn, python-telegram-bot, ebooklib, edge-tts, boto3 (Cloudflare R2), qrcode; Android app in Kotlin with Media3, Retrofit and Firebase.

## Run the backend locally

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill in the values
python3 main.py
```

Environment variables: `TELEGRAM_BOT_TOKEN`, `R2_ENDPOINT_URL`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `PORT`. Optional: `AZURE_SPEECH_KEY`, `AZURE_SPEECH_REGION`.

The `Procfile` runs `gunicorn main:app` for Heroku; `deploy.sh` and `RAILWAY_DEPLOYMENT.md` describe Heroku and Railway deployment.

## Build the Android app

```bash
cd AudiobookPlayer
./gradlew assembleDebug
```

The build uses the Google Services plugin and needs your own `google-services.json` in `AudiobookPlayer/app/`. The backend URL is set in `AudiobookApiService.kt`.

## Project status and limitations

- Prototype, last updated in August 2025.
- Android Auto browsing is not active yet: the app declares Android Auto support, but its media browser service is commented out in the manifest, so playback currently runs through the Android app's own player service.
- The backend keeps job status and QR login tokens in memory; they are lost on restart.
