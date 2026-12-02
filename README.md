# EduIDE Docs

The documentation of EduIDE for students, instructors, admins and developers, published at https://eduide.github.io/Docs and built with [Docusaurus](https://docusaurus.io/).
The binding terms are in the [glossary](src/pages/glossary.md).

## Project dashboard

The [EduIDE dashboard](https://eduide.github.io/dashboard/) shows the open pull requests, open issues and release state of every public EduIDE repository on one page.
It refreshes every 15 minutes ([source](https://github.com/EduIDE/dashboard)).

## Local development

```bash
npm ci
npm start        # dev server with live reload
npm run build    # static site in build/, fails on broken links
```

## Test

```bash
npm test
bash scripts/check-docs.sh
```

`npm test` checks the link builder behind the "Open a Repository from a Link" page (Node 22.18 or newer, which runs TypeScript directly).
`scripts/check-docs.sh` checks that every page is in a sidebar and every relative link resolves.

## Home page videos

The videos on the home page of this site are recorded twice, once for light and once for dark mode, against the production installation.
`static/videos/<name>-<mode>.webm` and the posters `static/img/marketing/<name>-<mode>.jpg` come from these scripts:

```bash
node scripts/record-showcase/record.mjs       # log in by hand in the window it opens, then wait
node scripts/record-showcase/encode.mjs       # needs ffmpeg
```

They use the installed Google Chrome, start sessions under your account and delete them again, and never type a password. They refuse to run while the account already has sessions, because the cleanup deletes every session of the account.
`LANDING=https://<installation>/` records against another installation.

## Deployment

Every push to `main` builds the site and publishes it to GitHub Pages (`.github/workflows/deploy.yml`).
