# React Basics: Bug Tracker

A hands-on learning project for the core concepts of **React** with **TypeScript**. You build one app, a **Bug Tracker**, and each concept adds one feature to it.

The code is not generated up front. You write it yourself, step by step, guided by an AI agent that explains each concept, reviews your code and helps you test it.

## Who is this for?

QA Automation engineers who are new to web development:

- you know another programming language (for example **Java**),
- you have **no experience with JavaScript, TypeScript or React**,
- you already know testing concepts (JUnit, Selenium, Page Object Model), and this project builds on them.

## How learning works

Each module covers **one concept** and follows the same cycle:

1. **Explain**: what the concept is, with an analogy from Java.
2. **Example**: a minimal snippet.
3. **Implement**: you add the feature to the Bug Tracker.
4. **Review**: the agent reviews your code.
5. **Test**: you write at least one test.
6. **Commit**: save your progress and tick the module below.

The rules the AI agent follows are in [AGENTS.md](AGENTS.md). The full requirements and curriculum, in Romanian, are in [docs/requirements.md](docs/requirements.md).

## Prerequisites

- [Node.js](https://nodejs.org/) LTS (includes npm)
- [Git](https://git-scm.com/)
- An editor: VS Code or Cursor
- An AI coding agent: Claude Code, GitHub Copilot or similar

## Getting started

> The project is created in **module 0**, together with the agent. The commands below work after that module.

```bash
npm install        # install dependencies
npm run dev        # start the app at http://localhost:5173
```

### Scripts

| Command | Description |
| ------- | ----------- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check and build for production |
| `npm run lint` | Run ESLint |
| `npm test` | Run unit and component tests (Vitest + React Testing Library) |
| `npm run test:e2e` | Run end-to-end tests (Playwright) |
| `npm run api` | Start the mock API (json-server, from module 7) |

## Tech stack

Vite · React · TypeScript · React Router · Vitest · React Testing Library · Playwright · json-server · ESLint · Prettier

## Project structure (planned)

```
docs/requirements.md   # requirements and curriculum (Romanian)
src/
  api/                 # mock API calls
  components/          # reusable components + their tests
  context/             # React contexts
  hooks/               # custom hooks
  pages/               # route-level pages
  types/               # shared TypeScript types
e2e/                   # Playwright tests and Page Objects
```

## Roadmap

Tick a module when it meets the Definition of Done in [docs/requirements.md](docs/requirements.md#7-criterii-de-acceptare-pentru-fiecare-modul).

- [ ] **0.** Environment & tooling + JavaScript/TypeScript essentials for Java developers
- [ ] **1.** Components & JSX
- [ ] **2.** Props, typing props, `children`
- [ ] **3.** Conditional rendering & lists (`key`)
- [ ] **4.** Events & `useState`, immutability
- [ ] **5.** Controlled forms
- [ ] **6.** Lifting state up & composition
- [ ] **7.** `useEffect` & data fetching
- [ ] **8.** `useRef`
- [ ] **9.** Custom hooks
- [ ] **10.** Context (`useContext`)
- [ ] **11.** `useReducer`
- [ ] **12.** Routing (React Router)
- [ ] **13.** Performance: `useMemo`, `useCallback`, `React.memo`
- [ ] **14.** Error boundaries, `Suspense`, `lazy`
- [ ] **15.** End-to-end testing with Playwright
- [ ] **16.** Build & deploy

## AI agent instructions

| File | Purpose |
| ---- | ------- |
| [AGENTS.md](AGENTS.md) | Single source of truth for all conventions and teaching rules |
| [CLAUDE.md](CLAUDE.md) | Points Claude Code to `AGENTS.md` |
| [.github/copilot-instructions.md](.github/copilot-instructions.md) | Points GitHub Copilot to `AGENTS.md` |

## Resources

- [react.dev](https://react.dev/learn): the official React docs
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [TypeScript for Java/C# programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-oop.html)
- [Vite](https://vite.dev/guide/)
- [Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Vitest](https://vitest.dev/guide/)
- [Playwright](https://playwright.dev/docs/intro)
- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
