# ai4mathnl.github.io

Website for the **AI4Math Workshop: Shaping the Future of Mathematics with AI**,
Friday 4 December 2026, 09:30-15:00, CWI Amsterdam.

Published at <https://ai4math.nl/> by GitHub Pages (Jekyll, built from the
`main` branch). The old <https://ai4mathnl.github.io/> address redirects there.
The custom domain is set in GitHub's Pages settings, which keeps the `CNAME`
file at the repository root in step.

## Editing

| What | Where |
|------|-------|
| Date, time, venue | `_config.yml` (`workshop:` block) |
| Programme | `_data/program.yml` |
| Breakout instructions linked from the programme | `assets/breakoutsessions.pdf`, a copy of `workshop/instructions.pdf` from the AI4MathVision repository; copy it again when `instructions.tex` changes |
| Introduction slides linked under "Documents" and from the presentation in the programme | `assets/AI4Math_Vision_Introduction.pdf` |
| Feedback slides linked under "Documents" and from the plenary session in the programme | `assets/AI4Math_Topics_FirstFeedback.pdf` |
| Organisers | `_data/organisers.yml` |
| Page text | `index.html` |
| Vision document page | `vision.html` (served at `/vision/`); its content is generated, see below |
| Styling | `assets/css/site.css` (not `style.css`: the default GitHub Pages theme writes its own file to that name) |
| Logos, icons, sharing card | `assets/img/` |

The sharing card (`assets/img/social-card.png`) is never shown on the page: it
is what LinkedIn, Slack, WhatsApp and the like display when the link is posted,
via the `image:` line in `index.html`'s front matter. It reads the title, date,
time and venue from `_config.yml`, so regenerate it whenever those change:

```bash
pip install pillow font-hanken-grotesk
python3 tools/social_card.py
```

## CWI's copy of the page

CWI also publishes a copy of this page at
<https://www.cwi.nl/en/research/computational-imaging/events/ai4math-workshop-shaping-the-future-of-mathematics-with-ai/>.
It is maintained separately, so changes to the text here have to be passed on
to CWI by hand.

## Updating the vision document

`/vision/` shows the vision document that is written in LaTeX in a separate
repository. Its text is never edited here: `tools/vision_to_site.py` converts
`vision.tex` and copies the compiled PDF that the page offers for download.
Compile `vision.tex` first, then run:

```bash
python3 tools/vision_to_site.py path/to/vision.tex
```

While `vision_draft` in `_config.yml` is true, the page says prominently that
the text is the draft discussed at the workshop, now under revision. For the final version, set
it to false and take "draft" out of the description in `vision.html`'s front
matter.

Commit the three files the script writes: `_includes/vision-body.html`,
`_data/vision.json` (title, authors, date, section titles) and
the PDF in `assets/`, which is named after the version and date in the document's `\date` line, as in
`AIM2027FutureOfMathVision - v1 - 27-11-2026.pdf`, and replaces the previous
copy. The date on
the page is the day the PDF was compiled. The list under "What was
discussed?" on the front page is made of the section titles, so it follows the
document as well.

The script understands only the LaTeX that the document uses, and stops with a
message when it meets anything else, so that nothing reaches the page garbled.
It also stops at editorial notes (`\tim{...}`, `\christoph{...}`); pass
`--draft` to show them highlighted on the page for a preview that is not
published. Footnotes are collected in a "Notes" list at the end of the page.

## Local preview

```bash
bundle install
bundle exec jekyll serve
```
