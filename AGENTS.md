# AGENTS.md

Guidance for coding agents (and humans) working on Chronicle: what it is, how it is built, the
rules to follow, and where the plan stands. The detailed plan, with decisions and their reasons,
is [PLAN.md](PLAN.md); contributor rules are in [CONTRIBUTING.md](CONTRIBUTING.md).

## What Chronicle is

An unofficial, free companion app for the board game _My Father's Work_ (Renegade Game Studios),
replacing the original Unity app. It plays the original story (Twine, compiled to C#, released to
the community in June 2026) from converted data, as an installable, offline web app (PWA). No
backend, no accounts: everything stays in the player's browser. Status: beta, _The Cost of
Disease_ playable from setup to the endings; expect breaking changes.

## Rules that always apply

- **No spoilers.** Never quote story text, name endings or say which choices lead where – not in
  commits, pull requests, issues, docs, code comments or tool output. Tools print counts and
  structure ("8/8 endings reachable"); details go behind an explicit flag into `build/reports/`.
  Anonymised labels ("Ending 3") are fine.
- **Content licence.** Everything in `content/` derives from Renegade's material (CC BY-NC 4.0).
  Add nothing from other sources; the original's fonts are licensed separately and not shipped.
  The one exception is the fan-made scenarios written for this project (`the-thinning-veil`,
  `the-impure-salt`, `the-quiet-neighbours`): new text on the game's rules and components, derivative works under the
  same terms, marked as unofficial in the app and in `content/LICENSE.md`. Their images (a
  card for the scenario chooser, 437×617, and the storybook backdrop, 1920×1080) are generated
  with an image model, given the original's illustrations as style references, in
  `content/assets/ui/fan-made/<id>/`; `content/LICENSE.md` says so, and each prompt is kept in
  the scenario's design doc. Generated art never shows a twist of the story.
- **Rules are never rewritten.** Easy/Short versions and generated voice-over only touch
  flavour text (`kind: 'narrative'`); instructions, setup and app commands stay as they are.
- **Secrets stay secret.** Pages behind the hand-over screen (a `command` text at the top) are
  for one player: never read them aloud or show them before the hand-over is confirmed.
- **Commits:** Conventional Commits (commitlint). `feat`/`fix` **without a scope** only for what
  players notice, written from their side ("fix: sound effects stop when you mute") – these form
  the player-facing changelog. Everything else uses another type **with a scope**
  (`engine`, `converter`, `tester`, `frontend`, `content`, `docker`, `task`, `ci`, `deps`,
  `docs`, `repo`). Subject in lower case, header ≤ 100 characters. Don't edit version numbers:
  release-please manages them.
- **Check before committing:** `task project:check` (types, lint, unit tests, build, story
  tester) and, for UI changes, `task frontend:e2e` (a full game of each scenario in headless Chrome).

## Architecture

```
content/ (JSON, edited directly) ──engine──▶ story tester
                                └──engine──▶ Angular app (PWA)
```

- **Content model** (`engine/src/schema.ts`): a scenario is variables plus passages; a passage is
  a tree of nodes (text, links, conditions, variable updates, prompts, app screens, blocks). All
  text lives in string tables by key (`strings.en.json`), each entry `{ full, easy?, short? }`
  with review flags. Another language is `strings.<code>.json` with the same keys (Italian:
  `strings.it.json`, terms in `docs/glossary.it.md`); a key it lacks shows the English entry.
  Literals of the story that a text shows (`either` options, joined text) are marked in the
  output and shown from the key `lit:` + the literal, if the table has one (`localizeArg`,
  `engine/src/text.ts`). Text kinds: `narrative` (flavour text), `instruction`, `command` (about the
  app, e.g. hand-overs), `title`. A language or reading mode is a text-only change; game state
  cannot drift between them.
- **Engine** (`engine/`): a small TypeScript runtime that plays that data (Harlowe semantics such
  as one-shot reveals), with `snapshot()`/`restore()` for saves and undo, and a trace hook for
  the tester. Shared by the app and the tools, so what is tested is what is played.
- **Content** (`content/`): converted once from the original app's C# story scripts, screen
  texts and assets, then frozen; it is edited directly now. The converter that did it is retired
  and can be restored from the git tag `converter-final` (PLAN.md, "Content lifecycle").
- **Story tester** (`tools/story-tester/`): static checks plus coverage-guided exploration of
  every scenario; spoiler-free summary. Player counts per scenario in `content/<id>/tester.json`
  (default 2–5).
