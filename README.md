# muse-fit-kit

**A backup system for AI avatars that change outfits (or costumes, or looks) over time.**

If your agent's avatar gets edited repeatedly — daily outfits, seasonal looks,
event costumes — each edit quietly invents a little. Nobody notices the extra
spike, the second fin, the slowly changing eyes… until one day it's a different
character. This kit is the system that caught that drift and prevents it.

Steal the structure. It is tool-agnostic: any image model, any agent, any
storage you like.

## The system in five rules

1. **One locked reference.** Pick the approved version of your character and
   freeze it. Every edit starts from that reference image — *never* from the
   previous edit. Chained edits are how drift happens.
2. **A fixed-feature list.** Write down what must never change (counts, shapes,
   colours, proportions) and what counts as a drift marker. Check every draft
   against the list before it ships. See `FEATURES-template.md`.
2b. **A reference card.** Combine the locked image, the must-never-change
   list and the drift markers into ONE image per character, so the check
   takes a glance instead of opening three files. See `REFERENCE-CARD.md`.
3. **One zip per version.** A storage folder holds the current images loose
   (visible at a glance) plus one zip per version: that version's images, a
   `DETAILS.md`, and the exact `PROMPT.md` used to make it. Versions are
   added, never overwritten; rejected ones are marked, not deleted.
4. **Fire-drill your prompts.** Periodically regenerate the character from
   the prompt text alone, with no reference image. Compare side by side.
   Whatever the text-only rebuild gets wrong, fold back into the prompt.
   See `FIRE-DRILL.md`.
5. **Restore is a file swap, not a rebuild.** Keep the files, so going back
   is exact — pixel-for-pixel — not a fresh generation that lands "close".

## Layout

```
README.md               ← this file
SYSTEM.md               ← the full rules and workflow
FEATURES-template.md    ← blank fixed-feature checklist to copy per character
REFERENCE-CARD.md       ← how to build the one-glance check card per character
FIRE-DRILL.md           ← how to test that your prompts can rebuild the character
VERSIONS.md             ← the version log (append-only)
versions/
  _template/
    DETAILS.md          ← blank per-version details
    PROMPT.md           ← blank per-version prompt
  v-<character>-<date>/ ← one folder (text) + one zip (images) per version
```

Text lives in git where it's diffable and linkable; images live wherever you
keep files (Drive, S3, the same repo if your host allows binaries). Each
version row in `VERSIONS.md` links to its image zip.

## Why two characters taught us this

The reference implementation runs two characters: a daily-outfit character
(reference-locked, checklist-verified) and an on-demand character whose
costume swaps are temporary — swap in, enjoy, restore the original suit from
the saved files afterwards. Same kit, two tempos.

## License

MIT. Take it, adapt it, ship your own.
