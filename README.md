# Sahani Group — Static GitHub Pages Website

This is a static HTML/CSS/JavaScript conversion prepared from the supplied WordPress ZIP and SQL database. It does not require PHP, WordPress, MySQL or a hosting control panel.

## Publish on GitHub Pages
1. Create a GitHub repository (for a user site, name it `username.github.io`).
2. Extract this ZIP and upload **all files and folders inside** to the repository root. `index.html` must be at the root.
3. Open **Settings → Pages**. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site.

## Notes
- This site is static; WordPress admin, database-backed editing, comments, plugin galleries and server-side form processing are not included.
- The contact form opens the visitor's email application with the enquiry pre-filled.
- Existing media from the WordPress uploads directory is included under `assets/uploads/`.
- Some third-party embeds or dynamic WordPress plugin features may not work on GitHub Pages.
