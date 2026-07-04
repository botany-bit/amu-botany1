# Deployment Guide — BSc Student Counselling Portal

## ✅ Production Readiness Checklist

- [x] TypeScript strict type checking passes
- [x] Production build passes (`npm run build`)
- [x] Health check endpoint: `GET /api/health`
- [x] Global error boundary (`error.tsx`)
- [x] Loading states (`loading.tsx`)
- [x] Custom 404 page (`not-found.tsx`)
- [x] Toast notifications (react-hot-toast)
- [x] Sticky global navigation across all pages
- [x] Database schema managed with Drizzle ORM

## Requirements

| Component | Version |
|---|---|
| Node.js | 18+ |
| PostgreSQL | 12+ |
| npm | 9+ |

## Environment Variables

Create `.env` in the project root:

```
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE
```

## Deployment Steps

### 1. Install dependencies
```bash
npm install
```

### 2. Apply database schema
```bash
npx drizzle-kit push
```

### 3. Build for production
```bash
npm run build
```

### 4. Start the production server
```bash
npm start
```

The app runs on port 3000 by default. Set `PORT=8080 npm start` to change.

### 5. Verify deployment
```bash
curl http://localhost:3000/api/health
# Expected: {"ok":true}
```

## Optional: Seed Sample Data

```bash
curl http://localhost:3000/api/seed
```
Creates 5 branches (CS, MATH, PHY, CHEM, BIO) with sample students.

## Platform Deployment

### Vercel
1. Push repository to GitHub
2. Import project in Vercel
3. Add `DATABASE_URL` environment variable (use Vercel Postgres / Neon / Supabase)
4. Deploy — build command `npm run build` is auto-detected

### Docker
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

### VPS (PM2)
```bash
npm install -g pm2
npm run build
pm2 start npm --name counselling-portal -- start
pm2 save && pm2 startup
```

## Application Routes

| Route | Purpose |
|---|---|
| `/` | Dashboard with statistics |
| `/main-sheet` | Editable master sheet + Excel import |
| `/branch-wise` | Automatic branch-wise separation (counselling format) |
| `/students` | Student management form |
| `/export` | Export centre (Excel / PDF) |
| `/downloads` | Download Module — all files |

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Health check |
| GET/POST | `/api/students` | List / create students |
| PUT/DELETE | `/api/students/[id]` | Update / delete student |
| GET/POST | `/api/branches` | List / create branches |
| POST | `/api/import/excel` | Bulk import (Excel/CSV) |
| POST | `/api/export/excel` | Main / branch-wise / single-branch Excel |
| POST | `/api/export/course-wise` | Course-wise sheets (VAC/VOC split) |
| POST | `/api/export/pdf` | Printable HTML/PDF format |
| GET | `/api/download/template` | Excel import template |
| GET | `/api/download/courses` | Course codes catalog |

## Database Backup

```bash
pg_dump $DATABASE_URL > backup_$(date +%Y%m%d).sql
```

Restore:
```bash
psql $DATABASE_URL < backup_20260703.sql
```

## Troubleshooting

| Issue | Fix |
|---|---|
| `DATABASE_URL is required` | Check `.env` exists and is loaded |
| Build fails on types | Run `npx next typegen && npm exec tsc -- --noEmit` |
| Import errors | Verify branch names match exactly (e.g. "Computer Science") |
| Port in use | `PORT=8080 npm start` |
