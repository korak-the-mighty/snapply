# Snapply Phase 01 — Implementation Specification
# For: Claude Code
# Author: Claude (Technical Lead)
# Updated after template source review

---

## Overview

Build the first working version of Snapply: a browser-based document editor where users
pick a template, edit text directly inside the document, and print to PDF.

No backend. No authentication. No persistence. A polished, self-contained front-end app.

**Critical architectural principle**: Snapply is the frame, not the document. The product
UI (toolbar, home screen, shell) uses the Snapply design language. Document templates are
completely independent design systems — they own their own typography, spacing, layout, and
colors. Nothing from the Snapply UI leaks into a template.

---

## Tech Stack

| Concern         | Choice              | Reason                                              |
|-----------------|---------------------|-----------------------------------------------------|
| Framework       | React (Vite)        | Fast setup, component model suits template system   |
| Styling         | CSS Modules         | Scoped styles; templates stay isolated from UI      |
| Routing         | React Router v6     | Two routes only; lightweight                        |
| Rich text       | contenteditable     | Native undo/redo, zero dependencies, WYSIWYG-safe   |
| PDF export      | window.print()      | Perfect WYSIWYG fidelity; no library needed         |
| Font loading    | Google Fonts + CDN  | Karla (UI); templates load their own fonts          |

No state management library. React useState is sufficient for Phase 1.

---

## Project Structure

```
snapply/
├── public/
│   └── favicon.svg
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── styles/
│   │   ├── global.css          # CSS variables, resets, print rules (UI only)
│   │   └── fonts.css           # Karla import for UI
│   ├── pages/
│   │   ├── Home/
│   │   │   ├── Home.jsx
│   │   │   └── Home.module.css
│   │   └── Editor/
│   │       ├── Editor.jsx
│   │       └── Editor.module.css
│   ├── components/
│   │   ├── Toolbar/
│   │   │   ├── Toolbar.jsx
│   │   │   └── Toolbar.module.css
│   │   └── EditableField/
│   │       ├── EditableField.jsx
│   │       └── EditableField.module.css
│   └── templates/
│       ├── index.js             # Template registry
│       ├── ModernPurpleCV/
│       │   ├── ModernPurpleCV.jsx
│       │   ├── ModernPurpleCV.module.css
│       │   └── defaultContent.js
│       └── ModernPurpleCoverLetter/
│           ├── ModernPurpleCoverLetter.jsx
│           ├── ModernPurpleCoverLetter.module.css
│           └── defaultContent.js
├── reference-templates/        # Original HTML source files — read-only reference
│   ├── ModernPurpleCV.html
│   └── ModernPurpleCoverLetter.html
├── index.html
├── vite.config.js
└── package.json
```

---

## CSS Design Tokens (Snapply UI only)

Define in `src/styles/global.css`. These tokens are for the shell only — toolbar, home
screen, buttons. They must never be applied inside a template component.

```css
:root {
  --color-bg: #1c1c1e;
  --color-cream: #e8e0d5;
  --color-cream-dim: rgba(232, 224, 213, 0.4);
  --color-success: #a8c5a0;
  --color-destructive: #b85c52;
  --color-document-shadow: rgba(0, 0, 0, 0.45);
  --color-editable-hover-outline: rgba(232, 224, 213, 0.35);
  --color-editable-hover-bg: rgba(232, 224, 213, 0.04);
  --font-ui: 'Karla', sans-serif;
  --transition-fast: 150ms ease;
  --transition-medium: 200ms ease;
}
```

---

## Routing

Two routes:

```
/                    → Home (template picker)
/editor/:templateId  → Editor
```

`templateId` values: `modern-purple-cv`, `modern-purple-cover-letter`

Unknown routes redirect to `/`.

---

## Template Registry

`src/templates/index.js`:

```js
export const templates = [
  {
    id: 'modern-purple-cv',
    label: 'Classic CV',
    description: 'A two-page professional CV.',
    component: ModernPurpleCV,
    defaultContent: modernPurpleCVDefaults,
  },
  {
    id: 'modern-purple-cover-letter',
    label: 'Cover Letter',
    description: 'A clean, focused cover letter.',
    component: ModernPurpleCoverLetter,
    defaultContent: modernPurpleCoverLetterDefaults,
  },
]
```

---

## Template Conversion Rules

This is the most important section. The two templates already exist as polished HTML.
The job is to make their content editable without changing their appearance.

### General conversion approach

1. Reproduce the original HTML structure and inline styles faithfully in JSX
2. Replace static text strings with `<EditableField>` components
3. Do not add, remove, or modify any CSS properties
4. Do not restructure the layout
5. Strip the auto-print `<script>` from the cover letter
6. Strip the Cloudflare email obfuscation — use the plain email address directly
7. Strip the click-to-copy email script — not needed in Phase 1

