# The Youn Lab

This folder contains the complete static website, ready to publish with GitHub Pages. No packages, build tools, or accounts other than GitHub are required.

## Publish

1. Create a public GitHub repository named `youn-lab` (or choose your own name).
2. Upload the **contents** of this extracted archive to the root of the repository, retaining the folder structure; `index.html` should be at the repository root.
3. Commit the files to the `main` branch.
4. Open the repository's **Settings → Pages**. In **Build and deployment**, select **Deploy from a branch**, then choose **main** and **/(root)**. Save.
5. After deployment, the address will be `https://YOUR-USERNAME.github.io/youn-lab/` if the repository is named `youn-lab`. For a root site at `https://YOUR-USERNAME.github.io/`, name the repository `YOUR-USERNAME.github.io` instead.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

GitHub Pages is normally public. The site includes your professional email, biography and member photos, so review before enabling publication.

## Edit

- `index.html`: Home
- `members/index.html`: Members, biography, Feline Faculty, research assistants
- `publications/index.html`: Publication list
- `contact/index.html`: Contact information
- `style.css`: Shared typography, colors and layout
- `script.js`: Mobile navigation
- `images/` and `cherry-youn.webp`: Member photos

Edit the HTML files directly, then commit changes to GitHub. You can also open `index.html` locally in a browser to preview the site. The `people/` folder is a compatibility redirect. All internal links are relative, so either a repository site or a root site works.
