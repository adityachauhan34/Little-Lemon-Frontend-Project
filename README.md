# 🍋 Little Lemon Booking App

## Table of Contents
- [Overview](#overview)
- [Setup & Usage](#setup--usage)
- [Front-end Architecture](#front-end-architecture)
  - [Folder Structure](#folder-structure)
  - [Component Architecture](#component-architecture)
  - [Naming Conventions](#naming-conventions)
  - [Dependencies](#dependencies)
  - [Data Handling](#data-handling)
  - [Testing](#testing)
- [Future Enhancements](#future-enhancements)
- [Honour Code](#honour-code)

---

## 🧭 Overview

The **Little Lemon Booking App** is a responsive front-end web application built as part of the **Meta Front-End Developer Capstone Project**.

It provides users with a clean, mobile-friendly way to reserve a table at **Little Lemon**, a family-owned Mediterranean restaurant that blends traditional recipes with a modern twist.  
The goal is to deliver an intuitive booking experience while demonstrating professional-level front-end architecture and design practices.

> “Fresh Mediterranean dishes, simple online booking, and a focus on user experience.”

---

## ⚙️ Setup & Usage

### Clone the Repository
```bash
git clone https://github.com/phanesreston/little-lemon-capstone.git
cd little-lemon-capstone
```

### Install Dependencies
```bash
npm install
```

### Start the Development Server
```bash
npm start
```

### Run Unit Tests
```bash
npm test
```

---

## 🧱 Front-end Architecture

The application emphasizes **clarity, modularity, and scalability**.  
Each component serves a single, reusable purpose, and pages are composed of those components.

---

### 📂 Folder Structure
```
├── public
└── src
    ├── actions
    ├── assets
    ├── components
    ├── context
    ├── hooks
    ├── pages
    ├── settings
    └── utilities
```

**Key directories**

- **components** – Reusable UI elements such as buttons, forms, and navigation  
- **pages** – Page-level layouts composed of multiple components  
- **context** – Context API providers and global state management  
- **hooks** – Custom hooks for logic such as form handling or window resizing  
- **utilities** – Helper and validation functions  
- **settings** – Global configuration and mock CMS data  

---

### 🧩 Component Architecture
Each component follows a consistent structure for readability and testing:

```
Component.jsx
Component.css
Component.test.jsx
index.js
```

**Design principles**

- Functional components built with React Hooks  
- Localized CSS for maintainable styling  
- Context API + Reducer for multi-step form logic  
- Unit tests colocated with each component  

---

### 🧾 Naming Conventions

- **CSS classes:** prefixed with `LL-` (e.g., `LL-Button`, `LL-Header`)  
- **Utility classes:** global helpers such as `text-sm`, `text-md`, `text-lg`  
- **CSS variables:** consistent tokens for colors, shadows, and spacing  

---

### 🧰 Dependencies

External libraries are intentionally minimal to highlight core front-end skills.

- **React** – UI library  
- **React Router** – Client-side routing  
- **Jest & React Testing Library** – Testing framework  
- **Font Awesome** – Icon set  
- **No CSS frameworks** – All styling written from scratch  

---

### 🔄 Data Handling

Mocked data is stored locally under `settings/cms`, simulating a connection to a future CMS or backend API.  
The booking form uses **Context API** and **useReducer** to manage state, validation, and user flow.

---

### 🧪 Testing

Testing is implemented with **Jest** and **React Testing Library**.  
Each component includes dedicated tests to verify rendering and behavior.

**Run tests**
```bash
npm test
```

**Run with coverage**
```bash
npm run test:coverage
```

---

## 🚀 Future Enhancements

- **Backend Integration:** connect to a live API or CMS for real data  
- **OTP Verification:** add phone validation for secure bookings  
- **Theme Support:** introduce light/dark mode via ThemeProvider  
- **Accessibility:** enhance ARIA labels and keyboard navigation  
- **Analytics:** capture usage data for UX improvements  
