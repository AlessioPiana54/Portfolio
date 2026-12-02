---
title: FlawDot
category: Developer tool
year: 2026
order: 2
featured: true
status: In progress
summary: A local tool that checks a web page for UI, UX and accessibility problems and circles every one on a screenshot.
role: Design & development (solo)
stack: [TypeScript, Playwright, axe-core, Claude API, MCP]
links:
  - { label: GitHub, href: 'https://github.com/AlessioPiana54/FlawDot' }
cover: ../../assets/img/flawdot.png
coverAlt: A browser window with three problems circled and numbered in red, and a magnifying glass over the page.
coverSize: auto 100%
coverPosition: center
---

FlawDot is a tool for people who build websites. You give it a URL (`localhost` works too) and it
finds **UI, UX, accessibility (WCAG) and conversion** issues. It returns a screenshot of the page
with every problem **circled and numbered**, so the number in the list is the number on the picture.

Each issue says what is wrong and why it matters, how severe it is, which principle it breaks (a
WCAG criterion or one of Nielsen's heuristics) and how to fix it. You can export the report as an
annotated PNG, a PDF, or Markdown to paste into an AI assistant.

Checks come in two kinds, and the report keeps them apart. **Deterministic** ones run on axe-core
over a Playwright capture of the page, and are marked as verified. **AI review** uses Claude vision
with your own API key, which never leaves your machine, and is marked as a suggestion with a
confidence level.

**FlawDot is still being built.** The product decisions are settled and the code is organized in
small packages (capture, analyzer rules, annotation, storage, CLI and MCP server); the interface,
the wireframes and the first usable prototype are still ahead. Follow the repository for updates.
