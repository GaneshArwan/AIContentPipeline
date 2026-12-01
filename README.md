# AIContentPipeline

[![Next.js 15](https://img.shields.io/badge/Next.js-15-black?logo=next.js&logoColor=white)](https://nextjs.org/)
[![LangChain.js](https://img.shields.io/badge/LangChain.js-latest-green?logo=langchain)](https://js.langchain.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A Next.js app that generates content in five sequential steps: research, outline, draft, SEO, and social posts. It uses LangChain.js to call Gemini, OpenAI, Anthropic, or a local inference server. The app is stateless and has no database.

## Live demo

Live deployment: [ai-content-pipeline-one.vercel.app](https://ai-content-pipeline-one.vercel.app/)

![Walkthrough of the pipeline workspace and per-step configuration](docs/media/demo.gif)

[Watch the MP4 walkthrough](docs/media/demo.mp4)

## Screenshots

| Pipeline workspace | Pipeline log |
| :---: | :---: |
| ![Five-step progress bar and primary provider selector](docs/media/screenshot-desktop.png) | ![Pipeline log listing Research, Outline, Draft, SEO, and Social as pending](docs/media/screenshot-interactive.png) |

---

## Architecture

The app has no database or backend storage. Users bring their own API keys.

- **Providers:** Gemini, OpenAI, Anthropic, and local OpenAI-compatible servers. You can set one global provider or choose a provider for each step.
- **Execution:** The app runs on the Next.js 15 App Router. The backend streams generation progress to the client with Server-Sent Events (SSE).
- **Chains:** Each step is an isolated LangChain (LCEL) prompt chain.
- **Context:** The output of each step becomes the input context of the next step.

---

## Security model

Credentials live in memory only.

- API keys are entered in the UI and kept in React state.
- Keys are never written to `localStorage`, a database, or cookies. Reloading the page clears them.
- A local provider (for example `http://localhost:11434/v1`) lets you run the pipeline without sending data to an external API.

---

## Workflow

The pipeline runs five steps in order. You can review and edit the output of each step before moving to the next one.

```mermaid
graph TD
    A[Topic Input] --> B[Research]
    B -->|Bullet Points| C[Outline]
    C -->|Structure| D[Draft]
    D -->|Text| E[SEO]
    E -->|JSON Meta| F[Social]
    F -->|Platform Posts| G[ZIP Export]
```

---

## Directory structure

```text
aicontentpipeline/
├── src/
│   ├── app/
│   │   ├── api/pipeline/
│   │   │   └── route.ts         # SSE API Route
│   │   ├── layout.tsx           # Global Layout
│   │   ├── page.tsx             # Main UI
│   │   └── globals.css          # Tailwind CSS
│   ├── components/
│   │   ├── PipelineStep.tsx     # Step Component
│   │   └── Stepper.tsx          # Progress UI
│   ├── lib/
│   │   ├── chains/              # LangChain Logic
│   │   │   ├── research.ts
│   │   │   ├── outline.ts
│   │   │   ├── draft.ts
│   │   │   ├── seo.ts
│   │   │   └── social.ts
│   │   ├── export.ts            # ZIP Generation
│   │   ├── models.ts            # LLM Instantiation
│   │   └── utils.ts             # Helpers
│   └── types/
│       └── pipeline.ts          # TypeScript Types
├── next.config.ts               # Next.js Config
├── tailwind.config.ts           # Tailwind Config
└── package.json                 # Dependencies
```

---

## Installation

Requires Node.js 20.x or later.

```bash
git clone https://github.com/GaneshArwan/AIContentPipeline.git
cd AIContentPipeline
npm install
npm run dev
```

Open `http://localhost:3000`, enter a topic and your API keys, then run the pipeline.

---

## License

Distributed under the MIT License. See `LICENSE` for details.
