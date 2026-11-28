# Personal Web Application – Assignment 4 (Final Portfolio)

A responsive, deployed personal portfolio built with vanilla HTML, CSS and JavaScript. It pulls my projects live from the **GitHub API**, lets visitors **filter and sort** them, and visualizes my **language usage in an interactive chart**. It is the final version of the portfolio built over Assignments 1–4.

**Repository:** https://github.com/hsnMarhoon/202467900-HassanAlmarhoon-assignment4
**Live site:** https://hsnmarhoon.github.io/202467900-HassanAlmarhoon-assignment4/
**Presentation:** [`presentation/slides.pdf`](presentation/slides.pdf) · [`presentation/demo-video.mp4`](presentation/demo-video.mp4)

---

## About the Project

The goal was to bring everything from the course into one finished product: a portfolio that is fast, accessible, works on any device and always shows up-to-date work. Instead of hard-coding my projects, the site reads them from my GitHub account, so it stays current without any editing.

## Features

| Feature | Description |
|---|---|
| **Live GitHub repositories** | Repositories are fetched from the GitHub REST API and shown as cards (name, description, language, stars, last updated). Forks are hidden. |
| **Language breakdown chart (new)** | A bar chart built from the repository data, one animated bar per language. Clicking a bar filters the list below; clicking it again clears the filter. |
| **Filter and sort** | Filter by language and sort by newest, oldest, name (A–Z / Z–A) or stars. Both controls work together, and the page shows "Showing X of Y". |
| **Graceful error handling** | Clear messages for no connection, rate limit, unknown user and other failures, each with a **Try again** button. The rest of the site keeps working. |
| **Dark / light theme** | Remembered across visits, follows the operating system by default, with no flash on load. |
| **Contact form** | Validation for required fields, email format and message length, with accessible inline errors. |
| **Responsive design** | Layouts for phone, tablet and desktop; smooth scrolling and a sticky navigation bar. |
| **Performance** | No CSS framework, compressed WebP images, deferred script, lazy loading and cached API responses. |

## User Guide

1. **Navigate:** use the top menu to jump to a section; the page scrolls smoothly.
2. **Switch theme:** click the theme button in the navigation bar. Your choice is saved for your next visit.
3. **Explore my repositories:** scroll to *My GitHub Repositories*. Cards load automatically.
4. **See my languages:** the bar chart shows how many repositories use each language. Click a bar (or tab to it and press Enter) to show only those repositories. Click it again to clear.
5. **Filter and sort:** use the *Language* and *Sort by* dropdowns. The counter shows how many repositories match.
6. **Open a repository:** click a repository name to open it on GitHub in a new tab.
7. **If loading fails:** read the message shown and click **Try again**. If GitHub's rate limit was reached, wait a while and retry.
8. **Contact me:** fill in your name, a valid email and a message of at least 10 characters. Red messages explain anything that needs fixing. The form is a demo and does not send email.

## Project Structure

```
202467900-HassanAlmarhoon-assignment4/
├── README.md
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   └── images/
│       ├── hotel_reservation.webp
│       └── game-assets-reverse-engineering.webp
├── docs/
│   ├── ai-usage-report.md
│   └── technical-documentation.md
├── presentation/
│   ├── slides.pdf
│   └── demo-video.mp4
└── .gitignore
```

## How to Run Locally

No build step or installation is needed.

1. **Get the code**
   ```bash
   git clone https://github.com/hsnMarhoon/202467900-HassanAlmarhoon-assignment4
   cd 202467900-HassanAlmarhoon-assignment4
   ```
2. **Start it** using one of these:
   - VS Code *Live Server* extension (right-click `index.html` → *Open with Live Server*), or
   - `python -m http.server 8000`, then visit http://localhost:8000
   - Opening `index.html` directly also works in most browsers, but some block `fetch` from `file://`, so a local server is recommended.
3. **Internet is required** for the GitHub section. Without it, the page shows an error message and a **Try again** button; the rest of the site still works.

To show your own repositories, change `GITHUB_USER` at the top of the GitHub section in `js/script.js`.

## Deployment

The site is static and is deployed with https://hsnmarhoon.github.io/202467900-HassanAlmarhoon-assignment4/.

- **GitHub Pages:** *Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`*. The link appears after about a minute.

## How to Test the Features

- **API and errors:** set `GITHUB_USER` to a name that doesn't exist (expect "GitHub user not found."), or switch off the internet and reload (expect "Could not reach GitHub."), then click **Try again**.
- **Chart:** click a bar, check the list and the dropdown change, then click it again to clear.
- **Filter and sort:** combine a language with each sort order; pick a combination with no matches to see the empty-state message.
- **Cache:** reload within 10 minutes; DevTools → *Network* shows no new request to `api.github.com`.
- **Theme:** toggle, refresh, and check `theme` in *Application → Local Storage*.
- **Form:** submit it empty, then with `abc` as the email, then with valid data.
- **Keyboard:** Tab through the page; every control, including the chart bars, can be used without a mouse.

## Performance Results

Measured with Chrome Lighthouse (mobile, Incognito window).

| Category | Start of Assignment 3 | End of Assignment 3 | Final (Assignment 4) |
|---|---|---|---|
| Performance | 0/1 | 1/1 | 1/1 |
| Accessibility | 19/23 | 19/23 | 19/23 |
| Best Practices | 4/4 | 4/4 | 4/4 |
| SEO | 4/6 | 4/6 | 4/6 |

Run Lighthouse once more on the deployed site and fill in the last column. See the [technical documentation](docs/technical-documentation.md#7-performance) for what was optimized.

## Technologies

HTML5 · CSS3 (variables, Grid, Flexbox, transitions) · JavaScript (ES6+, `fetch`, `async/await`, Web Storage API) · GitHub REST API · no frameworks or libraries

## AI Usage

I used **Claude (Anthropic)** for: planning the work, writing the language breakdown chart, drafting documentation, slides, and script. I reviewed and tested all AI-suggested code and can explain how it works. The complete log and declaration are in [`docs/ai-usage-report.md`](docs/ai-usage-report.md), and the full conversations are in the AI Evidence ZIP submitted on Blackboard.

## Documentation

- [Technical Documentation](docs/technical-documentation.md) – architecture, functions, API handling, performance, testing
- [AI Usage Report](docs/ai-usage-report.md) – usage log and declaration

## Browser Support

Tested in: Chrome. Uses features supported in current versions of Chrome, Firefox, Safari and Edge (CSS variables, Grid, `fetch`, `localStorage`, `sessionStorage`, WebP images).

## Future Work

- Let visitors pick a repository to see its README or languages in detail
- Remember the selected filter and sort between visits
- Send the contact form through a real service (for example Formspree)

---

**Last updated:** November 2026 · **Version:** 4.0.0
