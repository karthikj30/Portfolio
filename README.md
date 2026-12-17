# Portfolio

My personal portfolio website: projects, experience, skills and writing, with a Three.js galaxy background.

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

<!-- ARCH-OVERVIEW:START -->
## 🏗️ Architecture at a Glance

**Live site:** [karthikjanardhan.me](https://karthikjanardhan.me)

### Architecture diagram

```mermaid
flowchart LR
    V["Visitor"] --> APP["Next.js App Router<br/>single page"]
    APP --> DATA[("src/data/portfolio.ts<br/>projects · skills · experience")]
    APP --> FX["Three.js galaxy + particle field<br/>framer-motion reveals"]
    APP --> GH["GitHub REST API<br/>profile + repo stats"]
    APP --> MED["/api/medium route<br/>Medium RSS feed"]
    APP --> PUB[("public/<br/>images · videos · resume.pdf")]
```

### Basic workflow

1. The page opens with an intro sequence and a Three.js galaxy background.
2. Sections (Hero, About, Experience, Projects, Skills, Certifications, TryHackMe, Writing, Contact) are rendered from one typed data file, `src/data/portfolio.ts`.
3. GitHub stats are fetched from the GitHub REST API. Blog posts come from Medium through the `/api/medium` route.
4. Project cards open a modal with screenshots and videos. The resume opens in a modal viewer.

### Tech stack

| Layer | Technologies |
|---|---|
| Framework | Next.js (App Router), React, TypeScript |
| Styling & motion | Tailwind CSS, framer-motion |
| 3D / graphics | Three.js |
| Icons | lucide-react, react-icons |
| Data | GitHub REST API, Medium RSS |
| Hosting | Vercel (custom domain) |

### Algorithms

| Algorithm | Purpose |
|---|---|
| **Particle system** (Three.js buffer geometry) | Animated galaxy and particle background |
| **Intersection-based reveal** | Animates sections as they scroll into view |

No machine-learning model is used.
<!-- ARCH-OVERVIEW:END -->

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
