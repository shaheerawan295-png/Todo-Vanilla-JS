# ✅ Todo App — Vanilla JavaScript

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![localStorage](https://img.shields.io/badge/localStorage-4A90D9?style=for-the-badge&logo=databricks&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)

> A lightweight, dependency-free Todo application built with plain HTML, CSS, and JavaScript — featuring persistent browser storage, instant task management, and a clean single-file architecture.

---

## 📖 About the Project

**Todo via JavaScript** is a minimal yet fully functional task management application built entirely within a single HTML file. It leverages the browser's native `localStorage` API to persist tasks across sessions — no backend, no database, no frameworks required.

This project is an ideal reference for developers learning DOM manipulation, event-driven programming, and browser storage APIs through a practical, real-world use case.

---

## ✨ Key Features

- ➕ **Add Tasks** — Instantly create new todo items via input field
- ✅ **Complete Tasks** — Mark tasks as done with a single click
- 🗑️ **Remove Tasks** — Delete individual tasks cleanly
- 💾 **Persistent Storage** — Tasks survive page refresh via `localStorage`
- 📦 **Single File Architecture** — Entire app lives in one `index.html`
- ⚡ **Zero Dependencies** — No npm, no frameworks, no build step required

---

## 🛠️ Built With

| Technology | Purpose |
|---|---|
| **HTML5** | App structure and semantic markup |
| **CSS3** | Styling, layout, and visual feedback |
| **Vanilla JavaScript (ES6+)** | DOM manipulation and app logic |
| **localStorage API** | Client-side task persistence |

---

## 🚀 Getting Started

### Prerequisites

- Any modern web browser (Chrome, Firefox, Edge, Safari)
- No installation, no package manager, no build tools required

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/your-username/TODO-VANILLA-JS.git
cd TODO-VANILLA-JS
```

2. **Open directly in your browser**

```bash
open index.html
```

3. **Or serve via local development server**

```bash
# Using Python 3 (works on Windows PowerShell & macOS/Linux)
python -m http.server 8000

# Then visit in your browser
http://localhost:8000
```

---

## 🎯 Usage

| Action | How To |
|---|---|
| **Add a task** | Type in the input field and press `Enter` or click Add |
| **Complete a task** | Click the checkbox or task text to toggle done state |
| **Delete a task** | Click the remove/delete button next to the task |
| **Persistence** | Tasks are auto-saved — refreshing the page keeps all data |

---

## 📁 Project Structure

```
TODO-VANILLA-JS/
│
├── index.html       # Complete app — HTML structure, CSS styles, JS logic
└── README.md        # Project documentation
```

### Architecture Inside `index.html`

```
index.html
├── <head>           # Meta tags, title, embedded CSS styles
├── <body>           # Input field, todo list container, UI elements
└── <script>         # App logic — CRUD operations, localStorage, DOM events
    ├── loadTasks()       # Read and render tasks from localStorage
    ├── saveTasks()       # Write current task state to localStorage
    ├── addTask()         # Create and append new todo item
    ├── toggleTask()      # Mark task complete / incomplete
    └── deleteTask()      # Remove task from DOM and storage
```

---

## 🛣️ Roadmap

- [ ] Add **task edit** functionality inline
- [ ] Implement **filter tabs** — All / Active / Completed
- [ ] Add **due date** support per task
- [ ] Implement **drag-and-drop** task reordering
- [ ] Add **dark / light theme** toggle
- [ ] Export tasks as **JSON or CSV**
- [ ] Add **task categories / labels**
- [ ] Deploy via **GitHub Pages** for public access

---

## 🤝 Contributing

Contributions and improvements are welcome!

1. **Fork** the repository
2. **Clone** your fork:
   ```bash
   git clone https://github.com/your-username/TODO-VANILLA-JS.git
   ```
3. **Create a feature branch:**
   ```bash
   git checkout -b feat/your-feature-name
   ```
4. **Commit your changes:**
   ```bash
   git commit -m "feat: describe your change"
   ```
5. **Push and open a Pull Request:**
   ```bash
   git push origin feat/your-feature-name
   ```

Please keep the single-file architecture intact and avoid introducing external dependencies.

---

## 📄 License & Acknowledgments

Distributed under the **MIT License** — free to use, modify, and distribute.
See [LICENSE](https://opensource.org/licenses/MIT) for full details.

**Acknowledgments:**
- Built as a practical vanilla JavaScript portfolio project
- Inspired by the classic TodoMVC challenge
- Uses the native [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)

---

<div align="center">

⭐ **Found this useful? Drop a star and share it!** ⭐

</div>