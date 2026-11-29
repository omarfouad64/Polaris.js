# Setup and development

Run the commands in this guide from the Polaris.js repository root. Install Git, npm, and Node.js 24 LTS or a newer supported version. The documentation checks ran on Node.js 26.12.1 and npm 12.2.3 on Windows.

## Install and run

```sh
npm ci
npm run dev
```

Open the URL printed by Vite. No environment file, backend, or external account is required for the core demo. The employer map loads external tiles and uses a public reverse-geocoding service. Use a separate browser profile for demo data if you need a clean run.

If Windows refuses the default port, start Vite with the verified alternate port.

```sh
npm run dev -- --host 127.0.0.1 --port 43173 --strictPort
```

Open `http://127.0.0.1:43173/`. Browser storage belongs to the current origin. Accessing the app on a different port starts with separate local data.

## Verify the demo

To try any role without creating an account, choose **Sign In** and use the [seeded demo logins](../demo-data.md#demo-accounts). The checklist below exercises registration and search in a fresh browser session.

| Action | Expected result |
| --- | --- |
| Open the app with a fresh browser session. | The app redirects to its login page. |
| Choose **Sign Up**, select **Student**, and submit an address outside `@guc.edu.eg`. | The form shows the university email validation message. |
| Replace it with a synthetic `@guc.edu.eg` address and submit. | The app opens the Student dashboard. |
| Open **Search** and choose a fixture project from the suggested results. | The project opens in the Student portal. |
| Enter a query with no match. | The Projects section shows its empty state. |
| Reload the Search page. | The current Student session stays active in the same browser. |

The demo accepts a throwaway password. Use fictional accounts and files. The [demo data guide](../demo-data.md#storage-and-reset) explains how to restore the database or clear all site data.

## Check code quality

```sh
npm run build
npm run lint
```

The imported application currently fails TypeScript compilation on existing model and store errors, including mismatches around favorites, messages, and notifications. ESLint reports 95 errors and 6 warnings in the checked baseline. These are existing application issues. This documentation update records both results. See [testing guidance](.agent/testing.md) for feature verification.

After the production build succeeds, use `npm run preview` to serve the resulting `dist/` locally. The package currently has no automated test script.

## Where to look next

- [Architecture and routes](../architecture.md) for portal paths, state layers, and persistence.
- [Reference guide](../reference-guide.md) for the requirements and their implementation.
- [Repository instructions](.agents.md) for branch names, commit messages, and documentation.
- [Course assignment](archive/.agent/OMAR_FO2SH_ASSIGNMENT.md) for the historical Fo2sh work plan.
