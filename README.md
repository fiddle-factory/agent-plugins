# Fiddle plugin for coding agents

[Fiddle](https://fiddle.is) is where designers work on your codebase's UI: each project is a canvas
of frames, and each frame renders one of your components' stories. This plugin connects your coding
agent to Fiddle, so it can bring designers' changes into your checkout, act on their comments, ask
Fiddle's design agent for a design, and upload a codebase to Fiddle.

It works in Claude Code, Codex and any agent that can add a remote MCP server.

## Install

**Claude Code**

```
/plugin marketplace add fiddle-factory/agent-plugins
/plugin install fiddle@fiddle
```

Then run `/mcp`, choose `fiddle` and sign in.

**Codex**

```
codex plugin marketplace add fiddle-factory/agent-plugins
```

Then install Fiddle from `/plugins` (or the Plugins tab in the app) and sign in with
`codex mcp login fiddle`.

**claude.ai and ChatGPT**: add `https://api.fiddle.is/mcp` as a custom connector.

**Any other agent**: add a streamable-HTTP MCP server at `https://api.fiddle.is/mcp`. The agent
finds the sign-in from the server's OAuth metadata.

## Signing in

The first time your agent uses Fiddle, your browser opens Fiddle's sign-in. You sign in with your
Fiddle account and approve the agent's access. The agent then works as you: it sees the
organizations and projects you can see, and what it writes appears under your name. To disconnect,
remove the plugin or the MCP server from your agent.

## What your agent can do

It can read your projects, frames, canvas images and comments, and see a frame as Fiddle renders
it. It can also:

- download the code changes Fiddle made for a frame and apply them to your checkout
- comment on frames, mention people, reply to comments and resolve them
- create projects and review links
- share a picture of a frame by public link, for a pull request description
- open pull requests from Fiddle
- ask Fiddle's design agent to change a design, and answer its questions
- upload a codebase to one of your organizations

The plugin's skills tell the agent how to combine these:

| Skill                    | Use it to                                                                                    |
| ------------------------ | -------------------------------------------------------------------------------------------- |
| `fiddle-design-handoff`  | bring designers' work into your codebase: apply a frame's changes and act on its comments    |
| `fiddle-design-request`  | have Fiddle's design agent design or change UI, for designers to review in Fiddle            |
| `fiddle-upload-codebase` | upload this repository to Fiddle as a new workspace, so designers can work on its components |

## What an upload sends

`fiddle-upload-codebase` runs `npx @fiddle-factory/mcp upload` in your repository. It zips the
folder and uploads it to Fiddle, which builds a workspace from it for your organization.

The zip holds the files git would commit: the ones you track, and untracked ones that git doesn't
ignore. What your `.gitignore`, `.git/info/exclude` or global git excludes leave out stays on your
machine. The zip also leaves out `.git`, `.env` files (except `.env.example`, `.env.sample` and
`.env.template`) even where `.gitignore` allows them, `*.pem` and `*.key` files, dependencies such
as `node_modules`, and caches and build folders such as `.next`, `.turbo` and `coverage`.

Untracked files that git doesn't ignore are uploaded, so check `git status` before you upload, and
add anything you don't want to share to `.gitignore` or move it out of the folder. In a folder that
isn't a git checkout, everything except that list is uploaded.

## Privacy and terms

Fiddle's [privacy policy](https://fiddle.is/privacy) and [terms of service](https://fiddle.is/terms)
apply to your use of the plugin.

## Support

Open an issue in this repository.

This repository is copied from Fiddle's own repository whenever the plugin changes, so pull
requests here can't be merged. Describe the change in an issue instead.

## License

Copyright 2026 Fiddle Factory Inc. Licensed under the [Apache License, Version 2.0](LICENSE).
