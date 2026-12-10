---
name: design-master
description: "Ink & Signal: a build-ready UI system for apps, plus 15 reference modes from high-taste apps (Finch, corner, Character AI, Blank Spaces, Bump, MyDooors, stoic., Suno, Catzy, Amble, Duolingo, Wise, ElevenLabs, Opal, Jupiter). Gives exact tokens (colour, type, spacing, radius, motion), component specs (button, input, list row, card, tab bar, sheet, empty state), screen recipes (welcome, paywall, home), a Flutter ThemeData mapping, and the anti-patterns that make a UI look generated. Use when designing or building a mobile app UI, choosing a palette or font pairing, picking a design direction, or when the user says 'make it feel like <app>', 'high taste', 'redesign this screen', or 'use Design Master'."
---

# Design Master

A design system you can build from, not a mood board. One structural language, three modes, fifteen reference points.

The look is **Ink & Signal**: flat surfaces, hairline rules, one signal colour, hard offset depth, mono micro-labels, left-aligned type, and motion you feel but do not watch. It is deliberately not glass, not gradient, and not a rounded card stack.

Files:

- `references/system.md`: the tokens, type scale, colour modes, component specs and motion. **Read this before building.**
- `references/screens.md`: welcome, paywall, home, sheet, empty state, list screen recipes.
- `references/flutter.md`: the same tokens as `ThemeData`, plus widget recipes and the stamped button.
- `references/apps.md`: the fifteen app cards, used as reference points inside a mode.
- `preview.html`: the system rendered in a browser. Tokens, type scale, every component and three screen layouts, with a mode switch. Open it to see what the rules produce.

## The method

1. **Name the mode.** Three questions: is this app used in the dark or the day? is it a tool or a place? what is the one thing on screen? That picks Carbon, Paper or Chalk.
2. **Set the tokens.** One signal colour, one paper, one display face. Write them as tokens before you draw anything. Never invent a colour mid-screen.
3. **Lay out with the structure grammar.** Left-aligned, one focal point, hairline rules, mono labels. The structure does not change between projects; that is what makes the output look designed rather than assembled.
4. **Build one screen end to end.** Tokens, components, real copy, real states. Then reuse those components for the second screen. Never sketch four screens and finish none.
5. **Run the output contract.** At the end of this file. It is the definition of done.

## Layer 1: structure (fixed)

These hold in every project and every mode. They are what makes the work recognisable.

- **Rules, not shadows.** Separation is a 1px rule (`--rule`) or a filled block. A blurred drop shadow is a mistake, not a style. Depth is a hard offset or an inversion.
- **Rounded buttons, square everything else.** Buttons are capsules: `--r-btn:999px`, a white base, an ink label, a 1px ink rule. Inputs and chips keep `--r:4px`, containers `8px`, full-bleed blocks `0`. No 20px corners, and no pill on anything that is not a button.
- **Left-aligned.** Headlines, labels and body copy start at the same left edge. Centred layouts are reserved for a single empty state.
- **One focal point per screen.** A number, a name, an object, a photo. Everything else is quieter than it.
- **The label-and-rule device.** A mono uppercase label with a hairline that fills the remaining width. It is the system's signature; use it for every section break.
- **Mono for meta.** Times, counts, prices, units, statuses, keys. Tabular numerals for anything that changes.
- **Type scale is a decision, not a default.** Three sizes minimum, five maximum, on a fixed ratio. Display sizes are tight (`-0.03em`), body is loose (`1.5`).
- **44px targets.** Anything a thumb hits is at least 44 by 44. Never smaller, including icon buttons and close buttons.
- **Motion is mechanical.** 120 to 260ms, ease-out. Presses move. Nothing bounces, breathes or floats.
- **Both modes from one token set.** Dark is pure `#000`. Light is pure `#fff` or paper `#f7f5f1`. Never grey-blue, never navy.

## Layer 2: the mode (per project)

Pick one. The mode sets paper, ink and the signal; the structure stays.

| Mode | Paper / ink | Feels like | Use for |
|---|---|---|---|
| **Carbon** | `#000` / `#fff` | focused, tool-like, night | attendance, dashboards, camera screens, anything used in the dark |
| **Paper** | `#fff` / `#000` | editorial, calm, day | forms, records, onboarding, reading |
| **Chalk** | `#f7f5f1` / `#14110e` | warm, soft, analog | lifestyle, journaling, anything with photography |

**One signal per product.** It marks the primary action and the current state, nothing else. Five that work on all three modes:

