# AumUpadhyay.github.io

Simple static site content for the `aumupadhyay.github.io` GitHub Pages repository.

## Overview

This repository currently hosts a single page (`index.md`) with privacy policy content rendered on GitHub Pages.

Use this repo when you need to:

- Review or update published privacy-policy text.
- Propose wording/content changes through pull requests.
- Validate content locally before opening a review.

## Prerequisites

No framework-specific dependencies are required.

You only need:

- **Git** (for cloning and contributing)
- **Python 3** (optional, for local preview with a simple HTTP server)
- A modern web browser

## Setup

Clone the repository and move into it:

```bash
git clone https://github.com/<owner>/AumUpadhyay.github.io.git
cd AumUpadhyay.github.io
```

If you plan to contribute changes, create a feature branch:

```bash
git checkout -b docs/update-readme
```

## Running / Development

This is a static-content repository, so local development is straightforward.

### Option 1: Quick local preview (recommended)

Run a local HTTP server from the repository root:

```bash
python3 -m http.server 4000
```

Open:

```text
http://localhost:4000/
```

### Option 2: Direct file preview

You can also open `index.md` directly in an editor with Markdown preview support.

## Usage

Typical reviewer/new-contributor flow:

1. Open `index.md`.
2. Make content edits (text, headings, formatting).
3. Preview locally to verify rendering and readability.
4. Commit changes with a clear message.
5. Open a pull request for review.

Example commit flow:

```bash
git add index.md
git commit -m "Update privacy policy wording for clarity"
git push -u origin <your-branch>
```

## Contributing

### Branching

- Keep `master` (or default branch) stable.
- Create topic branches for each change (for example, `docs/privacy-copy-update`).

### Pull Requests

When opening a PR, include:

- A short summary of what changed.
- Why the change is needed.
- Any reviewer notes (for example, legal wording that needs special attention).

### Style expectations

- Keep language concise and easy to read.
- Preserve legal intent when editing policy text.
- Prefer small, focused PRs over large mixed changes.

### Checks before requesting review

Since this repository has no automated lint/test workflow by default, verify manually:

- Page loads locally without broken formatting.
- Headings and paragraphs render clearly.
- Final text is free of obvious grammar/typo issues.

## Notes for code review sessions

For quick review preparation:

- Start with `index.md` (current published content source).
- Review wording changes line-by-line in the PR diff.
- Confirm that edits are intentional and do not alter meaning unexpectedly.
