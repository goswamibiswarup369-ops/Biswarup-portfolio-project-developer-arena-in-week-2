– ADVANCED CSS PORTFOLIO (GRID + BEM + THEME SWITCHER)

Redesigned my portfolio into a **modern, component‑based, theme‑switchable UI** using **CSS Grid, Flexbox, CSS Variables, Animations, and BEM methodology**.

---

## ✅ TECHNICAL REQUIREMENTS COMPLETED

- **CSS Grid layout** for full page:
  - `page-grid` (header / main / footer)
  - `hero__container`, `internships__grid`, `gallery-grid` for complex sections
- **Flexbox** for key components:
  - Header navigation, footer layout, contact info cards
- **CSS Variables + Theme System**:
  - Global design tokens in `:root` (`--color-primary`, `--spacing-md`, etc.)
  - `.theme--light` / `.theme--dark` with smooth theme switching
- **Theme Switcher (JavaScript)**:
  - `theme-switcher.js` toggles dark/light mode
  - Theme preference stored in `localStorage`
- **CSS Animations & Transitions**:
  - `fadeInUp` animation for project/gallery cards  
  - Smooth hover transitions on buttons, nav links, and cards
- **Advanced Selectors & Pseudo-elements**:
  - `::after` underline animation on nav links  
  - Decorative `::before` glow on internship cards  
  - `:focus-visible` for accessible form focus styles
- **BEM Methodology Everywhere**:
  - `hero__title`, `internship-card__header`, `section__title--light`, `project-card__label--featured`
  - Clean, scalable, maintainable class structure
- **Mobile-first Responsive Design**:
  - Grids using `repeat(auto-fit, minmax())`
  - Media queries at `768px` and `480px`
  - Touch-friendly buttons and stacked layouts on small screens

---

## ✨ KEY FEATURES

- **Advanced Page Grid Layout**
  - `page-grid` uses CSS Grid to neatly separate header, main content, and footer.
  - Hero, internships, skills, and gallery all use modern layout patterns.

- **Flexbox Navigation & Footer**
  - Responsive nav bar with underline hover animation.
  - Footer auto-wraps on smaller screens with perfectly aligned social links.

- **Dynamic Virtual Internships Section**
  - Cards rendered dynamically from a JavaScript array.
  - Edit/remove internships, add new ones with a single click.
  - Internship count badge updates automatically.

- **Theme Switcher (Light/Dark Mode)**
  - Floating circular toggle button in the bottom-right corner.
  - Uses CSS variables + `.theme--dark` overrides for instant theming.
  - User’s choice is saved in `localStorage` (persists between visits).

- **Project Gallery with Grid + Animations**
  - `gallery-grid` uses CSS Grid for a modern, card-based project layout.
  - Each card has overlay, label, and `fadeInUp` entrance animation.

- **Interactive Stats Panel**
  - “Show Stats / Hide Stats” button toggles a smooth stats card.
  - Displays internships, projects, and skills at a glance.

- **Accessible Contact Form**
  - Real-time JS validation (name, email, message length).
  - Clear error messages + success message with user’s name.
  - `:focus-visible` states improve keyboard accessibility.

---

## 🧱 FILE STRUCTURE (Week 5 Submission)

- `index.html`  
  Semantic structure with BEM class names and Grid-ready sections.
- `css/main.css`  
  Global reset, variables, themes, typography, buttons, components.
- `css/layout.css`  
  CSS Grid & Flexbox layout rules (page grid, hero grid, internships grid, gallery grid).
- `css/animations.css`  
  Keyframes, hover/transition effects, card animations.
- `js/theme-switcher.js`  
  Theme toggling, internships rendering, skills rendering, form validation, smooth scrolling.
- `README.md`  
  Project overview, tech details, and usage instructions.
- `screenshots/`  
  Screenshots of Light Mode, Dark Mode, Desktop, Tablet, and Mobile views.

---

## 📱 RESPONSIVE BEHAVIOR

- **Mobile (≤480px)**  
  - Stacked hero layout (image above text)  
  - Nav wraps into multiple rows if needed  
  - Single-column grids for internships, skills, and gallery  

- **Tablet (~768px)**  
  - Two-column hero where possible  
  - Auto-fit grids with comfortable spacing  

- **Desktop (≥1024px)**  
  - Full page grid with balanced hero left/right layout  
  - Multi-column internships and gallery sections  
  - Rich hover interactions for desktop users  

---

## 🚀 HOW TO RUN

1. Download or clone the repository.
2. Make sure the structure is:

   ```text
   index.html
   css/
     main.css
     layout.css
     animations.css
   js/
     theme-switcher.js
   screenshots/
   README.md
   ```

3. Double-click `index.html` to open in any modern browser.
4. Click the **🌙 / ☀️** button to toggle Dark/Light mode.
5. Try:
   - Adding/removing internships
   - Hovering over project cards
   - Submitting the contact form with valid/invalid data

---

## 🧪 TESTING & PERFORMANCE

- Tested on:
  - Chrome, Firefox, Edge (desktop)
  - Android mobile browser
- CSS Grid + Flexbox validated in modern browsers.
- Layout uses CSS variables and a small number of media queries to stay efficient.
- Animations are optimized (transform/opacity) to keep transitions smooth.

---

## 🏆 SKILLS DEMONSTRATED

CSS Grid • Flexbox • CSS Variables  
BEM Methodology • Responsive Design  
CSS Animations & Transitions • Advanced Selectors  
Form Validation • LocalStorage • Theme Switching

---

**About Me – Biswarup Goswami**  
B.Tech CSE Student | Web & Android Developer | AI & DSA Enthusiast  
6 Virtual Internships | Passionate about clean, modern UI

📧 Email: [goswamibiswarup369@gmail.com](mailto:goswamibiswarup369@gmail.com)  
🐙 GitHub: [goswamibiswarup369-ops](https://github.com/goswamibiswarup369-ops)  
💼 LinkedIn: [biswarup-goswami-27881b2b9](https://www.linkedin.com/in/biswarup-goswami-27881b2b9)

#CSS #WebDevelopment #Frontend #CSSGrid #Flexbox #BEM #DarkMode #PortfolioProject
