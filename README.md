# ContribQuest

Open Source Contribution Discovery and Learning Platform using React and TypeScript.

The platform will help students and first-time contributors discover suitable GitHub issues based on their tech stack and skill level, understand unfamiliar repositories quickly, and follow an interactive step-by-step workflow from forking a repo to submitting their first Pull Request.

## High-Level System Architecture

```
Browser (React + TypeScript SPA)
├── Issue Discovery Dashboard
├── Repository Explorer
└── Guided PR Workflow & Milestone Engine
        │
        ▼
GitHub REST API v3 (/search/issues, /repos, contents)  ← optional user PAT
        │
        ▼
Data Source Router: live API ↔ curated local JSON dataset
Data is cached via TanStack Query (in-memory) + localStorage (saved issues, workflow progress, optional PAT)
```

## High-Level System Design

ContribQuest uses a client-first, modular React + TypeScript architecture so contributors can clone and run the app locally in seconds without needing backend servers or secret API keys.

### Presentation & Feature Modules

- **Issue Discovery Dashboard**: Filter good first issue and help wanted tickets by language, skill level, and repository activity.
- **Repository Explorer**: Fetches and safely renders README.md, CONTRIBUTING.md, tech stack tags, and setup commands in one view.
- **Guided PR Workflow & Milestone Engine**: Interactive step-by-step tracker (Fork → Clone → Branch → Commit → Push → PR) with beginner badges.

### State, Caching & Persistence Layer

- TanStack Query caches repository/issue responses to minimize API calls and keep navigation fast.
- localStorage persists saved issues, workflow checklist progress, and an optional user-provided GitHub PAT.

### Data Source Router (Rate-Limit & Offline Guard)

- Queries GitHub REST API v3 (/search/issues, /repos) in live mode (supporting an optional user PAT for higher rate limits).
- Automatically falls back to a curated local JSON dataset when offline or rate-limited so local development and demos always work smoothly.

## Tech Stack

- **Core Frontend**: React 18, TypeScript (strict mode), Vite
- **UI & Styling**: Tailwind CSS, Lucide React
- **Routing & State Management**: React Router, TanStack Query, React Context (localStorage persistence)
- **Data & Safe Markdown Rendering**: GitHub REST API v3, react-markdown, remark-gfm, rehype-sanitize
- **Testing & Code Quality**: Vitest, React Testing Library, ESLint, Prettier
- **CI/CD & Deployment**: GitHub Actions (typecheck, lint, test, build) + Vercel / GitHub Pages
