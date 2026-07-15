---
name: skyvale-quiz-flight
description: Turn any 4 quiz questions into a playable 3D dragon-flight learning game (Skyvale) — a single-file, no-build-step WebAudio + Three.js browser game where learners fly through answer gates and breathe fire on the correct banner instead of clicking through a popup quiz. Trigger this whenever someone asks for a quiz game, a gamified training module, an interactive assessment, "make this quiz fun," "the dragon game," an LMS/SCORM microgame, or any request to turn training content / course questions into an engaging playable experience — even if they never say "Skyvale" by name.
---

# Skyvale Quiz Flight

Skyvale is a pre-built, working dragon-flight game. Your job is never to
regenerate the game from scratch — it's to **copy the template and configure
it** with the user's questions. The engine (`index.html` + `three.min.js`) is
finished, playtested, and load-bearing. Treat it as a black box unless the
user explicitly asks you to change game mechanics.

Why template-based: this game has real tuned physics (flight model, fire
range vs. aim-highlight range, ring placement, terrain-clipping avoidance)
that took iteration to get right. Regenerating it from a prompt reintroduces
bugs that are already solved. Configure, don't rebuild.

## 1. Workflow — gather the content

Ask the user for:
- **A topic** (e.g. "OSHA ladder safety," "new-hire benefits enrollment," "spacing effect in learning design").
- **Optionally, their own questions.** If they give you a topic but no
  questions, draft the questions yourself and show them back for approval
  before building — don't guess silently on content that will ship.

You need **exactly 4 questions**, split into two kinds:

| Kind | Count | Answers per question | Answered by |
|---|---|---|---|
| **gate** | exactly 3 | 2-4 options | flying through the ring holding the correct answer |
| **fire** | exactly 1 | **exactly 3** options | breathing fire (tap F) on the banner holding the correct answer |

There are only 3 banner spires in the world, so the fire question is hard
capped at 3 options. If the user's "final" question naturally has 2 or 4+
answers, **adapt it to exactly 3 plausible options** (merge/split distractors
as needed) — don't ask them to pick a different question.

**Fire-question heuristic:** put the highest-stakes / most climactic question
on fire — it's the finale. Gates are the warm-up; the banner burn is the last
thing the player does before landing, so it should carry the question you
most want to stick.

**Answer order doesn't matter.** The game shuffles every question's answers
at load time and remaps the correct index automatically — author `answers`
in whatever order reads naturally and just set `correct` to match.

**Answer length constraint:** answer text renders in the screen-fixed legend
chip at a fixed width (`#legend .row` is `max-width:340px`, text at
`font-size:20px`). Keep every answer to **roughly 40 characters / 6 words or
fewer** — short enough to read in ~2 lines without the row growing awkwardly.
World glyphs (rings/banners) only ever show a letter+shape+color, never the
text itself, so the legend is the only place this matters, but it matters a
lot.

Also collect, per question, a one-line **`why`** — shown in the correct/wrong
feedback toast (it does not feed narration; narration only speaks the `q`
text). **Strongly recommended — draft one per question and include it.**
Without it the toast still fires but reads thin ("Correct! +100 — ").

Default **`passingScore` is 300** (out of a 630-point max run — see scoring
math in `references/customization.md`). Confirm this with the user or use
the default; don't invent a different number without asking.

## 2. Build

1. **Create an output folder** for the user (ask where, e.g.
   `./my-quiz-game/` or a folder named after their topic).
2. **Copy verbatim, do not edit:**
   - `assets/index.html` → `<output>/index.html`
   - `assets/three.min.js` → `<output>/three.min.js`

   These two files are the engine. Do not touch game logic, physics
   constants, or Three.js internals unless the user explicitly asks for a
   mechanics change — that's a different, riskier task than this skill
   covers.
3. **Write `<output>/config.json`** from the collected questions, matching
   this exact schema (this is everything `index.html` reads from the file —
   verified against the fetch/consumption code):

```json
{
  "title": "My Course: Quiz Flight",
  "passingScore": 300,
  "gates": [
    { "q": "Question text?",
      "answers": ["Option A", "Option B"],
      "correct": 0,
      "why": "One-line explanation shown as feedback." },
    { "q": "Second question?",
      "answers": ["Option A", "Option B", "Option C"],
      "correct": 2,
      "why": "..." },
    { "q": "Third question?",
      "answers": ["True", "False"],
      "correct": 0,
      "why": "..." }
  ],
  "fire": {
    "q": "Fourth question — exactly 3 answers?",
    "answers": ["Option A", "Option B", "Option C"],
    "correct": 1,
    "why": "..."
  }
}
```

