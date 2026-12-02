# iBiz

A web app that helps entrepreneurs turn a business idea into a feasibility report and a business plan, and browse curated startup guides, trainings, funding information, and a community board.

Live site: [ibizgen.vercel.app](https://ibizgen.vercel.app)

This is a collaborative project. Contributors include [@sicefguroni](https://github.com/sicefguroni), [@4Chronosx](https://github.com/4Chronosx), [@jaeee2428](https://github.com/jaeee2428), and [@Leh0000](https://github.com/Leh0000).

## What it does

- Walk through a business idea in plain language (what you offer, who it is for, and pricing)
- Generate a feasibility report covering product, market, organization, and finances
- Produce a downloadable business plan (PDF)
- Browse startup guides, trainings, loan and funding information, and a community feed, curated from public agencies and NGOs

## Stack

- Frontend: Vite, React 18, React Router, Tailwind CSS, MUI
- Backend: Express, OpenAI API (`gpt-4o` for plan generation)
- PDF: jsPDF

## Run locally

You need Node.js 18 or newer.

```bash
npm install
```

Create a `.env` file in the project root with your OpenAI API key:

```bash
OPENAI_API_KEY=your_openai_api_key
```

Then run the Vite frontend and the Express server in two terminals:

```bash
npm run dev          # frontend, usually http://localhost:5173
npm run dev:server   # Express backend
```
