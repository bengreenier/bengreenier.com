---
name: bengreenier.com
description: Neo-brutalism. Flat saturated color, thick black borders, hard shadows, things that press like keys.
colors:
  cream: "#fff4dc"
  paper: "#ffffff"
  ink: "#111111"
  yellow: "#ffd23f"
  blue: "#4d7cff"
  green: "#3ddc84"
  orange: "#ff7a2f"
typography:
  display:
    fontFamily: "'Bricolage Grotesque Variable', ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(4.25rem, 26vw, 17rem)"
    fontWeight: 800
    lineHeight: 0.8
    letterSpacing: "-0.04em"
  title:
    fontFamily: "'Bricolage Grotesque Variable', ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(3rem, 11vw, 9rem)"
    fontWeight: 800
    lineHeight: 0.85
    letterSpacing: "-0.04em"
  project-name:
    fontFamily: "'Bricolage Grotesque Variable', ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(2.1rem, 6.5vw, 5.25rem)"
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: "-0.03em"
  lede:
    fontFamily: "'Bricolage Grotesque Variable', ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(1.35rem, 2.6vw, 2.15rem)"
    fontWeight: 450
    lineHeight: 1.25
  body:
    fontFamily: "'Bricolage Grotesque Variable', ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(1.05rem, 1.4vw, 1.25rem)"
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "'Bricolage Grotesque Variable', ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.95rem"
    fontWeight: 650
    lineHeight: 1.3
rounded:
  none: "0"
spacing:
  gutter: "clamp(1rem, 4vw, 3.5rem)"
  stack: "clamp(1.5rem, 4vw, 3rem)"
  row: "clamp(0.5rem, 2vw, 1.25rem)"
components:
  pebble-primary:
    backgroundColor: "{colors.vermilion}"
    textColor: "{colors.ink-on-vermilion}"
    rounded: "{rounded.none}"
    padding: "0.75em 1.4em 0.8em"
  pebble-primary-hover:
    backgroundColor: "#ff7a33"
    rounded: "{rounded.none}"
  pebble-quiet:
    backgroundColor: "rgb(11 13 11 / 0.92)"
    textColor: "{colors.paper}"
    rounded: "{rounded.none}"
    padding: "0.75em 1.4em 0.8em"
  project-row:
    backgroundColor: "rgb(11 13 11 / 0.92)"
    textColor: "{colors.paper}"
    rounded: "{rounded.none}"
    padding: "clamp(1rem, 2.5vw, 1.6rem) clamp(1rem, 3vw, 2.25rem)"
  project-row-hover:
    backgroundColor: "{colors.ground}"
---

# Design System: bengreenier.com

## Overview

Neo-brutalism. A cream page with a faint dot grid. Flat blocks of saturated color sit on it, each with a 3–4px black border and a hard black offset shadow. Everything is square. The name is two color slabs set slightly askew: "Ben" on yellow and "Greenier" on green. Anything you can press (buttons, nav, project cards) sinks into its shadow on hover and fully on tap or click, like a physical key. There's no background animation: the press is the motion.

## Colors

- **Cream** `#fff4dc`: the page, with a dot grid of ink at 14% opacity.
- **Paper** `#ffffff`: text blocks (bio, intro, card bodies).
- **Ink** `#111111`: all text, borders and shadows.
- **Yellow** `#ffd23f`, **blue** `#4d7cff`, **green** `#3ddc84`, **orange** `#ff7a2f`: flat block colors. Ink text passes 4.5:1 on all four.
- Project card headers are colored by language: blue for TypeScript, orange for Rust, green for game mods.

### Named Rules
- **No Pink, No Rounding.** Ben vetoed both.
- **Ink on Color.** Text on a color block is always ink, never white.

## Typography

Bricolage Grotesque Variable at normal width. Display text is weight 800 with tight tracking (-0.04em). Body text is weight 450–650.

## Elevation & Depth

Hard offset shadows only: `6px 6px 0` on blocks and buttons, `10px 10px 0` on the big title slabs. There's no blur anywhere.

## Components

- **Button:** yellow (primary), orange (main CTA) or paper (quiet), with a 3px border and a 6px shadow. Hover (fine pointers) and keyboard focus move it 3px into its shadow. `:active` moves it the full 6px, so the shadow disappears.
- **Project card:** a paper block with a colored header bar holding the name and arrow, a blurb, and bordered tags. It presses like a button.
- **Title slab:** a heading word in a thick-bordered color block, rotated 1–2°.

## Do's and Don'ts

### Do:
- Gate hover effects behind `(hover: hover) and (pointer: fine)`. Touch gets only the tap press.
- Keep `prefers-reduced-motion`: it removes the press transition.
- Run all copy through the `no-ai-slop` skill.

### Don't:
- Don't use blur, gradients, glows or rounded corners.
- Don't set white text on the color blocks.
