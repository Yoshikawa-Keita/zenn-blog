# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Zenn blog content repository managed with [Zenn CLI](https://zenn.dev/zenn/articles/zenn-cli-guide). Articles are written in Japanese and published to [zenn.dev](https://zenn.dev). GitHub integration auto-deploys on push to main.

## Commands

- `npx zenn preview` — Local preview server (hot reload)
- `npx zenn new:article --slug <slug-name>` — Create new article
- `npx zenn new:book --slug <slug-name>` — Create new book

## Article Format

Articles live in `articles/<slug>.md` with YAML frontmatter:

```yaml
---
title: "記事タイトル"
emoji: "🔒"
type: "tech"          # tech: 技術記事 / idea: アイデア
topics:
  - "aws"
  - "aurora"
published: true       # false = draft
---
```

- `slug` is derived from the filename (must match `[a-z0-9-_]`, 12-50 chars)
- `topics` accepts up to 5 tags
- `type` must be either `tech` or `idea`
- Content is standard Markdown; Zenn supports custom syntax for messages, details, and code blocks with filenames

## Structure

- `articles/` — Individual blog posts (Markdown with frontmatter)
- `books/` — Multi-chapter book content (currently empty)
