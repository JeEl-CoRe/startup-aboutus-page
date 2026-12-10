# AROQUELL — About Us

An editorial, single-page **About Us** website for **AROQUELL** (*Hospital Management System* by AROQUELL Health Systems Inc.), designed to present the platform's clinical mission, operational targets, founding story, leadership, and executive briefing request workflow.

## Links

- **GitHub Repository:** [github.com/JeEl-CoRe/startup-aboutus-page](https://github.com/JeEl-CoRe/startup-aboutus-page)
- **Live Site (GitHub Pages):** [jeel-core.github.io/startup-aboutus-page](https://jeel-core.github.io/startup-aboutus-page/)
- **Clone URL:** `https://github.com/JeEl-CoRe/startup-aboutus-page.git`
- **Issue Tracker:** [GitHub Issues](https://github.com/JeEl-CoRe/startup-aboutus-page/issues)
- **License:** [MIT License](./LICENSE)

---

## Overview & Page Sections

The page is structured as a self-contained, responsive static web application (`index.html`) with embedded visual assets and smooth scroll-driven interactions:

1. **Navigation & Scroll Progress Bar**
   - Sticky editorial header with quick-jump navigation (`#impact`, `#story`, `#leadership`, `#briefing`) and a top scroll-progress indicator.
2. **Hero Section (`ABOUT AROQUELL · PRE-LAUNCH · CLINICAL PILOT 2026`)**
   - Full-width hero banner with subtle scroll-linked parallax and clinical positioning statement.
3. **01 · Target Clinical Impact (`#impact`)**
   - Four measurable operational target cards with `IntersectionObserver`-triggered count-up animations:
     - **500+** Targeted Hospitals in 6 Months
     - **99.99%** Uptime Architecture
     - **30%** Boarding Reduction
     - **37 Lakh +** Targeted Number of Patients
4. **02 · Our Founding Story (`#story`)**
   - Editorial narrative detailing AROQUELL's origin, clinical workflow design, and acute-care deployment roadmap.
5. **03 · Leadership (`#leadership`)**
   - Executive leadership spotlight card (**Het kamani** — *Founder & Chief Executive Officer*).
6. **Executive Briefing CTA (`#briefing`) & Footer**
   - Interactive institutional email request form (`#briefing-form`) with client-side validation and inline confirmation feedback.

---

## Tech Stack

- **Markup:** Semantic HTML5
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) (CDN) with custom design-token configuration (color palette, typography scale, spacing, and elevation)
- **Typography & Icons:** [Google Fonts](https://fonts.google.com/) (`Fraunces`, `Geologica`, `DM Mono`) & Material Symbols Outlined
- **Interactivity:** Vanilla JavaScript (`IntersectionObserver` for reveal & count-up animations, `requestAnimationFrame` easing, scroll parallax, and `prefers-reduced-motion` support)
- **Assets:** Self-contained inline base64 imagery in `index.html` (no build step required)

---

## Project Structure

```text
startup-aboutus-page/
├── index.html      # Complete self-contained website (HTML, Tailwind config, embedded assets, JS)
├── README.md       # Project documentation
└── LICENSE         # MIT License
```

---

## Getting Started

Because the site is completely static with no build dependencies, you can run it locally in seconds:

### 1. Clone the repository

```bash
git clone https://github.com/JeEl-CoRe/startup-aboutus-page.git
cd startup-aboutus-page
```

### 2. Serve locally

Using Python 3:

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080) in Google Chrome (or any modern browser).

> You can also open `index.html` directly in your browser, though serving over HTTP is recommended for consistent font and scroll behavior.

---

## Deployment

This repository can be hosted directly on any static hosting provider:

- **GitHub Pages:** Go to **Settings → Pages**, select the `main` branch and `/ (root)` folder, and save. Your site will be published at `https://jeel-core.github.io/startup-aboutus-page/`.
- **Netlify / Vercel / Cloudflare Pages:** Deploy the repository root directly with no build command or output directory override needed.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.
