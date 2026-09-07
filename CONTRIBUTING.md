# Contributing

Pull requests are welcome. This is a living guide — tool details go stale fast, so keep
entries accurate.

## Adding a new tool
1. Pick the right category folder (see root [README.md](README.md)).
2. Create `tool-name.md` using this template:
   ```markdown
   # Tool Name

   **Maker:** ...
   **Link:** https://...

   One-paragraph description.

   ## Key features
   - ...

   ## Pricing
   ...

   ## Best for
   ...

   ---
   _Last verified: YYYY-MM-DD_
   ```
3. Add the tool as a row in that folder's `comparison.md`.
4. Update the root README's category table if you added a category.

## Updating an existing entry
Bump the `_Last verified:_` date whenever you confirm/correct pricing or features.

## Style
- One tool per file. No folder-level `README.md` — use `comparison.md` instead.
- Avoid a file literally named `claude.md` in any folder — it collides with Claude Code's
  project-instructions convention on case-insensitive filesystems. Use `claude-ai.md` etc.
- Keep entries factual and short; this is a reference, not a review.
