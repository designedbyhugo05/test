# Milestone — Full Project Context & Decision Log

> This document captures everything established while developing the Milestone concept,
> so any Claude conversation (claude.ai Project chat, Claude Code, or design/artifacts)
> can pick up with full context. Upload it to your claude.ai Project's **knowledge**,
> and paste `milestone-brief.md` into the Project's **custom instructions**. Treat this
> as the project's memory — keep it updated as decisions change.
>
> Status: **Pre-build.** Concept locked and grounded in research. No app code yet.

---

## 1. What Milestone is

A learning companion web app that makes people actually **understand** what they study
instead of passively consuming it. Users learn free-form topics they name themselves.
Each study session is a guided, repeating loop that mirrors how strong self-directed
learners work:

**Plan → Study (with live AI coaching) → Assess (assignments) → Teach back → Reflect (summary) → Plan again**

The core belief: most tools track *consumption* (hours watched, chapters finished).
Milestone tracks *understanding* — comprehension demonstrated, not time spent.

## 2. Who it's for

Self-directed learners — students, professionals, and curious people who study or
research on their own. **Personal-first** (single user), but architected so it can
expand into **collaboration** later (shared topics, study groups). An everyday tool.

## 3. The session model (core experience)

Guided but **interruptible** — pause and resume anytime.

1. **Start** — name a new topic or continue an existing one.
2. **Study (live):** user takes notes; an AI coach reads them in real time, asks guided
   questions, and can nudge. A **"Check me"** button lets the user trigger a
   comprehension check on demand.
3. **Assignment:** AI generates essays/quizzes/problems from the user's own notes
   (AI-suggested, always editable).
4. **Teach-back:** AI plays a curious child the user teaches the lesson to (Feynman
   technique). Answered by voice or text.
5. **Summary:** clean structured recap + AI-organized notes.
6. **Set tomorrow's intention (before logout):** user sets the next objective as a
   full *implementation intention* (when + where + what), anchored to today's weak spot.

## 4. The live coaching layer

While studying, Milestone monitors the session and can intervene:
- **You-initiated:** "Check me" button anytime.
- **AI-initiated nudges** when the user isn't taking enough notes, or the material gets
  dense / overload risk.
- **Channels:** in-app corner banners + push notifications (even on a locked phone).
- **Two push moments:** distraction *during* a session ("still with me?") and come-back
  reminders ("haven't studied French in 3 days").
- **Respectful by design:** a focus mode + low/med/high intensity dial.

## 5. Content & assessment

- **Content:** hybrid — AI-suggested, always user-editable.
- **Learning material:** notes-first (low friction), but users are enticed to enrich
  with **images** (textbook pages, diagrams, photos) and **resources** (PDFs, links).
  The AI reads these — they become fuel for questions/assignments/summaries. Milestone
  does **not** host the course; users study from anything and capture/test/grow here.
- **Assessment:** blended — AI evaluation of essays/teach-back + auto-graded quizzes +
  self-reflection.
- **Multimodal throughout:** text, images, voice.

## 6. Progress & scoring (two tracks, kept separate on purpose)

- **Understanding score (0–100):** mirrors a familiar percentage. Rises **only** when
  the user demonstrates comprehension. Kept pure — never inflated by just showing up.
- **Momentum layer (game skin):** streaks, levels, XP. Fed by consistency **and by
  plan-adherence** — following through on the objective you set yourself.
- Every session yields **both** a score and a logged history entry.
- Payoff: a per-topic dashboard — understanding trending up, a streak/session log, and
  a searchable archive of AI-structured notes and summaries.

## 7. Decision log (the forks we settled)

| Decision | Choice |
|---|---|
| Organizing unit | Free-form topics the user names |
| Where content comes from | Hybrid — AI-suggested, always user-editable |
| How understanding is assessed | Blended — AI evaluation + auto-grading + self-reflection |
| Session flow | Guided but interruptible (pause & resume) |
| Note-taking | Typed, then AI-structured; imports & images encouraged |
| Daily objectives | Set before logout; full implementation intention (when/where/what) |
| Score scale | 0–100 percentage in a playful game skin |
| Understanding vs momentum | Two tracks — understanding stays pure; plan-adherence feeds streaks/XP |
| Progress signal | Both — per-session score and running history log |
| Interruptions | Focus mode + low/med/high intensity dial |
| Push notifications | Distraction-during-session + come-back reminders |
| Audience model | Personal-first, architected to expand collaboratively |
| Modality | Multimodal — text, images, voice (voice-capable teach-back) |

