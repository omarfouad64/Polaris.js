# System architecture

Polaris.js is a React single-page application. Vite serves the client and bundles it. User sessions and most demo data live in the browser.

| Layer | Entry point | Responsibility |
| --- | --- | --- |
| Bootstrap | [index.html](../index.html), [main.tsx](../src/main.tsx) | Mount React, register Redux and session providers, start React Router. |
| Routing | [routes.tsx](../src/routes.tsx), [ProtectedRoute](../src/components/ProtectedRoute.tsx), [PortalLayout](../src/pages/portal/PortalLayout.tsx) | Redirect signed-in sessions to their role landing page and render nested layouts with shared navigation. |
| Session | [globalContext.tsx](../src/globalContext.tsx) | Track the active user and role in browser storage under `polaris_user`. |
| Data | [initialData.ts](../src/store/initialData.ts), [databaseSlice.ts](../src/store/databaseSlice.ts), [store/index.ts](../src/store/index.ts) | Seed the demo database, apply feature mutations, and subscribe to state changes. |
| Persistence | [persistence.ts](../src/store/persistence.ts) | Read and write the Redux database under `polaris_db`. Some existing hooks, such as [instructor feedback](../src/hooks/useInstructorFeedback.ts), also keep local feature state. |
| UI | [pages](../src/pages/), [hooks](../src/hooks/), [components](../src/components/), [index.css](../src/index.css) | Render role workflows, expose feature logic, and apply shared Tailwind design tokens. |

The data flow is **page → feature hook → Redux action → database state → browser storage**. A reload uses stored values and defaults from the seed. Session context and client route checks support the demo. The Academic Project brief describes broader security and storage requirements. [Reference guide](reference-guide.md)

## Main routes

| Role or entry | Path | Main views |
| --- | --- | --- |
| Authentication | `/auth/login`, `/auth/signup`, `/auth/forgot-password` | Sign-in, registration, and a simulated password reset. Employer onboarding has a pending-verification screen. |
| Student | `/portal/student` | Dashboard, projects, portfolio, search, internships, invitations, and communications. |
| Course instructor | `/portal/instructor` | Profile, courses, search, project oversight, invitations, and communications. |
| Employer | `/portal/employer` | Dashboard, company profile, internship listings, applicant review, search, and communications. |
| Administrator | `/portal/administrator` | Control center, user and course directories, employer verification, and moderation. |

Search and project details are shared by all four roles. Shared views still depend on their caller's route and role. The employer location picker uses Leaflet with OpenStreetMap tiles and Nominatim reverse geocoding. The core demo needs no Polaris backend or `.env` file. [Location picker](../src/pages/portal/employer/profile/components/OsmMapPicker.tsx) · [Company profile](../src/pages/portal/employer/profile/CompanyProfilePage.tsx)

When hosting the built app under its configured root, serve `index.html` for client-side route paths so direct visits to portal pages can load. See [setup and quality checks](workspace/SETUP_GUIDE.md) for current build status.
