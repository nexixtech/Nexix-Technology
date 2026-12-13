# Nexix Technology

> **Digital Solutions. Real Impact.**  
> *Transform Ideas Into Digital Success — Building Your Digital Future, One Website at a Time.*

A modern, high-performance corporate web platform for **Nexix Technology**, built with React, Vite, Tailwind CSS v4, and Supabase. Designed with a sleek dark/light editorial aesthetic, interactive 3D HTML5 Canvas visuals, and a dynamic CMS-backed architecture for services, portfolio projects, case studies, insights, careers, and client inquiries.

---

## Key Capabilities & Features

- **Interactive 3D Hero Experience**: Custom HTML5 Canvas 3D cube cluster (`HeroCube`) with pointer drag physics, depth shading, glow effects, and twinkling particle fields.
- **Dark & Light Theme System**: Persistent theme preference (`localStorage`) with smooth transitions across the landing experience and sub-pages.
- **Dynamic Content Architecture (Supabase)**:
  - **Services Catalog**: Dynamically fetched service offerings with inclusions and coming-soon states.
  - **Portfolio & Case Studies**: Filterable project showcase with category transitions and case study links.
  - **Insights / Blog**: Published articles with categories, excerpts, featured flags, and author metadata.
  - **Careers**: Live job openings filtered by active status, department, location, and job type.
  - **Team Directory**: Team member profiles ordered by display priority.
  - **Contact & Lead Capture**: Client-side validated inquiry form persisting submissions directly to Supabase.
- **Resilient UX States**: Dedicated `LoadingScreen`, `LoadingState`, `EmptyState`, and `ErrorState` components, plus static fallbacks on the landing page for uninterrupted presentation.
- **Responsive Navigation**: Desktop navigation bar and full-screen mobile drawer menu.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | React 19, Vite 8 |
| **Routing** | React Router DOM v7 |
| **Styling & Typography** | Tailwind CSS v4 (`@tailwindcss/vite`), Space Grotesk, Inter, JetBrains Mono |
| **Backend & Database** | Supabase (`@supabase/supabase-js`) / PostgreSQL with Row Level Security (RLS) |
| **Icons & Graphics** | Lucide React, Custom SVG & HTML5 Canvas |
| **Code Quality** | ESLint 10 (`eslint-plugin-react-hooks`, `eslint-plugin-react-refresh`) |

---

## Project Structure

```text
Nexix-Technology-main/
├── public/                     # Static assets & SEO
│   ├── favicon.svg
│   ├── icons.svg
│   └── sitemap.xml
├── supabase/
│   └── schema.sql              # PostgreSQL tables, triggers, indexes & RLS policies
├── src/
│   ├── assets/                 # Local media & SVG assets
│   ├── components/             # Reusable UI & visual components
│   │   ├── CTABanner.jsx
│   │   ├── Cursor.jsx
│   │   ├── DigitalGlobe.jsx
│   │   ├── ECGBackground.jsx
│   │   ├── EmptyState.jsx
│   │   ├── ErrorState.jsx
│   │   ├── Footer.jsx
│   │   ├── LoadingScreen.jsx
│   │   ├── LoadingState.jsx
│   │   ├── Navbar.jsx
│   │   ├── NewSections.jsx
│   │   ├── StatCounter.jsx
│   │   └── continentData.js
│   ├── hooks/                  # Custom data-fetching hooks
│   │   ├── useBlogPosts.js
│   │   ├── useJobs.js
│   │   ├── useProjects.js
│   │   └── useServices.js
│   ├── lib/
│   │   └── supabase.js         # Supabase client initialization
│   ├── pages/                  # Route-level page views
│   │   ├── About.jsx
│   │   ├── Blog.jsx
│   │   ├── Careers.jsx
│   │   ├── CaseStudies.jsx
│   │   ├── Contact.jsx
│   │   ├── Home.jsx
│   │   ├── Portfolio.jsx
│   │   ├── Services.jsx
│   │   └── lander.jsx
│   ├── services/               # Supabase data-access layer
│   │   ├── blogService.js
│   │   ├── careerService.js
│   │   ├── contactService.js
│   │   ├── projectService.js
│   │   ├── serviceService.js
│   │   └── teamService.js
│   ├── App.jsx                 # Root router, theme state & landing hero
│   ├── index.css               # Tailwind v4 theme tokens & custom animations
│   └── main.jsx                # Application entry point
├── .env.example                # Environment variable template
├── eslint.config.js            # ESLint configuration
├── index.html                  # Document head, SEO metadata & fonts
├── package.json                # Dependencies & npm scripts
└── vite.config.js              # Vite & Tailwind plugin configuration
```

---

## Application Routes

| Route | Page | Description |
| :--- | :--- | :--- |
| `/` | Landing Page | Interactive 3D hero, services preview, filterable projects, insights, and footer |
| `/about` | About Us | Company story, values, and team directory |
| `/services` | Services | Full service offerings and inclusions |
| `/portfolio` | Portfolio | Filterable showcase of delivered digital products |
| `/case-studies` | Case Studies | Deep-dive project breakdowns and outcomes |
| `/blog` | Insights | Published articles and industry perspectives |
| `/careers` | Careers | Active job openings and company culture |
| `/contact` | Contact | Validated project inquiry and lead submission form |

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- A **Supabase** project (for dynamic content and contact form storage)

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env` and add your Supabase credentials:

```bash
cp .env.example .env
```

```env
VITE_SUPABASE_URL="https://your-project-ref.supabase.co"
VITE_SUPABASE_ANON_KEY="your-supabase-anon-key"
```

### 3. Set Up the Database

Run the SQL script in [`supabase/schema.sql`](./supabase/schema.sql) inside your Supabase SQL Editor to provision the tables, `updated_at` triggers, indexes, and Row Level Security (RLS) policies:

- **Public read-only tables**: `services`, `projects`, `job_openings`, `blog_posts`, `site_settings`, `media_library`
- **Public write-only table**: `contact_submissions` (anonymous `INSERT` enabled)
- **Additional queried table**: `team_members` (queried by `src/services/teamService.js` ordered by `display_order`)

### 4. Run Locally

```bash
npm run dev
```

---

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Vite development server with Hot Module Replacement (HMR) |
| `npm run build` | Build the optimized production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the repository |

---

## Deployment

1. Build the production bundle with `npm run build`.
2. Deploy the generated `dist/` directory to any static hosting or edge platform (e.g., Vercel, Netlify, Cloudflare Pages).
3. Configure `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in your hosting provider's environment settings.
4. Ensure SPA fallback routing is enabled so client-side routes (`/about`, `/services`, `/contact`, etc.) resolve to `index.html`.
