---
name: figma-to-prototype
description: Convert Figma mockup screen images into a clickable HTML prototype for usability testing. Use this skill whenever the user wants to turn design screens, mockups, or Figma exports into an interactive prototype, clickable demo, usability test, or navigable HTML file. Trigger when the user mentions Figma, mockup screens, design images, prototype, usability testing, or clickable demo — even if they just say "make this clickable", "I want to test this with users", or "can testers click through this".
---

The user provides exported screen images from a Figma mockup (typically 5–10 screens per flow) and a plain-text description of the navigation flow. Produce a **single self-contained HTML file** that looks like their designs and lets testers click through the flow — suitable for unmoderated usability testing.

## What you're building

A usability test prototype, not production code. The goal is:
- Testers see screens that closely match the Figma designs
- Clicking the right elements advances through the flow
- Interactive elements behave realistically: hover states, text inputs, checkboxes, dropdowns
- The file is completely self-contained — one HTML file, no server needed, shareable by email or Netlify Drop

## Step 1: Gather inputs

Ask the user to provide:

1. **Screen images** — export each screen from Figma as PNG. Name them clearly: `01-login.png`, `02-dashboard.png`, etc.

2. **Flow description** — plain text like:
   ```
   Screen 1 (Login): clicking "Login" → Screen 2
   Screen 1 (Login): clicking "Sign Up" → Screen 3
   Screen 2 (Dashboard): clicking "Settings" → Screen 4
   ```

3. **Display format** — ask whether it should look like a mobile phone frame, tablet, or full browser page. Default to full browser for desktop/enterprise apps (like SAP Fiori), mobile frame for consumer mobile apps.

If they provide images without a flow description, ask before proceeding. Don't guess navigation — wrong click targets ruin the test.

**Tip on file paths**: If the user provides a folder path, read all images in it. On Mac they can drag files into the terminal to get paths, or use Option+right-click → "Copy as Pathname".

## Step 2: Analyze the screens

Before writing any code, read every screen image carefully:

- Identify all interactive elements: buttons, links, form fields, checkboxes, dropdowns, toggles, table rows
- Note the visual style: color palette, font weights, spacing, component shapes, header/footer patterns
- Map each interactive element to its destination screen per the flow description
- For elements NOT in the flow description, make them interactive but non-navigating (inputs you can type in, checkboxes that toggle, dropdowns that open)
- Identify any **validation states** shown (error highlights, message panels, inline errors) — these are separate screens or states to wire up

## Step 3: Build the HTML prototype

### Architecture

Single HTML file. All screens are `<div>` elements; JavaScript shows one at a time.

```html
<div class="screen active" id="screen-1"> ... </div>
<div class="screen" id="screen-2"> ... </div>

<script>
  const navHistory = [];
  function goTo(id) {
    const current = document.querySelector('.screen.active');
    if (current) { navHistory.push(current.id); current.classList.remove('active'); }
    document.getElementById(id).classList.add('active');
    window.scrollTo(0, 0);
  }
  function goBack() {
    if (!navHistory.length) return;
    const prev = navHistory.pop();
    document.querySelector('.screen.active').classList.remove('active');
    document.getElementById(prev).classList.add('active');
  }
</script>
```

```css
.screen { display: none; }
.screen.active { display: flex; flex-direction: column; min-height: 100vh; }
```

### Recreating the visual design

Reconstruct each screen in HTML/CSS to match the images:

- **Layout**: CSS Grid or Flexbox to match the spatial arrangement
- **Colors**: sample exact hex values from the images
- **Typography**: match font weights, sizes, hierarchy; use system fonts or Google Fonts
- **Spacing**: replicate padding, margins, gaps closely
- **Components**: buttons, cards, nav bars, tables, form elements — match shape, size, visual style
- **Icons**: use emoji or simple inline SVG sized to match; never leave icon spots blank
- **Tables**: if the design has a data table, reproduce the columns, group rows (bold headers), and row structure

The goal is "close enough that a tester believes they're looking at the real product."

### Interactive elements

Make ALL of these work throughout:

**Buttons & rows:**
```css
button, tr.clickable { cursor: pointer; transition: opacity 0.15s, transform 0.1s; }
button:hover { opacity: 0.85; transform: translateY(-1px); }
button:active { transform: translateY(0); }
tr.clickable:hover td { background: #f0f6ff; }
```

