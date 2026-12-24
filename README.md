# IDEA SPRAY website

A lightweight, responsive static portfolio for GitHub Pages. It uses plain HTML, CSS, and JavaScript, so there is no package install or build step.

## Preview locally

Browsers restrict `fetch()` from `file://`, so serve this folder with any local static file server. For example, with Python installed:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000` from this folder.

## Add or update a project

Edit `projects.json`. Each object creates a project card and a detail view at `project.html?id=project-id`.

```json
{
  "id": "unique-lowercase-id",
  "name": "Product name",
  "category": "Mobile app",
  "status": "Available",
  "tagline": "A short introduction.",
  "description": "A fuller description.",
  "image": "assets/projects/product.webp",
  "features": ["Feature one", "Feature two"],
  "playUrl": "",
  "releaseDate": "",
  "version": "",
  "updatedAt": "",
  "contactUrl": ""
}
```

Place optimized images in `assets/projects/` and use WebP or AVIF where practical. Leave unknown fields blank. The Google Play button and product metadata appear only when their values are supplied.

## Publish with GitHub Pages

1. Create a new GitHub repository and add the contents of this folder at the repository root.
2. Push the `main` branch.
3. In repository **Settings → Pages**, choose **GitHub Actions** as the build and deployment source.
4. The included workflow publishes the site after each push to `main`. GitHub provides an HTTPS `github.io` address.
5. To use a personal domain later, enter it in **Settings → Pages**, then set the DNS records requested by GitHub. HTTPS can be enabled there after DNS verification.

Before launch, replace the clearly labeled sample project in `projects.json`, add real product images and links, and update the contact section with an operating address.

