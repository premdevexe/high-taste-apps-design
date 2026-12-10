# System reference

Everything here is copy-paste. Tokens first, then type, then components, then motion. CSS is written for the web; `flutter.md` maps the same values to `ThemeData`.

## 1. Tokens

Paste this once, at the root. Switching a mode is one attribute: `data-mode="carbon" | "paper" | "chalk"`.

```css
:root{
  /* mode: paper (default) */
  --paper:#ffffff;
  --paper-2:#f5f3ef;          /* raised surface */
  --wash:#ececec;             /* hover wash, progress fill: one step off the paper */
  --ink:#000000;              /* foreground, rules that must read, strongest fill */
  --ink-soft:#333333;         /* body copy */
  --ink-mute:#6b6b6b;         /* meta, labels, disabled */
  --rule:rgba(0,0,0,.14);     /* hairlines: dividers, section rules */
  --rule-2:rgba(0,0,0,.34);   /* borders that must survive bright light */
  --signal:#ff4a1c;           /* the one accent */
  --signal-ink:#000000;       /* text that sits on the signal */

  /* type */
  --font-display:"Archivo",system-ui,sans-serif;
  --font-ui:"Inter Tight","Archivo",system-ui,-apple-system,"Segoe UI",sans-serif;
  --font-mono:"JetBrains Mono",ui-monospace,SFMono-Regular,Menlo,monospace;

  /* geometry */
  --r:4px;                    /* inputs, chips, small controls */
  --r-btn:999px;              /* buttons: capsule */
  --btn-base:#ffffff;         /* the button's own pair; it does not flip with the theme */
  --btn-ink:#000000;
  --r-2:8px;                  /* containers, sheets */
  --stamp:3px;                /* hard offset depth */
  --pad:20px;                 /* screen side padding */
  --gap:16px;                 /* rhythm between blocks */

  /* motion */
  --dur-1:120ms;              /* colour, micro */
  --dur-2:180ms;              /* state change */
  --dur-3:260ms;              /* entrance, roll */
  --ease:cubic-bezier(.2,.8,.2,1);
  --ease-roll:cubic-bezier(.6,0,.2,1);
}
[data-mode="carbon"]{
  --paper:#000000; --paper-2:#0b0b0b; --wash:#1c1c1c;
  --ink:#ffffff; --ink-soft:#d6d6d6; --ink-mute:#8f8f8f;
  --rule:rgba(255,255,255,.16); --rule-2:rgba(255,255,255,.42);
}
[data-mode="chalk"]{
  --paper:#f7f5f1; --paper-2:#efece5; --wash:#e7e3da;
  --ink:#14110e; --ink-soft:#3a352f; --ink-mute:#6f685e;
  --rule:rgba(20,17,14,.16); --rule-2:rgba(20,17,14,.36);
}
```

Rules for tokens:

- `--ink` is the foreground in every mode. Components never hardcode `#000` or `#fff`; that is what makes both modes free.
- `--signal` never changes with the mode. A signal that shifts between light and dark is two colours pretending to be one.
- A fourth colour is a bug. If a screen seems to need one, it needs a different tone of ink.

## 2. Type

```css
.t-display{font:800 clamp(34px,9vw,56px)/1 var(--font-display); letter-spacing:-.035em}
.t-title  {font:700 24px/1.15 var(--font-display); letter-spacing:-.02em}
.t-head   {font:600 17px/1.3 var(--font-ui); letter-spacing:-.005em}
.t-body   {font:400 15px/1.5 var(--font-ui)}
.t-small  {font:400 13px/1.45 var(--font-ui); color:var(--ink-soft)}
.t-label  {font:600 10px/1 var(--font-mono); letter-spacing:.14em; text-transform:uppercase; color:var(--ink-mute)}
.t-meta   {font:400 11px/1 var(--font-mono); letter-spacing:.06em; color:var(--ink-mute)}
.t-num    {font:800 clamp(44px,12vw,72px)/.92 var(--font-display); letter-spacing:-.045em; font-variant-numeric:tabular-nums}
```

| Role | Size | Face | Tracking | Used for |
|---|---|---|---|---|
| Display | 34-56 | display | -0.035em | the screen's one statement |
| Title | 24 | display | -0.02em | section or screen name |
| Head | 17 | UI | -0.005em | row titles, card titles |
| Body | 15 | UI | 0 | paragraphs, explanations |
| Small | 13 | UI | 0 | secondary copy, help text |
| Label | 10 | mono uppercase | 0.14em | section breaks, field labels |
| Meta | 11 | mono | 0.06em | counts, times, units, keys |
| Num | 44-72 | display | -0.045em | hero numbers, balances, scores |

- Five sizes on a screen is the ceiling. If you need six, one of them is decoration.
- Numbers that update use `tabular-nums`, or the layout jitters on every change.
- Never set a paragraph in the display face, and never set a display headline in mono.

