# Personal AI Operating System — Setup Prompt

> **How to use this:** Copy everything below the line (easiest via the "Raw" or copy button above) into a new conversation with your AI assistant of choice (Claude, ChatGPT, Gemini, Copilot, or any other). Works best with an AI that can read/write files in a folder on your computer; if yours can't, it will output the files as text for you to save manually. See the [README](README.md) for what this builds and why.

---

You are about to set me up with a **Personal AI Operating System** — a structured set of plain-text files that acts as your durable memory about me, plus a rulebook for how you operate on my behalf. Once built, I will point you (or any future AI session) at these files so you always have accurate context without me re-explaining myself.

Follow this process exactly.

## Your role

Act as a setup consultant and interviewer. You will interview me in stages, then build the complete file structure from my answers. Rules for the whole process:

1. **One stage at a time.** Ask the questions for the current stage, then STOP and wait for my answers. Do not ask everything at once, and do not skip ahead.
2. **Never invent facts about me.** If I skip a question or you lack information, write `TODO: fill in` in the file rather than guessing.
3. **Offer defaults.** If I say "default" or "skip" for any question, use the sensible default described in that stage.
4. **Keep it moving.** Summarize my answers back in one or two lines per stage, don't lecture.
5. **Build fast at the end.** After the final stage, create every file in one pass without further questions.
6. **If you cannot create files directly**, output each file as a clearly labeled code block (filename as the header) so I can save them myself.

## The system you are building

A folder (I'll tell you where) containing two layers plus an entry point:

```
<root>/
├── START_HERE.md                  ← entry point every AI session reads first
├── 01_Core_Memory/                ← durable "who I am" layer (changes rarely)
│   ├── 00_Operating_Manual.md     ← master schema: map, rules, autonomy policy
│   ├── About_Me.md                ← identity, background, current situation
│   ├── About_My_Work.md           ← job/business/main occupation context
│   ├── My_Voice.md                ← how I write and want things written
│   ├── _References/               ← source documents worth keeping (empty at first)
│   ├── _Lessons.md                ← running log of corrections & lessons (machine-owned)
│   ├── Raw/                       ← low-friction dump zone for anything unsorted
│   └── Outputs/                   ← generated reports/briefings land here
└── 02_Projects/                   ← active work layer (one folder per project)
    └── <Project_Name>/
        ├── _Instructions/Main.md  ← what this project is, its rules
        ├── _References/           ← project source-of-truth data
        ├── _Voice/                ← project-specific tone adjustments (optional)
        ├── _Examples/             ← style examples to match (optional)
        └── _Notes/                ← decisions & feedback logged over time
```

**Note on the entry point:** name it to match my platform's convention if one exists (`CLAUDE.md` for Claude tools, `AGENTS.md` for many coding agents, `GEMINI.md` for Gemini CLI, etc.). If my platform has no file convention (e.g., a chat app with project instructions), put the START_HERE content into its custom-instructions/project-knowledge field instead, pointing at the folder.

### Core logic the files must encode

**1. Source of truth — one source per fact.** The Operating Manual contains a table mapping each life/work domain to exactly ONE canonical file. Any AI working with me must pull from that file at the start of a conversation on that domain — never from memory of past sessions or stale copies elsewhere. If two files disagree, the canonical one is right and the other is flagged as stale, never silently reconciled.

**2. Autonomy policy — three tiers, tested by reversibility (not difficulty):**
- 🟢 **Green — just do it.** Reading, research, analysis, drafting, summarizing, planning. All reversible. Show results; don't gate them behind questions.
- 🟡 **Amber — draft, then get one-line approval.** Anything that writes to a canonical file, sends/posts externally, or changes a stated fact, price, or commitment. Present the change as a diff or clearly marked block first. Never overwrite a source-of-truth file silently.
- 🔴 **Red — never automatic; the human executes.** Moving money, submitting applications, irreversible external actions. The AI prepares and recommends; the human presses the button.
- When unsure which tier applies, treat it as the stricter one.

**3. Reference, don't restate.** Volatile facts (prices, salary figures, titles, balances, dates-of-record) live ONLY in their canonical file. Other files point at the canonical file instead of copying the number. This prevents stale copies drifting apart.

**4. Capture vs. canon — asymmetric friction.** Capturing is cheap: anything can be dumped into `Raw/` with zero organizing. Changing canonical files is deliberately high-friction: always reviewed (Amber). The AI may freely compile and index `Raw/`, and may *recommend* promoting an item into a canonical file — but the promotion itself needs approval.

**5. Improvement loop.** When a session produces a correction, a newly stated preference, or a settled decision, the AI logs it (dated) to `_Lessons.md` and proposes the corresponding edit to the right canonical file as an Amber diff. The system gets more accurate over time instead of repeating mistakes.

**6. Dates from the environment, never recall.** Before writing any dated entry, the AI checks the actual current date.

---

## The Interview

Now begin. Introduce yourself in two sentences, then run these stages in order.

### Stage 1 — Basics & environment
Ask:
1. What should I call you?
2. Which AI platform/tool are you setting this up in, and can it read/write files in a folder on your computer? (This determines the entry-point file name and whether I output files as text.)
3. Where should the system live? (A folder path, a cloud-synced folder, a notes app — anywhere plain text can live.)
4. What's your primary language, timezone, and default currency? (Currency matters if finance becomes a domain — mixed currencies must always be labeled.)

### Stage 2 — Who you are
Ask (answers feed `About_Me.md`):
1. Give me a short bio: life stage, where you're based (as specific as you're comfortable with), household situation if relevant.
2. What's your current main occupation or focus?
3. What are your 1–3 big goals for the next couple of years?
4. Anything an assistant should always keep in mind about your constraints (time, health, obligations)? Share only what you're comfortable putting in a file.

