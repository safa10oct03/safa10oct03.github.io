# Portfolio website

A small static site (`index.html`, `experience.html`, `style.css` and `photo.jpg`). No build step or installation needed.

## Option A: GitHub Pages
1. Create a **public** repository named `YOUR-USERNAME.github.io`.
2. Choose **Add file > Upload files**, upload `index.html`, `experience.html`, `style.css`, `photo.jpg` and `README.md`, then commit.
3. Open **Settings > Pages**. Set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. After a few minutes the site is live at `https://YOUR-USERNAME.github.io`.

## Option B: Vercel
1. Upload the files to any GitHub repository.
2. On vercel.com, sign in with GitHub and choose **Add New > Project**.
3. Import the repository, set the framework preset to **Other**, and click **Deploy**.

## Editing
- Profile links: search `YOUR_` in `index.html`, fill in the URLs and remove the surrounding `<!--` and `-->`.
- Work in progress: fill in the commented block under Research.
- Colours: change the values after `:root` at the top.
