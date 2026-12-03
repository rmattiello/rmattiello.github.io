# Riccardo Mattiello — academic website

A static, single-page website for GitHub Pages. No build tools, packages, theme installation or coding environment needed.

## Publish

1. Sign into https://github.com/rmattiello and create a public repository named exactly `rmattiello.github.io` (https://github.com/new). If it already exists, open it instead.
2. Unzip the downloaded archive. Inside the `rmattiello-website` folder, replace `profile.jpg` with your own JPEG portrait, retaining the exact filename. The current file is a placeholder. Review the public CV before publishing: the telephone number is redacted, but the rest of the original CV (including referee emails) remains.
3. Open your repository, choose **Add file → Upload files** (or the upload link in the empty repository), and upload the individual files inside the folder, not the folder itself. Ensure `index.html` is at the top level. Commit the changes to `main`.
4. Choose **Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save**.
5. When GitHub finishes deployment, open https://rmattiello.github.io/. If there is a problem, check the Actions tab and Pages settings.

## Update

- `index.html`: biography, papers, teaching, conference entries, links and contact details. Edit directly in GitHub with the pencil icon, then commit changes. The comments identify the main sections. Research items without a public manuscript are grouped under Work in Progress provisionally; adjust if their status differs.
- `style.css`: colour palette at the top, layout and type styles.
- `profile.jpg`: your portrait (recommended 4:5 crop, 600 × 750 px or larger). Replace the placeholder by uploading a JPEG with this name. If you use PNG instead, update the `src` in `index.html`.
- `CV_RiccardoMattiello.pdf`: public PDF copy of the CV. Replace with your updated public CV using exactly this filename. Review it for personal information first.
- `favicon.svg`: initials icon displayed in browser tabs.

To preview locally, open `index.html` in a browser after unzipping. All site files use relative links. External institutional, conference and paper links are from the supplied materials. No abstracts or academic status claims were invented. Google Scholar and ORCID can be added later if you provide their links.

The website is public once deployed. The original CV and LaTeX source are not included in the public website package.
