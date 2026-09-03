# Corinne Keer — Sales Enablement at Anthropic

An application for the [Sales Enablement role at Anthropic](https://job-boards.greenhouse.io/anthropic/jobs/5390972008),
built as a website instead of a cover letter.

**Live:** https://allisonfelt.github.io/Corinne-Keer/

## The idea

Enablement is two jobs under one title: making the material, and standing in the
room to deliver it. Corinne's résumé looks like a writing résumé, so the through-line
is easy to miss — the teaching has been running in parallel the entire time
(SAT tutoring, a twelve-person support team, health coaching, a 988 crisis line).

So the page is built as a lesson plan rather than a letter: a syllabus rail down the
side, an objective or takeaway at the top of every module, and a reading toggle that
collapses the whole thing to its takeaways for anyone who has ninety seconds.

## What's on it

- **A syllabus rail** with scroll-spy, so the reader always knows where they are.
- **A 90-second toggle** that hides the body copy and figures and leaves only the
  takeaways — progressive disclosure, which is the enablement skill the page is
  arguing for.
- **Figure 01 — a crosswalk.** Six capabilities the role runs on against the seven
  places she has worked, marked owned / alongside / not applicable. Some cells are
  deliberately empty.
- **Figure 02 — a timeline.** 2015 to now, split into "making the material" and
  "making somebody capable", to show the two bands overlapping every single year.
- **Figure 03 — one source, four surfaces.** The Backroads content problem drawn
  next to its enablement equivalent.
- **A gaps section.** Four things she hasn't done — no quota, no LMS admin, no
  enterprise software, AI as a user not a builder — each with what she'd do about it.
- **Colour encodes provenance.** Each employer keeps its hue across the stat band,
  the crosswalk and the timeline, so a claim's source is visible at a glance.

Every number on the page comes from the résumé in this repo. Nothing is claimed
that isn't on it.

## How it's built

| | |
|---|---|
| Markup | One hand-written `index.html`. No framework, no build. |
| Type | Fraunces, Inter, IBM Plex Mono via Google Fonts. |
| Figures | Hand-authored inline SVG on a shared grid. No charting library. |
| Interaction | ~30 lines of vanilla JS: reading mode, theme, scroll-spy. |
| Themes | Light and dark, driven by CSS custom properties. |
| Hosting | GitHub Pages, served from `main`. |

## Running it

Open `index.html` in a browser. That's the whole toolchain.

## Still to fill in

- LinkedIn URL for the masthead links (the résumé says "linkedin" without a URL).
- `og.png` for social previews.
