# Technical Documentation – Assignment 1

## 1. Project Overview

This project is a single-page responsive personal portfolio website developed using HTML, CSS, and JavaScript.

The website includes:
- About Me section
- Skills section
- Projects section
- Contact form
- Dark/Light theme toggle (JavaScript feature)

---

## 2. Technologies Used

- **HTML5**
  - Semantic structure using sections (`<section>`, `<header>`, `<nav>`, `<main>`, `<footer>`).
  - Proper form elements and accessibility labels.

- **CSS3**
  - Flexbox for navigation layout.
  - CSS Grid for Skills and Projects sections.
  - Media queries for responsiveness.
  - Hover effects and transitions for improved user experience.

- **JavaScript**
  - Implemented a Dark/Light theme toggle.
  - Used DOM manipulation (`classList.toggle`) to switch themes dynamically.

---

## 3. Responsive Design Implementation

Responsive behavior was implemented using:

- `display: flex;` for the navigation bar.
- `display: grid;` for the Skills and Projects sections.
- `@media (max-width: 768px)` to adjust layout for tablets and mobile devices.

On smaller screens:
- Projects switch from 2 columns to 1 column.
- Navigation stacks vertically.
- Image sizes adjust for better viewing.

---

## 4. Dark/Light Theme Implementation

The theme toggle works by:

1. Adding/removing a `dark` class to the `<body>` element.
2. Defining alternative styles inside:

```css
body.dark { ... }
