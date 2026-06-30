# Bug Hunter — NovaTech Solutions

A fully interactive, multi-page **fake company website** built specifically for practicing **web UI automation testing**. Every element on the site has a unique `id`, intentional bugs are planted throughout, and a dedicated **Elements Playground** covers virtually every HTML element type you'll encounter in real-world Selenium, Cypress, or Playwright projects.

> ⚠️ This is a *practice sandbox*, not a real product. All data, users, and content are fictional.

---

## 🎯 Purpose

This project exists to give QA engineers, SDETs, and automation learners a safe, content-rich environment to:

- Write and run automated UI tests against realistic page structures
- Practice locating elements by `id`, `name`, `class`, `css`, and `xpath`
- Handle real-world automation challenges: modals, iframes, shadow DOM, drag-and-drop, infinite scroll, dynamic content, and more
- Detect and report **intentionally planted bugs** as a bug-hunting exercise
- Build full regression test suites against forms, tables, navigation, and authentication flows

---

## 🗺️ Pages

| Page | Route | What's inside |
|---|---|---|
| Home | `#home` | Hero, countdown timer, dismissible banner, animated stats, testimonials carousel |
| Products | `#products` | Filterable/sortable product grid, live search, pagination |
| Login / Register | `#auth` | Full auth forms, password strength meter, forgot-password modal |
| Contact | `#contact` | Validated contact form, file upload, character counter |
| Dashboard | `#dashboard` | Login-gated KPIs, sortable/searchable data table, delete confirmation modal |
| Settings | `#settings` | Theme toggle, sliders, accordion FAQ, danger-zone account deletion |
| **Elements Playground** | `#playground` | Every input type, button behavior, table variant, modal type, drag-and-drop, canvas/SVG, shadow DOM, and accessibility pattern — organized into labeled, difficulty-rated sections |

---

## 🐞 Intentional Bugs

This site ships with deliberately broken behavior for bug-hunting practice — for example, a countdown timer that goes negative, a sort dropdown that sorts backwards, and a delete button that closes its modal without removing the row.

The exact list of bugs is **not documented here on purpose** — finding them is the exercise. Use the **Test Controls panel** (bottom-left corner) to reset state, autofill forms, or manually trigger specific bugs while building your test cases.

---

## 🚀 Getting Started

This is a single self-contained HTML file — no build step, no dependencies.

```bash
# Clone the repo
git clone https://github.com/s7soo/Bug-Hunting-Website.git
cd bug-hunter-novatech

# Open directly in a browser
open index.html      # macOS
start index.html      # Windows
xdg-open index.html   # Linux
```

Or just double-click `index.html`.

### Test login credentials
```
Email:    admin@novatech.com
Password: Admin@123
```

---

## 🧪 Using This for Automation Testing

### Example: Selenium (Python)
```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get("file:///path/to/index.html")

driver.find_element(By.ID, "login-email").send_keys("admin@novatech.com")
driver.find_element(By.ID, "login-password").send_keys("Admin@123")
driver.find_element(By.ID, "login-submit").click()
```

### Example: Playwright (JavaScript)
```javascript
const { chromium } = require('playwright');

const browser = await chromium.launch();
const page = await browser.newPage();
await page.goto('file:///path/to/index.html');

await page.fill('#login-email', 'admin@novatech.com');
await page.fill('#login-password', 'Admin@123');
await page.click('#login-submit');
```

### Example: Cypress
```javascript
describe('Login flow', () => {
  it('logs in with valid credentials', () => {
    cy.visit('index.html');
    cy.get('#login-email').type('admin@novatech.com');
    cy.get('#login-password').type('Admin@123');
    cy.get('#login-submit').click();
  });
});
```

---

## 🛠️ Tech Stack

- HTML5
- CSS3 (no frameworks)
- Vanilla JavaScript (no frameworks/libraries)
- Zero build tools — works straight out of the box

---

## 📋 Suggested Test Suite Ideas

- Form validation (required fields, patterns, length limits)
- Authentication flow (valid/invalid login, session handling)
- CRUD operations on the dashboard table
- Drag-and-drop reordering
- Modal open/close/backdrop-click behavior
- Keyboard navigation and accessibility (focus trap, ARIA live regions)
- Responsive layout checks across breakpoints
- File upload validation (type/size restrictions)
- Shadow DOM element access
- Cross-browser compatibility

---

## 🤝 Contributing

Found a new bug to plant, or want to add another element type to the Playground? PRs are welcome — keep every new element's `id` unique and documented in code comments.

---

## 📄 License

Free to use for learning, teaching, and practicing automation testing.

---

## ✨ Author

Built by **Mohamed Hussien** (https://github.com/s7soo) — Software Test Engineer & Senior Programming Trainer.
