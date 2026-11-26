# FPL Assistant

Ask questions about Fantasy Premier League players and get answers backed by live FPL data.

## What it will do
- **Ask FPL (v1):** chat about players, form, fixtures and injuries. Answers cite the data they used.
- **Team review (v2):** enter your FPL team ID and get transfer suggestions with reasons.

## How it works (planned)
- Live data from the official FPL API, stored in Postgres
- Retrieval (RAG) over player data with pgvector
- An LLM agent that calls tools (player stats, fixtures, comparisons)
- FastAPI backend, Docker, deployed on a free tier
- An evaluation suite that runs on every push

## Stack
Python 3.12, uv, FastAPI, Postgres + pgvector, Groq, Langfuse, GitHub Actions

## Status
- [x] Project setup
- [ ] FPL data pipeline
- [ ] Retrieval
- [ ] Agent
- [ ] API
- [ ] Evals
- [ ] Deploy
