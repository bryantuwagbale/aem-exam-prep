# AD0-E128 Prep Console

Interactive study console for the Adobe AEM Sites Developer Professional (AD0-E128) exam.
Installable as a PWA, works offline, and runs entirely client-side.

## What's in it

> **Dec 4, 2026 — exam moved to Sun Dec 6, 1:00 PM CT.** Countdown, `/plan` header, P6 (now Dec 4–6:
> last timed set Fri, wrong-answer review + system test Sat, light recall Sun), exam-ready checklist and
> `/guide` exam facts all point at the new date. Cut-offs shift with it: name-mismatch ticket by 1:00 PM CT
> Thu Dec 3, reschedule/cancel before 1:00 PM CT Sat Dec 5. Earlier notes below keep their original dates.

> **Dec 1, 2026 — answer-cue fix.** `/drill` no longer leaks the answer: correct options were
> mostly A (none were D) and usually the longest. Answer positions are now balanced per section, and
> 188 option texts were evened out (correct answers trimmed, distractors given the same detail without
> changing what makes them wrong). Answer keys, explanations and sources are unchanged.

> **Nov 16, 2026 — final sprint to the Dec 5 exam (1:00 PM CT).** `/plan` now runs six date-based
> phases (Nov 16 – Dec 5): P1 logs + consoles, P2 Dispatcher + clientlibs, P3 HTL/Sling Models/OSGi/servlets
> (light over Thanksgiving), P4 workflows/templates/CF-XF/replication/queries, P5 S1/S3/S4 refresh + timed
> sets, P6 taper + exam day. Each phase has a lesson, self-check and drill mapping; P6 drills the items you've
> missed. The Oct 15 – Nov 25 sprint moved to a collapsed archive with taught marks intact. The readiness card
> is now an exam-ready checklist (ID, time zone, system test, room, reschedule cut-off). `/drill` gained
> q82–q95 (self-authored; S5 and S2). Content fixes: Developer Console = Configurations + OSGi Components,
> AEMaaCS index naming, minify wording (Adobe sources conflict), /guide exam facts (unscored items, logistics).

> **Oct 14, 2026 update — 6-week sprint to the exam.** `/plan` now runs a 6-week sprint
> (Oct 15 – Nov 25) with full teach content per week, a "ready to book" checklist, and
> the daily 30-minute routine. The original 12-week plan is kept in a collapsed archive
> with your taught marks intact. `/guide` opens with the 11 core rules plus path, log and
> Dispatcher lookup tables. `/score` shows official practice exam history with a
> trust note per section. `/drill` gained 20 new self-authored items (q51–q70, weighted
> to Debugging and Development), the glossary gained 18 terms, and `/weak` picks up 9
> new tracked areas once, without touching your existing entries.

> **Oct 22, 2026 — focused /plan.** `/plan` opens on this week only: days to the Nov 24 target,
> the week's title, "Read the lesson", "Drill this week", and a pointer to the self-check. "Show full
> plan" brings back everything else, and the choice is remembered per device.

> **Oct 22, 2026 — Adobe's official prep, mapped.** `/guide` opens with Adobe's exam facts (100 min,
> passing 32/50, about 2 min per question, from the public exam page) and every objective with the
> reading list from Adobe's Exam Prep Guide, linked to current Experience League pages. Drill items
> citing one of those pages show "on Adobe's reading list". `/plan` uses the real exam numbers.

> **Oct 22, 2026 — sprint week 2 drills.** `/drill` gained q72–q81 (self-authored, each verified
> against the HTL spec, Apache Sling Models docs or Adobe's Core Components page): data-sly-test
> identifiers, list status variables, resourceType override, template/call, unwrap, attribute
> removal, the html context, @ScriptVariable vs adaptable, @ChildResource lists, and Core Component
> delegation. All are mapped to sprint week 2's "drill this week".

> **Oct 22, 2026 — practice exam retired as a score.** `/score` logs the Oct 22 official run
> (37/50: S1 100, S2 68, S3 100, S4 86, S5 40, taken while multitasking) and marks the exam retired
> as a metric; one focused, timed run stays in sprint week 6 as a stamina check. `/drill` gained
> q71 (self-authored, verified): CDN logs for cache hit ratio on AEMaaCS, mapped to sprint week 4.

> **Oct 19, 2026 — why your pick is wrong.** After a wrong answer, `/drill` shows a reason for the
> specific option you chose (and, on multi-select items, for each correct option you missed),
> above the general explanation. Reasons are written only from each item's audited explanation
> and sources. Item data carries a `why` map keyed by option id.

> **Oct 18, 2026 — Adobe docs audit.** Every drill item, lesson, self-check prompt, glossary entry
> and distractor card was checked against Experience League (plus the Apache Sling and HTL spec
> pages Adobe links to). After you answer a drill item, it shows *verified*, *corrected* or *partly
> verified* with source links; each lesson lists its sources. 29 items were corrected, including
> four answer-key changes (q5, q13, q31, q53). The item data carries an `audit` field.

> **Oct 15, 2026 update — self-check + drill this week.** Each sprint week in `/plan` now ends
> with a **self-check**: 4–6 open recall prompts. "Start self-check" hides the lesson, you answer
> in your head, reveal, and mark *got it cold* or *missed*. All prompts cold in one pass marks the
> week taught (sprint weeks no longer have a manual "mark as taught" button). A **done when** list
> tracks the self-check, the hands-on task, and ≥80% first-attempt HITs on that week's drill items.
> **Drill this week** jumps to `/drill` with that week's mapped items (W6 uses only items you've
> never attempted). `/drill` sections are now multi-select.

