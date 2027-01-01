# Website & PWA Production: Full Reference Playbook

Supplements `SKILL.md`. Sister skill to `app-game-workflow` (native Android apps and Godot games).

## 1. Tool Map by Stage

| Need | Tool |
| :--- | :--- |
| Vague idea, edge cases | `/grill-me`, `superpowers:brainstorming` |
| Plan, diagrams | `superpowers:writing-plans`, `figma-generate-diagram`, `context7` MCP |
| Mockups | `generative_ui`, `apple-design`, `image-generator`; Figma track: `figma-create-new-file`, `figma-generate-library`, `figma-generate-design`, `figma-use-motion` |
| Build | `using-git-worktrees`, `subagent-driven-development`, `test-driven-development`, `requesting-code-review`, `figma-design-to-code`, `figma-implement-motion` |
| Auth / automation / AI features | `auth0`, `n8n-skills`, `gemini-api` |
| Browser testing | `browser` subagent, `/browser`, `chrome-devtools` |
| Audits and deep debugging | `chrome-devtools` (Lighthouse, traces, network), `a11y-debugging`, `debug-optimize-lcp`, `memory-leak-debugging`, `cookie-debugging`, `inspect-in-devtools`, `troubleshooting` |
| Debugging | `systematic-debugging` |
| Proof and release | `verification-before-completion`, `finishing-a-development-branch`, `github` |

The Chrome DevTools plugin is installed and powers the audit and debugging rows above.

## 2. PWA Caching Strategy Cheatsheet

| Resource | Strategy |
| :--- | :--- |
| App shell HTML, JS, CSS (hashed) | Precache, cache-first |
| Images, fonts | Cache-first with expiry |
| API reads | Network-first, cache fallback |
| API writes | Network only; queue offline in IndexedDB, replay on reconnect |
| `sw.js`, `manifest.webmanifest` | Never long-cached |

## 3. Example Caddyfile Headers (adapt to the project)

```caddy
example.com {
    root * /srv/site
    encode zstd gzip
    header {
        Strict-Transport-Security "max-age=31536000"
        X-Content-Type-Options nosniff
        Referrer-Policy strict-origin-when-cross-origin
    }
    @assets path /assets/*
    header @assets Cache-Control "public, max-age=31536000, immutable"
    @sw path /sw.js /manifest.webmanifest
    header @sw Cache-Control "no-cache"
    handle /api/* {
        reverse_proxy localhost:8080
    }
    try_files {path} /index.html
    file_server
}
```

## 4. Stage Starter Prompts

- **Stage 1:** "I want to build [site/app/PWA idea]. Follow web-pwa-workflow Stage 1: classify it, brainstorm approaches, and write a spec."
- **Stage 2:** "Spec approved. Architecture diagram plus implementation plan, including PWA caching strategy per resource."
- **Stage 3:** "Show interactive mockups at mobile and desktop widths with light and dark themes."
- **Stage 4:** "Design approved. Build in a git worktree with TDD; add the PWA layer last."
- **Stage 5:** "Run the full test, Lighthouse, offline and install checks, then deploy to the Oracle VM behind Caddy."
- **Bugfix:** "Bug: [symptom] at [URL/viewport]. Reproduce in the browser, use systematic-debugging, add a regression test, fix."

## 5. Usage Scenario (Offline-first Habit Tracker PWA)

1. Stage 1: brainstorming classifies it as a PWA, offline-first, single user; spec approved.
2. Stage 2: diagram shows IndexedDB as the source of truth plus background sync to a Go/SQLite API; plan approved.
3. Stage 3: mockups of Today, History, Settings, install prompt, and offline banner; approved.
4. Stage 4: TDD build of the data layer, UI, then manifest and service worker.
5. Stage 5: browser subagent runs flows at 390px and 1280px; Lighthouse and installability pass; airplane-mode test passes; deployed via Caddy; user installs it on the Pixel 8 and approves; release tagged with `gh`.

## 6. Existing Project Starter Prompts

- **Discovery:** *"This is an existing site. Follow web-pwa-workflow Step 0b: run Discovery, write docs/current-state.md, and capture baseline Lighthouse and Web Vitals. Change nothing yet."*
- **Feature:** *"Add [feature] to this existing site. Keep the current stack; short spec, plan, E2E and characterization tests first, then build."*
- **Add PWA:** *"Add PWA support to this existing site: conservative caching, update prompt, tested unregister/rollback path, then deploy with a backup."*
- **Audit:** *"Audit this live site: performance, accessibility, SEO, security headers. Report findings before fixing."*
