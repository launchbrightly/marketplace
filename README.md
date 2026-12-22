# Marketplace Listings

Collateral for LaunchBrightly listings in third-party app marketplaces: logos,
screenshots, app manifests and listing copy used when submitting (and
re-submitting) to each marketplace's review process. Nothing here is built or
deployed. These files are uploaded to each marketplace by hand.

One folder per marketplace:

```
chatgpt/             listing copy, icons and ChatGPT ZIP source
claude/              MCP connector listing, plugin bundle and carousel prompts
zendesk/
├── manifest.json
├── assets/          logo.png, logo-small.png, screenshot-*.png
└── translations/    en.json
```

## Claude submissions

Submit the server as an MCP connector. Use `claude/connector-submission.txt`
for the portal fields and `claude/carousel-prompts.txt` for the three
customer-facing prompts, with one PNG of the interactive response per prompt.
[Claude connector submission](https://claude.com/docs/connectors/building/submission)

Submit `claude/` separately as a plugin bundle from the same Claude organization,
then pair both listings. The portal reads the bundle metadata from
`claude/.claude-plugin/plugin.json`. Both submissions use the same MCP server
URL. The bundle is MIT licensed and published from this public repository.
[Claude plugin submission](https://claude.com/docs/plugins/submit)

## Adding another marketplace

Create a sibling folder at the repo root (`confluence/`, `intercom/`, …) and
follow whatever layout that marketplace's tooling expects.

## License

MIT. See [LICENSE](LICENSE).
