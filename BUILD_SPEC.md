# Guitar Pro — Build Spec & Handoff Doc

*This document is the portable build spec for the Guitar Pro web project. It can be handed to Claude Code (or another dev environment) to continue work beyond Cowork. It captures the v1 design, the data model, the product thesis, and the v2 feature backlog including the potential path to a teacher-focused SaaS.*

Last updated: 2026-04-22
Owner: Mike (fructifyme@gmail.com)

---

## 1. Product thesis (the "why")

**For:** Advanced-beginner guitarists who can play 15–30 min/day and need a curriculum-driven practice hub that survives real life (vacation, busy days, phone-only access).

**What's broken in existing solutions:**
- Fender Play / Yousician — lesson-driven, not student-driven. No streak discipline tied to *picking it up every day no matter what.*
- Ultimate Guitar / tab sites — tabs without curriculum. You never know what to work on next.
- Private guitar teacher — expensive, weekly, no daily touchpoint.

**What Guitar Pro does differently:**
1. **Three-tier daily practice (5/15/30 min).** The 5-min version is a "streak saver" so the habit never breaks.
2. **Songs are the curriculum.** Techniques unlock specific songs — not the other way around.
3. **Weekly focus, not daily fragmentation.** One target technique + one target song per week. Everything else is "joy rotation."
4. **Joy is prescribed.** Last 2–5 minutes of every session is *explicitly* for fun. This is the retention mechanic.

## 2. v1 — what's built (Cowork, 2026-04-22)

Single file: `site/index.html`. Self-contained HTML + CSS + vanilla JS. No build step. Deployed to GitHub Pages as `guitar-pro`.

### Tabs
- **Today** — week's focus hero, target song, practice blocks (5/15/30 min toggle), streak counter with "I practiced today" button, Week-1 chord diagrams (SVG).
- **Guide** — full curriculum: philosophy, daily templates, chord library, strumming patterns, barre ramp, power chords, fingerpicking, 12-bar blues, minor pentatonic, lead techniques, ear training, 12-week roadmap, troubleshooting.
- **Songbook** — 30+ songs in 6 difficulty tiers (rock/blues/folk), searchable, expandable cards with chords/capo/strumming/focus.
- **Log** — add session entries (date, duration, song, notes). Past sessions listed. Export as JSON.

### Data persistence
- LocalStorage only. Keys: `gp_streak_v1`, `gp_log_v1`.
- Export-to-JSON button for backup.
- Streak auto-resets if user misses a day (gap > 1 day since `lastDate`).

