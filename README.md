# One-command accessibility test tool

Checks a web page against WCAG 2.2 AA with Playwright and axe-core at three widths: desktop (1280 px), 200% zoom (640 px) and 320 px reflow. It fails the build on any serious or critical finding, so accessibility bugs cannot be merged.

[![a11y](https://github.com/quintoncolemantech-dev/accessibility-test-tool/actions/workflows/a11y.yml/badge.svg)](https://github.com/quintoncolemantech-dev/accessibility-test-tool/actions/workflows/a11y.yml) ![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

![13 serious/critical findings before, 0 after, at 3 screen widths](docs/demo.gif)

*13 serious/critical findings before, 0 after, at 3 screen widths. Recorded from real runs of this code.*

## The problem
Manual accessibility checks are slow and inconsistent, and zoom and reflow problems are easy to miss.

## Tools used
- Playwright and axe-core
- GitHub Actions (runs on every push)
- Claude, to help scaffold the script; rules and thresholds tuned by me

## My process
1. Wrote a small sign-in page with common real-world mistakes (`site/before.html`).
2. Ran the tool, read each finding, and fixed it by hand (`site/after.html`).
3. Added the check to CI so it runs on every push.

## Result
| Page | Serious/critical findings |
|---|---|
| before.html | 13 across 3 widths: missing alt text, unnamed icon button, low-contrast text, missing `lang`, small touch targets |
| after.html | 0 at all 3 widths |

## What I verified by hand
- Automated tools catch only part of WCAG, so I also check the fixed page with a screen reader (NVDA) and keyboard only. [Add a line here after you do this on camera.]
- The tool does not replace a manual audit; it stops known problems from coming back.

## How to run it
```bash
git clone https://github.com/quintoncolemantech-dev/accessibility-test-tool.git
cd accessibility-test-tool
npm install
npx playwright install chromium
npm run check:before   # shows the findings
npm run check:after    # passes
```

## Data and safety
Sample pages only. No real user data.

## AI use disclosure
AI helped draft the first version of the script. I chose the rules, viewports and pass/fail threshold, fixed every finding by hand, and verified the results.

This is a small public rebuild of the approach I used in my UMGC capstone. The capstone code itself lives in the team's repository.

Quinton Coleman · quinton.coleman.tech@gmail.com · [LinkedIn](https://www.linkedin.com/in/quinton-coleman-swe)
