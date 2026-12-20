# pastew.com

My personal website — a portfolio of my favourite projects and my professional background.

🔗 **Live site: [http://pastew.com/](http://pastew.com/)**

## How it works

The site is built by GitHub Pages with [Jekyll](https://jekyllrb.com/) on every push – there is no build step to run yourself.

- `_layouts/default.html` – page shell: head, header, navigation, "Last update" (month of the last build)
- `_layouts/project.html` – a single project page (video on top, links, previous/next)
- `_includes/project-title.html` – project title with 🏆 for prize winners
- `_includes/project-card.html` – a card on the projects page
- `_projects/*.md` – one file per project; the projects page and its cards are generated from these
- `_config.yml` – site settings, including `ai_era_start` (where the "AI era / Before AI" divider goes)

## Adding a project

Create `_projects/<name>.md` (it will be served at `/projects/<name>.html`):

```markdown
---
title: "My new game"
date: 2026-03-01            # used for ordering and the year on the card
when: "March 2026"          # optional – badge on the project page (default: the year from date)
prize: "Winner · $10k"      # optional – ribbon on the card, badge on the page, 🏆 in the title
youtube: VIDEO_ID           # or: image: "/assets/images/x.png" (+ image_small: true for a narrow screenshot)
short: "One sentence shown on the card."
tags: ["Unity", "C#"]
links:
  - { label: "Devpost", url: "https://..." }
---

### About

Text in Markdown...
```

## Local preview

Needs Ruby 3.3 (e.g. `brew install ruby@3.3`):

```sh
export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

Changes to pages, projects and CSS reload automatically; after editing `_config.yml`, restart `jekyll serve`.
