# Novel Apps

Novel Apps is a collection of browser tools for splitting novels into chapters,
converting EPUB and ZIP files, and working with Novelist backups.

[Open Novel Apps](https://novel-apps.vercel.app/)

## Pick a tool

| What you want to do | Tool |
| --- | --- |
| Extract individual or grouped chapters from an EPUB | **EPUB Chapter Splitter** |
| Convert an EPUB to a ZIP of text chapters, or turn a ZIP of text chapters into an EPUB | **ZIP ↔ EPUB** |
| Split a plain-text novel, edit chapters, and export ZIP or EPUB | **Novel Splitter** |
| Create a backup from ZIP, append new chapters, or combine backups | **Create Backup from ZIP**, **Augment Backup with ZIP**, or **Merge Backup Files** |
| Search or change text inside a backup | **Find & Replace in Backup** |
| Browse a ZIP of backups by series and extract selected files | **Backup Organizer** |

File processing runs in your browser. Keep an original copy of any manuscript
or backup before converting or editing it.

## Run locally

With Node.js and npm installed, run from the repository root:

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite. Run `npm run build` to produce the static
site in `dist/`. The dashboard is defined in [`src/pages/Dashboard.tsx`](src/pages/Dashboard.tsx).

## Deployment

The live link above uses Vercel. The repository also keeps a [GitHub Pages workflow](.github/workflows/deploy.yml), currently disabled. If you enable Pages on your own fork, choose **GitHub Actions** as the source and check Vite’s base path for your Pages URL.

## License

[`package.json`](package.json) lists ISC. This repository does not include a
standalone license file.
