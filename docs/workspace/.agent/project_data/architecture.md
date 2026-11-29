# Polaris frontend architecture for feature work

Read the [current architecture guide](../../../architecture.md) for the routing tree, state boundaries, and external services. The [router](../../../../src/routes.tsx) and [application entry point](../../../../src/main.tsx) define the active layout hierarchy.

- Keep route-level views in the appropriate role folder under [src/pages/portal](../../../../src/pages/portal/). Shared project details, favorites, communication, and notifications live in [the shared portal folder](../../../../src/pages/portal/shared/).
- Use shared [components](../../../../src/components/) and [feature hooks](../../../../src/hooks/) where the required behavior already exists. The portal layouts render child routes through React Router outlets.
- Use [session context](../../../../src/globalContext.tsx) for the active user and role. Trace shared demo entities through [the Redux store](../../../../src/store/) and browser persistence. Check the owning hook for any independent feature state.
- Use [the active Tailwind tokens](../../../../src/index.css) and [styling guide](../styling.md) when updating UI. Treat the [page blueprint](../pages.md) as course design context.

Use the [reference guide](../../../reference-guide.md) to map course requirements to the source and the [setup guide](../../SETUP_GUIDE.md) for build and browser checks.
