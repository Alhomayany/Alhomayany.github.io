# GitHub Pages Portfolio

A modern, light, minimalist personal portfolio site built with plain
HTML / CSS / JS (no build step). It contains **two isolated portfolios**:

- **Healthcare Data Analyst** — `/healthcare/`
- **Logistics Analyst** — `/logistics/`

> **Privacy note:** the two portfolios are intentionally **hidden from each
> other**. Each is a self-contained single page with no cross-portfolio or
> "Home"/"Back" navigation, so a recruiter who is given one link only ever sees
> that one portfolio. Send the correct link depending on the job.

## Pages

| Path          | Purpose                                                        |
| ------------- | -------------------------------------------------------------- |
| `/index.html` | Auto-redirects to `/healthcare/` (a neutral root entry point)  |
| `/healthcare/`| Healthcare Data Analyst portfolio (self-contained)             |
| `/logistics/` | Logistics Analyst portfolio (self-contained)                   |

## File Structure

```txt
/
├── index.html            # Auto-redirect to /healthcare/ (no landing list)
├── css/
│   └── style.css         # All shared styles (design tokens, layouts, skill tags)
├── healthcare/
│   └── index.html        # Healthcare portfolio (self-contained)
├── logistics/
│   └── index.html        # Logistics portfolio (self-contained)
└── assets/               # Placeholder dir for images/icons (see .gitkeep)
```

## Customizing

Every editable spot is marked with a `TODO` comment in the HTML files. Common
tasks:

- **Add your name / bio** — look for `TODO` inside each hero and About section.
- **Add skill tags** — copy a `<span class="skill-tag ...">` element. Available
  color classes are in `css/style.css` section 5 (e.g. `skill-tag--blue`).
- **Add a project** — copy a `.project-card` block in the Projects section.
- **Change accent color** — each page uses a theme class on `<body>`:
  - `theme-healthcare` → teal/emerald
  - `theme-logistics` → steel blue/indigo
- **Change the root default portfolio** — edit the redirect target in
  `/index.html` (the `meta http-equiv="refresh"` `url` and the fallback link).

## Running Locally

Just open `index.html` in a browser, or serve the folder:

```bash
python -m http.server
```

## Deploying to GitHub Pages

This is a **user/org site** (`<username>.github.io`), so push the contents of
this repo's root branch to GitHub. See
<https://docs.github.com/en/pages> for full instructions.
