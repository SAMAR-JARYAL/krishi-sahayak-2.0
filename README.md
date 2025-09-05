# Krishi Sahayak — Web Dashboard (React + Vite)

Mobile-first dashboard for smallholder farmers & field agents to capture geotagged plot photos, validate via AI+satellite, compute CO₂e, and manage carbon credits & payouts.

## Run locally

Using pnpm (preferred):

- pnpm install
- pnpm dev

Using npm:

- npm install
- npm run dev

Build:

- pnpm build
- pnpm start

## Mock APIs

- POST /api/auth/login
- POST /api/auth/signup
- GET /api/farmers/ME
- GET /api/plots
- GET /api/plots/:id
- POST /api/queue
- POST /api/sync
- GET /api/transactions

## Offline queue

- Uses IndexedDB via localForage (client/lib/queue.ts)

## Seed data

- public/mock-data contains JSON used for demos; Settings → "Seed 5 Plots" to populate local plots.

## Maps

- Leaflet + OpenStreetMap with clustering and popups.

## Deployment (free tier)

- To deploy, connect Netlify or Vercel MCP and trigger a deployment:
  - Netlify: Click [Connect Netlify MCP](#open-mcp-popover), then deploy.
  - Vercel: Click [Connect Vercel MCP](#open-mcp-popover), then deploy.
