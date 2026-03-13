# AumUpadhyay.github.io

Static GitHub Pages repository for publishing the ApiQL privacy policy page.

## Overview

This repository hosts a single-page privacy policy at the GitHub Pages site:

- https://aumupadhyay.github.io/

It is intended for users of the ApiQL application who need a publicly accessible policy document.  
The project is intentionally minimal and currently consists of a single content file.

## Features

- Public privacy policy page for ApiQL
- Simple, static content with no runtime dependencies
- Lightweight repository structure that is easy to review and maintain

## Tech Stack

Based on the current repository contents:

- **Content format:** Markdown file (`index.md`) with embedded HTML tags
- **Version control:** Git + GitHub
- **Hosting/deployment:** GitHub Pages (user site repository: `AumUpadhyay.github.io`)
- **Build tooling:** None configured in this repository
- **Package manager:** None configured in this repository

## Getting Started / Prerequisites

You only need:

- Git
- A text editor
- A web browser

Optional (for quick local static serving):

- Python 3 (for `python3 -m http.server`)

## Setup / Installation

```bash
git clone https://github.com/AumUpadhyay/AumUpadhyay.github.io.git
cd AumUpadhyay.github.io
```

There are no dependency installation steps because no package manager or build system is defined.

## Running the Project

No dedicated local development server is configured in this repository.

You can still inspect the file locally:

1. Open `index.md` in your editor's Markdown preview.
2. Or serve the repository as static files:

```bash
python3 -m http.server 4000
```

Then open:

- http://localhost:4000/index.md

> Note: GitHub Pages renders Markdown server-side. A basic local static server does not reproduce all GitHub Pages behavior exactly.

## Build and Deployment

There is no explicit build step configured in this repository.

Deployment is handled by GitHub Pages for the `AumUpadhyay.github.io` user site repository.  
Publishing typically happens by pushing committed changes to the default branch used by Pages.

## Project Structure

```text
.
├── index.md    # Privacy policy page content
└── README.md   # Project documentation
```

## Testing

No automated test suite is currently defined in this repository.

Recommended manual checks before opening a PR:

- Verify Markdown/HTML formatting in `index.md`
- Confirm links and policy text render correctly on the published Pages site

## Contribution Guidelines

If you want to contribute:

1. Fork the repository.
2. Create a branch with a descriptive name (for example: `docs/update-privacy-copy`).
3. Make focused changes and keep commits clear.
4. Open a pull request with:
   - What changed
   - Why it changed
   - Any manual verification steps performed

For content changes, prefer small PRs and include context for legal/policy wording updates.

## License

No explicit license file is currently present in this repository.

## Contact / Maintainer

Maintained by **Aum Upadhyay**.

- GitHub: https://github.com/AumUpadhyay
