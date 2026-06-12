# 🔄 session-handoff — never lose context to `/clear` again

**A [Claude Code](https://claude.com/claude-code) skill that turns your dying session into a perfect briefing for the next one.**

![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-d97757)
![Type](https://img.shields.io/badge/type-skill-blueviolet)

![Demo: structured handoff summary in the terminal](assets/demo-handoff.svg)

---

## 😩 The problem

Long Claude Code sessions degrade. The context window fills up, auto-compaction kicks in, quality drops. The fix is well known — `/clear` and start fresh — but then you lose:

- ❌ The decisions you already made (and *why*)
- ❌ Which files matter and which are noise
- ❌ Background processes still running (orphaned dev servers, anyone?)
- ❌ The thing you were *just about* to do

So you either keep grinding in a degraded session, or you spend 10 minutes re-explaining everything to the fresh one.

## ✨ The fix

Say **"wrap up"** before you `/clear`. The skill produces a structured, battle-tested handoff with **9 mandatory sections**:

| Section | Why it matters |
|---|---|
| 📌 Where it started | Original ask + constraints, 2-3 sentences |
| ✅ Decisions locked + shipped | What's done and *why* — no re-litigating |
| 📂 Key files for next session | Absolute paths, ordered by "read this first" |
| ⚙️ Running state | Background shell IDs **with kill commands**, dev servers, branches |
| 🧮 Token budget | Where the session ended, when to compact next |
| 🚧 Blocked by | What's waiting on a human decision |
| 🔍 Verification | Commands + expected output to confirm work |
| 🗃️ Deferred + open questions | What was consciously pushed to later |
| ▶️ Exact pickup command | One paste → fresh session continues exactly where you left off |

## ⚡ Install

```bash
# project-level
git clone https://github.com/txampa/claude-skill-session-handoff.git
mkdir -p your-project/.claude/skills/session-handoff
cp claude-skill-session-handoff/SKILL.md your-project/.claude/skills/session-handoff/

# or global (every project)
mkdir -p ~/.claude/skills/session-handoff
cp claude-skill-session-handoff/SKILL.md ~/.claude/skills/session-handoff/
```

## 🚀 Use

Any of these in a Claude Code session:

> "session handoff" · "wrap up" · "hand off" · "let's wrap up"

Claude reviews the **full conversation** (not just the last 3 turns), pulls state from plan files, todos, and background processes, and prints the handoff **in chat** — then you `/clear`, paste the pickup command, and keep moving.

## 🧠 Design principles

- **Chat-only output.** Never writes files, never pollutes your repo or memory.
- **Never invents state.** Empty section → explicit `none`. A handoff you can't trust is worse than no handoff.
- **Absolute paths always.** The next session may start in a different working directory.
- **Kill commands included.** Orphaned background processes are the #1 silent killer of fresh sessions.
- **No retrospectives, no hype.** Terse engineering tone — it's a briefing, not a blog post.

## 🤝 Pairs well with

- A `<120K tokens/session` discipline — hand off at ~60% of the window *before* auto-compaction degrades quality
- [claude-code-security-kit](https://github.com/txampa/claude-code-security-kit) — hardened permissions + anti-secret hooks for the sessions themselves

---

## ⭐ Like it?

If this saved you one re-explanation, star the repo — and PRs with template improvements are welcome.

Built by [@JeanOnCode](https://x.com/JeanOnCode) · MIT
