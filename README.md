# Personal Website

The one-page personal site for Ben Kronfeld, styled as a Claude conversation. The sidebar links to LinkedIn, Instagram, GitHub, and the resume; the chat answers "Who is Ben Kronfeld?" with a short bio; the reply box opens an email to Ben.

Plain HTML and CSS with one small inline script for theme switching, the mobile navigation drawer, sharing, and the reply box. No framework, no build step, no dependencies.

The interface is inspired by Claude. Claude's own typefaces are proprietary, so the font stack names them first (if installed locally) and falls back to close system fonts. Nothing is downloaded at runtime.

## Files

```
index.html
style.css
favicon.ico                            (32px browser icon)
assets/benkronfeldresumeoctober.pdf    (resume, opens in a new tab)
assets/favicon-192.png                 (high-resolution browser icon)
assets/apple-touch-icon.png            (iOS home-screen icon)
personal_website_project_spec.md       (V1 product spec — historical)
```

## Local preview

There is nothing to install or build. Serve the directory and open the URL:

```powershell
python -m http.server 8765
# http://localhost:8765
```

## Deploy

Hosted on Vercel, deployed from this GitHub repository. Import the repo in the Vercel dashboard with:

- Framework Preset: **Other**
- Build Command: empty
- Output Directory: root
- Install Command: empty

Every push to `main` then deploys automatically.

## Pending

- Add `og:url` (and optionally `og:image`) to `index.html` once Vercel assigns the live URL, then re-scrape the link with LinkedIn Post Inspector.
