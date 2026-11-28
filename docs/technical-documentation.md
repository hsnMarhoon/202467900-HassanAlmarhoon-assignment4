# Technical Documentation – Personal Web Application (Assignment 4)

**Version:** 4.0.0 · **Last updated:** November 2026

## 1. Overview

A static, single-page portfolio (About, Projects, GitHub, Contact) built with vanilla HTML, CSS and JavaScript and deployed to Github. It combines the work of all four assignments: a persistent theme and validated contact form (Assignment 2), a live GitHub API integration with filtering, sorting, caching and performance optimizations (Assignment 3), and an interactive language breakdown chart (Assignment 4).

## 2. Technology Stack

| Layer | Technology | Notes |
|---|---|---|
| Markup | HTML5 | Semantic sections, labelled form fields and controls |
| Styling | CSS3 | Variables, Grid, Flexbox, transitions, media queries; no framework |
| Scripting | JavaScript (ES6+) | No frameworks or libraries; `fetch`, `async/await`, Web Storage API, `matchMedia` |
| External API | GitHub REST API | Public, unauthenticated, 60 requests/hour per IP |
| Hosting | `[GitHub Pages / Netlify / Vercel]` | Static hosting, no build step |

## 3. Architecture

The page is a single HTML document with one stylesheet and one script. The script follows a simple data flow:

```
GitHub API ──► loadRepos() ──► allRepos (in-memory state)
                    │                  │
              sessionStorage      ┌────┴─────────────┐
               (10-min cache)     ▼                  ▼
                          renderLanguageChart()   populateLanguageFilter()
                                  │                  │
                          clickable bars        language <select>
                                  └────────┬─────────┘
                                           ▼
                                    renderRepos()
                           (filter ► sort ► render cards ► sync chart)
```

`allRepos` is the single source of truth. The chart and the dropdowns never hold data of their own, so they cannot drift out of sync.

## 4. File Structure

```
index.html            Page structure, GitHub section, chart, controls, form markup
css/styles.css        All styles, including dark mode, repo cards, chart and controls
js/script.js          Theme, smooth scroll, form validation, GitHub API, chart, filter/sort
assets/images/        Optimized project images (WebP)
docs/                 This file and the AI usage report
presentation/         Slides (PDF) and demo video
```

## 5. Features

### 5.1 GitHub API integration

**Endpoint:** `GET https://api.github.com/users/hsnMarhoon/repos?sort=updated&per_page=30`

| Function | Responsibility |
|---|---|
| `showRepoStatus(message, withRetry)` | Writes a loading or error message into `#repo-status`; optionally adds a **Try again** button that calls `loadRepos` |
| `createRepoCard(repo)` | Builds one `<article class="repo-card">` with name (link), description, language, stars and date |
| `loadRepos()` | Reads the cache or fetches from the API, checks the response, filters out forks, stores the result and renders everything |
| `getCachedRepos()` / `cacheRepos(data)` | Read and write the `sessionStorage` cache (see 5.5) |

**Security:** cards and chart rows are built with `createElement` and `textContent`, not `innerHTML`, so repository text from the API cannot inject HTML. External links use `target="_blank"` with `rel="noopener noreferrer"`.

**Error handling:**

| Situation | Message shown |
|---|---|
| Network failure (`TypeError` from `fetch`) | "Could not reach GitHub. Check your internet connection." |
| HTTP 403 (rate limit) | "GitHub rate limit reached. Please try again later." |
| HTTP 404 | "GitHub user not found." |
| Any other non-OK status | "Request failed (status)." |
| Empty result | "No public repositories to show yet." |

On any error the chart and the controls are hidden, a message with a **Try again** button is shown, and the rest of the page keeps working.

### 5.2 Language breakdown chart (innovation feature)

An interactive bar chart, drawn with plain HTML and CSS instead of a chart library, which keeps the page light and the Lighthouse Performance score unaffected.

| Function | Responsibility |
|---|---|
| `languageColor(lang)` | Hashes the language name into a hue (`hsl(hue, 65%, 50%)`), so the same language always gets the same colour with no hand-written colour list |
| `renderLanguageChart(repos)` | Counts repositories per language (skipping `null`), sorts by count then name, and builds one `<button class="lang-row">` per language. Bar width is proportional to the largest count |
| `toggleLanguageFilter(lang)` | Sets the language dropdown to that language, or back to `all` if it is already selected, then calls `renderRepos()` |
| `updateChartSelection(language)` | Marks the bar that matches the current filter with the `active` class and `aria-pressed="true"` |

**Animation:** each bar is inserted at width `0` and its target is stored in `data-width`. Two nested `requestAnimationFrame` calls later the width is set, which lets the CSS `transition: width 0.7s` run. A `prefers-reduced-motion` rule disables the transition for users who ask for less motion.

