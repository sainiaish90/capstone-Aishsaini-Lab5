# 🏡 DreamHome — Real Estate Listing Platform

A responsive static website built using **HTML5** and **CSS3** for **Web Dev I – Lab Assignment 5 (Capstone Project)**.

---

## 📌 Project Overview
**DreamHome** is a real estate listing interface designed to showcase residential properties for sale and rent, room galleries, featured property agents, and a user inquiry form.

---

## ✨ Features & Sections
- **Header & Navigation (`<header>`, `<nav>`)**: Brand title, quick section links, and a `"Skip to main content"` accessibility link.
- **Hero Banner (`<section>`)**: Full-width property banner with heading, tagline, call-to-action button, and smooth fade animation.
- **Latest Properties & Filter Sidebar (`<section>`, `<aside>`, `<article>`)**: Property cards displaying pricing, room details, and sale/rent status alongside visual filter controls (Location, Property Type, Bedrooms, Status).
- **Image Gallery (`<section>`, `<article>`)**: Responsive 4-column grid highlighting interior and exterior spaces.
- **Featured Agents (`<section>`, `<article>`)**: Agent profile cards with photos, roles, and specialties.
- **Property Inquiry Form (`<section>`)**: Structured contact form with `<label>`, `required` validation, and placeholders.
- **Footer (`<footer>`)**: Contact info, navigation links, GitHub SVG icon, and copyright notice.

---

## 🛠️ Technologies & Layout Techniques
- **HTML5**: Semantic tags (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`) and accessible form labels/alt attributes.
- **CSS3**:
  - **CSS Variables (`:root`)** for consistent colors and styling.
  - **Flexbox** for header navigation and footer alignment.
  - **CSS Grid** for property listings, filter sidebar layout, gallery, and agent cards.
  - **Transitions & Keyframes** (`0.25s ease` hover effects and `@keyframes fade`).

---

## 📱 Responsive Breakpoints
| Device | Breakpoint | Layout Behavior |
| :--- | :--- | :--- |
| **Small Mobile** | `≤ 480px` | Scaled base font size (`14px`) and compact banner typography |
| **Tablet / Mobile** | `≤ 768px` | Stacked header/footer and single-column grid layout |
| **Desktop** | `≥ 1024px` | Full multi-column grid layout with sidebar |

---

## 📂 Folder Structure
```text
capstone-Aish Saini lab5/
├── index.html
├── style.css
├── README.md
└── images/
