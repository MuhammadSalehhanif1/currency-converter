# 💱 React Currency Converter

A fast, real-time, and responsive Currency Converter web application built with **React**, **Custom Hooks**, and **Tailwind CSS**. It fetches live exchange rates from an external API and allows users to convert amounts across 150+ global currencies with a single click, complete with instant currency swapping.

- 🔗 **Repository Link:** [https://github.com/MuhammadSalehhanif1/currency-converter](https://github.com/MuhammadSalehhanif1/currency-converter)
- 👨‍💻 **Developer Profile:** [Muhammad Saleh Hanif (@MuhammadSalehhanif1)](https://github.com/MuhammadSalehhanif1)
- 🌐 **Live Demo:** *https://currency-converter09.netlify.app/*

---

## ✨ Features

- **Real-Time Exchange Rates:** Dynamically fetches live currency conversion rates using a custom React hook (`useCurrencyInfo`).
- **150+ Global Currencies:** Automatically populates dropdown menus with all supported international currencies using `Object.keys()`.
- **Instant Swap Functionality:** One-click **Swap** button switches both the selected currencies (`From` ↔ `To`) and their corresponding amounts.
- **Reusable Component Architecture:** Uses a single, modular `<InputBox />` component for both input and output fields via props.
- **Accessible Form Controls:** Implements React's `useId` hook to uniquely bind `<label>` and `<input>` elements for screen readers and web accessibility standards.

---

## 🛠️ Tech Stack & React Concepts Used

- **Frontend:** React (Vite), JavaScript (ES6+)
- **Styling:** Tailwind CSS
- **API Integration:** Fetch API (`@fawazahmed0/currency-api`)
- **Core Hooks & Patterns Implemented:**
  - **Custom Hook (`useCurrencyInfo`):** Encapsulates `useState` and `useEffect` to fetch and return live currency rate objects cleanly.
  - **`useState`:** Manages `amount`, `from` currency, `to` currency, and `convertedAmount` states.
  - **`useEffect`:** Triggers API calls on initial component mount and whenever the base `currency` changes.
  - **`useId`:** Generates unique IDs to link form labels and inputs without ID collisions across reusable components.

---

## 🚀 How to Run Locally

1. **Clone the repository:**
   ```bash
    git clone https://github.com/MuhammadSalehhanif1/currency-converter.git
m
   ```
2. **Navigate to the project folder:**
   ```bash
   cd currency-converter
   ```
3. **Install dependencies:**
   ```bash
   npm install
   ```
4. **Start the development server:**
   ```bash
   npm run dev
   ```
