# CRM WebApp (Vercel Starter — Option B)

**What you get**
- Vite React SPA at root
- Vercel Serverless API under `/api` with mock data
- RFQ page renders **RFQ Lines + Related Quotes**

## Local dev
```bash
npm ci
npm run dev
# http://localhost:5173
```

## Build
```bash
npm run build
```

## Deploy to Vercel
- Framework: Vite
- Build Command: `npm run build`
- Output Directory: `dist`
- Functions: `/api/*`

## Test after deploy
- Web: `https://<your-crm>.vercel.app/`
- Jobs: `/jobs`
- RFQ demo: `/rfqs/rfq1`

## Troubleshooting
- If build fails on plugin: ensure `@vitejs/plugin-react` is present (it is) and Vercel Node is 18+.
