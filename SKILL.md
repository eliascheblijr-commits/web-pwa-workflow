---
name: web-pwa-workflow
description: Use when starting, scoping, architecting, designing, building, or testing a new website, web app, landing page, dashboard, or installable PWA (service worker, manifest, offline) from idea to deployment, when adding features to, fixing, auditing, or migrating an existing website or PWA, or when the user asks to follow their AI-directed web production workflow.
---

# AI-Directed Website & PWA Production Workflow

## Operating Model

The user is **Product Director & QA Tester**: owns what/why, gate approvals, and real-device checks (install the PWA on their Pixel 8 and a desktop browser). The agent executes specs, diagrams, designs, code, tests, builds, and deploys. **Never skip a gate or start implementing before the preceding gate is approved.**

## Step 0: Classify the Project (decide before Stage 1)

| Type | Meaning | Implication |
| :--- | :--- | :--- |
| **Static site** | Marketing, portfolio, docs | No backend; prioritize SEO, speed, accessibility. |
| **Web app** | Accounts, data, dashboards | Backend + DB + auth; security review required. |
| **PWA** | Installable, offline-capable | Adds manifest, service worker, offline data, install flow; needs HTTPS. |

Default stack (agent's call; state it in the spec and let the user override): TypeScript + Vite frontend (React, or plain HTML/CSS/JS for static sites), self-hosted Go `linux/arm64` backend (`GOOS=linux GOARCH=arm64 CGO_ENABLED=0`) on the Ubuntu ARM64 Oracle VM behind Caddy (automatic HTTPS), SQLite (WAL) for storage. Use a different stack only if the spec requires it.

## Step 0b: Project Mode (decide first)

Ask or infer which mode applies, and say which you chose:

| Mode | Path |
| :--- | :--- |
| **New project** | Stages 1 to 5 below, in order. |
| **New feature on existing project** | Discovery, then a small spec (Stage 1, short), a short plan (Stage 2), design only if UI changes (Stage 3), Build, Test & Ship. |
| **Bug fix or audit** | Discovery, baseline, then `superpowers:systematic-debugging` (reproduce, root cause, regression test, fix), Test & Ship. |
| **Redesign, migration, or add PWA to an existing site** | Discovery, baseline, a migration plan with rollback (Stage 2), Build in small verified steps, Test & Ship. |

### Discovery (required for every existing project)

Before changing anything, read the repo and write a short **current-state doc** (`docs/current-state.md`): framework and versions, routes/pages, components and styling approach, state and data flow, API and backend, auth, build and deploy setup (Caddy config, CI), tests and how to run them, and known problems. Use the `research` subagent for large repos. For a live site, also run `chrome-devtools` to capture current Lighthouse scores, console errors, and Core Web Vitals. **Gate:** user approves the current-state doc.

### Rules for existing projects

1. **Keep the existing stack and conventions** unless the user approves a change. Do not substitute the default stack above.
2. **Baseline first:** run the existing build and tests, and record current Lighthouse, accessibility, and Web Vitals results, so new regressions are distinguishable from old ones. Compare before and after; do not claim improvement without a fresh run.
3. **Tests before changes to legacy code:** add characterization tests (and a browser E2E for the key flows) around what you will touch, then change it (`superpowers:test-driven-development`).
4. **Small, reviewable changes** in a git worktree (`superpowers:using-git-worktrees`), with `superpowers:requesting-code-review` per task.
5. **Do not rewrite working code** outside the request. Note unrelated problems in the PR description instead of fixing them.
6. **Adding a PWA layer to an existing site:** confirm HTTPS and current caching headers first, introduce the service worker with a conservative strategy, and test update and rollback (including how to unregister a faulty service worker) before deploying.
7. **Protect production:** back up data and the current deployed build before deploying, and keep a one-command rollback.

---

## Pipeline (5 Ordered Stages)

| Stage | Required Skills / MCPs / Tools | Exit Gate |
| :--- | :--- | :--- |
| **1. Idea & Spec** | **REQUIRED:** `superpowers:brainstorming` (`/grill-me` if vague). Spec must state: project type (Step 0), target audience, key user flows, offline needs (PWA), SEO needs, auth needs. Optional: `research` subagent for competitor sites. | User approves written spec. |
| **2. Architecture** | **REQUIRED:** `superpowers:writing-plans` (or `/plan`). Verify current framework/browser APIs via `context7` MCP. Diagram routes, data model, API, and (PWA) caching strategy per resource class via `figma-generate-diagram`. Optional: `auth0`, `gemini-api`, `n8n-skills`. `/boost` for hard tradeoffs. | User approves diagram + ordered task plan. (Suggest `/compact`.) |
| **3. Design** | **Light Track:** `generative_ui` clickable HTML mockups + `apple-design` (motion, type, spacing) + `image-generator` (hero art, icons). **Full Track:** `figma-create-new-file` → `figma-generate-library` → `figma-generate-design`. Design **mobile-first**, then tablet/desktop breakpoints; include light/dark, empty/loading/error states. PWA: design app icon set (192, 512, maskable), splash, install prompt, offline screen. | User approves screens at mobile and desktop widths. |
| **4. Build** | **REQUIRED:** `superpowers:using-git-worktrees`, `superpowers:subagent-driven-development` (or `/teamwork` / `/goal`), `superpowers:test-driven-development`, `superpowers:requesting-code-review`. Figma source: `figma-design-to-code`. Build order: layout and routing → core flows → data/API → auth → PWA layer (last). | All planned tasks built and reviewed; unit tests green. |
| **5. Test, Deploy & Ship** | See checklist below. | User verifies on phone and desktop; live URL passes checks. |

## PWA Layer Requirements (build after core flows work)

- `manifest.webmanifest`: `name`, `short_name`, `start_url`, `scope`, `display: standalone`, `theme_color`, `background_color`, icons 192 + 512 + maskable.
- Service worker with an explicit strategy per resource: precache app shell; cache-first for hashed static assets; network-first for API data with cache fallback; stale-while-revalidate for non-critical content. Define offline fallback page and a visible update prompt ("new version available"). Use a maintained library (Workbox or `vite-plugin-pwa`); verify current API via `context7`.
- Offline data (if needed): IndexedDB with a queue for writes made offline and sync on reconnect.
- Serve over HTTPS with correct headers: `Service-Worker-Allowed` if scope is widened, no long-cache on `sw.js` (`Cache-Control: no-cache`), long immutable cache on hashed assets. Set these in the Caddyfile.
- iOS/Android install quirks: test `beforeinstallprompt` on Android Chrome; add apple-touch-icon and meta tags for iOS.

## Stage 5 Checklist: Test, Deploy & Ship

1. **Automated:** `superpowers:verification-before-completion`: run real unit/integration tests, type-check, lint, production build, and `go test`; show output before claiming done.
2. **Browser E2E:** `browser` subagent (or `/browser`) drives the running app through every key flow at mobile and desktop widths; capture screenshots for the user. For deeper inspection (network requests, console errors, performance traces, device emulation), use the `chrome-devtools` skill.
3. **Quality gates (use `chrome-devtools` for audits and traces, `a11y-debugging` for accessibility, `debug-optimize-lcp` if LCP fails, `memory-leak-debugging` for heap growth, `cookie-debugging` for auth/session issues; run `troubleshooting` if the DevTools connection fails; targets, verify with real runs):** Lighthouse Performance/Accessibility/Best Practices/SEO ≥ 90, plus the **PWA installability audit** for PWAs; Core Web Vitals in range (LCP < 2.5s, CLS < 0.1, INP < 200ms); keyboard navigation and contrast pass; no console errors.
4. **PWA checks:** install from the browser, launch standalone, toggle airplane mode to confirm the offline page and cached flows, ship a new build and confirm the update prompt.
5. **Security:** HTTPS only, secrets never in client code, input validation server-side, CORS locked to the site origin, auth flows tested (use `auth0` skill if Auth0 is chosen), security headers (CSP, HSTS, X-Content-Type-Options) set in Caddy.
6. **Real device:** user installs the PWA on their Pixel 8 over the live URL; agent can inspect a connected device with `android-device-hub` / `adb` when useful.
7. **On ANY bug:** `superpowers:systematic-debugging` (reproduce, root cause, regression test, fix). Never guess-fix.
8. **Deploy:** build, ship static assets and the Go binary to the Oracle VM, update the Caddyfile, reload Caddy, then smoke-test the live URL. Confirm with the user before any command that changes the production server.
9. **Ship:** `superpowers:finishing-a-development-branch` + `github` (`gh`): PR, CI, merge, tag release.

## Discipline

- Recommend `/compact` at stage boundaries and `/learn` when a durable preference or quirk appears.
- Full reference, prompt templates, and example scenarios: [references/full-playbook.md](./references/full-playbook.md).
