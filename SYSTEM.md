# The system, in full

## The problem

Repeated image edits drift. Each generation re-interprets the character and
adds small inventions. Individually they're invisible; compounded over weeks
they replace the character. The failure is silent — every individual image
looks "fine" — so you only catch it by comparing against the *original*, not
against yesterday.

## The workflow

### Daily / repeated edits
1. Start from the locked reference image. Always. No exceptions for "just
   this once" — that exception is the drift vector.
2. State the fixed features in the edit request itself (paste the list).
3. Before publishing, check the draft against the character's reference
   card, then feature by feature: counts (horns,
   fins, stripes), proportions, eyes, and the drift markers you wrote down.
   Regenerate on any miss; don't publish and fix tomorrow.
4. File the result as a new version (below).

### On-demand swaps
Temporary looks are fine — encouraged, even — as long as the default look is
stored as files and restores exactly. Swap in, enjoy, swap back. The restore
must never be a regeneration.

### Adding a version
1. Create `versions/v-<character>-<YYYY-MM-DD>/` with the version's images.
2. Fill in `DETAILS.md` (status, what it is, source, rules) and `PROMPT.md`
   (the exact prompt, or an honest reconstruction prompt labelled as such).
3. Zip the folder; put the zip with the others in your file storage.
4. Add a row to `VERSIONS.md`. Never edit or delete an old row; mark
   superseded/rejected instead.
5. If the current look changed, update the loose current image in storage.

### The fire drill (monthly, or after any prompt change)
See `FIRE-DRILL.md`.

## What "good" looks like

- A new agent, given only this repo and the storage folder, can answer:
  what does the character look like, what must never change, what versions
  exist, which are rejected and why, and how to rebuild any of them.
- If every image file were deleted, the prompts alone rebuild the character
  to ~90% — and the drill has proven it, with the gaps written down.
