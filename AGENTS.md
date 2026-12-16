<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# emmett.wtf

Emmett's prototype hub. One Next.js app at https://emmett.wtf holds many small prototypes at `/p/<slug>`. Emmett asks for prototypes from his phone, so every one must be quick to build, consistent, and unable to break another.

Every new idea starts as a prototype here. Keep new ideas in this hub rather than suggesting a separate repo or subdomain; graduation happens only when Emmett asks.

## When you are about to... read first

- **Build, edit, or review a prototype**: read `CODING_STANDARDS.md` (prototype engineering, UI, metadata, and media standards).
- **Run the add, edit, or publish prototype recipe**: read `skill/emmett-wtf/SKILL.md`.
- **Graduate a prototype or repo to `<name>.emmett.wtf`**: read `skill/emmett-wtf-graduate/SKILL.md`.
- **Build or rig a Rive prototype**: read `docs/rive.md`.
- **Change server deploys, Caddy, or `wtf-app`**: read `server/README.md`.

## Map

- `prototypes/<slug>/`: one folder per prototype (`page.tsx`, `metadata.json`, `HOW_IT_WORKS.md`, plus its own files).
- `sites/<name>.json`: one file per graduated repo on `<name>.emmett.wtf`. Armstrong Server reads it; the gallery does not.
- `app/`: the gallery (`/`), the owner's gallery (`/all`, served at `/` by the proxy), `/login`, `/p/[slug]`, and `api/p/<slug>/` for a prototype's API routes.
- `proxy.ts`: the privacy gate.
- `app/not-found.tsx`: the 404 page for every missing address, a private prototype's included. It renders the `search-party` prototype's component, so that prototype's game is visible to everyone even while its own URL is private.
- `app/api/admin/entries/`: the signed-in gallery's card menu (Hide, Make public, and Delete). It writes queued edit files that Armstrong Server commits to `main` when `sudo wtf-app edits` runs.
- `components/ui/`: shadcn components (Base UI build), all installed. `components/control-panel/`: the shared control panel.
- `scripts/manifest.mjs`: builds `lib/generated/` from metadata before dev, build, lint, and typecheck; fails the build on missing prototype files.
- `scripts/thumbnails.mjs`: captures thumbnails and Open Graph media.
- `server/`: the deploy scripts for Armstrong Server (`server/README.md`).

## Privacy

- The gallery is public and shows only prototypes with `"public": true`.
- A prototype is private until its metadata sets `"public": true`. Private prototypes answer 404 to everyone except Emmett, who signs in at `/login`. Always answer 404 rather than redirecting to `/login`, so private slugs stay unconfirmed.
- Make a prototype public only when Emmett asks for that prototype by name. He can also publish from the gallery card menu, so every prototype needs Open Graph media from the start.
- A private prototype's thumbnails and Open Graph files are gated like its page.
- This repo is public, so a private prototype's source is readable on GitHub. The gate hides the running page, not the source. Keep secrets out of the repo.
- `"hidden": true` keeps a prototype out of the gallery for everyone until Emmett switches on Hidden.

## Workflow

1. Run `git pull` before starting, because `sudo wtf-app edits` on Armstrong Server commits gallery changes to `main` as "emmett.wtf gallery".
2. Run `pnpm check` (lint, type-check, and production build) and `bash -n .githooks/pre-push server/install.sh server/wtf-app` before every push. Enable `.githooks/pre-push` locally with `git config core.hooksPath .githooks`.
3. Commit to `main` and push. There are no preview deployments or pull requests here: Armstrong Server deploys `main` within about two minutes, and new prototypes are private, so `main` is the preview.
4. A failed build on Armstrong Server leaves the previous version running. Verify with `curl -s -o /dev/null -w '%{http_code}' https://emmett.wtf/p/<slug>` (404 confirms a private prototype is deployed and gated) or from the Mac with `ssh armstrong-server-omarchy sudo wtf-app list`.
5. End every prototype task with `https://emmett.wtf/p/<slug>` so Emmett can open it from his phone.
6. When something goes wrong and gets fixed, record the lesson in `AGENTS.md` (repo-wide), `CODING_STANDARDS.md` (prototype UI or code), or `docs/rive.md` (Rive) so it does not happen twice.

## Lessons

- The Geist font only applies when `next/font` writes the `--font-sans` variable that `globals.css` reads.
- Git does not track empty folders, so create `sites/` or `public/og/` (for example with `mkdir -p` or `mkdirSync(..., { recursive: true })`) instead of assuming they exist.
- A Caddy change on Armstrong Server needs `systemctl restart caddy`. Reload fails because the admin API is off.
- `pkill -f "next start"` does not stop a production server because the process renames itself; a leftover server makes later tests hit an old build. Stop it by port: `lsof -ti :<port> | xargs kill`.
