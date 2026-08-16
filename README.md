# Yuvraj Singh — Personal Portfolio Website

A modern, minimal, responsive personal portfolio website built with **HTML5**, **CSS3**, and **Vanilla JavaScript** — no frameworks, no build tools, no backend required. Fully compatible with **GitHub Pages**.

---

## ✨ Features

- 🌓 **Dark / Light Mode** with localStorage persistence
- 📱 **Fully Responsive** — Mobile, Tablet, Desktop
- ⚡ **Fast** — No unnecessary libraries or frameworks
- 🎨 **CSS Variables** — easy to restyle everything from one place
- 📂 **Data-driven** — all content lives in `js/data.js`
- 🔍 **Project Search & Filters**
- 🎞️ **Scroll Reveal Animations**
- 📊 **Animated Skill Bars & Counters**
- 📬 **Contact Form** using `mailto:` (no backend needed)
- 🖨️ **Print-ready** Resume page
- 🚀 **GitHub Pages ready** — just upload and enable Pages

---

## 📁 Folder Structure

```
portfolio/
│
├── index.html             ← Home Page
├── about.html             ← About Page
├── projects.html          ← All Projects
├── project-details.html   ← Individual Project Detail
├── resume.html            ← Online Resume
├── contact.html           ← Contact Page
├── 404.html               ← 404 Error Page
│
├── css/
│   ├── style.css          ← Main styles + design system
│   ├── responsive.css     ← Mobile-first responsive styles
│   ├── animations.css     ← Keyframes + scroll reveal
│   └── icons.css          ← Icon utility classes
│
├── js/
│   ├── data.js            ← ⭐ ALL YOUR CONTENT IS HERE
│   ├── main.js            ← Navbar, footer, theme, scroll
│   ├── projects.js        ← Project rendering, filters, details
│   └── animations.js      ← Animation helpers
│
├── assets/
│   ├── images/            ← Put project screenshots here
│   │   └── README.md
│   ├── icons/             ← Optional custom icons
│   └── resume/
│       └── Yuvraj-Singh-Resume.pdf   ← ⭐ Place your PDF here
│
└── README.md
```

---

## 🚀 Getting Started

### Run Locally

**Option 1: Open directly**
Just double-click `index.html` in your file manager.
> ⚠️ Some browsers block local file:// requests. Use a local server instead.

**Option 2: VS Code Live Server (Recommended)**
1. Install the [Live Server extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) in VS Code
2. Open the project folder in VS Code
3. Right-click `index.html` → **Open with Live Server**
4. Your browser will open at `http://127.0.0.1:5500`

**Option 3: Python HTTP Server**
```bash
# Python 3
python -m http.server 5500

# Then visit: http://localhost:5500
```

---

## 🚢 Deploy to GitHub Pages

