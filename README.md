# Durga Prasad Singamsetti — Portfolio

A responsive, static portfolio website built with HTML, CSS and vanilla JavaScript. No build tools or package installation are required.

## Files

- `index.html` — page content and sections
- `styles.css` — responsive layout and visual styling
- `script.js` — mobile navigation and dynamic footer year
- `assets/favicon.svg` — site icon
- `assets/Durga-Prasad-Singamsetti-Resume.pdf` — résumé PDF supplied for this portfolio

## Run locally

Open `index.html` in a browser. For a local server, run this command from the project folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

### GitHub Pages
1. Create a GitHub repository for the portfolio.
2. Upload all files and folders while preserving the structure.
3. In the repository, open **Settings → Pages**.
4. Select **Deploy from a branch**, choose the `main` branch and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site.

### Netlify / Vercel
Import the repository and deploy it as a static site. No build command is needed; the publish directory is the repository root (`.`).

## Before publishing

- Check that the résumé PDF is the version you want public.
- Add your GitHub, LeetCode and GeeksforGeeks profile URLs if you want them displayed. They were listed in the résumé, but their exact URLs were not included, so this version does not invent links.
- The phone number was masked in the supplied résumé and is intentionally not displayed.
- Review all details and links on the live site before sharing it with recruiters.
