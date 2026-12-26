# REA Intelligence

A mobile-first, Claude-inspired software analysis assistant starter. It provides a React chat interface and a small server-side model gateway. REA is intended as a separate, authorized software-analysis subsystem; this starter does not extract proprietary model weights or bypass software protections.

## Status

This is an early prototype. The chat UI and API gateway are included. A REA adapter, APK analysis pipeline, authentication, persistent server-side conversations, and native Android packaging are not yet implemented.

## Requirements

- Node.js 20+ (use a current supported release)
- npm

## Setup

```bash
npm install
cp .env.example .env
npm run dev
```

Open the Vite URL shown in the terminal. The API runs on port 8787.

## Model configuration

Configure a server-side OpenAI-compatible endpoint in `.env`:

```env
PORT=8787
MODEL_PROVIDER=openai-compatible
MODEL_BASE_URL=https://your-provider.example/v1
MODEL_API_KEY=your_key
MODEL_NAME=your-model
```

Never put API keys in frontend code or commit `.env`. For a local Ollama server, set `MODEL_PROVIDER=ollama`, `MODEL_BASE_URL=http://127.0.0.1:11434`, and `MODEL_NAME` to an installed model. Ollama availability on Android is not assumed.

## Scripts

- `npm run dev` — run frontend and API together
- `npm run build` — production build
- `npm run start` — run API server

## REA integration

Connect REA only through its documented interfaces and only analyze software you own or are authorized to inspect. Keep REA execution isolated from the web process and validate uploaded files before analysis.

## License

MIT
