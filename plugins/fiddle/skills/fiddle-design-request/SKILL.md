---
name: fiddle-design-request
description: Ask Fiddle's design agent to design or change UI on a Fiddle project (a new state, variant, screen or visual change) for designers to review in Fiddle. Use when the user asks to "have Fiddle design", "mock up in Fiddle" or try a design change in Fiddle before it lands in code.
---

# Ask Fiddle for a design

1. Find the project and the frames concerned with `list_projects` and `get_project`. `get_project` also lists images on the canvas (screenshots, references) and the frame each is next to; `get_canvas_image` shows one. If the user wants a new project for this work, `create_project` makes one on a workspace from `list_projects`.
2. `ask_fiddle` with the user's request in their own words, plus anything they told you that Fiddle needs, and the `frameIds` it concerns. Don't reword it into a design brief. Fiddle renders the codebase's real components: to show what something looks like, such as a screen in a given state or a flow with real content, it puts the existing UI on the canvas with mock data, and designs new UI only when that's what the user asked for. When it isn't clear which UI the user means, ask them before sending. It returns a `requestId`.
3. Fiddle works in the background for a few minutes. Call `get_request` about once a minute. Don't wait in a tight loop. Between checks, tell the user it's still working.
4. When `status` is `done`, share Fiddle's replies and the changed frames' links (`design` opens the frame on the canvas, `prototype` opens it on its own). Offer to bring the change into this checkout (see the fiddle-design-handoff skill: `get_frame_changes`).
5. When `status` is `waiting`, Fiddle asked a question, listed in `questions`:
   - `choose-frames`: which of the listed frames to work on. Answer with `answer_fiddle` and `frameIds`.
   - `approve-action`: whether to run an action in a connected app such as Linear. Show the user what it would do and answer with `answer_fiddle` and `approve` only once they decide.

   When the right answer isn't clear from what the user asked, ask them first.
