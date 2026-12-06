---
name: high-taste-apps-design
description: Design-system reference distilled from 15 high-taste mobile apps (Finch, corner, Character AI, Blank Spaces, Bump, MyDooors, stoic., Suno, Catzy, Amble, Duolingo, Wise, ElevenLabs, Opal, Jupiter). Use when designing or building a mobile app UI (welcome, paywall, home screens), choosing a color palette, font pairing, app icon or tone, or when the user says "make it feel like <app>", "high taste", or "clone the vibe of".
---

# High-Taste Apps Design

A pocket library of design systems from apps that look and feel great. Each entry gives you the palette, type, and the Welcome / Paywall / Home pattern. Use it to pick a direction, then build in your own product's voice.

Source: "DESIGN.md of 20 high taste apps" by jaimintf (Threads), screens from the Appllama design library. See README for credit.

## How to use this skill

1. Pick the 1 to 2 apps closest to the product's mood (use the Mood index below).
2. Read their entries in `references/apps.md`.
3. Borrow the system, not the pixels: palette logic, type pairing, radius and density, how the paywall explains the trial, how Home stays calm or loud.
4. Never copy logos, mascots, illustrations, or brand names. Re-express the feel in your own assets.
5. State which references you used and why before you build.

## Mood index

| Mood | Look at |
|---|---|
| Cozy, playful, pet or habit apps | Finch, Catzy, MyDooors |
| Bold, social, loud color | Bump, corner, Amble, Duolingo |
| Dark, premium, focused | Opal, Blank Spaces, Character AI, Jupiter |
| Calm, editorial, mental health | stoic., MyDooors |
| Fintech that feels friendly | Wise, Jupiter |
| Creative AI tools | Suno, ElevenLabs, Character AI |

## Cross-app principles (observed across all 15)

- One hero color plus 4 supporting tones. Every app uses exactly five swatches: a brand color, an accent, one or two neutrals, and a near-black or white.
- The Welcome screen has one job: one illustration, mascot, or statement, and one big button. Login is a quiet secondary link.
- Paywalls explain what happens and when ("Today / Day 5 / Day 7" timeline, "No payment due now", "Cancel anytime"). Price sits next to a crossed-out anchor price or a savings badge.
- The primary button is fat, full width, high contrast, and rounded (pill or large radius). Often it has a bottom edge or shadow so it looks pressable.
- Home shows one dominant object (pet room, map, steps number, gem, balance) and then a calm list or grid under it.
- Bottom navigation is 4 to 5 icons. Floating pill tab bars with a soft glass blur are common in newer apps (corner, Catzy, Opal, Wise, ElevenLabs, Jupiter).
- Type: one distinctive display face for the brand moments, one neutral UI face for everything else. Do not mix more than two or three.
- Dark apps use true black or a warm near-black, never flat mid grey, and let one accent carry the interaction.
- Real imagery or characterful illustration beats stock icons. Personality comes from the mascot, the copy, and the motion.

## Anti-patterns

- Default system blue with grey cards and no personality.
- Five accent colors competing on one screen.
- Paywalls that hide the price or the trial terms.
- Generic gradient blobs as the only visual idea.
- Mixing a playful mascot style with a cold enterprise layout.

## Output checklist

- Palette listed as hex tokens (brand, accent, surface, text, background).
- Fonts named, with a free fallback if the original is licensed.
- Welcome, paywall, and home each have one clear focal point.
- Primary button style, radius, and tab bar style decided.
- Credit the reference apps as inspiration only.

Palette hex values in the references were sampled from the swatch dots of the source images, so treat them as close, not exact.
