---
name: fiddle-design-handoff
description: Bring designers' work from Fiddle into this codebase. Use when the user asks to pull, apply or implement changes made in Fiddle, to address Fiddle comments or feedback on components, or mentions a Fiddle project, frame or link (fiddle.is).
---

# Fiddle design handoff

Fiddle is where designers work on this codebase's UI. A project is a canvas of frames; each frame renders one component story from the codebase. When a designer changes a frame, Fiddle's agent edits the code on Fiddle's side. Designers also leave comments on frames.

The Fiddle MCP server's tools do the work. If they are missing or answer that you need to sign in, tell the user to connect Fiddle (`/mcp` in Claude Code, `codex mcp login fiddle` in Codex) and stop.

## Find the project

1. `list_projects`. Match the workspace to this repository (its name or GitHub remote). If several projects fit, ask which, naming them.
2. `get_project` for its frames. A frame has a name ("Components/Button / Primary"), its story id, the component file and links. A Fiddle link the user pasted carries the frame id in `frame=` or `shape-id=`.

## Apply a frame's changes

1. `get_frame_changes` for the frame. It returns `patchUrl`, `notes`, `files` (what changed) and `leftOut` (what Fiddle kept out of the patch). When `status` is `unchanged`, the frame has nothing to bring over: say so.
2. Download the patch: `curl -sSL --fail-with-body '<patchUrl>' -o fiddle.patch`. Don't write it out from `patch`, which only repeats its text changes for reading.
3. Apply it (`git apply`; `git apply --3way` when the checkout has moved on), then read `notes` and adapt the change to this codebase rather than keeping it as written: Fiddle's agent wrote it against a live preview. `notes` also says what Fiddle took out, anything it left behind (such as AI controls whose state no longer changes), and the edits the designer made on the preview but hasn't applied: apply those on top, in order. A frame can have only such edits and no patch.
4. Run the project's type checks and the tests for the touched components.
5. `get_frame_preview` shows the frame as Fiddle renders it. Compare it with the result locally (the component's story) when the change is visual.
6. Tell the user what changed, file by file, what you adapted to fit the codebase, and anything you left out.

## Act on comments

1. `list_comments` (open threads by default; with `frameId`, only that frame's). Each thread has the frame it's on and the comments.
2. Make the change in code. Where the feedback is unclear, ask the user rather than guess.
3. After the user has the change, `reply_to_comment` saying what you changed, then `resolve_comment`. Both post as the user: confirm with the user before posting.
4. To raise something yourself, `create_comment` starts a thread on a frame. Both comment tools take `mention`, people from the project's organization by email or name, who are notified.

## Share

- `create_review_link` gives a review link for one frame. 'organization' links open only for members; ask before making a 'public' one.
- `open_pull_request` opens a pull request from Fiddle's side for a frame's changes; follow it with `get_pull_request`. Use it only when the user wants the pull request made from Fiddle rather than from this checkout.
- To show a frame in a pull request, issue or message, `share_frame_preview` uploads its picture and returns Markdown to embed. The link opens for anyone who has it, so use it only where the user wants the picture shown. Never commit screenshots to the repository.
