# AdaptiveAI Frontend

Single-page web interface for [AdaptiveAI](https://github.com/alexverma180-gif/adaptive-ai-main), a resume skill-gap and learning-roadmap tool.

## Features

- Upload a resume from the browser
- See extracted skills, a suggested role and a week-by-week roadmap
- Talks to the AdaptiveAI FastAPI backend through its `/upload` endpoint

## Tech stack

HTML, CSS, JavaScript (no build step).

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 5500
```

The backend URL is set in the `fetch(...)` call inside `index.html`.
