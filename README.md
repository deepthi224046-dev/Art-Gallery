# Art Gallery Static Site

This is a small static website built with HTML, CSS and Bootstrap. It contains the following pages (total 9 pages):

- `index.html` — Gallery Home Page
- `login.html` — Login Page
- `signup.html` — Sign Up Page
- `art-list.html` — Art Display Page (list of art pieces)
- `art1.html` … `art5.html` — Five individual art pages

How to use

1. Open `index.html` in your browser to view the site locally.

2. To host on GitHub Pages:

   - Create a new GitHub repo and push this folder (all files).
   - In repository Settings -> Pages, choose branch `main` (or `master`) and root `/` to publish.
   - After a minute the site will be available at `https://<your-username>.github.io/<repo-name>/`.

Suggested Git commands (PowerShell):

```
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

What to submit

- GitHub Hosted Link (GitHub Pages URL)
- GitHub Repo Link
- Online text: the README above and any supporting description

Notes

- Bootstrap is loaded via CDN so no additional install is required.
- There are small CSS transitions and hover animations in `css/styles.css`.
