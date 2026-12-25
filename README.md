# SIPELITA Frontend

Web interface for a Kementerian Lingkungan Hidup (Indonesia) system where regional environment offices submit environmental performance reports, and the ministry data center reviews, scores, and ranks them.

**Backend:** [sipelita-backend](https://github.com/Nazirii/sipelita-backend)
**Team:** [Avin1731](https://github.com/Avin1731) built the first version of the frontend. I continued it, mainly the data center and regional office dashboards, and connected it to the API.

## Screens by role

| Role | Screens |
|---|---|
| Admin | Account approval, data center accounts, activity logs, deadlines |
| Data center | Document review, scoring stages, ranking, deadlines |
| Regional office | Document and table upload, templates, stage results |

## Tech stack

Next.js 16, React 19, TypeScript, Tailwind CSS 4, axios, Chart.js, Leaflet.

## Run locally

Requires Node.js 20+ and a running [backend](https://github.com/Nazirii/sipelita-backend).

```bash
cd fe-sipelita
npm install
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3000`.

## Project structure

```
fe-sipelita/app          pages, grouped by role
fe-sipelita/components   shared UI
fe-sipelita/context      authentication state
fe-sipelita/lib          API client
```

## Limitations

- No automated tests.
