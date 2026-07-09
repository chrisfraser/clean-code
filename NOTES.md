# Working Notes

## The learner
- Employee of the user (the user set up this course; the learner will work with Claude directly).
- "Reasonably good technically" but **no programming background**; has *dabbled* — a tutorial or two,
  a few basics, nothing stuck.
- Mission is **general foundations**, not a specific product — so favour transferable understanding
  over shipping-a-feature pragmatism.

## Teaching approach (decided)
- **Braid concept + clean practice.** Don't teach "how to code" then "how to code cleanly" separately.
  Teach the primitive and its clean-code habit together, so good habits form on first contact.
- Language: **JavaScript** first; introduce **TypeScript** when types clarify intent.
- Keep every lesson to **one tangible win**, small enough for working memory.
- Learner works with Claude → each lesson ends with a **hands-on task the learner pastes back for feedback**
  (tight, live feedback loop), *plus* a self-contained in-page quiz for retrieval practice.

## Style / build conventions  (mirrors the sibling ../dad-mod course)
- **Course home**: `index.html` — hero + mission + lessons grouped into **phases** (phase-head, lesson-card,
  status-pill) + a "feature" card for the reference. Update the card when a lesson's status changes.
- Shared stylesheet: `assets/styles.css` — every page links it. Warm-paper, indigo "editor" palette,
  green/red for clean-vs-dirty code, prints clean. Use ONLY classes defined there.
- Shared widgets: `assets/widgets.js` (attribute-driven, `defer`-loaded). Global `CleanCode`. Widgets:
  `.quiz` (`button.opt`+`data-correct`+`data-feedback`), `.faultfinder` (smell→why→cleaner),
  `.checklist-widget`, range helper. Reuse; don't re-implement.
- Before/after code uses `.compare` with `.before` / `.after` figures + `.difflabel`. Tint code tokens with
  `.k/.s/.c/.n/.f` spans. Escape `<`,`>`,`&` in `<pre>`.
- **Authoring a lesson**: follow `AUTHORING-GUIDE.md` and copy `lessons/0001-meaningful-names.html` exactly.
- Reference: `reference/glossary.html` (anchored terms) + `reference/checklist.html` ("The Clean Code Card").
- Quiz answers: keep all options the **same length** so formatting gives no clue to the answer.

## Open questions to revisit
- Learner's name (personalise lessons once known).
- Whether a real company codebase will eventually become the target (would sharpen the mission).
- Pace / cadence expectations.
