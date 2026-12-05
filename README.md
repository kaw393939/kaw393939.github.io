# Keith Williams

Personal professional homepage, built with VitePress and a custom Vue theme.

## Editorial direction

**Teaching AI. Rethinking Education.** The site presents two connected missions: help people use AI with judgment, and investigate how AI changes learning, assessment, and curriculum.

- `docs/index.md` and `docs/.vitepress/theme/Layout.vue`: homepage and dual-mission overview.
- `docs/teaching.md`: practical AI education and grounded classroom examples.
- `docs/research.md`: proposed research questions and methods; not a claim of completed empirical research.
- `docs/research/systems/`: six source-linked research articles, a preliminary advisor proposal and faculty literature map. These are working papers, **not** peer-reviewed publications or claims of advisor approval.
- `CONTENT_SOURCES.md`: external evidence and publication-status guardrails for project and career claims.

These pages are separate search/index destinations. Navigation also links to the documented public projects, work experience, and a contact flow. Public GitHub Issues remain public; the NJIT faculty profile is the alternative professional contact reference.

## Development

```sh
npm ci
npm run dev
```

## Production

```sh
npm run build
npm run preview
```

The main navigation and project card link to the **published** [Ordo Knowledge Lab](https://keithwilliams.org/knowledge-lab/). The portfolio Pages site hosts a **pinned, built mirror of its VitePress source** at `/knowledge-lab/`. The standalone Lab can serve `/is373-rag/`. The portfolio includes redirects at that path for deployments where the standalone site does not serve it. Its source stays in [kaw393939/is373-rag](https://github.com/kaw393939/is373-rag); this repository pins its exact public revision in `scripts/knowledge-lab-release.mjs`, verifies the subpath, and deploys both websites together. Update the pin deliberately to promote later project changes.

On `main`, GitHub Actions builds and checks both sites, then attempts publication to the existing `gh-pages` branch. A push is not proof of a Pages rebuild; inspect the live site separately. You can also publish manually with an authenticated GitHub CLI account:

```sh
npm run deploy
```

The deploy script builds both VitePress sites and updates the `gh-pages` branch without a force push. GitHub Pages serves that branch from `/`. Source and issue templates live on `main`. Main-branch pushes invoke the publishing workflow. A deployment is complete only after the public site is verified. This setup uses the existing repository permissions and does not require permission to create GitHub Actions workflows.

## Hero narration

The homepage includes an optional 16-second AI-narrated audio introduction, generated with ElevenLabs. The MP3 is committed at `docs/public/audio/portfolio-intro.mp3` and published as a static asset. It does not autoplay or preload; visitors can use a play/pause button or read the transcript in `docs/.vitepress/theme/components/HeroAudio.vue`. The synthetic narrator is identified on the page and is not Keith's recorded or cloned voice.

## Editing the homepage edition

In `docs/index.md`, set `edition.lead` to an article’s public path and list the other articles under `edition.supporting` in display order. Use different paths for each position. The third supporting item uses the text-only briefing style. The homepage inherits the article’s headline, teaser and cover art. Its LinkedIn preview uses the lead article’s sharing image.

Optional entries in `edition.overrides` are keyed by article path. Set `headline`, `teaser`, `label`, `caption`, or `linkLabel` there to change the homepage treatment. A two-line headline emphasizes the second line on the cover. Article pages and Writing cards keep their original copy. Build and check the edition with `npm test`.

## Content and imagery

Homepage structure lives in `docs/.vitepress/theme/Layout.vue`; repeatable content lives in `theme/content.ts`, shared identity and URLs in `.vitepress/site.ts`, icons in `theme/components/SiteIcon.vue`, and styles in `theme/style.css`. The profile uses an AI-assisted editorial portrait adapted from Keith’s classroom photograph. Its three responsive WebP files are in `docs/public/images/keith-williams-editorial-*.webp`; `site.ts` supplies the author image to search and social metadata.

No analytics, tracking scripts, embedded contact forms, or external font requests are included.

For new editorial illustrations, keep the original JPEG or PNG under `docs/public/images/`. Starting the dev server or building the site generates responsive WebP files with Sharp. Run `npm run images` after adding or replacing an image during a dev session. The homepage, Writing index, and article covers use those files according to their display size. Social previews retain the original image URLs.

The Selected Projects and Zambia field-experience sections are driven by `theme/content.ts`. Project summaries distinguish published foundations, alpha software, and a teaching template from unfinished work. Their public evidence is recorded in [CONTENT_SOURCES.md](CONTENT_SOURCES.md). Recheck release status and capabilities before updating these claims; do not present a roadmap, classroom exercise, or proposed outcome as delivered work.

## Public conversations

The website contact button opens GitHub's native issue form at:

https://github.com/kaw393939/kaw393939.github.io/issues/new?template=contact.yml

The form is defined in `.github/ISSUE_TEMPLATE/contact.yml`. It uses GitHub's required title input, one required message field, and a required public-visibility acknowledgment. There is no email field, backend, credential, or automatic submission. Replies stay in the issue under the visitor's GitHub account.

Both the website and issue form explain that messages and replies are public and that GitHub sign-in is required. Visitors should not include private information. `blank_issues_enabled: false` guides visitors toward this form; it is not a privacy or security boundary and maintainers can still create blank issues.

Issue templates become available only after they are on the default branch and repository Issues are enabled. This public contact flow belongs only to this website repository. It does not integrate with any other repository.

## Quality checks

Run `npm test` before publishing. It builds the production site and checks pre-rendered content, SEO metadata, JSON-LD, sitemap/noindex behavior, image references and size budgets, accessibility markup, and muted-text contrast. These checks do not replace browser keyboard, responsive-layout, screen-reader, or real-device testing.

The current editorial headshot is published at 480, 960, and 1200 pixels square. Export WebP derivatives without private metadata and update the responsive image references when replacing the portrait. The legacy image optimizer applies to the older source photographs and illustrations.

The navigation supports Escape dismissal, outside-click dismissal, and resets across layout breakpoints. The page uses SVG arrow icons rather than platform-dependent text glyphs.

## Life Tracker guide

`docs/life-tracker.md` explains the general private-repository workflow, practical setup steps, and human–AI collaboration at `/life-tracker`. It is linked from Selected Projects. The public starter checklist is `docs/public/life-tracker-starter.txt`; article styling lives in `theme/guide.css`. The fictional example and starter contain no private records. Do not copy private records or private source links into this public site.

The guide describes a working method, not an installable app or an automatic reminder service. Preserve that distinction when updating it.

## Personal story and domain

The homepage, Teaching and Research pages use a personal, plain-language voice. `docs/about.md` expands the biography Keith supplied from his older site. Proposed community initiatives are labeled as ideas, not operating programs. Keep those distinctions when editing.

The canonical domain is `https://keithwilliams.org`. `docs/public/CNAME` is copied into the built root and retained by the existing publication script. The Knowledge Lab mirror uses the same domain. DNS and GitHub Pages configuration are separate from source publication; verify HTTPS and the live hostname before announcing a domain migration.

## AI careers research

The public [AI Careers field guide](https://keithwilliams.org/ai-careers) lives in `docs/ai-careers.md`, with prominent homepage and navigation links. It separates internships from experienced roles and dates all employer-source checks. Recurring research should update this existing destination, not create duplicate pages or schedules. Before publication, reopen sources, recheck deadlines and availability, distinguish salary from annualized internship pay, preserve uncertainty and never turn a selected sample into market-wide claims. No private applications or student records belong here.

The November 12 skills report adds 50 distinct requisition descriptions across five role families (10 each). Raw research summaries are in `research/careers/2026-11-12/`; the normalized public dataset is `docs/public/research/ai-careers-2026-11-12.json`. The page includes skills-mention counts and expandable per-posting evidence. Preserve indexed-only, historical PDF and elapsed-fill-date caveats. Read `research/CAREERS_METHOD.md` before updating; counts are within this convenience sample, not market estimates. Regenerate/reconcile the public dataset, displayed counts and per-posting summaries together, then run `npm test`. The existing scheduled research should maintain this destination; do not create a duplicate schedule.

`docs/internships-entry-level.md` is the student front door to the separately maintained Career Atlas `/jobs/` explorer, source ledger and learning roadmap. It does not duplicate or refresh that dataset. `docs/ai-programs.md` records dated provider eligibility and access opportunities alongside the proposed enterprise AI safety and governance initiative. Keep application records and account IDs private, distinguish student benefits from faculty research awards, and recheck provider terms before changing availability. These pages and the AI Careers field guide share resource navigation.
