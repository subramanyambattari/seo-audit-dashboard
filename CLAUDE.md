# CLAUDE.md

Project instructions and conventions for AI coding assistants working on this repository.

## Project Overview

**SEO Audit Dashboard (with de-AI pass)** — Capstone project for the FlyRank Frontend AI Engineering track (Direction FE2).

The application will analyze web pages/content for technical and on-page SEO health and provide an interactive "de-AI" editorial pass to make AI-assisted copy read naturally and clearly.

## Planned Tech Stack

- **Runtime & Package Manager**: Node.js (LTS) + npm
- **Framework**: React + TypeScript (Vite or Next.js, to be scaffolded in FE-04)
- **Styling**: Tailwind CSS
- **Linting & Formatting**: ESLint + Prettier
- **Testing**: Vitest + React Testing Library (unit/component) and Playwright (end-to-end)

## Repository Status

- **Phase 1 (FE-01)**: Environment, Git history, and documentation setup only (no application code yet).
- **Upcoming**: `SPEC.md` definition (FE-02) and application skeleton (FE-04).

## Coding & Architecture Conventions

1. **TypeScript**: Use strict mode; avoid `any` and prefer explicit domain interfaces for audit results and recommendations.
2. **Components**: Keep UI components small, composable, and single-purpose. Separate pure SEO/text-analysis helpers from React presentation components.
3. **Accessibility (a11y)**: Use semantic HTML landmarks (`main`, `nav`, `section`), accessible labels, keyboard-navigable controls, and WCAG AA contrast.
4. **Error Handling**: Surface clear, actionable UI states for loading, empty results, and API/validation errors.
5. **Security**: Never commit `.env` files, API keys, or secrets.

## Git & Commit Conventions

Follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

- `feat:` — new user-facing feature
- `fix:` — bug fix
- `docs:` — documentation-only changes (`README.md`, `CLAUDE.md`, `SPEC.md`)
- `chore:` — tooling, configuration, dependencies, or repo maintenance
- `refactor:` — code restructuring without behavior change
- `test:` — adding or updating tests

## AI Assistant Workflow

- Read `CLAUDE.md` and `SPEC.md` (once created) before proposing structural changes.
- Keep diffs minimal and reviewable; do not add unrequested dependencies.
- After modifying logic or configuration, run relevant checks (`lint`, `typecheck`, `test`) before committing.