1. **Create a new GitHub repository**
   - Go to [github.com](https://github.com) → New Repository
   - Name it: `yourusername.github.io` (for root site) or any name (for project site)

2. **Upload your files**
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git remote add origin https://github.com/yourusername/your-repo.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to your repository → **Settings** → **Pages**
   - Source: **Deploy from a branch**
   - Branch: `main`, folder: `/ (root)`
   - Click **Save**

4. **Visit your site**
   - Your site will be live at `https://yourusername.github.io/` (or `/your-repo/`)
   - It may take 1–2 minutes for first deployment

> 💡 **Note:** If using a project site (not root), you may need to update relative paths in the HTML files if they stop working. All paths are already relative and should work correctly.

---

## ✏️ How to Customize

### ⭐ Step 1: Edit `js/data.js` — Your Main Configuration

This is the **only file you need to edit** for most changes. It contains all your personal info, projects, skills, education, etc.

```javascript
const portfolioData = {
  personal: {
    name: "Yuvraj Singh",          // Your name
    email: "your@email.com",       // Your email
    github: "https://github.com/yourusername",
    linkedin: "https://linkedin.com/in/yourusername",
    location: "India",
    // ...
  }
}
```

### Adding a New Project

Add a new object to the `projects` array in `js/data.js`:

```javascript
{
  id: "my-new-project",            // URL-friendly ID (no spaces)
  title: "My New Project",
  shortDescription: "Brief description for the card",
  description: "Full description for the details page",
  problem: "What problem does it solve?",
  solution: "How did you solve it?",
  features: ["Feature 1", "Feature 2", "Feature 3"],
  technologies: ["HTML", "CSS", "JavaScript"],
  category: "web",                 // web | javascript | python | ai | college | games | other
  image: "assets/images/my-project.jpg",  // Optional
  github: "https://github.com/yourusername/project",
  demo: "https://your-demo-link.com",
  featured: true,                  // Show on home page?
  status: "Completed",
  date: "2025",
  challenges: "What was hard?",
  learned: "What did you learn?",
  future: ["Future improvement 1", "Future improvement 2"]
}
```

### Adding a Skill

In `js/data.js`, add to the appropriate skills category:

```javascript
skills: {
  frontend: [
    { name: "React", level: 3 }  // level: 1-5
  ]
}
```

### Adding Education

```javascript
education: [
  {
    degree: "Your Degree",
    institution: "Your College",
    location: "City, Country",
    duration: "2023 – 2026",
    status: "Ongoing",  // or "Completed"
    description: "Brief description",
    highlights: ["Subject 1", "Subject 2"]
  }
]
```

---

## 📄 How to Add Your Resume PDF

1. Place your PDF file at:
   ```
   assets/resume/Yuvraj-Singh-Resume.pdf
   ```

2. In `js/data.js`, update:
   ```javascript
   personal: {
     resumePDF: "assets/resume/Yuvraj-Singh-Resume.pdf"
   }
   ```

The "Download Resume" button will automatically link to this file.

---

## 🖼️ How to Add Project Images

1. Save your project screenshots/images to `assets/images/`
   - Recommended size: **800×500px** or wider (16:9 ratio works well)
   - Use `.jpg` or `.webp` for better performance

2. In `js/data.js`, set the image path:
   ```javascript
   image: "assets/images/my-project.jpg"
   ```

If no image is provided, a styled emoji placeholder is shown automatically.

---

## 🎨 How to Change Theme Colors

All colors are defined as CSS variables in `css/style.css` at the top of the file:

```css
:root {
  --accent:       #6c63ff;    /* Primary accent color */
  --bg-primary:   #0a0a0f;    /* Page background */
  --bg-card:      #161622;    /* Card background */
  /* ... etc */
}

[data-theme="light"] {
  /* Light mode overrides */
}
```

To change the accent color, update `--accent`, `--accent-light`, and `--accent-dark`.

---

## 🔧 What to Edit First (Quick Start Checklist)

1. **`js/data.js`** — Personal info, email, GitHub, LinkedIn links
2. **`js/data.js`** — Add your real projects
3. **`js/data.js`** — Update skills with your actual skills
4. **`js/data.js`** — Update education with your real education
5. **`assets/resume/`** — Add your PDF resume
6. **`assets/images/`** — Add project screenshots
7. **`css/style.css`** — Change `--accent` color if desired
8. **All HTML files** — Update `<meta og:url>` with your real GitHub Pages URL

---

## 🛠️ Technology Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Semantic page structure |
| CSS3 | Styling, animations, CSS variables |
| Vanilla JavaScript | Interactivity, DOM manipulation |
| CSS Grid & Flexbox | Layouts |
| CSS Custom Properties | Design system / theming |
| IntersectionObserver API | Scroll reveal animations |
| localStorage | Theme preference persistence |
| Google Fonts (Inter + Fira Code) | Typography |

---

## 📋 Pages

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Hero, skills preview, featured projects, stats |
| About | `about.html` | Introduction, journey timeline, education, interests |
| Projects | `projects.html` | All projects with search and category filters |
| Project Detail | `project-details.html` | Individual project page (dynamic via URL param) |
| Resume | `resume.html` | Online resume with skill bars + download |
| Contact | `contact.html` | Contact form (mailto), social links |
| 404 | `404.html` | Custom error page |

---

## ⚠️ Known Limitations

- **No backend**: Contact form uses `mailto:` — requires user's email client
- **No CMS**: All content is managed by editing `js/data.js`
- **No server-side routing**: All pages are `.html` files accessed directly
- **API keys**: Never put real API keys in client-side JavaScript files

---

## 📄 License

This project is open-source. Feel free to use it as a starting point for your own portfolio.
Please give credit if you share or publish it.

---

**Built by Yuvraj Singh** — Building, learning and improving one project at a time.
