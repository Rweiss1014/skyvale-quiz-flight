# Skyvale customization reference

Everything here is verified directly against `assets/index.html` (the golden
template copy in this repo, byte-identical to the shipping game). If you edit
the template later, re-verify this doc against the new file — line numbers
and exact strings below are a snapshot, not a guarantee.

## config.json schema

```json
{
  "_readme": "optional — free-text note to future editors, ignored by the game",
  "title": "string — parsed into CFG at load but never used by the game's DOM or logic",
  "passingScore": 300,
  "gates": [
    { "q": "string", "answers": ["string", "..."], "correct": 0, "why": "string" }
  ],
  "fire": {
    "q": "string", "answers": ["string", "string", "string"], "correct": 0, "why": "string"
  }
}
```

- `title` — config.title is parsed into `CFG` at load but never used by the
  game's DOM or logic; theme the hardcoded splash strings instead (confirmed
  by grep — only the `FALLBACK_CONFIG` literal declares a `title:` key, and
  nothing reads `CFG.title`). See "Safe theming strings" below to actually
  change what the player sees.
- `passingScore` — number. Truthy → shown as `GOAL <n>` in the score HUD and
  in the splash screen's `#goalpts`/`#goalline`; drives `GamePassed`.
  Falsy/omitted → goal line is hidden (`#goalline` display:none) and any
  completed run counts as a pass.
- `gates` — array, **must have exactly 3 entries** (the world has exactly 3
  gate locations, `GATE_POS`, and cycles through them by index). Each entry:
  - `q` — question text, shown in the top quest banner and the left legend
    pulse; also spoken by narration if the player enables it (`N`).
  - `answers` — 2 to 4 strings. The ring layout spaces `RING_GAP` (24
    world units) per answer around the gate center, so more answers = a
    wider gate; 2-4 is the tested/tuned range.
  - `correct` — zero-based index into `answers`, **authored before
    runtime shuffle**. The game reshuffles every question's answers on
    every load (`shuffleAnswers()`) and remaps `correct` for you — you
    never need to think about shuffle order when authoring.
  - `why` — one-line explanation. Shown in the correct/wrong feedback toast
    (`hud.toast`) appended after "Correct! +N —" or "Not quite — ... ". Does
    **not** feed narration — narration (`N`/`Q`) only ever speaks the `q`
    text. **Strongly recommended — draft one per question and include it;**
    omitting it just drops that clause and the toast reads thin.
- `fire` — single object, not an array. `answers` **must have exactly 3
  entries** — there are exactly 3 banner spires built into the world
  (`SPIRES`, flanking the beacon). Same `q`/`correct`/`why` semantics as a
  gate entry.

### Answer text length

The legend (`#legend .row`) is the only place answer text renders as text —
world rings/banners only ever show a color+shape+letter glyph. The legend
row is capped at `max-width:340px` with `font-size:20px` text next to a 42px
chip. Keep answers to **~40 characters / 6 words or fewer**. Longer text
still renders (it wraps) but starts to crowd the row and can push it taller
than its neighbors, which looks like a bug even though it isn't.

## Config validation script

Config errors fail silently (see "Deploy notes" below), so validate before
serving instead of eyeballing the JSON. Run this against your `config.json`:

```python
import json
c = json.load(open("config.json"))
qs = c["gates"] + [c["fire"]]
assert len(c["gates"]) == 3, "need exactly 3 gates"
assert len(c["fire"]["answers"]) == 3, "fire needs exactly 3 answers"
for i, q in enumerate(qs):
    n = len(q["answers"])
    if q is not c["fire"]:
        assert 2 <= n <= 4, f"gate {i}: needs 2-4 answers, has {n}"
    assert 0 <= q["correct"] < n, f"question {i}: correct index out of range"
    for a in q["answers"]:
        if len(a) > 40:
            print(f"WARN q{i}: answer too long ({len(a)} chars): {a!r}")
print("config.json: OK")
```

This is what SKILL.md's "Run & verify" step calls "the ~10-line validation
script" — keep it in sync if `config.json`'s schema ever changes.

## Scoring math

- Gate or fire question, first try: **100 points**.
- Gate or fire question, after ≥1 wrong attempt: **50 points**.
- Both are then scaled by the mastery-streak multiplier and rounded to the
  nearest 10: `Math.round(base * mult / 10) * 10`.
- **Mastery streak**: consecutive *first-try* correct answers scale the next
  award ×1 → ×1.25 → ×1.5 (caps at ×1.5, i.e. streak index clamps at 2). Any
  wrong attempt on any question resets the streak to 0. Shown as 🔥 pips
  next to the score (1-3 flames).
- **Landing** (reaching the flower circle in the `land` phase): flat **+100**,
  not streak-scaled.