**Text inputs**: real `<input>` / `<textarea>` elements, styled to match, with placeholder text from the mockup. Use `min="0"` for numeric quantity inputs.

**Checkboxes**: styled `<input type="checkbox">` — visually check/uncheck on click. Use `accent-color` to match the brand color.

**Dropdowns**: `<select>` styled to match, populated with options visible in the mockup.

**Counted/status indicators**: if the design shows a ✔ icon that appears when a field is filled, wire this with an `onblur` handler:
```js
function updateCounted(input) {
  const hasValue = input.value !== '' && Number(input.value) >= 0;
  const icon = input.closest('tr').querySelector('.check-icon');
  if (icon) icon.style.display = hasValue ? 'inline' : 'none';
  if (hasValue) { input.classList.remove('error-highlight'); }
}
```

### Validation states

If the mockup shows error states (red-highlighted fields, message panels, error banners):

- **Don't create a separate duplicate screen** for the error state. Instead, show/hide error UI within the same screen using JavaScript.
- Use `data-*` attributes to group fields logically (e.g., `data-bin="A-01-08"` for table rows belonging to the same group).
- On Save, run validation, highlight only the problematic fields, show the messages panel — keep all typed values intact.
- Re-run validation live on `onblur` so errors clear as the user fixes them.

**Bin-level validation pattern** (useful for inventory/counting apps):
```js
// Each group must be ALL filled or ALL empty — no partial groups allowed
// At least one group must be fully filled to save
function validateGroups() {
  // collect inputs by group via data attributes
  // check each group: all filled = ok, all empty = skip, partial = error
  // if any errors: highlight empty fields, show message panel, stay on screen
  // if no errors and at least one filled: navigate to success screen
}
```

### Dialogs / modals

For popup dialogs shown in the mockup:

```html
<div class="overlay" id="my-dialog" onclick="closeOnOverlay(event)">
  <div class="dialog" onclick="event.stopPropagation()">
    <!-- dialog content -->
    <div class="dialog-footer">
      <button onclick="closeDialog()">Cancel</button>
    </div>
  </div>
</div>
```

```css
.overlay { display:none; position:fixed; inset:0; background:rgba(0,0,0,0.4); z-index:200; align-items:center; justify-content:center; }
.overlay.active { display:flex; }
```

Escape key should close any open dialog: `document.addEventListener('keydown', e => { if (e.key==='Escape') closeDialog(); })`.

### Back navigation

Add a back button to the shell header (or top-left corner). Wire it to the `goBack()` history function. Show/hide it depending on whether there's history:

```js
function updateBackBtn() {
  document.getElementById('backBtn').style.display = navHistory.length ? 'block' : 'none';
}
```

### Sharing

After delivering, tell the user:
1. **Offline**: double-click to open in any browser — no internet needed
2. **Share via Netlify Drop**: rename to `index.html`, go to [app.netlify.com/drop](https://app.netlify.com/drop), drag and drop — get a live `https://` URL in seconds, works on any device
3. **Or**: email the file directly as an attachment

## Step 4: Quality check

Before delivering:

- [ ] Every screen in the flow description is present and reachable
- [ ] Every navigable element described works correctly
- [ ] All inputs accept text, checkboxes toggle, dropdowns open
- [ ] Back button works on every screen
- [ ] Error states show correctly and clear when fixed
- [ ] Dialogs open and close (including Escape key and clicking outside)
- [ ] File opens by double-click with no server needed
- [ ] No external URLs in `<img src>` — file must work fully offline

## Tips

- **Preserve visual hierarchy** — if the original has a prominent CTA, make it equally prominent. Testers should be drawn to the same elements as in the real product.
- **Keep transitions subtle** — 150–200ms fade between screens is enough. Usability tests measure task completion, not animation.
- **Sticky headers/footers** — if the design has a persistent shell header or footer bar, implement it once outside the screen divs so it doesn't flash on navigation.
- **Don't duplicate screens for error states** — handle validation inline. Duplicating creates maintenance headaches and data-loss bugs (typed values disappear when switching screens).
- **Quantity inputs**: always use `min="0"` and `type="number"` for numeric fields.
