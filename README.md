# Corinne Keer

Personal professional site for Corinne Keer — a writer and content strategist
changing careers into counseling. She has taken 988 and Alameda County crisis
line calls since 2023, certified as a health coach in 2021, and is now
completing a master's in counseling ahead of a practicum and job search.

Content is drawn from `Vibrant Resume (3).pdf` in this repo.

Plain static HTML, CSS, and JavaScript. No build step, no dependencies, no
framework. Open `index.html` in a browser and it works.

## Files

```
index.html              the whole page
assets/css/style.css    all styling (design tokens at the top)
assets/js/main.js       theme toggle, scroll-spy nav, reveal animation
assets/img/corinne.jpg  portrait — not committed yet, add it here
Vibrant Resume (3).pdf  the source résumé the page content came from
```

## Filling in the content

Everything already on the résumé is filled in. What's left is what the résumé
predates — the counseling program, the practicum, and the licensure plan. Every
such spot is marked `TODO:` in `index.html`, usually with a comment above it
explaining what belongs there. Find them all with:

```sh
grep -n "TODO" index.html
```

Work top to bottom and delete each `TODO:` as you replace it. When
`grep` comes back empty, the site is ready.

### Open questions for Corinne

These are the blanks, in rough priority order:

1. **The master's program** — institution, exact degree name, start year, and
   expected graduation. This appears in three places: the hero eyebrow, the
   About sidebar, and the Education timeline.
2. **CACREP accreditation** — whether the program holds it. Worth stating
   outright if so; supervisors and the California BBS look for it.
3. **Crisis line hours** — roughly how many hours on the CSS lines since
   January 2023, and the name and hour count of the CSS training she completed.
   A concrete number is the single most persuasive detail on this page for a
   practicum supervisor.
4. **Licensure track** — LPCC or LMFT, which follows from the program. If she'd
   rather not publish this yet, delete the whole "Licensure Track" block.
5. **Clinical interests** — populations, presenting concerns, and modalities.
   Not on the page yet at all, because guessing would be worse than omitting;
   add a section once she has a practicum and knows what she's drawn to.
6. **QWERTY dates** — the résumé lists it as Nov 2020 – Present, overlapping
   Backroads. If it's freelance, say so; if it ended, fix the end date.
7. **Bachelor's year** — not on the résumé.
8. **Portrait and updated résumé PDF** — see the paths above.

Two things were changed from the résumé deliberately: Boston University is
listed as Boston, **MA** (the résumé says CA), and her phone number is left
commented out in the contact section rather than published — a public page
invites scrapers and spam callers. Uncomment it if she wants it live.

### Things worth getting right

- **Program details.** Name the institution, the degree, and the expected
  graduation date. Note CACREP accreditation if the program has it —
  supervisors and state licensing boards look for it specifically.
- **Clinical hours.** Practicum and internship sites are the section
  supervisors read first. Include population served, setting, direct vs.
  indirect hours, and supervision structure.
- **The About section is a draft.** It's assembled from the résumé and the
  story is accurate, but the voice is not hers. She should rewrite both
  paragraphs and the hero intro in her own words before this goes anywhere —
  it's the part supervisors actually read.
- **Approaches.** Only list modalities she has actual training in. Listing a
  modality she hasn't been trained in is a real problem in a clinical field,
  not just an overstatement.

## The disclaimer

The contact section carries a notice that Corinne is pre-licensure, that the
site is not offering therapy, and that 988 is the crisis line. **Keep it there
until she is licensed.**

Unlicensed practice rules vary by state, and language that reads as
advertising clinical services — "therapist", "counseling services", "book a
session" — can create problems with a licensing board before she is credentialed.
The site is deliberately written as a professional profile, not a private
practice page. Once she's licensed and (if ever) opens a practice, that's a
different site with different requirements, including a privacy policy and
likely HIPAA considerations if it ever takes client information.

This is general caution, not legal advice — worth a look at her state board's
rules and her program's guidance on student web presence.

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploying on GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → branch `main`, folder
`/ (root)`. It publishes at `https://allisonfelt.github.io/Corinne-Keer/`
within a minute or two.

After deploying, set the `og:url` meta tag in `index.html` to the live URL so
link previews work when the site is shared.

## Design notes

- Colors are CSS custom properties at the top of `style.css`. Changing
  `--accent` re-skins the whole page; both light and dark palettes are
  defined and the toggle in the header persists a visitor's choice.
- The page respects `prefers-reduced-motion` and `prefers-color-scheme`.
- A print stylesheet is included, so Ctrl-P produces a clean document
  without the nav, buttons, or portrait.
