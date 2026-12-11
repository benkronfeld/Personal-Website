# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

The site has been redesigned (V2) as a Claude-style chat interface. The home page is now an app shell: a left sidebar with Ben's four links and an active conversation, and a chat pane where the prompt "Who is Ben Kronfeld?" is answered with a short bio. The blog was removed entirely at the user's request — the `blog/` directory, the blog link, and the blog mentions are gone. Do not reintroduce a blog or extra pages.

`personal_website_project_spec.md` describes V1 and remains useful as historical product context, but its layout, links, and "Read my blog" content are superseded by the V2 interface. Treat the current page content and this file as the contract. Do not invent pages, sections, links, or biographical claims beyond what is on the site.

One deployment item is still pending and owned by the user: importing the repo into Vercel (no Vercel CLI is installed; deployment is done in the dashboard). The resume PDF is present at `assets/benkronfeldresumeoctober.pdf`.

The V2 work was done on `feature/claude-interface`; merge to `main` through the normal branch flow when it is ready.

## What this is

A personal site for Ben Kronfeld, reachable from social/LinkedIn/resume traffic. It looks and behaves like a Claude desktop conversation:

- The sidebar holds the Claude-style wordmark, LinkedIn, Instagram, GitHub, and Resume links, a "Recents" entry for the active conversation, and a footer with Ben's account and the theme toggle.
- The chat pane shows a user prompt bubble, "Who is Ben Kronfeld?", and an assistant response with the bio and contact information.
- The composer at the bottom opens an email to Ben when submitted. It is not connected to an AI service; the assistant response is static copy.

Stack: plain HTML and CSS with one small inline JavaScript block. No framework, no build step, no dependencies, no server, no API calls. Hosted on Vercel from a GitHub repo with auto-deploy on push to `main`. Custom domain is deferred.

## Project architecture overview

There is no server, database, application framework, or build pipeline. The product is a static document plus its presentation and a handful of client-side interface behaviors, delivered by a CDN.

**Runtime (what happens on a request):**

```
Browser ──GET /──────────────▶ Vercel CDN ──▶ index.html
        ──GET /style.css─────▶            ──▶ style.css
        ──GET /assets/*.pdf──▶            ──▶ assets/benkronfeldresumeoctober.pdf (new tab)
        ──GET /favicon.ico───▶            ──▶ favicon.ico
```

Vercel serves files straight from the repository root with no transformation. There is no routing, serverless function, or API call. The inline script runs in the browser for UI only: theme persistence, the mobile drawer, sharing, and turning the composer into a `mailto:` link.

**Composition (how the document is built):**

```
index.html
├── <head>       title, meta description, viewport, Open Graph, theme-color, icon links, DM Sans + Source Serif 4 font links
├── <aside>      sidebar
│   ├── <a>      Claude-style brand wordmark (links home)
│   ├── <nav>    LinkedIn · Instagram · GitHub · Resume (all target="_blank")
│   ├── section  Recents → active "Ben Kronfeld" conversation
│   └── footer   account link (mailto) + theme toggle
├── <main>       chat column
│   ├── header   "Ben Kronfeld" title + Share
│   ├── chat     user bubble + assistant status/prose
│   └── composer "Reply" input + send → mailto
├── <link>       style.css
└── <script>     inline UI behaviors
```

The separation is strict: `index.html` owns content and semantics, `style.css` owns every visual decision, and `assets/` holds binaries. No inline styles, no content in CSS.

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

The deploy step is a no-op build: Vercel copies the repo and publishes it. A broken link or an unstyled page shows up immediately in production rather than failing a build — verify by opening the deployed URL.

**Architectural invariants:**

- Zero dependencies and zero build step. No package manager, bundler, framework, or preprocessor.
- Inline scripts only, no external ones and no libraries. The script must stay small and limited to interface behavior (theme, drawer, share, mailto). It must not add a real AI backend, analytics, or third-party embeds.
- Exactly two webfonts, both from Google Fonts with `display=swap`: DM Sans at weights 400 and 500 for the interface, and Source Serif 4 at weights 400 and 600 for assistant responses. Do not add any other webfonts or external font requests. Claude's typefaces are not used.
- All paths are relative (`assets/...`, `style.css`) so the site works at a `*.vercel.app` URL and under a future custom domain without rewrites.
- The chat is a static presentation. The assistant reply is content, not a generated response; do not wire it to an API.

