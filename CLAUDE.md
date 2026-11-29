# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

V1 is built and pushed. `personal_website_project_spec.md` remains the authoritative source for product requirements, content, markup structure, styling, and deployment. The site is a static `index.html` + `style.css` pair with one small inline script for the theme toggle, initialized as a git repo with `main` tracking `https://github.com/benkronfeld/Personal-Website`.

A blog was added after V1 on the `feature/blog` branch (blog index at `blog/index.html`, one placeholder article page, a top bar with the four links on the left and "Blog" on the right of the home page, and a "Read my <a>blog</a>" line in the bio). The spec predates this; treat the blog pages as an approved scope extension rather than a spec violation.

One V1 item is still pending and owned by the user: importing the repo into Vercel (no Vercel CLI is installed; deployment is done in the dashboard). The resume PDF is present at `assets/benkronfeldresumeoctober.pdf`.

When working here, treat the spec as the contract and implement against it — do not invent pages, sections, or links beyond what V1 scopes.

## What this is

A personal site for Ben Kronfeld, reachable from social/LinkedIn/resume traffic. A top bar holds LinkedIn, Instagram, GitHub, and Resume on the left and "Blog" on the right. The centered body holds the name, a short bio, the reach-out email line, and a "Read my blog" line. No accounts, no learning curve.

Stack: plain HTML and CSS, no framework, no build step, no dependencies, no JS in V1. Hosted on Vercel from a GitHub repo, with auto-deploy on push to `main`. Custom domain is deferred.

## Project architecture overview

There is no application architecture in the usual sense — no server, no database, no application framework, no build pipeline, no client-side state. The whole product is a static document plus its presentation, delivered by a CDN. Understanding the two axes below is enough to work anywhere in the repo.

**Runtime (what happens on a request):**

```
Browser ──GET /──────────────▶ Vercel CDN ──▶ index.html
        ──GET /style.css─────▶            ──▶ style.css
        ──GET /assets/*.pdf──▶            ──▶ assets/benkronfeldresumeoctober.pdf (new tab)
        ──GET /favicon.ico───▶            ──▶ favicon.ico (optional)
```

Vercel serves files straight from the repository root with no transformation. There is no routing, no serverless function, no API call, and no JavaScript execution. Every byte the visitor receives is a file committed to the repo.

**Composition (how the document is built):**

```
index.html
├── <head>       title, meta description, viewport, Open Graph tags   → social share previews
├── <header>     top bar: <nav> LinkedIn · Instagram · GitHub · Resume (left), Blog (right)
├── <main>
│   ├── <h1>     name; the "B" is a button that toggles dark mode
│   └── <p>      bio, reach-out email (mailto), and "Read my blog" line
├── <link>       style.css                                            → all presentation
└── <script>     inline theme toggle (.dark on <html>)
```

The separation is strict: `index.html` owns content and semantics, `style.css` owns every visual decision, and `assets/` holds binaries. Nothing crosses those boundaries — no inline styles, no content in CSS, no HTML strings anywhere else.

**Change and deploy flow:**

```
edit files → feature branch → commit → push branch → merge to main
                                                        │
                                                        ▼
                                             Vercel auto-deploy
                                                        │
                                                        ▼
                                               public *.vercel.app URL
```

The deploy step is a no-op build: Vercel copies the repo and publishes it. This is why a broken link or an unstyled page shows up immediately in production rather than failing a build — verification happens by opening the deployed URL, not by a compiler or test suite.

**Architectural invariants** (violating any of these changes the deployment model, not just the code):

- Zero dependencies and zero build step. No package manager, no bundler, no framework. Every dependency added creates a build requirement Vercel was not configured for.
- Only small inline scripts, no external ones: clicking the `B` in the name toggles a `.dark` class on `<html>`, and every page carries a tiny head script that restores the saved theme from `localStorage` so the choice survives navigation. Keep runtime logic to this; no libraries, frameworks, or build step.
- No font downloads. Times New Roman is a system font — a webfont would add a network request to the critical path and work against the sub-second load target.
- All paths are relative (`assets/...`, `style.css`) so the site works identically at a `*.vercel.app` URL and under a future custom domain without rewrites.

## Target file layout

```
index.html
style.css
blog/index.html
blog/artificial-intelligence-and-humanity.html
assets/benkronfeldresumeoctober.pdf
assets/favicon-192.png
assets/apple-touch-icon.png
favicon.ico
personal_website_project_spec.md
README.md
```

`blog/` uses `../style.css` — the same stylesheet, no second CSS file. New posts are new `.html` files in `blog/`, linked from the `<ul class="post-list">` in `blog/index.html`.

The spec's tree calls the spec file `project_spec.md`; the actual file in this repo is `personal_website_project_spec.md`. Keep using the actual filename.

## Commands

There is no build, lint, or test tooling — the site is static files served as-is.

Local preview (no install needed):

```powershell
python -m http.server 8000
# then open http://localhost:8000
```

