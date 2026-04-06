# 📈 LedgerPrime - Finance Dashboard UI

A modern, responsive, and interactive finance dashboard built for frontend evaluation. This project focuses on clean architecture, smooth user experience, and enterprise-grade UI patterns.

## 🚀 Quick Start
1. Clone the repository
2. Install dependencies: `npm install`
3. Start the development server: `npm run dev`
4. Open `http://localhost:5173` in your browser.

## 🛠 Tech Stack
- **React 18** (Vite + TypeScript for type safety and fast builds)
- **Tailwind CSS** (Utility-first styling, dark mode, custom animations)
- **Zustand** (Global state management + `localStorage` persistence)
- **Recharts** (Interactive data visualization)
- **Lucide React** (Clean, scalable iconography)
- **date-fns** (Reliable date formatting)

## 📋 Core Features Implemented
- **Dashboard Overview:** Dynamic summary cards and interactive charts (Balance Line Chart & Spending Pie Chart).
- **Transactions Management:** Filterable, searchable, and sortable data table with cascading entrance animations.
- **Role-Based Access Control (RBAC):** Simulated frontend roles. Admins can add/delete transactions; Viewers have read-only access.
- **Insights Engine:** Automatically calculates highest spending categories and displays dynamic context warnings.

## ✨ Advanced Enhancements (Optional Requirements Met)
- **Dark Mode:** Seamless light/dark theme toggle utilizing Tailwind's `class` strategy.
- **Data Persistence:** Integrated Zustand's `persist` middleware to automatically save state to `localStorage` (survives page reloads).
- **Mock API Integration:** Simulated asynchronous network delays (loading spinners/overlays) for adding/deleting data to mimic real-world database interactions.
- **CSV Export:** Custom utility function to instantly export filtered transaction data to a downloadable `.csv` file.
- **UI/UX Polish:** Custom animations, monospaced numerical fonts, dynamic status badges, and an enterprise "Fintech" visual hierarchy.

## 🧠 Architectural Decisions
- **Zustand over Context API:** Chosen to drastically reduce boilerplate, prevent unnecessary re-renders, and easily handle local storage persistence.
- **Component Modularity:** Charts, Cards, and Modals are decoupled from the page logic to ensure reusability and clean code reading.
- **CSS Animations:** Opted for native CSS `@keyframes` in Tailwind over heavy animation libraries (like Framer Motion) to keep the bundle size small and performant.
```
