# Homepage Status

## Phase: Hugo website and CV maintenance
## Priority: MEDIUM
## Last Updated: 2026-12-24

## Current State

- This directory is the `lfb-1/lfb-1.github.io` Git submodule. The author chose a full migration to Pascal Michaillat's **hugo-website**, using its vendored PaperMod theme. The previous unpublished Minimal Light adaptation was discarded.
- `config.yml`, `content/`, `layouts/`, and `assets/` define the site. The homepage introduction begins “I am a Postdoctoral Researcher …” and retains Recent News, contact icons, and a CV icon; the CV button and text navigation entry were removed. The research description is a separate paragraph: “My research lies at the intersection of computer vision, medical image analysis and deep learning.”
- The homepage introduction and Recent News share a responsive column capped at 1024 px. Both use the page gutters on small screens. The research description starts a separate paragraph.
- Publications, News, Experience, and Academic Service have separate pages. `/publications/` includes every CV record, with 39 published or accepted papers and two preprints. It retains author order, equal-contribution markers, and venue qualifiers. RaFL is listed under 2027 following the author's confirmation of its ICLR acceptance. Its title and authors follow the [arXiv record](https://arxiv.org/abs/2611.17707). The 2026 list contains 13 papers, including the JACC paper. The homepage links to the complete list.
- GitHub Pages is configured through `.github/workflows/hugo.yml`: tests, a pinned **Hugo Extended 0.169.0** build, and artifact deployment. Pull requests validate without deploying. Only Hugo's `public/` output is published.
- `cv/fbl_cv.pdf` and `static/fbl_cv.pdf` are identical PDFs, rebuilt after adding RaFL. The public `/fbl_cv.pdf` and `/thesis/ElsnerTalk.pdf` addresses are preserved. `scripts/publish_cv.py` copies the compiled CV and updates the SHA-256 cache version in `config.yml`.
- `scripts/sync_scholar.py` maintains the Scholar snapshot and CV report. The monthly workflow then regenerates `data/publications.json` from the curated CV, using matched Scholar records only for links. Hugo configuration, news, pages, templates, and the CV are preserved. No live Scholar refresh was performed for these site updates.
- The CV retains **Deep Learning With Longitudinal Electrocardiograms Predicts Atrial Fibrillation Better Than a Single Electrocardiogram**, by Sunwoo Kwak, Fengbei Liu, Nusrat Binta Nizam, Peter Okin, and Mert R. Sabuncu. The author confirmed publication in **JACC: Advances** and subsequently confirmed **2026** as the publication year. The DOI remains unfilled pending confirmation.
- Recent News contains 19 entries spanning 2020–2026, with six shown on the homepage. The latest entry announces RaFL's ICLR 2027 acceptance and links to the publication entry and arXiv preprint. Dates use confirmed announcement months where available and the CV publication year otherwise. The earlier CT-LVEF exclusion applies to News. The full Publications page includes that paper.
- The footer displays the author's copyright and Cornell Tech address; the visible “Made with hugo, papermod, & hugo-website.” attribution was removed at the author's request. Template licenses and provenance remain in the repository.
- The November 2026 Hugo update passed 20 unit tests and desktop, tablet, and mobile browser checks. See `data/jacc_year_update_2026-11-12.json` for that verification record. Deployment history is recorded in the Vault's `wiki/projects/homepage.md`.

## Next Actions

- [ ] Add the JACC: Advances DOI when confirmed by the author or publisher.
- [ ] Review the next Scholar sync and reconcile the author-confirmed publication when indexed.

## Important Paths

- `config.yml`: profile, navigation, contact links, versioned CV links, and curated news.
- `content/`: Markdown pages; `layouts/` and `assets/`: Hugo templates and styling.
- `.github/workflows/hugo.yml`: build validation and Pages deployment.
- `cv/fbl_cv.tex`: canonical CV source; `cv/UPDATE_LOG.md`: update history.
- `cv/fbl_cv.pdf`, `static/fbl_cv.pdf`: matching CV PDF copies.
- `scripts/publish_cv.py`, `scripts/build_publications.py`, `SYNC.md`, `cv/WORKFLOW.md`: maintenance workflow.
- `data/publications.json`: complete CV-based publication-page data; checked for staleness during builds.
- `data/scholar.json`, `data/sync_report.md`: saved Scholar inventory and CV comparison, excluded from the published site.
- `THIRD_PARTY_NOTICES.md`: pinned template provenance and included MIT licenses.
