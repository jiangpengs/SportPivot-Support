# SportPivot Support Website

Ready-to-publish static website for GitHub Pages. It has no build step and no external dependencies.

## Pages

- `index.html` — Technical Support, FAQs, email and phone contact
- `privacy.html` — SportPivot Privacy Policy
- `support.html` — Short redirect to the support home page
- `404.html` — GitHub Pages not-found page
- `styles.css` — Responsive site styling
- `assets/sportpivot-logo.jpg` — SportPivot logo

## Publish with GitHub Pages

1. Create a new GitHub repository for the website.
2. Upload all files in this folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. After GitHub publishes the site, use the generated HTTPS address.

Typical URLs after publishing:

- Support: `https://<username>.github.io/<repository>/`
- Privacy Policy: `https://<username>.github.io/<repository>/privacy.html`

## Contact details used

- Email: `techx90@outlook.com`
- Phone: `3802529886`

## Local preview

Open `index.html` directly in a browser, or run:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
