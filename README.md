# Mogenet Ventures

A lightweight, responsive, dependency-free website presenting the independent investment thesis and founder partnership approach.

## Local preview

From the repository root, run:

```sh
python3 -m http.server 8000 --directory docs
```

Open http://localhost:8000.

## Deploy

### Cloudflare Workers Static Assets (recommended)

In Cloudflare's Workers & Pages dashboard, create a Worker from the GitHub repository, using the included `wrangler.jsonc`. With Workers Builds, select `main` as the production branch, leave the build command empty and use `npx wrangler deploy` as the deploy command. Attach `mogenet.ventures` as a custom domain after deployment. Static assets are served directly from `docs/`; no Worker script is needed.

Alternatively, from a locally authenticated Cloudflare CLI session, run `npx wrangler deploy`.

### Cloudflare Pages

Import the repository, choose no framework, leave the build command empty and set the output directory to `docs`.

### GitHub Pages

In repository Settings → Pages, select Deploy from a branch, `main`, and `/docs`. Configure the custom domain separately.

## Editorial review before launch

- Confirm the final public email address (the first version uses the existing personal address).
- Approve the positioning, thesis and founder details.
- Add portfolio companies only after confirming they can be publicly disclosed.
- Confirm company identity and any required public website disclosures before launch; this draft does not represent a regulated fund or solicit LP investment.
