# 🚀 EdgeAI

<p align="center">
  <img src="banner.png" alt="EdgeAI banner" />
</p>

<div align="center">

  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38B2AC" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/-Zustand-443E38?style=for-the-badge&logo=react&logoColor=white" alt="Zustand" />

</div>

---

## 🌟 Overview

EdgeAI is a responsive AI SaaS landing page built with React, TypeScript, Vite, and Tailwind CSS. It presents an AI platform with service highlights, company information, pricing plans, industry logos, and a strong call to action.

The experience includes a modern blue-to-violet visual style, persistent light and dark themes, responsive layouts, and reusable React components.

Key sections include:

- AI-focused hero section with email signup
- Business performance statistics
- Trusted-brand showcase
- AI service cards
- Mission and vision information
- Three-tier pricing plans
- Final conversion call to action
- Responsive navigation and footer

> This repository contains the frontend landing page only. Forms, CTAs, pricing actions, and contact links are interface demonstrations and are not connected to backend services.

---

## 📑 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Customization](#customization)
- [Deployment](#deployment)

---

## ✨ Features

- Responsive one-page landing experience
- Light and dark theme support with persisted preferences
- AI service showcase
- Brand logo gallery
- Company mission and vision section
- Basic, Pro, and Enterprise pricing cards
- Reusable cards, typography, buttons, containers, and navigation components
- System-aware default theme through `prefers-color-scheme`
- Tailwind CSS utility-based styling

---

## 🛠️ Tech Stack

- **React 18** - Component-based user interface
- **TypeScript** - Static type checking
- **Vite 5** - Development server and production bundler
- **Tailwind CSS 4** - Utility-first styling
- **Zustand** - Lightweight theme state management
- **ESLint** - TypeScript and React code quality checks

---

## 📁 Project Structure

```text
react-landing-page/
├── public/
│   ├── assets/
│   │   ├── logos/
│   │   │   ├── discord.png
│   │   │   ├── openai.png
│   │   │   ├── paypal.png
│   │   │   ├── slack.png
│   │   │   ├── spotify.png
│   │   │   └── youtube.png
│   │   ├── icon.svg
│   │   └── react.svg
│   └── vite.svg
├── src/
│   ├── components/
│   │   ├── cards/
│   │   ├── elements/
│   │   ├── sections/
│   │   └── shared/
│   ├── store/
│   │   └── ThemeStore.ts
│   ├── utils/
│   │   ├── pricing-plan.ts
│   │   └── services-data.tsx
│   ├── App.tsx
│   ├── index.css
│   ├── main.tsx
│   └── vite-env.d.ts
├── package.json
├── package-lock.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
└── vite.config.ts
```

---

## ⚡ Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm

### 🔧 Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd react-landing-page
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the local URL shown by Vite, usually:

   [http://localhost:5173](http://localhost:5173)

No environment variables are required.

---

## 📜 Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check the project and create a production build |
| `npm run lint` | Run ESLint across TypeScript and TSX files |
| `npm run preview` | Preview the production build locally |

---

## 🎨 Customization

- Update page sections in `src/components/sections/`.
- Add or change shared UI in `src/components/shared/`.
- Update service content in `src/utils/services-data.tsx`.
- Update pricing plans in `src/utils/pricing-plan.ts`.
- Change navigation items in `src/components/elements/Navbar.tsx`.
- Modify theme colors and Tailwind variables in `src/index.css`.
- Replace brand images in `public/assets/logos/`.
- Replace the logo or update the `EdgeAI` title in `src/components/Layout.tsx`.

---

## 🚀 Deployment

1. Create the optimized build:

   ```bash
   npm run build
   ```

2. Deploy the generated `dist/` directory to Vercel, Netlify, GitHub Pages, or another static host.

---

**EdgeAI** - Empowering businesses with intelligent AI solutions.