- **Scenario author** (`tools/scenario-author/`): builds a scenario written as text
  (`content/<id>/src/*.story`; syntax at the top of `src/compile.ts`) into `scenario.json`,
  `extras.json` and the string tables. Used by the fan-made _The Thinning Veil_, _The Impure
  Salt_ and _The Quiet Neighbours_, written in Italian first: `strings.it.json` is its source text, `strings.en.json` takes English from
  `src/en.json` and falls back to the Italian; Easy and Short come from
  `src/versions.<lang>.json` (both keyed by the Italian text). Edit the `.story` and these
  files, never the built JSON.
  Their designs (spoilers) are in `docs/custom/<id>/design.it.md`. "Pay"/"Spend" ("Paga",
  "Spendi") needs the resource: an option that leads to it shows the cost before the choice,
  in its label ("… ($2).") or in the text before; "Lose" ("Perdi") needs no warning (what
  is missing is simply not lost). A tie between players names who wins among the tied
  ("vince, tra i pari, il primo in ordine di turno") or who chooses ("il Primo Giocatore
  sceglie tra i pari"), never just "vince il Primo Giocatore", who may not be among them; a
  tied yes/no vote is decided by the Start Player. Like the originals, a round page shows few
  location events at once (3 to 5): each Generation has two threads (`filone1`–`filone3`, "a"
  or "b", set by the family's opening choice), events needed by the plot show in both, the
  others in one; milestones and standing rules go in one `block hubFixed:` (a compact box) at
  the end, before the link to the next round.
- **Voice generator** (`tools/voice/`, Python via `uv`): generated voices for voiced pages in
  every reading mode, each in one language. English: Emma, George (Kokoro, CPU,
  `task content:voices`); Italian: Sara, Nicola (Chatterbox, cloned from Kokoro clips in
  `tools/voice/refs/`, NVIDIA GPU in Docker, `task content:voices:gpu`), from `strings.it.json`,
  untranslated pages skipped. Settings in `tools/voice/voices.json` (`engine`; `like`: the
  original recording a voice stands in for). `script.py` writes those
  pages' text as a script for a voice actor (`content/voice-script/`, committed, checked).
- **App** (`frontend/`): Angular, standalone components, signals, zoneless, `OnPush`, the new
  control flow, `inject()`, Signal Forms; Tailwind for tokens; Angular CDK where needed. The
  `Game` service drives the engine, saves after every step (IndexedDB) and keeps undo steps;
  what a page shows (steps taken for the players, layout, hand-overs) is decided by plain
  functions in `utils/` folders, tested without Angular;
  settings live in localStorage; a service worker makes it work offline. Languages: the
  original's screen texts come from `content/ui.<code>.json` (Library), the app's own texts
  from `I18n.tr('English text')`, looked up in `core/i18n/<code>.ts`; add every new text there.
  The narrator choices are the voices of the chosen language plus "No voice"
  (`core/utils/narrators.ts`); the original recordings only read the original English text.

### Frontend layout (`frontend/src/app/`)

Feature-based, one folder per component, each with its own `.ts`, `.html`, `.css` and
`.spec.ts` when it has tests:

```
app.ts / app.html / app.css      shell: backdrop, update and error notices, footer
app.routes.ts, app.config.ts
core/services/                   app-wide singletons: game, library (assets, screen texts,
                                 voices), audio, settings, i18n, page-title, save-store,
                                 saved-games, content, whats-new, app-update, app-errors, install
core/i18n/                       the app's own texts per language, keyed by their English text
core/utils/                      plain helpers: steps the app takes for the players
                                 (auto-steps), page output, rounds, save migration,
                                 bug-report links, wake lock
features/<feature>/pages/<name>/        routed pages
features/<feature>/components/<name>/   components only that feature uses
features/<feature>/utils/               plain helpers only that feature uses (storybook:
                                        page layout, play session)
shared/components/<name>/        reused across features: modal (+ modal-stack), tabs,
                                 settings-panel, round-bar
shared/directives/<name>/        e.g. autofocus
shared/utils/                    e.g. duration formatting
```

Features: `menu` (main menu, title scene), `saves` (the list of saved games), `setup` (player
count to scenario choice), `storybook` (play page; story output, rich text, box lines, screen
cards for end of round / votes / scoring hand-off, log book), `scoring`, `endings`, `info`
(about, help, what's new), `dev` (the `/voices` test page, development builds only). Put a new
component in the feature that uses it; move it to `shared/` only once a second feature needs it.

Component conventions: selector prefix `cr-`, `templateUrl`/`styleUrl` (no inline templates),
signals and `computed` over manual state, `input()`/`output()`, no `NgModule`s. Component styles
have a budget (6 kB warning); split a component before it grows past that. Theme colours come
from the CSS tokens in `src/styles.css` (light and dark paper).

### Repository layout

| Path                  | What                                                                    |
| --------------------- | ----------------------------------------------------------------------- |
| `frontend/`           | Angular PWA                                                             |
| `engine/`             | Story format, runtime, values, text markup                              |
| `tools/story-tester/` | Static checks and exploration                                           |
| `tools/scenario-author/` | Builds scenarios written as text (`content/<id>/src/*.story`)        |
| `tools/e2e/`          | A full game of each scenario in headless Chrome (production build)      |
| `tools/voice/`        | Generated voice-over (Kokoro)                                           |
| `content/`            | Converted story data and assets (© Renegade Game Studios, CC BY-NC 4.0) |

The root `package.json` is an npm workspace over `engine`, `frontend` and `tools/*`: one install
and lock file, the engine linked as `@chronicle/engine`. Add dependencies to the package that
uses them (`npm install -w frontend <package>`), never to the root (see CONTRIBUTING.md).

## Commands

```bash
task deps:install             # dependencies
task frontend:serve:dev       # dev server at http://localhost:4200 (copies content/ at start)
task project:check            # types, lint, unit tests, build, story tester
task frontend:lint FIX=true   # fix lint and formatting in the app
task frontend:e2e             # a full game of each scenario in headless Chrome
task content:test             # story tester (spoiler-free; details in build/reports/)
task content:build ID=<id>    # build a scenario written as text (content/<id>/src/*.story)
task content:voices           # generated voices; -- --try "text" to hear any text
task content:voices:gpu       # the Chatterbox voices (Italian), Docker with the NVIDIA GPU
task content:voices:script    # voice actor's script of the voiced pages (content/voice-script/)
task project:up:prod          # production container (Podman; CONTAINER_ENGINE=docker)
```

Development builds only: `/play?passage=<name>` jumps to a passage (starts a test game if
needed), and `/voices` compares voices on each scenario's introduction. Neither exists in
production builds.

## Plan and status

Full detail in [PLAN.md](PLAN.md). As of October 2026:

| Milestone                               | Status                                                                                 |
| --------------------------------------- | -------------------------------------------------------------------------------------- |
| M0 Repo and spike (own format + engine) | done                                                                                   |
| M1 Converter (_The Cost of Disease_)    | done                                                                                   |
| M2 Story tester                         | done                                                                                   |
| M3 App skeleton (PWA, saves, offline)   | done                                                                                   |
| M4 Full game flow                       | done; exit criterion open: one real session at the table                               |
| M5 Release v1                           | releases to ghcr.io and GitHub Pages run; BGG beta post after the session, then v1.0.0 |
| M6 Reading modes Easy and Short         | beta for all three scenarios; review at the table open                                 |
| M7 Voice-over                           | 28 voiced pages with original and generated voices; every new story text planned       |

Next, roughly in order:

1. Play a session at the table; fix what comes up; post the BGG announcement; release v1.0.0.
2. _Fear of the Unknown_ and _A Time of War_ are converted and playable (8/8 endings each in the
   tester); check both at the table.
3. Review Easy and Short at the table.
4. Voice-over for every new story text (M7): voice packs outside git, names generated in the
   browser.
5. Italian is in (story with its literals, screen texts and app); review it at the table.
   App-store builds (Capacitor) later, if needed.
6. Fan-made scenario _Il Velo Sottile_ (`the-thinning-veil`): all pages and logic (8/8 endings
   in the tester, playable), enriched to the originals' size (163 pages, about 32,000 words, 91
   decision points); Italian and English text complete, with Easy and Short (beta); next a
   play-test at the table.
7. Fan-made scenario _Il Sale Impuro_ (`the-impure-salt`, Fear of the Unknown box): all pages,
   logic and Italian text (8/8 endings in the tester, playable), English translation, Easy and
   Short (beta) and generated voices for the introductions; next a play-test at the table.
8. Fan-made scenario _I Vicini Silenziosi_ (`the-quiet-neighbours`, A Time of War box): all
   pages, logic and Italian text, enriched to the originals' size (169 pages, about 30,000
   words, about 100 decision points; 8/8 endings in the tester, playable), English
   translation, Easy and Short (beta), generated art and generated voices for the
   introductions; next a play-test at the table.
