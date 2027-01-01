---
name: web-pwa-workflow
description: Use when starting, scoping, architecting, designing, building, or testing a new website, web app, landing page, dashboard, or installable PWA (service worker, manifest, offline) from idea to deployment, or when the user asks to follow their AI-directed web production workflow.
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
