# ClanX Weekly Job Drop

Static GitHub Pages page that fetches live ClanX jobs from Recruitee in the browser and renders a Substack-ready department-wise newsletter.

## Local Use

Open `index.html` in a browser, or serve this folder with any static file server.

The page fetches:

```text
https://clanx.recruitee.com/api/offers
```

It renders the live job list and provides:

- `Copy HTML`
- `Copy Markdown`

## GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repository settings, open **Pages**.
3. Set **Source** to **Deploy from a branch**.
4. Set branch to `main`.
5. Set folder to `/root`.

GitHub Pages will serve `index.html` directly.

## Local Python Backup

`build_newsletter_department_wise.py` is unchanged and remains available for local Markdown/HTML generation.
