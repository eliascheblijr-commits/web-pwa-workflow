# web-pwa-workflow

An Agent Skill defining an end-to-end, AI-directed production workflow for **websites, web apps, and installable PWAs**: spec, architecture, design, build, then test and deploy, with approval gates between stages.

## What's Inside

- [`SKILL.md`](./SKILL.md): project classification, 5-stage pipeline, PWA layer requirements, and the test/deploy checklist.
- [`references/full-playbook.md`](./references/full-playbook.md): tool map, PWA caching cheatsheet, example Caddyfile, starter prompts, and a usage scenario.

## Installation

```bash
npx skills add eliascheblijr-commits/web-pwa-workflow
```

Manual (Windows PowerShell):

```powershell
git clone https://github.com/eliascheblijr-commits/web-pwa-workflow.git "$HOME\.gemini\config\skills\web-pwa-workflow"
```

Sister skill: [app-game-workflow](https://github.com/eliascheblijr-commits/app-game-workflow) (native Android apps and Godot games).