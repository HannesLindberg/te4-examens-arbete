# te4-examens-arbete

A tool for writing, organising and testing LLM prompts. You create **system** and **user** prompts, tag them with **properties**, send a system/user prompt pair to an LLM, and store the responses (**outputs**) so you can compare how different prompts perform.

The project has two parts:

| Part | Directory | Stack |
|------|-----------|-------|
| Backend (REST API) | [`llm-analysis/`](llm-analysis) | Go, chi, pgx (PostgreSQL), OpenRouter via `openai-go` |
| Frontend | [`prompt-engineer/`](prompt-engineer) | React 19, TypeScript, Vite, React Router |

## Features

- Create, view, edit and delete prompts. Each prompt has a title, text and a type (`system` or `user`).
- Tag prompts with properties and edit those tags later.
- Run a system prompt and a user prompt against an LLM and save the response as an output.
- Browse and delete saved outputs.

## Architecture

```
React frontend (Vite, :5173)  --HTTP/JSON-->  Go API (chi, :8080)  -->  PostgreSQL
                                                     |
                                                     +--> OpenRouter (LLM)
```

### Data model

| Table | Purpose |
|-------|---------|
| `prompts` | `id`, `text`, `type` (`system` / `user`), `title` |
| `outputs` | `id`, `text`, `system_prompt_id`, `user_prompt_id` |
| `properties` | `id`, tag name |
| `prompts_to_properties` | `id`, `prompt_id`, `property_id` (many-to-many link) |

The repository has no migrations or schema file, so you need to create these tables yourself. The columns above are inferred from the SQL queries in [`llm-analysis/internal/db.go`](llm-analysis/internal/db.go).

### API

The server listens on port `8080`. CORS only allows requests from `http://localhost:5173`.

| Method | Path | Description |
|--------|------|-------------|
| GET | `/prompts` | List all prompts |
| GET | `/prompts/{id}` | Get one prompt |
| POST | `/prompts` | Create a prompt (`text`, `type`, `title`, `property_ids`) |
| POST | `/prompts/{id}/edit` | Update a prompt and replace its properties (`text`, `type`, `title`, `propsIDs`) |
| DELETE | `/prompts/delete/{id}` | Delete a prompt |
| GET | `/prompts/{id}/properties` | List prompt-to-property links (currently returns the links for all prompts) |
| GET | `/propertiesForPrompts` | List all prompt-to-property links |
| GET | `/properties` | List all properties |
| GET | `/outputs` | List all outputs |
| POST | `/outputs` | Call the LLM with `systemPrompt` and `userPrompt` and store the response, linked to `systemPromptId` and `userPromptId` |
| DELETE | `/outputs/delete/{id}` | Delete an output |

### Frontend routes

| Route | Page |
|-------|------|
| `/` | Home |
| `/prompts` | List prompts and create new ones |
| `/prompts/:id` | View a prompt |
| `/prompts/edit/:id` | Edit a prompt |
| `/outputs` | List outputs |
| `/stats` | Stats (placeholder, not implemented yet) |

## Getting started

### Prerequisites

- [Go](https://go.dev/) 1.25 or newer
- [Node.js](https://nodejs.org/) and npm
- A PostgreSQL database (the project is written for a hosted Postgres such as Supabase) with the tables above
- An [OpenRouter](https://openrouter.ai/) API key

### 1. Configure environment variables

Create a `.env` file in the repository root (it is git-ignored):

```env
DATABASE_URL=postgres://user:password@host:5432/dbname
OPENROUTER_API_KEY=your-openrouter-key
```

The backend uses the model `openai/gpt-oss-120b:free`. To change it, edit [`llm-analysis/internal/ai_providers/openrouter.go`](llm-analysis/internal/ai_providers/openrouter.go).

### 2. Start the backend

From the repository root:

```bash
make run
```

This runs `go run ./llm-analysis/cmd/llm-analysis/main.go` and starts the API on `http://localhost:8080`.

### 3. Start the frontend

```bash
cd prompt-engineer
npm install
npm run dev
```

Then open `http://localhost:5173`.

The frontend calls the API at the hard-coded address `http://localhost:8080` (see [`prompt-engineer/src/services/apiService.ts`](prompt-engineer/src/services/apiService.ts)).

### Other frontend scripts

| Command | Description |
|---------|-------------|
| `npm run build` | Type-check and build for production |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build |

## Project structure

```
.
├── Makefile                     # `make run` starts the backend
├── go.mod / go.sum
├── llm-analysis/                # Go backend
│   ├── cmd/llm-analysis/main.go # Entry point
│   └── internal/
│       ├── app.go               # Router, CORS and route registration
│       ├── handler.go           # HTTP handlers
│       ├── db.go                # Models and PostgreSQL queries
│       └── ai_providers/
│           └── openrouter.go    # LLM provider (OpenRouter)
└── prompt-engineer/             # React frontend
    ├── src/
    │   ├── pages/               # Home, Prompts, Prompt, EditPrompts, Outputs, Stats
    │   ├── components/          # Header, sidebar, prompt and output components
    │   └── services/apiService.ts  # API client
    └── types/                   # Shared TypeScript types
```

## Known limitations

- The API URL, port and CORS origin are hard-coded for local development.
- There is no database schema or migration file in the repository.
- The **Stats** page is a placeholder.