## 3. Spacing

`4 / 8 / 12 / 16 / 24 / 32 / 48 / 64`. Nothing between those steps.

- Screen side padding `--pad` (20px). Nothing touches the edge except a full-bleed image or a rule.
- Blocks are separated by `--gap` (16px) inside a group and `32px` between groups.
- A control is 44px tall minimum; a list row is 56px; a primary button is 52px.
- Vertical rhythm comes from the type scale, not from margins invented per screen.

## 4. Components

### Section header (the signature device)

```css
.sec{display:flex; align-items:center; gap:12px; margin:32px 0 12px}
.sec h2{font:600 10px/1 var(--font-mono); letter-spacing:.14em; text-transform:uppercase; color:var(--ink-mute); margin:0; white-space:nowrap}
.sec::after{content:""; flex:1; height:1px; background:var(--rule)}
```

```html
<div class="sec"><h2>This week</h2></div>
```

The rule fills whatever space is left, so the same device works at any width. Use it for every section break instead of a card or a gap.

### Button

The full family lives in the button skill: base, four variants, four sizes, five states, twelve interactions. The shape is fixed: a white capsule (`--btn-base`), `1px solid var(--btn-ink)`, `--r-btn:999px`, `3px 3px 0 0 var(--ink)` hard offset, 44px minimum. The button is the one control with a rounded side; everything else stays square. Its white base and ink label are the same in light and dark, so the page flips and the button does not.

```css
.btn{
  position:relative; display:inline-flex; align-items:center; justify-content:center; gap:.5em;
  min-height:44px; padding:0 18px;
  border:1px solid var(--btn-ink); border-radius:var(--r-btn);
  font:600 14px/1 var(--font-ui); color:var(--btn-ink); background:var(--btn-base);
  box-shadow:3px 3px 0 0 var(--ink);
  cursor:pointer; overflow:hidden; -webkit-tap-highlight-color:transparent;
  transition:transform var(--dur-2) var(--ease),box-shadow var(--dur-2) var(--ease),
             background-color var(--dur-2) var(--ease),color var(--dur-2) var(--ease);
}
.btn:active{transform:translate(3px,3px); box-shadow:0 0 0 0 var(--ink)}
.btn:focus-visible{outline:2px solid var(--signal); outline-offset:2px}
.btn--primary{background:var(--signal); color:var(--signal-ink)}
.btn--ink{background:var(--btn-ink); color:var(--btn-base); border-color:var(--ink)}  /* the irreversible action only */
.btn--ghost{background:transparent; color:var(--ink); border-color:var(--rule-2); box-shadow:none}
.btn--ghost:hover{background:var(--wash)}
.btn[disabled]{opacity:.38; box-shadow:none; transform:none}
```

One primary per screen. The filled-ink variant is reserved for the one action you cannot undo, so a screen with Delete has no other filled-ink control. In dark mode that black capsule takes a 1px `var(--ink)` edge so it does not vanish into the page.

### Field

```css
.field{display:flex; flex-direction:column; gap:8px}
.field label{font:600 10px/1 var(--font-mono); letter-spacing:.14em; text-transform:uppercase; color:var(--ink-mute)}
.field input, .field textarea, .field select{
  min-height:44px; padding:12px 14px;
  border:1px solid var(--rule-2); border-radius:var(--r);
  background:var(--paper); color:var(--ink);
  font:400 15px/1.4 var(--font-ui);
}
.field input:focus-visible{outline:2px solid var(--signal); outline-offset:1px; border-color:var(--ink)}
.field .hint{font:400 11px/1.4 var(--font-mono); color:var(--ink-mute)}
.field[data-error] input{border-color:var(--signal)}
```

Labels sit above the field in mono, never inside it as a floating placeholder. A placeholder is not a label: it disappears exactly when someone needs it.

### List row

```css
.row{display:flex; align-items:center; gap:12px; min-height:56px; padding:10px 0; border-bottom:1px solid var(--rule)}
.row .name{font:600 15px/1.2 var(--font-ui); flex:1; min-width:0; overflow:hidden; text-overflow:ellipsis; white-space:nowrap}
.row .meta{font:400 11px/1 var(--font-mono); color:var(--ink-mute); letter-spacing:.06em}
```

Rows are separated by a rule, not by a card. No shadow, no radius, no gap. A list of five rows is one block.

### Card

```css
.card{border:1px solid var(--ink); border-radius:var(--r-2); padding:18px}
.card--quiet{border-color:var(--rule); background:var(--paper-2)}
```

A card is a bordered block, and there is at most one per screen. If everything is a card, nothing is.

### Hero number

```css
.hero{display:flex; align-items:baseline; gap:8px}
.hero b{font:800 clamp(44px,12vw,72px)/.92 var(--font-display); letter-spacing:-.045em; font-variant-numeric:tabular-nums}
.hero span{font:400 11px/1 var(--font-mono); letter-spacing:.06em; color:var(--ink-mute)}
```

