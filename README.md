# manthangoyal99.github.io

Personal academic website of Manthan Goyal. Plain HTML + CSS, no build step.

## Publish on GitHub Pages

1. On GitHub, create a **public** repository named exactly `manthangoyal99.github.io`.
2. Upload everything in this folder to the repository root (drag and drop works, or):
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/manthangoyal99/manthangoyal99.github.io.git
   git push -u origin main
   ```
3. In the repository, go to **Settings → Pages**, and under *Build and deployment* choose
   **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. After a minute or two the site is live at https://manthangoyal99.github.io

## Things to fill in

| What | Where |
|---|---|
| Google Scholar | `index.html`, uncomment the Scholar line |
| RA-L paper figure | Save as `assets/img/papers/ral.jpg` |
| RA-L author list | `index.html`, search for `TODO: confirm the author list` |
| SEAL preprint link | `index.html`, search for `Preprint coming soon` |
| Updated CV | Replace `assets/files/Manthan_Goyal_CV.pdf` (keep the same file name) |

## Updating a paper's status

Each paper has a badge. Change its class and text:

- `<span class="badge published">Published</span>`
- `<span class="badge review">Under review</span>`
- `<span class="badge prep">In preparation</span>`

Preview locally with `python3 -m http.server` and open http://localhost:8000.
