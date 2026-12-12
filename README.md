# Revered Objects

A responsive, single-page website built with plain HTML and CSS. No build step or dependencies are required.

## Preview locally

Open `index.html` in a browser.

## Publish with GitHub Pages

1. Create a GitHub repository and add these files to its root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
4. GitHub Pages will show the published URL in the same settings panel.

## Connect your domain

In **Settings → Pages**, enter your domain under **Custom domain** and save. At your domain registrar, point the root/apex domain to GitHub Pages with these A records:

```text
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

To use `www` as well, add a CNAME record for `www` pointing to `<your-github-username>.github.io`. Replace the placeholder with your actual GitHub username. DNS changes can take up to 24 hours to propagate. Once GitHub Pages detects the domain, enable **Enforce HTTPS** in the Pages settings.

## Before launch

- Replace `hello@reveredobjects.com` in `index.html` with the email address you want visitors to use.
- Update the page title, description, and collection copy to match your business.
- The photographs are hosted by Unsplash; replace their image URLs if you want to use your own photography.
- Add your actual domain in **Settings → Pages** after publishing. A `CNAME` file is not included because the domain name was not provided.