**Accessibility:** the bars are real `<button>` elements, so they are reachable with Tab and activated with Enter or Space. Each has an `aria-label` such as "JavaScript: 3 repositories. Click to filter." and an `aria-pressed` state, plus a visible `:focus-visible` outline.

**Two-way sync:** the chart changes the dropdown, and the dropdown changes the chart highlight through `renderRepos()`, which always calls `updateChartSelection()`.

### 5.3 Filter and sort (complex logic)

`renderRepos()` runs this fixed sequence on every change:

1. Read the selected language and sort key.
2. **Filter** `allRepos` by language (or keep everything for `all`).
3. **Sort** the result with the matching function from `SORTERS`.
4. Render the cards, update the "Showing X of Y" count and highlight the chart bar.
5. If nothing matches, show "No repositories match this filter."

| Item | Description |
|---|---|
| `allRepos` | Module-level array of fetched repositories |
| `SORTERS` | Object mapping dropdown values to compare functions: `updated-desc`, `updated-asc`, `name-asc`, `name-desc`, `stars-desc` |
| `populateLanguageFilter(repos)` | Builds the dropdown options from the unique, non-null languages in the data |
| `setupRepoControls()` | Registers the `change` listeners for both dropdowns |

### 5.4 Theme toggle (state management)

| Function | Responsibility |
|---|---|
| `getSavedTheme()` | Reads the `theme` key inside `try/catch`; returns `null` if storage is unavailable |
| `saveTheme(theme)` | Writes `'dark'` or `'light'` inside `try/catch` |
| `applyTheme(theme)` | Toggles `dark-mode` on `<body>`, updates the button text and `aria-pressed` |
| `displaytheme()` | Click handler: switches to the opposite theme, applies and saves it |
| `loadTheme()` | On load: uses the saved theme, else the OS `prefers-color-scheme`, else light |

A short inline script right after `<body>` applies the saved theme before the first paint, so dark-mode users never see a flash of the light theme.

### 5.5 State summary

| State | Where it lives | Lifetime |
|---|---|---|
| Theme (`dark` / `light`) | `localStorage`, key `theme` | Permanent until cleared |
| Fetched repositories | `allRepos` variable | Until the page is reloaded |
| API response cache | `sessionStorage`, key `github-repos` (`{ time, data }`) | 10 minutes, and until the tab is closed |
| Selected filter and sort | The `<select>` elements | Until the page is reloaded |

### 5.6 Contact form validation

The form has `novalidate`, so JavaScript shows the errors.

| Field | Rules |
|---|---|
| Username | Required (after trimming) |
| Email | Required; matches `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` |
| Message | Required; at least 10 characters |

`validateField()` checks one field and calls `setError()`, which sets `data-error` on the field's `.error-msg` span, toggles `has-error` and sets `aria-invalid`. On submit every field is checked and focus moves to the first invalid one; after an error appears, the field re-validates on each `input`. A valid submission shows a confirmation in `#form-status` (via `textContent`) and resets the form. The form is client-side only: nothing is sent anywhere.

### 5.7 Smooth scrolling

`setupSmoothScroll()` intercepts navigation link clicks and calls `scrollIntoView({ behavior: 'smooth' })`.

## 6. Styling System

- **CSS variables** are defined in `:root` and overridden under `body.dark-mode`.
- **Reset:** a small reset sets `box-sizing: border-box`, `body { margin: 0; line-height: 1.5 }` and `img { max-width: 100%; height: auto }`.
- **Repo grid:** `repeat(auto-fill, minmax(280px, 1fr))` gives as many columns as fit, with no media query.
- **Chart rows:** a three-column grid (`110px 1fr 30px`) for name, bar and count; narrower on screens ≤480px.
- **Responsive:** extra tweaks at ≤768px and ≤480px (stacked nav, smaller headings, 16px inputs to prevent iOS zoom). The controls use `flex-wrap`, so they stack on narrow screens.

## 7. Performance

### 7.1 Optimizations

| Optimization | Why it helps |
|---|---|
| No CSS framework (Bootstrap removed in Assignment 3) | No render-blocking external stylesheet and far less unused CSS |
| Script loaded with `defer` in `<head>` | Downloads in parallel and runs after parsing |
| Images resized to about 800px wide and converted to WebP | Much smaller files; `[hotel_reservation: X KB → Y KB, game-assets: X KB → Y KB]` |
| `width`/`height` on images | Space is reserved, which prevents layout shift |
| `loading="lazy"` and `decoding="async"` | Offscreen images load only when needed |
| API response cached for 10 minutes | Reloads make no network request; protects the 60 requests/hour limit |
| Filter, sort and chart re-render locally | No extra API calls when the visitor interacts |
| Chart built with HTML and CSS, no library | Adds no download weight |
| Removed unused code and images | `alert()` calls, the startup `console.log`, old `.jpg` files |

