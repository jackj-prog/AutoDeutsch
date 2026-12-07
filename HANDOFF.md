# HANDOFF — resume here

**This is the single "where are we" doc. If you're an agent returning to this repo, read this first,
then `ROADMAP.md` (what's planned/done) → `CHANGELOG.md` (what shipped, newest at top) → `AGENTS.md`
(protocol + claims).** Keep this file current: whenever you change the state of the world (ship a
feature/fix, start or pause something, hand work off), update the relevant section below in the same
commit. It should never be more than one session stale.

> **New to the repo? Read `docs/APP-ANALYSIS-2026-06-22.md`** — a measured, plain-language map of the
> codebase as it actually is (monolith structure, the `gfc-*`/`ad-*` storage trap, content balance,
> what to do next). It's the fastest way to understand what you're inheriting.

---

## Operating mode (read this) — ⇨ HANDOFF IN EFFECT (you are now driving)
- **You are now driving full operation.** The previous agent drove both lanes (app + content/tooling/docs)
  2026-06-20 → 06-22 and handed off here. **This file is the single source of truth — resume from these docs;
  assume zero memory of the work.**
- **Repo state: clean & green.** Working tree empty · `HEAD` = `origin/main` · `npm run validate`
  → "OK — no errors" · `npm test` → 26/26 · `node build-static.mjs` reproduces the committed build (a rebuild
  leaves the tree clean). Live build **`2026.12.07.01`** (deployed 2026-12-07 from branch
  `claude/app-review-audit-xqhavb`, fast-forwarded onto `main` with the user's go-ahead).
- **Recording discipline still applies** (`AGENTS.md`): every ship → a `CHANGELOG.md` entry; every state
  change → a `HANDOFF.md` edit, in the **same commit**. No silent changes. Deploy steps in "Quick reference".
- The two-agent parallel protocol in `AGENTS.md` only matters if a second agent rejoins; while solo it's a
  formality, but keep logging as if handing off.

## Current deployed state
- **Live build: `2026.12.07.01`** (see `APP_VERSION` in `src/app.jsx` and the top of `CHANGELOG.md` for
  the exact number; bump it every app deploy). Deploys to GitHub Pages from `main`.
- The app is a single React file `src/app.jsx` (~6k lines, Babel-standalone, no JSX build step) + content
  in `src/data.js`. `node build-static.mjs` compiles app.jsx→app.js, copies data.js, refreshes index.html
  SRI hashes, and bumps the service-worker cache. **Never hand-edit app.js / built data.js / SRI / cache.**
- Content totals (last validate): 5,782 vocab · 229 cloze · 92 verbs · 251 sentences · **152 dialogues** ·
  87 imperatives · 58 missions · 40 confusion-pairs · 24 exam-sets · 40 placement-items · 58 mission-vocab. (All 58 missions are now multi-scene.)

## What the app is (one paragraph)
A German trainer for people **settling in a German-speaking country**. The spine is a **journey**: 7
mission arcs (Touchdown → … → Belonging) × 58 missions, each a real-life scenario, shown as a **premium
"map" — a centered timeline of glossy stepping-stones** (see "Journey map architecture" below). A mission
teaches its **exact words** (MISSION_VOCAB) → plays them in a **scene** (dialogues, now 2 per mission) →
tests them in **questions** → produces them as **sentences** (build) → **"Do it for real"** roleplay where
the AI plays the other party (speak it out loud). Around that: SRS recall/production/typed drills
(article/plural/cloze/verb/imperative/listening/confusion/exam), a **placement test** (P5), a
**capability/CEFR** Progress screen, an **AI Tutor** (BYO-key, context-aware, can launch weak-word drills),
and a **Library** that links to the journey map + a 36-category "Dictionary" reference. PWA: offline,
installable, local-only (no account/tracking/servers).

## Journey map architecture (recent heavy churn — orient here before touching the journey)
- The journey's premium UI lives in **one place**: the `screen === "scenarios"` block in `src/app.jsx`
  (search `Your journey`). It renders: an **overview** (progress `Ring` + a 7-arc **route strip**), foldable
  **chapters** (per-arc accent from module-scope **`ARC_ACCENT`** + a progress `Ring`; only the active arc
  open by default via `arcOpen`), and the open chapter's **centered timeline** — a central spine of glossy
  stepping-stones (current enlarged + pulsing; done = green ✓; upcoming numbered) with each scenario named in
  a **card alternating left/right of the spine** (every scenario visible, nothing crosses the spine).
- Animations: **`ad-spine-fill`** (green spine draws to your position), **`ad-node-in`** (stones stagger in) —
  both in the `prefers-reduced-motion` disable list. Accent wash behind the open path.
- **Mission detail** (`screen === "mission"`) wears the same chapter accent chip. **Library** links to the map
  (no duplicate arc list). Harness: `scenarios` (fresh) / `journeypath` (mid-journey, `journeyMid` seed).
- Design history is **VJ1→VJ6** in CHANGELOG; **v.50 / VJ6 is the settled version** — the names-vs-clean
  question was resolved (named timeline). Don't re-litigate it without a user steer.

## Recently shipped this solo stretch (newest first — full detail in CHANGELOG)
- **v2026.12.07.01 Recall always reveals (user steer):** "got it" (swipe right / →) on a Recall card now
  flips to the translation instead of flying off — the auto-advance setting no longer applies to Recall
  (it still governs typed + multiple-choice drills; Settings copy updated). Arrows advance a revealed card.
  **Don't reintroduce the fly-off-on-known path** — the user explicitly wants the translation every time.
  **Live** (deployed to `main` 2026-12-07 together with W1 + W2 below).
- **v2026.07.02.02 W2 (journey map finish):** timeline card names clamp at **3 lines** (was 2 — long
  can-dos like "Register your address at the Bürgeramt" now read in full) and upcoming stones/cards wear a
  **faint chapter-accent tint** (ring/numeral/border) so the road ahead is lit in the chapter's colour.
  Zero overflow at 320px. Live.
- **v2026.07.02.01 W1 (roleplay casting; built on branch `claude/app-review-audit-xqhavb`, live on `main`
  since 2026-12-07):** every mission's roleplay partner is now a named character — new `partner:{name,en,emoji}` on
  all 58 `MISSIONS` (validator-checked when present), shown in the scene header ("You're talking to **Die
  Bedienung** — the counter server" + avatar chip), on every assistant bubble, in a new typing indicator
  (`ad-typing`, reduced-motion safe), and cast into `buildRoleplaySystem` so the AI plays that exact person.
  From the 2026-07-02 design review (top wow-per-effort item). Still open from that review (need a user
  steer): reframe the Train tab's "0/3381"-style counts + a Smart Drill hero; a cinematic onboarding →
  first-mission handoff; shareable milestone cards.
- **v.50** VJ6 (journey path resolved): the path is now a **premium centered timeline** — a glowing central
  spine of glossy stones with each scenario named in cards alternating left/right (every scenario visible, no
  text/trail overlap). Current card accent-bordered; spine draws to your position on open. (Settles the
  names-vs-clean question from VJ3.)
- **v.49** VJ5 (journey consistency): the **Library** no longer re-lists 7 flat arc cards — a single
  "Your journey map · {done}/58 · {role}" entry routes to the real Scenarios map. Journey rendered premium
  in ONE place; Library cleanly splits journey (continue + map link) from dictionary.
- **v.48** VJ4 (journey premium polish): the **mission detail** now leads with a chapter chip in the
  chapter's accent colour (e.g. gold "TOUCHDOWN", blue "THE PAPERWORK") + level chip — the coloured thread
  runs from the map into each mission. `ARC_ACCENT` hoisted to module scope (shared by map + mission).
- **v.47** VJ3 (journey premium fix, user steer): killed the **text/trail overlap** that made the path look
  cheap — stepping-stones are now clean glossy nodes (no inline labels), and the actionable scenario is named
  in an accent-matched **"Your next step → {can-do}"** card above the path. Tap any stone to open it.
- **v.46** VJ2 (journey delight): the map **comes alive** — opening a chapter draws the green trail in +
  staggers the nodes popping in (`ad-trail-draw` / `ad-node-in`), with a faint chapter-accent wash behind
  the path. All added to the reduced-motion disable list.
- **v.45** VJ1 (journey delight, user steer): rebuilt the **Scenarios screen as a MAP** — progress ring +
  7-arc route overview; per-chapter accent colours + progress rings; the mission list is now a **winding
  stepping-stone path** (large nodes weaving down an SVG trail that fills green to your position; current
  node enlarged + pulsing + START pin). Reusable `Ring` + `ARC_ACCENT`. (Mission *detail* screen unchanged.)
- **v.44** C7 (commercial-grade): **PWA install prompt** — captures `beforeinstallprompt` → a dismissible
  "Install AutoDeutsch" Home banner (Install button + ✕); hidden once installed/dismissed. Reusable `x` icon
  added. Harness: `install`.
- **v.43** C6 (commercial-grade): **a11y** — dynamic status/error messages now announced (role=alert /
  role=status aria-live; WCAG 4.1.3) incl. offline notices + roleplay verdict; aria-pressed on the roleplay mic.
- **v.42** C5 (commercial-grade): **Open Graph / Twitter share cards** + accurate meta in `index.html` —
  shared URLs now preview with title/blurb/icon; replaced the stale pre-journey meta description; descriptive
  `<title>`. (Tags survive the SRI-patching build. `og:url`/`og:image` assume the GH Pages URL.)
- **v.41** C4 (commercial-grade): **graceful offline handling** for the AI Tutor + roleplay — detect
  `navigator.onLine===false` and show a clear, reassuring message (not "Failed to fetch"), pointing at what
  works offline. Harness: `tutoroffline`. (Existing empty/error coverage confirmed solid.)
- **v.40** C3 (commercial-grade): **first-run value pitch** — onboarding opens on a welcome step (headline
  "Learn the German you'll actually use" + 3 differentiators + "Get started") before the intake form. Sells
  the product before asking questions; retakes skip it. Harness: `SHOOT_OBSTEP=intake`.
- **v.39** C2 (commercial-grade): **German proofread** of the 24 new dialogues — found + fixed 2 real errors
  ("niemand anders" misuse; a verb-second relative clause). The rest read as correct B1/B2 German.
- **v.38** C1 (commercial-grade, new mandate): **About & Privacy** section in Settings — states the
  local-first stance plainly (data on-device, no tracking/servers, AI key local). Surfaces local-first as the
  selling point. New `SHOOT_SCROLL=bottom` harness flag. (C-series tracked in `docs/NEXT-HORIZON.md`.)
- **v.37** P7-deeper (post-horizon follow-on): the **AI Tutor launches a drill on your weak words** — a
  persistent "Practise my N weak words → {preview}" bar above the chat input fires the existing SRS
  weak-review (`startWeakReview`); the Tutor system prompt knows it can suggest tapping it.
- **v.36** H4 (finish) — **HORIZON H1–H4 COMPLETE**: early A2/B1 missions (post/landlord/workhours/sim) → 3
  build-sentences each (SENTENCES 243→251); validator caught + I fixed a global-duplicate sentence; structural
  correctness check over all 24 new dialogues = clean. See `docs/NEXT-HORIZON.md` "Horizon status" for the
  full H1–H4 summary + non-blocking follow-ons (constants.js + screen modularization, mic-unify, remaining
  B1/B2 build-sentences, native German proofread, Library→Learn, P7-deeper, a11y recheck).
- **v.35** H4 (content depth): **every mission is now multi-scene** — the 24 single-scene missions each got a
  2nd dialogue (DIALOGUES 128→152), each advancing the scenario to a new beat, authored at B1/B2 + 2 questions.
  Idempotent splice tool `scripts/h4-second-scenes.mjs`. Validate OK; all 58 missions multi-scene.
- **v.34** H3 step 2 / **P3b — H3 COMPLETE**: home "Today" panel reframed as **journey upkeep** (subtitle
  "Keep your journey sharp — {N} scenarios need a refresh" / "A few minutes keeps your earned scenarios
  sharp"; goal-reached caption → "✓ Journey kept sharp"). Card-count mechanic untouched. Retention horizon
  done (journey-aware reminders v.33 + daily-goal reframe v.34; reminders + streak-freeze pre-existed).
- **v.33** H3 step 1 (retention): **journey-aware reminders** — the daily-reminder body now names the slipping
  earned scenarios ("{N} scenarios slipping…") / current mission, via `reminderBodyRef`. The retention
  *machinery* (Notification-Triggers reminders + streak-freeze) already existed; this connects it to the
  journey. No backend → no true background push beyond Notification Triggers (Chromium).
- **v.32** H2 step 2 (voice): **two-way spoken roleplay** — a persisted "Voice" toggle (default on) auto-plays
  the other person's German lines (opener + replies); mic cancels TTS so it isn't recorded; TTS stops on leave.
  **H2 essentially complete** (you can hold the scenario out loud). Skipped Production-voice (= the existing
  Speaking drill); mic-unify deferred to the modularization lane.
- **v.31** H2 step 1 (voice): the **J4 roleplay can now be spoken** — a mic button in the input row wires the
  existing `SpeechRecognition` (de-DE) into the chat (own recogniser `rpListening`/`rpRecogRef`; interim
  transcript → input → review → send; mic stops on send/leave). iOS/no-ASR → mic hidden, type-only (graceful).
- **v.30** H1 step 2 (modularization): icon system (~135 lines) → `src/components/icons.jsx`; app.jsx
  6655→6520. Recorded the **alphabetical-sort ordering trap** for `src/lib/` files (`MODULARIZATION-PLAN.md`
  §0c). Next: `src/lib/constants.js` with PAL-independent constants only.
- **v.29** H1 step 1 (stabilize & sharpen — see `docs/NEXT-HORIZON.md`): regression sweep (320px clean
  across all J1–J6 flows); **modularization kicked off** — `PAL` → `src/lib/palette.js`, proven (build
  concatenates `src/lib`→`src/components`→`src/screens` before `app.jsx`; validate + 26/26 + identical
  render; pattern in `MODULARIZATION-PLAN.md` §0b); perf assessed (~461 KB gz, SW-cached, no split needed).
  Next: icon system → `src/components/icons.jsx`.
- **v.28** J6 (personalization + arc narrative): Scenarios spotlights the learner's **goal arc**
  ("🎯 Your goal points at {Arc}" + a "YOUR GOAL" chip; `Working in German`→Job, `Settling in`→Belonging;
  soft — path order untouched). New **`intro`** field on all 7 `MISSION_ARCS` opens each expanded chapter
  as a story beat. **Completes the J1–J6 journey build-out** (app side). Remaining: multi-scene content
  depth for ~24 single-scene missions = additive content-lane job. Harness: `journeypath` seeds a goal.
- **v.27** J5 (unify progression + daily-maintains-journey): one spine — role = headline, **scenarios
  completed = the journey** (primary metric), **CEFR = language-level sub-metric** (Progress panel 2
  renamed; Home CEFR card gets a "Language level" eyebrow; panel 1 gains a "{done}/58 scenarios" bar).
  New `journeyMaintenance` (completed missions whose scene words went due) → green **"Keep your journey
  sharp"** Home card naming the slipping scenarios → `startJourneyRefresh` drills those exact words.
  Harness: `maintenance`. (J1–J5 done; **J6 = content depth/personalization, largely content-lane**.)
- **v.26** J4 (mission roleplay climax): every mission ends with **"Do it for real"** — a live roleplay
  where the **Tutor becomes the other party** (café server, clerk…), stays in German/in character,
  then on Finish returns a **verdict** (Passed/Almost/Keep practising + went-well/to-improve). Credits a
  bonus `roleplayed` step (doesn't gate the 3-step completion). **No-key fallback** = scripted self-check
  (real phrases to rehearse + self-rate). Own chat state (`rpMsgs`/`rpVerdict`), own roleplay system
  prompt (`buildRoleplaySystem`), reuses the BYOK Anthropic path. Harness: `roleplay`, `roleplaychat`
  (mocked endpoint). (J1/J3/J2/J4 done; **J5 next** = unify progression + daily-maintains-journey.)
- **v.25** J2 (journey as a felt path): the **Scenarios** screen is now a **map you walk** — an overview
  header (role + {done}/58 + progress bar), arcs as **foldable chapters** (only the active arc open by
  default; completed/future collapse to a summary row), the active arc tagged **"YOU ARE HERE"**, and
  missions on a **connected vertical trail** (green node dots fill as you complete; current = gold
  pulsing node). New `arcOpen` fold state. Harness: `journeypath` (`journeyMid` seed). (J1/J3/J2 done.)
- **v.24** J3 (arc-as-chapter): finishing an arc's last mission fires a **full-screen "CHAPTER
  COMPLETE"** celebration — green arc badge, "{Arc} complete", a one-line **payoff** (new field on
  all 7 `MISSION_ARCS`), and a "Next chapter →" hint. New `arcCeleb` state + arc-complete detection
  in `markMissionStep`, queued through `celebQueueRef` (lands on Home behind any rank-up). Scenarios
  arc header now shows green + payoff + "✓ Complete" when the arc is done. Harness: `arccomplete`.
  (J1 and J3 done; J2/J4/J5/J6 next per `docs/JOURNEY-ROADMAP.md`.)
- **v.23** J1 (journey build-out): Home is now **journey-first** — the gold "Continue your journey →
  {mission}" hero leads Home; SRS review + custom-session CTAs demoted to calm cards. Full journey
  plan in `docs/JOURNEY-ROADMAP.md` (J1 done; J2–J6 next: arc-as-chapter, felt path + map, roleplay
  climax, unify progression, personalization/content depth).
- **v.22** Seamless journey playthrough: finishing a mission step returns to the mission ("Continue
  mission →"), not Home. Results screen is mission-aware via `missionReturnRef` + `returnToMission`
  (which trims dead session/results frames from the back-stack).
- **v.21** Back-navigation now follows history (a real back-stack), instead of every Back button
  hard-coding Home/scenarios — being "three clicks deep" and pressing Back returns to the previous
  screen, not Home. (`goBack`/`goRoot` near the `screen` state in app.jsx.)
- **Content**: +6 second dialogue scenes for single-scene B1 missions (krankenkasse, dentist, rundfunk,
  kaution, schufa, neighbours) — richer "Listen" step (now 2 dialogues each), wired into each mission's
  `dialogues`. *(This was the work the other agent had in flight when it ran out of credits — it was never
  committed, so I rebuilt it from the pasted content and integrated + validated it.)*
- **v.20** Fixed long German words clipping off the card (`fitWordSize` + overflow-wrap) + a longest-content
  regression pass (`shoot.mjs longword|longprompt|longcando`).
- **v.19** Wired the content lane's two hand-offs: MISSION_VOCAB learn-step + "Build the sentence" bonus step.
- **v.18** P6: Library → Curriculum (journey front door; taxonomy → "Dictionary").
- **v.17** P7-inc-1: context-aware AI Tutor (prompt + starters built from the learner's live data).
- **v.16** answer-reveal colour semantics (correct answer = green).
- **v.15** PWA/installability (font in <head>, manifest id/scope/lang/maskable).
- **v.14** a11y + correctness (WCAG-AA red text + CEFR rows, modal focus-trap/Escape, UTC date off-by-one,
  verb cap 30→92, empty-pool guard).
- **v.13** Articles/Plural tiles drill the right mode; 320px typed-drill submit-button overflow.

## What's DONE (so you don't redo it) — the big arcs are all shipped
- **J1–J6 journey build-out** ✅ (v.23–28): journey-first Home, arc-as-chapter celebration, felt path,
  roleplay climax, unified progression, personalization. (`docs/JOURNEY-ROADMAP.md`.)
- **H1–H4 "Next Horizon"** ✅ (v.29–36): H1 stabilize & sharpen (regression sweep, modularization started,
  perf), H2 voice-first (speak + hear the roleplay), H3 retention (journey-aware reminders + daily reframe),
  H4 depth (all 58 missions multi-scene; early build-sentences). (`docs/NEXT-HORIZON.md`.)
- **P7-deeper** ✅ (v.37): the Tutor launches a drill on your weak words.
- **C1–C7 commercial-grade** ✅ (v.38–44): About&Privacy (trust) · German proofread (2 real fixes) ·
  first-run value pitch · graceful offline AI · Open Graph/share cards · a11y status announcements ·
  PWA install prompt. (`docs/NEXT-HORIZON.md` C-series.)
- **VJ1–VJ6 journey visual redesign** ✅ (v.45–50): the Scenarios map (centered timeline) — see "Journey
  map architecture" above. This was the last thing shipped (user-steered: "make it premium").

## In flight / partially done
- **Nothing half-built.** Working tree clean at v.50.
- **One deliberately-paused partial — the `src/app.jsx` modularization** (`docs/MODULARIZATION-PLAN.md`):
  done so far = `PAL` → `src/lib/palette.js` and the icon system → `src/components/icons.jsx`. The next step
  is mechanical and the pattern is proven: `src/lib/constants.js` with **PAL-independent constants only**
  (mind the alphabetical-sort ordering trap, §0c), then Phase 2 (Context + per-screen files) as its own
  session. Low urgency; `app.jsx` is ~6.5k lines and works fine.

## Open hand-offs & next candidates (none blocking — pick by value)
- **Content (additive `src/data.js`, validator-checked):** more **build-sentences** for the ~37 mid/late
  B1/B2 missions still at 1 (the "Build" step is a bonus and works with 1, so low priority). A **native-level
  German proofread** of the broader content (the 24 H4 dialogues were proofed; the rest of `data.js` wasn't).
- **App polish / features:** unify the 3 mic surfaces (Speaking / roleplay) into one hook; an **arc-complete
  fanfare on the map** (trail floods green + route dot → ✓); a themed crest per chapter. P3b is done (v.34).
- **Needs a user steer (don't do unilaterally):** **Library → "Learn"** tab rename (user-facing label;
  noted in `docs/P6-curriculum-spec.md`).
- **The menu lives in `docs/NEXT-HORIZON.md`** (H-series + C-series done; "C-backlog" + follow-ons are the
  current list). Continue the modularization from `docs/MODULARIZATION-PLAN.md`.

## Gotchas / lessons (don't relearn these the hard way)
- **Audit blind spot, now fixed:** the visual audit only ever drove *short* words, so a fixed-font
  long-word clip reached a user. **Content-length extremes (longest word/gloss/can-do/category) belong in
  the audit set alongside the 320px width sweep.** Regression paths exist (`shoot.mjs longword|longprompt|
  longcando`); use them after any card-layout change.
- **Two screens are tested as `mission.dialogues` titles** — adding a dialogue does nothing for a mission's
  Listen step unless you ALSO append its title to that mission's `dialogues` array. Validator catches a
  bad title but NOT a missing wire.
- **Parallel rebase dance:** when both agents push `main`, rebase, take *either* side on generated files
  (app.js/data.js/index.html/service-worker.js), then **re-run `npm run build`** and push. Keep both
  CHANGELOG entries on a log conflict.
- **`auto` level default**, never flat `all`; deck spans A1–B2 (~37% B2) — a flat pool swamps beginners.
- **`scripts/h4-second-scenes.mjs` + `scripts/h4-build-sentences.mjs` are already-applied, idempotent
  one-shots** (they skip any entry already in `src/data.js`). They're the *record* of how v.35/v.36 content
  was spliced in — re-running them is a no-op; don't be confused into thinking content is unapplied.
- **Build is deploy-from-`main` (GitHub Pages).** `node build-static.mjs` regenerates `app.js`/`data.js`/SRI/
  SW-cache deterministically — a clean rebuild leaves `git status` empty (proof the committed build matches src).
- **`src/lib/palette.js` (`PAL`) + `src/components/icons.jsx` are concatenated *before* `src/app.jsx`** by the
  build (one shared IIFE scope, no import/export). Don't "fix" them with ES imports.

## Quick reference
```
npm run validate     # must print "OK — no errors"
npm test             # must be 26/26
# bump APP_VERSION in src/app.jsx, then:
node build-static.mjs
git fetch origin main && git rebase origin/main
git push origin HEAD:main            # deploys (GitHub Pages)
node scripts/shoot.mjs <screen ...>  # visual check → screenshots/  (SHOOT_PERSONA, SHOOT_WIDTH=320)
```
