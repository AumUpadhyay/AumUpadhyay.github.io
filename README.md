# AumUpadhyay.github.io

Static GitHub Pages repository for publishing the public privacy policy page used by the ApiQL application.

The live site is served at **https://aumupadhyay.github.io/** and is currently implemented as a single page (`index.md`) containing HTML markup for the policy content.

## Project Overview

This repository hosts the web-facing privacy policy document for ApiQL.  
It is intentionally lightweight: there is no app runtime, backend, or build pipeline in this repo. Changes are content updates to the policy page.

## Key Features / Components

- **`index.md`**  
  Primary (and currently only) site page. It contains the full privacy policy content in HTML tags.
- **GitHub Pages hosting model**  
  Repository name follows the user-site convention (`<username>.github.io`), so the content is published as a GitHub Pages site.

## Setup / Prerequisites

No language runtime or package manager is required for editing content.

Recommended tools:

- `git` (for version control)
- A text editor/IDE
- Optional: `python3` for a quick local static preview

## How to Run / Build Locally

There is no dependency installation or build step.

### 1) Clone the repository

```bash
git clone https://github.com/AumUpadhyay/AumUpadhyay.github.io.git
cd AumUpadhyay.github.io
```

### 2) (Optional) Preview in a browser locally

Because the source file is named `index.md` but contains HTML, a quick preview is:

```bash
cp index.md index.html
python3 -m http.server 4000
```

Then open `http://localhost:4000/index.html`.

After previewing, you can remove the temporary file:

```bash
rm index.html
```

## Deployment / Hosting Details

- Hosted on **GitHub Pages** at `https://aumupadhyay.github.io/`.
- This repo is the Pages source repository for that URL.
- Typical deployment flow: merge approved changes into the default branch, then GitHub Pages republishes the updated page.

## Usage Instructions

- Edit `index.md` to update policy text, contact details, and legal wording.
- Keep the document structure readable (`<h1>`, `<h4>`, `<p>`, etc.) so updates are easy to review in PRs.
- Validate that links, email addresses, and product naming are correct before opening a PR.

## Project Structure

Current top-level structure:

```text
.
├── index.md    # Privacy policy page content (HTML inside markdown file)
└── README.md   # Repository documentation
```

## Contributing / Development Workflow

Recommended workflow for this repository:

1. Create a feature branch from `master`.
2. Edit `index.md` (and `README.md` when docs need updates).
3. Review the content locally (optional preview above).
4. Commit with a clear message (for example: `Update privacy policy wording`).
5. Push your branch and open a pull request for review.
6. Merge to `master` to publish the update to GitHub Pages.

Since this repository is content-focused and has no automated test suite, careful manual review of wording and formatting is the primary quality check.
