# FastAPI Daily Briefing API

This is a simple FastAPI app that generates a daily briefing using OpenAI.

## Setup

1. Install dependencies:
```
pip install -r requirements.txt
```

2. Create `.env` file based on `.env.example` and add your OpenAI API key.

3. Run the server:
```
uvicorn main:app --reload
```

4. Go to `http://127.0.0.1:8000` to test.
