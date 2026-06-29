---
name: catalyst-awakening-comic
description: |
  Full 12-issue comic series "Catalyst: The Awakening" — a sci-fi superhero story
  spanning 4 arcs (3 issues each). HTML-rendered comic pages with cinematic panel
  layouts, character art, and animated GIF moments. Complete story bible, character
  sheets, and per-issue panel scripts included.
triggers:
  - "catalyst awakening"
  - "comic series"
  - "superhero comic"
  - "catalyst comic"
od:
  mode: prototype
  platform: desktop
  scenario: design
  preview:
    type: html
    entry: index.html
  design_system:
    requires: false
  example_prompt: |
    Generate the next issue of Catalyst: The Awakening — continue from Arc 2
    Issue 5, picking up after Nova escapes the Nexus ambush and meets Soren.
---

# Catalyst: The Awakening — Comic Series

A 12-issue sci-fi superhero comic about Dr. Elena Nova Chen, a quantum
physicist who discovers an ancient energy artifact and is transformed into
humanity's first true Catalyst — a living conduit between dimensions.

## Series Structure

| Arc | Issues | Title | Logline |
|-----|--------|-------|---------|
| 1 | #1–3 | The Spark | Discovery, transformation, first powers |
| 2 | #4–6 | Rising Shadows | Hunted, allies found, training begins |
| 3 | #7–9 | The Convergence | Ancient truth revealed, epic battle |
| 4 | #10–12 | New Dawn | Final confrontation, transcendence |

## Files

```
catalyst-awakening-comic/
├── SKILL.md              ← you are here
├── index.html            ← series landing page
├── story-bible.md        ← full characters, world, lore
├── arc1/
│   ├── issue-01.html     ← The Spark: Origin
│   ├── issue-02.html     ← The Spark: Awakening
│   └── issue-03.html     ← The Spark: First Steps
├── arc2/
│   ├── issue-04.html     ← Rising Shadows: Hunted
│   ├── issue-05.html     ← Rising Shadows: Allies
│   └── issue-06.html     ← Rising Shadows: The Awakened
├── arc3/
│   ├── issue-07.html     ← The Convergence: Ancient Secrets
│   ├── issue-08.html     ← The Convergence: Battle Lines
│   └── issue-09.html     ← The Convergence: The Price
├── arc4/
│   ├── issue-10.html     ← New Dawn: Breaking Point
│   ├── issue-11.html     ← New Dawn: Catalyst
│   └── issue-12.html     ← New Dawn: Epilogue
└── assets/
    ├── covers/           ← AI-generated cover art
    └── gifs/             ← Animated moment GIFs
```