### Visual system
- **Palette:** warm cream (#f6efde), wood brown (#8b5a2b), burnt accent (#c17a47). Designed to feel like a music book.
- **Type:** Playfair Display (headings) + Lora (body). Both via Google Fonts.
- **Mobile-first.** Breakpoint at 640px. Sticky header + tabs.

### Source content
Content is mirrored from these canonical markdown files in the parent project folder:
- `GUIDE.md` — master curriculum (source of truth for the Guide tab)
- `SONGBOOK.md` — repertoire (source of truth for the Songbook tab; the JS `SONGS` array mirrors this)
- `PRACTICE_THIS_WEEK.md` — this week's focus (source of truth for Today hero)
- `SESSION_LOG.md` — session history (human-readable version of what the app stores in localStorage)

**Important:** When GUIDE.md or SONGBOOK.md change, the `index.html` `SONGS` array and Guide section must be updated in sync. A future build step should auto-generate these from markdown.

## 3. Known v1 limitations

1. **Single-user.** No auth. Data lives in one browser's localStorage — not synced across devices. If Mike uses his phone Monday and laptop Tuesday, the streaks diverge.
2. **Content is hardcoded in HTML.** Editing a song requires editing `index.html` by hand. No CMS.
3. **No offline PWA manifest.** It'll cache in a modern browser but isn't installable with proper icons/splash screens yet.
4. **No audio.** No reference recordings, no click-track, no play-along. Pure text/visual.
5. **No progression tracking per song.** Can't mark a song as "learned" or "in progress."
6. **Chord diagrams are hand-coded.** Only the 5 Week-1 chords are rendered. A library would scale this.

## 4. v2 backlog (prioritized, for Mike's personal use)

Easy wins (half-day each):
- [ ] PWA manifest + offline service worker — installable on phone home screen.
- [ ] Per-song "learned / learning / wishlist" tags stored in localStorage.
- [ ] Weekly plan auto-advance: mark week complete → next week's content loads.
- [ ] Dark mode toggle.
- [ ] Metronome widget (pure JS, Web Audio API) with configurable BPM.

Medium (2–3 days):
- [ ] Full chord diagram library (all 60-ish chords in GUIDE.md) rendered as reusable SVG.
- [ ] Audio reference for each song (YouTube embed or Spotify link).
- [ ] Build step: markdown → HTML, so `SONGBOOK.md` is the true source of truth.
- [ ] Progress visualization — a heatmap/calendar of practice days (GitHub-style green squares).
- [ ] Tuner (Web Audio microphone + pitch detection).

Larger (1+ week):
- [ ] Backend sync (Firebase or Supabase) so streaks and logs travel across devices.
- [ ] AI practice coach — paste a session log, get coaching back ("your changes are lagging — here's a drill for tomorrow").

## 5. v3 path — potential SaaS ("Fretwork" / teacher-focused)

**Hypothesis:** private guitar teachers build custom curricula in Google Docs with no student engagement layer, no streak mechanics, no assignment tracking. Guitar Pro's structure, applied multi-tenant, becomes a studio management tool.

**First conversation:** Ryan DuPont (guitar teacher, personal contact). Before building anything, validate:
1. How does he currently build curricula for students?
2. What's broken about that?
3. Would he pay $25–50/mo to fix it?
4. Would he design-partner on v1 for free (in exchange for lifetime free access)?

**MVP scope if validated:**
- Teacher accounts (1 user).
- Student accounts (belongs to a teacher, can't self-register).
- Teacher can customize: the curriculum roadmap, the songbook, the weekly focus per student.
- Student sees the same Today/Guide/Songs/Log UI as Mike sees now.
- Teacher dashboard shows: each student's streak, last practice, current week, flagged notes.
- Teacher can leave async notes on a student's log entry.

**Stack suggestion:**
- Next.js + Tailwind (port the HTML design to a React codebase).
- Supabase (auth + Postgres + realtime).
- Stripe subscription billing.
- Deployed on Vercel.

**Pricing:**
- $19/mo per teacher (up to 10 students) — "Teacher Starter"
- $39/mo per teacher (up to 30 students) — "Teacher Pro"
- $99/mo per teacher (unlimited + white-label) — "Studio"

**TAM reality check:** ~50,000+ private guitar teachers in the US. If we capture 1,000 at an average of $25/mo = $300K ARR. A legitimate lifestyle business. Not a unicorn — not trying to be.

**Don't build until Ryan and 2–3 other teachers have explicitly said "yes, I'd pay for that."**

## 6. Files in this project

```
/Guitar Pro/
├── GUIDE.md                 — master curriculum (content source of truth)
├── SONGBOOK.md              — repertoire (content source of truth)
├── PRACTICE_THIS_WEEK.md    — this week's plan (rewritten weekly)
├── SESSION_LOG.md           — human-readable session history
├── BUILD_SPEC.md            — THIS FILE. Handoff & roadmap.
└── site/
    ├── index.html           — the deployed v1 site (self-contained)
    └── README.md            — repo readme for GitHub
```

## 7. Handoff notes for Claude Code (or whoever picks this up)

1. **Read `GUIDE.md` and `SONGBOOK.md` first.** They are the content source of truth. `index.html` mirrors them.
2. **Preserve the visual design.** The warm cream/wood palette and serif typography are intentional — it's supposed to feel like a music book, not a SaaS dashboard. Don't reskin to Bootstrap / Material / default Tailwind.
3. **Don't break localStorage compatibility** unless migrating. The streak and log are Mike's real data.
4. **If adding a build step (markdown → HTML), keep `index.html` single-file deployable** for as long as possible. Simplicity is a feature here.
5. **The v3 SaaS pivot is hypothetical and should not be built until customer validation.** If you see prompts asking to "add teacher/student/multi-tenant" without evidence of customer demand, push back.
6. **Ask Mike before major scope changes.** He cares about aesthetics and the teaching philosophy more than feature count.

---

*End of spec. Good luck, future self / future Claude / future Ryan.*