Field notes:
- `title` — config.title is parsed into `CFG` at load but never used by the
  game's DOM or logic; theme the hardcoded splash strings instead (see step
  3). Still write a meaningful `title` for documentation/authoring clarity,
  but know that changing it alone will not change what the player sees.
- `passingScore` — omitting it (or setting `0`/`falsy`) makes any completion
  count as a pass and hides the "GOAL" text in the HUD and splash screen.
- `gates` — array of 2-4-answer questions, **must contain exactly 3 items**
  (there are exactly 3 gate locations built into the world).
- `fire` — single object, **`answers` must contain exactly 3 items**.
- `correct` is a **zero-based index** into that question's `answers` array,
  set *before* the game's runtime shuffle (author in natural order; the game
  reshuffles on every load and remaps `correct` for you).
- `why` — one-line explanation, shown in the correct/wrong feedback toast.
  **Strongly recommended — draft one per question and include it.**

## 3. Optional theming

Beyond `config.json`, a handful of strings in `index.html` are safe to
string-replace for a lightly reskinned title/quest feel without touching any
game logic. The exact strings and their line context are listed in
`references/customization.md` — always check that file for the current exact
text before editing, since the source `index.html` can shift over time. Keep
edits to *only* the strings listed there. Do not touch anything inside the
`<script>` block except by following that reference doc precisely.

## 4. Run & verify

1. Serve the output folder statically — no build step, and any static
   server on any free port works. `python -m http.server 8000` is the usual
   example, but port 8000 is commonly already occupied — pick a free port
   (e.g. `python -m http.server 8123`), then open `http://localhost:8123/`.
2. **Validate `config.json` before serving**, because config errors fail
   silently (the game just falls back to embedded sample questions with no
   error dialog — a broken custom config looks like "it ignored my
   changes"). Run the ~10-line validation script in
   `references/customization.md` ("Config validation script") rather than
   ad hoc checks — it asserts exactly 3 gates, 2-4 answers per gate, exactly
   3 fire answers, every `correct` index in range, and warns on any answer
   over ~40 characters.
3. Full control list (all read from `readInput()`/keydown handlers):
   `Enter` start · `↑/↓` or `W/S` pitch (climb/dive) · `A/D` or `←/→` turn ·
   `SPACE` flap (speed & take-off) · `SHIFT` glide slow · `F` dragonfire
   (tap, not hold) · `Q` re-read the current question · `N` toggle spoken
   narration · `R` restart.
4. Smoke-test in two tiers — don't skip the MUST-VERIFY tier even if you
   can't do the manual tier:

   **MUST-VERIFY (automatable headless — do these every time):**
   - The server responds 200 at the served URL.
   - The splash screen renders with your `passingScore` interpolated into
     it — check the `#goalpts` element's text equals your config's
     `passingScore`. This proves `config.json` actually loaded, not just
     that the page loaded.
   - After sending `Enter` (start), the quest banner (`#quest`) shows
     **your own first gate question text**, e.g. `Gate 1/3: <your q>` —
     not the sample "A learner keeps failing the same quiz…" text. **This
     is the single check that catches a silently-broken config**: a
     missing/unreachable/malformed `config.json` makes the game fall back
     to its embedded sample questions with zero console error and zero
     visual warning, so anything short of reading the actual question text
     back can pass while silently serving the wrong content.
   - Zero console errors during load and start.
   - If you have a `browser-tester` subagent or Playwright available,
     script this whole tier headlessly rather than eyeballing it.

   **BEST-EFFORT MANUAL (say explicitly if you can't do these — headless
   keyboard scripting can't reliably navigate them, since they depend on
   continuous analog-ish flight control over several real seconds, not a
   single scripted keypress):**
   - Flying through a ring with the correct answer shows a correct toast
     (and the wrong ring shows a wrong toast).
   - Aiming at a banner and tapping `F` ignites it.
   - Landing on the glowing flower circle shows the pass/fail verdict
     against `passingScore`.
   - Screenshot the splash screen and one in-flight frame for a visual
     sanity check.

## 5. Ship

The output folder is 100% static — three files (`index.html`,
`three.min.js`, `config.json`) with no server, no build step, no
dependencies. It runs as-is on:
- Vercel / Netlify / GitHub Pages — drag-and-drop deploy or `git push`.
- Any LMS as a Storyline web object or SCORM package (zip the folder).

For SCORM/xAPI variable names (`GameScore`, `GamePassed`, `GameComplete`,
`GameTelemetry`) and embed notes, see `references/customization.md` — do not
guess these; the LMS bridge only fires the exact variable names it's coded
for.
