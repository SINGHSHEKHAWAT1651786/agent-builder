# Agent Builder

Agent Builder is a web app for creating, configuring, and running AI agents in a visual workflow editor. Users can start from a template or a blank agent, connect workflow nodes, choose a model and tools, then test the agent in a streaming chat playground.

## Features

- **Visual workflow editor** for composing start, agent, and end nodes.
- **Configurable agents** with instructions, model IDs, tools, and workflow execution limits.
- **Starter templates** for weather, web research, travel, writing, coding, and pull request review.
- **Streaming playground** that shows assistant output and tool activity as a run progresses.
- **Conversation history** stored with the agent in PostgreSQL. Agent definitions and canvas layouts are saved per user.
- **Optional conversation memory** to include earlier messages in an agent run.
- **Built-in tools**:
  - Calculator
  - Weather forecasts via Open-Meteo
  - Web search via Tavily and webpage reading
  - GitHub file reading, code search, pull request details, and diffs
- **Custom HTTP tools** configured with a method, URL, headers, request body, parameters, and timeout.
- **GitHub sign-in** with Better Auth. GitHub tools use the signed-in user's GitHub account.

## Technology

- Next.js App Router, React, and TypeScript
- React Flow for the visual workflow canvas
- LangChain and LangGraph for agent tools and graph execution
- OpenAI chat models for agent responses
- Better Auth for GitHub OAuth sign-in
- Prisma ORM 7 with the PostgreSQL driver adapter
- TanStack Query for client-side data fetching

## Requirements

- Node.js compatible with the installed Next.js version
- Corepack and pnpm (the package manager is pinned in `package.json`)
- A PostgreSQL database
- A GitHub OAuth app
- An OpenAI API key to run agents
- A Tavily API key to enable web search (optional)

## Getting started

### 1. Install dependencies

From the project root:

```powershell
corepack pnpm install
```

### 2. Configure environment variables

Create a local `.env` file from the example:

```powershell
Copy-Item .env.example .env
```

Edit `.env` and set the values below:

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string. Replace the example value with the credentials for your database. URL-encode special characters in the password. |
| `BETTER_AUTH_SECRET` | Yes | Secret used by Better Auth. Generate a private value, for example with `node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"`. |
| `BETTER_AUTH_URL` | Yes | Base URL for the app, such as `http://localhost:3000` during local development. |
| `GITHUB_CLIENT_ID` | Yes | Client ID for the GitHub OAuth app. |
| `GITHUB_CLIENT_SECRET` | Yes | Client secret for the GitHub OAuth app. |
| `OPENAI_API_KEY` | Yes, to run agents | API key used by the OpenAI chat model integration. |
| `TAVILY_API_KEY` | No | Enables the Web Search tool. Without it, that tool reports that search is not configured. |

Set the GitHub OAuth app's callback URL to:

```text
http://localhost:3000/api/auth/callback/github
```

The database named in `DATABASE_URL` must already exist and be reachable. The `.env.example` connection string is only an example; change its username, password, host, port, and database name to match your PostgreSQL setup. Keep `.env` private and do not commit it.

### 3. Apply database migrations

```powershell
corepack pnpm db:migrate
```

This runs Prisma's development migration command. If the Prisma schema changes, regenerate the client with:

```powershell
corepack pnpm exec prisma generate
```

### 4. Start the development server

```powershell
corepack pnpm dev
```

Open [http://localhost:3000](http://localhost:3000). The home route redirects to `/agents`; unauthenticated users are sent to `/login`.

## Using the app

1. Sign in with GitHub.
2. Create a blank agent or choose one of the starter templates.
3. Open the agent builder and configure its workflow, instructions, model, tools, and GitHub repository settings where needed.
4. Save the agent and use its chat playground to run it. Responses and tool events stream into the conversation.

Popular model IDs are provided in the builder, including `gpt-4o-mini`, `gpt-4o`, `gpt-4.1-mini`, `gpt-4.1`, and `o3-mini`. The settings also accept other model IDs supported by the configured OpenAI integration.

## Routes

| Route | Description |
| --- | --- |
| `/` | Redirects to the agent list. |
| `/login` | GitHub sign-in. |
| `/agents` | List and manage the signed-in user's agents. |
| `/agents/new` | Create an agent. |
| `/agents/[agentId]/builder` | Edit and run an agent. |
| `/api/agents/[agentId]/runs` | Authenticated streaming endpoint for agent runs. |

Agent data and conversations are scoped to the signed-in user. The run endpoint validates its input, checks ownership of the agent and conversation, and streams events using Server-Sent Events.

## Project structure

```text
app/                 Next.js pages, layouts, and API routes
components/          Shared UI components
hooks/               Shared React hooks
lib/                 Auth, database client, and shared utilities
modules/
  agents/            Agent pages, templates, and persistence actions
  auth/              Sign-in and session actions
  builder/           Workflow editor, node settings, and builder state
  playground/        Chat UI and streaming client
  runtime/           Workflow compilation and agent execution
  tools/             Built-in, GitHub, and custom HTTP tools
  workflows/         Workflow schemas and definition migrations
prisma/              PostgreSQL schema and migrations
```

## Useful commands

| Command | Description |
| --- | --- |
| `corepack pnpm dev` | Start the development server. |
| `corepack pnpm build` | Create a production build. |
| `corepack pnpm start` | Start the production server after building. |
| `corepack pnpm lint` | Run ESLint. |
| `corepack pnpm db:migrate` | Create and apply a development migration. |
| `corepack pnpm db:studio` | Open Prisma Studio for the configured database. |

## License

No license is currently specified in this repository. Add a `LICENSE` file before distributing the project under an open-source license.
