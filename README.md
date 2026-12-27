<div align="center">

# Kshitij Parkhe — Engineering Portfolio

**A personal website showcasing software engineering, applied AI, project evidence and professional experience.**

![React: 19](https://img.shields.io/badge/React-19-087ea4?style=flat-square&logo=react&logoColor=white) ![TypeScript: 5.7](https://img.shields.io/badge/TypeScript-5.7-3178c6?style=flat-square&logo=typescript&logoColor=white) ![Build: Vite](https://img.shields.io/badge/Build-Vite-646cff?style=flat-square&logo=vite&logoColor=white) ![Styling: Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind%20CSS-0891b2?style=flat-square&logo=tailwindcss&logoColor=white)

[Visit portfolio](https://kshitijparkhe.xyz/) · [GitHub profile](https://github.com/Kshitij2011-spec) · [LinkedIn](https://www.linkedin.com/in/kshitijparkhe)

</div>

## What the portfolio contains

- Featured projects, engineering summaries and demo links
- Open-source activity, experience, achievements and education sections
- Skills and contact information
- Smooth navigation with active-section tracking

## Architecture

```mermaid
flowchart TD
 A[App.tsx] --> B[Hero and About]
 A --> C[Work and Open Source Activity]
 A --> D[Experience and Achievements]
 A --> E[Skills and Education]
 A --> F[Contact and Footer]
 G[SmoothScroll] --> A
```

## Local development

```bash
git clone https://github.com/Kshitij2011-spec/portfolio.git
cd portfolio
npm install
npm run dev
```

| Command | Purpose |
|---|---|
| `npm run dev` | Vite development server |
| `npm run build` | Generate the static production build |
| `npm run preview` | Preview the production output locally |

## Code map

- [src/App.tsx](src/App.tsx) — top-level page composition and navigation state.
- [src/components/](src/components/) — reusable portfolio sections.
- [package.json](package.json) — project dependencies and scripts.

Built with React, TypeScript, Vite, Tailwind CSS, Lenis and Lucide React. The published portfolio is a showcase; project measurements and qualifications should be checked in their corresponding repositories.
