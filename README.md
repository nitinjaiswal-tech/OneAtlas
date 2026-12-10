# OneAtlas

### AI Model Discovery & Intelligence Platform

> Explore, compare, and evaluate AI models across providers from a single, responsive interface.

[![Live Demo](https://img.shields.io/badge/Live_Demo-oneatlas.vercel.app-0ea5e9?style=for-the-badge)](https://oneatlas-eta.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149eca?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

**OneAtlas** is a full-stack Next.js application for discovering and comparing AI models. It combines a searchable model catalog, provider profiles, benchmark rankings, side-by-side comparisons, cost estimation, and a guided model-finding workflow.

The project is designed to demonstrate practical full-stack engineering: typed data models, server and client boundaries, REST API design, optional database integration, responsive UI, and resilient demo-data fallback.

## Live Demo

[![Open OneAtlas](https://img.shields.io/badge/Open_Live_Demo-oneatlas--eta.vercel.app-0ea5e9?style=for-the-badge)](https://oneatlas-eta.vercel.app)

**Explore the deployed application:** [https://oneatlas-eta.vercel.app](https://oneatlas-eta.vercel.app)

**GitHub repository:** [nitinjaiswal-tech/OneAtlas](https://github.com/nitinjaiswal-tech/OneAtlas)

## Screenshots

| Dashboard | Model Explorer |
| --- | --- |
| ![OneAtlas dashboard](public/screenshots/dashboard.png) | ![OneAtlas model explorer](public/screenshots/models.png) |

| Model Comparison | Rankings |
| --- | --- |
| ![OneAtlas model comparison](public/screenshots/compare.png) | ![OneAtlas rankings](public/screenshots/rankings.png) |

| Provider Directory | Smart Model Finder |
| --- | --- |
| ![OneAtlas provider directory](public/screenshots/providers.png) | ![OneAtlas Smart Model Finder](public/screenshots/finder.png) |

---

## Key Features

- **Advanced model discovery** - Search and filter models by provider, capability, category, price, and context-window size.
- **Detailed model profiles** - Review context limits, input/output pricing, modalities, capabilities, release details, and benchmark scores.
- **Side-by-side comparison** - Compare up to four models with normalized specifications and pricing.
- **Benchmark rankings** - Explore overall, coding, reasoning, speed, and cost-efficiency rankings.
- **Smart Model Finder** - Shortlist models using task, budget, context, and capability requirements.
- **Token cost calculator** - Estimate input, output, and combined token costs.
- **Provider directory** - Browse provider profiles and their associated models.
- **Favorites** - Persist selected models in browser local storage.
- **Responsive dashboard** - Present catalog summaries and visualizations across desktop and mobile layouts.
- **Database-optional experience** - Run immediately with bundled demo data or connect PostgreSQL for persistence.

---

## Technology Stack

| Area | Technology |
| --- | --- |
| Framework | Next.js 16 App Router |
| UI | React 19, TypeScript 5 |
| Styling | Tailwind CSS 4, Lucide React |
| Data visualization | Recharts |
| Validation | Zod |
| Database | PostgreSQL |
| ORM | Prisma 7 |
| Package manager | npm |
| Deployment | Vercel |

## Architecture

```mermaid
flowchart LR
    A[AI Models & Providers] --> B[Demo Data / PostgreSQL]
    B --> C[Prisma Data Layer]
    C --> D[REST API]
    D --> E[Next.js Dashboard]
```

The application can use bundled demo data for an immediate local or deployed demo, or PostgreSQL through Prisma when `DATABASE_URL` is configured. API route handlers provide the catalog, provider, ranking, benchmark, and comparison data consumed by the Next.js interface.

## Engineering Highlights

- Built reusable, typed UI components and application navigation for a consistent experience.
- Designed a normalized Prisma schema for providers, models, capabilities, benchmarks, and favorites.
- Added an optional PostgreSQL data layer with typed demo-data fallback when `DATABASE_URL` is not configured.
- Implemented REST API routes for catalog discovery, filtering, provider profiles, rankings, benchmarks, and comparisons.
- Used Zod for API-facing validation and TypeScript throughout shared domain types.
- Added local favorites persistence without requiring authentication or a database account.
- Structured the application for server-rendered routes, interactive client tools, and responsive layouts.

---

## Application Routes

| Route | Purpose |
| --- | --- |
| `/` | Dashboard, featured models, and token cost calculator |
| `/models` | Searchable and filterable model catalog |
| `/models/[slug]` | Individual model specifications and benchmarks |
| `/compare` | Side-by-side model comparison |
| `/rankings` | Benchmark and performance rankings |
| `/providers` | Provider directory |
| `/providers/[slug]` | Provider profile and associated models |
| `/finder` | Requirements-based Smart Model Finder |
| `/favorites` | Browser-saved models |

## REST API

All API endpoints use `GET` and return JSON.

| Endpoint | Purpose |
| --- | --- |
| `/api/models` | List and filter the model catalog |
| `/api/models/[slug]` | Retrieve a model by slug |
| `/api/providers` | List providers and model counts |
| `/api/providers/[slug]` | Retrieve a provider and associated models |
| `/api/rankings` | Retrieve ranking categories and model scores |
| `/api/benchmarks` | Retrieve benchmark groups and top models |
| `/api/compare` | Compare up to four models by slug |

### Example

```text
/api/models?search=claude&provider=anthropic&maxPrice=5&minContext=128000&sort=inputPrice&page=1&pageSize=8
```

Supported model filters include `search`, `provider`, `capability`, `category`, `maxPrice`, `minContext`, `sort`, `page`, and `pageSize`.

---

## Run Locally

### Requirements

- Node.js 20.9 or newer
- npm
- PostgreSQL only for the optional database-backed catalog

### Demo mode

```bash
git clone https://github.com/nitinjaiswal-tech/OneAtlas.git
cd OneAtlas
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

When `DATABASE_URL` is unset, OneAtlas uses the bundled demo catalog and no database setup is required.

### PostgreSQL setup

1. Copy the environment template:

   ```powershell
   Copy-Item .env.example .env
   ```

2. Replace `DATABASE_URL` with a PostgreSQL connection string.

3. Create and apply the Prisma migration:

   ```bash
   npm run db:migrate -- --name init
   ```

4. Seed the demo catalog:

   ```bash
   npm run db:seed
   ```

5. Start the development server:

   ```bash
   npm run dev
   ```

Open Prisma Studio at any time with:

```bash
npm run db:studio
```

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Generate Prisma Client and start Next.js development mode |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run the TypeScript compiler without emitting files |
| `npm run build` | Generate Prisma Client and create a production build |
| `npm start` | Start the production server |
| `npm run db:migrate -- --name init` | Create and apply a development migration |
| `npm run db:seed` | Seed PostgreSQL with demo catalog data |
| `npm run db:studio` | Open Prisma Studio |

---

## Project Structure

```text
src/
  app/
    api/                  # REST API route handlers
    compare/              # Side-by-side comparison
    favorites/            # Browser-saved models
    finder/               # Smart Model Finder
    models/               # Catalog and model detail routes
    providers/            # Provider directory and profiles
    rankings/             # Rankings and benchmark views
    page.tsx              # Dashboard
    layout.tsx            # Root layout
    globals.css           # Global styles
  components/
    app-shell.tsx         # Shared application shell
    tools.tsx             # Finder and cost calculator
    ui.tsx                # Shared UI components
  lib/
    data.ts               # Demo/database data abstraction
    db.ts                 # Prisma client setup
    demo-data.ts          # Bundled catalog data
    types.ts              # Shared domain types

prisma/
  schema.prisma           # Relational data model
  seed.ts                 # Demo catalog seed

public/screenshots/        # Project screenshots
```

---

## Data Notice

Catalog pricing and benchmark values are illustrative demo data, not verified live provider information. The model catalog is intended to demonstrate discovery and comparison workflows; current pricing and availability should be confirmed directly with providers before production use.

## License

This project is available for educational and portfolio use.
