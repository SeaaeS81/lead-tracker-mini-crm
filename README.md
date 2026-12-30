# Lead Tracker – Mini CRM

A lightweight full-stack CRM for managing leads, recording comments, searching, filtering and pagination.

## Screenshot

![Lead Tracker dashboard with four demonstration leads](./crm-dashboard.png)

Actual screenshot from the running application in [GitHub Actions – Portfolio preview #2](https://github.com/SeaaeS81/lead-tracker-mini-crm/actions/runs/52776233427), using fictional demo records. The workflow started the frontend, backend and MongoDB, created four leads through the API and captured the dashboard in Chromium. It does not constitute a complete CRUD or production-build test.

## Technology

- Frontend: Next.js 14 (App Router), TypeScript, Tailwind CSS
- Backend: NestJS, MongoDB, Mongoose, Swagger
- Development environment: Docker Compose

## Run with Docker

```bash
docker compose up --build
```

- Frontend: http://localhost:3000
- Backend API: http://localhost:3001/api
- Swagger: http://localhost:3001/api/docs

## Local setup (without Docker)

Start a local MongoDB instance, then run the backend and frontend in separate terminals.

Backend:

```bash
cd backend
cp .env.example .env
npm install
npm run start:dev
```

Backend environment:

```text
MONGODB_URI=mongodb://localhost:27017/lead_tracker
PORT=3001
```

Frontend:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Frontend environment:

```text
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/leads` | List leads with pagination, search, filters and sorting |
| POST | `/api/leads` | Create a lead |
| GET | `/api/leads/:id` | Lead details |
| PATCH | `/api/leads/:id` | Update a lead |
| DELETE | `/api/leads/:id` | Delete a lead |
| GET | `/api/leads/:id/comments` | List comments |
| POST | `/api/leads/:id/comments` | Add a comment |

List query parameters: `page`, `limit`, `status`, `q`, `sort`, `order`.

## Further improvements

- Add comprehensive unit and end-to-end tests.
- Verify a production build and all CRUD workflows.
