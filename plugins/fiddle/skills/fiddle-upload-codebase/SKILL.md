---
name: fiddle-upload-codebase
description: Upload this repository to Fiddle as a new workspace so designers can work on its components. Use when the user asks to add, connect, import or upload this codebase or repo to Fiddle.
---

# Upload a codebase to Fiddle

1. Make sure you're at the repository root (`git rev-parse --show-toplevel`) and note the branch (`git branch --show-current`).
2. Call `start_codebase_upload` with the branch. If the user belongs to several organizations (see `list_projects`) and hasn't said which, ask, then give it that organization's `organizationId`.
3. Run the `command` it returns from the repository root, exactly as given. It holds a one-hour upload grant: don't print or repeat it. It zips the files git would commit (tracked ones, and untracked ones `.gitignore` doesn't exclude), leaving out `.env` files, keys, dependencies and caches, and uploads them. Untracked files that git doesn't ignore are uploaded too: if `git status` shows private ones, tell the user before uploading.
4. Report only whether the upload succeeded or failed, with the error if it failed. On success, Fiddle prepares the workspace; it appears in `list_projects` once it's ready. If the grant expired, call `start_codebase_upload` again.
