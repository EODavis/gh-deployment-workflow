# GitHub Pages Deployment Workflow

This project demonstrates a simple CI/CD workflow using GitHub Actions to deploy a static website to GitHub Pages.

## Project URL

https://roadmap.sh/projects/github-actions-deployment-workflow

## Overview

The repository contains a simple static website with an `index.html` file. A GitHub Actions workflow is configured to automatically deploy the site to GitHub Pages whenever changes are pushed to the `main` branch **and** the `index.html` file has been modified.

## Repository Structure

```bash
.
├── .github/
│   └── workflows/
│       └── deploy.yml
├── index.html
└── README.md
```

## Files

* `index.html` — the static webpage
* `.github/workflows/deploy.yml` — the GitHub Actions workflow that deploys the site to GitHub Pages
* `README.md` — project documentation

## How It Works

The workflow is triggered when:

* a push is made to the `main` branch
* and the push includes changes to `index.html`

When triggered, GitHub Actions:

1. checks out the repository
2. configures GitHub Pages
3. uploads the site files as a Pages artifact
4. deploys the site to GitHub Pages

## Deployment URL

Once GitHub Pages is enabled and the workflow runs successfully, the website will be available at:

```text
https://<your-username>.github.io/gh-deployment-workflow/
```

Replace `<your-username>` with your GitHub username.

## How to Run / Use

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/gh-deployment-workflow.git
   cd gh-deployment-workflow
   ```

2. Edit the `index.html` file if needed.

3. Commit and push your changes to the `main` branch:

   ```bash
   git add .
   git commit -m "Update index page"
   git push origin main
   ```

4. GitHub Actions will automatically deploy the updated site to GitHub Pages if `index.html` changed.

## Notes

* The workflow only runs when `index.html` changes.
* Changes to files like `README.md` alone will not trigger deployment.
* The repository must be public or GitHub Pages must be available under your plan/settings.

