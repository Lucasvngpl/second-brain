# Second Brain

A Mac app that searches my notes and photos with one question and answers in plain language, by text or voice.

[Watch the demo](https://www.linkedin.com/posts/lucas-venugopal_wanted-to-share-something-ive-been-building-activity-7458665175966154752-xLBc)

Most AI tools only search text.
Here, notes and photos share one embedding space, so "Japan trip" can return a journal entry and the pictures from that week.

## How a search works

1. **Plan.** Claude turns the question into a short search phrase, picks a source (notes, photos or everything) and pulls out names that need an exact match.
2. **Search.** The phrase is embedded and compared with everything stored in Postgres (pgvector). A keyword search runs alongside it, because embeddings often miss names like "Vietnam".
3. **Balance.** Photos always score lower than text against a text question, so each type is ranked separately. With one shared cutoff, no photo would ever show up.
4. **Filter.** Claude drops the notes that don't help answer the question.
5. **Answer.** Claude writes the answer from the full text of the remaining notes. If only photos match, it looks at the best one and describes it.

Voice questions are transcribed first, and the answer is kept to about a sentence before it's read aloud.

## What it can search

| Source | How it gets in |
|---|---|
| Notion | `ingest.py`, through the Notion API |
| Apple Notes | `sources/apple_notes.py`, through AppleScript |
| Apple Photos | `sources/photos.py`, including HEIC files |

Gmail and Calendar appear in the search code, but nothing imports them yet.

## Built with

- **App:** Electron, React, TypeScript, Tailwind CSS
- **Server:** FastAPI (`search.py`)
- **Embeddings:** Google Vertex AI `multimodalembedding@001` (1,408 dimensions)
- **Storage:** Supabase with pgvector
- **Answers:** Claude
- **Voice:** OpenAI for transcription, ElevenLabs for speech

## Running it

This is a personal project, so setup takes some work. You need macOS, your own accounts for the services above, and a Supabase project with a `memories` table and a `match_memories` search function. That database setup isn't in this repo yet.

Put these in `.env`:

```
SUPABASE_URL
SUPABASE_SERVICE_KEY
GCP_PROJECT_ID
GCP_LOCATION
NOTION_API_KEY
ANTHROPIC_API_KEY
OPENAI_API_KEY
ELEVENLABS_API_KEY
ELEVENLABS_VOICE_ID
```

Sign in to Google Cloud with `gcloud auth application-default login`, then:

```bash
pip install fastapi uvicorn python-multipart python-dotenv pydantic pillow pillow-heif \
  supabase google-cloud-aiplatform anthropic openai elevenlabs notion-client osxphotos
npm install

python ingest.py                  # import Notion
python -m sources.apple_notes     # import Apple Notes
python -m sources.photos          # import Photos

uvicorn search:app --reload       # server on port 8000
npm run electron:dev              # app, in a second terminal
```

## Privacy

Your notes and photos are sent to the services above to be embedded and answered, and the note text and embeddings are stored in your Supabase project.
The server has no login, so only run it on your own machine.
