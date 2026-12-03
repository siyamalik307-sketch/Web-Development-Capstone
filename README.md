# 🍔 QuickBite — Food Delivery Website

A responsive static web interface built using **HTML5** and **CSS3** for **Web Dev I – Lab Assignment 5 (Capstone Project)**.

---

## 📌 Project Overview
**QuickBite** is a food delivery web interface featuring food categories, local restaurant cards with menu filters, promotional offers, customer reviews, and an order/inquiry form.

---

## ✨ Features & Sections
- **Header & Navigation (`<header>`, `<nav>`)**: Brand title, navigation links, and a `"Skip to main content"` accessibility link.
- **Hero Banner (`<section>`)**: Main heading, tagline, order CTA button, and smooth fade animation.
- **Browse by Category (`<section>`)**: Responsive 6-column category grid (Pizza, Burgers, Sushi, Indian, Chinese, Desserts).
- **Featured Restaurants & Filter Sidebar (`<section>`, `<aside>`, `<article>`)**: Restaurant cards with ratings and delivery time alongside visual filter controls (Cuisine, Sort By, Pure Veg, Free Delivery).
- **Promo Offers (`<section>`, `<article>`)**: Discount cards highlighting active deals.
- **Customer Reviews (`<section>`, `<article>`)**: User feedback cards with ratings and profile photos.
- **Quick Order & Inquiry Form (`<section>`)**: Accessible form with `<label>`, `required` fields, and placeholders.
- **Footer (`<footer>`)**: Support contact info, navigation links, GitHub SVG icon, and copyright notice.

---

## 🛠️ Technologies & Layout Techniques
- **HTML5**: Semantic elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`) and meaningful `alt` attributes.
- **CSS3**:
  - **CSS Variables (`:root`)** for theme colors and borders.
  - **Flexbox** for header and footer alignment.
  - **CSS Grid** for categories, restaurant cards, filter sidebar layout, offers, and reviews.
  - **Transitions & Keyframes** (`0.25s ease` hover effects and `@keyframes fade`).

---

## 📱 Responsive Breakpoints
| Device | Breakpoint | Layout Behavior |
| :--- | :--- | :--- |
| **Small Mobile** | `≤ 480px` | Adjusted base font size (`14px`) and compact banner heading |
| **Tablet / Mobile** | `≤ 768px` | Stacked header/footer and single-column grid layout |
| **Desktop** | `≥ 1024px` | Full multi-column desktop layout |

---

## 📂 Folder Structure
```text
capstone-Aish Saini lab5/
├── index.html
├── style.css
├── README.md
└── images/
