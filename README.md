# School of Heroes

A public website for the Ukrainian charity **Школа Героїв** (School of Heroes): meetings between teenagers (12–17) and volunteer speakers — entrepreneurs and specialists who help kids find practice, mentors, and support.

This is a rewrite of the previous [Google Sites page](https://sites.google.com/view/shkola-geroiv/home).

## Pages

- `index.html` — what the project is, how a meeting works, speaker offers, story, fund
- `speakers.html` — featured speakers and an invite to volunteer
- `donate.html` — 2026 goal, IBAN, legal documents
- `team.html` — two-step application (intro Zoom, then interview)
- `report.html` — July 2026 update

Ukrainian is the default language. Use **UA / EN** in the header to switch; the choice is stored in the browser.

## Run locally

Open `index.html` in a browser, or from this folder:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploy

Any static host works: GitHub Pages, Netlify, Cloudflare Pages, or the existing `sh.org.ua` domain.

## Source content

Copy, speaker list, IBAN, forms, and social links come from the original Google Site and public fund records (EDRPOU 44738764).
