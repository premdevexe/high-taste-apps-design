# 🎨 Design Master

> A design system your agent can build from. Ink & Signal: flat surfaces, hairline rules, one signal colour, hard offset depth. Plus 15 reference modes from apps people screenshot.
>
> Curated by Prem Effects (Prem).

Most "design skills" hand an agent a mood board and hope. This one gives it tokens, component specs, screen recipes, a Flutter mapping and a list of the patterns that make a UI look generated. The reference cards are there to pick a direction, not to be copied.

## ✨ What's inside

```
design-master/
├── SKILL.md                 # the method, the structure rules, anti-patterns, output contract
└── references/
    ├── system.md            # tokens, type scale, components (CSS), motion, accessibility
    ├── screens.md           # welcome, paywall, home, one action, list, form
    ├── flutter.md           # the same tokens as ThemeData + StampedButton and widget recipes
    └── apps.md              # 15 app cards: mode, palette, type, screen patterns
```

- 🧱 **One structure, three modes**: Carbon (pure black), Paper (pure white), Chalk (warm paper). Same rules in all three.
- 🎯 **One signal colour** per product, from a set of five that work on every mode.
- 📐 **Tokens, not vibes**: colour, type, spacing, radius, motion, written as CSS custom properties and Dart constants.
- 🧩 **Component specs**: button family, field, list row, card, section rule, status chip, tab bar, sheet, empty state, toast.
- 🖨️ **A distinct look**: 1px rules, capsule buttons on a white base, 4px corners everywhere else, hard offset shadows, mono micro-labels, left-aligned type. Not glass, not gradients, not rounded cards everywhere.
- 🚫 **Anti-patterns**: the specific tells that make a UI look generated, so the agent can avoid them by name.
- 📱 **Flutter-ready**: `ThemeData` that strips Material's shadows, ripples and pills, plus a `StampedButton` widget.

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
mkdir -p .claude/skills/design-master   # or .agent/skills/design-master
cp -r high-taste-apps-design/design-master/. .claude/skills/design-master/
```

**Anything else**: paste `SKILL.md` and the four reference files into your agent's system prompt or project instructions. `system.md` is the one that must be included.

**Look at it first**: open `preview.html` in a browser. It renders the tokens, the type scale, every component and three screen layouts, and you can flip between the three modes.

## 💬 Use it

- "Design the check-in screen for our staff app. Use Design Master, Carbon mode."
- "Redesign this dashboard. It looks AI-generated; fix that with Design Master."
- "Make the paywall feel like Opal, but in Paper mode."
- "Pick a palette and fonts for a calm journaling app, then give me the tokens."
- "Map these tokens to a Flutter ThemeData."

The agent picks a mode, sets the tokens, builds one screen end to end, then reports which references it used and what it took.

## 📱 Flutter

`references/flutter.md` carries the tokens as a `ThemeExtension`, a `ThemeData` that removes Material's elevation, tint and splash, a `StampedButton`, a hairline row, the section rule and the hero number. It also maps each of the twelve button interactions to its Flutter approach and names the traps (`ListTile` padding, `Card` shadows, `TextField` underlines, text scaling).

## ⚠️ Notes

- The mode palettes and the five signals are chosen to hold contrast on both black and white. Check any brand colour you substitute against the paper it sits on.
- Fonts named in the system are free: Archivo, Inter Tight, Manrope, Instrument Serif, Bricolage Grotesque, JetBrains Mono, IBM Plex Mono, DM Mono. The app cards also mention licensed faces (Clash Display, Aeonik, Neue Montreal, Visuelt Pro, Wise Sans, SF Pro); pick the free fallback listed in the card.
- Hex values in the app cards were sampled from the swatch dots in the source images, so they are close, not exact.
- Use the cards as inspiration. Do not copy logos, mascots, illustrations or brand names.
- The original post says 20 apps. 15 were readable in the shared carousel, so this skill covers those 15.

## 🙏 Credit

- Original post: **"DESIGN.md of 20 high taste apps. prompt & skill for ur agent"** by [@jaimintf](https://www.threads.com/@jaimintf) on Threads: https://www.threads.com/share/BBZksjIgfy
- App screens come from the [Appllama](https://appllama.io) design library. They also publish their own full skills and MCP: https://github.com/Appllama/appllama-skills
- Not affiliated with any of the apps listed. All names and brands belong to their owners.

If this helped, drop a ⭐.
