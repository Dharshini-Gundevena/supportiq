# SupportIQ

SupportIQ is an AI-powered customer support chatbot. The goal is to answer customer questions from a product knowledge base, using retrieval-augmented generation (RAG) so replies stay grounded in product documentation.

**Current status:** early scaffold. The repository contains a Next.js frontend created with Create Next App. The home page is still the default starter screen. It does not accept questions, call a language model, or read a knowledge base.

Python, FastAPI, PostgreSQL, the OpenAI API, and RAG are planned. None of that code is in this repository yet.

## Project Overview

Support teams often answer the same product questions from manuals, FAQs, and release notes. SupportIQ is intended to sit in front of that material and give customers a conversational way to find an answer.

The project is split into two parts:

| Part | Role | Status |
| --- | --- | --- |
| `frontend/` | Web interface built with Next.js, React, TypeScript, and Tailwind CSS | Present. Starter page only. |
| Backend API | Will accept a question, retrieve relevant knowledge, and return an answer | Planned. No `backend/` directory yet. |

Today you can install the frontend, start the development server, and open the starter page in a browser. Chat, retrieval, and model calls come in later milestones.

## Problem Statement

Customers expect quick, accurate answers about a product: how a feature works, what a setting does, and how to fix a common error. Those answers usually already exist in documentation, but they are spread across pages that are hard to search in the middle of a support conversation.

Looking up the right passage by hand is slow. A general-purpose chatbot can reply quickly, but it may invent details that are not in the product docs.

SupportIQ is meant to close that gap. A customer will ask a question in plain language. The system will search a curated knowledge base, pass the matching passages to a language model, and return an answer based on those passages. That behavior is the target design. It is not implemented yet.

## Key Features

### Available now

- A Next.js App Router frontend in `frontend/`.
- React 19 and TypeScript, with strict type checking enabled.
- Tailwind CSS 4 for styling, including light and dark colors that follow the system theme.
- ESLint, using the Next.js Core Web Vitals and TypeScript configs.
- npm scripts to run the app in development, build it, start the production build, and lint it.

The visible page is the Create Next App starter. It shows the Next.js logo and links to Next.js templates and documentation. It is a placeholder, not the support chat.

### Planned

These features are not in the codebase. Do not expect them to work if you run the app today.

- A chat screen where a customer can type a question and read a reply.
- A FastAPI service that receives the question and returns an answer.
- PostgreSQL storage for knowledge-base documents and conversation history.
- Document ingestion: loading product docs, splitting them into passages, and storing embeddings.
- Retrieval-augmented generation: search the knowledge base, then ask the OpenAI API to answer from the retrieved passages.
- A clear signal when the knowledge base does not contain enough information to answer.

## Technology Stack

Versions below are the ones declared in `frontend/package.json`.

### In the repository

