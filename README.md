# 🎨 ArtVerse — Online Art Gallery Website

> A state-of-the-art, visually stunning online art gallery showcasing timeless masterpieces from the world's greatest artists.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

---

## 📸 Preview

### Gallery Home Page
The landing page features a cinematic hero section with a museum background, animated statistics, a featured artwork banner, and a curated grid of popular masterpieces.

### Art Detail Pages
Each artwork page includes a high-resolution image, artist information, year of creation, medium, museum location, a rich description, and recommendations for similar artworks.

### Login & Sign Up
Premium glassmorphism auth cards with floating particle effects, social login options, and elegant form styling.

---

## 🌟 Features

- **Premium Dark Theme** — Luxurious dark UI with gold (#c9a84c) accents inspired by museum aesthetics
- **Responsive Design** — Fully responsive across desktop, tablet, and mobile devices
- **Bootstrap 5.3.3** — Built on the latest Bootstrap framework with custom styling
- **CSS Animations & Transitions** — Smooth fade-ins, slide-ins, hover effects, and floating particles
- **Glassmorphism UI** — Modern frosted-glass auth cards with backdrop-filter blur
- **Google Fonts** — Playfair Display (headings) & Inter (body) for elegant typography
- **Bootstrap Icons** — Rich icon library for enhanced visual elements
- **SEO Optimized** — Proper meta tags, semantic HTML, and heading hierarchy on every page
- **Back-to-Top Button** — Smooth scroll-to-top with visibility toggle
- **Category Filters** — Interactive filter buttons on the collection page
- **Breadcrumb Navigation** — Clear navigation path on detail pages
- **Similar Artworks** — Each art piece page recommends 2–3 related masterpieces

---

## 📁 Project Structure

```
ArtGallery_Website/
├── images/
│   ├── girl-pearl-earring.jpg
│   ├── hero-bg.jpg
│   ├── login-bg.jpg
│   ├── mona-lisa.jpg
│   ├── persistence-memory.jpg
│   ├── starry-night.jpg
│   └── the-scream.jpg
├── index.html              # Login Page
├── signup.html             # Sign Up Page
├── gallery.html            # Gallery Home Page (Landing)
├── artworks.html           # Art Collection / Display Page
├── monalisa.html           # Mona Lisa — Detail Page
├── starrynight.html        # The Starry Night — Detail Page
├── scream.html             # The Scream — Detail Page
├── girlwithpearl.html      # Girl with a Pearl Earring — Detail Page
├── persistence.html        # The Persistence of Memory — Detail Page
├── style.css               # Custom Stylesheet
└── README.md
```

---

## 🖼️ Pages Overview

| #  | Page                     | File                | Description                                                      |
|----|--------------------------|---------------------|------------------------------------------------------------------|
| 1  | Login                    | `index.html`        | Email/password login with social auth and glassmorphism card     |
| 2  | Sign Up                  | `signup.html`       | Registration form with terms acceptance and social sign-up       |
| 3  | Gallery Home             | `gallery.html`      | Hero section, stats, featured banner, popular artworks grid      |
| 4  | Art Collection           | `artworks.html`     | All 5 artworks with images, artists, category badges & filters   |
| 5  | Mona Lisa                | `monalisa.html`     | Leonardo da Vinci, 1503 — Renaissance                            |
| 6  | The Starry Night         | `starrynight.html`  | Vincent van Gogh, 1889 — Post-Impressionism                     |
| 7  | The Scream               | `scream.html`       | Edvard Munch, 1893 — Expressionism                               |
| 8  | Girl with a Pearl Earring| `girlwithpearl.html`| Johannes Vermeer, c. 1665 — Baroque                              |
| 9  | The Persistence of Memory| `persistence.html`  | Salvador Dalí, 1931 — Surrealism                                 |

---

## 🛠️ Tech Stack

| Technology       | Usage                                  |
|------------------|----------------------------------------|
| HTML5            | Page structure and semantic markup     |
| CSS3             | Custom styling, animations, gradients  |
| Bootstrap 5.3.3  | Responsive grid, components, utilities |
| Bootstrap Icons  | Icon library for UI elements           |
| Google Fonts     | Playfair Display & Inter typefaces     |
| JavaScript       | Back-to-top button, filter toggle      |

---

## 🚀 Getting Started

### Prerequisites
No build tools or installations required — just a modern web browser.

### Run Locally
1. **Clone the repository:**
   ```bash
   git clone https://github.com/milan-kb/art-gallery.git
   ```
2. **Navigate to the project:**
   ```bash
   cd art-gallery
   ```
3. **Open in browser:**
   ```bash
   # Open the login page
   open index.html
   # Or open the gallery home directly
   open gallery.html
   ```
   Alternatively, use a live server extension in VS Code for the best experience.

---

## 🎯 Design Highlights

### Color Palette
| Color             | Hex       | Usage                     |
|-------------------|-----------|---------------------------|
| Background        | `#0a0a0f` | Primary background        |
| Surface           | `#1a1a2e` | Cards, sections           |
| Gold Accent       | `#c9a84c` | Headings, buttons, links  |
| Gold Light        | `#e8d48b` | Hover states              |
| Text              | `#e8e6e3` | Primary text              |
| Text Muted        | `#9b9b9b` | Secondary text            |

### Typography
- **Headings:** Playfair Display (serif) — elegant, editorial feel
- **Body:** Inter (sans-serif) — clean, highly readable

### Animations
- Fade-in-up on page load with staggered delays
- Slide-in from left/right on detail pages
- Floating particle decorations on auth pages
- Card hover lift with image zoom
- Button shimmer and glow effects
- Smooth scroll behavior

---

## 📝 Notes

- **No form validation** is implemented at this stage (as per requirements)
- All images are stored locally in the `images/` directory — no external/broken links
- The filter buttons on the collection page toggle active styles (visual only — no JS filtering logic)
- Social login buttons are placeholder links

---

## 📄 License

This project is for educational purposes.

---

<p align="center">
  Crafted with ♥ for art lovers
</p>
