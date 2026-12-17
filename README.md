# GitHub Actions: Workflow Events & Filters

A practice project for learning how GitHub Actions workflows are triggered, using a small React + Vite app as the code being tested and built.

## Triggers

Defined in [`.github/workflows/demo1.yml`](.github/workflows/demo1.yml):

| Event | Filter | When it runs |
|---|---|---|
| `push` | `branches: main`, `paths-ignore: .github/workflows/*` | A push to `main`, unless it only changes workflow files |
| `pull_request` | `types: opened` | A pull request is opened |
| `workflow_dispatch` | none | Started manually from the Actions tab |

## Pipeline

A single `deploy` job on `ubuntu-latest`:

1. Print the event payload
2. Check out the code
3. Install dependencies (`npm ci`)
4. Run tests (`npm run test`)
5. Build (`npm run build`)
6. Deploy (placeholder: only prints a message)

## Run locally

```bash
npm ci
npm run dev     # development server
npm run test    # tests (Vitest)
npm run build   # production build
```

## What I learned

- Triggering a workflow with multiple events
- Narrowing triggers with activity types, branch filters and path filters
- Running a workflow manually with `workflow_dispatch`
