# Ana Sanchez: Portfolio (IS218)

- **Portfolio site:** https://anasanchezbs.github.io/portfolio/
- **Career research site:** https://anasanchezbs.github.io/is218-career-research/
- **Programming research site:** https://anasanchezbs.github.io/IS218-ExpenseLogger/

## Integrated Build

**Checkpoint date:** December 8, 2026.

### Layout I chose and why
**Reader:** a recruiter or hiring manager for business-side data/AI internships at NY/NJ health systems or supply-chain companies (from my [career research](https://anasanchezbs.github.io/is218-career-research/)). They skim, have little time, and want proof of skills.

**Choice: the "Clean analyst" layout is now the home page.** It puts my projects, résumé and contact on the first screen, with each project showing its status and links right on the card. The "Story first" layout made a recruiter read three paragraphs before reaching a project, so it's kept only as a [comparison page](https://anasanchezbs.github.io/portfolio/story.html) and removed from the menu.

**Wording for this reader:** short labels a recruiter can scan ("In progress: app working; my part was the plan review"), numbers they can check (30 tests, 7 tests, $40,000+ reconciled daily), and plain statements of what I did versus what a teammate or AI did.

### What's on the site
| Item | Page | Status |
|---|---|---|
| Creative case study (Expense Logger), with a "What I personally did" section | [expense-logger.html](https://anasanchezbs.github.io/portfolio/expense-logger.html) | Working app, 30 tests pass |
| Group case study (Bench & Bolt) | [bench-and-bolt.html](https://anasanchezbs.github.io/portfolio/bench-and-bolt.html) | Working app built by Megha Patel; my part was the plan review |
| Résumé | [resume.html](https://anasanchezbs.github.io/portfolio/resume.html) | Draft |
| My GitHub and LinkedIn, and links to every project | [Home page](https://anasanchezbs.github.io/portfolio/#contact) | Linked |

### What changed this checkpoint
- **Removed claims I can't support.** The home page, story page, Bench & Bolt case study and résumé all said I "own the queue, data saving and status updates" for the group project. Megha built the working app, so those pages now say she built it and that my contribution so far was reviewing the plan ([issue #2](https://github.com/mp2395/is218-bench-and-bolt/issues/2)). The Bench & Bolt page now has a "planned vs. what actually happened" table.
- **Added "What I personally did"** to the Expense Logger case study, including that Claude (AI) wrote most of the code.
- **Picked one layout** (above) and updated the menus and footers to match.
- **Fixed a phone layout problem** found in the checks below.

### Checks (observed December 8, 2026)
| Check | Result |
|---|---|
| All 5 pages load | Observed: all returned 200 |
| Links inside the site, including in-page links like #projects and #contact | Observed: all work, none broken |
| 15 GitHub links (repositories, files, issue #2) and 2 section links | Observed: all open (200); both section anchors exist |
| LinkedIn link | Observed: opens linkedin.com/in/ana-sanchez-69824a339; LinkedIn's sign-in wall stopped the check, so whether it's my profile is still to be confirmed by me |
| Phone width (375px, emulated in a browser) | Observed: **found a problem**: the Bench & Bolt table was 17px too wide and the page scrolled sideways. Fixed in style.css with smaller table text and padding on small screens, then rechecked: all 5 pages fit with no sideways scroll |
| Keyboard only | Observed: Tab order on the home page goes Skip to content → menu → buttons → project links in reading order; every item shows a visible 3px focus outline; pressing Enter on "Skip to content" jumps to the main content |
| Claims audit | Observed: no page still says I built Bench & Bolt's queue, saving or status code |

### Still planned
- Open the site on my own phone (the check above used phone-size emulation, not a real phone).
- Click the LinkedIn link myself to confirm it's my profile.
- **Classmate find-test in class:** without coaching, find (1) both projects and their repositories, (2) the résumé, (3) my LinkedIn and GitHub. Record what they say in an issue, make any fix, and have them retry.
- Bench & Bolt: my own hands-on check of the final app.

### What I can explain
Why the analyst layout fits a recruiter, why the Bench & Bolt wording changed, and how the phone problem was found and fixed.

## Privacy
The public site shows email as the only contact method; phone number and home town stay on the PDF résumé. My full career reflection is private in Canvas.

## AI assistance
Claude (Anthropic) helped build these pages (December 1, 2026) and ran the Integrated Build checks and edits above (December 8, 2026) from my decisions and existing project records.
