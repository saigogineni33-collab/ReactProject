# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is enabled on this template. See [this documentation](https://react.dev/learn/react-compiler) for more information.

Note: This will impact Vite dev & build performances.

## Resource Booking and Availability System

This app now implements a simple Resource Booking and Availability System inside `src/App.jsx` with a route-driven single-page interface.

Usage:

- `npm run dev` to start local development server
- `npm run build` to verify production build

Routes:

- `/` (no hash) shows resource list
- `/#resource:r1` shows Conference Room A
- `/#resource:r2` shows Team Desk Bundle
- `/#resource:r3` shows Video Booth

Key features:

- Resource listing with availability status
- Reusable resource and booking components (`ResourceCard`, `BookingForm`)
- Controlled booking form with name/date inputs
- Route-based navigation via URL hash
- Simulated asynchronous availability check and booking
- Conditional render: fully booked / available
- Accessible form controls and ARIA feedback

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
