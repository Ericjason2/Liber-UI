# Contributing to Liber UI

Thank you for considering contributing to **Liber UI**!

## Workflow

1. **Fork** the repository and clone your fork locally.
2. Create a branch from `develop`:
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feat/my-contribution
   ```
3. Make your changes and run the full verification suite before opening a Pull Request.
4. Open a **Pull Request** targeting `develop` (unless a maintainer asks you to target `main` for a hotfix).

> All Pull Requests require CI (`Validate, Test & Build`) to pass and maintainer approval before merging.

## Local Setup

- **Node.js** `>= 20` (CI runs on Node 22)
- **npm** `>= 10`

```bash
npm ci
npm run dev
```

## Required Checks Before Opening a PR

Run these commands from the repository root (`liber/`):

```bash
npm run validate    # Validates content/ schemas and SVG security
npm run generate    # Rebuilds generated SVG, React logo, and /public/r registry outputs
npm run typecheck   # Runs TypeScript checks across all workspaces
npm run lint        # Runs ESLint
npm test            # Runs Vitest unit & bundle tests
npm run build       # Verifies the production Next.js build
```

## Guidelines for Assets & Code

- **Source of truth**: Edit source assets in `content/` and application code in `apps/web/src/` or `packages/*/src/`. Run `npm run generate` if you modify `content/` or generator scripts.
- **SVG safety**: SVGs must not contain `<script>`, `<foreignObject>`, inline event handlers (`on*=`), or external `http(s)://` references (`npm run validate` enforces this).
- **Licensing**:
  - Code contributions are licensed under the [MIT License](./LICENSE).
  - Fonts and third-party assets must use an open-source license compatible with distribution (e.g. SIL OFL 1.1, Apache 2.0, Public Domain).
  - Logos are included strictly for nominative reference; see [TAKEDOWN.md](./TAKEDOWN.md).
- **Scope**: Keep PRs focused on a single feature, fix, or asset batch so they are easy to review.
