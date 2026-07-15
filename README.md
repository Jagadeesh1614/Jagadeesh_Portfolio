# Divvela Jagadeesh — Portfolio

A single-page personal portfolio built with plain HTML, CSS, and JavaScript — glassmorphic UI over a live, interactive 3D background (Three.js).

**Live preview:** _add your GitHub Pages link here once deployed_

## ✨ Features

- Frosted-glass ("glassmorphism") cards with backdrop blur
- Animated WebGL background — floating wireframe shapes built with [Three.js](https://threejs.org/)
- 3D tilt-on-hover effect for experience/project cards, following the cursor
- Fully responsive, down to mobile
- Respects `prefers-reduced-motion` (animations disable automatically for users who need that)
- No frameworks, no build step — it's a single `index.html` file

## 🧱 Tech Stack

- HTML5 / CSS3 (custom properties, backdrop-filter, CSS Grid)
- Vanilla JavaScript
- [Three.js](https://threejs.org/) (r128, via CDN) for the 3D background
- Google Fonts — Sora, Inter, JetBrains Mono

## 📁 Project Structure

```
.
├── index.html      # entire site (markup, styles, and scripts)
└── README.md
```

## 🚀 Run Locally

No installation or build step needed.

**Option 1 — just open it:**
Double-click `index.html`, or drag it into a browser window.

**Option 2 — local server (optional):**
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## 🌐 Deploy on GitHub Pages

1. Push this repo to GitHub (make sure the site file is named exactly `index.html` at the repo root).
2. In your repo, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then **Save**.
5. Wait a minute or two — GitHub will publish it at:
   ```
   https://<your-username>.github.io/<repo-name>/
   ```

## 📬 Contact

- Email: divvelajagadeesh1427@gmail.com
- LinkedIn: [linkedin.com/in/divvela-jagadeesh-b52610328](https://linkedin.com/in/divvela-jagadeesh-b52610328)
- GitHub: [github.com/Jagadeesh1614](https://github.com/Jagadeesh1614)

## 📄 License

Free to use as a personal portfolio template — attribution appreciated but not required.
