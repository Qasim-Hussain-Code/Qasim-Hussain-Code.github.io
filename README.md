# Portfolio site

This repository holds the source of a personal research site, published at
<https://qasim-hussain-code.github.io/> through GitHub Pages. The site consists of
one static page and a small nightly job that refreshes the figures the page
reports. There is no build step, no framework and no dependency that has to be
installed before the page renders, and every component runs within the free
allowances of GitHub, Hugging Face and Google Fonts.

The guiding principle is that every claim on the page should be checkable.
Counts of repositories and datasets are read from the public GitHub and
Hugging Face interfaces at load time. The daily writing counter is computed
from a fixed start date. Publication metadata is transcribed from the records
held by the publishers and can be resolved through each article's digital
object identifier. Where a value cannot be verified, the page leaves the
element empty and says so, rather than supplying a plausible figure.

## Viewing the page locally

Opening `index.html` directly in a browser renders the whole page. One detail
differs from the published version: browsers refuse to read local files
through `fetch`, so the contribution calendar cannot load `data/activity.json`
and falls back to the public activity feed. To see the page exactly as it is
served, run a local server from the repository root and open
`http://localhost:5173`:

```powershell
npx --yes serve . -l 5173
```

Any static file server will do; the Live Server extension for Visual Studio
Code behaves the same way.

## Layout of the repository

```text
index.html                     the entire site: markup, styles and script
assets/share-card-portrait.jpg the card a link preview shows, 1200 by 630: the photograph of the
                               opening beside the name, the title and the address
assets/share-card.jpg          the earlier card, words only, kept so it can be restored
assets/portrait-cut.webp       portrait in the opening, 1100 by 1595 pixels, cut out to the hands
                               on a transparent ground
assets/portrait-studio.jpg     the earlier studio portrait, 928 by 1392 pixels, its base faded
                               to white in the file itself, kept so it can be restored
assets/portrait.jpeg           the earlier river portrait, kept so it can be restored
assets/portrait-square.jpg     square river portrait, the earlier top bar photograph, kept so it can be restored
assets/apple-touch-icon.png    the Q icon for phones that save the site to the home screen; the
                               tab icon itself is written into index.html
assets/Qasim_Hussain_CV.pdf    curriculum vitae
assets/book-cover.webp         the cover of the book, shown in the Book section
assets/certificates/           the certificates linked from Background, as PDFs
data/activity.json             daily contribution record, rewritten by the job
data/profile.json              repository and dataset counts, the download totals
                               and the date the page itself last changed
data/series.json               the daily writing series, edited by hand
data/askme-site.json           what QASIMAI, the Ask box in the corner, answers from: the
                               passages of this page
data/askme-deep.json           the detail behind them: the READMEs of the public repositories,
                               the dataset cards, the book and the published abstracts
data/askme-cards.json          general background for general questions, each with its sources
scripts/refresh.mjs            the refresh job
.github/workflows/refresh.yml  asks for the job every two hours
googlede091e7bcb349de5.html    proves to Google Search Console that the site is his; keep it as
                               downloaded, or the site's verification lapses
LICENSE                        all rights reserved
```

## Publishing

The site is served from the `main` branch of a public repository named
`Qasim-Hussain-Code.github.io`. In the repository settings, under Pages, the
source is "Deploy from a branch", the branch is `main` and the folder is the
root. Every push to `main` is a deployment; there is no build to wait for.

## The nightly refresh

GitHub exposes the contribution calendar only through its GraphQL interface,
which requires an authenticated request even for public data. The job
therefore needs a fine grained personal access token with read only access
to public repositories and no other permission. The token is stored as the
repository secret `GH_TOKEN` and appears nowhere else: not in a file, not in a
commit message, and not in this document.

Once the secret exists, running the workflow "Refresh site data" from the
Actions tab confirms that it works. The schedule then asks for a run every two
hours, but GitHub drops scheduled jobs when it is busy: of the slots in the
first ten weeks, about a third ran, and the longest gap was twelve hours. A run
rewrites `data/activity.json` and `data/profile.json` when a figure has changed
and commits them under the repository owner's name. In practice that is every
run, because each of these commits is itself a contribution, which raises the
day's count, which the next run then records.

Three cautions are worth recording. The record is the only source the calendar
has: without the token, or if the request fails, the job leaves
`data/activity.json` as it is and the page says the record could not be read
rather than drawing a shorter or emptier year. A fine grained token expires,
and until the job is changed to fail loudly the expiry is silent, so a reminder
a week before the date avoids the surprise. The page's figures are fetched live
from GitHub and Hugging Face on every visit, with `data/profile.json` as the
fallback, so a visitor who exhausts GitHub's hourly allowance sees the stored
figures instead.

## What is maintained by hand

One file, `data/series.json`, which describes the daily writing:

```json
{
  "series": [
    { "name": "Machine Learning for Biology", "start": "2026-07-24", "chapters": 5 },
    { "name": "Immunology for Everybody", "start": "2026-09-21", "length": 165,
      "chapterEnds": [15, 26, 39, 48, 57, 66, 72, 81, 92, 103, 112, 119, 130, 138, 147, 158] }
  ]
}
```

The day counts are calendar based and advance on their own from each `start`.
A series appears on the page from its start date, so moving the date delays
it. `length` is the planned number of posts and sets the dial's scale; leave
it out for an open-ended series.

Chapters are counted in one of two ways. For a series with a fixed plan,
`chapterEnds` lists the day on which each chapter's last post appears, and the
page counts the chapters whose end day has passed. For an open-ended series,
`chapters` is raised by hand when a chapter is finished: open the file on
GitHub, press the pencil, change the number and choose "Commit changes". If
both are present, `chapters` wins, so a slipped schedule can be corrected by
hand.

Everything else is either fetched live from GitHub and Hugging Face, or listed
in the `REPOS` and `DNAME` objects. A new repository is one line in `REPOS`, in
the form `['repository_name','group_id']`; a new dataset appears on its own,
because the table is read from Hugging Face on every load, but it is worth
giving it a line in `DNAME`, which holds the written name of each dataset. A
dataset with no line there is titled from its identifier.

## Known items

- The repository index uses the names exactly as they appear on GitHub. If a
  repository is renamed, change its entry in the `REPOS` array (and in `DSETS`
  for the Hugging Face dataset of the same name) in the same commit.

## Licence

All rights reserved. Nothing in this repository may be copied or reused, in whole
or in part, without the written permission of the author; see `LICENSE`.
