# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What this repository is

**Sosny Dolne** is a **documentation wiki**, not a software application. It is the
official configuration guide for the *Sosny Dolne* district on the Polish Minecraft
RP server **HodowlaRP.pl**. The docs describe how to build and run the district's
digital infrastructure: a Discord server layout, roles and permissions, member
onboarding/verification, the MEE6 bot configuration, ready-to-paste Discord
messages, and Notion registries for residents and land plots.

Key facts an assistant should internalize:

- **The content language is Polish.** All documentation pages, headings, tables,
  and example strings are written in Polish. Keep it that way — do not translate
  existing content to English, and write any new pages in Polish to match.
- **There is no application code.** No package manager, no build step, no tests,
  no CI. The "codebase" is Markdown + a single static HTML shell.
- **The rendering engine is [docsify](https://docsify.js.org/).** docsify renders
  Markdown to HTML **in the browser at runtime** from CDN scripts. There is nothing
  to compile — you edit Markdown and reload the page.

## Current working-tree state (read this first)

The working tree and both branches (`main` and the active feature branch) are
currently **empty**. The site's files were committed under a `sosny-dolne/`
subdirectory and then removed in the most recent commit (`Delete sosny-dolne
directory`). The full site remains recoverable from git history.

Before assuming the repo is truly empty, inspect history:

```bash
git log --all --oneline --stat          # find the commit that added the files
git show <commit>:sosny-dolne/README.md # read a file straight from history
git checkout <commit> -- sosny-dolne/    # restore the directory if asked to
```

Do **not** restore or recreate the site unless the user explicitly asks. If asked
to resume editing the wiki, first confirm with the user where the files should
live going forward (root vs. a `sosny-dolne/`/`docs/` subdirectory), since the
recent deletion suggests a restructuring may be in progress.

## Project layout (as it exists in git history)

All paths below are relative to the site root (`sosny-dolne/` in history):

```
index.html            docsify shell — config, theming, plugin <script> tags
README.md             home page (docsify serves it as the landing content)
_coverpage.md         docsify cover page (splash before the content)
_sidebar.md           navigation tree — every page must be linked here
assets/
  logo.png            district logo (favicon, cover image, Discord/MEE6 avatar)
docs/
  01-struktura-serwera.md        Discord categories & channels (6 categories, 20 channels)
  02-role-i-uprawnienia.md       role hierarchy & per-category permission tables
  03-onboarding-i-weryfikacja.md Community Server setup, join application, verification
  04-konfiguracja-mee6.md        MEE6 bot: Personalizer, AI Character, commands, XP, temp channels
  05-tresci-discord.md           ready-to-paste Discord message content
  06-notion-rejestry.md          Notion database links & column schemas
  07-instrukcja-wdrozenia.md     20-step end-to-end deployment walkthrough
```

Pages are numbered `NN-slug.md` and ordered to match the deployment flow:
structure → roles → onboarding → automation → content → registries → deployment.

## How docsify is wired (`index.html`)

`index.html` is the only non-Markdown file and the single source of configuration.
It loads everything from CDN — **there are no local `node_modules` and no install
step.** When editing it, keep these in mind:

- **docsify config** lives in the inline `window.$docsify = { ... }` block:
  `loadSidebar: true` (so `_sidebar.md` is used), `coverpage: true`
  (`_coverpage.md`), `subMaxLevel: 2`, plus `search` and `copyCode` plugin config.
- **Plugins** are added by appending a `<script>` CDN tag at the bottom of `<body>`
  (currently: full-text search, `docsify-copy-code`). The core is
  `docsify@4`. Pin major versions in the CDN URL as the existing tags do.
- **Theming is custom CSS** in the `<head>` `<style>` block — a hand-built
  "forest / parchment" palette exposed as CSS custom properties on `:root`
  (`--forest-*`, `--moss-*`, `--gold-*`, `--bark-*`, `--parchment-*`, `--ink-*`).
  Reuse these variables instead of hard-coding new colors. Fonts (Fraunces,
  Source Sans 3, JetBrains Mono) are pulled from Google Fonts.
- **Repo link:** `repo: 'https://github.com/Szligor/SosnyDolne'` — update if the
  repository moves.

## Content conventions

Follow the established house style so new pages look native:

- **Every page starts with an emoji + `#` H1** matching its sidebar label
  (e.g. `# 📂 Struktura serwera`).
- **Tables are the primary format.** Configuration is expressed as Markdown tables
  (`| Kolumna | Typ | Opis |`), not prose. Prefer a table over paragraphs whenever
  data is structured.
- **Inline HTML badges** are used for status/role labels via CSS classes defined in
  `index.html`: `<span class="badge badge-green">`, and `badge-red`, `badge-gold`,
  `badge-blue`, `badge-gray`. Use these classes rather than inventing new styling.
- **Blockquotes carry callouts**, prefixed with an emoji: `> 💡` (tip),
  `> ⚠️` (warning), `> ❌` (do-not). Match this convention for notes.
- **Fenced code blocks** hold copy-paste-ready content — Discord messages, bot
  system prompts, server descriptions. The `docsify-copy-code` plugin adds a
  "Kopiuj" button, so keep these blocks self-contained and paste-ready.
- **Cross-links use relative Markdown paths** to other docs, optionally with a
  heading anchor: `[Konfiguracja MEE6](04-konfiguracja-mee6.md#levels-xp)`.
- **When you add a new page, register it in `_sidebar.md`** under the appropriate
  section group — docsify will not surface a page that isn't linked there.

## Development workflow

There is no build. To preview locally, serve the site root over HTTP (docsify
needs `http://`, not `file://`) using any static server, for example:

```bash
# from the site root (where index.html lives)
npx serve            # or: python3 -m http.server 3000
# then open the printed URL in a browser
```

Editing loop:

1. Edit or add a Markdown file under `docs/` (or a root page).
2. Add/adjust its link in `_sidebar.md`.
3. Reload the browser — docsify re-renders instantly.
4. Verify tables render, badges show color, and copy buttons appear on code blocks.

Deployment: this is a static site, deployable to any static host (GitHub Pages,
Netlify, etc.) by serving the site-root directory as-is — no build command.

## Domain glossary (Polish → context)

To edit content accurately, know the domain vocabulary:

- **Dzielnica** — the district (the community this wiki documents).
- **Prezydent / Przedstawiciel / Mieszkaniec / Gość** — the role hierarchy
  (President / Representative / Resident / Guest).
- **Leśniczy** — "the Forester", the MEE6 AI Character persona / bot identity.
- **HodowlaRP.pl** — the host Minecraft RP server the district lives on.
- **MEE6** — the Discord automation bot (Premium features used: Bot Personalizer,
  AI Character, Levels/XP, Temporary Voice Channels).
- **Działka** — a land plot; tracked in the Notion *Rejestr Działek*.
- **Rejestr Mieszkańców / Rejestr Działek** — the Notion registries of residents
  and plots.

## Git & contribution notes

- Development for this task happens on the branch
  `claude/claude-md-documentation-1y9wfr`; push there and open a **draft** PR.
- Commit messages and PR text should be clear and descriptive. Given the content is
  Polish, either language is acceptable for commit messages — match what the
  maintainer uses.
- Keep changes scoped: this is documentation, so accuracy and consistency with the
  existing tables/conventions matter more than volume.
