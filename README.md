# Skyvale Quiz Flight

A Claude Code skill that turns any 4 quiz questions into a playable 3D
dragon-flight learning game — no popup quizzes, no pauses. Learners fly
through glyph rings to answer three questions, then breathe fire on a banner
to answer a fourth, then land to finish. Built with WebAudio and Three.js as
a single static HTML page — no build step, no server.

**Live demo:** https://skyvale-dragon-demo.vercel.app

![Skyvale screenshot collage](docs/skyvale_collage.png)

Built with [Claude Code](https://claude.com/claude-code).

## What this skill does

Give it a topic (or your own questions) and it will:

1. Turn your content into 3 "gate" questions (2-4 answers each) and 1 "fire"
   question (exactly 3 answers).
2. Copy the tested, working game engine (`index.html` + `three.min.js`)
   verbatim into a new output folder — the physics, flight model, and
   scoring are already tuned; this skill configures the game, it doesn't
   regenerate it.
3. Write a `config.json` with your questions in the exact schema the game
   expects.
4. Validate the config and walk you through serving/testing it locally.
5. Point you at deploy options (static host, SCORM/Storyline package).

See `SKILL.md` for the full workflow this skill follows, and
`references/customization.md` for the config schema, scoring math, safe
theming strings, and SCORM/Storyline variable names in detail.

## Install

Using the [skills](https://github.com/anthropics/skills) CLI:

```
npx skills add Rweiss1014/skyvale-quiz-flight
```

Manual install (clone directly into your Claude skills folder):

```
git clone https://github.com/Rweiss1014/skyvale-quiz-flight ~/.claude/skills/skyvale-quiz-flight
```

## Usage

Once installed, just ask Claude Code for what you want — you don't need to
name the skill or know it exists:

> "Turn these 4 questions about our new expense-reporting policy into a
> dragon quiz game I can drop into our LMS."

Or, with no questions ready yet:

> "Make me a gamified training quiz about ladder safety — draft the
> questions for me."

Claude will gather/confirm your questions, build the game into a new folder,
validate the config, and tell you how to run and deploy it.

## What you get

A self-contained folder — three files, nothing else:

```
your-quiz-game/
├── index.html       # the game
├── three.min.js      # bundled Three.js engine
└── config.json        # your questions
```

Serve it with `python -m http.server` for local testing, or deploy the
folder as-is to Vercel, Netlify, GitHub Pages, or package it for
SCORM/Storyline. Details in `references/customization.md`.

## How I made this game with Claude Code

I didn't write a single line of code for this. I want to be upfront about
that, because it's the whole point.

Here's what I actually did: I opened Claude Code and described the game I
wanted in plain English. Something like — I want learners to pilot a dragon
through a lush waterfall valley, fly through glowing rings to answer
questions, and breathe fire at banners to lock in their final answer. No
quiz pop-ups, no "click Next to continue." The learning had to live *inside*
the game world.

Claude Code built it. A full 3D game that runs in the browser — the dragon,
the terrain, the flight physics, even the sound effects are generated in
code (the bird calls aren't audio files, they're little bits of math that
chirp).

My real job was creative director and playtester. I'd fly a round, then come
back and say things like "the fire badge isn't counting my answer" or "that
water sound is driving me crazy." One of my favorite moments: the fire kept
failing for me even though every automated test passed. Turns out I *tap*
the fire key like a weapon, and the game expected me to *hold* it. Once we
figured out what my hands were actually doing, the fix was easy. That
back-and-forth — me describing what felt wrong, Claude finding out why — is
the entire workflow.

Behind the scenes, Claude Code also built its own quality control: an
automated test that plays the whole game itself — flies the course, answers
every question, taps the fire, lands the dragon — and checks about 30 things
before any change ships. Then it deploys the update live with one command.

The design isn't random either. The no-pop-up approach is grounded in
implicit learning research — immediate feedback, answers embedded in the
world, a streak system that rewards momentum. And because I'm an
instructional designer, it's LMS-ready: score, pass/fail, and telemetry all
flow into SCORM/Storyline variables.

Two years ago I was a teacher. I'm not saying that to be inspirational — I'm
saying it because if you can clearly describe an experience you want
learners to have, you can build things like this now. The tools finally
caught up to our imaginations.

*(And no, it's not a PowerPoint. You're welcome.)*

— Rachel Weiss

## Credits

- Game design and implementation: Rachel Weiss, built with Claude Code.
- 3D engine: [Three.js](https://threejs.org) (MIT licensed, bundled in
  `assets/three.min.js`).

## License

MIT — see `LICENSE`. Three.js is bundled under its own MIT license (notice
included in `LICENSE`).
