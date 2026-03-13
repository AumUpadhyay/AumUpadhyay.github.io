# AumUpadhyay.github.io

Personal GitHub Pages site for **AumUpadhyay**, currently serving a privacy-policy page for the ApiQL application.

## Project Overview

This repository powers the user-site domain:

- **Live URL:** https://aumupadhyay.github.io/
- **Repository:** https://github.com/AumUpadhyay/AumUpadhyay.github.io

At the moment, the site is intentionally minimal and content-focused:

- The main page is defined in `index.md`
- `index.md` contains HTML markup (not just Markdown), which GitHub Pages renders at the site root

## Tech Stack

- **Hosting/Publishing:** GitHub Pages (user-site repository format: `<username>.github.io`)
- **Content format:** Markdown file with inline HTML (`index.md`)
- **Tooling:** No Node/Ruby/Python build pipeline is configured in this repo

## Repository Structure

```text
.
├── index.md    # Main published page (privacy policy content)
└── README.md   # Project documentation
```

## Local Setup & Installation

No dependency installation is required for this repository in its current form.

Clone the repository:

```bash
git clone https://github.com/AumUpadhyay/AumUpadhyay.github.io.git
cd AumUpadhyay.github.io
```

## Running the Project Locally

Because the repo does not include a dedicated dev server or package scripts, use one of these approaches:

### Option 1: Quick static preview

```bash
python3 -m http.server 4000
```

Then open `http://localhost:4000/index.md`.

> Note: This is useful for quick content checks. It is not a full GitHub Pages rendering environment.

### Option 2: Validate via GitHub Pages

For final validation of rendered output, push changes to the publishing branch and review the live site at:

`https://aumupadhyay.github.io/`

## Build / Deployment

This repository follows GitHub Pages user-site conventions:

- Repo name matches `<username>.github.io`
- Default branch is currently `master`
- Content in the repository root is published by GitHub Pages

In practice:

1. Commit and push changes to `master` (or open a PR targeting `master`)
2. GitHub Pages rebuilds and serves updated content automatically
3. Verify updates on the live URL

## Usage / Key Pages

Current published page:

- `/` → Privacy Policy page for ApiQL (sourced from `index.md`)

The privacy policy includes sections on:

- Data collection and usage
- User-provided and automatically collected information
- Data retention
- Children’s privacy
- Security and policy updates

## Configuration

There are currently **no** environment variables or application config files (`.env`, `config/`, build config, etc.) required to run this project.

Important implementation detail:

- `index.md` uses HTML tags directly (for example, `<h1>`, `<p>`, `<h4>`) inside a Markdown file.

## Testing

There are no automated tests configured in this repository at this time.

Recommended manual checks before merging:

1. Ensure Markdown/HTML structure in `index.md` is valid and readable
2. Confirm content accuracy (emails, URLs, policy wording)
3. Verify final rendered page on GitHub Pages

## Contribution Guidelines

Contributions are welcome. To keep review simple and safe:

1. Create a feature branch from `master`
2. Keep changes focused and small (content + documentation in separate commits when possible)
3. Use clear commit messages
4. Open a PR with:
   - What changed
   - Why it changed
   - How you validated it
5. After merge, confirm the live site renders correctly

For content edits:

- Preserve heading hierarchy and readability
- Re-check links and email addresses
- Avoid introducing tooling unless needed and agreed by maintainers

## License

No license file is currently present in this repository.

Until a license is added, treat the contents as **all rights reserved** by default.
