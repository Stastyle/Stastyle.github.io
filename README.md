# stastyle.github.io

My personal landing page, live at **<https://zackytech.com>**.

It is served by GitHub Pages with a custom domain, so <https://stastyle.github.io/>
redirects there.

- `index.html` is the whole site: markup, styles, script and fonts in one file.
- `CNAME` sets the custom domain. The project pages of my other repositories are served
  under the same domain, for example `zackytech.com/fusion-addins/`.
- The project grid is pulled from the GitHub API on every visit, so a new public
  repository shows up on its own. Forks, archived repos and empty placeholders are skipped.
- `projects.json` holds the editable settings: which repos are featured or hidden,
  the descriptions, the filter buttons (matched against repo topics), the contact
  email, and `extra` for projects that are not on GitHub or live in private repos.
- Each card's text comes from `projects.json`: `he` for Hebrew and `en` for English.
  A repo with no `en` entry shows its GitHub description. A description that is only a
  build tool's credit line is never shown.
- A card links to the project's live page when the repo has a Website set in its About
  box, or when GitHub Pages is turned on for it. The Website field wins if both exist.
