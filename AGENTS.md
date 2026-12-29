# AGENTS.md

Guidance for AI coding agents and contributors working in the **Podikadai** repository.

## Project Overview

**Podikadai** is an e-commerce web application for selling traditional South Indian podis (spice powders), masalas, and artisanal pantry staples.

### Planned Tech Stack

> **Current state:** This repository is in initial setup (greenfield) and currently contains only documentation (`README.md`, `AGENTS.md`, `BACKLOG.md`). Update the commands and directory layout sections below as soon as the application scaffold is committed.

- **Frontend:** Next.js (App Router) / React with TypeScript and Tailwind CSS
- **Backend / Data:** Firebase (Auth, Firestore, Hosting/Storage) or Node.js API
- **Payments:** Indian/regional payment gateway (e.g., Razorpay / UPI) and/or Stripe

## Repository Structure

```text
.
├── AGENTS.md      # Agent instructions, conventions, and project context
├── BACKLOG.md     # Prioritized feature roadmap and task tracker
└── README.md      # Project overview
```

## Working Agreements for Agents

1. **Check the backlog first:** Review [`BACKLOG.md`](./BACKLOG.md) before starting work. Pick the highest-priority unblocked task (`P0` → `P1` → `P2`) and update its status when completed.
2. **Keep documentation in sync:** Whenever you scaffold the app, add scripts, change the folder structure, or introduce environment variables, update `AGENTS.md` and `README.md` in the same change.
3. **Avoid assumptions on architecture:** Before introducing major dependencies or switching backend providers (e.g., Firebase vs. custom Node.js + SQL), check [`BACKLOG.md`](./BACKLOG.md) and confirm architectural decisions in the codebase.
4. **Domain modeling rules:**
   - **Pack variants:** Podis are sold in weight variants (e.g., `100g`, `250g`, `500g`). Model SKU price and stock at the variant level rather than assuming a single flat price per product.
   - **Server-side integrity:** Never trust client-supplied prices, discounts, or totals during checkout. Always compute and validate order totals on the server/backend.
   - **Food metadata:** Support fields for ingredients, allergens (e.g., sesame, peanuts, lentils), spice level, and shelf-life/storage notes.
5. **Security & Secrets:**
   - Never commit `.env*` files, API keys, payment webhook secrets, or service account credentials.
   - Maintain a `.env.example` documenting required variables without real values.
   - Enforce authentication and role-based authorization (e.g., customer vs. admin) via backend middleware or Firestore Security Rules.
6. **Code Quality & Verification:**
   - Write strict TypeScript; avoid `any` unless explicitly justified.
   - Build mobile-first, accessible UI (semantic HTML, keyboard navigation, clear labels, readable contrast).
   - Run linting, type-checking, tests, and production builds before committing once tooling is configured.

## Commands

*(To be populated once the application scaffold is initialized in Milestone 1 of [`BACKLOG.md`](./BACKLOG.md).)*

```bash
# Example expected commands:
# npm install
# npm run dev
# npm run lint
# npm run typecheck
# npm test
# npm run build
```
