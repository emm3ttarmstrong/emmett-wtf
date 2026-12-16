# Coding standards

Prototype engineering, UI, metadata, and media standards for `emmett.wtf`. Apply every section that matches the prototype you are building, editing, or reviewing.

- For step-by-step prototype commands (add, edit, make public), see `skill/emmett-wtf/SKILL.md`.
- When building or rigging a Rive prototype, read `docs/rive.md`.

## Metadata

Every prototype has a `metadata.json`:

```json
{
  "title": "My Prototype",
  "description": "What it does",
  "tags": ["tag1"],
  "createdAt": "YYYY-MM-DD",
  "updatedAt": "ISO timestamp",
  "hidden": false,
  "public": false
}
```

Set `updatedAt` to now on every edit. The gallery sorts by it and thumbnail URLs use it to bust the cache.

## Documentation

Every prototype has a `HOW_IT_WORKS.md`, updated in the same commit as any change, with these sections:

- **What It Does**: one or two sentences.
- **Architecture**: an ASCII data-flow diagram.
- **Frontend / API**: state, shortcuts, responsive behaviour, request and response shapes.
- **AI Usage** (when a model is called): model ID, why that model, how it is called, key parameters, a summary of the system prompt, and the shape of the user prompt.
- **Key Dependencies**, **Component Tree**, **Error Handling**, **File Structure**.

## Self-contained and decomposed

- Keep every prototype file inside `prototypes/<slug>/` with zero imports from other prototypes. Put prototype API routes in `app/api/p/<slug>/`, which the privacy gate covers.
- Keep `page.tsx` thin (about 60 lines) and default-export the component. Split out `types.ts`, `data.ts` (mock data, constants, control schema), pure logic files that run without React, and one descriptively named file per meaningful component.
- The prototype renders inside a flex column under a 48px header provided by the route. Pin the page to one screen height (`h-dvh`), use `flex-1` to fill the space, and scroll long content inside that area. Allowing the page to grow lets a tall control panel push stage buttons below the fold; check the bottom edge of every screenshot.
- Rely on the route header for navigation and theming rather than adding a prototype-local back link or theme toggle.

## Design system

- Use the shared components in `components/ui/` and semantic tokens: `bg-background`, `text-foreground`, `bg-card`, `bg-muted`, `text-muted-foreground`, `bg-primary`, `border-border`.
- Express all UI colours through tokens (no `bg-black`, hex literals, or inline colour styles). In SVG, use `currentColor` with a token class. The one exception is a colour picked by the user through a `color` control.
- `components/ui/` uses shadcn's Base UI build, not Radix. Read a component's source before using its props. For example, a `Button` rendered as a link takes `render={<Link href="..." />}` with `nativeButton={false}`, and there is no `asChild`.
- Install new dependencies at the repo root with `pnpm add`.

## Clean and minimal

- Start with a single centred column (`max-w-2xl mx-auto`). Add sidebars, split panels, or tabs only when asked.
- Build only what was asked for; every element must justify itself. Use plain badges and omit decorative icons.
- Write as little interface copy as possible.

## Control panels

- Put tunable parameters in a control panel rather than scattered inputs.
- Use `@/components/control-panel`: define a schema in `data.ts`, call `useControls(slug, schema)`, and wrap the subject in `<ControlPanel controls={controls}>`. That provides persistence, Reset, Randomize, Copy link, a side column from `lg` up, and a bottom sheet on phones. `prototypes/sample` is the worked example using every piece below.
- Supported control types are `range`, `toggle`, `select`, `color`, and `image`. A `section` entry renders a heading that groups the controls after it; group controls into sections once there are more than about five.
- Prefer `default: null` on a `color` control so it follows the active theme until the user picks a colour, falling back to a token such as `currentColor`.
- An `image` control holds an uploaded picture as a data URL in memory; it is never persisted or included in a shared link.
- Wrap a visual subject in `<Stage>` for pan and zoom. Skip `<Stage>` when the user needs to drag elements inside the subject, because the stage intercepts dragging.
- For an image subject, pass `exportImage` to the panel so it exposes "Save image". `saveSvgAsPng` and `saveCanvasAsPng` are ready-made helpers.
- When a prototype needs a control type the library lacks, add it to `components/control-panel/`.

## Mobile first

- Everything must work at 375px wide.
- Make tap targets at least 44x44px. The shared `Button` is 32px tall by default, so add `h-11` or `size-11`.
- Use icon-only buttons on phones and show labels from `sm:` up.
- Make every interaction work without hover by pairing hover states with a visible touch equivalent such as `active:`.
- Wrap code blocks and keep the page free of horizontal scrolling.
- Give modals visible previous and next buttons or swipe navigation rather than relying only on keyboard shortcuts.

## Light and dark

- Design dark first, and ensure light mode works through semantic tokens.
- Leave theme switching global; omit page-level `dark` classes.
- Use `useTheme()` and `resolvedTheme` only when behaviour (not just CSS colour) changes with the theme, such as canvas or WebGL colours.

## Motion

- Animate the height of rows and sections that the user adds or removes so nothing pops in and shifts the page.
- Use smooth deceleration curves with no overshoot.
- Respect `prefers-reduced-motion` (for example with `motion-safe:`).
- Verify an animation actually runs by checking computed styles or taking a mid-animation screenshot.
- When animating an SVG path with `pathLength` and `stroke-dashoffset`, set the stroke width in viewBox units rather than using `vector-effect: non-scaling-stroke`, which draws incorrectly.

## AI-backed prototypes

- Call models from an API route under `app/api/p/<slug>/` so API keys stay server-side.
- When a model generates UI or layout, put the layout limits in the system prompt; treat defensive CSS as a backup only.
- Parse JSON from model output defensively by extracting the first `{...}` block.
- Wrap every API route in `try/catch` and return proper HTTP status codes.
- Server-side keys live in `/etc/wtf/secrets/emmett-wtf.env` on Armstrong Server, which only Emmett or a Mac session can edit. Call this out in your final message whenever a prototype needs a new key.

## Storage

- There is no database. Use `localStorage` inside `try/catch`, loaded after mount, with keys prefixed by `<slug>`.

## Thumbnails and Open Graph media

- Capture fresh thumbnails in the same commit as a new prototype or any visual change (`pnpm thumbnails <slug>`), or regenerate all of them after a global style change (`pnpm thumbnails`).
- Open and inspect the captured images before committing; a stale thumbnail is worse than none.
- `pnpm thumbnails` writes `public/thumbnails/<slug>-{light,dark}.png`, `public/og/<slug>.png`, and `public/og/<slug>.mp4` for every prototype, public or private. Video capture requires `ffmpeg`.
- Emmett's global gitignore excludes `*.mp4`. This repo's `.gitignore` re-includes `public/og/*.mp4`; after capturing, check that `git status` shows the video.
- If the machine has no browser for Playwright, commit without thumbnails and note it in your reply; the gallery displays "No preview yet".