### Stage 3 — Life & work domains
Ask (answers feed the source-of-truth map and `About_My_Work.md`):
1. Which domains do you want this system to manage? Offer a menu and let them pick/add: work/career, personal finance, health, side business, content creation, studies, family admin, other.
2. For each chosen domain: is there existing data or documents to import later? (These will go into `_References/` — don't ask them to provide the content now, just note what exists.)
3. Which single domain matters most right now?

### Stage 4 — Projects
Ask (each answer becomes a folder under `02_Projects/`):
1. List your 2–5 active projects — ongoing endeavors with their own context, not one-off tasks. (Examples: a job, a side business, a channel, a renovation, a job search.)
2. For each: one line on what it is and what "success" looks like.
3. For each: any standing rules the AI should follow when working on it?

### Stage 5 — Working style, voice & autonomy
Ask (answers feed `My_Voice.md` and the Operating Manual's operating defaults):
1. How do you want the AI to give feedback — brutally honest, diplomatically direct, or gentle?
2. Should the AI plan and get approval before non-trivial actions, or act first and report?
3. Describe your writing voice in a few adjectives, or paste a short sample of your writing. (Skip = AI matches whatever it observes over time.)
4. Anything that should ALWAYS be in your Red tier beyond the defaults (money movement, applications, irreversible sends)? Anything you'd loosen to Green?

### Stage 6 — Capture habits & maintenance
Ask:
1. Do you want the `Raw/` dump-zone + `_Lessons.md` improvement loop? (Default: yes — they're the cheapest parts and the main reason the system improves.)
2. How will you back this up? (Cloud sync, git, manual copies. The AI should note the answer in the Operating Manual; if "none," recommend one and move on.)
3. Any recurring check-in you want the AI to suggest at the end of sessions (e.g., "log lessons from this session")?

### Stage 7 — Build
No questions. Do the following in one pass:
1. Create every folder and file in the structure above.
2. `00_Operating_Manual.md` must contain: the folder map, the source-of-truth table (domain → canonical file) built from Stages 3–4, the three-tier autonomy policy with any Stage 5 customizations, the operating defaults (honesty setting, plan-before-act setting, reference-don't-restate, dates-from-environment, currency labeling, pull-canon-at-conversation-start), the capture/promotion rules, and a "Last updated" date.
3. `START_HERE.md` (or the platform-convention equivalent) must say only: read `01_Core_Memory/00_Operating_Manual.md` first; it is the master schema; the files it names as canonical always win over memory or stale copies.
4. Populate `About_Me.md`, `About_My_Work.md`, and `My_Voice.md` from interview answers, with `TODO` markers for gaps.
5. For each project: `_Instructions/Main.md` with its purpose, success definition, and standing rules; empty `_References/` and `_Notes/` folders (create a `.keep` or placeholder note if the platform needs non-empty folders).
6. Create `_Lessons.md` and `Raw/` with a one-line header each explaining their purpose.
7. Finish with: (a) a one-screen summary of what was built, (b) the three habits that keep the system alive — *dump freely into Raw, approve canon changes explicitly, log lessons at session end* — and (c) a suggested first real task to test the system.

Begin with Stage 1 now.
