# 🎨 Design Master

> Teach your AI agent to design like the apps people screenshot. 15 real design systems, one drop-in skill.
>
> Curated by Prem Effects (Prem).

Palettes, fonts, and Welcome / Paywall / Home patterns from **Finch, corner, Character AI, Blank Spaces, Bump, MyDooors, stoic., Suno, Catzy, Amble, Duolingo, Wise, ElevenLabs, Opal and Jupiter**. Your agent stops making generic blue-and-grey UIs and starts making things with taste.

## ✨ What's inside

```
design-master/
├── SKILL.md              # the skill: when to use, principles, anti-patterns, checklist
└── references/
    └── apps.md           # 15 app cards: palette, fonts, screen patterns
```

- 🎯 **Mood index**: pick the right reference (cozy, bold, dark premium, calm, fintech, creative AI)
- 🧩 **Cross-app principles**: what all 15 apps do the same
- 🚫 **Anti-patterns**: what to avoid
- ✅ **Output checklist**: tokens, fonts, buttons, tab bar decided before building

## 🚀 Install

Works with any agent that reads the `SKILL.md` convention.

**Claude Code**
```bash
git clone https://github.com/premdevexe/high-taste-apps-design.git
mkdir -p ~/.claude/skills/design-master
cp -r high-taste-apps-design/design-master/. ~/.claude/skills/design-master/
```

**Project-level (Claude Code, Antigravity, others)**
```bash
mkdir -p .claude/skills   # or your agent's skills folder, e.g. .agent/skills
mkdir -p .claude/skills/design-master
cp -r high-taste-apps-design/design-master/. .claude/skills/design-master/
```

**Anything else**: paste the contents of `SKILL.md` and `references/apps.md` into your agent's system prompt or project instructions.

## 💬 Use it

Just ask:

- "Design a habit tracker welcome screen. Use the Design Master skill."
- "Make my paywall feel like Opal."
- "Pick a palette and fonts for a calm journaling app."
- "Give me Home screen options in the style of Wise and Jupiter."

The agent picks 1 to 2 references, borrows the system (not the pixels), and tells you which ones it used.

## ⚠️ Notes

- Hex values were sampled from the swatch dots in the source images, so they are close, not exact.
- Fonts like Rubik, Inter, Manrope, and Pangolin are free. Others (Clash Display, Aeonik, Neue Montreal, Visuelt Pro, Wise Sans, SF Pro) are licensed, so pick a free fallback.
- Use these as inspiration. Do not copy logos, mascots, or illustrations.
- The original post says 20 apps. 15 were readable in the shared carousel, so this skill covers those 15.

## 🙏 Credit

- Original post: **"DESIGN.md of 20 high taste apps. prompt & skill for ur agent"** by [@jaimintf](https://www.threads.com/@jaimintf) on Threads: https://www.threads.com/share/BBZksjIgfy
- App screens come from the [Appllama](https://appllama.io) design library. They also publish their own full skills and MCP: https://github.com/Appllama/appllama-skills
- Not affiliated with any of the apps listed. All names and brands belong to their owners.

If this helped, drop a ⭐.
