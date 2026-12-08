# Elixir Coffee Experience

A coffee-shop web experience prototype built with React, TypeScript, Vite, and an Express server. The interface explores a specialty-coffee menu, drink discovery, and an AI-assisted barista experience.

> **Project status:** Prototype / work in progress. This repository documents the current implementation; it is not presented as a production ordering or payment system.

## What is implemented

- **Coffee menu:** A curated sample menu with categories, drink descriptions, origins, roast levels, tasting notes, and prices.
- **Shopping-bag interface:** Client-side cart state with quantity updates and item removal.
- **AI Barista experience:** A preference quiz intended to recommend a coffee profile, plus a conversational barista interface.
- **Server API:** Express endpoints for health checks, quiz matching, and barista chat.
- **Gemini integration:** Server-side calls through Google's `@google/genai` SDK, with fallback responses when the API key is unavailable.
- **Responsive interface:** React components, Tailwind CSS, Lucide icons, and Motion animations.

## Tech stack

- React 19 + TypeScript
- Vite
- Express
- Tailwind CSS
- Google GenAI SDK
- Motion
- Lucide React

## Getting started

The project includes a `pnpm-lock.yaml`, so pnpm is the package manager represented by the lockfile.

1. Install a current Node.js LTS release and pnpm.
2. Install dependencies:

   ```bash
   pnpm install
   ```

3. Create a local `.env` file and add your Gemini API key:

   ```env
   GEMINI_API_KEY=your_gemini_api_key
   APP_URL=http://localhost:3000
   ```

   The Gemini key is needed for live AI responses. The server contains fallback responses if the key is missing or an AI request fails. Keep real keys out of Git; use `.env.example` as a reference.

4. Start the development server:

   ```bash
   pnpm dev
   ```

The Express server is configured to listen on port `3000`.

## Project structure

| File | Purpose |
| --- | --- |
| `App.tsx` | Main application shell, menu filtering, and cart state |
| `AiBarista.tsx` | AI barista quiz and chat interface |
| `CartDrawer.tsx` | Shopping-bag interface |
| `CraftBar.tsx` | Drink customization interface |
| `data.ts` | Sample menu and quiz-step data |
| `server.ts` | Express API and Gemini integration |
| `types.ts` | Shared TypeScript types |

## Current limitations

- This is a front-end experience prototype; no payment processing, real order fulfilment, or inventory service is included.
- Menu items and prices are sample content.
- Live AI features require a valid `GEMINI_API_KEY`.
- Before treating the project as runnable, verify that the component import paths match the files in the repository. The current source imports some components from a `components/` directory while the tracked component files are at the repository root.
- Automated tests and a production deployment workflow are not currently documented.

## Security

Never commit API keys, access tokens, or other secrets. Store local secrets in `.env` and configure production secrets through your hosting provider.

## License

No license is currently declared. Unless a license is added, the default copyright restrictions apply and reuse is not automatically granted.
