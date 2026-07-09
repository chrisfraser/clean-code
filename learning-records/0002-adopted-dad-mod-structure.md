# Redesigned to the dad-mod course structure

The user pointed to a sibling course (`../dad-mod`) whose layout they like and asked for the full course
built in that style. Adopted its whole structure so the two feel like one studio:

- **`index.html` course home** with a hero, a mission callout, and lessons grouped into **phases**
  (phase-head + lesson-cards + status pills), plus a "feature" card for the reference.
- **Shared `assets/styles.css` + `assets/widgets.js`** with the same class system and the same
  attribute-driven widget API (`.quiz` with `button.opt`/`data-correct`/`data-feedback`, `.faultfinder`,
  `.checklist-widget`, range helper). Global renamed `DadMod` → `CleanCode`. Palette swapped to an indigo
  "editor" theme with green/red for clean-vs-dirty code; added a code-specific `.compare` before/after diff.
- **Full lesson anatomy** per `AUTHORING-GUIDE.md`: topbar → header → mission → numbered sections with
  before/after → interactive widget → 3-question quiz → paste-back task → recap → sourcebox → ask-teacher →
  crosslinks → references → lesson-nav → pagefoot. Exemplar = `lessons/0001-meaningful-names.html`.
- **Reference docs**: `reference/glossary.html` (anchored terms) + `reference/checklist.html` ("The Clean
  Code Card", printable). Replaces the earlier bare fragment glossary and the JSON-based quiz.js.

Syllabus fixed at **13 lessons across 5 phases** (see [[MISSION.md]] / `index.html`), covering the salient
Clean Code chapters, each braiding a programming primitive with its clean-code habit.

Deviation worth noting: per the teach glossary rule, terms are added "only once the learner demonstrates
understanding." Here the glossary and card are **pre-populated as reference material** (like dad-mod's), on
the user's instruction to build the whole course now. They function as a target-vocabulary reference, not a
record of demonstrated mastery — revisit if the learner's actual progress should gate them.
