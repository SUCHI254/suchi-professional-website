# suchi-professional-website
Official corporate website for Suchi Professional &amp; Technical Services.

## Deploy to Cloudflare Workers

This is a static site. The root `index.html` is served as a Worker Static Asset, so no build command or output directory is needed.

In the Cloudflare Git integration, use `/` as the root directory, leave the build command and build output directory empty, and set the deploy command to `npx wrangler deploy`. The `wrangler.jsonc` file defines the Worker and serves files from the repository root. Keep private files, credentials, and internal documents out of that directory because its contents are published as site assets.
