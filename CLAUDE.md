# Milestone

> This file briefs Claude Code on what Milestone is. It loads automatically at the
> start of every session on this repo. Keep it accurate as the product evolves.

## Status

Pre-build. The product concept is locked; no application code exists yet. When we
start building, expand the "Engineering" section below with real setup, structure,
and conventions.

## What Milestone is

A learning companion web app that makes people actually **understand** what they
study, instead of passively consuming it. Users learn free-form topics they name
themselves. Each study session is a guided loop:

**Take notes → get quizzed → teach the lesson back to an AI → get a summary → set tomorrow's objective.**

The whole session is a repeating cycle (Plan → Study → Assess → Teach back → Reflect
→ Plan again), which mirrors how strong self-directed learners actually work.

## Who it's for

Self-directed learners — students, professionals, and curious people who study or
research on their own. Personal-first (single user), but architected so it can expand
into collaborative use (shared topics, study groups) later. Everyday tool.

## Core features

- **Guided session loop**, interruptible — pause and resume anytime.
- **Live study block**: user takes notes; an AI coach reads them in real time, asks
  guided questions, and can nudge when note-taking slows or material gets dense. A
  **"Check me"** button lets the user trigger a comprehension check on demand.
- **Assignments**: AI generates essays/quizzes/problems from the user's own notes
  (AI-suggested, always editable).
- **Teach-back**: the AI plays a curious child the user teaches the lesson to
  (Feynman technique); answered by voice or text.
- **Summary**: a clean structured recap plus AI-organized notes.
- **Daily objectives**: before logout, the user sets a concrete next-session goal as
  an *implementation intention* (when + where + what), anchored to today's weak spot.
- **Notifications**: smart in-app banners and push (even on a locked phone) for
  distraction-during-a-session and come-back reminders. Governed by a focus mode +
  low/med/high intensity dial.

## How progress works

- **Understanding score (0–100)** — only rises when the user demonstrates
  comprehension (essays, quizzes, teach-back). Kept pure.
- **Momentum layer** — streaks, levels, XP; fed by consistency and by plan-adherence
  (following through on the objective you set yourself). This is the playful game skin.

Assessment is blended: AI evaluation + auto-graded quizzes + self-reflection.

## Brand feel

"Serious learning, playful skin." Calm, friendly, premium, uncluttered.

## Visual system (for any UI work)

- Borrow the **component style and polish** of a clean modern fintech aesthetic (like
  Wise): soft light warm-gray cards with generous padding and ~20px rounded corners;
  fully-rounded pill buttons; minimal line icons; lots of white space; bold headings
  and large friendly numbers; very subtle soft shadows.
- **Single accent: coral `#F0603E`** for primary buttons, highlights, progress rings,
  and score meters; **deep terracotta `#B23A20`** for the wordmark and key accent
  text. White background. **No green.**
- **Do NOT copy Wise's (or any app's) page layout.** Design each screen's layout
  originally, around what Milestone does and what the user needs on that screen.
  Borrow the component styling; invent the layout.

## Grounding

Milestone is built on the highest-evidence learning science — retrieval practice and
spacing (the two top-rated techniques), the protégé effect / Feynman teach-back,
desirable difficulties, implementation intentions (large academic effect), and
Zimmerman's self-regulated learning cycle. It deliberately steers users away from the
popular-but-weak methods (re-reading, highlighting, summarizing).

## Full concept document

A detailed, living concept doc (session model, live-coaching layer, scoring, research
grounding with citations, and a competitive-landscape matrix) lives as a private
Claude artifact:
https://claude.ai/code/artifact/0eeb65ad-6cb3-41c3-8726-d0200d2ba5af

## Engineering

_(To be filled in when we start building — stack, how to run, folder structure,
testing, and conventions.)_