- **Max possible score** (3 gates + 1 fire question, all first-try, streak
  maxes out) — derived per question, `award() = Math.round(base*mult/10)*10`
  (JS `Math.round` rounds half-up for positive values, e.g. 12.5 → 13):

  | Item | Base | Streak → mult | Raw (base×mult) | Rounded to nearest 10 |
  |---|---|---|---|---|
  | Gate 1 (first try) | 100 | streak 0 → ×1 | 100 | 100 |
  | Gate 2 (first try) | 100 | streak 1 → ×1.25 | 125 | 130 |
  | Gate 3 (first try) | 100 | streak 2 → ×1.5 (capped) | 150 | 150 |
  | Fire (first try) | 100 | streak capped → ×1.5 | 150 | 150 |
  | Landing | — flat, not streak-scaled | — | 100 | 100 |
  | **Total** | | | | **630** |

  Each gate/fire answer increments the streak *after* scoring that item, so
  gate 1 always scores at ×1, gate 2 is the first to benefit from a streak
  of 1, and the multiplier caps at ×1.5 from gate 3 onward for the rest of
  the run.
- Default `passingScore` in the sample config is **300** — roughly half of
  max, achievable even with a couple of retries. Adjust per your audience;
  there's no enforced minimum/maximum, but a value above ~630 can never be
  reached.
- The "echo" spaced-retrieval bonus round referenced in some design docs is
  **disabled** in this build (3 gates + 1 fire only, no re-ask). The
  `telemetry` JSON keeps an `echo` field for shape stability but it is
  always `null`.

## SCORM / Storyline bridge variables

Set via `window.parent.GetPlayer().SetVar(...)` when embedded as a Storyline
web object, and mirrored to a discovered SCORM 1.2/2004 API object if present
(`LMSSetValue`/`LMSCommit` or `SetValue`/`Commit`). Both paths are wrapped in
try/catch, so the game runs standalone in a browser with no LMS present.

| Variable | When | Value | Mirrored SCORM field |
|---|---|---|---|
| `GameState` | `started`, `playing`, `landing`, `complete` | string | — |
| `GameScore` | on completion | final numeric score | `cmi.core.score.raw` / `cmi.score.raw` |
| `GameComplete` | on completion | `1` | `cmi.core.lesson_status` / `cmi.completion_status` = `completed` |
| `GamePassed` | on completion | `1` or `0` (vs `passingScore`) | `lesson_status` becomes `passed`/`failed`, or `cmi.success_status` |
| `GameTelemetry` | on completion | JSON string — per-question latency, aim corrections, wrong attempts, `firstTryRate`, `meanLatency` | not mirrored to SCORM; additive/optional, never folded into score |

The raw xAPI-style event stream is also left on `window.__telemetry` for an
LRS integration to pick up if you're wiring one — it is not sent anywhere by
the game itself.

## Safe theming strings

These are plain, single-occurrence strings in `assets/index.html` that are
safe to string-replace without touching any game logic. Match the full line
text exactly (including punctuation) and replace only the visible text
between tags/quotes — don't alter the surrounding markup.

| Line (approx.) | Current text | What it is |
|---|---|---|
| 5 | `<title>Skyvale — Trial of the Falling Waters</title>` | Browser tab title |
| 7 | `content="A tiny eLearning dragon-flight game: answer questions by flying through rings and breathing fire on banners. No pauses, no popup quizzes."` | `<meta name="description">` — search/share summary |
| 8 | `content="Skyvale — Trial of the Falling Waters"` | `og:title` — social share card title |
| 9 | `content="Answer questions by flying a dragon through glyph rings and burning the right banner. A no-popups learning game experiment."` | `og:description` — social share card body |
| 113 | `<h1 class="serif">SKYVALE</h1>` | Splash screen main title |
| 114 | `<h2 class="serif">TRIAL OF THE FALLING WATERS</h2>` | Splash screen subtitle |
| 122 | `<div id="press" class="serif">PRESS ENTER TO TAKE FLIGHT</div>` | Splash screen call-to-action |

Do not edit the `#overlay .ctl` paragraph (lines ~115-121) without care — it
contains live interpolated markup (`<b id="goalpts">300</b>` inside
`#goalline`, which the game overwrites from `CFG.passingScore` at runtime).
If you want to reword its surrounding prose, keep the `<b id="goalpts">` and
`<span id="goalline">` elements intact exactly as they are, and only edit the
plain text around them.

Do not edit anything inside the `<script>` block (`FALLBACK_CONFIG`, world
geometry constants, flight physics, `ANSWER_IDENT` glyphs, etc.) as part of
theming — those are game mechanics, not presentation, and changing them is
out of scope for this skill unless the user explicitly asks for a mechanics
change.

## Deploy notes

- The output folder (`index.html` + `three.min.js` + `config.json`) is fully
  static — no build step, no server-side code, no npm install.
- **Static hosts**: Vercel, Netlify, GitHub Pages, S3+CloudFront, or any
  plain web server — just upload the three files together in one folder.
- **Storyline**: zip the folder and insert as a Web Object; the `GetPlayer`
  bridge auto-detects the Storyline player at runtime, no extra wiring
  needed.
- **Generic SCORM package**: zip the folder with a SCORM manifest pointing
  its launch file at `index.html`; the LMS bridge auto-detects a SCORM
  1.2/2004 API by walking up to 8 frames in `window.parent` — most LMS
  iframe nesting depths are covered by that.
- Because config errors fail silently (bad/missing `config.json` falls back
  to the embedded sample questions with zero console error or UI warning),
  always run the "Config validation script" above before packaging or
  deploying, and confirm post-deploy that the live quest banner shows your
  own first gate question (not the sample text) — see SKILL.md step 4.
