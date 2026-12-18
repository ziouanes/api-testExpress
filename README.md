# Task API (Express)

A small REST API built with Express that manages a list of tasks. It provides full CRUD operations on tasks kept in memory and is meant to serve a React task manager frontend.

## Features

- Health check route (`GET /`) that confirms the API is running
- CRUD endpoints for tasks under `/api/tasks`
- In-memory data store seeded with two sample tasks (data resets when the server restarts)
- JSON and URL-encoded request body parsing
- CORS restricted to an allow-list of frontend origins (requests without an origin, such as curl, are also accepted)
- Configurable port through the `PORT` environment variable (defaults to 5000)

## Tech Stack

- Node.js 18
- Express 4
- cors
- body-parser

`mongoose` and `dotenv` are listed in `package.json` but are not used by the current code.

## Getting Started

### Prerequisites

- Node.js 18 and npm

### Install and run

```bash
npm install
npm start
```

The server starts on http://localhost:5000, or on the port set in `PORT`.

### Allowing your frontend

Edit the `allowedOrigins` array at the top of `server.js` to include the URL of your frontend (for example `http://localhost:3000` during development). Requests from other origins are rejected by CORS.

## API Endpoints

| Method | Endpoint          | Description                     | Body |
| ------ | ----------------- | ------------------------------- | ---- |
| GET    | `/`               | Check that the API is running   | |
| GET    | `/api/tasks`      | List all tasks                  | |
| GET    | `/api/tasks/:id`  | Get one task (404 if not found) | |
| POST   | `/api/tasks`      | Create a task                   | `{ "title": "..." }` |
| PUT    | `/api/tasks/:id`  | Update a task (404 if not found)| `{ "title": "...", "completed": true }` (both optional) |
| DELETE | `/api/tasks/:id`  | Delete a task                   | |

A task looks like this:

```json
{ "id": 1, "title": "Apprendre Express", "completed": false }
```

Example:

```bash
curl -X POST http://localhost:5000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "New task"}'
```

## Deployment (Glitch)

1. Push this repository (containing `server.js` and `package.json`) to GitHub. The `start` script (`node server.js`) is already defined.
2. On Glitch, create a new project with **Import from GitHub** and paste the repository URL. Glitch installs the dependencies and starts the server automatically.
3. The API is then available at `https://<your-project-name>.glitch.me/api/tasks`.
4. Add the deployed frontend URL to `allowedOrigins` in `server.js` so the browser can call the API.
