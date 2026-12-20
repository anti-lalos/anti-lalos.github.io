# antilalos — setup

A minimal GitHub Pages journal. No themes, tracking, sample articles or stock photographs.

## Install

1. Extract the archive and upload its contents into the root of `anti-lalos/anti-lalos.github.io` (not into an extra folder). Keep the `_layouts` and `assets` folders intact. You can replace the existing README.md.
2. In Settings → Pages, publish from main / (root).
3. Wait for the GitHub Pages deployment to complete. Visit https://anti-lalos.github.io/.

## Write in your own words

### About

Edit `about.md`. Keep the initial YAML front matter and `# About` heading. Add your own text below them.

### Current thoughts

Create a file such as `_posts/2026-12-20-first-entry.md`. GitHub automatically creates a directory when you type a path when creating a file. Use the actual date and a short filename of your choice. Start with:

```markdown
---
title: ""
---
```

Type your title between the quotation marks, and your own entry below the second `---`. Commit only when ready to publish. The journal lists posts newest first; each has its own permanent link.

If you prefer an untitled entry, set `title: ""`. The date links to the individual entry.

### Photographs

Upload your own image to the `images/` folder, or create that folder by adding the first file. Include it in a Markdown entry using:

```markdown
![Your own description](/images/your-photo.jpg)
```

Use a short description of the photograph for accessibility. Keep originals and private drafts outside this public repository; strip location metadata from images if you do not want to share it. Files and commit history are public.

Only `_posts/`, `images/` and `about.md` are normally needed for writing. The remaining files define the layout and appearance.
