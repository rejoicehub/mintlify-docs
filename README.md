# CallIntel docs

Public documentation site — published at https://docs.callintel.io

## Run locally

```bash
pnpm install
cd apps/docs && pnpm dev
```

(or from repo root: `pnpm --filter @callintel/docs dev`)

This starts Mintlify on http://localhost:3333.

## Deploy

This site is deployed via the Mintlify GitHub app. Pushes to `main` automatically rebuild.
