---
layout: project
id: project_nest
title: Project Nest
summary: A self-hosted household dashboard for finances, contracts, room dossiers, and home maintenance
platform: Python, React, TypeScript, Docker
logo: assets/images/projects/ProjectNest/overview-light.png
date: 2026-12-14
start_date: 2026-11-27
ongoing: true
---

## Project Overview

**Project Nest** is a private, self-hosted household management web app I built to keep everything about running a home in one calm, searchable place: monthly budgets and savings goals, recurring contracts and renewal deadlines, room-by-room dossiers with floorplans, recurring maintenance checklists, and a searchable PDF document vault.

Rather than locking household data inside a proprietary database, Nest treats **Obsidian Markdown files** as its single source of truth. Any edit made in the web interface—updating a contract, logging a completed maintenance task, or adding room notes—is written back atomically to Markdown frontmatter without losing existing note content.

<div class="project-images">
  <img src="/assets/images/projects/ProjectNest/overview-light.png" alt="Project Nest dashboard overview in Warm Ink light mode using synthetic demo data" class="project-image" />
  <p>Dashboard overview showing monthly budget health, savings milestones, and upcoming actions (shown with synthetic demo data).</p>
</div>
<br>
<br>

---

<br>
## Features and Warm Ink Design System

Project Nest is designed to feel more like a well-kept household binder than an enterprise admin panel. Alongside the app, I extracted its visual language into a reusable React 19 / TypeScript component library (`@florisdev/ui`) with a custom **Warm Ink** theme—warm paper surfaces, crisp hairline borders, serif headings, tabular numerals for currency and dates, and full Light and Dark mode support.

Key modules include:

- **Overview & Finances:** Tracks fixed and variable monthly costs, proportional partner splits, savings goals (separating own cash savings from external funding or subsidies), and actual-versus-budget spending imported from bank CSV exports.
- **Contracts & Renewal Alerts:** Centralizes utilities, insurance policies, and subscriptions with notice periods, linked policy PDFs, per-contract mute toggles, and Discord notifications when a cancellation deadline approaches.
- **House Dossiers, Maintenance & Document Vault:** Pairs interactive multi-floor plans with room measurements, paint codes, and appliances, links recurring chores to rooms with completion history, and indexes PDFs behind a quick `⌘K` search.

<div class="project-images">
  <img src="/assets/images/projects/ProjectNest/contracts.png" alt="Project Nest contracts table with renewal status badges and notification toggles using synthetic demo data" class="project-image" />
  <p>Contracts view with renewal deadlines, per-contract alert toggles, linked policy PDFs, and filter tabs (synthetic demo data).</p>
</div>
<br>
<br>

---

<br>
## Architecture and Self-Hosting

I kept the backend intentionally minimal: a **zero-dependency Python 3 standard-library HTTP server** serving the compiled React/Vite SPA, a clean JSON API, strict Content Security Policy headers, and path-confined document serving.

The app runs in Docker on my **Raspberry Pi homelab** behind a Caddy reverse proxy with automatic TLS and Google SSO, accessible only over my home network and Tailscale. A lightweight background sync timer keeps the Markdown vault and financial snapshots synchronized between my desktop and the Pi every few minutes.

<div class="project-images">
  <img src="/assets/images/projects/ProjectNest/overview-dark.png" alt="Project Nest dashboard overview in Warm Ink dark mode using synthetic demo data" class="project-image" />
  <p>The same Warm Ink interface in Dark Mode.</p>
</div>
<br>
<br>

---

<br>
## Reflection

Most personal finance and home-management apps either ask you to hand sensitive household data to a third-party cloud or turn into sprawling spreadsheets that nobody wants to open on their phone. Building Project Nest let me combine plain-text ownership in Obsidian with a fast, pleasant mobile-and-desktop interface tailored to how we actually manage our home.

Extracting the UI layer into `@florisdev/ui` also paid off immediately—it gave me a consistent, tested component foundation that I can reuse across other self-hosted homelab apps.
