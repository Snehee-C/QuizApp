# QuizApp

A real-time audience interaction app, basically my take on Mentimeter. A presenter builds a deck of live questions, shares a join code or QR, and the audience answers from their phones while results update on the big screen as votes come in.

**Live demo:** https://snehee-c.github.io/QuizApp/

## What it does

- **Presenter side:** sign up, create presentations, add slides, hit Present
- **Audience side:** join with a code or by scanning a QR, no account needed
- **Slide types:** multiple choice (bar chart), word cloud, scale/rating (average and distribution), open-ended (live text feed)
- **Quiz mode:** timed questions with scoring and a podium leaderboard
- **Live results:** everything streams over WebSockets, so there is no refreshing
- **Export:** download a session's results as CSV

## Stack

| Layer | Tech |
|---|---|
| Frontend | React, Vite, TypeScript, Tailwind, Recharts |
| Backend | Node, Express, Socket.IO |
| Database | PostgreSQL via Prisma (SQLite for local dev) |
| Auth | JWT |
| Hosting | GitHub Pages (frontend), Render (API), Neon (database) |

## Running it locally

```bash
# terminal 1: API
cd server
npm install
npm run dev        # http://localhost:3000

# terminal 2: frontend
cd client
npm install
npm run dev        # http://localhost:5173
```

Sign up as a presenter at `/login`, build a presentation, press **Present**, then join from your phone at `/join` on the same WiFi.

Deployment steps are in [DEPLOY.md](DEPLOY.md) and the original build plan is in [PLAN.md](PLAN.md).

## Notes

The free hosting tiers sleep when idle, so the first request after a quiet spell can take up to a minute to wake the backend.

Auth and session hardening came in through a PR from [@JayAjmera0](https://github.com/JayAjmera0).
