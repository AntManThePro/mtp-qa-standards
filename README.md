# MTP QA Standards — Hood Boss

MyTechPix documentation and photo workflow for Hood Boss technicians: the Brief, the 10-question pass-to-print Quiz, the CECT Documentation & Photo Standards New-Hire Quiz, and the printable Truck card.

Formerly live as "CECT Photo Standards" at https://cect-photo-standards.netlify.app — renamed to **MTP QA Standards** by Anthony on 2026-12-14 because the app teaches the MyTechPix workflow. The crossed-out "IKECA CECT Handbook v3.20" subtitle text was removed at the same time.

## Open it

- Live (pre-rename, until Anthony approves the deploy): https://cect-photo-standards.netlify.app
- Local: open `index.html` in a browser. Works on phone and desktop, installable to the home screen.

## How to use

1. **Brief** — read the photo standards: why the photo exists, portal color code, blue set, green set, during the job, what gets you flagged.
2. **Quiz** — 10 questions, need 8 correct. Misses show the right answer.
3. **New-hire quiz** — CECT Documentation & Photo Standards, Section 1: IKECA Certification & Compliance. Both quizzes must be passed once on a phone to unlock the truck card on that phone; passing only one leaves it locked and says which one is still missing.
4. **Truck card** — locked until both quizzes are passed, then printable.

## Source notes (read before editing)

- The Brief and Quiz were rebuilt from the live pre-rename app as verified 2026-12-14. The original app was Netlify-only with no GitHub repo, so this repo is its first source home.
- The Metadata note was removed from the app by Anthony's call on 2026-12-14 and is kept in this repo at [`METADATA-NOTE.md`](METADATA-NOTE.md) so he can find it easily. Do not put it back in the app without his say-so.
- The new-hire quiz source is Anthony's Google Form `CECT_Documentation_Quiz_NewHire`. As checked 2026-12-14, that form promises Section 1 Questions 1–10 but contains only Question 1 (the 30-day IKECA reporting question). Only that real question is implemented here — Questions 2–10 are still missing and get investigated later. Do not invent them.
- The unlocked truck card content is a reconstruction from the Brief (the original unlocked card was never observed); Anthony's phone check is the gate before deploy.

## Icons

Custom icon set in `icons/` plus `favicon.ico` — blue / green / red portal dots over an MTP mark. Linked in `index.html` and `manifest.webmanifest`.

*Easter egg fine print: tap the MTP QA Standards title five times and the title does a long victory wiggle with a big egg toast. No grease was consulted. The wiggle unlocks nothing, prints nothing, and definitely does not clean the fan for you.*
