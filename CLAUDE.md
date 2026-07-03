# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current state of the repository

The working tree is currently **empty** (only `.git/` exists). There is no source code, build system, test suite, or documentation site checked in at present.

Git history shows this repo previously held a small [docsify](https://docsify.js.org/) static site (`sosny-dolne/`) documenting the Discord/Notion setup for a Minecraft roleplay district called "Sosny Dolne" on the `HodowlaRP.pl` server — README, a `docs/*.md` wiki, `index.html` (docsify config + theme), `_sidebar.md`, and `_coverpage.md`. That entire directory was removed in the very next commit (`Delete sosny-dolne directory`), so nothing from it is present on disk today.

## Working here

- Before assuming any project structure, build tooling, or conventions, run `git log --all` and `git show <commit>` to check whether relevant history exists — the tree does not reflect the full commit history.
- Because there is no code yet, there are no build/lint/test commands to document. Update this file once real project content is added or restored, describing actual commands and architecture rather than assumptions.