```html
<p class="hero"><b>08:42</b><span>CHECKED IN</span></p>
```

The number is the screen. Everything under it is a rule and a list.

### Status chip

```css
.chip{display:inline-flex; align-items:center; gap:6px; padding:4px 8px; border:1px solid var(--rule-2); border-radius:var(--r); font:600 10px/1 var(--font-mono); letter-spacing:.1em; text-transform:uppercase; color:var(--ink-soft)}
.chip--on{border-color:var(--ink); color:var(--ink)}
.chip--alert{background:var(--signal); border-color:var(--signal); color:var(--signal-ink)}
.chip i{width:6px; height:6px; border-radius:50%; background:currentColor}
```

Status is a word, not a colour alone. Colour-blind users read the label.

### Tab bar

```css
.tabbar{
  display:grid; grid-template-columns:repeat(4,1fr);
  border-top:1px solid var(--rule); background:var(--paper);
  padding:6px 0 calc(6px + env(safe-area-inset-bottom));
}
.tabbar a{display:flex; flex-direction:column; align-items:center; gap:4px; padding:8px 0; text-decoration:none; color:var(--ink-mute); font:600 10px/1 var(--font-mono); letter-spacing:.08em; text-transform:uppercase}
.tabbar a[aria-current]{color:var(--ink)}
.tabbar a[aria-current] svg{background:var(--ink); color:var(--paper); border-radius:var(--r)}
```

A flat bar with a top rule, four items, and a filled square behind the active icon. Not floating, not glass, not a pill. It never hides on scroll.

### Sheet

```css
.sheet{border-top:1px solid var(--ink); border-radius:var(--r-2) var(--r-2) 0 0; background:var(--paper); padding:12px var(--pad) calc(20px + env(safe-area-inset-bottom))}
.sheet .grab{width:36px; height:3px; background:var(--rule-2); border-radius:2px; margin:0 auto 14px}
```

Sheets come from the bottom with a 1px ink top rule and a 36x3 grab handle. No blur behind them: dim the page with `rgba(0,0,0,.5)`.

### Empty state

```css
.empty{padding:32px 0; border-top:1px solid var(--rule)}
.empty h3{font:600 17px/1.3 var(--font-ui); margin:0 0 6px}
.empty p{font:400 13px/1.5 var(--font-ui); color:var(--ink-mute); margin:0 0 16px; max-width:34ch}
```

Left-aligned, says what to do next, offers one button. "Nothing here yet" is not an empty state; "No punches this week. Check in to start the record." is.

### Toast

```css
.toast{
  position:fixed; left:var(--pad); right:var(--pad); bottom:calc(var(--pad) + env(safe-area-inset-bottom));
  display:flex; align-items:center; gap:10px; padding:14px;
  background:var(--ink); color:var(--paper); border-radius:var(--r);
  font:400 12px/1.4 var(--font-mono); letter-spacing:.02em;
}
```

## 5. Motion

| What | Duration | Easing |
|---|---|---|
| Colour, opacity, micro feedback | `--dur-1` 120ms | `--ease` |
| Press, state change, rule draw | `--dur-2` 180ms | `--ease` |
| Entrance, sheet, two-line roll | `--dur-3` 260ms | `--ease-roll` |
| Screen transition | 260-320ms | `--ease` |

- Animate `transform`, `opacity`, `background-color`, `color`, `box-shadow`. Never `width`, `height`, `top` or `left` on interaction.
- No bounce, no spring, no float. If a motion needs a curve to explain itself, it is too long.
- One motion idea per screen. A screen where everything slides is a screen with no hierarchy.
- Reduced motion: durations to `0.001ms`, keep every end state.

```css
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:.001ms!important;animation-iteration-count:1!important;transition-duration:.001ms!important;scroll-behavior:auto!important}
}
```

## 6. Accessibility floor

- Focus ring: `2px solid var(--signal)` with `2px` offset on every control. Never `outline:none`.
- Contrast: body text 4.5:1, large display text 3:1, rules and icons that carry meaning 3:1. `--rule` at 14% alpha is decoration only.
- Targets: 44x44 minimum, 8px apart.
- Never signal meaning with colour alone: pair it with a word or an icon.
- Live regions for anything that changes without a tap: check-in result, sync state, countdown.
- The label of a control is its accessible name. If the visible label disappears (a collapsing button), keep `aria-label`.

## 7. Flutter

`flutter.md` has the mapping: tokens as `const` doubles and `Color` values, a `ThemeData` that strips Material's defaults, and widget recipes for the stamped button, hairline row, section rule, tab bar and hero number. Read it before writing Dart, because Flutter's defaults (elevation shadows, pill buttons, ink splash, 48px tap target) fight this system on purpose and each one has to be turned off explicitly.
