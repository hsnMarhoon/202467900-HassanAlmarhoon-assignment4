# AI Usage Report – Assignment 4 (Personal Web Application)

**Name:** Hassan Almarhoon
**Student ID:** 202467900
**Date:** 28 November 2026
**Repository:** `202467900-HassanAlmarhoon-assignment4`

---

## 1. Tools Used & Use Cases

| Tool | How I used it |
|---|---|
| **Claude (Anthropic)** | Reviewing the Assignment 4 requirements and listing what was still missing, writing the language breakdown chart (the innovation feature), and drafting the README, technical documentation and this report and making the presentation slides|


## 2. Usage Log

| ID | Tool (model) | Date | Purpose | Files affected | What you changed and how you verified it |
|----|--------------|------|---------|----------------|------------------------------------------|
| C01 | Claude (Sonnet 5.5), part 1 | 2026-11-28 | Review the Assignment 4 brief against my work; list remaining tasks (deployment, innovation feature, docs, presentation) | none (advice only) | reviewed the assignment files  |
| C01 | Claude (Sonnet 5.5), part 2 | 2026-11-28 | Write the interactive language breakdown chart: counting languages from `allRepos`, clickable animated bars, two-way sync with the language dropdown | `index.html`, `js/script.js`, `css/styles.css` | Verified by: bars appear and animate; clicking a bar filters the list and clicking again clears it; dropdown and chart stay in sync; keyboard use with Tab and Enter; dark mode; phone-width view; chart hidden when the API fails |
| C01 | Claude (Sonnet 5.5), part 3 | 2026-11-28 | Draft `README.md`, `docs/technical-documentation.md` and this report for Assignment 4, including a user guide | `README.md`, `docs/*.md` | filled the placeholders, added final Lighthouse results and the live link, checked every claim against my code |
| C01 | Claude (Sonnet 5.5), part 4 | 2026-11-28 | write the presentation slides and script | `presentation/slides.pdf` | edited and completed the slides presentations |

> Add a row for any other AI conversation or generated artifact. IDs run C01, C02… for conversations and A01, A02… for artifacts. Only list AI use that belongs to Assignment 4; the Assignment 3 work was declared in that assignment's report.

## 3. What AI Contributed and What I Did

**Language breakdown chart.** Claude suggested building the chart from the repository data I already fetch, using plain HTML and CSS instead of a chart library so the page stays fast. It proposed `<button>` elements for the bars (keyboard and screen-reader support), a hash of the language name for stable colours, and a width transition started two animation frames after insertion. It also kept `renderRepos()` as the only function that draws the list, so the chart and the dropdown cannot get out of sync.

**Project planning.** Claude compared the Assignment 4 brief with what I had finished and listed the remaining work: deployment, an innovation feature, updated documentation, a user guide, and the presentation.

**Documentation.** Claude drafted the README, technical documentation and this report, using my Assignment 3 files as templates.

**Presentation.** AI was used for the slides, writing the script.

## 4. Understanding Check

I can explain:
- How `renderLanguageChart()` counts repositories per language with an object, sorts the entries, and scales each bar against the largest count.
- Why the bars start at width `0` and are set two `requestAnimationFrame` calls later (so the browser sees a change and runs the CSS transition), and why `prefers-reduced-motion` turns it off.
- How `languageColor()` turns a name into a hue so the same language always gets the same colour.
- Why the chart only changes the dropdown and `renderRepos()` does all the drawing (one source of truth: `allRepos`).
- Why the bars are `<button>` elements with `aria-pressed` and `aria-label` (keyboard access and screen readers).
- Why chart rows are built with `textContent` rather than `innerHTML` (to avoid injecting HTML from API data).
- From earlier assignments: how `fetch` errors differ from HTTP errors, how the `sessionStorage` cache works, and how filter and sort combine.

## 5. Benefits and Challenges

**Benefits:** a clear list of what was left to do, an innovation feature that reuses existing data and code, an accessible design from the start, and drafts of the documentation that I could check against my own project.

**Challenges and limitations:** the AI could not see my full stylesheet or my deployed site, so I had to match colours and dark-mode styles myself. It also cannot run Lighthouse or test in other browsers, so every test result and score in my documentation comes from my own testing.

## 6. Learning Outcomes

I learned about building features without libraries, accessibility, keeping one source of truth for state, deploying a static site, and presenting a project. Mention any workflow improvement.

## 7. Responsible Use & Modifications

I did not submit AI output unchanged. For each suggestion I have read the code, ran it, tested each case, and changed names. I credited the AI in the commit messages of AI-assisted commits (`Assisted-by: Claude (Sonnet 5.5)`). The full conversation and the intermediate artifacts (the code as the AI produced it, before my edits) are in the AI Evidence ZIP on Blackboard, and neither is committed to the repository.

## 8. Declaration

> I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.

**Name:** Hassan Almarhoon
**ID:** 202467900
**Date:** 28 November 2026
