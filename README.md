# Intellecto AI (Vite React + Node backend)

This is a ready-to-deploy monorepo for Vercel:
- frontend: Vite + React (builds to /frontend/dist)
- backend: Node.js (serverless function at /api/chat)

## Quick start (local)
- Frontend:
  cd frontend
  npm install
  npm run dev

- Backend (local test):
  cd backend
  npm install
  node server.js

## Deploy to Vercel
1. Push this repo to GitHub.
2. Import the repo on Vercel (https://vercel.com/new).
3. In Vercel, set Environment Variable:
   - GEMINI_API_KEY = your_api_key_here
4. Deploy. Vercel will build frontend and backend.