### Inline styles in JSX

The templates use dense inline styles. Convert CSS property names to camelCase as required
by React, but preserve every value exactly:

```html
<!-- Original HTML -->
<div style="font:600 10px 'Inter'; letter-spacing:.16em; text-transform:uppercase;">

<!-- JSX equivalent -->
<div style={{ font: "600 10px 'Inter'", letterSpacing: '.16em', textTransform: 'uppercase' }}>
```

### Font loading

Templates load their own fonts independently via `<link>` tags. In React, add these to
`index.html` alongside the Karla import. Do not load template fonts through CSS Modules.

**CV and Cover Letter both use:**
- Inter — Google Fonts (already in the HTML head)
- Clash Display — Fontshare CDN

Use the Fontshare CDN link (not self-hosted woff2 files):
```html
<link href="https://api.fontshare.com/v2/css?f[]=clash-display@400,500,600,700&display=swap" rel="stylesheet">
```

### What is editable vs. static

Not everything in a template needs to be editable. Apply `EditableField` only to content
the user would realistically change. Layout chrome, decorative elements, and structural
labels are static.

---

## ModernPurpleCV Template

### Structure

Two `.pg` divs, each representing one A4 page (794×1123px). Both render inside a single
React component. The print CSS handles page breaks between them.

### Page 1 editable fields

| Field | Tag | Content |
|-------|-----|---------|
| Name | `h1` (styled as div) | "Your Name" |
| Title | `p` | "Creative Director" |
| Location | `p` | "Berlin, Germany" |
| Positioning statement | `p` | "Most teams don't need more ideas. They need clarity." — note: "They need clarity." has purple color styling that must be preserved |
| Profile text | `p` | Long paragraph |
| Selected clients | `div` (multiline) | List of client names |
| Expertise | `p` | Dot-separated skills |
| Career highlights | 5 separate `div` fields | One per bullet |
| Languages | 4 separate fields | Each "Language — Level" pair |
| Phone | `span` | Phone number |
| Email | `span` | Email address |
| LinkedIn | `span` | Handle |
| Portfolio URL | `span` | URL |

Static (not editable): section labels ("Profile", "Selected Clients", etc.), the "WhatsApp
me" button, the footer line "Your Name — Curriculum Vitae 2026", all borders
and layout structure.

**Special case — positioning statement**: The last sentence "They need clarity." is wrapped
in a `<span style="color:#6A5AD8">`. This color must be preserved in JSX. The editable
field wraps the full paragraph; the internal span is static markup inside it. Since
`contenteditable` doesn't support partial styling, the simplest approach is to make the
full statement one editable field and accept that the purple span is a static decoration
that cannot be individually recolored by the user in Phase 1.

### Page 2 editable fields

Each experience entry has three editable parts:

| Field | Content |
|-------|---------|
| Company name | e.g., "Wildstyle Network" |
| Role title | e.g., "Senior Art Director" |
| Date range | e.g., "2023 — 2025" |
| Description | The paragraph text |
| Selected clients line | e.g., "ABB E-mobility · Wörner Traxler Richter · HyDresden" (optional — only present on some entries) |

There are 11 experience entries plus 1 "Independent Creative Director" entry.

Static: section labels, "Portfolio" and "WhatsApp me" buttons in the footer, all borders.

### Content model (ModernPurpleCV defaultContent.js)

```js
export const defaultContent = {
  // Page 1
  name: 'Your Name',
  title: 'Creative Director',
  location: 'Berlin, Germany',
  positioningStatement: "Most teams\ndon't need more ideas.\nThey need clarity.",
  profile: 'Creative Director with 25+ years...',
  clients: 'ABB\nBMW\nSpotify\nNokia\n...',   // newline-separated
  expertise: 'Creative Leadership · Brand Building · Digital Products & UX · ...',
  highlights: [
    "Co-founded Finland's first full-service digital agency.",
    'Built and led multidisciplinary creative teams in Finland and Germany.',
    'Worked client-side, agency-side and independently throughout a 25+ year career.',
    'Led projects for global brands, challenger brands, startups and scale-ups.',
    'Bridged branding, advertising, product and digital across an entire career.',
  ],
  languages: [
    { language: 'Finnish', level: 'Native' },
    { language: 'Swedish', level: 'Native' },
    { language: 'English', level: 'Fluent' },
    { language: 'German', level: 'Fluent' },
  ],
  phone: '+00 000 000 0000',
  email: 'your.name@example.com',
  linkedin: 'in/yourprofile',
  portfolio: 'yourportfolio.com',

  // Page 2
  experience: [
    {
      id: 'exp-1',
      company: 'Wildstyle Network',
      role: 'Senior Art Director',
      period: '2023 — 2025',
      description: 'Creative leadership across branding, digital and campaign projects...',
      clients: 'ABB E-mobility · Wörner Traxler Richter · HyDresden',
    },
    // ... remaining entries
    {
      id: 'exp-independent',
      company: 'Independent Creative Director',
      role: '',           // no role for this entry
      period: '2014 — Present',
      description: 'Partnering with founders...',
      clients: 'Ferratum · Tele Finland · Ambinoid · confidential engagements',
    },
  ],
}
```

