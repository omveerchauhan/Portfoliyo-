# Omveer Chauhan Portfolio Website

This is a complete static portfolio website for a video editor and content creator.

## Project Files

- `index.html` - the main website page
- `styles.css` - all design and responsive styling
- `script.js` - mobile menu, header behavior, and animations
- `assets/` - website images

## How To Edit Your Contact Links

Open `index.html` and find the Contact section near the bottom.

Replace these placeholder links:

```html
https://www.instagram.com/
mailto:hello@example.com
https://wa.me/
```

Examples:

```html
https://www.instagram.com/yourusername
mailto:yourname@gmail.com
https://wa.me/919999999999
```

For WhatsApp, use your country code and phone number with no `+`, spaces, or dashes.

## How To Preview On Your Computer

The easiest way:

1. Open this folder.
2. Double-click `index.html`.
3. The website will open in your browser.

Optional local server method:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Publish For Free With GitHub Pages

1. Create a free GitHub account at https://github.com
2. Click the `+` icon in the top-right corner.
3. Click `New repository`.
4. Repository name: `portfolio`
5. Keep it `Public`.
6. Click `Create repository`.
7. Click `uploading an existing file`.
8. Upload these files and folders:
   - `index.html`
   - `styles.css`
   - `script.js`
   - `assets`
   - `README.md`
9. Click `Commit changes`.
10. Go to the repository `Settings`.
11. Click `Pages` in the left sidebar.
12. Under `Build and deployment`, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ root`
13. Click `Save`.
14. Wait 1-5 minutes.
15. Your website will be live at:

```text
https://yourusername.github.io/portfolio/
```

## Publish For Free With Vercel

1. Create a free account at https://vercel.com
2. Sign in with GitHub.
3. Click `Add New`.
4. Click `Project`.
5. Import your GitHub `portfolio` repository.
6. Vercel should detect it as a static site.
7. Keep the default settings.
8. Click `Deploy`.
9. Wait for the deployment to finish.
10. Your website will be live on a free Vercel URL like:

```text
https://portfolio-yourname.vercel.app
```

## Which Option Should You Choose?

Use GitHub Pages if you want the simplest free portfolio hosting.

Use Vercel if you want a more modern dashboard, easy redeploys, and a cleaner upgrade path later.

For beginners, GitHub Pages is enough.
