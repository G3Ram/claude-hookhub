# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

HookHub is a Next.js 16 application built with TypeScript, React 19, and Tailwind CSS v4. Currently in early scaffolding stage.

## Commands

- **Dev server:** `npm run dev`
- **Build:** `npm run build`
- **Start production:** `npm start`
- **Lint:** `npm run lint`

No test framework is configured yet.

## Architecture

- **Framework:** Next.js 16 with App Router (file-based routing in `app/`)
- **Styling:** Tailwind CSS v4 via `@tailwindcss/postcss` (no tailwind.config — uses PostCSS plugin directly)
- **TypeScript:** Strict mode enabled; path alias `@/*` maps to project root
- **ESLint:** v9 flat config with Next.js Core Web Vitals + TypeScript rules
- **Fonts:** Geist Sans and Geist Mono loaded via `next/font/google`
- **Dark mode:** CSS variables (`--background`, `--foreground`) with `prefers-color-scheme` media query in `app/globals.css`

## Key Files

- `app/layout.tsx` — Root layout with font setup and metadata
- `app/page.tsx` — Home page (server component)
- `app/globals.css` — Global styles and Tailwind imports
- `next.config.ts` — Next.js configuration (minimal)
- `postcss.config.mjs` — PostCSS with @tailwindcss/postcss plugin