# 🚀 Vansh Saini — Personal Portfolio Website

<div align="center">

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20Site-7c3aed?style=for-the-badge&logo=vercel&logoColor=white)](#)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-vansh--saini-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vansh-saini-bb3019286/)
[![GitHub](https://img.shields.io/badge/GitHub-Vansh--Sainii-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Vansh-Sainii)

> A fully immersive, 3D space-themed personal portfolio built with pure HTML, CSS & JavaScript — no frameworks, no dependencies except Three.js.

</div>

---

## ✨ Features

- 🌌 **Three.js Galaxy Background** — 4-layer immersive background: deep starfield, nebula clouds, flowing particle network with live connection lines, and spiral galaxy arms
- 🖱️ **Custom Cursor** — Smooth trailing ring cursor with hover morph effects
- 🃏 **3D Tilt Project Cards** — Mouse-reactive perspective tilt with radial glow that follows cursor
- 📊 **Animated Skill Bars** — Progress bars that animate on scroll with category filter
- 🔢 **Counter Animations** — Stats count up when scrolled into view
- 📸 **2D Profile Photo** — Gradient-bordered avatar with "Open to work" live badge
- 🔗 **Fully Linked** — All projects, socials, resume & research paper linked
- 🎯 **Scroll Reveal** — Sections animate in as you scroll
- 📱 **Responsive** — Works across desktop and mobile
- ⚡ **Zero Build Step** — Single `index.html` file, open and go

---

## 🛠️ Built With

| Technology | Purpose |
|---|---|
| **HTML5** | Structure & semantic markup |
| **CSS3** | Styling, animations, transitions, 3D transforms |
| **Vanilla JavaScript** | Interactivity, scroll events, tilt logic |
| **Three.js (r128)** | 3D particle galaxy background |
| **Google Fonts** | Syne, Space Mono, Inter typefaces |
| **shields.io** | Badge generation |

---

## 📁 Project Structure

```
portfolio/
└── index.html        # Complete portfolio — all HTML, CSS & JS in one file
```

> Everything lives in a single self-contained file with base64-embedded profile photo — no external assets required.

---

## 🎨 Sections

| # | Section | Description |
|---|---------|-------------|
| 1 | **Hero** | Name, 2D profile photo, role, CTA buttons |
| 2 | **About** | Bio, stats, education card, tech badges |
| 3 | **Experience** | Infosys Springboard & NASSCOM internships |
| 4 | **Projects** | 4 projects with 3D tilt cards, tags & live links |
| 5 | **Skills** | Filterable skill groups with animated progress bars |
| 6 | **Research** | IEEE conference paper with read link |
| 7 | **Contact** | Email, phone, LinkedIn, GitHub links |

---

## 🚀 Projects Featured

### 🏦 Tata Capital — AI Loan Underwriting
Multi-agent AI powered loan sanctioning platform with conversational AI & automated underwriting.
- **Stack:** Next.js · Groq · Google Gemini · Clerk · Tailwind CSS
- **GitHub:** [hackathon](https://github.com/Vansh-Sainii/hackathon) | **Live:** [csc-hackathon-prototype-mxfx.vercel.app](https://csc-hackathon-prototype-mxfx.vercel.app/)

### 🔬 Dermal Scan AI
CNN-based skin condition analysis system for early dermatological detection. IEEE published.
- **Stack:** Python · TensorFlow/Keras · OpenCV · Scikit-learn
- **GitHub:** [Demal-Scan-AI](https://github.com/Vansh-Sainii/Demal-Scan-AI) | **Live:** [demal-scan-ai.streamlit.app](https://demal-scan-ai.streamlit.app/)

### 💪 Fitnezz — Social Fitness App
Social fitness tracking with real-time posts, progress tracking & 30% engagement boost.
- **Stack:** Flutter · Firebase · Node.js · MongoDB · React.js · TypeScript
- **GitHub:** [move-glow-connect](https://github.com/Vansh-Sainii/move-glow-connect) | **Live:** [move-glow-connect.lovable.app](https://move-glow-connect.lovable.app/)

### ✨ Neon Aura AR
Browser-based AR with live hand tracking, neon skeleton, pinch shockwave & spatial audio.
- **Stack:** HTML5 Canvas · MediaPipe Hands · Web Audio API · JavaScript
- **GitHub:** [neon-aura-ar](https://github.com/Vansh-Sainii/neon-aura-ar) | **Live:** [vansh-sainii.github.io/neon-aura-ar](https://vansh-sainii.github.io/neon-aura-ar/)

---

## 📄 Research

**International Conference on Smart Technologies for Energy, Sustainability & Industry 2026**

Published a deep learning framework for facial dermatological analysis integrating morphological & colorimetric classification with demographic fairness evaluation.

[![Read Paper](https://img.shields.io/badge/IEEE-Read%20Full%20Paper-00629B?style=for-the-badge&logo=ieee&logoColor=white)](https://drive.google.com/file/d/1OzIc4AxwaxqHS9W7GpnqP3B4JvB-hCMS/view?usp=sharing)

---

## 🏃 Getting Started

### Option 1 — Just open it
```bash
# Clone the repo
git clone https://github.com/Vansh-Sainii/portfolio.git

# Open in browser — no server needed
open index.html
```

### Option 2 — Deploy to Netlify (30 seconds)
1. Go to [netlify.com/drop](https://netlify.com/drop)
2. Drag and drop `index.html`
3. Get a live URL instantly ✅

### Option 3 — Deploy to GitHub Pages
1. Push `index.html` to a repo named `Vansh-Sainii.github.io`
2. Enable Pages in repo Settings → Pages
3. Live at `vansh-sainii.github.io` ✅

### Option 4 — Deploy to Vercel
```bash
npm i -g vercel
vercel --prod
```

---

## ✏️ Customization

| What to change | Where |
|---|---|
| Name / bio / links | Search for `Vansh Saini` in `index.html` |
| Profile photo | Replace `data:image/jpeg;base64,...` src in hero section |
| Project cards | Find `proj-card` divs in the Projects section |
| Skill bars | Find `data-w="XX"` attributes — change the number (0–100) |
| Colors | Edit CSS variables at top: `--acc`, `--acc2`, `--acc3`, `--acc4` |
| Particle density | Change `const NET=90` and `const STARS=4500` in the Three.js block |

---

## 📬 Contact

| Platform | Link |
|---|---|
| 📧 Email | [sainivansh1405@gmail.com](mailto:sainivansh1405@gmail.com) |
| 💼 LinkedIn | [vansh-saini-bb3019286](https://www.linkedin.com/in/vansh-saini-bb3019286/) |
| 🐙 GitHub | [Vansh-Sainii](https://github.com/Vansh-Sainii) |
| 📄 Resume | [View Resume](https://drive.google.com/file/d/1Ua2zZaPswW18XW3Y1_iDFVCEHfPhOP7m/view?usp=sharing) |

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">

**Made with ✦ by Vansh Saini · Jaipur, India**

*"Transforming 'Hello, World!' into something next-level 🚀"*

</div>
