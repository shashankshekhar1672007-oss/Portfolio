<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="frontend/public/SynMorphicLogo.png" />
  <source media="(prefers-color-scheme: light)" srcset="frontend/public/SynMorphicLogo2.png" />
  <img alt="SynMorphic Logo" src="frontend/public/SynMorphicLogo2.png" width="84" />
</picture>

# SynMorphic

**Personal Developer Portfolio of Shashank Shekhar Singh**

A glassmorphic React portfolio featuring interactive project case studies, a live GitHub repository tracker, real-time competitive programming ratings, and a decoupled Express + MongoDB + ImageKit backend API.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-omega-sepia-38.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/Source_Code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shashankshekhar1672007-oss/Portfolio)
[![Last Commit](https://img.shields.io/github/last-commit/shashankshekhar1672007-oss/Portfolio?style=for-the-badge&color=3b82f6)](https://github.com/shashankshekhar1672007-oss/Portfolio/commits/main)

![React](https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=0f1124)
![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?style=flat-square&logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-7.17-CA4245?style=flat-square&logo=reactrouter&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-12.40-0055FF?style=flat-square&logo=framer&logoColor=white)
![Express](https://img.shields.io/badge/Express-5.2-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9.7-47A248?style=flat-square&logo=mongodb&logoColor=white)
![ImageKit](https://img.shields.io/badge/ImageKit-CDN-0070F3?style=flat-square)

[**Explore Live Site**](https://portfolio-omega-sepia-38.vercel.app/) · [**Browse Projects**](https://portfolio-omega-sepia-38.vercel.app/projects) · [**About Me**](https://portfolio-omega-sepia-38.vercel.app/about) · [**Contact**](https://portfolio-omega-sepia-38.vercel.app/contact) · [**Report Issue**](https://github.com/shashankshekhar1672007-oss/Portfolio/issues)

</div>

---

## Quick Links

| Resource | URL |
| --- | --- |
| **Live Production App (Vercel)** | [portfolio-omega-sepia-38.vercel.app](https://portfolio-omega-sepia-38.vercel.app/) |
| **GitHub Repository** | [github.com/shashankshekhar1672007-oss/Portfolio](https://github.com/shashankshekhar1672007-oss/Portfolio) |
| **Issues & Feedback** | [GitHub Issues](https://github.com/shashankshekhar1672007-oss/Portfolio/issues) |

---

## Features

- **SynMorphic Glassmorphism Design System**
  - Custom CSS variables and utility classes (`panel`, `btn-primary`, `btn-secondary`, `pill-filter-btn`, `chip-badge`, `icon-circle-btn`) built with frosted `backdrop-filter: blur` surfaces and layered depth.
  - Spring-based motion tokens (`cubic-bezier(0.16, 1, 0.3, 1)`), *Funnel Display* typography, fixed full-viewport background with bottom gradient fade, and accessible keyboard focus rings.
  - Fully responsive navigation bar with mobile drawer and smooth layout scaling across mobile, tablet, and desktop.

- **Animated Home & Hero (`/`)**
  - Custom typewriter hook (`useTypingEffect`) cycling through *Always building.*, *Always learning.*, and *Always coding.*
  - Scroll cue indicator that hides on scroll, plus a smooth-scroll CTA leading to the 3 most recent projects.

- **Projects Directory & Deep-Dive Case Studies (`/projects`, `/projects/:id`)**
  - Sortable project showcase (**Newest** / **Oldest**).
  - Flexible case study routing supporting numeric IDs, URL slugs, and alternate legacy slugs (e.g., `ecommercehomepageclone`, `theme-park-system`).
  - Interactive multi-screenshot preview switcher with branded SVG previews, tech stack chips, project metadata (duration, role, status), key features, challenges overcome, learnings, and direct GitHub / Live Demo actions.

- **Live GitHub Auto-Sync Repository Tracker**
  - Automatically fetches public repositories for `@shashankshekhar1672007-oss` via the GitHub REST API.
  - Caches responses in `sessionStorage` for 10 minutes to stay friendly to API rate limits.
  - Filters out forks, disabled repositories, and explicitly excluded names; sorts by latest `pushed_at`.
  - Includes interactive language filter pills, live repository and star totals, shimmer loading skeletons, graceful error fallback, and direct links to repos and live deployments.

- **About, Live CP Ratings & Education (`/about`)**
  - Competitive programming spotlight fetching live ratings from **Codeforces** and **LeetCode** APIs (with built-in fallback defaults), alongside **CodeChef** profile stats.
  - Academic timeline (**NIT Patna — B.Tech CSE '29**, KV Gomti Nagar Class XII & X), honors & recognitions (*IOQM Qualifier 2024*, *CBSE Meritorious Certificate*), technical toolkit chips, selected works, and one-click resume download (`Shashank_Resume.pdf`).

- **Contact Portal (`/contact`)**
  - Direct email card with one-click **Copy Email** button and visual confirmation state.
  - Clean `mailto:` message composer capturing first name, last name, email address, optional subject, and message.
  - Quick links to LinkedIn, GitHub, and LeetCode.

- **Decoupled Full-Stack Backend (`backend/`)**
  - Standalone **Node.js + Express 5** REST API backed by **MongoDB (Mongoose)** and **ImageKit** cloud media uploads via **Multer** memory storage for future dynamic project management.

- **Navigation, Motion & SEO**
  - Route transitions powered by Framer Motion `AnimatePresence`, automatic `ScrollToTop`, custom animated `404` fallback page, Open Graph / Twitter meta tags, `robots.txt`, and `sitemap.xml`.

---

## Featured Projects

| Project | Date | Stack | Links |
| --- | --- | --- | --- |
| **Graph Visualizer C++** | Nov 2026 | `C++20`, `Graphviz`, `CLI Tools` | [Source](https://github.com/shashankshekhar1672007-oss/graph_viz_cpp) · [Case Study](https://portfolio-omega-sepia-38.vercel.app/projects/graph-visualizer-cpp) |
| **CubicNotes** | Jul 2026 | `React.js`, `Vite`, `CSS3` | [Live](https://cubicnotes.vercel.app) · [Source](https://github.com/shashankshekhar1672007-oss/cubicnotes) · [Case Study](https://portfolio-omega-sepia-38.vercel.app/projects/cubicnotes) |
| **MediLink** | May 2026 | `React.js`, `Vite`, `CSS Modules` | [Live](https://shashankshekhar1672007-oss.github.io/MediLink/) · [Source](https://github.com/shashankshekhar1672007-oss/MediLink) · [Case Study](https://portfolio-omega-sepia-38.vercel.app/projects/medilink) |
| **Ecommerce Homepage Clone** | Jan 2026 | `HTML5`, `CSS3`, `JavaScript ES6` | [Live](https://shashankshekhar1672007-oss.github.io/EcommerceHomepageClone/) · [Source](https://github.com/shashankshekhar1672007-oss/EcommerceHomepageClone) · [Case Study](https://portfolio-omega-sepia-38.vercel.app/projects/ecommerce-homepage-clone) |
| **Tic Tac Toe** | Jan 2026 | `JavaScript ES6`, `DOM`, `HTML5`, `CSS3` | [Live](https://shashankshekhar1672007-oss.github.io/TicTacToe/) · [Source](https://github.com/shashankshekhar1672007-oss/TicTacToe) · [Case Study](https://portfolio-omega-sepia-38.vercel.app/projects/tic-tac-toe) |
| **Rock Paper Scissors** | Jan 2026 | `JavaScript ES6`, `DOM`, `HTML5`, `CSS3` | [Live](https://shashankshekhar1672007-oss.github.io/RockPaperScissors/) · [Source](https://github.com/shashankshekhar1672007-oss/RockPaperScissors) · [Case Study](https://portfolio-omega-sepia-38.vercel.app/projects/rock-paper-scissors) |

---

## Application Routes

| Route | View | Purpose |
| --- | --- | --- |
| `/` | Home | Hero section with typewriter animation and 3 latest projects |
| `/projects` | Projects | Full sortable project grid and live GitHub repository tracker |
| `/projects/:id` | Project Detail | Case study view resolved by numeric ID, slug, or alternate slug |
| `/about` | About | Bio, live CP ratings, education, honors, skills, and resume download |
| `/contact` | Contact | One-click copyable email, `mailto:` composer, and social profiles |
| `*` | Not Found | Custom animated 404 page with quick return home |

---

## Architecture

The production frontend deployed on Vercel runs standalone using curated local project data paired with live client-side API calls. The `backend/` directory provides a decoupled REST API ready for dynamic database-backed project management and CDN image uploads.

```mermaid
flowchart LR
  User["Visitor Browser"] --> Vercel["Vercel SPA (React 19 + Vite 8)"]
  Vercel --> LocalData["Local Case Study Data (projects.js)"]
  Vercel --> GH["GitHub REST API (sessionStorage cache)"]
  Vercel --> CF["Codeforces API"]
  Vercel --> LC["LeetCode Contest API"]

  subgraph OptionalBackend["Standalone Backend API (backend/)"]
    Express["Express 5 REST API"] --> Mongo["MongoDB (Mongoose)"]
    Express --> IK["ImageKit CDN (via Multer)"]
  end

  User -. "Optional API integration" .-> Express
```

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19.2, Vite 8.0, React Router DOM 7.17, Framer Motion 12.40, Vanilla CSS (custom design tokens), Font Awesome 6.5, Funnel Display (Google Fonts) |
| **Live Integrations** | GitHub REST API (10-min `sessionStorage` cache), Codeforces API, Alfa LeetCode API |
| **Backend** | Node.js, Express 5.2, MongoDB & Mongoose 9.7, Multer 2.2 (memory storage), ImageKit Node.js SDK 7.8, CORS 2.8, Dotenv 17.4 |
| **Deployment** | Vercel (SPA build & rewrite rules via `vercel.json`) |

---

## Project Structure

```text
Portfolio/
├── frontend/                           # React 19 + Vite 8 client application
│   ├── public/                         # Logos, portrait, background, resume PDF, SEO files
│   │   ├── _redirects                  # SPA fallback rule (Netlify-compatible)
│   │   ├── robots.txt                  # Crawler directives
│   │   ├── sitemap.xml                 # Site route map
│   │   └── Shashank_Resume.pdf         # Downloadable resume
│   ├── src/
│   │   ├── components/
│   │   │   ├── Footer/                 # Brand, navigation, social grid & back-to-top
│   │   │   ├── GitHubTracker/          # Live GitHub repo sync with language filters
│   │   │   ├── GlassSeparator/         # Frosted glass divider element
│   │   │   ├── Navbar/                 # Sticky desktop navbar & mobile dropdown
│   │   │   ├── ProjectCard/            # Glassmorphic project preview card
│   │   │   └── ScrollToTop/            # Route-change scroll reset
│   │   ├── data/
│   │   │   ├── logoBase64.js           # Embedded logo asset for SVG previews
│   │   │   └── projects.js             # Curated project data & SVG preview generator
│   │   ├── pages/
│   │   │   ├── About/                  # Bio, live CP ratings, education & skills
│   │   │   ├── Contact/                # Copy email, mailto: form & social cards
│   │   │   ├── Home/                   # Hero, useTypingEffect & recent projects
│   │   │   ├── NotFound/               # Animated 404 fallback page
│   │   │   ├── ProjectDetail/          # Case study detail view & gallery switcher
│   │   │   └── Projects/               # Sortable grid + GitHubTracker
│   │   ├── styles/globals.css          # SynMorphic design tokens & utility classes
│   │   ├── App.jsx                     # Route table & AnimatePresence transitions
│   │   └── main.jsx                    # Application entry point
│   ├── .npmrc                          # Sets legacy-peer-deps=true
│   ├── index.html                      # Metadata, Open Graph, Twitter cards & fonts
│   ├── package.json
│   ├── vercel.json                     # Standalone frontend Vercel config
│   └── vite.config.js
│
├── backend/                            # Standalone Node.js + Express 5 API
│   ├── src/
│   │   ├── controllers/                # Project creation & retrieval handlers
│   │   ├── db/                         # MongoDB connection setup
│   │   ├── models/                     # Mongoose Project schema
│   │   ├── routes/                     # /api/projects route definitions
│   │   ├── services/                   # ImageKit upload service
│   │   └── app.js                      # Express middleware & route mounting
│   ├── .env.example                    # Environment variable template
│   ├── package.json
│   └── server.js                       # API entry point
│
├── .gitignore
├── .npmrc                              # Sets legacy-peer-deps=true
├── vercel.json                         # Root Vercel build & SPA rewrite config
└── README.md
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [Git](https://git-scm.com/)
- [MongoDB](https://www.mongodb.com/) *(optional — only needed if running `backend/`)*
- [ImageKit](https://imagekit.io/) private key *(optional — only needed for `POST /api/projects`)*

### 1. Clone the Repository

```bash
git clone https://github.com/shashankshekhar1672007-oss/Portfolio.git
cd Portfolio
```

### 2. Run the Frontend

```bash
cd frontend
npm install --legacy-peer-deps
npm run dev
```

Open **`http://localhost:5173/`** in your browser. *(Both root and `frontend/.npmrc` enable `legacy-peer-deps=true` for seamless installs.)*

| Script | Description |
| --- | --- |
| `npm run dev` | Start Vite development server with HMR |
| `npm run build` | Build production bundle into `frontend/dist/` |
| `npm run preview` | Preview the production build locally |

### 3. Run the Backend *(Optional)*

```bash
cd backend
npm install
cp .env.example .env
```

Update `backend/.env` with your credentials:

```env
PORT=4000
MONGO_URI=mongodb://127.0.0.1:27017/portfolio
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key_here
```

Start the server:

```bash
node server.js
```

The API connects to MongoDB and listens on **`http://localhost:4000/`**.

---

## API Reference

Base URL (local): `http://localhost:4000`

| Method | Endpoint | Description | Request Body | Responses |
| --- | --- | --- | --- | --- |
| `GET` | `/api/projects` | Fetch all projects sorted newest first (`createdAt: -1`) | *None* | `200` JSON array · `500` server error |
| `POST` | `/api/projects` | Upload preview image to ImageKit and save project in MongoDB | `multipart/form-data`: `title` *(req)*, `description` *(req)*, `image` file *(req)*, `liveLink`, `githubLink`, `tags` (comma-separated string or array) | `201` created object · `400` validation error · `500` server error |

---

## Deployment

The frontend SPA is deployed continuously on **Vercel**:

- **Live URL:** [https://portfolio-omega-sepia-38.vercel.app/](https://portfolio-omega-sepia-38.vercel.app/)
- **Install Command:** `cd frontend && npm install --legacy-peer-deps`
- **Build Command:** `cd frontend && npm install --legacy-peer-deps && npm run build`
- **Output Directory:** `frontend/dist`
- **SPA Routing:** Configured in [`vercel.json`](vercel.json) (`/(.*) -> /index.html`) so deep links like `/projects/cubicnotes`, `/about`, and `/contact` resolve cleanly on refresh.

---

## Author

**Shashank Shekhar Singh**  
B.Tech in Computer Science & Engineering (2025–2029) · National Institute of Technology Patna

[![Portfolio](https://img.shields.io/badge/Portfolio-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://portfolio-omega-sepia-38.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-shashankshekhar1672007--oss-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shashankshekhar1672007-oss)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-shashank--shekhar--singh--nitp-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shashank-shekhar-singh-nitp/)
[![LeetCode](https://img.shields.io/badge/LeetCode-shashank__16707-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/u/shashank_16707/)
[![Codeforces](https://img.shields.io/badge/Codeforces-baby__singh__07-1F8ACB?style=flat-square&logo=codeforces&logoColor=white)](https://codeforces.com/profile/baby_singh_07)
[![CodeChef](https://img.shields.io/badge/CodeChef-baby__singh__07-5B4638?style=flat-square&logo=codechef&logoColor=white)](https://www.codechef.com/users/baby_singh_07)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:shashank.shekhar.1672007@gmail.com)

---

<div align="center">
  <sub>Built with React 19, Vite 8 & Framer Motion · Deployed on Vercel</sub>
</div>
