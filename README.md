# Scribe Management — UI

An Angular frontend built during a CSR hackathon. It includes login and registration, administrative and user dashboards, scheduling flows, and an experimental assistant page.

## Stack

Angular, TypeScript, Angular Material, RxJS and Chart.js.

## Run locally

1. Install a Node.js version compatible with the Angular version in `package.json` (this is a historical project).
2. Run `npm ci` and then `npm start`.
3. Open the local Angular development server (normally http://localhost:4200).
4. Inspect `src/environments/environment.ts` and `environment.prod.ts`. Configure the API to point at a local, authorized backend. Do not use historical hosted endpoints or credentials.
5. Run `npm run build` to check the production build and `npm test` for the existing test runner.

## Design and scope

```mermaid
flowchart LR
  U[Angular UI] -->|HTTP| A[Spring Boot REST API]
  A --> D[(Development database)]
```

The backend is maintained separately and is not assumed to be publicly available. The frontend is a hackathon prototype, not a production service: route guards are currently disabled on some routes, and the experimental assistant must not be given an API secret in a browser environment. Implement server-side authorization and a server-side model proxy before any public deployment.

## Attribution

This repository is a fork of [Kanivan-S/Scribe-management-ui](https://github.com/Kanivan-S/Scribe-management-ui), with additional UI integration and scheduling work. Retain original project attribution and review the applicable permissions before publishing any related backend.
