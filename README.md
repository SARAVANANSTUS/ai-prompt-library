# AI Prompt Library

A full-stack web application for browsing, creating, and tracking AI prompts.

## Tech Stack

- **Frontend:** Angular 16 (standalone components)
- **Backend:** Django 4.2 (standard views, no DRF)
- **Database:** PostgreSQL 15
- **Cache:** Redis 7 (view count tracking)
- **Containerization:** Docker + Docker Compose

## Quick Start

```bash
docker-compose up --build
```

Then open:
- **Frontend:** http://localhost:4200
- **Backend API:** http://localhost:8000/prompts/

The backend automatically runs migrations and seeds 5 sample prompts on startup.

## API Endpoints

| Method | Endpoint           | Description                          |
|--------|--------------------|--------------------------------------|
| GET    | `/prompts/`        | List all prompts                     |
| POST   | `/prompts/`        | Create a new prompt                  |
| GET    | `/prompts/<id>/`   | Get prompt detail + increment views  |

### POST /prompts/ — Request Body

```json
{
  "title": "My Prompt (min 3 chars)",
  "content": "Detailed prompt content (min 20 chars)",
  "complexity": 5
}
```

## Project Structure

```
ai-prompt-library/
├── backend/
│   ├── backend/          # Django project settings
│   ├── prompts/          # Prompts app (models, views, urls)
│   ├── Dockerfile
│   ├── manage.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/   # Angular components
│   │   │   ├── services/     # HTTP service
│   │   │   ├── app.component.ts
│   │   │   └── app.routes.ts
│   │   ├── index.html
│   │   └── main.ts
│   ├── angular.json
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml
└── README.md
```

## Features

- Browse prompts with complexity badges (green/orange/red)
- View prompt details with live Redis-backed view counter
- Add new prompts with reactive form validation
- Sample data seeded automatically
- Fully containerized — one command to start
