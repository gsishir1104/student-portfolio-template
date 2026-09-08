# Sishir Gottumukkala — Portfolio

A personal portfolio website that brings together education, experience, technical skills, project links, and contact information. Built with HTML and CSS, it provides a straightforward entry point for reviewing Sishir's work.

## Website features

- A profile introduction and photograph.
- Anchor navigation to About, Skills, Experience, Projects, and Contact.
- Education, experience, certification, and leadership sections.
- Project cards linking to source repositories and external demos.
- Game-project links and email/LinkedIn contact links.
- Responsive layouts using CSS Grid, Flexbox, and a mobile breakpoint.

## Technology

The page uses plain HTML and CSS, with no framework, package installation, or build step. A small `script.js` file is present, but `index.html` does not load it; the current page's navigation and links work through HTML.

## Run locally

```bash
git clone https://github.com/gsishir1104/sishir-portfolio.git
cd sishir-portfolio
```

Open `index.html` in a modern browser.

For an optional local server, install Python 3 and run:

```bash
python -m http.server 8000
```

Then open [localhost:8000](http://localhost:8000).

## Source guide

| File | Responsibility |
| --- | --- |
| [index.html](index.html) | Portfolio content, navigation, project cards, and contact links |
| [style.css](style.css) | Theme, typography, grids, cards, and mobile layout |
| [profile.jpg](profile.jpg) | Profile photograph |
| [resume.md](resume.md) | Separate resume document |
| [script.js](script.js) | Console message; currently not loaded by the page |

## Selected repositories

For implementation details and current project scope, see the individual README files:

- [AI Resume Analyzer](https://github.com/gsishir1104/ai-resume-analyzer): browser-based keyword comparison.
- [Job Market Intelligence Dashboard](https://github.com/gsishir1104/job-market-intelligence-dashboard): interactive dashboard using embedded sample data.
- [Player Retention Predictor](https://github.com/gsishir1104/player-retention-predictor): randomized retention-metrics UI demo.
- [SwapSkill](https://github.com/gsishir1104/swapskill): Python session-booking and credit-transfer prototype.
- [Job Tracker API](https://github.com/gsishir1104/job-tracker-api): Java/Spring Boot backend scaffold.

Some project descriptions on the website describe broader ambitions than the implementations currently contain. The linked repository README files distinguish implemented features from future work.

## Engineering focus

Semantic page sections, anchor navigation, responsive layout, reusable card styling, and organization of a professional portfolio. This repository presents project information; it does not contain the implementations of the projects it links to.

## Connect

[Sishir on GitHub](https://github.com/gsishir1104) · [LinkedIn](https://linkedin.com/in/sishir-gottumukkala-9a7a43235)
