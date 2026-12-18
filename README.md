# Hassan Zamir, PhD: academic website

Built on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template (MIT license), a Jekyll theme made for faculty sites. GitHub Pages builds it for you; you edit plain Markdown files in the browser.

## Publish
Your GitHub account **mhzamir** already has a repository named `mhzamir.github.io` (two placeholder files from February 2022). This site replaces its contents.

Easiest: connect GitHub to Claude and say yes, and Claude pushes it for you.

Yourself, with GitHub Desktop:
1. Clone `mhzamir/mhzamir.github.io`.
2. Delete `index.md` and `_config.yml` in the clone, copy in everything from this folder, then commit and push to `main`.
3. In the repository, open **Settings > Pages** and check that it deploys from branch `main`, folder `/ (root)`.
4. In a few minutes the site is live at https://mhzamir.github.io/

The browser's "Upload files" takes 100 files at a time and this folder has about 295, so GitHub Desktop is simpler.

## Edit
* Sidebar, name, links: `_config.yml` (the `author:` block)
* Top menu: `_data/navigation.yml`
* Home page: `_pages/about.md`
* Research, Teaching, CV pages: `_pages/research.md`, `_pages/teaching.md`, `_pages/cv.md`
* Publications: one file per item in `_publications/`. Copy one, change the fields, commit.
* Photo: replace `images/profile.png` with your headshot (square, same file name).
* PDFs: upload to `files/`; they appear at https://mhzamir.github.io/files/name.pdf
