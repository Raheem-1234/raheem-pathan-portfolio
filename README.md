# Raheem Pathan — Portfolio

**Live site → https://raheem-pathan.vercel.app**

My personal portfolio: a single-file website I designed and architected, built with modern AI-assisted workflows and deployed on Vercel.

## What it is

- **The Cited Page hero** — a working demo of how retrieval grounding ranks evidence: three questions, five passages, precomputed cosine scores, and answers that cite the top-ranked passages in order.
- **Five routes** — Home, Works, Journey, Services, Contact — in one self-contained HTML file. No framework, no build step, no trackers.
- **Three case studies** — a scheme-matching platform for citizens, a multi-model AI platform, and a sentiment-analysis agent validated out-of-sample against a naive baseline. Each with architecture schematics and honest limits.

## Engineering notes

- **Security** — 14 hardened response headers, including a Content-Security-Policy with `'unsafe-inline'` removed from `script-src` and replaced by byte-exact SHA-256 hashes of every inline script, HSTS with preload, and a published `security.txt`.
- **Motion system** — one shared set of timing/easing tokens across the menu shutter, tab indicator, accordions and reveals; reduced-motion respected.
- **Mobile** — safe-area aware, 44px touch targets, touch-triggered signal-flow animations on every architecture diagram.

## Tech

HTML · CSS · JavaScript (single file) · Vercel

---

*This repository is the project's public page. The full source is not published here — a walkthrough is available on request.*