---

## ModernPurpleCoverLetter Template

### Structure

Single `.pg` div. Two columns inside a flex container:
- Left: letter content (max-width 520px, padded)
- Right: vertical name decoration (position:absolute, bottom-right corner)

**Critical**: The vertical name element is `position:absolute` anchored to the page, not
to the content. It must not be made editable and must not be repositioned. It is purely
decorative and static.

### Editable fields

| Field | Content |
|-------|---------|
| Date | "Berlin · TT.MM.JJJJ" |
| Salutation | "Dear Hiring Manager," |
| Body paragraphs | 6 separate paragraph fields |
| Closing | "Best," |
| Signature name | "Your Name" |
| Subtitle under name | "Creative Director" |

Static: the "Cover Letter" label and date line container, the signature image (`<img>`),
the vertical name decoration, all layout structure.

**Signature image**: The `<img>` tag pointing to an external SVG signature is static
decorative content. Render it as a normal `<img>` tag. Do not make it editable.

### Content model (ModernPurpleCoverLetter defaultContent.js)

```js
export const defaultContent = {
  date: 'Berlin · TT.MM.JJJJ',
  salutation: 'Dear Hiring Manager,',
  paragraphs: [
    "Since co-founding Finland's first full-service digital agency in 2000...",
    "Most teams don't need more ideas. They need clarity...",
    "The best digital experiences don't happen because every feature...",
    "I've known AKQA as one of the agencies defining what modern digital creativity can be...",
    "I'm ready for my next challenge and always open to a conversation...",
    "You can find selected work at yourportfolio.com.",
  ],
  closing: 'Best,',
  signerName: 'Your Name',
  signerTitle: 'Creative Director',
}
```

---

## EditableField Component

Core interaction primitive. Shared across all templates.

Props:
```js
{
  value: string,          // Current text content
  onChange: fn(string),   // Called on blur with innerText
  tag: string,            // HTML element: 'p', 'div', 'span', 'h1', etc.
  style: object,          // Inline styles passed through (template owns its styling)
  className: string,      // Optional CSS class
  multiline: boolean,     // Allow Enter key (default: false — Enter blurs)
  placeholder: string,    // Shown when empty via CSS :empty::before
}
```

Behavior:
- Renders as `<tag contenteditable="true" suppressContentEditableWarning>`
- On hover: dotted outline + pointer cursor (CSS only, no JS state needed)
- On focus: cursor becomes text cursor
- On blur: call `onChange` with `innerText`
- If `multiline: false`: intercept Enter key, call blur instead
- Placeholder: `[contenteditable]:empty::before { content: attr(data-placeholder); opacity: 0.4; }`
- **Critical**: Only set initial content via ref on mount. Never update `innerHTML` after
  mount. This prevents cursor jumping during typing.

### Hover and edit states

The hover outline must not cause any layout shift. Use `outline` (not `border`) so it
doesn't affect box sizing. The outline should be subtle — templates are pristine documents,
not heavy-bordered form fields.

```css
/* EditableField.module.css */
.field {
  cursor: pointer;
  outline: none;
  border-radius: 2px;
  transition: outline-color 150ms ease;
}
.field:hover {
  outline: 1.5px dashed rgba(106, 90, 216, 0.35);
  cursor: pointer;
}
.field:focus {
  outline: 1.5px solid rgba(106, 90, 216, 0.6);
  cursor: text;
}
```

Using a purple-tinted outline (matching the template accent) rather than the Snapply cream
color, because the outline appears on top of a white document, not the dark canvas.

---

## Editor Page

`Editor.jsx` responsibilities:
1. Read `templateId` from URL params
2. Look up template in registry; redirect to `/` if not found
3. Initialize `content` state from `template.defaultContent`
4. Render `<Toolbar>` + document canvas + `<TemplateComponent>`
5. Pass `handlePrint` to Toolbar

### Document canvas

```jsx
<div className={styles.canvas}>        // dark bg, centers document, vertical scroll
  <div
    className={styles.document}
    style={{ transform: `scale(${zoom})`, transformOrigin: 'top center' }}
  >
    <TemplateComponent
      content={content}
      onUpdate={(field, value) => setContent(prev => ({ ...prev, [field]: value }))}
    />
  </div>
</div>
```

The canvas background is `var(--color-bg)`. The document itself is unstyled — the template
provides its own white background and dimensions via `.pg`.

### Zoom

