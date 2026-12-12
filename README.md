# Copernicus Portfolio 🌍

Personal portfolio built with **Vue 3**, **TypeScript**, **Vite**, and **PrimeVue** components.

## 📦 Tech Stack

- **Frontend Framework**: Vue 3 (Composition API + `<script setup>`)
- **Language**: TypeScript
- **Build Tool**: Vite
- **UI Library**: PrimeVue (Dialogs, Carousel, Menubar, Cards, Accordion, Tabs, etc.)
- **Styling**: TailwindCSS
- **Localization**: i18next (French / English bilingual)
- **Icons**: PrimeIcons

## 🏗️ Project Structure

```
portfolio/
├── public/
│   ├── assets/
│   │   ├── logo/          # Brand logos (earth-global.svg)
│   │   ├── portrait.jpg   # Profile picture
│   │   └── projects/      # Project screenshots
├── src/
│   ├── locales/           # i18next JSON files (fr-FR / en)
│   ├── components/        # UI components (Header, Menubar, Timeline, Skills, ProjectsCarousel, etc.)
│   ├── pages/
│   │   └── Home.vue       # Main page routing all sections
│   ├── App.vue            # Root component (layout wrapper)
│   └── main.ts            # Vue entry point + i18next setup
├── tailwind.config.js
├── tsconfig.json
└── vite.config.ts
```

## 🎯 Core Flow

1. **Navigation**: `Menubar.vue` provides sticky navigation with scroll-to-section and theme toggle.
2. **Hero**: `Header.vue` displays profile photo, bio, and quick links (CV, GitHub, LinkedIn, Email).
3. **Featured Project**: `ProjectHighlight.vue` showcases one highlighted GIS project.
4. **Projects**: Two `ProjectsCarousel.vue` sections (GIS & Web) render bilingual data from locale JSONs.
5. **Timeline**: `Timeline.vue` displays education cards (IUT Vannes / Master Salzburg) with tags and links.
6. **Skills**: `Skills.vue` uses PrimeVue Accordion to organize 6 skill categories with proficiency levels.
7. **Footer**: `Footer.vue` provides copyright and social links.

## 🌐 Bilingual Support

The app switches content based on browser language (`fr-FR` / `en`). All project data, labels, and navigation are localized via i18next translations loaded from `src/locales/`.

## 🚀 Getting Started

```bash
# Install dependencies
npm install

# Development server
npm run dev

# Production build
npm run build

# Preview production build
npm run preview
```

## 📁 Project Data Structure

### GIS Projects (`gis-projects-en.json`)

Each project contains:
- `title`: Project name
- `description`: Brief overview
- `status`: "Completed" / "In Progress" / "Prototype"
- `image`: Relative path to screenshot
- `link`: Repository or documentation URL
- `demo`: Optional live demo URL

### Web Projects (`web-projects-en.json`)

Same structure as GIS projects, featuring:
- La Palme Verte (Next.js + Notion API)
- Projet PNR (JavaFX ERP)
- Weather App (Vue + OpenWeather API)
- Punto (Multiplayer board game)

## 👤 Author

**Elouann Lucas** — GIS & AI Engineer specializing in remote sensing, deep learning on edge devices, and spatial data engineering.

---

Built with ❤️ using Vue 3 + TypeScript + PrimeVue
