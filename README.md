# 🌦️ Weather App

A modern weather dashboard built with **Vite + React + TypeScript**, powered by **TanStack Query** for data fetching/caching, **TailwindCSS** + **shadcn/radix** UI for accessible components, and **Recharts** for charts. Includes dark mode, toasts, and a clean developer experience.

---

## ✨ Features

- ⚛️ **React 18 + TypeScript** — fast, typed, and scalable
- 🔁 **TanStack Query** — caching, refetching, mutations, Devtools
- 🎛️ **shadcn-style components** using **Radix UI** primitives
- 🧭 **Command menu / Dropdown / Tooltip / Switch** via Radix packages
- 📈 **Recharts** — interactive charts for hourly/forecast data
- 🎨 **TailwindCSS** + `tailwind-merge` + `clsx` + `cva`
- 🌙 **Dark / Light** theme (can add `next-themes` or a simple class toggle)
- 🔔 **sonner** toast notifications
- 📅 **date-fns** for formatting and time utilities
- 🚦 ESLint + TypeScript ESLint for healthy DX

> Uses **Open-Meteo** APIs (free, no key required) by default. Swap to OpenWeather/WeatherAPI easily.

---

## 🧱 Tech Stack

- **Build**: Vite `^5`  
- **UI**: TailwindCSS, shadcn-style components (Radix UI), Lucide icons  
- **Data**: @tanstack/react-query (+ Devtools)  
- **Charts**: Recharts  
- **Routing (optional)**: react-router-dom  
- **Utils**: date-fns, clsx, class-variance-authority, tailwind-merge  
- **Feedback**: sonner

---

## 🚀 Getting Started

### 1) Clone & Install
```bash
git clone https://github.com/<your-username>/weather-app.git
cd weather-app
npm install   # or: pnpm i | yarn
