# Changelog

Notable changes to the UNBL user documentation: new and rewritten guides, new
languages, and changes to how the site is built. Typo fixes and small wording updates
aren't listed; see the [commit history](https://github.com/unbiodiversitylab/unbl-documentation/commits/main)
for those.

Add an entry under **Unreleased** in the same PR as your change. Group entries as
*Content*, *Translations* or *Site and tooling*.

## [Unreleased]

### Translations
- Russian brought up to date with English (all 2026 H1 changes), as machine drafts
  awaiting native review.
- Spanish and Portuguese brought up to date with English (all 2026 H1 changes), as
  machine drafts awaiting native review. Spanish button labels fixed (#42).
- Portuguese standardised on European Portuguese (#42); Brazilian Portuguese proposed
  as a separate language (#43).

### Content
- UNBL assistant: a new section, Find datasets with the UNBL assistant, on the find
  datasets page, with two new screenshots of the assistant in all five languages and two
  new inline icons. AI is added to the acronym tooltips, and the assistant's name in each
  language to the glossary.
- Place panel dashboards (#88): the custom metrics, dynamic metrics and add places pages
  describe a place's dashboards listed one after another, with the row of dashboard
  buttons in place of the Dashboard menu (all five languages). Their screenshots of the
  place panel are retaken from the current map app, as are those of the clip and export
  and workspace viewing pages: 13 screenshots, in all five languages except the custom
  metrics page's English-only ones. The workspace viewing page's screenshot of the clip
  and export form, which still showed the old place panel, is removed.
- Custom metrics: clicking CALCULATE METRIC is now step 4 of Viewing dashboards and
  widgets, with a new screenshot of the button (figure 21); the two Bhutan widget
  screenshots and the final map view are retaken from the current map app, and the time
  series example (widget settings and widget) is now a line graph (all five languages,
  English screenshots).
- Custom metrics translations (Spanish, French, Portuguese, Russian) name every control
  as the app shows it in that language, with the English label of the screenshots in
  brackets the first time it appears. Their wording for dashboard and metric follows the
  app and the glossary (Spanish tablero, Portuguese painel, Russian приборная панель and
  показатель), and dashboard is added to the glossary. The English page says GENERATE A
  SLUG NAME, as the button reads.
- House style: UI labels are now written in bold without quote marks (CONTRIBUTING.md).
  Applied to every page in all five languages, except Add your own geospatial data to
  your workspace, which follows once its open PRs (#69, #70) merge.
- Public platform screenshots retaken from the current map app on ten pages (13
  screenshots, all five languages): navigation, language, map view, registration,
  find a country, dynamic metrics, find datasets (figure 2), DPG open data, clip and
  export, and download global datasets. Steps and alt text updated to match (Dashboard
  menu order, dataset information in the legend, the clip and export panel's child
  layer list, the DPG open data steps' category and CLEAR options, translated controls
  named as the app shows them), and new account and filter icons in the text where the
  steps mention them (the filter icon also on the find a country, find datasets,
  dataset information, time series and workspace viewing pages). The base map page is
  renamed "How do I show or hide place labels and roads, or switch to 3D Globe or
  satellite view?", and a new figure 2 under the Roads step shows the dark base map with
  roads switched on at zoom level 7 (all five languages).
- Toggle icons beside the steps that use a toggle (all five languages). Steps now say to
  click or press the toggle button on, followed by the switched-on icon (find datasets,
  DPG open data, dynamic metrics, time series, workspace viewing, add places, custom
  metrics, and ELSA's editing, heatmap and download pages). The switched-off icon marks
  a dataset that isn't loaded yet (dataset information) and switching Use layer
  categories off (custom metrics).
- Translated pages name controls as the app shows them: the account page (Spanish,
  French, Portuguese, Russian) and the workspace viewing, admin, user management and add
  places pages (Spanish, French, Russian), including role names and place types. The
  user management and add places pages match the current admin app in all five
  languages (the Add users to … field with one role, VIEW AND EDIT SHAPE, the DRAW ON
  MAP tab and the Dashboard menu). The navigation note says when the button reads
  WORKSPACES, and the Spanish account screenshots are back in order.
- Customize dataset views: new legend screenshot in all five languages (now with a
  Portuguese one), with alt text naming the layers shown; information, opacity, show and
  hide icons retaken from the current legend (the show icon is no longer squashed).
- Base map controls page: the new dark base map, a note that roads only appear at higher
  zoom levels, and new screenshots of the MAP CONTROLS menu (all five languages).
- Find datasets page: new section on sorting the dataset list (A–Z/Z–A, Date added)
  and grouping it by category, with a new screenshot in all five languages. The page's
  other screenshots retaken from the current app (figures 1, 3 and 4), and the optional
  "navigate to your area of interest" step removed.
- Time series datasets page rewritten for the legend timeline (Play, Pause, slider), with
  the dropdown section removed and new screenshots of the Time series tag filter and a
  timeline legend, in all five languages (Portuguese ones new).
- ELSA Annex 3: data layer change log, in all five languages, linked from Annex 2 and
  the ELSA guide index.
- What's new page (all five languages); data storage info sheet added to the Workspaces
  menu; partner logos on the translated home pages (#40).
- Alt text for every image (about 150 per language, 710 in all), describing what each
  screenshot shows for its step, in the page's language. Icons have consistent names
  ("Information", "More options (three dots)", …). Missing alt text now fails the PR check.
- 2026 H1 English updates (#34): embedded tutorial videos on most public platform pages
  (all five languages); new Protected Connected Index, Coastal Eutrophication and marine
  metrics; clip and export now downloads GeoJSON boundaries; ELSA guide uses
  "area-based targets" instead of "constraints", with new screenshots; workspace guide
  chapters 1–6 updated. Translations of the text changes are pending.

### Site and tooling
- Icons in the text (`{.inline-icon}`) sit in the line at their own proportions, with
  no "Figure N" caption or lightbox; screenshot figure numbers no longer count them.
- English pages use British spelling (UN style); admonitions use one syntax; broken
  links to page sections now fail the build (5 fixed).
- The translation drift report ignores mechanical commits listed in
  `.git-blame-ignore-revs`.
- "Last updated" date on every page, acronym tooltips in the reader's language
  (`includes/abbreviations*.md`), and screenshots shown at full column width instead of
  50% (#40).
- Screenshots moved to one folder per section with localized names
  (`creating-analysis-05.png` + `creating-analysis-05.fr.png`); every language now uses
  the same image references and falls back to English automatically.
- Deleted 18 unused GIFs and other unreferenced images; compressed, resized (max
  1600 px) and palette-reduced screenshots. Built site 396 MB → 84 MB; no screenshot
  over 1 MB.
- `check_docs.py` checks the image convention, flags unused images, and fails PRs that
  add images over 1 MB.
- Added `CLAUDE.md` and shared Claude Code configuration (`.claude/`): project
  instructions, the `/add-page`, `/translate`, `/translation-status`, `/review-page` and
  `/document-feature` skills, a `translation-reviewer` agent, permissions that prevent
  pushing to `main`, and a hook that checks changes before Claude finishes.
- Added `scripts/check_docs.py`, which checks translation parity, nav translations,
  broken links and images, alt text, image sizes and translation drift.
- Added `i18n/glossary.yml`, terminology in all five languages seeded from existing
  translations.
- Added a PR check (strict build + repository checks + translation summary), Dependabot,
  PR and issue templates, a draft CODEOWNERS and shared VS Code recommendations.
- Deployment now uses GitHub's official Pages actions instead of `mkdocs gh-deploy`, so
  the repository no longer grows with every published build.
- Pinned all Python dependencies, and made `environment-mkdocs.yaml` read from
  `requirements.txt`.
- Replaced QUICKSTART.md, FILE_PURPOSES.md and CUSTOM_DOMAIN_SETUP.md with a shorter
  README.md and a new CONTRIBUTING.md. The custom domain is no longer planned.
- Removed unused configuration (the `mike` version selector, and a feedback widget that
  never appeared because no analytics provider is configured) and stray `.Rhistory` files.

## 2026

### Content
- Custom metrics section for UNBL workspaces (EN, with ES/FR/PT/RU translations).
- Data security sheet for workspaces (all five languages).
- UNCCD targets in the Spanish ELSA guide.

### Site and tooling
- UNBL logo and favicon.
- Deep-linking support for the WordPress embed (`notify-parent.js`).
- Removed the compromised polyfill.io script.
- Moved the repository to the `unbiodiversitylab` GitHub organisation.

## 2025

### Content
- UNCCD targets added to the ELSA guide.
- Guide to UNBL Secure Workspaces (EN, then ES, FR, PT, RU).
- Revised guide to the UNBL Public Platform and the ELSA tool, including reviewed FR
  and ES versions and the Russian ELSA guide.

### Site and tooling
- Migrated from Sphinx/reStructuredText on ReadTheDocs to MkDocs Material on GitHub
  Pages, with multilingual support via mkdocs-static-i18n. The earlier training
  materials and country-specific guidance were not carried over.

## 2023–2024

- First public version of the documentation, with the public platform guide and the
  FR, ES, PT and RU language structure.
