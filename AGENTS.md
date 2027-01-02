# AGENTS.md

pdf-sign signs PDFs entirely in the browser. It is a static SvelteKit app deployed to GitHub Pages. PDFs and signatures must never leave the browser.

## Stack and layout

- Svelte 5 (runes), SvelteKit with `adapter-static` and SSR disabled, TypeScript, Tailwind CSS 4, Konva, pdf.js, pdf-lib.
- `src/routes/`: UI and PDF logic. `konva-service.ts` renders and saves, `pdfjs.ts` loads PDFs.
- `src/lib/`: helpers, imported as `#lib/...`.
- `src/lib/components/ui/`: vendored shadcn-svelte components and excluded from linting and formatting. `mode-toggle/` is handwritten.
- `.github/workflows/`: `pr.yml` checks pull requests, `build.yml` checks and deploys `main`.

## Commands

Use the pnpm version from `packageManager` in `package.json` (through Corepack).

- `pnpm install`, `pnpm dev`
- `pnpm build`, `pnpm check`, `pnpm lint`: what CI runs on pull requests. `pnpm format` fixes formatting.
- `pnpm test:unit --run` (Vitest) and `pnpm test:integration` (Playwright, needs `pnpm exec playwright install chromium`). CI runs neither.

Use Conventional Commits.

## CodeRabbit

Config is in `.coderabbit.yaml`. CodeRabbit does not approve pull requests, and reviews of open-source repositories are rate limited.

1. After opening a pull request or marking it ready, check whether CodeRabbit started a review. If it has not within 5 minutes, comment `@coderabbitai review` once. Repositories with fewer than 10 stars usually need this.
2. On a rate limit, do not retry right away. Tell the user.
3. Verify each finding before changing code, including those collapsed in the review summary. If you reject one, reply with the reason.
4. After fixes, request another review only once the whole batch is pushed.
5. Do not call a pull request reviewed unless CodeRabbit posted a review that covers its latest commit. Later pushes are not reviewed automatically, and a passing `CodeRabbit` check is not enough, because skipped and rate-limited reviews pass too.