| Signal | Hex | Text on it | Reads as |
|---|---|---|---|
| Vermilion | `#ff4a1c` | `#000` | urgent, printed, confident |
| Cobalt | `#2b4bff` | `#fff` | technical, trustworthy |
| Magenta | `#e6007a` | `#fff` | loud, editorial |
| Acid | `#c8f751` | `#000` | energetic, sport |
| Amber | `#ffb020` | `#000` | warm, caution |

If the brand already has a colour (a logo, a van, a shopfront), that colour is the signal and everything else follows. Do not add a second accent.

**Type, three roles, free fonts only:**

| Role | First choice | Alternates | Use |
|---|---|---|---|
| Display | Archivo 700/800, width 100-125, `-0.03em` | Instrument Serif, Bricolage Grotesque, Fraunces | headlines, hero numbers, the one big statement |
| UI | Inter Tight, or the platform face | Manrope, Archivo, system-ui | every label, paragraph and control |
| Mono | JetBrains Mono | IBM Plex Mono, DM Mono | section labels, meta, prices, numerals, keys |

Two faces is normal, three is the maximum, and the mono is a texture rather than a third voice. Never set body copy in the display face. Never use a display face below 20px.

## Using the app cards

`references/apps.md` holds fifteen apps with their palettes, type and screen patterns. They are reference points, not templates.

- Use them to settle a **mood** ("calm like stoic.", "bold like Wise") and to steal a **mechanic** (how a paywall explains the trial, how home holds one object).
- Then express it through the structure and the tokens. The card's hex values are sampled approximations; do not paste them in as-is when the mode already gives you paper, ink and a signal.
- Name the two references you used and what you took from each, in one line, before you build.
- Never copy a logo, mascot, illustration or wordmark. Never name your product after theirs.

## Anti-patterns (the tells that make a UI look generated)

- Indigo or violet gradients, and a purple glow behind the primary button.
- Glassmorphism on everything: frosted cards, blurred blobs, translucent layers with no reason.
- Three equal cards in a row, because a layout needed three things.
- Emoji as icons, emoji as bullets, emoji in headings.
- Every element at the same rounded radius, usually 16 or 20px, including the buttons.
- Blurred drop shadows on flat surfaces, and a shadow on every card.
- Centred everything: headline, paragraph, two buttons, all in the middle.
- Placeholder copy left in ("Lorem", "Your text here", "Description").
- A generic system-blue link inside an otherwise custom palette.
- Five accent colours competing on one screen. One signal, one paper, one ink.
- Animations longer than 300ms on a control, or a bounce on a press.
- Grey-blue dark mode (`#1c2333`) instead of pure black, and a navy panel on a black page.
- An empty state that says "No data" instead of what to do next.
- A paywall that hides the price, the trial length, or how to cancel.

## The output contract

A screen is finished when all of these are true:

1. **Tokens written down.** Paper, ink, rule, signal, three type sizes, radius, one motion duration. As CSS custom properties or Dart constants, not as hex scattered through the file.
2. **One focal point**, and it is the biggest thing on the screen.
3. **Three states**: default, loading, and empty or error. A screen with only a happy path is half a screen.
4. **Real copy.** Real labels, real numbers, real empty-state text.
5. **Focus visible.** A keyboard focus ring on every control, using the signal colour.
6. **Both modes.** Carbon and Paper at minimum, from the same tokens, with no colour that only works in one.
7. **Checked at 360px wide.** Nothing clipped, nothing under 44px, no horizontal scroll, the focal point still first.
8. **Contrast**: body text at least 4.5:1 against its own background, large display text at least 3:1, and the signal never used as text on paper without checking it.
9. **No item from the anti-pattern list.**
10. **The one-line note**: which references you used and what you took.

## Checking it on a phone

Most of this work is judged on a phone, so check there before saying it is done:

- 360px wide, one thumb. Can you reach the primary action? Is anything under 44px?
- Read the screen in two seconds: can you tell what it is for?
- Rotate the type scale down one step and see if it still works. If it does, the original was too big.
- Turn on a large system font size. Does the layout survive, or does the label collide with the rule?
- Look at it in bright light: does the hairline still read? `--rule` at 14% alpha disappears outdoors; use `--rule-2` for anything that must be seen.
- Tap every control once: no state should stay latched after the finger lifts.

Credit: the app-card idea comes from the "DESIGN.md of 20 high taste apps" post by @jaimintf on Threads; app screens from Appllama. See the README. Hex values in the cards were sampled from swatch dots and are close, not exact.
