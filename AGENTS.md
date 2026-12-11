# AGENTS.md — era-vlvmn-site

Instructions for AI agents (Claude, ChatGPT, Codex and others) that work in this repository for Igor.

## What this repository is

This repository holds the Astro generator of the website «ЭРА-Вольвоман» (`era-volvoman.ru`). The repository holds no content. The build reads cards from the repository `era-vlvmn`, folder `05-content/cards/`. GitHub Actions builds and publishes the site (`.github/workflows/site.yml`).

## Start files

1. Read this file.
2. Read `README.md`: commands, build check S4, modes `closed` and `open`, publication.
3. Read `era-vlvmn/LOG.md` and `era-vlvmn/NEXT.md` for decisions and the current task.
4. Read `site.config.mjs` before you change the mode, the operator or the links.

## Artefacts of the task card `product-dev-task-card`

| Artefact | File |
|---|---|
| Vision, architecture, plan | Repository `era-vlvmn` (ERA-VLVMN-SPC-01, NTS-FAB-REG-01 S1–S8) |
| Session result | `era-vlvmn/NEXT.md` |
| Decisions | `era-vlvmn/LOG.md` |
| Automatic check | Build check S4 (`npm run build` fails on a card error) |
| Customer path protocol | [OPEN] — not made |

## Commands (run in this folder)

```
npm ci            # install dependencies from package-lock.json
npm run build     # build to dist/; fails on an S4 violation
npm run preview   # open dist/ on http://localhost:4321
npm run dev       # development server with reload
```

Note: for a local build, clone `era-vlvmn` next to this folder or set `CARDS_DIR`.

## How to check the result

1. Run `npm run build`.
2. Make sure that the build ends without errors.
3. Run `npm run preview`.
4. Open the main page, one model page, one card page and the card source page.
5. Check each page on a 375 px wide screen.
6. Make sure that each link and button works.

## Branches and pull requests

- Branch from current `main`. Open a pull request. Igor merges.
- Never force-push.
- Each merge to `main` publishes the site.

## Prohibitions

- Never write `CONTENT_TOKEN`, `SITE_DISPATCH_TOKEN` or other secrets in files. The repository is public.
- Never change `mode` in `site.config.mjs` to `open` without Igor's decision. Mode `open` lets search engines index the site.
- Never write card content in this repository. Cards live in `era-vlvmn`.

## Rules from corrections

| Rule | Reason | Date |
|---|---|---|
| — | — | — |

## Session result

At the end of each session, write the session result by section 7 of `product-dev-task-card` in `era-vlvmn/NEXT.md`. The first line is «Задача закончена: да» or «Задача закончена: нет».
