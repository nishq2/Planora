# Planora × District MVP

This project includes the District-style frontend and a Vercel serverless endpoint that calls Gemini without exposing the API key to website visitors.

## Deploy on Vercel

1. Create a GitHub repository and upload the contents of this folder (not the folder itself).
2. Import that repository into Vercel.
3. In Vercel → Project → Settings → Environment Variables, add:
   - `GEMINI_API_KEY` = your private Google AI Studio API key
   - `GEMINI_MODEL` = `gemini-3.8-flash` (optional; can be changed if your AI Studio project uses a different available model)
4. Redeploy the project.
5. Open the Vercel URL. Customers will not see or enter an API key. Their first “Find my outing” search discovers venues and automatically requests an AI itinerary.

## Local development

Install Node.js and Vercel CLI, then:

```bash
npm install -g vercel
vercel dev
```

Create a local `.env` file from `.env.example`, put your key in `.env`, then run `vercel dev`. Never commit `.env` or publish the key.

## Important

- `index.html` is the frontend.
- `api/plan.js` is the server-side Gemini proxy. The browser calls `/api/plan`; the API key stays on the server.
- Venue discovery still uses public OpenStreetMap/Overpass services and OSRM. Those services can be rate-limited or unavailable; the frontend includes endpoint fallback and local caching.
- The current District booking flow and event catalogue are simulated. This is a demo integration, not a live District partnership or booking system.
- Public hosting should add rate limiting, abuse protection, usage monitoring and a privacy policy before inviting broad traffic. A secret key is hidden, but an unauthenticated endpoint can still be abused.
