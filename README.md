# Hà Tấn Phát — Portfolio

Personal portfolio website hosted on GitHub Pages.

## 🚀 Deploy to GitHub Pages

1. Create a new **public** repository named exactly: `Fatt1.github.io`
2. Push this folder's contents to the `main` branch:

```bash
git init
git add .
git commit -m "Init portfolio"
git remote add origin https://github.com/Fatt1/Fatt1.github.io.git
git push -u origin main
```

3. Go to **Settings → Pages** in the repo, set source to `main` branch, root `/`.
4. Your site will be live at: **https://Fatt1.github.io**

## 🖼️ Add your photo

Replace the `<div class="avatar">HP</div>` in `index.html` with:

```html
<img class="avatar" src="avatar.jpg" alt="Hà Tấn Phát" />
```

Then put your photo file (named `avatar.jpg`) in the same folder.

## 📄 Add your CV

Put your resume PDF named `cv.pdf` in the same folder.
