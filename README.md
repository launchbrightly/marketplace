# Marketplace Listings

Collateral for LaunchBrightly listings in third-party app marketplaces — logos,
screenshots, app manifests and translation strings used when submitting to (and
re-submitting to) each marketplace's review process.

One subfolder per marketplace:

```
marketplace/
├── chatgpt/             listing copy, icons and ChatGPT ZIP source
├── claude/              MCP connector listing, plugin bundle and carousel assets
└── zendesk/
    ├── manifest.json
    ├── assets/          logo.png, logo-small.png, screenshot-*.png
    └── translations/    en.json
```

## This folder is not part of the website

Nothing here is built, rendered or deployed:

- It is **not** in `content/`, so it produces no routes and no `sitemap.xml`
  entries (`server/routes/sitemap.xml.ts` queries every doc under `content/`).
- It is **not** in `public/`, so it is not copied into `.output/public` and never
  reaches S3 or CloudFront. These assets are uploaded to each marketplace by
  hand, not served from launchbrightly.com.
- The folder name does not collide with any directory Nuxt scans, so
  `npm run generate` ignores it entirely.

It is also listed in `.prettierignore` so the JSON files keep whatever formatting
the marketplace expects.

## Claude submissions

Submit the server as an MCP connector. Use `claude/connector-submission.txt`
for portal fields and `claude/carousel-prompts.txt` for the three customer-facing
prompts. Recapture the existing staging QA previews with those prompts before
upload, with one PNG of the interactive response per prompt.
[Claude connector submission](https://claude.com/docs/connectors/building/submission)

Submit `claude/` separately as a plugin bundle from the same Claude organization,
then pair both listings. The portal reads the bundle metadata from
`claude/.claude-plugin/plugin.json`. Both submissions use the same MCP server
URL. The bundle needs a LaunchBrightly-approved license and a public source
repository before the listing goes live.
[Claude plugin submission](https://claude.com/docs/plugins/submit)

## Adding another marketplace

Create a sibling folder (`marketplace/intercom/`, `marketplace/slack/`, …) and
follow whatever layout that marketplace's tooling expects.

## A note on drift

`manifest.json` and `translations/en.json` are app files, not marketing material.
If the live app source ever moves to its own repo, the copies here become a
snapshot and can go stale — check them against the app source before submitting.