## Target file layout

```
index.html
style.css
assets/benkronfeldresumeoctober.pdf
assets/favicon-192.png
assets/apple-touch-icon.png
favicon.ico
personal_website_project_spec.md
README.md
CLAUDE.md
```

There are no other pages. The blog and its two HTML files were deleted; keep the site a single page.

## Commands

There is no build, lint, or test tooling — the site is static files served as-is.

Local preview (no install needed):

```powershell
python -m http.server 8000
# then open http://localhost:8000
```

Alternatively `npx serve .`. Vercel will serve `index.html` from the repo root; set the framework preset to "Other", leave the build command empty, and set the output directory to the root.

## Implementation conventions

### Markup structure

- `index.html` — an `.app` grid containing `<aside class="sidebar">` and `<main class="chat">`, plus one inline script before `</body>`.
- Sidebar: `.brand` (starburst mark + "Claude" wordmark linking home), `.side-nav` with the four links in order (LinkedIn, Instagram, GitHub, Resume), a `.side-section` with a `.side-label` "Recents" and the active `.chat-item`, and `.side-footer` with the account `mailto` link and `.theme-toggle`.
- Chat header: `<h1 class="chat-title">Ben Kronfeld</h1>` on the left, `.share-btn` on the right, and a `.menu-btn` hamburger that only appears on narrow screens.
- Conversation: `.turn.turn-user` with a `.bubble` containing exactly "Who is Ben Kronfeld?"; `.turn.turn-assistant` with a `<details class="status">` ("Checked this site for Ben Kronfeld") and a `.prose` block.
- Composer: a `.composer` form containing a labelled `#reply` input with placeholder "Reply" and a `.send-btn`; a `.composer-note` below it reads "A personal site inspired by Claude." and "Reply sends an email to Ben."
- Keep semantic elements and accessible names: `aria-label` on icon-only buttons, `aria-expanded`/`aria-controls` on the menu button, `aria-current="page"` on the active conversation, and a screen-reader label for the reply input.

### Visual identity

The interface deliberately mirrors Claude's desktop app. Do not replace it with the old centered Times New Roman layout.

- **Tokens:** all colors are CSS custom properties on `html`; `html.light` overrides them. The default theme is dark.
  - Dark: `--bg #262624`, `--bg-sidebar #1f1e1c`, `--bg-elevated #31302e`, `--bg-hover #2f2e2b`, `--fg #f2f0e9`, `--fg-muted #a5a29a`, `--fg-faint #85827a`, `--border #3a3935`, `--accent #d97757`.
  - Light: `--bg #faf9f5`, `--bg-sidebar #f0eee6`, `--bg-elevated #ffffff`, `--bg-hover #e7e3d8`, `--fg #1f1e1d`, `--fg-muted #6b6961`, `--fg-faint #858177`, `--border #ddd9cc`, `--accent #c96442`.
  - Every surface and text color comes from these tokens so both themes flip cleanly.
- **Type:** two families, both from Google Fonts (`family=DM+Sans:wght@400;500&family=Source+Serif+4:wght@400;600&display=swap`) with preconnects to `fonts.googleapis.com` and `fonts.gstatic.com`.
  - DM Sans is the interface face. `--font-ui` puts DM Sans first with a system sans fallback. Weight 400 covers user messages, the composer input, the sidebar chat list, and general UI text; weight 500 covers buttons (Share), labels (section labels), headings (brand, chat title), the active sidebar item, and the avatar initial.
  - Source Serif 4 is the assistant response face. `--font-serif` puts Source Serif 4 first with a Georgia/serif fallback, and `.prose` uses it at weight 400. Strong text inside the prose uses 600.
  - No other webfonts or font requests.
