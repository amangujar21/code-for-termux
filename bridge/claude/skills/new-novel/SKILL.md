---
name: new-novel
description: Create a new novel project from the bundled scene-by-scene harness (voice bible, prose checker, scene cards), then help fill in the premise, cast and first scene card. Use when the user wants to start a new novel, e.g. "/new-novel" or "/new-novel a spy thriller set in Mumbai".
argument-hint: [optional idea or title]
---

Start a new novel. The author's starting idea, if any: $ARGUMENTS

Don't write scene prose here. The goal is a project folder ready for `/scene`.

## 1. Pick the folder
- On Android (`uname -o` prints `Android`, or `/storage/emulated/0` exists), suggest `/storage/emulated/0/Documents/Novels/<Title>` so Obsidian can open it, and ask if their vault is elsewhere. If `/storage/emulated/0` can't be read, tell them to run `termux-setup-storage` in Termux and try again.
- Elsewhere, suggest `<current folder>/<Title>`. Use underscores instead of spaces.
- If the folder already has `novel/bible/voice.md`, it is already a harness project: don't copy, go to step 3.

## 2. Copy the harness
Copy everything in `~/.claude/skills/new-novel/template/` (including `.gitignore`) into the folder without overwriting existing files:
```bash
mkdir -p "<folder>" && cp -Rn ~/.claude/skills/new-novel/template/. "<folder>/"
```
Leave `novel/bible/voice.md`, `voice-profile.json` and `taste.md` as they are: the voice is already calibrated, and `taste.md` grows from the author's corrections.

## 3. Fill in the bible (short interview)
Ask in plain chat messages, one round at a time, 3–5 numbered questions per round. Don't use the AskUserQuestion tool: some clients can't answer it. The author can say "skip" or "you decide"; choose sensibly and say what you chose. Skip anything the idea already answers.
1. **Premise:** title, genre, setting and time; who the protagonist is, what they want, what stands in the way, what happens if they fail.
2. **Cast:** the protagonist plus whoever appears in the first 2–3 scenes. Others are added as they enter.
3. **First scene:** where it opens, who is present, what the POV character wants at line 1, and what has changed by the last line.

Then write:
- `novel/bible/premise.md`: one page at most. Core premise 3–5 sentences, about 3 ground rules, act shape in 6–10 bullets. No full outline.
- `novel/bible/cast.md`: 3 lines per character (Role / Baseline, Voice / Tell, Wants / Leverage).
- `novel/cards/001_<slug>.md` from `novel/cards/_template.md`. **Enters wanting** and **Turn** matter most.

## 4. Hand off
Show the files written and the card, ask for corrections, then tell the author:
- Open a new session **in the project folder** (the harness rules live in its `CLAUDE.md`), then run `/scene novel/cards/001_<slug>.md`.
- The loop: `/scene` → notes and `/fix` → `/ledger` → `/clear` → next card. `/cold-read` every 3–5 scenes.