- **Date-aware plan.** The console tracks a `startDate` (set automatically to the day
  you first open it — editable any time under "edit start date" in `/plan`) and
  computes which of the 12 weeks you're calendar-wise "supposed" to be on, shown as
  `Day X · Week Y of 12` with a pace note (behind/on/ahead of calendar pace, compared
  against how many weeks you've actually marked taught). The matching week gets a
  `TODAY` marker in the list. This is separate from marking weeks taught — one tracks
  the calendar, the other tracks what you've actually done.
- **`/plan`** — 6-week sprint (plus archived 12-week plan), blueprint-weighted (S1–S5), each week expands into
  full `/teach` content: mechanism → analogy → real artifact → 6.5-vs-cloud delta →
  hands-on SDK task → key takeaways. Mark weeks taught with a one-tap **undo** if you
  misclick (toast appears for 6s, or toggle it back off any time from the same button).
- **`/drill`** — 70 self-authored practice items (not reproductions of real exam
  content), section-filterable, length 5 to all 70, session timers from 15 minutes up
  to a full **2h30m mock-exam** length. Confidence rating (1–5) is mandatory on every
  answer; scoring follows the rule that a right answer at low confidence still counts
  as a miss, and a wrong answer at high confidence gets flagged as a misconception.
  Each question has a **"plain English"** toggle that restates the ask in plain
  language without giving away the answer, plus a **jargon glossary** (43 terms) that
  auto-detects terms used in the question *and its answer options*, tap to decode.
- **`/review`** — recap deck of every takeaway from weeks you've marked taught, most
  recent first. Meant to be skimmed before a drill session, not a full re-read.
- **`/weak`** — editable weak-area tracker, plus a misconception log that
  auto-populates from drill sessions (wrong answers given at high confidence).
- **`/gaps`** — coverage meter per blueprint section, and status on the topics that
  started as zero-coverage gaps (testing, GraphQL, SPA Editor, Query Builder vs
  JCR-SQL2, i18n, repoinit, Cloud Manager quality gates, CFM-in-code) — now all authored,
  tracked green once drilled at least once.
- **`/score`** — session history with confidence-distribution bars per session.
- **`/guide`** — data-driven study guide, computed live from your actual `/weak`,
  `/gaps`, and `/score` data rather than static text: **Focus Now** ranks the 5
  blueprint sections by exam weight × how often recent drill answers in that section
  were misses, lucky guesses, or misconceptions, and surfaces open `/weak` threads
  plus undrilled zero-coverage topics; **Distractor Map** cross-links AEM 6.5-vs-Cloud
  Service traps the exam still uses as wrong-answer bait, filterable by section;
  **Reference Cards** condense every taught week's takeaways into one scannable
  card per section.

## Deploy to GitHub Pages

1. Create a new **public** repo (e.g. `aem-prep`) — skip if you already have one.
2. Upload every file in this folder to the repo root (not a subfolder):
   `index.html`, `app.js`, `manifest.json`, `sw.js`,
   `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `.nojekyll`
3. Repo **Settings → Pages** → Source: *Deploy from a branch* →
   Branch: `main`, Folder: `/ (root)` → **Save**.
4. Wait ~1 minute, then open `https://<your-username>.github.io/<repo>/`

The repo must be public for Pages on a free account. `.nojekyll` matters — without it
GitHub Pages runs Jekyll and can mangle the build. It's hidden by most unzip tools,
so confirm it actually uploaded.

## Updating an existing deployment

Easiest path (no git needed): go to your repo on github.com → **Add file → Upload
files** → drag in the files from this folder that changed → since the filenames
match what's already there, GitHub stages them as replacements → commit directly to
`main`. Give the commit a message describing what changed.

If you use git locally instead:
```bash
git clone https://github.com/<you>/<repo>.git
cd <repo>
# copy the new files from this folder over the repo root, overwriting existing ones
git add -A
git commit -m "Update AD0-E128 console"
git push
```

**Either way, `sw.js`'s `CACHE_VERSION` must change on every update** (already bumped
in this package) or the old service worker keeps serving the cached build and your
changes won't show up. If you edit the source yourself later, bump it by hand:
`aem-prep-v3` → `aem-prep-v4`, etc.

After redeploying, the site needs **two loads** to show the update on a phone/browser
that already had it installed — the first load installs the new service worker in the
background, the second activates it. This is normal PWA behavior, not a bug.

## Install on your phone

Open the Pages URL on your phone, then:

- **Android / Chrome:** an "Install app" prompt appears, or menu → *Add to Home screen*
- **iOS / Safari:** Share → *Add to Home Screen*
  (iOS only offers this in Safari, not Chrome)

Launches fullscreen with no browser chrome, works offline after the first load.

## Your progress

Progress is stored in the browser's `localStorage` on each device — it does **not**
sync between your phone and desktop, and it is separate from the Claude artifact
version of this tool if you're also using that. Pick one as your primary study home.

To move progress between devices, open the browser console (F12) and run:

```js
// on the old device — copy the printed output
exportProgress()

// on the new device — paste the JSON string in place of the placeholder below
importProgress('<paste JSON here>')
```

Clearing site data / browser storage will erase your progress.

## Note on the practice items

All 70 practice questions are original, written for this tool. They are not
reproductions of real exam or licensed practice-test content, and every answer key was
checked against Adobe's documentation on Oct 18, 2026; each item links its sources.

## Rebuilding from source

`src/app.readable.js` is the editable source: the full bundle (React included),
formatted. Plan weeks, teach content, rules, drill items and glossary terms are
plain data arrays near the top of the app code (search for `SPs`, `SMs`,
`CORE_RULES`, `NEW_DRILLS`). After editing, rebuild and redeploy:

```bash
npx esbuild src/app.readable.js --minify --target=es2018 --outfile=app.js
```

Then bump `CACHE_VERSION` in `sw.js` and push.
