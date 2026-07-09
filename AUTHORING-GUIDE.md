# Lesson Authoring Guide (for consistency across the course)

Every lesson is a **self-contained HTML file** in `lessons/`, named `NNNN-slug.html`. All lessons share the
same skeleton so the course reads as one studio. **When writing a new lesson, copy the structure of
`lessons/0001-meaningful-names.html` exactly** and only change the content.

## Hard rules
- Use **only** CSS classes that exist in `assets/styles.css`. Do not invent classes or add `<style>` blocks
  except for genuinely lesson-specific layout (rare — L1 needs none).
- Link `../assets/styles.css` and `<script defer src="../assets/widgets.js"></script>` in the `<head>`.
- Full HTML document: `<!DOCTYPE html> … <html lang="en"> … </html>`.
- All examples in **JavaScript** (TypeScript only in L9). Keep snippets tiny (≤ ~10 lines).
- In `<pre><code>` blocks, tint tokens with spans: `.k` keyword, `.s` string, `.c` comment, `.n` number,
  `.f` function/name. Escape `<` as `&lt;`, `>` as `&gt;`, `&` as `&amp;`.
- **Ground the content** — the rules come from Robert C. Martin's *Clean Code* and the
  [clean-code-javascript](https://github.com/ryanmcdermott/clean-code-javascript) adaptation. Don't invent rules.

## Required skeleton (in order)
1. `<header class="topbar">` — identical to L1 (brand + nav).
2. `<main class="wrap">`
3. `p.kicker` = `Phase N · {phase name} · L{n}` · `h1.lesson-title` · `p.lesson-sub` · `div.lesson-meta`
   (⏱ time · a note · a `.tag`).
4. `div.callout.mission` — **"Why this lesson"**, tied to the mission (learn to code well from first principles).
5. Numbered `h2` sections (`<span class="num">N</span>Title`). Each core idea gets a **`.compare` before/after**
   (`.before`/`.after` figures) — this is the heart of the course.
6. **One interactive widget** beyond the quiz — a `.faultfinder` (smell → why → cleaner) fits most lessons;
   `.checklist-widget`, `details.panel` (try-then-reveal), or `.steps` also work.
7. A **`.quiz`** section — exactly **3 questions**, attribute-driven (`button.opt` + `data-correct` +
   per-option `data-feedback`). **Every option must be the same length** so layout gives no clue.
8. A **`.task`** box — a small hands-on exercise the learner pastes back to the tutor. Tie the "→ paste it back"
   line in.
9. `div.recap` — "What you can now say", 3–5 `<li>`.
10. `div.sourcebox` — the single best primary source (Clean Code chapter + a free link).
11. `div.ask-teacher` — remind them the agent is their tutor.
12. `div.crosslinks` — links into `../reference/glossary.html#anchor` for the terms used.
13. `h2#refs` References — numbered, `<li id="rN">`, matching any `.cite` superscripts used.
14. `nav.lesson-nav` — prev + next (see each lesson's brief for the exact hrefs/titles).
15. `p.pagefoot`.

## Pedagogy
- **Braid concept + clean practice.** The learner has *dabbled but nothing stuck* and wants general
  foundations. Teach the programming primitive and its clean-code habit together. Assume very little; define
  terms on first use; keep working-memory load low.
- Short. One tangible win. Beautiful and calm — think Tufte.
- Cite claims back to the book/adaptation with `.cite` superscripts where natural.

## Valid glossary anchors (link these where used)
clean-code · refactor · technical-debt · meaningful-name · magic-number · variable · scope · immutable ·
function · do-one-thing · level-of-abstraction · side-effect · pure-function · command-query-separation ·
flag-argument · dry · object · data-structure · law-of-demeter · exception · fail-fast · type · unit-test ·
tdd · first · single-responsibility · cohesion · coupling · code-smell

## Phase / lesson map (for nav + kicker)
- Phase 1 · Code Is for Humans — L1 names, L2 values-variables-types, L3 formatting
- Phase 2 · Functions — L4 do-one-thing, L5 arguments-side-effects, L6 comments
- Phase 3 · Data, Errors & Types — L7 objects-and-data, L8 error-handling, L9 typescript-intent
- Phase 4 · Confidence — L10 unit-tests-tdd, L11 classes
- Phase 5 · Putting It Together — L12 code-smells-refactoring, L13 simple-design
