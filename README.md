# home

Source of [lightsail.network](https://lightsail.network/), the Lightsail Network homepage.

Everything under `public/` is served as-is; there is no build step.

- `public/index.html`: the homepage.
- `public/.well-known/stellar.toml`: the [SEP-1](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0001.md) file describing the organization and its validators.
- `public/_headers`: response headers (security headers for every path; CORS and `text/plain` for `stellar.toml`).
- `wrangler.jsonc`: deploys `public/` as static assets on Cloudflare Workers.

Run locally with `npx wrangler dev`.
