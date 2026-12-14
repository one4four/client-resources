# Lift and wipe button (One4Four, client-agnostic)

A portable spec for the One4Four "lift and wipe" button, first drawn for ADI (Dec 2026) from the SimpleSUB button base. Take it to any Webflow project. Values are role names, not brand colours: map each role to that site's own Brand Colors variables.

- Live readout with working samples: https://claude.ai/artifact/Gzh2QNrvC6GHDjP4NJviKc
- Code for the site Head: [button-motion-snippet.html](button-motion-snippet.html)
- Source of truth for the values: the ADI Home prototype (`Home.dc.html` in the ADI presentation artifact), read Dec 14 2026.

## In one paragraph
A small-radius rectangle (0.25em) with a label and an optional square arrow chip. On hover it lifts up and left by 0.25rem onto a solid, no-blur shadow, and a circle of colour wipes in from the point where the cursor entered. Hover in takes 370ms on a spring with one small overshoot (the "shudder"); hover out takes 250ms. A press dips to a quarter of the lift in 60ms and springs back in 190ms. Every motion finishes under 400ms. Under reduced motion, nothing animates: hover shows the lifted, wiped end state at once.

## Anatomy (Webflow)
```
a.button  (+ variant combo, e.g. is-primary)   Button component root, a real link
  div.button_label    label text, z-index 1
  div.button_chip     1em square arrow tile, z-index 1 (visibility prop "Show arrow")
    svg               arrow, stroke currentColor, from the site's approved icon set
  div.button_wipe     the hover circle, z-index 0, pointer-events none, aria-hidden
```
The ADI prototype uses the shorter names `.label` and `.chip`; use the Client-First names above in Webflow.

## Size and shape (one size, em-based so one font-size scales it)
| Property | Value |
|---|---|
| Font size (root) | 1.125rem |
| Label | 0.875em, weight 500, line height 1.25em, inherits the body font |
| Padding | 0.6125em 0.8em |
| Gap label to chip | 0.5em |
| Radius | 0.25em (pair with ~6px card corners, 4px small items) |
| Border | 1px solid, always present (transparent when the variant has none) |
| Chip | 1em square, radius 0.15em, fill = label colour, arrow = fill colour, arrow 0.7em |
| Root | position relative, overflow hidden, isolation isolate, display inline-flex, align-items center |
| Wipe circle | absolute, top 50%, left 50%, width 115%, aspect-ratio 1/1, radius 50%, transform translate(-50%,-50%) scale(0) |
| Lift distance | 0.25rem (variable `Button / Lift`) |

## Button variables
Create a variable collection named **Button** (Webflow then outputs `--button--fill` and so on) with one mode per variant, or set the values on each variant combo. Every value links a Brand Colors variable. No hex.

| Button variable | What it is |
|---|---|
| Fill | resting background |
| Label | text and chip colour |
| Border | 1px border colour (transparent when none) |
| Wipe | the colour that wipes in on hover |
| Shadow | the solid offset shadow on hover |
| Chip Arrow | arrow colour inside the chip (defaults to Fill) |
| Focus Ring | 2px keyboard focus outline |
| Lift | 0.25rem |

## Brand roles (map these to the site's own variables)
| Role | Meaning | ADI example |
|---|---|---|
| `{primary}` | main brand colour | Brand Color / Blue |
| `{primary-dark}` | a darker shade of primary | Brand Color / Blue Dark |
| `{ink}` | near-black text colour | Brand Color / Off Black |
| `{ink-dark}` | a darker shade of ink | Brand Color / Off Black Dark |
| `{base}` | white | Brand Color / White |
| `{tint}` | very light tint of primary | Brand Color / Lt Blue |
| `{line}` | light grey border | Brand Color / Gray |
| `{surface-shade}` | a shade of the page ground, for white buttons | Brand Color / White Shade Beige (or White Shade Blue on blue grounds) |
| `{white-20}`, `{white-50}` | white at 20% and 50% | Primitives / Opacity / White 20, White 50 |

If a site lacks a role (often the two "dark" shades and `{surface-shade}`), get the client's approval, add it to Brand Colors, then link it. Never type it inline.

