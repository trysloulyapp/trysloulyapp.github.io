@AGENTS.md

# tryslouly.app

Slouly's website: the landing page and the legal pages. Its own git repo inside the ai-kata workspace (`~/dev/aikata/web/`). Rules for every agent are in `../../CLAUDE.md`.

## Working here

1. Next.js with yarn: `yarn dev` serves it locally. To check a change, run `yarn install --frozen-lockfile` and `yarn build`; the rendered pages land in `.next/server/app/*.html`.
2. Commit straight to `main`, no branches. Pushing `main` deploys through GitHub Actions (`.github/workflows/nextjs.yml`), so I push.
3. The legal pages (`app/privacy`, `app/terms`, `app/support`) follow `../../docs/agents/privacy-and-legal.md`: what the app sends off the device, the policy and the App Store privacy label change together. Vibely's site started from the same text, so a legal wording fix here usually belongs there too.