## 8. The problem (final, market-facing statement)

> We consume more information than ever and remember almost none of it. Students,
> professionals, and curious minds alike spend countless hours on videos, articles,
> courses, and research — then reach the end and can barely recall what they just took
> in. Most of it fades within minutes. Worse, the loss usually goes unnoticed: content
> *feels* understood in the moment, so people move on confident they've learned it,
> only to find later that nothing stuck. Familiarity gets mistaken for understanding,
> and time spent gets mistaken for progress.
>
> The reason is simple. Watching and reading are just the input — real understanding
> takes active effort: recalling, questioning, and explaining what you've learned.
> Almost no one does this, because it's harder than passive consumption and because
> comprehension feels automatic while it's happening. Every tool on the market — note
> apps, highlighters, course platforms — is built to help people *consume and store*
> information, not to prove they've actually understood it. That's the gap: no product
> makes checking for understanding as effortless as consuming the content was in the
> first place. Whether you're studying for an exam, learning a skill, or exploring
> something new, the problem is the same — and it's the one Milestone exists to solve.

## 9. Evidence the problem is real (with sources)

Strong, not minimal. Core claims are research-backed:

- **We forget most of what we consume.** Ebbinghaus forgetting curve: ~50% forgotten
  within an hour, ~70% within 24 hours without review; **replicated in 2015** within a
  few points of the 1885 results. (Exact % caveat: Ebbinghaus used nonsense syllables;
  meaningful material retains somewhat better — cite as "roughly.")
- **It feels understood but isn't (the strongest, most differentiating point).** A 2019
  PNAS study: students in passive lectures *felt* they learned more and rated teaching
  higher, while **scoring lower** than actively-engaged students. Feeling of learning
  was inversely related to actual learning. Video-lecture studies show learners
  systematically overestimate what they absorbed ("illusion of competence," Bjork).
- **Passive consumption dominates and fails.** Free online courses average only
  **5–15% completion** (median ~12.6%).
- **It's a broad market, not a niche.** Information overload affects ~80% of workers
  (up from 60% in 2020); estimated ~$1T/yr economic cost. Global e-learning market
  ~$350–440B in 2025, growing ~20%/yr toward ~$1.5T.
- **Thin spot to be honest about:** "no tool checks understanding" is a competitive
  claim, not a cited stat — back it with the competitive scan (below), and refresh it
  before any serious pitch.

Key sources: Dunlosky et al. 2013 (learning techniques ranking); Nature Reviews
Psychology 2022 (spacing & retrieval); PNAS 2019 (feeling vs actual learning);
Bjork (desirable difficulties / illusion of competence); implementation-intentions
meta-analysis (d≈0.72); Zimmerman self-regulated learning.

## 10. Learning-science grounding (why each feature works)

Milestone is built on the highest-evidence techniques and steers users away from the
popular-but-weak ones (re-reading, highlighting, summarizing — all rated *low* utility).

| Feature | Principle | Evidence |
|---|---|---|
| "Check me" + quizzes | Retrieval practice | Top-rated technique; recall beats re-reading |
| Revisit nudges + spacing | Distributed practice | Other top-rated technique; century of evidence |
| Teach-back (curious child) | Protégé effect · Feynman | Teaching expectancy g≈0.48; self-explanation g≈0.55 |
| Effortful loop by design | Desirable difficulties (Bjork) | Harder practice → better retention |
| Visible score over time | Beating the fluency illusion | Learners misjudge; visible progress corrects it |
| Daily objectives (when/where/what) | Implementation intentions | Large academic effect (d≈0.72); 71% vs 32% follow-through |
| The whole session cycle | Self-regulated learning (Zimmerman) | Plan→Perform→Reflect→Plan loop |

