# IronPulse Gym — 5-Page Website (BCA Sem 1 Project)

A clean, responsive, 5-page fitness & gym website built with **HTML5** and **CSS3** for a **BCA Semester 1** web design project. All images are stored locally so the website works completely offline.

---

## Project Structure

```text
ironpulse-gym/
├── index.html          # Home page (hero banner, highlights, navigation, footer)
├── about.html          # About page (mission, facilities list, trainer profiles)
├── programs.html       # Programs page (training tracks + weekly batch schedule table)
├── membership.html     # Membership page (Basic, Pro Fitness, and Elite Coaching plans)
├── contact.html        # Contact page (member registration form + gym address & hours)
├── css/
│   └── style.css       # Shared external stylesheet for all 5 pages
├── images/
│   ├── hero-gym.jpg    # Hero banner & gym interior image
│   ├── strength.jpg    # Strength training area image
│   ├── cardio.jpg      # Cardio & HIIT zone image
│   ├── yoga.jpg        # Yoga & flexibility studio image
│   └── trainer.jpg     # Personal fitness trainer image
└── README.md           # Project documentation
```

---

## Pages Overview

1. **Home (`index.html`)** — Features a sticky navigation bar, full-width hero banner with call-to-action buttons, three highlight cards, and a footer.
2. **About (`about.html`)** — Presents the gym's mission, a facilities bullet list (`<ul>`), and three trainer profile cards (Ananya Sharma, Rohan Verma, and Riya Patel).
3. **Programs (`programs.html`)** — Showcases three core workout programs (Strength & Muscle, Cardio & HIIT, Yoga & Flexibility) alongside an HTML `<table>` for the Monday–Saturday batch schedule.
4. **Membership (`membership.html`)** — Displays three monthly pricing plans (**Basic** ₹999, **Pro Fitness** ₹1,799, and **Elite Coaching** ₹2,999) with a highlighted popular tier.
5. **Contact (`contact.html`)** — Includes a validated member registration `<form>` (`text`, `email`, `tel`, `<select>`, `<textarea>`, and `onsubmit` confirmation popup) along with gym location and working hours.

---

## How to Run

1. Open the `ironpulse-gym` folder.
2. Double-click `index.html` to open it in any web browser (Chrome, Edge, Firefox, etc.).
3. Use the top navigation bar to switch between all 5 pages — no internet connection or server setup is required.

---

## Key BCA Sem 1 Concepts Demonstrated

- **HTML5 Semantic Tags:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>`
- **External CSS:** Linking one shared `css/style.css` file across all 5 HTML pages using `<link rel="stylesheet" href="css/style.css">`
- **CSS Flexbox:** Responsive navigation bar and multi-column card layouts (`display: flex; flex-wrap: wrap;`)
- **HTML Lists, Tables & Forms:** `<ul>`/`<li>`, `<table>`/`<thead>`/`<tbody>`/`<tr>`/`<th>`/`<td>`, and `<form>` controls with `required` validation
- **CSS Box Model & Hover Effects:** Consistent spacing (`margin`, `padding`, `border`, `box-sizing: border-box`) and smooth card/button transitions
