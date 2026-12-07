# Build an AI-maintained second brain

A step-by-step guide to a private Obsidian vault that an AI assistant helps maintain. It turns years of your own activity history into a personal wiki of your interests, publishes only what you pick to a personal website, and works as a grounded knowledge base for job hunting, so your resumes are built from skills you really have and the jobs you look at match what you're really into.

Everything here is plain Markdown in a Git repo. No database, no paid note service, no lock-in. The AI helper in this guide is Claude Code, but any assistant that can read and write files and use Git will work.

**Contents**

1. [The idea in one minute](#1-the-idea-in-one-minute)
2. [The vault and sync (desktop and phone)](#2-the-vault-and-sync)
3. [The map file: how the AI knows the rules](#3-the-map-file)
4. [Folder layout and note format](#4-folder-layout-and-note-format)
5. [Routines: inbox, ingest, query, lint, log](#5-routines)
6. [Mining your activity history for interests](#6-mining-your-activity-history-for-interests)
7. [Building the personal wiki](#7-building-the-personal-wiki)
8. [The deep-dive filing habit](#8-the-deep-dive-filing-habit)
9. [Publishing a website from the vault](#9-publishing-a-website-from-the-vault)
10. [The career layer: a job-hunt RAG over your own life](#10-the-career-layer)
11. [Project records: design histories, changelogs, courses](#11-project-records)
12. [Small tricks that made it work](#12-small-tricks-that-made-it-work)
13. [Privacy checklist](#13-privacy-checklist)
14. [Copy-paste starter prompt](#14-copy-paste-starter-prompt)

---

## 1. The idea in one minute

- **You write; the AI files.** You drop ideas, links and chats in an inbox. The assistant sorts them into the right notes, links them, keeps an index and a log, and checks for contradictions.
- **Your history is data.** Google Takeout (or any other export) already records years of what you watched, searched and asked an AI about. Parsed carefully, it shows which interests are real, how long they've lasted, and what you've already learned.
- **Private by default.** Every note has a `publish` field that starts at `false`. A build script publishes only notes you mark, and the AI is never allowed to change that field.
- **One source of truth.** Because your skills, interests, projects and job history live in one searchable place, an AI can match you to jobs and write resumes from facts instead of guesses.

---

## 2. The vault and sync

### 2.1 Create the vault

1. Install [Obsidian](https://obsidian.md). On Linux, the AppImage or your distro's package works well; I'd avoid the sandboxed Flatpak if you want Git to behave.
2. Create a vault, for example `~/vault`. A vault is just a folder of `.md` files.
3. Create a **private** GitHub repo (for example `vault`) and push the folder to it:

```bash
cd ~/vault
git init -b main
git remote add origin git@github.com:YOUR-USER/vault.git
git add . && git commit -m "First commit"
git push -u origin main
```

4. Set your Git email to GitHub's noreply address (`ID+USER@users.noreply.github.com`), so your real email never ends up in commit history if anything is ever made public.

### 2.2 Sync on desktop

Install the **Obsidian Git** community plugin. Turn on auto commit and push (every 5 to 10 minutes) and **auto pull** (every 5 minutes). If auto pull is left at 0, your desktop drifts behind your phone and you get merge conflicts.

### 2.3 Sync on phone

- **Android:** the **GitSync** app syncs the vault folder with the repo; open the same folder in Obsidian mobile.
- **iOS:** Working Copy, or the Obsidian Git plugin on mobile (slower), does the same job.

**The one setting that saves you pain:** give the phone its own config folder. In Obsidian mobile, go to Settings → Files and links → *Override config folder* ([docs](https://obsidian.md/help/configuration-folder)) and set `.obsidian-mobile`, then add `.obsidian-mobile/` to `.gitignore`. Otherwise the phone's plugin settings sync to the desktop and can switch off the desktop's Git plugin (or worse, a bad phone sync deletes tracked files).

### 2.4 `.gitignore` essentials

```gitignore
.obsidian/workspace*.json
.obsidian-mobile/
.trash/
_[Ii]mports/
```

`_imports/` is where raw data exports go (section 6). Note the `[Ii]`: on Linux, `_Imports` and `_imports` are different folders, and an export dropped in the capitalized one would get committed.

### 2.5 When sync breaks

If the phone app reports a conflict or "corrupted repository data": copy any new notes off the phone, re-clone (or "download and overwrite"), copy the notes back, and sync. Since everything is in Git, nothing is lost that was ever pushed.

---

## 3. The map file

Put a `CLAUDE.md` (or `AGENTS.md`) at the root of the vault. Claude Code reads it automatically when it opens the folder. It's the rulebook and the table of contents in one, and it's the most important file in the system.

What mine covers:

- **Where things are:** one line per folder saying what it's for and who may edit it.
- **Hard rules:** never change `publish`; never edit raw sources; never touch your own pages unless asked; one topic per file; cite the file an answer came from; say "the vault doesn't say" instead of guessing.
- **Routines:** the named jobs the AI runs on command (section 5).
- **A pointer to a short `MEMORY.md`:** a handful of core facts about you, kept under a screen long. Long detail goes in topic files the AI opens only when needed.

Then add a second file, **`Claude - read this first.md`** (any name works), for AI chats that *can't* reach the repo, such as a phone chat or another assistant. It repeats the hard rules and adds one important instruction:

> If you can't save to the vault, don't pretend you did. Give me the finished note in one code block, with frontmatter, plus the exact path it belongs at. I'll paste it in.

That turns any AI chat into a contributor without giving it write access.

Keep the two files in step: when a rule changes in one, change it in the other.

---

## 4. Folder layout and note format

```
vault/
├── CLAUDE.md                 map + rules for the AI
├── MEMORY.md                 short core facts, always loaded
├── Claude - read this first.md   rules for chats without repo access
├── Inbox/
│   ├── Inbox.md              one-line ideas, messy is fine
│   └── Deep dives/           drop zone for chats to merge into the wiki
├── Interests/                one note per interest or project (yours)
├── Notes/                    pages the AI writes and maintains
│   └── Wiki/                 one deep page per interest
├── Sources/                  raw clipped articles, PDFs (read-only)
├── Job hunt/                 tracker, one note per application, career profile
├── Resumes/                  resume versions + tailoring notes
├── Courses/                  per-project syllabus and lectures
├── <Project>/                design history + changelog per project
├── Website/                  homepage sections (published)
├── Templates/                Obsidian templates
├── tools/                    build.py, index.py
├── index.md                  every page + one-line summary (generated)
├── log.md                    append-only activity log
├── decisions.md              dated decisions and why
└── _imports/                 raw exports, never committed
```

**Interest note template** (`Templates/Interest.md`):

```markdown
---
status: spark        # spark, diving, building, parked, done
tags: []
summary: ""          # one sentence; always quote it (a colon breaks YAML)
started: {{date:YYYY-MM-DD}}
publish: false       # false, or the site it goes to
---

## What hooked me

## What I've learned

## Rabbit holes off this one

## Links
```

`parked` is a normal status. The vault is not a to-do list, and the map file tells the AI not to nag about unfinished things.

**Ownership split:** `Interests/` pages are yours, and the AI may only add links or facts when you ask. `Notes/` and `Notes/Wiki/` are the AI's to maintain. That split keeps your own voice intact while the machine does the bookkeeping.

---

## 5. Routines

These go in the map file as named commands. Saying the name is the whole instruction.

| Routine | What the AI does |
|---|---|
| **Inbox** ("add this idea") | Adds one line to `Inbox/Inbox.md`. Promoting a line to an interest = copy the template into `Interests/`, delete the line. |
| **Ingest** ("ingest <link or file>") | Saves the source to `Sources/`, gives you the key takeaways in a few lines, writes `Notes/Source - <title>.md`, creates or updates every concept page it touches, links both ways, flags contradictions with existing pages (and which is newer), rebuilds the index, logs it. One source at a time. |
| **Query** | Reads `index.md`, opens the relevant pages, answers with citations to the files. Offers to save a good answer as a new page. |
| **Lint** ("lint the vault") | Finds contradictions, stale claims, orphan pages, frequently mentioned concepts with no page, broken frontmatter. Reports first, fixes what you approve. |
| **File a deep dive** | See section 8. |
| **Project changelog** | After real work on a project, appends one entry to that project's changelog. See section 11. |

`index.md` is regenerated by a small script (`tools/index.py`) that walks the vault and lists each page with its `summary` field. Never hand-edit it. `log.md` entries all start `## [YYYY-MM-DD] type | title`, so the log is greppable by date or by type.

The ingest/query/lint layer is borrowed from [Andrej Karpathy's "LLM wiki" idea](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). The difference here is that it's a personal wiki, not a research one, and it has a public side, so "never publish on your own" is the rule the AI can't break.

---

## 6. Mining your activity history for interests

Most people forget half their interests. Your watch history, search history and AI chat history don't.

### 6.1 Get the data

1. Go to [Google Takeout](https://takeout.google.com).
2. Select **YouTube and YouTube Music** (history), **My Activity** (includes Search and Gemini Apps activity), and **NotebookLM** if you use it. If a format choice is offered, pick **JSON**: it's far easier to parse than the HTML default.
3. Download, unzip into `~/vault/_imports/` (gitignored). Exports can be very large, and photos in them carry GPS, so they must never be committed.

Other sources work the same way: ChatGPT and Claude chat exports, Reddit or Instagram data downloads, Kindle highlights, Spotify history.

### 6.2 Count the right thing

Raw view counts lie. The signal that an interest is real is **sustained attention over time**, so measure:

- **Distinct weeks** with activity on a topic (not total videos).
- **Searches** you typed about it (active seeking, not passive feed).
- **AI chats** about it (you cared enough to ask questions).
- **First and last date** seen.
- **Top channels or sources.**

A minimal YouTube parser for the JSON export:

```python
# tools/watch_stats.py: run with python -I tools/watch_stats.py path/to/watch-history.json
import json, sys, collections, datetime as dt

rows = json.load(open(sys.argv[1], encoding="utf-8"))
by_channel = collections.defaultdict(lambda: {"videos": 0, "weeks": set(), "first": None, "last": None})
for r in rows:
    if "subtitles" not in r:          # removed videos, ads
        continue
    ch = r["subtitles"][0]["name"]
    t = dt.datetime.fromisoformat(r["time"].replace("Z", "+00:00"))
    s = by_channel[ch]
    s["videos"] += 1
    s["weeks"].add(t.strftime("%G-W%V"))
    s["first"] = min(s["first"] or t, t)
    s["last"] = max(s["last"] or t, t)

for ch, s in sorted(by_channel.items(), key=lambda kv: -len(kv[1]["weeks"])):
    if len(s["weeks"]) >= 5 or s["videos"] >= 15:
        print(f'{len(s["weeks"]):4} wks {s["videos"]:5} vids  {s["first"]:%Y-%m}..{s["last"]:%Y-%m}  {ch}')
```

The export doesn't mark Shorts as such, so any Shorts share is an estimate (title tags like `#shorts`, very short gaps between watches). Treat it as a rough flag, not a measurement.

Then have the AI cluster channels, video titles, searches and AI prompts into topics. A good threshold for "make a note" is **5+ distinct weeks or 15+ items**, and only for topics with clean evidence.

### 6.3 Write one note per interest

For each topic that clears the bar, the AI drafts an Interest note with an evidence section, for example:

```markdown
## From Google Takeout (YYYY-MM-DD)
- About 140 videos between Mar 2022 and Nov 2025 (61 weeks), ~30% Shorts, and ~12 searches.
- Sources: Channel A, Channel B, Channel C.
```

Go **granular**: one topic per note ("Home espresso" and "Coffee roasting", not "Coffee"). When a broad topic has three or more children, keep the broad note as a short hub that links to them, so old links still work.

### 6.4 The pitfall: passive Shorts

The biggest source of false interests is short-form video. Hundreds of Shorts or highlight clips that the feed served you can look like a strong interest, but nothing in the data shows you ever went looking for it.

The rule that fixes it: **a topic with no searches and no AI chats, only scattered short clips, is suspect.** Flag those for you to confirm or delete instead of writing them up. Also note what the data can't see: anything you do offline (cooking, building, gardening) barely shows up, so "doing" beats "watching" when you weigh interests.

### 6.5 Sensitive topics

Decide up front which categories to skip entirely (health, relationships, finances, politics) and put that list in the map file. Anything that could read as a political stance gets a `politics` tag that keeps it off a real-name site. Anything strictly personal gets `private-only`, which blocks it from every site even if someone marks it by mistake.

---

## 7. Building the personal wiki

Interest notes say *that* you're into something. The wiki says *what you've learned about it*: every question you've asked, every answer you got, and what you worked out yourself.

### 7.1 Page format

One page per interest at `Notes/Wiki/<Interest name>.md`, linked back to its Interest note:

```markdown
---
summary: "Wiki page: ..."
sources: ["Gemini history", "YouTube history", "Source X"]
updated: YYYY-MM-DD
tags: [wiki, private-only]
publish: false
---

# Home espresso (wiki)

Topic note: [[Home espresso]] · related: [[Coffee roasting]]

## Timeline            when it started, peaks, gaps, where it is now
## What I asked        the questions, in your words, grouped
## What I worked out   conclusions you reached yourself
## Distilled answers   the useful facts, by subtopic, no filler
## Where the AI was wrong   errors in past chats, with the correction
## Background (researched)  outside research, with citations
## Open threads        unanswered questions worth coming back to
## Sources
## AI chat links
## YouTube             full table: date, title (link), channel, plays; plus searches
```

Two design choices matter most:

- **"Background (researched)" is kept separate** from your own history. Thin topics get filled in from outside sources, but in their own section, so the page never implies you did or studied something you didn't. This matters a lot once the vault feeds resumes (section 10).
- **"Where the AI was wrong"** is a running record of mistakes in your past AI chats. It keeps old bad answers from being quietly treated as fact.

Then add one link line under each Interest note's frontmatter (`- [[Wiki/Home espresso|Wiki: Home espresso]]`), so every interest opens straight into its wiki page.

### 7.2 Run it with parallel helper agents

A few hundred pages is too much for one AI session's context. What worked:

1. **Samples first.** Write three pages by deliberate contrast (one deep topic, one medium, one thin) and settle the format before the big run.
2. **Write one brief** with the page format, the rules (what to skip, never imply you did researched things, quote YAML strings), the data paths, and a finished sample.
3. **Split the interest list into batches** (around 30 topics each) and give each batch to a helper agent with the same brief. The lead session collects the pages, checks them, and commits.
4. **Second pass** for anything missed (often umbrella topics, which become hub pages linking their parts).
5. **Fact-check pass.** A separate run checks uncited claims against outside sources: confirmed ones get citations, wrong ones get corrected (and logged under "Where the AI was wrong"), and anything unchecked stays marked "not separately cited". Search budgets run out, so expect to finish this over more than one run.
6. **Prune.** Review the list of pages built only from passive clips (section 6.4) and delete the ones that were never real interests.

---

## 8. The deep-dive filing habit

The wiki stays alive because new learning has one place to land.

- `Inbox/Deep dives/` is a drop zone. Paste a chat, export a conversation, jot rough notes or a list of links. One file per dive; putting the topic and date in the name helps.
- Or in any AI chat with vault access, just say **"file this."**

The routine:

1. Match each file to its topic's wiki page (start a new page in the wiki format if there isn't one).
2. Merge **only what's new**: questions into "What I asked", conclusions into "What I worked out", facts into "Distilled answers", errors into "Where the AI was wrong", plus timeline lines and links. No repetition.
3. Bump `updated`, rebuild the index, log it.
4. Delete the merged file from the drop zone. Leave anything unclear and ask.

A `README.md` inside the drop zone holds these instructions, so any session finds them.

---

## 9. Publishing a website from the vault

### 9.1 The pipeline

```
Obsidian (desktop/phone) → private vault repo → GitHub Actions runs tools/build.py
                         → pushes HTML to a public repo → GitHub Pages
```

- **`publish` frontmatter** decides what goes out: `false` (default), or the name of the site.
- **`tools/build.py`** (a few hundred lines of Python with `markdown` and `pyyaml`) turns published notes into pages: interest pages with a filterable index, project cards grouped by category, recipe tiles, photo and painting galleries, and a homepage built from one note per section.
- **Images:** `![[photo.jpg|caption]]` becomes a figure. Every image is re-saved at a capped size with **EXIF and GPS stripped**.
- **Links:** a `[[link]]` to a note that isn't on the same site is removed, text and all, so private note titles never leak. List items that were only such a link disappear too.
- **Workflow:** `.github/workflows/publish.yml` runs on every push to `main`, builds, and pushes to the public site repo using a **fine-grained token limited to that one repo**, stored as an Actions secret. Live in about a minute.

### 9.2 The homepage is notes too

`Website/` holds one note per homepage section (intro, projects, galleries, a code section with repo cards, and so on). Frontmatter sets the type, label, heading and menu name; the body is the section's text. So you can rewrite the homepage from your phone.

Add an **`Edit links.md`** note with direct GitHub edit links to each section, and a **`Website change requests.md`** note where you jot changes one per line; saying "do my website changes" makes the AI apply them all and clear the list.

### 9.3 Guardrails

- `private-only` tag: blocked from every site, even if `publish` is set.
- `politics` tag: never on the real-name site.
- The AI never changes `publish`, and never suggests a batch of notes to publish. You pick each public page by hand.
- Folders whose whole purpose is public (a photo gallery folder) are yours alone to add to.

### 9.4 Optional: a second, anonymous site

If you want a place to write without your name on it, the same build can target a second site. Each note goes to one site or the other, never both, and links between them are stripped. Keep an `IDENTITY.txt` list of words that identify you (name, city, usernames, project names); the anonymous build **fails** if any of them appears, or if a photo still has metadata. It's a cheap, mechanical check that catches mistakes a person would miss.

---

## 10. The career layer

This is where the whole system pays off. A vault that knows your skills, your real interests, your projects and every application you've sent is a **retrieval-augmented generation (RAG) source about you**. The assistant retrieves from your own files before it writes anything, so job matches and resumes come from evidence, not from a model's guess about what sounds good.

### 10.1 The pieces

| File | What it holds |
|---|---|
| `Job hunt/Career profile.md` | Likes, dislikes, constraints (shifts, physical load, travel), a **skills inventory**, trends in the hunt, career paths worth a look. The AI keeps it current and dates each change. |
| `Job hunt/Career handoff.md` (or similar) | The standing reference for any AI doing career work: **skills-honesty rules**, resume rules, interview-coaching preferences. Read before any job task. |
| **Skills-honesty rules** | An exact list of what you must *never* be credited with (things you've only watched, studied, or assisted on), the precise wording for borderline ones ("assisted on…", "first build planned"), plus a confirmed-true list. Rule: if unsure, ask and mark it unconfirmed. |
| `Job hunt/Job hunt.md` | The tracker table: company, role, applied date, status, resume used, link to the application note. A second "to apply" table holds shortlisted jobs. |
| One note per application | From a template: why I liked it, fit and gaps, responses (dated, newest at bottom), and **the full posting text**, because postings disappear. |
| `Resumes/Resume library.md` | Which resume version to start from for each job family, what each one leads with, naming rules, and standing tailoring rules. |
| `Resumes/Project openness.md` | Which projects to show publicly and at what depth for job hunting, plus the checks every repo passes before going public (secrets, personal info, copyright, license/README, opsec). |
| Interest map | Every sustained interest cluster with "evidence of doing vs. only watching", used to find career directions you might not have considered. |

### 10.2 Why it works so well

- **Grounded retrieval.** Every resume line traces back to a file: a confirmed-skills list, a project's design history, a changelog entry. The assistant is told to claim nothing beyond them.
- **It catches inflation.** AI resume writers love to round up ("familiar with" becomes "expert in"). The honesty list is a hard filter against that, and the confirmed-facts file means you only answer each question about your past once.
- **Interest-weighted matching.** Years of measured attention (section 6) say what you'd actually enjoy, not just what you're qualified for. A job that matches both is a much better bet.
- **Consistency.** Some employers use AI screening to look for inconsistencies between a resume, a portfolio and public repos. Because all of them come out of the same vault, they agree.
- **Memory across sessions.** A new AI chat a month later reads the tracker, the profile and the rules, and picks up exactly where the last one left off.
- **No special tooling.** An AI that can read files and `grep` already does good retrieval over plain Markdown with a maintained index. If you outgrow that, parse exports into SQLite with full-text search (FTS5) and an embeddings table; the Markdown stays the source of truth.

### 10.3 The loop

1. **Scan.** "Find jobs near X with better than even odds." The AI searches job boards, reads your profile and honesty rules, and writes a dated scan note ranking picks by stated-requirement fit, each with its one honest gap.
2. **Shortlist.** Each pick gets an application note (posting saved) and a row in the "to apply" table.
3. **Tailor.** The AI copies the closest version from the resume library, reorders sections for the job family (experience first for trades and manufacturing, projects first for startups), and writes only confirmed facts. Anything uncertain is highlighted for you to confirm.
4. **Apply.** Say "applied to X": the row moves to the main table, the note gets its date and status.
5. **Follow up.** Say "heard back from Y": a dated line under Responses, status updated.
6. **Learn.** Trends (what gets replies, what you keep rejecting) go back into the career profile.

### 10.4 Extras that helped

- **A job-title sorter.** A list of a few hundred job titles, from near-fit to deliberately far afield, sorted Yes / Maybe / No in a small interactive page, with the answers copied back into the vault. If you say yes easily, the maybes and nos carry the signal, and patterns show up fast (for example, "hands-on and outdoors: yes; desk-bound: maybe").
- **"Day in the life" future timelines.** A few ordinary good days in different possible futures, each built from the vault's career, money and location notes, to react to ("yes, that" / "no, not that"). Reactions are easier than abstract goals.
- **An interview story bank.** Five to ten true stories in STAR or CARL shape (context, action, result, learning) pulled from the vault, so you can pick one live instead of reciting a script.
- **Blind-screening variants.** Some employers ask for resumes with no name or contact details; keep a note of how to produce one.

---

## 11. Project records

For anything you build, keep three kinds of record next to the project. They double as portfolio material and interview stories.

### 11.1 Design history (written once, looking back)

One file per project, written by an AI from every chat, note and file about it, with a prompt like:

> Lay out the full design history of this project: every idea and how it grew, changed or got dropped. Don't invent anything; write "approx." for unknown dates and mark inferred reasoning "(inferred)". Structure: a 3-sentence summary; a timeline table (date, stage, what changed, why); one section per idea with Origin, Versions (v1 → v2 → current), Why it changed, Status (kept/changed/dropped/parked), Options rejected and why; dead ends and lessons; and a numbered key-decisions list (D1, D2…).

Write it in first person, with a short "My key calls" list up top showing which decisions were yours and which came from an AI assistant. A cleaned-up copy can go in the project's public repo.

### 11.2 Changelog (written as you go)

`<Project>/<Project> - changelog.md`: append-only, newest at the bottom, picking up where the design history stops. Decision numbers continue from it (if the history ended at D12, the next is D13). Entry template:

```markdown
## YYYY-MM-DD | Short title
- **Type:** change / decision / dead end / build / test / fix / idea
- **What changed:**
- **Why:**
- **Origin:** me / design assistant / outside source
- **Decision:** D13 (only for key decisions)
- **Status:** kept / changed / dropped / parked
- **Links:** commit, PR, chat
```

Fix a wrong entry by adding a correction, not by rewriting. Put a short paste-in prompt in each project's AI instructions so every project chat appends entries automatically.

### 11.3 A course for every project ("Project Professor")

If you build with AI help, it's easy to end up with working things you don't fully understand. The fix: give each project's AI a standing prompt to act as a professor. A separate "lecture hall" chat writes a university-style **syllabus** for the project and then full **lectures** on the theory and the real decisions behind it, so you learn the systems while you build them. Files go in `Courses/<Project>/Syllabus.md` and `Lecture NN - <title>.md`, using syllabus and lecture templates. It also makes honest resume wording easy: "I build with AI coding agents and use them to write a university-level course on each project so I learn the systems as I go."

---

## 12. Small tricks that made it work

- **`Order.md` for ordering by number.** Reordering lines on a phone is painful (no drag, awkward cut and paste). One note sets the order of everything on the site with numbered lines (`- 3 Project name`); lowest first, decimals slot in between (`2.5`), unlisted items follow automatically. Editing a number is easy on any screen.
- **Quote every YAML `summary`.** An unquoted colon breaks the build.
- **Raw exports never get committed.** They live in the gitignored `_imports/`; the AI reads them only to draft notes.
- **Always `git pull --rebase` before an AI commits.** You'll be syncing from your phone at the same time.
- **Odd files are work in progress.** Tell the AI that stray notes and empty stubs are yours, not leftovers to clean up.
- **Corrections go into memory immediately.** When you tell the AI "that's wrong" about a fact, it fixes the note *and* records the correction where future sessions will see it (the map file, memory or the honesty list). Otherwise the next session repeats the mistake.
- **`decisions.md`.** A dated one-liner for every decision about the vault itself, and why. Settles "why is it like this?" months later.
- **Templates for everything repeated:** interest, recipe, job application, syllabus, lecture.

---

## 13. Privacy checklist

Before anything leaves the private repo:

- [ ] `publish` set by you, for this specific note.
- [ ] No `private-only` content, no personal names of other people, no addresses or phone numbers.
- [ ] Images stripped of EXIF/GPS (the build does this; check anyway for images added by hand).
- [ ] No secrets in the full Git history (tokens, `.env`, keys). If one was ever committed, rotate it.
- [ ] Commits use your noreply email.
- [ ] Nothing copyrighted you don't have rights to (manuals, paywalled text).
- [ ] For a public repo: a LICENSE and a README explaining what it is and its status.
- [ ] Making a repo public is effectively permanent (forks and caches stay). Decide repo by repo.

---

## 14. Copy-paste starter prompt

Paste this into an AI assistant that can work with files and Git (Claude Code works well):

```
Help me set up an AI-maintained "second brain" in Obsidian. Go one step at
a time, explain each step for a beginner, tell me exactly what I need to
click or run myself, and never put tokens in a file or in chat.

1. A vault of plain Markdown notes, one topic per note, in a PRIVATE GitHub
   repo. Desktop sync with the Obsidian Git plugin (auto pull on); phone
   sync with a git app, using a separate gitignored mobile config folder.
2. A CLAUDE.md map at the root: what each folder is for, what you may and
   may not edit, and named routines (inbox, ingest, query, lint, file a deep
   dive, project changelog). Plus a short MEMORY.md of core facts, and a
   "read this first" file for AI chats without repo access that tells them
   to hand me paste-ready notes with their path.
3. Folders: Inbox/ (with Deep dives/), Interests/ (mine), Notes/ and
   Notes/Wiki/ (yours), Sources/ (read-only), Job hunt/, Resumes/,
   Templates/, tools/, index.md (generated), log.md, decisions.md, and a
   gitignored _imports/ for raw data exports.
4. Every note has frontmatter with publish: false by default. You never
   change it. A private-only tag blocks a note from publishing.
5. Later: parse my Google Takeout (JSON) to find sustained interests by
   distinct weeks, searches and AI chats (not raw view counts, and flag
   topics that are only passive short clips), and draft one Interest note
   per topic. Then build a wiki page per interest with the format: Timeline,
   What I asked, What I worked out, Distilled answers, Where the AI was
   wrong, Background (researched, kept separate), Open threads, Sources.
6. Later: a career layer (career profile, skills-honesty list, job tracker,
   one note per application with the posting saved, resume library) that
   you use as the only source of facts when matching jobs or tailoring
   resumes. Never claim a skill that isn't on the confirmed list.
7. Optional: a Python build script and GitHub Actions workflow that publish
   only marked notes to a GitHub Pages site, stripping image metadata and
   removing links to unpublished notes.

Start with steps 1 to 4 and one example note. Add the rest when I ask.
```

---

*This guide describes a working personal setup in general terms. Adapt the folders and rules to your own life; the parts that matter most are the map file, private-by-default publishing, and keeping what you've done separate from what you've only read about.*