## 11. Competitive landscape

Every ingredient exists somewhere; **no product combines them into one guided,
coached loop.** Three crowded clusters, each owning one slice:

- **Quiz & flashcard generators** (Quizgecko, Knowt, RemNote, QuizCat, Mindgrasp) —
  own retrieval + spacing. Red ocean; "AI quiz from your notes" is table stakes.
- **Teach-back apps** (Feynman AI) — the teach-back mechanic with a "clarity score"
  **already exists** as a standalone app. Assume it's not novel.
- **AI study planners** (Tomo AI, Gauth) — own planning + reminders.
- **Highlighters** (Glasp) — consumption/organizing only; opposite side of the line.

**Milestone-only territory (the whitespace):**
1. **Live in-session coaching** — an AI watching notes in real time and nudging. No
   direct match found (competitors are all after-the-fact).
2. **The full guided loop, integrated end-to-end** — nobody chains plan → study →
   assign → teach-back → summary → plan into one experience.

**Strategic read:** defensibility = the *integrated loop* + *real-time coaching* +
brand, NOT any single feature. Biggest risk = an incumbent quiz app (RemNote, Knowt)
bolting on a teach-back mode. Lead with *"the whole loop, coached live,"* not *"AI
quizzes you."* (Caveat: marks are judgment from feature scans, not hands-on testing;
space moves fast — refresh and trial competitors before a pitch.)

## 12. Brand & visual system

- **Brand feel:** "Serious learning, playful skin." Calm, friendly, premium, uncluttered.
- **Component style (borrowed):** the look/feel and polish of a clean modern fintech
  aesthetic (like Wise) — soft light warm-gray cards, ~20px rounded corners, generous
  padding & whitespace, fully-rounded pill buttons, minimal line icons, bold headings,
  large friendly numbers, very subtle soft shadows.
- **Accent (single):** coral **`#F0603E`** for primary buttons, highlights, progress
  rings, score meters; deep terracotta **`#B23A20`** for wordmark/key accent text.
  White background. **No green.**
- **Layout:** do NOT copy Wise's (or any app's) page layout. Design each screen's
  layout **originally**, around what Milestone does. Borrow the components; invent the
  layout.
- **Key screens:** Home/dashboard, Active study session, Teach-back, Session summary,
  Daily objective planner.

## 13. Two-page prototype prompt (Home + Active Study Session)

When generating prototypes, use the primer + describe *what each screen needs to
contain and do* (not how to arrange it — layout is Claude's to invent):

- **Home:** nav to topics/sessions/progress; a streak indicator + avatar; a prominent
  "overall understanding" style stat with an up-trend; primary actions (start session,
  new topic, review); the user's topics with understanding scores/levels/last-studied
  (sample: The Roman Republic 82, React Hooks 61, Organic Chemistry: Alkenes 45,
  Spanish: The Subjunctive 73); today's planned objective; recent sessions with score
  deltas.
- **Active study session:** active topic header + session timer + pause/exit; a phase
  strip (Study active → Assignment → Teach-back → Summary); a large note-taking area
  with realistic typed notes + add-image/import; a live AI coach panel showing a
  surfaced guided question + a prominent "Check me" button + "reading your notes…"
  indicator; a non-blocking corner nudge; a subtle live understanding meter.

## 14. Current status & next steps

- ✅ Concept locked, research-grounded, competitively positioned.
- ✅ Visual direction chosen (coral + fintech component style, original layouts).
- ✅ Context captured for both surfaces (`CLAUDE.md` for Claude Code; this doc +
  `milestone-brief.md` for the claude.ai Project).
- ⏭️ **Next:** generate the two prototype pages; then decide tech stack and start build.
- **Still to design (refinements):** onboarding, exact game mechanics (level-ups, XP,
  plan-adherence rewards), spaced-repetition timing algorithm, full visual identity,
  collaboration path.

## 15. Reference

Full living concept document (private Claude artifact):
https://claude.ai/code/artifact/0eeb65ad-6cb3-41c3-8726-d0200d2ba5af
