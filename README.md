# HTML Practical File

**Student Name:** Anmol Saini
**Roll Number:** 2610998515
**College:** Chitkara University

A practical file made with HTML5, CSS3 and Bootstrap. The home page (`index.html`) lists all 8 practicals. Each practical shows its requirements, a live output and the complete, copyable source code.

## Practicals

| No. | Practical | Labs | Opens |
|-----|-----------|------|-------|
| 1 | Client–Server Architecture and HTTP Requests and Responses (Theory) | 1–2 | `practical1.pdf` |
| 2 | Basic Blog Webpage Using Semantic HTML | 3–6 | `practical2.html` |
| 3 | Contact Form, Product Table, Favicon and Meta Tags | 7–10 | `practical3.html` |
| 4 | Internal, External and Inline CSS: Selectors and Specificity | 11–12 | `practical4.html` |
| 5 | CSS Text Formatting, Box Model and CSS Units | 13–16 | `practical5.html` |
| 6 | Responsive Navigation Bar Using Flexbox and Media Queries | 17–20 | `practical6.html` |
| 7 | Hover Effects, Pseudo-elements and CSS Animation | 21–26 | `practical7.html` |
| 8 | Bootstrap Grid System, Utility Classes and GitHub Pages Deployment | 27–30 | `practical8.html` |

## Folder structure

```
html-practical-file/
├── index.html            Home page (index of all practicals)
├── practical1.pdf        Practical 1 theory (PDF)
├── practical2.html ... practical8.html   Practical pages (code + output)
├── assets/
│   ├── css/style.css     Shared styling
│   ├── js/main.js        Copy buttons and syntax highlighting
│   └── images/           Logo and favicon (replace logo.svg with your college logo)
├── demos/                The actual runnable code of each practical
│   ├── p2/ ... p8/       Each folder opens on its own via index.html
├── .nojekyll
└── README.md
```

## How to open

1. Extract the ZIP file.
2. Double-click `index.html` to open it in a browser.
3. Click a practical card. Practical 1 opens the PDF; Practicals 2–8 open their own pages.

The code of every practical is also stored as a normal file in `demos/pN/`. Open `demos/pN/index.html` to run that practical independently, or copy the code from the practical page.

Internet is needed for syntax highlighting (highlight.js CDN) and for Practical 8 (Bootstrap CDN). Everything else works offline.

## Upload to GitHub and publish with GitHub Pages

1. Create a new **public** repository on GitHub.
2. Upload the **contents** of this folder so that `index.html` is at the top level of the repository (or use `git init`, `git add .`, `git commit`, `git push`).
3. Go to **Settings → Pages**.
4. Under *Build and deployment*, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
5. After a minute or two the site is live at `https://<username>.github.io/<repository-name>/` and `index.html` loads as the default page.

All links are relative, so they work the same on a computer and on GitHub Pages.

## Adding the college logo

Replace `assets/images/logo.svg` with your logo, or save your logo as `assets/images/logo.png` and change `logo.svg` to `logo.png` in the `<img>` tag of `index.html`.