### 7.2 Lighthouse results

Chrome Lighthouse, mobile mode, Incognito window.

| Category | Start of Assignment 3 | End of Assignment 3 | Final (Assignment 4, deployed site) |
|---|---|---|---|
| Performance | 0/1 | 1/1 | 1/1 |
| Accessibility | 19/23 | 19/23 | 19/23 |
| Best Practices | 4/4 | 4/4 | 4/4 |
| SEO | 4/6 | 4/6 | 4/6 |


## 8. Initialisation

```js
document.addEventListener('DOMContentLoaded', () => {
    loadTheme();
    setupSmoothScroll();
    setupContactForm();
    setupRepoControls();
    loadRepos();
});
```

## 9. Testing

| Test | Expected result |
|---|---|
| Load the page online | Chart and repo cards appear; forks are not shown |
| Chart bars on load | Bars animate from 0 to their length, most-used language first |
| Click a bar | List filters to that language; bar outlined; dropdown matches |
| Click the same bar again | Filter clears; all repositories shown |
| Change the dropdown manually | Matching bar highlights |
| Filter plus each sort option | Filter stays applied; order is correct for all five options |
| Filter with no matches | "No repositories match this filter." |
| Tab to a bar, press Enter | Works like a click; focus outline visible |
| Wrong `GITHUB_USER` | "GitHub user not found."; chart and controls hidden; **Try again** shown |
| Internet off, reload | "Could not reach GitHub."; **Try again** shown |
| Internet back on, click **Try again** | Chart, controls and cards load |
| Reload within 10 minutes | No new request to `api.github.com` |
| Toggle theme, refresh | Theme persists; chart, cards and dropdowns readable in dark mode |
| Submit empty form | Three red messages; focus on Username |
| Email `abc` | Format error; clears when corrected |
| Valid submission | Green confirmation; form resets |
| Phone-width view | Layout stacks; nothing overflows |

**Browsers and devices tested:** Chrome 158.0.0.0 28 nov, 2026

## 10. Challenges and Lessons Learned

| Topic | Notes |
|---|---|
| **Resolved** | API errors: a failed network request throws a `TypeError`, but an HTTP 404 or 403 does not, so `response.ok` and `response.status` must be checked separately.|
| **Resolved** | Animating bars: setting the final width immediately gives no animation. Starting at 0 and setting the width two frames later fixed it. |
| **Resolved** | Keeping chart and dropdown in sync: the chart only changes the dropdown, and `renderRepos()` is the only function that draws, so there is one flow of data. |
| **Unresolved** | The Lighthouse result still give low marks for accessibillity and SEO |
| **Planned** | See Future Work below. |

## 11. Known Limitations

- GitHub's unauthenticated limit is 60 requests per hour per IP address; shared networks (such as a campus) can reach it. The cache and the retry message reduce the impact.
- Only the 30 most recently updated repositories are requested (`per_page=30`).
- Language is the single language GitHub detects for each repository; repositories without one are not counted in the chart or matched by a language filter.
- The selected filter and sort are not remembered after a reload.
- The contact form is client-side only and does not send email.

## 12. Future Work

- Show per-repository details (README, language percentages)
- Remember the filter and sort selection
- Connect the contact form to a service such as Formspree
- Add a visit timer or other small interactive touches

## 13. Troubleshooting

| Problem | Fix |
|---|---|
| No repository cards, error message shown | Check `GITHUB_USER`, your internet connection and the console for the status code |
| "Rate limit reached" | Wait up to an hour, or use a different network |
| Cards don't load when opening `index.html` directly | Some browsers block `fetch` on `file://`; use Live Server or `python -m http.server` |
| Stale repository data | Clear `github-repos` in *Application → Session Storage*, or wait 10 minutes |
| Chart bars don't animate | Check whether the operating system's "reduce motion" setting is on |
| Theme doesn't persist | Storage may be blocked (private mode or browser setting) |
| Images missing | Check the `.webp` paths under `assets/images/` |

## 14. Deployment

Static site, so no build step or environment variables are needed. The GitHub API data is public, so the page works from any host.

- **GitHub Pages:** *Settings → Pages → Deploy from a branch → `main` / `(root)`*.
- **Netlify:** drag the project folder onto the Netlify dashboard, or connect the repository.

Live URL: https://github.com/hsnMarhoon/202467900-HassanAlmarhoon-assignment4/deployments/github-pages
