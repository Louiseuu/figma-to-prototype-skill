# figma-to-prototype

A Claude skill that converts Figma mockup screen images into a clickable HTML prototype for usability testing.

## What it does

Give Claude your exported Figma screens and a simple flow description — it builds a single self-contained HTML file that looks like your design and lets testers click through the flow. No coding required.

## Features

- **Single HTML file** — works offline, no server needed, shareable by email or Netlify Drop
- **Reconstructs UI from images** — matches colors, layout, typography, and component styles
- **Full interactivity** — hover effects, text inputs, checkboxes, dropdowns, dialogs
- **Smart navigation** — click targets wired to the correct screens, back button with history
- **Validation states** — supports error highlighting, message panels, and inline validation logic
- **Group-level validation** — e.g. ensure all fields in a section are filled or all empty before saving
- **Dynamic indicators** — e.g. ✅ counted indicator appears when a quantity is entered, disappears when cleared

## How to use

1. Export your Figma screens as PNG files
2. Tell Claude the file paths and describe the flow:
   ```
   Screen 1 (Login): clicking "Login" → Screen 2
   Screen 1 (Login): clicking "Sign Up" → Screen 3
   Screen 2 (Dashboard): clicking "Settings" → Screen 4
   ```
3. Claude builds the prototype and saves it as `index.html`

## Sharing the prototype

- **Offline**: double-click `index.html` to open in any browser
- **Online**: drag `index.html` to [netlify.com/drop](https://app.netlify.com/drop) — get a live `https://` link in seconds, works on any device

## Inputs

| Input | Format | Notes |
|---|---|---|
| Screen images | PNG (1x or 2x) | Export from Figma, name them clearly |
| Flow description | Plain text | Describe what each click does |
| Display format | Mobile / Tablet / Desktop | Claude defaults to desktop for enterprise apps |

## Example output

A fully interactive HTML prototype with:
- Pixel-close recreation of your Figma screens
- Clickable navigation between screens
- Working form fields, checkboxes, and dropdowns
- Error states and validation messages
- Back navigation

## Installation

This is a [Claude Code skill](https://github.com/anthropics/claude-code). To install:

1. Copy `SKILL.md` into your Claude skills directory:
   ```
   ~/.claude/skills/figma-to-prototype/SKILL.md
   ```
2. The skill will automatically trigger when you mention Figma mockups, prototypes, or usability testing in Claude Code.
