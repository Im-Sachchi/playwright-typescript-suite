# Playwright TypeScript Suite

A web automation suite built with Playwright and TypeScript. I mostly work in Java, so
this is partly to keep the JS/TS muscle from going stale and partly because Playwright's
auto-waiting and tracing genuinely make some things nicer than Selenium.

> **Status:** building it out. A few flows are covered; adding more.

## Why this exists

Two reasons. One, Playwright handles a lot of the flakiness (waits, network) that you fight
manually in Selenium. Two, showing I can work in more than one language and toolchain
matters. Same testing discipline, different stack.

## Stack

TypeScript · Playwright Test · Node.js · GitHub Actions

## What it covers

- Page Object Model in TypeScript
- Cross-browser: Chromium, Firefox, WebKit
- Parallel by default via Playwright's runner
- Traces and screenshots on failure (Playwright's trace viewer is genuinely useful)
- Fixtures for shared setup instead of copy-pasted beforeEach

## Structure

```
tests/          spec files
pages/          Page Objects
fixtures/       shared setup
playwright.config.ts
.github/workflows/ci.yml
```

## Running it

```bash
npm install
npx playwright install     # browsers

npx playwright test                 # all
npx playwright test --project=chromium
npx playwright show-report          # HTML report
npx playwright test --ui            # watch mode
```

## Roadmap

- [ ] Core user journeys covered
- [ ] API + UI mixed tests (Playwright's request context)
- [ ] CI running the suite on push
- [ ] Trace artifacts uploaded from CI

---
Sachchidanand Dubey · [LinkedIn](https://linkedin.com/in/Im-Sachchi) · [Portfolio](https://Im-Sachchi.github.io)
