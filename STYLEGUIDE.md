# Style guide · Haess Builds

The brutalist design system behind [haessr.dev](https://haessr.dev): black and white, 2px borders, square corners, everything in Space Mono, and a few colored stickers. It is written so the ideas can be reused in other projects: tokens are CSS custom properties and components are plain HTML and CSS, no framework.

> Built from the code of `haessr/haessr.github.io` (commit `e591ff7`): `_sass/tale.scss` and the `<style>` block in `_pages/about.md`. Values are the site's own, with two kinds of change, flagged where they appear: **unified**, when the site uses two nearly identical values, and **fixed**, when the original misses the minimum contrast.

The site now applies this guide: its styles live in `_sass/brutalist/`. Notes marked **fixed**, **unified** or "on the site" describe the code before that refactor.

Browsable version with live previews: [Haess Builds artifact](https://claude.ai/artifact/3n56mLBtafcytfqZEpN3tx) (private until you share it).

## Principles

1. **Structure is the decoration.** Borders, rules and boxes are the ornament. No gradients, no blurred shadows, no rounded corners.
2. **Two colors do the work.** `ink` (#000) and `paper` (#fff) cover almost everything. Color only shows up to carry information (a project's status), never as decoration.
3. **Hover inverts.** Black on white becomes white on black. It is the system's only response to interaction, and it is predictable.
4. **One typeface.** Space Mono in two weights (400 and 700). Hierarchy comes from size, bold and uppercase, not from a second family.
5. **A human touch.** Badges are stickers: tilted -2deg with a hard 2px shadow. It is the only informal gesture, which is why it works.

## Voice

- Titles and labels in **UPPERCASE**, short and direct: "VIEW LIVE", "DOWNLOAD CV ▾", "GITHUB →".
- Taglines in italics, in quotes, written like slogans: *"Move fast. Track faster."*
- Body copy is friendly with a dry sense of humor: "No RGB lights trying to summon demons."
- Typographic arrows (→ ▾ ←) replace icons in links and menus.

## Color

| Token | Value | Use |
|---|---|---|
| `ink` | #000000 | Titles, borders, buttons, shadows, inverted hover |
| `paper` | #ffffff | Background of everything |
| `ink-body` | #111111 | Body copy (18.9:1) |
| `ink-meta` | #333333 | Author, date, meta (12.6:1) |
| `ink-muted` | #555555 | Italic taglines and dates (7.5:1). The lightest gray allowed for text |
| `surface-hover` | #f2f2f2 | Hover on large blocks. **Unified**: the site also uses #f0f0f0 |

**Status colors:** only on badges, never on text or large backgrounds. Every badge uses **ink text** except `status-v2`, which uses paper. **Fixed:** the site puts white text on `status-live` (3.3:1), `status-beta` (3.7:1), `status-archived` (2.5:1), `status-experimental` (4.0:1) and `status-refactor` (2.8:1). None reaches 4.5:1 at 11px; with black, all of them are above 5.3:1.

## Typography

- Family: `--font-mono` = "Space Mono", falling back to ui-monospace and monospace. Load it from Google Fonts with weights 400 and 700, regular and italic, **on every page**.
- Scale: `display` 32px · `heading` 28px · `title` 20px · `card-title` 16px · `body` 16px/1.8 · `body-sm` 15px/1.6 · `small` 14px/1.4 · `caption` 13px italic · `label` 11px bold.
- Titles (`display` through `card-title`) and `label` are always uppercase and 700. Body copy is 400 and never uppercase.
- A monospace face is wide and dense: body text needs a line height of 1.6–1.8 and a max width of `width-read` (720px).

## Shape, space and depth

- **Borders:** `border-width` 2px everywhere. `border-hairline` 1px only for inner dividers (menu options).
- **Corners:** `radius-none`. The only exception is `radius-pill`, for the type badge.
- **Depth:** no elevation shadows. `shadow-sticker` (2px 2px 0 ink) only on stickers; `shadow-lift` (a 2px ring) on project card hover.
- **Spacing:** a 4px scale: `space-1` 4 · `space-2` 8 · `space-3` 12 · `space-4` 16 · `space-6` 24 · `space-8` 32 · `space-12` 48 · `space-16` 64. Grids use a `space-8` gap; cards use `space-4`–`space-6` padding.
- **Widths:** `width-read` 720px for reading, `width-page` 960px for navigation and grids.
- **Motion:** only `transition: 0.2s ease` on color, background and shadow. No entrance animations.

## Accessibility

- All text reaches 4.5:1 on its background (see Color).
- The inverted hover also applies to `:focus-visible`. Buttons get a 2px `outline` offset by 3px.
- No menu depends on hover alone: `.dropdown` also opens on `:focus-within`.
- One `h1` per page. In lists, each item is an `h2`.
- Stack icons carry an `alt` with the technology's name.

## Iconography

There is no custom icon set: the tech stack is shown with [Simple Icons](https://simpleicons.org) in black (`https://cdn.simpleicons.org/<slug>/000000`) at 22px. The UI uses typographic arrows instead of icons. There is no logo: the brand is the name set in `title`, uppercase.

## Tokens as CSS custom properties

Paste this block at the top of any project's stylesheet:

```css
:root {
  --ink: #000000;
  --paper: #ffffff;
  --ink-body: #111111;
  --ink-meta: #333333;
  --ink-muted: #555555;
  --surface-hover: #f2f2f2;
  --status-live: #16a34a;
  --status-wip: #facc15;
  --status-beta: #3b82f6;
  --status-archived: #9ca3af;
  --status-experimental: #a855f7;
  --status-v2: #4b5563;
  --status-refactor: #f97316;
  --type-client: #0ea5e9;
  --type-open-source: #10b981;
  --type-personal: #d946ef;
  --type-product: var(--ink);

  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
  --space-16: 64px;
  --radius-none: 0;
  --radius-pill: 9999px;
  --shadow-sticker: 2px 2px 0 #000000;
  --shadow-lift: 0 0 0 2px #000000;
  --border-width: 2px;
  --border-hairline: 1px;
  --width-read: 720px;
  --width-landing: 700px;
  --width-page: 960px;
  --card-min: 260px;
  --tilt-sticker: -2deg;

  --font-mono: "Space Mono", ui-monospace, "SFMono-Regular", Menlo, monospace;
}
```

Typeface (in the `<head>` of every page):

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Space+Mono:ital,wght@0,400;0,700;1,400;1,700&display=swap">
```

## Components

Each component is HTML with flat class names. The full CSS is at the end of this section.

| Component | Classes | Note |
|---|---|---|
| Button | `.button`, `.button-ghost` | Hover inverts; 2px focus outline |
| Nav | `.nav`, `.nav-container`, `.nav-title` | `aria-current="page"` marks the current page |
| StatusBadge | `.status-badge .status-<state>` | Sticker: -2deg + `shadow-sticker`, ink text |
| TypeBadge | `.type-badge .type-<type>` | Pill: the only `radius-pill` |
| ProjectCard | `.projects-grid`, `.project-card` | Hover with `shadow-lift` + `scale(1.01)` |
| PostCard | `.catalogue`, `.catalogue-item` | Hover with `surface-hover`; title is an `h2` |
| TagCloud | `.tags-clouds a` | Random ±2.5deg tilt set by JS |
| Dropdown | `.dropdown`, `.dropdown-options` | Opens on hover and on `:focus-within` |
| SectionHeader | `.section-header` | Centered title over a 2px rule |

<details>
<summary>Component CSS</summary>

```css
/* Haess Builds — brutalist components.
   Needs the tokens as CSS custom properties (tokens.css). Plain CSS, no framework.
   `.is-hover` / `.is-open` only exist so previews can show a state statically. */

body {
  margin: 0;
  background: var(--paper);
  color: var(--ink-body);
  font-family: var(--font-mono);
}

/* ---------- Button ---------- */
.button {
  display: inline-block;
  background: var(--ink);
  color: var(--paper);
  border: var(--border-width) solid var(--ink);
  border-radius: var(--radius-none);
  padding: 0.5em 1.25em;
  font: 700 15px/1.2 var(--font-mono);
  text-transform: uppercase;
  text-decoration: none;
  cursor: pointer;
  transition: background 0.2s ease, color 0.2s ease;
}
.button:hover, .button.is-hover { background: var(--paper); color: var(--ink); }
.button:focus-visible { outline: var(--border-width) solid var(--ink); outline-offset: 3px; }
.button-ghost { background: var(--paper); color: var(--ink); }
.button-ghost:hover, .button-ghost.is-hover { background: var(--ink); color: var(--paper); }

/* ---------- Nav ---------- */
.nav {
  border-bottom: var(--border-width) solid var(--ink);
  background: var(--paper);
  padding: var(--space-4) 0;
}
.nav-container {
  max-width: var(--width-page);
  margin: 0 auto;
  padding: 0 var(--space-4);
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--space-2);
}
.nav-title {
  margin: 0;
  font: 700 20px/1.3 var(--font-mono);
  text-transform: uppercase;
  color: var(--ink);
}
.nav-title a { color: inherit; text-decoration: none; }
.nav ul { display: flex; gap: var(--space-6); list-style: none; margin: 0; padding: 0; }
.nav ul a {
  color: var(--ink);
  font: 700 15px/1.3 var(--font-mono);
  text-transform: uppercase;
  text-decoration: underline;
  padding: var(--space-1) var(--space-2);
  transition: background 0.2s ease, color 0.2s ease;
}
.nav ul a:hover, .nav ul a.is-hover, .nav ul a[aria-current="page"] {
  background: var(--ink);
  color: var(--paper);
  text-decoration: none;
}

/* ---------- Status badge (sticker) ---------- */
.status-badge {
  display: inline-block;
  padding: 2px 6px;
  border: var(--border-width) solid var(--ink);
  box-shadow: var(--shadow-sticker);
  transform: rotate(var(--tilt-sticker));
  font: 700 11px/1.2 var(--font-mono);
  letter-spacing: 0.03em;
  text-transform: uppercase;
  color: var(--ink);
  background: var(--paper);
}
.status-live { background: var(--status-live); }
.status-wip { background: var(--status-wip); }
.status-beta { background: var(--status-beta); }
.status-archived { background: var(--status-archived); }
.status-experimental { background: var(--status-experimental); }
.status-refactor { background: var(--status-refactor); }
.status-v2 { background: var(--status-v2); color: var(--paper); }

/* ---------- Type badge (pill) ---------- */
.type-badge {
  display: inline-block;
  padding: 0.35rem 0.75rem;
  border: var(--border-width) solid var(--ink);
  border-radius: var(--radius-pill);
  box-shadow: var(--shadow-sticker);
  transform: rotate(var(--tilt-sticker));
  font: 700 10px/1.2 var(--font-mono);
  text-transform: uppercase;
  white-space: nowrap;
  background: var(--paper);
  color: var(--ink);
}
.type-product { background: var(--type-product); color: var(--paper); }
.type-client { background: var(--type-client); }
.type-open-source { background: var(--type-open-source); }
.type-personal { background: var(--type-personal); }

/* ---------- Project card ---------- */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(var(--card-min), 1fr));
  gap: var(--space-8);
}
.project-card {
  position: relative;
  background: var(--paper);
  border: var(--border-width) solid var(--ink);
  padding: var(--space-4);
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}
.project-card:hover, .project-card.is-hover { box-shadow: var(--shadow-lift); transform: scale(1.01); }
.project-card .status-badge { position: absolute; top: var(--space-2); right: var(--space-2); }
.project-title { margin: 0 0 var(--space-1); font: 700 16px/1.3 var(--font-mono); text-transform: uppercase; color: var(--ink); }
.project-tagline { margin: 0 0 var(--space-2); font: italic 14px/1.4 var(--font-mono); color: var(--ink-muted); }
.project-description summary { cursor: pointer; font: 700 14px/1.4 var(--font-mono); text-decoration: underline; color: var(--ink); }
.project-description p { margin: var(--space-2) 0 0; font-size: 14px; line-height: 1.4; }
.tech-stack { display: flex; flex-wrap: wrap; gap: var(--space-2); align-items: center; margin: var(--space-3) 0; }
.tech-stack img { width: 22px; height: 22px; }
.project-link { font: 700 14px/1.4 var(--font-mono); color: var(--ink); text-decoration: underline; margin-right: var(--space-3); }
.project-link:hover { text-decoration: none; }

/* ---------- Post card (catalogue item) ---------- */
.catalogue { display: flex; flex-direction: column; gap: var(--space-8); max-width: var(--width-read); margin: 0 auto; }
.catalogue-item {
  display: block;
  border: var(--border-width) solid var(--ink);
  padding: var(--space-6);
  background: var(--paper);
  color: var(--ink-body);
  text-decoration: none;
  transition: background 0.2s ease;
}
.catalogue-item:hover, .catalogue-item.is-hover { background: var(--surface-hover); }
.catalogue-pinned {
  display: inline-block;
  margin-bottom: var(--space-2);
  padding: 2px 6px;
  background: var(--ink);
  color: var(--paper);
  font: 700 11px/1.2 var(--font-mono);
  letter-spacing: 0.03em;
  text-transform: uppercase;
}
.catalogue-time { display: block; font: italic 13px/1.4 var(--font-mono); color: var(--ink-meta); }
.catalogue-title { margin: var(--space-1) 0 var(--space-2); font: 700 20px/1.3 var(--font-mono); text-transform: uppercase; color: var(--ink); }
.catalogue-line { height: var(--border-width); background: var(--ink); margin-bottom: var(--space-3); }
.catalogue-item p { margin: 0; font-size: 15px; line-height: 1.6; }

/* ---------- Tag cloud ---------- */
.tags-clouds { display: flex; flex-wrap: wrap; gap: var(--space-2); justify-content: center; }
.tags-clouds a {
  display: inline-block;
  border: var(--border-width) solid var(--ink);
  padding: 0.3rem var(--space-3);
  font: 700 14px/1.3 var(--font-mono);
  text-transform: uppercase;
  text-decoration: none;
  color: var(--ink);
  background: var(--paper);
  transition: background 0.2s ease, color 0.2s ease;
}
.tags-clouds a:hover, .tags-clouds a.is-hover { background: var(--ink); color: var(--paper); }

/* ---------- Dropdown (CV) ---------- */
.dropdown { position: relative; display: inline-block; }
.dropdown-options {
  position: absolute;
  top: 100%;
  left: 0;
  z-index: 99;
  display: none;
  flex-direction: column;
  min-width: 100%;
  background: var(--paper);
  border: var(--border-width) solid var(--ink);
}
.dropdown:hover .dropdown-options,
.dropdown:focus-within .dropdown-options,
.dropdown.is-open .dropdown-options { display: flex; }
.dropdown-options a {
  padding: var(--space-2) var(--space-4);
  border-top: var(--border-hairline) solid var(--ink);
  font: 700 14px/1.4 var(--font-mono);
  color: var(--ink);
  text-decoration: none;
  white-space: nowrap;
}
.dropdown-options a:first-child { border-top: 0; }
.dropdown-options a:hover, .dropdown-options a:focus-visible, .dropdown-options a.is-hover { background: var(--ink); color: var(--paper); outline: none; }

/* ---------- Section header (title + rule) ---------- */
.section-header { text-align: center; margin-bottom: var(--space-8); }
.section-header-title { margin: 0 0 var(--space-2); font: 700 28px/1.25 var(--font-mono); text-transform: uppercase; color: var(--ink); }
.section-header-line { height: var(--border-width); background: var(--ink); }
```

</details>

## Using it in another project

1. Copy the `:root` block and the component CSS from this guide.
2. Load Space Mono (400 and 700, regular and italic) in the `<head>` of every page.
3. Use the previews in the browsable version as HTML templates. The `.is-hover` and `.is-open` classes exist only for the previews: don't use them in production.
4. To rebrand without losing the style, change only `ink`, `paper` and the typeface. The principles hold with any high-contrast pair and any monospace face.

## Not synced

- Tale's serif typography (Libre Baskerville) and base styles: the site loads them, but the brutalist layer overrides them.
- About 15 `.type-*` variants from `about.md` (hackathon, cms, ecommerce…): currently commented out on the site.
- The 404 page and code block styles (`_code.scss`, `_syntax.scss`).
- No JavaScript components: previews are static HTML styled by `bundle.css`.
