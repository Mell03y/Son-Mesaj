# Son Mesaj: 23.17

A Turkish-language 2D detective and evidence-solving game set at Kuzgun University. The player investigates the disappearance of research assistant Deniz Arman by examining clues, questioning suspects, connecting evidence, and building a timeline.

> **Project status:** The repository contains a detailed game model and case content. The current `src/App.tsx` entry component is empty, so the playable interface should be considered unfinished until the game engine is connected to the UI and the project is tested end to end.

## Game concept

The case is built around evidence such as a mysterious message, a blue key, security-camera footage, deleted messages, an archive note, and physical traces. The game model defines suspects, evidence relationships, contradictions, timeline conditions, player score, and multiple possible endings.

## Technology

Based on the repository configuration:

- React
- TypeScript
- Vite
- Google GenAI SDK
- Tailwind CSS
- Lucide React
- Motion

The game model is defined in `src/game.ts`.

## Local setup

Prerequisites: Node.js and npm.

1. Clone the repository:
   ```bash
   git clone https://github.com/Mell03y/Son-Mesaj.git
   cd Son-Mesaj
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a local `.env.local` file and configure the required values:
   ```env
   GEMINI_API_KEY=your_gemini_api_key
   APP_URL=http://localhost:3000
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```

Never commit real API keys. Keep local environment files out of version control and use the hosting platform's secret manager for deployed environments.

## Available scripts

- `npm run dev` — start the Vite development server.
- `npm run build` — build the application.
- `npm run preview` — preview the production build.
- `npm run lint` — run the TypeScript check.

## Next development milestones

- Connect the game state and evidence model in `src/game.ts` to the React interface.
- Implement the investigation, suspect-interview, evidence-board, timeline, and verdict screens.
- Add tests for evidence unlock conditions, contradictions, scoring, and endings.
- Add screenshots and a short gameplay walkthrough after the interface is functional.

## Repository

[View the source code](https://github.com/Mell03y/Son-Mesaj)
