# Spronta MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-spronta-mcp-ee91a4c3/badge.svg)](https://www.tensorblock.co/mcp/servers/github-spronta-mcp-ee91a4c3)

[Spronta](https://www.spronta.com/) is the site builder platform that works inside your coding agents. Describe a page, edit the site files and CMS content together, then review a private preview before you publish. Spronta hosts the site and tracks what visitors do after launch.

[Connect your coding agent](https://www.spronta.com/docs/connect-mcp/) · [Explore the tools](https://www.spronta.com/docs/mcp-reference/) · [Watch a walkthrough](https://www.youtube.com/watch?v=QObc6EY96ag)

## Connect

Add `https://app.spronta.com/mcp` as a remote Streamable HTTP server. Sign in to Spronta when your client opens the OAuth prompt. Select the workspace and site you want to use.

For Codex, run

```sh
codex mcp add spronta --url https://app.spronta.com/mcp
codex mcp login spronta
```

For clients that use an `mcpServers` configuration, add

```json
{
  "mcpServers": {
    "spronta": {
      "url": "https://app.spronta.com/mcp"
    }
  }
}
```

## Try it on your site

1. “Read the homepage and our latest release notes. Draft a launch page using our existing styles.”
2. “Show me a private preview on desktop and mobile. Keep the live site unchanged.”
3. “Check the signup form and show me the changes for review.”

Once you approve the changes, follow your workspace’s [release process](https://www.spronta.com/docs/releases/). After launch, ask which pages led visitors to sign up or check for broken links and missing metadata.

## Existing installations

The [registry manifest](server.json) points to the hosted website builder. Switching from the older image server requires the remote URL and a Spronta sign-in. If you already use the name `spronta` for images, give the hosted connection a separate name such as `spronta-sites`.

The [legacy Image CDN instructions](IMAGE-CDN.md), npm package `@spronta/mcp` and source in `src/` are for the standalone image tools. The hosted builder runs on Spronta and requires no npm install.