State: `const [zoom, setZoom] = useState(1)`
Steps: 0.5, 0.75, 1.0, 1.25, 1.5
Applied via `transform: scale()` on the document wrapper.

Before printing: reset zoom to 1, print, restore. Use `requestAnimationFrame` to ensure
the layout has updated before `window.print()` fires.

---

## Toolbar

Fixed to top of viewport. Contains:

```
[ ← Back ]                    [ − ] [ 100% ] [ + ]    [ Print PDF ]
```

On mobile (< 640px): zoom controls hidden. Back and Print PDF remain.

### Print stylesheet

In `global.css`:

```css
@media print {
  .toolbar { display: none !important; }
  body { background: #fff !important; padding: 0 !important; }
  .canvas { display: block !important; padding: 0 !important; }

  /* EditableField outlines must disappear in print */
  [contenteditable] {
    outline: none !important;
    cursor: default !important;
  }
}
```

The templates already have their own `@page` and `@media print` rules inside their CSS.
These must be preserved exactly — the CV's two-page break and the cover letter's overflow
clipping both depend on them.

---

## Home Page

Layout: centered column, full viewport height, Snapply design language.

Elements:
1. Snapply wordmark (text, styled with `--font-ui`)
2. Tagline: "Create beautiful documents."
3. Template card grid (2 columns desktop, 1 column mobile)

Template card: label + short description, outline button style. No thumbnail in Phase 1.
Click navigates to `/editor/:id`.

---

## Implementation Steps for Claude Code

Execute in this order. Complete each step before starting the next.

### Step 1 — Project scaffold
- `npm create vite@latest snapply -- --template react`
- Install: `react-router-dom`
- Remove all Vite boilerplate
- Set up folder structure as specified above
- Add Karla + Inter + Clash Display to `index.html` via CDN links
- Add CSS reset and `global.css` with design tokens

### Step 2 — Routing
- Configure `App.jsx` with BrowserRouter, two routes, unknown route redirect

### Step 3 — EditableField component
- Implement exactly as specified
- Pay careful attention to the mount-only innerHTML rule
- Verify: typing doesn't jump the cursor, placeholder shows when empty

### Step 4 — Template registry and content models
- Create `src/templates/index.js`
- Create `defaultContent.js` for both templates with the full real content from this spec
- Stub template components (return a `<div>` with the template name)

### Step 5 — Editor page shell
- Implement `Editor.jsx`: reads templateId, initializes content state, canvas + zoom
- No real template yet — just the canvas with correct dark background and centering

### Step 6 — Toolbar
- Implement with Back, zoom controls, Print PDF
- Wire `handlePrint` (zoom reset + window.print + zoom restore)
- Verify toolbar disappears in print preview

### Step 7 — ModernPurpleCoverLetter template
- Convert the cover letter HTML to JSX faithfully
- Preserve all inline styles exactly (camelCase conversion only)
- Replace editable text nodes with `<EditableField>`
- Strip: auto-print script, Cloudflare scripts, click-to-copy script
- Keep: signature `<img>` tag, vertical name decoration (static, position:absolute)
- Verify: hover outlines appear, editing works, print matches the original HTML exactly

### Step 8 — ModernPurpleCV template
- Convert the CV HTML to JSX faithfully (two `.pg` divs in one component)
- Preserve all inline styles exactly
- Replace editable text nodes with `<EditableField>`
- Verify: two pages render correctly, print produces exactly two A4 pages

### Step 9 — Home page
- Implement Home with wordmark, tagline, template cards
- Wire navigation

### Step 10 — Polish and verification
- Verify all transitions are 150–200ms
- Verify print output on both templates matches source HTML exactly
- Verify mobile layout at 375px and 768px
- Verify keyboard Tab navigation works between fields
- Update CHANGELOG.md

---

## What Claude Code Must Not Do

- Do not change any visual property of the templates (colors, spacing, typography, layout)
- Do not add rich text formatting controls (bold, italic, etc.)
- Do not redesign the templates or "improve" them
- Do not add template thumbnails on the Home page
- Do not introduce localStorage or any persistence
- Do not install a rich text editor library
- Do not make product or UX decisions — stop and ask if anything is unclear
- Do update CHANGELOG.md after completing each step

---

## Definition of Done

- [ ] Home screen shows both template cards, navigation works
- [ ] Both templates render identically to their source HTML
- [ ] Every editable field works without layout shift or cursor jumping
- [ ] Hover shows subtle dashed outline; focus shows solid outline
- [ ] Placeholder text shows on empty fields
- [ ] Zoom in/out works; resets before printing
- [ ] Print PDF output matches the original HTML files exactly
- [ ] CV prints as exactly two A4 pages
- [ ] Cover letter prints as exactly one A4 page
- [ ] Toolbar is hidden from print output
- [ ] App is usable on mobile (375px+)
- [ ] CHANGELOG.md is up to date