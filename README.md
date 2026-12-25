# Muck Organics

## What the owner needs to know

The live website at https://muckorganics.com/ is served through Cloudflare from a copy of this repository. Merging to `main` does not update the live site by itself; the served copy must be updated as well.
The preview and validation commands are for whoever makes website changes.

- Keep the domain registration renewed and account recovery details current.
- After changes, review the live site on a phone and computer and report broken links or missing inquiries promptly.
- Review the live site's contact controls and confirm that a test inquiry reaches the intended inbox. Automated site checks do not confirm email delivery.

Developer instructions: see [For developers](#for-developers) below.

Website: https://muckorganics.com/

## For developers

### Local preview

This is a static website with no package installation or build step.
Run `python3 -m http.server 8000` from the repository root, then open
http://localhost:8000/. Stop the preview with Ctrl+C.

### Validation

Run `python3 scripts/check_site.py` with Python 3.12 or newer. It checks the
homepage metadata, local links and files, JSON-LD syntax, CNAME, sitemap and
robots.txt. GitHub Actions runs these checks on pull requests and pushes to main.

### Publishing and maintenance

GitHub Pages deploys the root of main, but visitors to https://muckorganics.com/ are served through Cloudflare from a separate copy of this repository. Update that copy after merging.
Keep CNAME, canonical metadata, robots.txt and sitemap.xml consistent.
Use a pull request, wait for Site checks to pass, then merge. Main should block
force pushes and deletion, and require the Site checks job. No second-person
approval is required for the sole maintainer. Merged branches are deleted automatically.

Before publishing, preview mobile and desktop layouts and exercise navigation
and contact controls. Automated checks do not validate external websites or inbox delivery.
Domain renewal, DNS and HTTPS settings require separate verification.

The existing LICENSE file governs use of this repository. The fonts in `fonts/` (Rubik, Public Sans, Instrument Serif and IBM Plex Mono) are third-party and keep their own SIL Open Font License 1.1; license texts are in `fonts/licenses/`. They are self-hosted, so visitors' browsers send no requests to Google.

## Protecting unpublished work

See the [rights notice](LICENSE) for reuse and attribution terms. Keep unpublished plans, pricing, partner negotiations and other confidential details out of website files, commit history, issues and pull requests. Use access-controlled storage and agree on confidentiality terms before sharing sensitive details. A copyright notice does not make public information confidential.
