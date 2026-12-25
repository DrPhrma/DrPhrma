# Aadi animated GitHub profile README

Edit only `profile/config.json` for your identity, stack, projects and links. `README.md` and `profile/cards/` are generated.

## Build

- Node.js 20+
- `npm install` (the renderer uses Node built-ins and runs without third-party packages; `sharp`, `simple-icons`, and `subset-font` are optional integrations loaded when present)
- `npm run fetch` (requires `GITHUB_TOKEN` for live GitHub numbers; without it the renderer labels fallback values as sample data)
- `npm run render`
- `npm run preview` and open `http://localhost:4173`

The current local preview includes generated cards in both themes. Nothing is pushed by the local build. The GitHub Actions workflow commits refreshed README/cards when the workflow runs in the repository.

## Notes

The contribution calendar, commits, PRs, issues, stars, repository count, followers and language byte sizes are queried from GitHub GraphQL. GitHub's GraphQL API does not expose an account-wide commit count directly; the `commits` statistic uses the contribution-calendar total. The streak is computed from available contribution days. All unauthenticated/fallback values are explicitly marked sample data.

The uploaded cat photo is kept in `profile/assets/profile-photo.jpg`; its precomputed 40×40 tonal grid is in `profile/assets/portrait.json`, so the renderer can run offline and the asset survives checkout. Live GitHub values are never fabricated: until the workflow fetches them, stats/languages/streak cards show a `SAMPLE DATA` label.
