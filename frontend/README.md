# SynMorphic Portfolio — Frontend

The React + Vite client application for **Shashank Shekhar Singh's** developer portfolio.

[![Live on Vercel](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-omega-sepia-38.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/Source_Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shashankshekhar1672007-oss/Portfolio)

- **Live Production URL:** [https://portfolio-omega-sepia-38.vercel.app/](https://portfolio-omega-sepia-38.vercel.app/)
- **Full Documentation:** See the root [`README.md`](../README.md)

---

## Tech Stack

- **Framework:** React 19.2
- **Build Tool:** Vite 8.0
- **Routing:** React Router DOM 7.17
- **Motion & Transitions:** Framer Motion 12.40
- **Styling:** Vanilla CSS design tokens, frosted glassmorphism (`backdrop-filter: blur`), Funnel Display typography
- **Icons:** Font Awesome 6.5
- **Live Data:** GitHub REST API (10-min `sessionStorage` cache), Codeforces API, Alfa LeetCode API

---

## Routes

| Route | Page |
| --- | --- |
| `/` | Home (hero + typewriter effect + 3 latest projects) |
| `/projects` | Sortable projects grid + live GitHub repository tracker |
| `/projects/:id` | Case study page (ID, slug, or alternate slug) |
| `/about` | Bio, live CP ratings, education, honors, skills & resume download |
| `/contact` | Copyable direct email, `mailto:` composer & social links |
| `*` | Animated 404 page |

---

## Local Development

```bash
# Install dependencies (legacy-peer-deps=true is also set in .npmrc)
npm install --legacy-peer-deps

# Start dev server at http://localhost:5173/
npm run dev

# Build for production into dist/
npm run build

# Preview the production build locally
npm run preview
```

---

## Deployment (Vercel)

- **Root deployment config:** [`../vercel.json`](../vercel.json) (builds `frontend/`, outputs `frontend/dist`)
- **Standalone config:** [`vercel.json`](vercel.json) (sets `npm install --legacy-peer-deps` and SPA rewrite `/(.*) -> /index.html`)
- **Netlify fallback:** [`public/_redirects`](public/_redirects)
