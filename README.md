# Danny's Personal AI Operating System — Starter Kit

Turn any AI assistant into a long-term collaborator instead of a goldfish. One prompt, a short interview, and your AI builds you a plain-text "operating system" it can read at the start of every session.

## Quick start

1. Open [`SETUP_PROMPT.md`](SETUP_PROMPT.md) and copy the whole file (use the copy button on the raw view).
2. Paste it into a fresh conversation with your AI of choice — Claude, ChatGPT, Gemini, or any other. Best with one that can read/write files in a folder on your computer.
3. Answer the interview (six short stages, ~20–30 minutes). Say "default" or "skip" freely.
4. The AI builds the full system. Read the generated `00_Operating_Manual.md` — it's short, and it's the contract everything else depends on.

## What this is

A method for working with AI where your context lives in plain-text files that *you* own, not in any one AI's memory. Every session, the AI reads an entry-point file, which points it to a master manual, which points it to the one authoritative file for whatever topic comes up. Switch platforms tomorrow and nothing is lost — the files are the system.

## The logic behind it

The design rests on four principles, and understanding them matters more than the folder names.

**One source of truth per fact.** Every domain (career, finance, health, each project) has exactly one canonical file. When the same fact appears in two places, one copy inevitably goes stale, and the AI will confidently use the wrong one. So volatile facts — figures, titles, prices, dates — live only in their canonical file; everything else references it. If the AI finds a contradiction, the rule is: canonical file wins, flag the stale copy, never silently pick.

**Autonomy scaled by reversibility, not difficulty.** The AI acts freely on anything reversible (reading, drafting, analyzing — "Green"). Anything that changes a recorded fact or sends something externally requires a shown diff and your one-line approval ("Amber"). Anything irreversible — money, applications, final sends — the AI only prepares; you execute ("Red"). This is what lets you delegate heavily without waking up to a rewritten finance file.

**Asymmetric friction between capture and canon.** A `Raw/` folder accepts anything with zero organizing effort, and the AI can compile it freely. But promoting anything into a canonical file always goes through review. Cheap in, careful up.

**A learning loop.** Corrections, new preferences, and settled decisions get logged to a dated `_Lessons.md`, and the AI proposes the matching canonical-file edit for approval. This is the difference between a static notes folder and a system that stops repeating its mistakes.

## Things to look out for

**Privacy is your call, file by file.** These files will contain whatever you put in them, and any AI you point at them will read them. Share only what you're comfortable committing to disk, keep the folder out of anything public, and think before adding sensitive identifiers (full financials, medical records, other people's information).

**Guard the Amber rule from day one.** The single most common failure is letting the AI "helpfully" update a canonical file without showing a diff. Correct it the first time it happens and log the correction to `_Lessons.md` — the system's integrity depends on this habit.

**Stale copies are the main disease.** Whenever you notice the same fact in two files, fix it immediately: keep the canonical copy, delete or point the other at it.

**Start sessions from the files, not from memory.** AI platform memory features are convenient but drift. The rule "pull the canonical file at the start of any domain conversation" exists because a confident answer from stale recall is worse than a slow one from the file.

**Back it up.** Plain text is durable, but only if it exists in two places. Cloud sync or a simple git repo is enough.

**Keep it small at first.** Two or three domains and a couple of projects beat a sprawling structure full of empty TODO files. Add folders when real work demands them — the structure is meant to grow from use, not be filled in upfront.

**Date-stamp everything logged.** Lessons, decisions, and notes are only useful with dates, and AIs misremember dates — the manual instructs the AI to check the actual current date before writing one.

## License

MIT — use it, adapt it, share it. See [`LICENSE`](LICENSE).
