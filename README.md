# QUREO CYBER AI SOLVER

A responsive full-stack educational assistant with a neon terminal-style UI, student accounts, screenshot uploads, and server-side OpenAI Responses API integration.

## Requirements

- Node.js 20+
- An OpenAI API key for live AI analysis

## Run locally

1. Extract the project.
2. Copy `.env.example` to `.env`.
3. Set `OPENAI_API_KEY` and a random `SESSION_SECRET` (at least 32 characters).
4. Install dependencies and start:

```bash
npm install
npm start
```

5. Open `http://localhost:3000`.

For development with automatic restart, use `npm run dev`.

## Features

- QUREO JavaScript and Python question analysis
- Financial literacy, mathematics, and general study modes
- Text/code input and PNG/JPG/WEBP screenshot upload (5 MB maximum)
- English, Arabic, and French response-language selection
- Step-by-step explanations, multiple-choice reasoning, and code correction
- Student registration/login with bcrypt password hashing
- Server-side session cookies and SQLite session storage
- Per-user activity history and actual completed-analysis count
- Rate limits on authentication and AI requests
- Responsive layout and decorative Matrix-style background

## Security and deployment notes

- Never put `OPENAI_API_KEY` in frontend code or commit `.env`.
- Use HTTPS in production and set `NODE_ENV=production`.
- Set a long, random `SESSION_SECRET`.
- Restrict server access, keep dependencies updated, and back up the `data/` directory securely.
- This starter uses SQLite for a small single-server deployment. For a larger deployment, use managed PostgreSQL and a shared session store.
- Add CSRF protection/origin validation and account recovery before opening public registration to the internet.
- The app does not connect to QUREO accounts, scrape QUREO, bypass authentication, or submit answers to QUREO. Students paste or upload the exercise themselves.
- AI output can be wrong. The UI tells learners to review and verify answers.

## AI configuration

The server uses the official OpenAI Node SDK and Responses API. Set:

```env
OPENAI_API_KEY=...
OPENAI_MODEL=gpt-4.1-mini
```

Use a model available to your API account. API usage may incur charges; the app itself does not make AI API access free.

## Important limitations

This is a runnable application source project, not a hosted public service. You must configure the API key and deploy it to a server to use it outside your own computer. No fake analysis is displayed: requests fail clearly if the API is not configured or returns an error.
