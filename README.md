# My Portfolio

A personal 3D portfolio built with Next.js, React, Three.js and Tailwind CSS. The scenes render in real time with a small custom Three.js engine (`src/lib/ThreeEngine.ts`), and the project list lives in `src/data/projects.ts`.

## Getting Started

Install dependencies and run the development server:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result. The page auto-updates as you edit `src/app/page.tsx`.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the Next.js dev server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | ESLint |
| `npm test` | Offline regression tests for the Three.js engine (`node --test`, no extra dependencies) |

## Project structure

```
src/
├── app/          # Next.js app router: pages, layout and global styles
├── data/         # Project list shown on the site
└── lib/          # ThreeEngine - the custom Three.js rendering engine
tests/            # Engine regression tests
public/icons/     # Tech-stack icons
```

## Tech stack

Next.js 16, React 19, Three.js, Tailwind CSS 4, TypeScript.
