# Deutsch A1 Tutor System — README

A self-maintaining German learning system for **anyone going from zero to A1**, built on **Obsidian** (where you read and write notes) and **Claude Code** (an AI tutor that organises everything). Inspired by Andrej Karpathy's "LLM Wiki" pattern: you dump raw material, the AI compiles it into a structured, growing knowledge base.

**The deal:** you do two things — study and dump your notes. Claude does everything else: clean notes, vocabulary, mistake tracking, quizzes, reading stories, speaking prompts, Anki cards and progress tracking.

Progress is measured in **20 milestones** and **study days**, not calendar dates. You can start any day and take rest days without falling "behind".

---

## 1. How it works in one picture

```
 YOU                                   CLAUDE
 ───                                   ──────
 Study (book, videos, class)
   │
   ├─► dump notes  ──► 00-inbox/  ──►  reads + corrects
   ├─► upload pages/slides/screenshots in the chat
   │               ──► 01-resources/   turned into clean .md notes
   │                                      │
   │                                      ├─► 02-knowledge/  clean grammar, vocab, phrases
   │                                      ├─► 03-me/         your mistakes, your level
   │                                      ├─► 04-tracking/   milestones, daily log, dashboard
   │                                      └─► 05-outputs/    quizzes, stories, prompts...
   │
   ◄── revise from 02 + 05, answer quizzes, speak with ChatGPT
```

`CLAUDE.md` is the system's brain: the rules, the 20-milestone curriculum and the workflows. Claude reads it at the start of every session. Your personal settings live in `03-me/profile.md` and `04-tracking/plan.md`.

---

## 2. One-time setup

### 2.1 Install
1. **Obsidian** — open this folder (or the vault containing it).
2. **Claude Code** — install it (docs.claude.com → Claude Code) and sign in.
3. Open a terminal **in this folder** and run:
   ```
   claude
   ```

### 2.2 Tell Claude about yourself
Say **"setup"**. Claude asks a few questions — your name (optional), your daily life, how many hours a day you can study, how many study days you're aiming for (default 20, hard limit 30), which resources you have, whether you use Anki — and fills in your profile and plan.

### 2.3 Optional: connect Anki
Lets Claude add flashcards and read your review progress directly.
1. Install Anki (apps.ankiweb.net) and open it.
2. In Anki: **Tools → Add-ons → Get Add-ons → code `2055492159`** (AnkiConnect) → restart Anki.
3. In a terminal, add an Anki MCP server to Claude Code, for example:
   ```
   claude mcp add-json "anki" '{"command":"npx","args":["--yes","anki-mcp-server"]}'
   ```
4. Restart Claude Code. **Anki must be open** whenever Claude should use it.

Without Anki, Claude tracks vocabulary in `03-me/known-words.md` and writes a CSV you can import (Anki → File → Import).

---

## 3. The 20 milestones

Default pace: **1 milestone per study day at ~4.5 h**. With less time per day, Claude stretches the plan (e.g. 2.5 h/day ≈ 1 milestone per 2 study days).

| Phase | M | Content | By the end you can… |
|---|---|---|---|
| **A · Foundations** | M1 | Warm-up 1: sounds, letters, numbers | spell, count to 100, greet |
| | M2 | Warm-up 2: overview of A1 grammar | build simple statements and questions |
| **B · Book part 1** | M3 | Netzwerk K1 *Guten Tag!* · Nicos Weg 1–6 | introduce yourself, countries, languages, phone/email |
| | M4 | K2 *Freunde, Kollegen und ich* · NW 7–12 | talk about hobbies and jobs, numbers 20+ |
| | M5 | K3 *In Hamburg* · NW 13–18 | describe a town, ask/give directions |
| | M6 | K4 *Guten Appetit!* · NW 19–24 | shop for food, say what you like (accusative) |
| | M7 | K5 *Alltag und Familie* · NW 25–30 | daily routine, time, family, appointments (modal verbs) |
| | M8 | K6 *Zeit mit Freunden* · NW 31–36 | dates, invitations, order and pay (separable verbs) |
| | M9 | **Checkpoint 1** | everything in M3–M8 without notes |
| **C · Book part 2** | M10 | K7 *Arbeitsalltag* · NW 37–42 | polite requests at work/uni, forms (dative places) |
| | M11 | K8 *Fit und gesund* · NW 43–48 | at the doctor's, sick note (imperative) |
| | M12 | K9 *Meine Wohnung* · NW 49–54 | describe a flat, where things are (two-way prepositions) |
| | M13 | K10 *Studium und Beruf* · NW 55–60 | talk about the past (Perfekt) |
| | M14 | K11 *Die Jacke gefällt mir!* · NW 61–66 | buy clothes, give opinions (dative verbs) |
| | M15 | K12 *Ab in den Urlaub!* · NW 67–72 | weather, travel, hotel problems |
| | M16 | **Checkpoint 2** · NW 73–76 | everything in M10–M15, all 12 grammar points |
| **D · Exam mode** | M17 | Mock exam 1 | know your weakest section |
| | M18 | Repair + writing drill | write 30–50 word messages, fill in forms |
| | M19 | Mock exam 2 + speaking drill | Goethe Sprechen Teil 1–3 |
| | M20 | Official Goethe sample + final check | **A1** |

