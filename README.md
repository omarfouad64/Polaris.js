# Polaris.js

![Polaris.js banner with a compass and the text Academic projects, portfolios, and internships](docs/screenshots/project-banner.png)

![Status: academic prototype](https://img.shields.io/badge/status-academic%20prototype-4338ca)
![React 19](https://img.shields.io/badge/React-19-087ea4)
![TypeScript 6](https://img.shields.io/badge/TypeScript-6-3178c6)
![Vite 8](https://img.shields.io/badge/Vite-8-646cff)

## Overview

Polaris.js is a React portal for academic projects, student portfolios, and internships. Students can showcase course and bachelor projects, find collaborators, and explore internships. Instructors, employers, and administrators have their own views for feedback, recruiting, and verification.

The academic prototype runs in the browser with sample data. [Run it locally](#getting-started) · [Demo accounts and data](docs/demo-data.md) · [Contributor guides](docs/workspace/README.md)

## Key features

| Role | Available workflows |
| --- | --- |
| Student | Build a portfolio, publish course and bachelor project records, attach repository links and demos, manage tasks and invitations, and browse internships. |
| Course instructor | Maintain an instructor profile, request course links, discover projects, and provide feedback on projects and tasks. |
| Employer | Maintain a company profile and internship listings, review applicants, and discover student portfolios. |
| Administrator | Maintain user and course directories, review employer verification requests, and handle flagged projects and appeals. |

The shared Search view brings instructors, projects, and portfolios together. Select a course filter to narrow the results, or open a project card to inspect its details.

## Screenshots and demonstration

1. Choose **Sign In** and use the Alice Smith student fixture. [Demo email and password](docs/demo-data.md#demo-accounts)
2. Open **Search**, enter `Microservices Gateway`, and select the matching project card. Its details page shows the project summary and associated information.
3. Return to Search and clear the query to see suggested results. Reload the page to check that the session persists in the same browser.

![Polaris.js student Search page with filters, instructor results, and academic project cards](docs/screenshots/student-search.png)

<details>
<summary>Student dashboard, project details, employer dashboard, and administrator dashboard</summary>

| Student dashboard | Project details |
| --- | --- |
| ![Student dashboard showing project totals, task counts, and languages used](docs/screenshots/student-dashboard.png) | ![Microservices Gateway project details with its summary and project metadata](docs/screenshots/project-details.png) |

| Employer dashboard | Administrator dashboard |
| --- | --- |
| ![Employer portal with internship and student participation statistics](docs/screenshots/employer-dashboard.png) | ![Administrator dashboard with platform statistics and management tabs](docs/screenshots/administrator-dashboard.png) |

</details>

## Technology stack

| Area | Tools |
| --- | --- |
| Frontend | React 19, TypeScript 6, React Router 7 |
| State | React Context, Redux Toolkit, browser `localStorage` |
| Interface | Tailwind CSS 4, Leaflet, OpenStreetMap |
| Development | Vite 8, npm, ESLint 10 |

## System architecture

Vite serves a React single-page application. React Router opens the layout for the active role, and React Context holds the session. Feature hooks read seed data and dispatch updates to the Redux database, which persists changes in `localStorage`. Authorization and visibility rules are simulated in the client. [Bootstrap](src/main.tsx) · [Router](src/routes.tsx) · [Demo store](src/store/) · [Architecture guide](docs/architecture.md) · [Requirements mapped to code](docs/reference-guide.md)

## Getting started

### Prerequisites

Install Git, npm, and Node.js 24 LTS or a newer supported release. Use a modern browser.

### Installation

```sh
git clone https://github.com/omarfouad64/Polaris.js.git
cd Polaris.js
npm ci
```

### Environment configuration

The core demo runs with default settings and browser-local data. It needs no `.env` file, backend, or API keys. The employer map uses OpenStreetMap and Nominatim when an internet connection is available. Use a separate browser profile for a fresh demo database. [Setup guide](docs/workspace/SETUP_GUIDE.md)

### Running the application

```sh
npm run dev
```

From the repository root, run the command and open the URL printed by Vite, usually `http://localhost:5173`. If the default port is unavailable, use `npm run dev -- --host 127.0.0.1 --port 43173 --strictPort` and open `http://127.0.0.1:43173/`.

### Demo data

The app seeds 15 demo logins and fixtures for projects, portfolios, courses, internships, and moderation. Redux saves changes in the current browser under `localStorage.polaris_db`. The [demo data guide](docs/demo-data.md) lists every account, explains which screens to try, and shows how to restore the seed. [Seed file](src/store/initialData.ts)

## Testing and quality assurance

| Command | Purpose | Current baseline |
| --- | --- | --- |
| `npm ci` | Install the lockfile dependencies | Pass |
| `npm run dev` | Serve the local demo | Student sign-up and search, project details, employer sign-in, and admin verification checked on port 43173 |
| `npm run build` | Type-check and create the production bundle | Fails on existing TypeScript errors in models, hooks, and store code |
| `npm run lint` | Run ESLint | Fails on existing lint errors, including hook and type rules |

Use the [verification checklist](docs/workspace/SETUP_GUIDE.md#verify-the-demo) for browser checks. The package has no configured automated test script. For feature work, the repository instructions lead to the original planning, review, and testing process. [Agent entry point](AGENTS.md) · [Feature workflow](docs/workspace/.agent/workflow.md)

### Branches and commits

- Name new work branches `<type>/<short-kebab-case-topic>` and ordinary commits `<type>(<scope>): <imperative summary>`.
- Use `Merge <source> into <target>` for merge commit subjects and append `(#<number>)` for a pull request. For example, `Merge docs/refresh-project-guides into main (#12)`. Confirm the subject in GitHub and keep the summary in the body.
- Name the first commit in a new repository `Initial commit`. Existing academic branch names and published commit subjects retain their original form. [Repository instructions](docs/workspace/.agents.md#branch-and-commit-names)

## Repository structure

```text
.
├── README.md
├── AGENTS.md            Entry point for repository instructions
├── docs/
│   ├── workspace/      Original workspace materials and current setup guide
│   │   ├── .agent/      Active workflow, requirements, design, and project notes
│   │   ├── reference/   Course data contracts and relationships
│   │   └── archive/     Historical plans, audits, and workspace snapshots
│   ├── reference-cache/ Searchable course brief
│   └── screenshots/    Current application captures
├── ref/                 Original academic reference files
├── public/              Static application assets
└── src/
    ├── main.tsx         React entry point and providers
    ├── routes.tsx       Authentication and role routes
    ├── components/      Shared interface components
    ├── hooks/           Shared feature logic
    ├── pages/           Authentication and portal views
    └── store/           Redux database, sample data, and persistence
```

Start with the [workspace index](docs/workspace/README.md) for the active guides and the original course workspace archive.

## Original academic project

Polaris.js began as a group project for GUC’s CSEN 603 Software Engineering course. This repository continues the project independently and preserves the original development history and contributor attribution. [University repository](https://github.com/Software-Engineering-Spring-2026/Polaris.js) · [Project history](docs/project-history.md)

## My contributions

[omarfouad64 (Fo2sh)](https://github.com/omarfouad64) contributed the student portfolio, instructor profiles and discovery, project collaboration and invitations, and feedback and moderation workflows during the course. See the [contribution notes](docs/project-history.md#academic-contributions-by-fo2sh) for the original commits.

## Post-course improvements

- Archived the two original merged pull requests and preserved their head commits and GitHub records.
- Added verified local setup instructions, current role screenshots, architecture notes, and a searchable cache for the course brief. [GitHub records archive](https://github.com/omarfouad64/Polaris.js/tree/archive/github-metadata) · [Documentation workflow](docs/documentation-workflow.md)
- Consolidated the course workspace under `docs/workspace/` and retained the original feature workflow as the entry point for application changes. [Workspace index](docs/workspace/README.md)

## License and source attribution

This continuation carries the original course repository's source attribution. No root license is present in the imported application tree. The academic brief and workbooks are course reference material. [Reference files](ref/) · [PDF cache](docs/reference-cache/README.md)

## Credits

- [UPN2XT](https://github.com/UPN2XT)
- [el-kebeer](https://github.com/el-kebeer)
- [omarfouad64 (Fo2sh)](https://github.com/omarfouad64)
- [baselSamer](https://github.com/baselSamer)
- [adhamoriby767-ui](https://github.com/adhamoriby767-ui)
