# Bealu Girma — Portfolio Website

Personal portfolio website for **Bealu Girma** (5th Year Software Engineering Student at Haramaya University), showcasing Data Science, Machine Learning, and Full-Stack Web Development work.

## Tech Stack

- **React 18** — Component-based UI with custom hooks (`useActiveSection`, `useInView`, `useScroll`)
- **Vite 6** — Fast development server and production bundler
- **Tailwind CSS 3** — Responsive utility-first styling
- **FormSubmit** — Direct contact form submission with client-side validation and `mailto:` fallback

## Features

- **Floating Navigation Bar** — Active section tracking with animated underline indicators and mobile drawer
- **Hero & About Sections** — Introduction, highlights, and current focus areas
- **Skills & Tech Stack** — Categorized technical skills
- **Featured Projects** — 2×2 project showcase with custom SVG previews, tech tags, status badges, and repository links
- **Experience & Education** — Timeline of academic background and experience
- **Interactive Contact Hub** — One-click copy for email/phone plus a validated direct message form

## Project Structure

```text
.
├── .gitignore
├── README.md
└── my-portfolio/
    ├── public/
    │   └── images/
    │       ├── profile.png
    │       └── projects/        # Custom SVG project previews
    ├── src/
    │   ├── components/          # Navbar, Footer, ProjectCard, SkillCard, etc.
    │   ├── data/                # personalInfo.js, skills.js, projects.js, experience.js
    │   ├── hooks/               # useActiveSection, useInView, useScroll
    │   ├── sections/            # Hero, About, Skills, Projects, Experience, Contact
    │   └── utils/               # Constants and animation helpers
    ├── index.html
    ├── package.json
    ├── tailwind.config.js
    └── vite.config.js
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/gbealu797-dev/bealu-girma-bayissa.git
   cd bealu-girma-bayissa/my-portfolio
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

4. Build for production:
   ```bash
   npm run build
   ```

## Deployment (Vercel)

When importing this repository into Vercel, set the **Root Directory** to `my-portfolio`. Vercel will automatically detect Vite (`npm run build`, output directory `dist`).

## Contact

- **Email:** gbealu94@gmail.com
- **GitHub:** [@bealu-girma-bayissa](https://github.com/bealu-girma-bayissa)
