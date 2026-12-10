# Screen recipes

Six screens that cover most of an app. Each one lists what it is for, the order of blocks, the focal point, and the copy rules. The structure is fixed; the mode and the signal come from the tokens.

Every screen: `--pad` side padding, safe areas respected, a section header for each block, and one focal point.

---

## Welcome

**Job:** say what the app is in one line and get out of the way.

```
[ 24px top space ]
mono label            the product's category, e.g. "ATTENDANCE"
display headline      2 lines maximum, states the outcome
small paragraph       one sentence of what happens next, 34ch max
[ flex spacer ]
primary button        full width, 52px
quiet link            "Already have an account" / "Sign in"
mono meta             version, legal, or the company name
```

- The headline is a statement, not a slogan: "Mark attendance with your face." not "Welcome to the future of work."
- One illustration, photo or object at most, and it sits above the headline, never behind it.
- No carousel, no three-slide onboarding before the value is clear. If you need three slides, the headline is wrong.
- The primary button is the only signal-coloured thing on the screen.

---

## Paywall

**Job:** explain the offer so plainly that nobody feels tricked.

```
mono label            "PLAN" or the plan name
display headline      what they get, not what it costs
hero number           the price, tabular, with the period in mono
mono timeline         3 steps: today, mid-trial, charge day, joined by a 1px rule
small list            what is included, 3 to 5 lines, no feature dump
primary button        "Start 7 days free"
quiet line            "No payment due today. Cancel any time in Settings."
```

- The price is a hero number, not a small grey line. Hiding it is the fastest way to lose trust.
- The timeline is a vertical 1px rule with 6px dots, mono labels to the right. Not icons, not a gradient bar.
- One plan is highlighted, and only with the signal colour. Never colour all three.
- The cancellation line sits under the button, in `--ink-soft`, always visible without scrolling on a 360px screen.

---

## Home

**Job:** answer "where do I stand right now" in one glance, then let them act.

```
top bar               name or screen title, plus one icon action at most
hero block            the one number or state that matters, display size
chip row              status words, mono, max 3
section header        "Today"
list rows             hairline separated, 56px each
primary action        fixed at the bottom, above the tab bar
```

- The hero is a number, a name, or an object. It is never a carousel and never a grid of six equal tiles.
- Order by what the person opens the app for. For a shift app that is today's status, not last month's chart.
- No more than three chips. A screen of badges has no hierarchy.
- The bottom action stays put; it does not hide on scroll and it does not float over content with a blur.

---

## One action (check-in, submit, scan)

**Job:** one control, one result, no ambiguity.

```
mono label            the action and the context, e.g. "CHECK IN / 09:00"
display headline      what the user is about to do
capture area          camera, form or confirmation block, square, hairline framed
status line           mono, tells them exactly what the system is doing
primary button        the action, 52px, full width
quiet link            the way out
```

- The button label changes with the state: `Check in` → `Checking…` (busy, disabled) → `Checked in 09:02` (done, with the time).
- Never leave the user staring at a spinner with no words. The status line says what is happening.
- Success is an ink block with the result in it, not a green toast in the corner.
- Failure is a signal-bordered block that says what to do next: "Face not matched. Move into better light and try again."

---

## List

**Job:** show a set of records with one obvious way to narrow it.

```
top bar               title + count in mono
filter row            chips, one active
section header        month or category
rows                  name, meta right-aligned, optional chevron
empty state           in place of the rows, never below them
```

- The count is mono and next to the title: `Leave requests · 12`.
- Rows show the primary fact first, the secondary fact right-aligned in mono. No paragraph inside a row.
- Filters are chips, not a segmented control with five options, and the active one is the only filled chip.
- Group by month with a section header, not by repeating the date on every row.

---

## Form

**Job:** collect the minimum, in the order the person thinks.

```
mono label            "NEW REQUEST"
display headline      the outcome: "Request leave"
fields                one per line, label above, 44px, 16px apart
helper text           mono, under the field that needs it
error                 under the field, signal colour, says how to fix it
primary button        full width at the bottom
quiet link            cancel
```

- One column. Never two fields side by side on a phone.
- Ask for the least that completes the job. Every extra field is a reason to abandon.
- Validate on blur, not on every keystroke, and never clear what the person typed.
- The submit button is disabled only while submitting, not while the form is incomplete. Show the error on submit instead; a dead button with no explanation is worse than a message.

---

## Copy rules

- Sentence case for everything except mono labels, which are uppercase.
- Numbers carry units: `09:02`, `3 days`, `₹1,299/mo`.
- Buttons are verbs: "Check in", "Request leave", "Save changes". Never "Submit", "OK", "Continue" when a verb exists.
- Empty states say what to do next, in one sentence.
- Errors say what happened and what to do, in that order. No error codes in the main line; put them in the mono meta if support needs them.
- No exclamation marks, no "Oops", no jokes in a failure path.
