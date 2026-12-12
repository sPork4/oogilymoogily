# Revered Objects

A plain static site for Cloudflare Pages. There is no build step, framework, or dependency to install.

## Connect Git to Cloudflare

1. Push this repository to GitHub or GitLab.
2. In the Cloudflare dashboard, open **Workers & Pages** and create a **Pages** application using **Connect to Git**.
3. Choose this repository and its production branch (usually `main`).
4. Set the framework preset to **None**, leave the build command empty, and set the build output directory to `.`.
5. Save and deploy. Cloudflare will provide the site URL when the first deployment finishes.

Cloudflare builds the selected branch on each push. Pull requests and other branches can be deployed as previews. The site files, including `index.html`, must stay in the repository root.