<<<<<<< HEAD
# portfolio
personal portfolio
=======
# Mabhish Khadka — Portfolio Website

A clean, modern developer portfolio built with pure HTML, CSS, and vanilla JavaScript.

## 🚀 Features

- ✅ Fully responsive (mobile, tablet, desktop)
- ✅ Custom cursor with hover effects
- ✅ Smooth scroll animations (IntersectionObserver)
- ✅ 3D tilt effect on project cards
- ✅ Animated hero section
- ✅ Mobile hamburger menu
- ✅ Working contact form (frontend)
- ✅ GitHub links open directly
- ✅ Active nav highlighting on scroll
- ✅ Dark minimal design with warm accents

## 📁 Project Structure

```
mabhish-portfolio/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # All styles + responsive
├── js/
│   └── main.js         # Interactions & animations
└── README.md           # This file
```

## 🛠️ Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Custom properties, Grid, Flexbox, Animations
- **Vanilla JavaScript** — No frameworks, no dependencies
- **Google Fonts** — Syne + DM Sans

## 🌐 How to Deploy on GitHub Pages

1. Create a new repository: `mabhishkhadka123.github.io`
   *(or any repo name, e.g., `portfolio`)*

2. Upload all files to the repository

3. Go to **Settings → Pages**

4. Set source to `main` branch → `/root`

5. Your portfolio will be live at:
   `https://mabhishkhadka123.github.io`

## 📝 How to Customize

- **Update your info**: Edit `index.html` directly — all content is in plain HTML
- **Change colors**: Edit CSS variables at the top of `css/style.css` (`:root {}`)
- **Add projects**: Copy a `.project-card` block in `index.html` and update content
- **Update GitHub link**: Search for `mhabishkhadka123` in `index.html` and replace

## 📬 Contact Form

The form is currently a frontend-only demo. To make it functional, connect it to:
- [Formspree](https://formspree.io) — Free, easy setup
- [EmailJS](https://emailjs.com) — Send emails from JS
- Your own backend API

To use Formspree:
1. Create a free account at formspree.io
2. Create a form and get your form ID
3. In `index.html`, change the form tag to:
   ```html
   <form action="https://formspree.io/f/YOUR_ID" method="POST">
   ```
4. Remove `id="contactForm"` and the JS form handler

---

Built with ❤️ from Itahari, Nepal 🇳🇵
>>>>>>> bbac3b5 (first commit)
