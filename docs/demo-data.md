# Demo data and accounts

Start Polaris.js from the repository root with `npm run dev` after installing dependencies. Open the URL printed by Vite and choose **Sign In**. The email and password pairs below are fixtures for the local demo. Use **Logout** and sign in with another account to try another role in the same browser. [Local setup](workspace/SETUP_GUIDE.md#install-and-run)

## Demo accounts

| Role | Email | Demo password | Where it opens |
| --- | --- | --- | --- |
| Student | `alice.smith@student.guc.edu.eg` | `student123` | Student dashboard with Alice Smith’s project fixtures. |
| Student | `charlie@student.guc.edu.eg` | `password` | Student dashboard for Charlie Brown. |
| Student | `david.m@student.guc.edu.eg` | `password` | Student dashboard for David Miller. |
| Student | `student@guc.edu.eg` | `password` | Student dashboard with the generic login. |
| Course instructor | `bob@guc.edu.eg` | `instructor123` | Instructor portal for Bob Jones. |
| Course instructor | `sarah@guc.edu.eg` | `password` | Instructor portal for Sarah Connor. |
| Course instructor | `instructor@guc.edu.eg` | `password` | Instructor portal with the generic login. |
| Employer | `hr@techcorp.com` | `employer123` | Employer portal for approved company TechCorp. |
| Employer | `hr@globalsys.com` | `password` | Pending verification for Global Systems. |
| Employer | `hr@siemens-healthineers.com` | `pending123` | Employer portal for approved company Siemens Healthineers. |
| Employer | `recruiting@techflow.io` | `pending123` | Employer portal for approved company TechFlow Solutions. |
| Employer | `contact@globalcorp.com` | `pending123` | Pending verification for Global Corp. |
| Employer | `employer@company.com` | `password` | Employer portal with a generic login and no matching company profile. |
| Administrator | `admin@polaris.edu.eg` | `admin123` | Admin Control Panel. |
| Administrator | `admin@guc.edu.eg` | `password` | Admin Control Panel with the generic login. |

The pending screen uses the company’s `approvalStatus`. To see an employer portal with company data, use TechCorp. To see the verification queue, sign in as `admin@polaris.edu.eg` and open **Verification** in the Admin Control Panel. [Seed accounts and companies](../src/store/initialData.ts) · [Login form](../src/pages/auth/AuthPage/components/LoginForm.tsx)

## What the seed contains

| Area | Records in a fresh seed |
| --- | --- |
| Courses | 3 courses, 2 instructor profiles, 4 course links, and 3 link requests. |
| Portfolios | 3 student portfolios and 3 completed internship records. |
| Projects | 7 projects, 9 collaborator records, and 7 invitations. Project tasks and thesis drafts are nested within project records. |
| Feedback and moderation | 1 task feedback record, 2 project feedback records, 2 ratings, 1 flagged project, and 1 appeal. |
| Employers and internships | 5 companies, 4 internship listings, 5 applications, and sample employer statistics. |
| Activity | 2 favorites, 4 conversations, 18 messages, and 20 notifications. |
| Sign-in | 15 accounts across the four roles listed above. Some sign-ins have a matching portfolio or company profile. |

The seed project titles are **E-Commerce Platform**, **Machine Learning Classifier**, **Mobile Chat App**, **Polaris UI Engine**, **Distributed Task Queue**, **Neural Network Optimizer**, and **Microservices Gateway**. For a quick demo, sign in as Alice, open **Search**, and enter `Microservices Gateway`. Select the result to see its project overview and metadata.

## Storage and reset

- [initialData.ts](../src/store/initialData.ts) is the source of the demo fixtures. The [Redux store](../src/store/index.ts) starts from that seed and overlays saved records when available.
- The app saves Redux records in browser `localStorage` under `polaris_db`. The active session lives separately under `polaris_user`. Some features keep their own storage, including the active conversation and instructor feedback. Browser profiles and site origins have separate storage. [Architecture](architecture.md) · [Persistence](../src/store/persistence.ts)
- To restore the Redux database to its seed, open DevTools on the running app and run `window.resetPolarisDB()`. It discards changes to the Redux records and reloads the page. The saved session and separate feature storage remain. [Reset implementation](../src/main.tsx)
- To start fresh with no saved session or separate feature data, clear the Polaris site data for the current origin or open the app in a fresh browser profile. Use synthetic names, passwords, and files when adding your own demo records.
