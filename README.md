# @cuongtran001/mcp-facebook

An MCP server for [facebook.com](https://www.facebook.com/), built with [mcp-anything](https://github.com/cuongtranba/mcp-anything). It works through **your own logged-in browser session**, in your installed Chrome.

> ⚠️ Automating a website with your own account may break its terms of service and can get your account restricted. This is a personal, local tool: it acts as you at human speed and stops at the first security challenge. Your cookies never leave your machine.

## Requirements

- [Bun](https://bun.sh) ≥ 1.5
- Google Chrome, or another Chromium-based browser (tools use it on a separate empty profile, never your own)
- Only to change the tools: [agent-browser](https://github.com/vercel-labs/agent-browser) ≥ 0.37 (`npm i -g agent-browser`)

## Install

Until this package is on npm, run it from GitHub with bun:

```sh
claude mcp add mcp-facebook -- bunx github:cuongtranba/mcp-facebook serve   # Claude Code; other clients: command "bunx", args ["github:cuongtranba/mcp-facebook", "serve"]
bunx github:cuongtranba/mcp-facebook login                                 # log in once; --from dia|chrome reuses a browser you are signed in to
bunx github:cuongtranba/mcp-facebook eval                                  # prove the tools work on your account (--writes also posts and cleans up)
bunx github:cuongtranba/mcp-facebook doctor                                # check Chrome, the keychain and saved state
```

Once it is published as `@cuongtran001/mcp-facebook`, `bunx @cuongtran001/mcp-facebook install --client claude-code` (or `claude-desktop`, `cursor`, `print`) adds it for you.

### Over HTTP

To run one server that several clients share, serve it over MCP Streamable HTTP (protocol 2026-07-28, older clients too) and sign clients in with OAuth:

```sh
bunx github:cuongtranba/mcp-facebook serve --http --port 7342
claude mcp add --transport http mcp-facebook http://127.0.0.1:7342/mcp
```

The first time a client connects, your browser shows a consent page: press **Allow**. If you are not logged in to Facebook yet, a browser window opens at its login page; log in there, and you go back to the client. A client that asked only for `read` is asked again for `write` the first time it posts or deletes. `bunx github:cuongtranba/mcp-facebook clients` lists approved clients; `clients revoke all` ends their access. The server listens on 127.0.0.1 only and refuses web pages from other origins.

### As one executable

From a checkout, build a single file that runs without Bun and starts faster:

```sh
bun install && bun run compile
./dist/mcp-facebook install --client claude-code   # or claude-desktop, cursor, print
```

It runs only on the kind of machine you built it on. On macOS, choose **Always Allow** when the keychain asks about it.

## Tools

| Tool | Effect | What it does |
| --- | --- | --- |
| `facebook_search_groups` | read | Search groups by name or topic: id, name, address, privacy, members and posts per day. |
| `facebook_search_posts` | read | Search posts across Facebook (public posts, pages and groups), most relevant or newest first, optionally from one year. |
| `facebook_search_group_posts` | read | Search the posts inside one group, optionally from one year. |
| `facebook_list_group_posts` | read | The newest posts of one group. |
| `facebook_read_post` | read | One post in full with its comments and replies. |
| `facebook_list_my_posts` | read | The most recent posts on your profile timeline, with ids and text. |
| `facebook_create_post` | write | A text post on your profile with the audience **Only me**. It refuses to post if Facebook does not show that audience. |
| `facebook_delete_post` | destructive | Move one of your profile posts to Facebook's trash. |

### Deep search

One search call reads up to 50 posts with their full text, date, address and counts, and leaves out ads. To go deeper, ask your agent to:

1. find groups with `facebook_search_groups`,
2. search each one with `facebook_search_group_posts`, with several wordings and one `year` at a time,
3. search the rest of Facebook with `facebook_search_posts`,
4. open the promising posts with `facebook_read_post`, because the answer is often in the comments.

Posts in private groups are visible only if you are a member. Facebook decides which results and comments it shows, so a search is never guaranteed to be complete.

Login required (`login --from dia|chrome` reuses a browser you are signed in to). Facebook is the strictest of these sites: limits are 6 s between calls, 60 calls and 5 writes an hour, and any checkpoint stops every call until you clear it in a browser window.

This package replaces the Facebook manifest bundled in mcp-anything 0.1.0. Your saved Facebook login (`~/.mcp-anything`) carries over.

## Development

This repository is a site package: `manifest.json` describes the site and mcp-anything does the rest. See [AGENTS.md](AGENTS.md).

## License

Apache-2.0
