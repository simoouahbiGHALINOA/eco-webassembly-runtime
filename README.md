# ECO-SYS Webassembly Runtime

> A local starter for Webassembly Runtime in language and build tooling.

## What this repository is for

This repository is the ECO-SYS starting point for **Webassembly Runtime**. Its focus is describing language, framework, or build-tool checks. Use it to explore the problem area, add domain rules, and validate changes locally.

## What it can do today

The current demo validates a unique list of runtimes and models lint/build/test checks. It does not compile or execute the named language or framework.

## What you will find

- `src/core.js` — tested domain helpers for the language tooling demo.
- `server.mjs` — a small Node.js HTTP server with a browser UI and JSON endpoints.
- `public/` — the local interface and its styles.
- `test/core.test.js` — unit and HTTP tests.
- `docs/` — architecture and development notes.
- `.github/workflows/ci.yml` — install, lint, build, and test checks.

## What solution you get

A tested contract for describing a build matrix before adding real compiler and toolchain adapters.

The local app exposes `GET /api/health` for readiness and `GET /api/demo` for the deterministic example. The browser button runs that same example.

## Run it

Requirements: Node.js 22+ and npm 10+.

```sh
npm ci
npm run dev
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173).

Run the checks before changing or sharing the starter:

```sh
npm run lint
npm run build
npm test
```

## Next steps

Connect the target toolchain, pin supported versions, and run its actual compiler, linter, and tests in CI.

## Scope

This is a functional starter, not a production-ready platform. It uses no external services, credentials, database, or hardware. Add integrations only with explicit configuration, tests, and operational documentation.
