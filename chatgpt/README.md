# ChatGPT directory listing

The listing copy is in `plugin.json`. The ZIP source includes the plugin
manifest, the production MCP connection and two 512 × 512 PNG assets.

Build the submission ZIP from this folder so the two manifests are at its root.

```sh
cd chatgpt
zip /tmp/launchbrightly-chatgpt.zip plugin.json mcp.json assets/icon.png assets/logo.png
unzip -t /tmp/launchbrightly-chatgpt.zip
```
