# NagarChitra (নগরচিত্র)

A bilingual (Bangla and English) platform for reporting and tracking civic issues in Bangladesh.

**Live demo:** https://nagarchitra.vercel.app

> **Status: in development.** The issue screens currently run on sample data saved in the browser (`localStorage`). Sign-in and registration use the backend API, so they need the backend running.

## Features

- Report a civic issue and explore reported issues
- Area pages and statistics
- Dashboards for citizens, authorities and administrators
- Bangla and English interface
- Backend API for authentication, issues, confirmations, votes, statistics and audit logs, with role-based access

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | Next.js, React, TypeScript, Tailwind CSS, Leaflet, Socket.io client |
| Backend | Express, TypeScript, Prisma, PostgreSQL, Socket.io, JWT, Zod |

## Getting started

You need Node.js and a running PostgreSQL server.

```bash
git clone https://github.com/tamim127/nagarchitra.git
cd nagarchitra
npm install
npm --prefix backend install
cp backend/.env.example backend/.env   # then set DATABASE_URL and JWT_SECRET
npm --prefix backend run prisma:generate
npm run backend:migrate
npm run backend:seed
```

Start the backend and the frontend in two terminals:

```bash
npm run dev:backend   # API on http://localhost:5000
npm run dev           # app on http://localhost:3000
```

The frontend calls `http://localhost:5000/api` by default. Set `NEXT_PUBLIC_API_URL` to use another address.

## Project layout

```
src/            Next.js frontend
backend/src/    Express API
backend/prisma/ database schema and seed script
```

More about the API is in the [backend README](backend/README.md).

## Author

[MD Tamiul Alam](https://github.com/tamim127)