Alternatively `npx serve .`. Vercel will serve `index.html` from the repo root; set the framework preset to "Other", leave the build command empty, and set the output directory to the root.

## Implementation conventions

Everything lives in two files plus an asset directory:

- `index.html` — a `<header class="topbar">` holding the four-link `<nav>` and a `Blog` link, then a `<main>` containing `<h1>` (with the theme-toggle `B`) and one `<p class="bio">`: a `.bio-line` bio sentence, and a `.bio-contact` flex row on the next line holding `Reach out: <mailto>` on the left and `Read my <a>blog</a>` on the right, plus the inline theme scripts. Semantic tags otherwise.
- `style.css` — loaded by every page; contains all presentation. No inline styles.
- `blog/index.html` — same top bar (right link `Home`), an `<h1>Recent posts</h1>`, and a `<ul class="post-list">` of posts (title link plus one-sentence `.post-desc`). Left-aligned via `main.post`.
- `blog/<slug>.html` — same top bar (right link `Recent posts` back to the index), then `<article>` with `<h1>` title, the same one-sentence `.post-desc`, and body paragraphs.

Constraints that matter and are easy to violate accidentally:

- **Visual identity is fixed:** white background (`#fff`), black text (`#000`), `"Times New Roman", Times, serif`, centered text in a centered 640px-max column, base font size ~18px using `rem`, side padding of at least `1rem` on mobile. The home column is vertically centered in the viewport (`body` is a flex column with `main { margin: auto }`); blog pages use `main.post`, which starts at the top instead. The bio block (`.bio`) is `width: fit-content` and left-aligned so the `R` of "Reach out" sits under the `A` of "Aspiring" and the `g` of "Read my blog" sits under the period after "University" — do not recenter it. The top bar is inset an extra `1.25rem` (total 2.5rem from the viewport edge), twice the body padding, and sits `1.875rem` from the top (1.5× the body padding).
- **Themes:** light is the default (`--bg: #fff`, `--fg: #000`); `.dark` on `<html>` swaps them to `#000` / `#fff`. Every page color comes from those two custom properties, so the whole page flips. No transitions.
- **The `B` toggle is intentionally undiscoverable:** no underline, no pointer cursor, no hover change. Only a keyboard `:focus-visible` outline reveals it.
- **No animations and no transitions.** Hover treatment is limited to a simple underline or opacity change; links stay black.
- **Links:** the top bar's left group is LinkedIn, Instagram, GitHub, Resume in that order. All four use `target="_blank" rel="noopener"`; Resume points at `assets/benkronfeldresumeoctober.pdf` (or `../assets/...` from `blog/`). Links are spaced with flex `gap`, never separator characters. The email is not in the bar: it appears inline in the bio as `Reach out: <mailto>`, followed by `Read my <a href="blog/">blog</a>`.
- **Head metadata is required, not optional:** `<meta name="viewport">`, a `<title>`, a meta description, Open Graph title + description so LinkedIn shares preview correctly, and the three icon links.
- **Icons:** a square face crop of the portrait rendered to `favicon.ico` (32px, kept at the repo root so `/favicon.ico` resolves), `assets/favicon-192.png`, and `assets/apple-touch-icon.png` (180px).
- **Resume asset:** `assets/benkronfeldresumeoctober.pdf` is present and served as `application/pdf`. Replace it in place with the same exact lowercase name; never introduce spaces, capitalization, or the timestamp prefix from source uploads.
- **Success means four working links, a resume PDF that opens in a new tab, no horizontal scroll on mobile, and sub-second load.** Anything that adds weight (frameworks, fonts to download, scripts) works against that.

Content is fixed: the bio is the short copy currently in `index.html`, and the link list is exactly LinkedIn, Instagram, GitHub, Resume with the email inline at the end of the bio paragraph. This supersedes the spec's §1.5 link table (Resume, GitHub, LinkedIn, Email) per an explicit user change; do not revert to the spec's list. The blog (index plus one placeholder post, "Artificial Intelligence and Humanity", with lorem ipsum body text) is likewise an explicit user extension; adding further posts is fine, but portfolios, an on-page resume section, analytics, and contact forms remain out of scope. Bio wording may be refined iteratively, but do not add claims not supported by the resume.

## Deployment

Done: git repo initialized, `main` pushed to `https://github.com/benkronfeld/Personal-Website` (public).

Remaining: import the repo into Vercel (framework preset "Other", no build command, root output directory). After the import, every push to `main` auto-deploys. Once Vercel assigns the `*.vercel.app` URL, add `og:url` (and optionally `og:image`) to `index.html`. The custom domain is added later.

Verify against the spec's acceptance checklist (section 2.7) before calling the site done. Live-URL items cannot be verified until the Vercel import happens.

## Branching
- Always create a feature branch before starting major changes
- Never commit directly to 'main'
- Branch naming: 'feature/description' or 'fix/description'