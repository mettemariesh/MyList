# MyList — Claude instructions

## Stack
- Vanilla JS ES modules (no build step, no bundler)
- Firebase Firestore via CDN (`https://www.gstatic.com/firebasejs/10.7.1/`)
- Three files only: `index.html`, `style.css`, `app.js`
- Cache busting: `index.html` loads `style.css?v=N` and `app.js?v=N`. **Bump `N` in both whenever `style.css` or `app.js` changes**, otherwise GitHub Pages' ~10 min cache (and browsers) keep serving the old files
- Deployed as a static site (public GitHub repo `mettemariesh/MyList`); serve over HTTP to test locally

## Firestore collections
| Collection | Fields |
|---|---|
| `groceries` | `text`, `category` (string), `completed` (bool), `createdAt` (serverTimestamp) |
| `todos` | Displayed as **Short Term Projects**. `text`, `subtasks` (array of `{ text, completed }` — when non-empty, the item shows a progress bar instead of its own checkbox; the checkbox instead bulk-toggles all subtasks), `completed` (bool — derived from subtasks when any exist), `createdAt` (serverTimestamp). Legacy docs may still carry `priority`/`needsHelp`/`link`/`deadline`; the UI no longer sets them, but a legacy `link` still renders as a clickable item when no subtasks are present. |
| `shopping` | Displayed as **Buy List**. `text`, `store` (string), `price` (integer DKK/null), `qty` (integer), `link` (URL string — required; the add/edit form blocks saving without one), `completed` (bool), `createdAt` (serverTimestamp) |
| `projects` | Displayed as **Long Term Projects**. `text`, `deadline` (YYYY-MM-DD/null), `needsHelp` (bool), `completed` (bool), `createdAt` (serverTimestamp). A project must have a `deadline` and/or `needsHelp: true` — the add/edit form blocks saving one with neither. |
| `recipes` | `text`, `category` (`dinner`/`baking` — drives the grouped headers in the list), `type` (always `created` now; `link` is a legacy value), `link` (URL string/null — original recipe source for created recipes, or the destination URL for legacy link recipes), `ingredients` (array of strings), `steps` (array of `{ text, ingredients }`, where `ingredients` is a string array used to render highlighted tags under the step — legacy plain-string steps are still supported via `normalizeStep()`), `createdAt` (serverTimestamp). The step-ingredients input is **semicolon**-separated, not comma — Danish decimal quantities use commas (e.g. `2,5 dl`). |

## Rendering pattern
- `currentGroceries` / `currentTodos` / `currentShopping` hold the latest snapshot arrays
- `editingGroceryId` / `editingTodoId` / `editingShoppingId` hold the id of the item currently open for inline editing (null otherwise)
- `onSnapshot` callbacks skip re-render while an item is being edited, to avoid wiping the form mid-edit
- All HTML output goes through `escapeHtml()` — never skip this

## Design rules
Four switchable themes (colours, fonts and icons only; layout is shared). All colours/fonts/icons in `style.css` are CSS variables (`--bg`, `--card`, `--accent`, `--font-body`, `--ic-edit`, …) defined per theme in `:root[data-theme="newvegas|borderlands|og|ogdark"]`. **Never hard-code a colour, font or icon in a rule — add/use a variable and define it in all four themes.**
- `newvegas` (default): dark Mojave desert, Fallout: New Vegas inspired. Rust orange `#d27c45`, sand headings, teal secondary; fonts Rye / Oswald / Roboto Slab
- `borderlands`: Borderlands 2 comic look. Yellow `#ffd400` on charcoal, thick black outlines + hard shadows, cyan secondary; fonts Bangers / Comic Neue
- `og`: the original light brown (`#8b6f47` on `#f5f0eb`), Open Sans
- `ogdark`: dark version of OG with a gold accent, Open Sans
- Theme is stored in `localStorage` (`mylist-theme`), applied early by an inline script in `index.html` `<head>` and switched by the 🎨 button at the bottom of the page (`setupThemeSwitcher()` in `app.js`; add new themes to its `THEMES` list too)
- Icons: section/tab icons are empty elements with `data-icon="groceries|buy|short|long|recipes"`; edit/delete/calendar buttons and checkmarks are empty/`::after` and get their glyph from `--ic-*`. Don't put emoji directly in markup
- Section cards: `border-radius: 16px`, orange (accent) top edge
- Input `font-size` must be `1rem` (≥16px) to prevent iOS auto-zoom
- Currency formatted with Danish locale: `toLocaleString('da-DK', { style: 'currency', currency: 'DKK', minimumFractionDigits: 0, maximumFractionDigits: 0 })`
- Prices stored as whole integers (use `Math.round(parseFloat(...))`)

## Phone layout (≤ 560px)
- Mobile breakpoint: `560px`; safe-area insets already wired up in `body` padding
- A fixed **bottom tab bar** (`#tab-bar`, 5 tabs: Groceries / Buy / Short / Long / Recipes) shows one section at a time. Sections in `#page-lists` carry `data-tab`, and `setupPageToggle()` sets `body[data-tab]`, which CSS uses to show the matching section. The last tab is saved in `localStorage` (`mylist-tab`). On wider screens the tab bar is hidden and all list sections show as before; the header toggle still switches lists/recipes
- The add form is **sticky** above the tab bar on the Grocery and Short Term lists only (the other forms are too tall)
- Touch targets: rows ≥52px, checkboxes 32px with an extra invisible tap area, edit/delete buttons 44px, inputs/buttons 48px
- **Swipe left** on a row (`.items-list > .item`, shopping table rows) "arms" it by adding `.swipe-open`: Edit hides and × becomes a red Delete button. Tapping it runs the normal delete handler, so a swipe alone never deletes. Handled by a touch-event IIFE at the end of `app.js`
- Preview locally with `python3 -m http.server` — opening `index.html` via `file://` doesn't work because Chrome blocks the module script

## Pushing to GitHub
Use the stored classic PAT (see memory `reference_github.md`):
```
git -c credential.helper='' push https://x-access-token:<token>@github.com/mettemariesh/MyList.git main
```