## Variants
| Variant | Use on | Fill | Label | Border | Wipe | Shadow | Focus ring |
|---|---|---|---|---|---|---|---|
| Primary | light sections, main CTA | `{primary}` | `{base}` | transparent | `{ink}` | `{ink-dark}` | `{primary}` |
| Ink | light sections, secondary | `{ink}` | `{base}` | transparent | `{primary}` | `{primary-dark}` | `{primary}` |
| Outline | light sections, tertiary | transparent | `{ink}` | `{ink}` | `{tint}` | `{ink}` | `{primary}` |
| Nav White | nav and compact | `{base}` | `{ink}` | `{line}` | `{tint}` | `{line}` | `{primary}` |
| White (on dark) | dark sections, main CTA | `{base}` | `{ink}` | transparent | `{tint}` | `{surface-shade}` | `{base}` |
| Ghost (on dark) | dark sections, secondary | transparent | `{base}` | `{white-50}` | `{white-20}` | `{white-20}` | `{base}` |

Outline sets Chip Arrow to `{base}`. Ghost's chip is `{base}` with an `{ink}` arrow.

**Shadow rule.** On filled buttons the shadow is the darker shade of the colour the button turns on hover (its Wipe colour): Primary wipes to ink, so its shadow is ink-dark. On light buttons the shadow matches the border or a shade of the ground. Button colours link Brand Colors directly, so a button does not flip with the section's colour mode; the variant is the switch.

## States and timing
| State | What happens | Timing |
|---|---|---|
| Rest | fill per variant, wipe at scale(0) | |
| Hover in | translate(-lift, -lift) and box-shadow lift lift 0 0 Shadow; wipe grows to scale(1) from the cursor's entry point | 370ms. Lift: `linear(0,.05 12%,.22 30%,.55 50%,1 66%,1.07 76%,.98 88%,1)`, a spring that overshoots 7% once and settles. Wipe: `cubic-bezier(.625,.05,0,1)` |
| Hover out | back to rest; wipe shrinks at its last origin | 250ms. Lift: `cubic-bezier(.55,0,1,.45)`. Wipe: `cubic-bezier(.625,.05,0,1)` |
| Pressed | dips to 25% of the lift, springs to 120%, settles at 100% | 250ms keyframes: 60ms down, 190ms back |
| Keyboard focus | 2px solid Focus Ring outline, 2px offset | instant |
| Reduced motion | no transitions or press animation; hover shows the end state at once | |

Labels never move or change colour on their own. One motion per element.

## What is native and what is code
Native in the Designer, linked to variables: every class, size, colour, border, radius, the hover state's transform and shadow, the wipe circle's rest state, and the Focused (keyboard) outline.

Code, in one sitewide Head block ([button-motion-snippet.html](button-motion-snippet.html), about 3 KB): the wipe on parent hover, the cursor entry point, the exact easing curves (Webflow's menu has neither the spring nor the wipe curve), the press keyframes and the reduced-motion rule. Leave the transition fields on `.button` and `.button_wipe` empty in the Designer so the snippet owns all timing.

The snippet needs approval on each site before it goes in, then lives on that project's Custom Code Snippets page.

## Brief to paste to another project's coordinator
```
Button style for this site: One4Four "lift and wipe" button.
Spec and live samples: https://claude.ai/artifact/Gzh2QNrvC6GHDjP4NJviKc. Code: one4four/client-resources, webflow-standards/buttons/.
1. Build one Button component (props: Variant, Label, Link, Show arrow, Visibility) with classes button, button_label, button_chip, button_wipe and the six variants in the spec.
2. Map the spec's roles ({primary}, {primary-dark}, {ink}, {ink-dark}, {base}, {tint}, {line}, {surface-shade}, {white-20}, {white-50}) to this site's Brand Colors variables. List the mapping for me before building. If a role has no variable, ask me before adding one. Never type a hex.
3. Make a "Button" variable collection (Fill, Label, Border, Wipe, Shadow, Chip Arrow, Focus Ring, Lift 0.25rem) with one mode per variant.
4. Sizes: font 1.125rem, label 0.875em / 1.25em, padding 0.6125em 0.8em, gap 0.5em, radius 0.25em, 1px border, chip 1em.
5. Motion: hover in 370ms (spring with one small overshoot), out 250ms, press 60ms down and 190ms back, all under 400ms, reduced motion shows the end state. Use the snippet in the repo for the parts Webflow cannot do. Show me the snippet and get my approval before adding it to the site.
6. After the build, read the classes back and diff them against the spec before calling it done.
```
