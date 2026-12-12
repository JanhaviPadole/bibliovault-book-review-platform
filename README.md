# BiblioVault

BiblioVault is a book review platform for discovering books, sharing reviews, and keeping track of what you've read.

**Live site:** [https://bibliovault-book-review-platform.vercel.app](https://bibliovault-book-review-platform.vercel.app)

> **Project status:** Early development. The repository currently contains the base Next.js application scaffold, and the deployed site shows the starter placeholder page. Book review features will be added in upcoming iterations (see [Roadmap](#roadmap)).

## Tech Stack

| Area        | Technology                                                              |
| ----------- | ----------------------------------------------------------------------- |
| Framework   | [Next.js 16](https://nextjs.org) (App Router, Turbopack)                |
| UI library  | [React 19](https://react.dev)                                           |
| Language    | [TypeScript](https://www.typescriptlang.org)                            |
| Styling     | [Tailwind CSS v4](https://tailwindcss.com), `tw-animate-css`            |
| Components  | [shadcn/ui](https://ui.shadcn.com) on [Base UI](https://base-ui.com)    |
| Icons       | [Lucide](https://lucide.dev)                                            |
| Analytics   | [Vercel Analytics](https://vercel.com/analytics)                        |
| Hosting     | [Vercel](https://vercel.com)                                            |
| Package mgr | [pnpm](https://pnpm.io)                                                 |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org) 20 or later
- [pnpm](https://pnpm.io/installation)

### Installation

```bash
git clone https://github.com/JanhaviPadole/bibliovault-book-review-platform.git
cd bibliovault-book-review-platform
pnpm install
```

### Development

```bash
pnpm dev
```

Then open [http://localhost:3000](http://localhost:3000) in your browser. The page reloads automatically as you edit files.

### Production Build

```bash
pnpm build
pnpm start
```

## Available Scripts

| Command      | Description                              |
| ------------ | ---------------------------------------- |
| `pnpm dev`   | Start the development server             |
| `pnpm build` | Create an optimized production build     |
| `pnpm start` | Serve the production build               |

## Project Structure

```
.
├── app/
│   ├── globals.css      # Tailwind CSS and design tokens
│   ├── layout.tsx       # Root layout, metadata, and analytics
│   └── page.tsx         # Home page
├── components/
│   └── ui/              # shadcn/ui components
├── lib/
│   └── utils.ts         # Shared helpers (e.g. `cn` class merging)
├── public/              # Static assets and icons
├── components.json      # shadcn/ui configuration
├── next.config.mjs      # Next.js configuration
└── package.json
```

## Roadmap

These features are planned and not built yet:

- [ ] Browse and search a catalog of books
- [ ] Book detail pages with ratings and reviews
- [ ] User accounts with sign up and sign in
- [ ] Write, edit, and delete reviews
- [ ] Personal reading lists (want to read, reading, read)
- [ ] Persistent database storage

## Deployment

The project is deployed on Vercel. Every push to `main` triggers a production deployment to
[bibliovault-book-review-platform.vercel.app](https://bibliovault-book-review-platform.vercel.app),
and pull requests get their own preview deployments.

## Contributing

1. Create a feature branch: `git checkout -b feature/my-feature`
2. Commit your changes: `git commit -m "Add my feature"`
3. Push the branch: `git push origin feature/my-feature`
4. Open a pull request against `main`
