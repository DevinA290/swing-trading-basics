# Progress

## Published on 2026-12-13

- Repo: https://github.com/DevinA290/swing-trading-basics (public).
  It was created private first, but GitHub Pages refused it ("Your current plan does not support
  GitHub Pages for this repository"), so it was made public.
- GitHub Pages serves the `main` branch root at https://devina290.github.io/swing-trading-basics/
- Checked live on 2026-12-13: the page loads, all 19 pictures load, and the noindex tag is present.
- Note: search engines only read `robots.txt` at the top of a domain (devina290.github.io/robots.txt),
  not inside a project folder, so the `noindex` meta tag in `index.html` is what keeps this page out
  of search results. Keep it.

**To update the live site** after editing files in `~/projects/swing-trading-basics`:

```bash
cd ~/projects/swing-trading-basics && git add -A && git commit -m "Update site" && git push
```

It redeploys on its own in a minute or two. This repo's own git settings send pushes through the
`gh` login (DevinA290), because the Mac's saved GitHub password belongs to another account and gets a
403. If a push is ever refused, check `gh auth status`. If a changed picture still shows the old version, rename
the file (or add `?v=2` to its `src` in `index.html`) so browsers fetch the new one.

**To unpublish** (takes the site offline; the repo and files stay as they are):

```bash
gh api -X DELETE repos/DevinA290/swing-trading-basics/pages
```

**To bring it back:**

```bash
gh api -X POST repos/DevinA290/swing-trading-basics/pages -f 'source[branch]=main' -f 'source[path]=/'
```
