# 31-Day AI Engineer Challenge

A static study tracker for practical AI/ML engineering, with 31 lessons, a daily checklist, notes, code practice, interview answers, confidence ratings, review dates and a knowledge base.

## Run locally

Open a terminal in this folder and run:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser. No dependencies or API key needed.

## Project files

- `index.html` — page structure
- `style.css` — responsive layout and appearance
- `lessons.js` — 31-day curriculum and practice tasks
- `app.js` — dashboard, navigation, checklists, notes, revision and browser storage
- `.nojekyll` — bypass Jekyll on GitHub Pages

## Host on GitHub Pages

Create a repository, upload the extracted files at its root, then open Settings > Pages. Set Source to Deploy from a branch, choose the main branch and /(root), and save.

GitHub Pages normally makes the deployed site accessible publicly. The source contains the curriculum, but not your private saved study records.

## Progress and backups

Notes and progress are stored in browser localStorage, specific to each website origin. To transfer existing progress from another copy of the tracker, use Export backup there and Import backup on this copy. Do not commit private backup files to a public repository.

Export a backup periodically.

## Edit

Change `lessons.js` to revise your curriculum, `style.css` to change the design, or `app.js` to add functionality. Commit and push your changes to update the GitHub Pages version.
