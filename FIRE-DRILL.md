# The fire drill

**Question it answers:** if the reference image were lost, could the written
prompt alone rebuild the character?

## Procedure
1. Take the character's `PROMPT.md`. Use the prompt text *only* — no input
   image, no reference, no hints.
2. Generate one image.
3. Put it side by side with the locked reference.
4. Score it feature by feature against the fixed-feature list:
   - Features: how many landed exactly?
   - Proportions: what shifted (taller, slimmer, bigger head…)?
   - Markers: did any drift markers appear?
5. Fold every miss back into the prompt as an explicit instruction
   ("SHORT stubby horns, NOT long antlers" beats "small horns").
6. Re-run once with the tightened prompt to confirm it lands closer.
7. Record the drill in the version's DETAILS: date, score, what changed.

## What we learned running it

- A good descriptive prompt gets every *feature* right and the
  *proportions* wrong. Features are words; proportions need numbers and
  negations ("head is about half the total height", "not tall or slim").
- Expect ~85% on the first drill, ~90%+ after tightening. The prompt is the
  spare key, not the front door — the reference image stays the gold
  standard, and the drill exists so the spare key is proven, not assumed.
