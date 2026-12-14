# Studia

A desktop-first study workspace: organise courses, read your PDFs, break material into units and track focus sessions.

> **Status: work in progress.** The AI assistant and automatic PDF outline extraction are placeholders, and the weekly chart in Analytics shows sample data.

## What works today

- Accounts with token authentication
- Study projects, with PDF upload and an in-app reader
- Study units: add, edit, reorder and mark complete
- Focus timer sessions: start, pause, resume and complete

## Planned

- Real PDF outline extraction
- AI explain / simplify / translate / quiz on selected text
- Analytics from recorded sessions

## Stack

| Part | Tools |
|---|---|
| `frontend/` | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| `backend/` | Laravel 11, Sanctum, SQLite |
| `ai-worker/` | FastAPI (placeholder service) |

## Getting started

### API

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
php artisan serve
```

### Web app

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:3000. The app signs in to a seeded demo account for local development.