| Technology | Version | Use |
| --- | --- | --- |
| [Next.js](https://nextjs.org/) | 16.5.0 | Web framework (App Router) |
| [React](https://react.dev/) | 19.3.1 | User interface |
| [TypeScript](https://www.typescriptlang.org/) | 5.x | Typed frontend code |
| [Tailwind CSS](https://tailwindcss.com/) | 4.3.3 | Styling |
| ESLint | 10.x | Linting, with `eslint-config-next` 16.5.0 |

The Next.js config uses Turbopack for CSS, including the Tailwind Turbopack loader.

### Planned

| Technology | Intended use |
| --- | --- |
| Python | Backend language |
| [FastAPI](https://fastapi.tiangolo.com/) | HTTP API for questions and answers |
| [PostgreSQL](https://www.postgresql.org/) | Documents, embeddings, and conversations |
| [OpenAI API](https://platform.openai.com/docs) | Language-model answers |
| Retrieval-augmented generation | Ground answers in the product knowledge base |

No Python package list, database schema, or API client exists yet. This table describes the intended stack, not installed dependencies.

## Project Structure

```text
.
├── .gitignore              # Ignores dependencies, builds, and secret env files
├── README.md               # This file
└── frontend/               # Next.js application
    ├── app/
    │   ├── globals.css     # Global styles and Tailwind import
    │   ├── layout.tsx      # Root layout, fonts, and page metadata
    │   └── page.tsx        # Home page (Create Next App starter)
    ├── public/             # Static SVG assets from the starter
    ├── eslint.config.mjs   # ESLint configuration
    ├── next.config.ts      # Next.js configuration
    ├── package.json        # Frontend dependencies and scripts
    ├── package-lock.json   # Locked npm dependency tree
    ├── tsconfig.json       # TypeScript configuration
    └── README.md           # Default Create Next App readme
```

`frontend/.next/` and `frontend/node_modules/` appear after you install dependencies and start the dev server. Both are gitignored.

The root `.gitignore` already ignores a future `backend/.venv` and `backend/.env`. That folder has not been created.

## Installation Instructions

You only need the frontend toolchain for the code that exists today.

### Prerequisites

- [Node.js](https://nodejs.org/) 20.9 or later (Next.js 16 requires this)
- npm (included with Node.js)
- Git, if you are cloning the repository

Check the versions:

```bash
node -v
npm -v
```

### Install dependencies

From the repository root:

```bash
cd frontend
npm install
```

`npm install` reads `package-lock.json` and installs Next.js, React, TypeScript, Tailwind CSS, and the lint tools into `frontend/node_modules`.

Python, FastAPI, PostgreSQL, and an OpenAI account are **not** required to run the current app.

## How to Run Locally

Commands below are run from the `frontend` directory.

### Development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). You should see the default Next.js starter page. The page reloads when you edit files under `frontend/app`.

Stop the server with `Ctrl+C` in the terminal.

### Production build

This compiles the starter app. It does not deploy it anywhere.

```bash
npm run build
npm start
```

`npm start` serves the build on [http://localhost:3000](http://localhost:3000). Run `npm run build` again after you change the code.

### Lint

```bash
npm run lint
```

## Environment Variables

The current frontend does not read any environment variables. You can run `npm run dev` without creating a `.env` file.

The root `.gitignore` already excludes secret files (`.env`, `.env.*`, `frontend/.env.local`, and `backend/.env`) and allows a future `.env.example` to be committed. No example env file is in the repo yet, because nothing consumes those values.

When the backend is added, it is expected to need variables like these. **Do not add real keys to the repository.**

| Variable | Planned purpose | Used today |
| --- | --- | --- |
| `OPENAI_API_KEY` | Authenticate requests to the OpenAI API | No |
| `DATABASE_URL` | Connect the API to PostgreSQL | No |

Names may change when the backend is designed. Until that code exists, creating these variables has no effect on the app.

## Development Roadmap

| Phase | Work | Status |
| --- | --- | --- |
| 1. Frontend scaffold | Next.js, React, TypeScript, and Tailwind CSS app that runs locally | Done |
| 2. Chat interface | Replace the starter page with a support chat layout: message list, input, and loading and error states | Not started |
| 3. API service | Add a Python FastAPI app with a health check and a question endpoint | Not started |
| 4. Database | Add PostgreSQL for documents and conversations, with a schema and local setup steps | Not started |
| 5. Knowledge base | Ingest product documents, split them into passages, and store embeddings | Not started |
| 6. RAG answers | Retrieve relevant passages and call the OpenAI API to draft an answer from them | Not started |
| 7. End-to-end chat | Connect the Next.js UI to the API and show the answer in the browser | Not started |

Phases 2 through 7 are the planned order of work. They are not available in this repository.

## Future Improvements

These ideas sit beyond the roadmap above. They are not scheduled, and no code for them exists.

- Show the source passages used for an answer, so a customer can open the original document.
- Let an editor upload or update knowledge-base articles without changing application code.
- Stream the reply as it is generated.
- Ask the customer whether an answer helped, and store that feedback.
- Hand the conversation to a human agent when retrieval confidence is low.
- Add sign-in and separate knowledge bases per product or team.
- Add automated checks that compare answers with a set of known questions.
- Add request limits, structured logging, and monitoring around the API.
