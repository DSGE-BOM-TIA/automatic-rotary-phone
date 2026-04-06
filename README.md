# DSGE GitHub Landing Page Package

This is a static HTML landing page package prepared for GitHub Pages hosting.

## Files
- `index.html`
- `assets/styles.css`
- `assets/script.js`
- `.nojekyll`

## Fastest deployment path
1. Create a new GitHub repository.
2. Upload every file in this folder to the repository root.
3. Commit to the `main` branch.
4. In GitHub, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select **main** and **/(root)**.
7. Save and wait for the site URL.

## Before publishing
Update these values in `assets/script.js`:
- `businessEmail`
- `businessPhone`
- `defaultSubject`

You may also want to update these text areas in `index.html`:
- organization description
- contact wording
- partner categories
- deployment notes

## Important note
This version uses `mailto:` for form handling so it works on GitHub Pages without a backend.
If you want form submissions stored in a CRM, use a service like Formspree, Basin, or a custom backend later.