- **Layout:** 288px sidebar, 768px max chat column with 24px side padding, 56px chat header, app shell fills `100dvh` and does not scroll as a whole; only the conversation scrolls. Sidebar rows are 36px with 14px labels; the user bubble is 16px DM Sans with 10px/16px padding and a 16px radius; assistant prose is 16px Source Serif 4 at 1.65 line-height; the composer is 56px tall with a 16px radius and a centered 12px note.
- **Default theme is dark;** the light theme is an explicit option. The head script reads `localStorage.theme` and adds `.light` before paint, so the saved theme survives reloads. The toggle lives in the sidebar footer and swaps a sun/moon icon.
- **Responsive:** at `max-width: 840px` the sidebar becomes a fixed off-canvas drawer (`width: min(86vw, 300px)`), the hamburger appears, and a scrim covers the chat. Opening moves focus to the first sidebar link; Escape, the scrim, and link clicks close it. No horizontal scrolling at any width.
- **Motion:** only the drawer, scrim, and details chevron transition, and `prefers-reduced-motion` disables them. Do not add page-load animations or decorative motion.
- **Icons:** inline SVG line icons only, `aria-hidden="true"`. No icon packages. The brand mark is a simple starburst drawn in SVG.
- **Links:** the sidebar order is exactly LinkedIn, Instagram, GitHub, Resume. All four use `target="_blank" rel="noopener"`. Resume points at `assets/benkronfeldresumeoctober.pdf`. The account row and the bio email use `mailto:ben.e.kronfeld@gmail.com`. Do not turn links into buttons or use separator characters.
- **Head metadata is required:** `<meta name="viewport">`, `<title>`, meta description, Open Graph title + description, `theme-color`, the three icon links, and the Google Fonts preconnect + DM Sans/Source Serif 4 stylesheet links.

### Content

- The prompt bubble is exactly "Who is Ben Kronfeld?" (with the question mark).
- The assistant reply may only use information already on the site: Ben is an aspiring tech entrepreneur, a current student at Lehigh University, his email is `ben.e.kronfeld@gmail.com`, and LinkedIn/Instagram/GitHub/resume are in the sidebar. Do not add majors, clubs, ventures, projects, hometown, or job titles from screenshots, memory, or the resume unless the user explicitly asks to expand the bio.
- Keep the interface attribution line, "A personal site inspired by Claude." The site is a homage, not an Anthropic product; do not claim affiliation or use official Claude/Anthropic logos.
- The composer is not a contact form or an AI input. Submitting a non-empty reply must open `mailto:ben.e.kronfeld@gmail.com` with the message; submitting empty focuses the input. Do not add a fake bot response.
- Out of scope: blog, portfolios, on-page resume sections, analytics, contact forms, accounts, and any backend.

### Behavior

- Theme: toggle `.light` on `<html>`, save `'light'`/`'dark'` in `localStorage`, and update the button's `aria-label` and `title`.
- Drawer: toggle `body.nav-open`, keep `aria-expanded` in sync, focus the first sidebar link on open, and return focus to the menu button on Escape/scrim close. Close when the viewport crosses above 840px.
- Share: use `navigator.share` when available, otherwise copy the URL to the clipboard and briefly change the label to "Copied".
- Reply: prevent the default submit, trim the input, open a `mailto:` with subject "Hello from your website" and the typed text as the body.
- Success means the four links work, the resume opens in a new tab, the theme survives reload, the mobile drawer is keyboard-usable, there is no horizontal scroll, and the page still loads in under a second.

## Deployment

Done: git repo initialized, `main` pushed to `https://github.com/benkronfeld/Personal-Website` (public).

Remaining: import the repo into Vercel (framework preset "Other", no build command, root output directory). After the import, every push to `main` auto-deploys. Once Vercel assigns the `*.vercel.app` URL, add `og:url` (and optionally `og:image`) to `index.html`. The custom domain is added later.

## Branching

- Always create a feature branch before starting major changes
- Never commit directly to `main`
- Branch naming: `feature/description` or `fix/description`