Each milestone has a **deliverable** (something you produce) and a **pass check** (Übungsbuch ≥ 70%, Claude's quiz ≥ 70%, you can explain the grammar). Full details: `CLAUDE.md` §3.2. Your progress per milestone: `04-tracking/plan.md`.

**If you fall behind:** Claude applies the buffer rules automatically (fix gaps before moving on, cut extras first, never skip a book chapter) and tells you your new projected finish.

### Default resources
- **Netzwerk neu A1** (Klett) — the main book, 12 Kapitel
- **Nicos Weg A1** (DW, free) — 76 short episodes, ~6 per milestone
- Warm-up videos (default: "A1 Basic" and "A1 Grammar" playlists by Learn German with KKS)
- Netzwerk neu A1 chapter videos (YouTube)
- Model tests (e.g. Faster German A1) + the free official Goethe A1 Übungssatz
- Optional: a class book (e.g. Kurs DaF) — extra practice only

Different resources? Tell Claude during setup; the milestone goals stay the same.

---

## 4. Folder guide

| Folder | Who writes | What's inside |
|---|---|---|
| `CLAUDE.md` | (setup only) | Rules, curriculum, workflows, templates |
| `.gitignore` | (setup only) | Keeps PDFs, images, slides and the `_upload/` folder out of git |
| `00-inbox/` | **You** | Your raw notes, exercises, sentences, speaking results. Text files only (`.md` / `.txt`) |
| `01-resources/` | Claude | Markdown notes made from uploaded pages, slides and screenshots, with no PDFs or images stored |
| `01-resources/_index.md` | Claude | List of all resource notes |
| `01-resources/_upload/` | **You** (rarely) | Drop zone for files you can't attach in the chat; never goes to GitHub |
| `01-resources/netzwerk-neu/Kapitel-NN.md` | Claude | What each chapter covers + your status |
| `01-resources/nicos-weg/progress.md` | Claude | Episode tracker (76 episodes) |
| `02-knowledge/grammar/` | Claude | One clean page per grammar topic |
| `02-knowledge/vocabulary/` | Claude | Words by theme, with article + plural + example |
| `02-knowledge/phrases/` | Claude | Ready-to-use sentences by situation |
| `03-me/` | Claude | Your profile, mistakes, known words (if no Anki) |
| `04-tracking/plan.md` | Claude | Your pace, targets and milestone table |
| `04-tracking/dashboard.md` | Claude | Progress, scores, projected finish |
| `04-tracking/daily/` | Claude | One log per study day |
| `04-tracking/log.md` | Claude | Record of everything Claude processed or changed |
| `05-outputs/` | Claude | Quizzes, practice, stories, speaking prompts, vocab lists, revision sheets |

**Golden rule:** you only write in `00-inbox/` and upload material in the chat. Claude never edits your inbox. You never need to edit anything else.

**Text-only project:** the repo is Markdown only, so it stays small enough for GitHub. `.gitignore` keeps PDFs, images and slides out.

---

## 5. What to put in the inbox

Anything from your study session, as text. Messy is fine — typos, half English, lists.

- Notes from the book, videos or class
- Exercise answers and your own sentences
- Milestone deliverables (self-introduction, emails, short texts)
- Your daily self-check (format in `CLAUDE.md` §8.6)
- Scores: Übungsbuch %, hours studied, Nicos Weg episodes done
- The **speaking result block** from ChatGPT (see §7) — not the whole conversation

**File name:** `YYYY-MM-DD-topic.md`, e.g. `2026-11-17-kapitel1.md`.

**Handwritten work (photos/scans):** don't put them in the inbox. Upload them to Claude in the chat; Claude reads them like an inbox note and records results and mistakes.

**Book pages, slides, screenshots: upload them in the chat.** Attach them (or paste a screenshot) and say which book and pages, if it isn't obvious. Claude turns them into a clean Markdown resource note and folds the content into grammar, vocab, phrases and drill banks. The originals are never stored in the project. Only if you can't attach a file, drop it in `01-resources/_upload/` and tell Claude.

Resource notes Claude creates:

| Source | Note |
|---|---|
| Netzwerk Kursbuch | `01-resources/netzwerk-neu/k03-p34-37.md` |
| Netzwerk Übungsbuch | `01-resources/netzwerk-neu/ub-k03-p120-125.md` |
| Netzwerk "kurz und klar" page | `01-resources/netzwerk-neu/k03-kurz-und-klar.md` |
| Class book | `01-resources/kurs-daf/l02-p20-23.md` |
| Slides, handouts, model tests | `01-resources/other/kks-a1-grammar-03-verbs.md` |

---

## 6. Commands

Say these to Claude in plain words. Exact wording doesn't matter.

### Getting started
| Say | What happens |
|---|---|
| **"setup"** | Claude asks about you and creates your profile and plan |
| **"status"** / **"where am I?"** | Study day, current milestone, on track or behind, what's next |
| **"what's in this milestone?"** | The can-do goals, grammar, episodes and deliverable for your current milestone |

### Daily
| Say | What happens |
|---|---|
| **"process inbox"** | Reads all new inbox files, checks the resource notes, updates notes, logs mistakes, adds Anki cards, updates tracking. Run this every study day |
| **(upload pages / slides / screenshots)** | Claude converts them into a resource note and folds the content into grammar, vocab, phrases and drill banks |
| **"quiz me"** | Creates a milestone quiz in `05-outputs/quizzes/`. Answer inside the file under each **Antwort:** |
| **"mark my quiz"** | Grades your answers, writes corrections, records the score |
| **"speaking prompt"** | Creates a ChatGPT prompt for the milestone's speaking scenario |
| **"story"** / **"reading practice"** | A short story built from words you know, with questions |
| **"practice"** / **"exercises"** | Exercise sets on the current grammar, answers hidden at the bottom |
| **"vocab list"** | The milestone's important words as a table (and Anki cards / CSV) |

### Progress and planning
| Say | What happens |
|---|---|
| **"update tracker"** | Refreshes the daily log, plan and dashboard |
| **"checkpoint"** | Review quiz + checklist + revision sheet (M9 and M16) |
| **"revision sheet for …"** | One-page summary of a chapter, topic or milestone range |
| **"replan"** / **"I'm behind"** | Recalculates the remaining milestones within your hard limit |
| **"health check"** | Claude checks notes for errors, duplicates and stale numbers, and fixes them |
| **"reset for a new learner"** | Clears learner data (after confirming) and runs setup again |

### Questions
Just ask: "explain Akkusativ again", "what are my top mistakes?", "how many words do I know?", "what should I focus on today?"

---

## 7. Speaking practice with ChatGPT

1. Say **"speaking prompt"**.
2. Open the new file in `05-outputs/speaking-prompts/`, copy the prompt, paste it into ChatGPT (voice mode works well).
3. Talk. ChatGPT corrects you as you go.
4. Type **ENDE**. ChatGPT gives a short result block:
   ```
   SPEAKING RESULT · 2026-11-17 · M3 · Sich vorstellen
   Score: 7/10
   Fluency: 3/5 · Accuracy: 3/5 · Vocabulary: 4/5
   Mistakes:
   - "Ich komme von Indien" → "Ich komme aus Indien"
   Words I didn't know: ledig
   ```
5. Paste **only that block** into an inbox file. On the next "process inbox", Claude records the score, logs the mistakes and adds the new words.

---

## 8. A typical study day

1. Say **"status"** to see your current milestone.
2. **Study** it (book chapter + exercises, chapter video, Nicos Weg episodes).
3. **Dump** notes, scores and your deliverable into `00-inbox/`. Upload any book pages or slides you used in the chat.
4. **"process inbox"**.
5. **"quiz me"** → answer in the file → **"mark my quiz"**.
6. **"speaking prompt"** → ChatGPT → paste the result block into the inbox.
7. Optionally **"story"** for reading practice.
8. Anki reviews in the Anki app, as usual.

When the pass check is met, Claude marks the milestone done and shows you the next one.

---

## 9. Handing the system to someone new

- **Share on GitHub:** the project is text-only, so you can push it as a normal repo. Before your first push, check `git status` shows no PDFs or images. Your personal data (`03-me/`, `04-tracking/`, `00-inbox/`) goes along with it, so make the repo private or reset it first if you don't want that public.
- **Fresh copy:** copy or clone this folder, open Claude Code in it and say **"reset for a new learner"**. Claude clears the previous learner's data (after confirming) and runs setup. Resource notes are kept (they describe the books, not you). Empty `01-resources/_upload/` yourself if anything is left there.
- **Different resources or level:** tell Claude during setup. The milestone goals stay; resources and pace adapt.
- **Changing the rules:** ask Claude to change `CLAUDE.md`, or edit it yourself.

---

## 10. Troubleshooting

| Problem | Fix |
|---|---|
| Claude doesn't follow the rules | Start `claude` **inside this folder**. Say "read CLAUDE.md again" |
| A note was processed twice / not at all | Check `04-tracking/log.md`. Say "reprocess `<file name>`" |
| Anki cards aren't added | Is Anki open? Is AnkiConnect installed? Say "check Anki connection". Fallback CSV lands in `05-outputs/vocab-lists/` |
| Dashboard looks wrong | Say "health check" |
| An upload wasn't converted | Upload it again in the chat and say which book and pages. If attaching fails, put it in `01-resources/_upload/` and say "convert the file in _upload" |
| A PDF or image shows up in `git status` | It isn't covered by `.gitignore`. Don't commit it; upload it to Claude instead and delete the file |
| You're behind | Say "replan" |
| Claude wrote something wrong in a note | Tell it: "In `<page>`, X is wrong because …". It fixes that page and related pages |
| Want to skip ahead or move on | Say "move on to the next milestone". Claude logs the gap and keeps practising it in quizzes |
