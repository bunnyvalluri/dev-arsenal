<div align="center">

# ⚡ Dev Arsenal

### 🚀 Ultimate Developer Cheatsheet & Tools Collection

[![Stars](https://img.shields.io/github/stars/bunnyvalluri/dev-arsenal?style=for-the-badge&color=yellow&logo=github)](https://github.com/bunnyvalluri/dev-arsenal/stargazers)
[![Forks](https://img.shields.io/github/forks/bunnyvalluri/dev-arsenal?style=for-the-badge&color=blue&logo=github)](https://github.com/bunnyvalluri/dev-arsenal/network)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)

> 🎯 **The only developer resource list you'll ever need.** Curated cheatsheets, tools, websites, extensions and resources for web developers and programmers — all in one place.

**⭐ If this saved you time, please star the repo! It helps others find it too.**

</div>

---

## 📌 Table of Contents

- [🌐 HTML Cheatsheet](#-html-cheatsheet)
- [🎨 CSS Cheatsheet](#-css-cheatsheet)
- [⚡ JavaScript Cheatsheet](#-javascript-cheatsheet)
- [⚛️ React Cheatsheet](#️-react-cheatsheet)
- [🐍 Python Cheatsheet](#-python-cheatsheet)
- [🗄️ Git & GitHub Cheatsheet](#️-git--github-cheatsheet)
- [🛠️ Must-Have Developer Tools](#️-must-have-developer-tools)
- [🌍 Best Websites for Developers](#-best-websites-for-developers)
- [🔌 VS Code Extensions](#-vs-code-extensions)
- [🎨 Free Design Resources](#-free-design-resources)
- [📚 Free Learning Resources](#-free-learning-resources)
- [🤖 AI Tools for Developers](#-ai-tools-for-developers)

---

## 🌐 HTML Cheatsheet

### Document Structure
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Page description">
  <title>Page Title</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- Content here -->
  <script src="script.js"></script>
</body>
</html>
```

### Semantic Elements
| Tag | Purpose |
|-----|---------|
| `<header>` | Page/section header |
| `<nav>` | Navigation links |
| `<main>` | Main content area |
| `<section>` | Thematic grouping |
| `<article>` | Independent content |
| `<aside>` | Sidebar content |
| `<footer>` | Page/section footer |
| `<figure>` | Self-contained media |
| `<details>` | Collapsible content |

### Forms
```html
<form action="/submit" method="POST">
  <input type="text" placeholder="Name" required>
  <input type="email" placeholder="Email" required>
  <input type="password" placeholder="Password" minlength="8">
  <input type="number" min="0" max="100">
  <textarea rows="4" cols="50"></textarea>
  <select>
    <option value="1">Option 1</option>
    <option value="2">Option 2</option>
  </select>
  <input type="checkbox" id="agree"> <label for="agree">I agree</label>
  <button type="submit">Submit</button>
</form>
```

---

## 🎨 CSS Cheatsheet

### Flexbox
```css
.container {
  display: flex;
  flex-direction: row | column;
  justify-content: flex-start | center | flex-end | space-between | space-around;
  align-items: stretch | center | flex-start | flex-end;
  flex-wrap: nowrap | wrap;
  gap: 16px;
}

.item {
  flex: 1;
  align-self: auto | center | flex-start | flex-end;
  order: 0;
}
```

### CSS Grid
```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  grid-template-areas:
    "header header header"
    "sidebar main main"
    "footer footer footer";
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }
```

### CSS Variables & Theming
```css
:root {
  --primary: #6c63ff;
  --secondary: #ff6b6b;
  --bg: #0a0a0a;
  --text: #ffffff;
  --border-radius: 8px;
  --shadow: 0 4px 20px rgba(0,0,0,0.3);
}

@media (prefers-color-scheme: dark) {
  :root { --bg: #0a0a0a; --text: #ffffff; }
}
```

### Animations
```css
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

.animate { animation: fadeIn 0.5s ease forwards; }

.button {
  transition: all 0.3s ease;
}
.button:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 30px rgba(108, 99, 255, 0.4);
}
```

### Glassmorphism
```css
.glass {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 16px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
}
```

### Responsive Design
```css
.container { width: 100%; padding: 0 16px; }

@media (min-width: 768px) {
  .container { max-width: 768px; margin: 0 auto; }
}

@media (min-width: 1024px) {
  .container { max-width: 1200px; }
}
```

---

## ⚡ JavaScript Cheatsheet

### Array Methods
```javascript
const arr = [1, 2, 3, 4, 5];

arr.map(x => x * 2)                    // [2, 4, 6, 8, 10]
arr.filter(x => x > 2)                 // [3, 4, 5]
arr.reduce((acc, x) => acc + x, 0)     // 15
arr.find(x => x > 3)                   // 4
arr.findIndex(x => x > 3)              // 3
arr.some(x => x > 4)                   // true
arr.every(x => x > 0)                  // true
arr.includes(3)                        // true
[...new Set(arr)]                      // remove duplicates
arr.sort((a, b) => a - b)             // sort ascending
arr.flat()                             // flatten nested arrays
```

### Object Methods
```javascript
const obj = { a: 1, b: 2, c: 3 };

Object.keys(obj)       // ['a', 'b', 'c']
Object.values(obj)     // [1, 2, 3]
Object.entries(obj)    // [['a', 1], ['b', 2], ['c', 3]]
const { a, ...rest } = obj          // destructuring + spread
const clone = structuredClone(obj); // deep clone
```

### Async / Await & Fetch
```javascript
async function fetchData(url) {
  try {
    const response = await fetch(url);
    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Fetch failed:', error);
  }
}

const postData = async (url, body) => {
  const res = await fetch(url, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(body)
  });
  return res.json();
};

const [users, posts] = await Promise.all([
  fetch('/api/users').then(r => r.json()),
  fetch('/api/posts').then(r => r.json())
]);
```

### ES6+ Features
```javascript
const { name, age = 25 } = user;
const [first, second, ...rest] = array;

const msg = `Hello, ${name}! You are ${age} years old.`;

const city = user?.address?.city ?? 'Unknown';

const merged = { ...obj1, ...obj2 };
function sum(...nums) { return nums.reduce((a, b) => a + b, 0); }
```

---

## ⚛️ React Cheatsheet

### Hooks Quick Reference
```jsx
import { useState, useEffect, useRef, useMemo, useCallback } from 'react';

const [count, setCount] = useState(0);
setCount(prev => prev + 1);

useEffect(() => {
  // on mount
  return () => { /* cleanup */ };
}, []);

useEffect(() => {
  // runs when dependency changes
}, [dependency]);

const inputRef = useRef(null);
inputRef.current.focus();

const memoVal = useMemo(() => computeExpensive(a, b), [a, b]);
const memoFn = useCallback(() => doSomething(id), [id]);
```

### Custom useFetch Hook
```jsx
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(data => { setData(data); setLoading(false); })
      .catch(err => { setError(err); setLoading(false); });
  }, [url]);

  return { data, loading, error };
}

const { data, loading, error } = useFetch('/api/users');
```

---

## 🐍 Python Cheatsheet

### List Comprehensions
```python
squares = [x**2 for x in range(10)]
evens = [x for x in range(20) if x % 2 == 0]
matrix = [[i * j for j in range(5)] for i in range(5)]
word_lengths = {word: len(word) for word in ['hello', 'world']}
```

### Useful Built-ins
```python
for i, val in enumerate(['a', 'b', 'c']):
    print(i, val)

for name, score in zip(names, scores):
    print(f"{name}: {score}")

doubled = list(map(lambda x: x * 2, numbers))
evens = list(filter(lambda x: x % 2 == 0, numbers))
students = sorted(students, key=lambda s: s['grade'], reverse=True)

any(x > 0 for x in nums)
all(x > 0 for x in nums)
```

### File & JSON Handling
```python
with open('file.txt', 'r') as f:
    content = f.read()

import json
with open('data.json', 'r') as f:
    data = json.load(f)

with open('data.json', 'w') as f:
    json.dump(data, f, indent=2)
```

---

## 🗄️ Git & GitHub Cheatsheet

```bash
# Setup
git config --global user.name "Your Name"
git config --global user.email "email@example.com"

# Stage & Commit
git add .
git commit -m "feat: add login page"
git commit --amend

# Branch
git checkout -b feature/my-feature
git merge feature/my-feature
git rebase main

# Remote
git push origin main
git pull origin main
git fetch --all

# Undo
git restore <file>
git reset HEAD~1
git reset --hard HEAD~1
git stash && git stash pop

# Useful
git log --oneline --graph
git diff
git status
```

### Conventional Commits
```
feat:     new feature
fix:      bug fix
docs:     documentation
style:    formatting
refactor: code restructuring
test:     adding tests
chore:    maintenance
perf:     performance
```

---

## 🛠️ Must-Have Developer Tools

| Category | Tool | Link |
|----------|------|------|
| Editor | VS Code | [code.visualstudio.com](https://code.visualstudio.com) |
| Editor | Cursor | [cursor.sh](https://cursor.sh) |
| API Testing | Postman | [postman.com](https://postman.com) |
| API Testing | Hoppscotch | [hoppscotch.io](https://hoppscotch.io) |
| Database | TablePlus | [tableplus.com](https://tableplus.com) |
| Database | DBeaver | [dbeaver.io](https://dbeaver.io) |
| Terminal | Warp | [warp.dev](https://warp.dev) |
| Diagrams | Excalidraw | [excalidraw.com](https://excalidraw.com) |

---

## 🌍 Best Websites for Developers

### Learning
- [MDN Web Docs](https://developer.mozilla.org) — Web reference bible
- [JavaScript.info](https://javascript.info) — Best JS tutorial
- [CSS-Tricks](https://css-tricks.com) — CSS deep dives
- [freeCodeCamp](https://freecodecamp.org) — Free full courses
- [The Odin Project](https://theodinproject.com) — Full stack curriculum
- [Roadmap.sh](https://roadmap.sh) — Learning roadmaps

### Tools
- [Ray.so](https://ray.so) — Beautiful code screenshots
- [Carbon](https://carbon.now.sh) — Code to image
- [RegExr](https://regexr.com) — Regex testing
- [Can I Use](https://caniuse.com) — Browser compatibility
- [Bundlephobia](https://bundlephobia.com) — npm package size
- [TinyPNG](https://tinypng.com) — Image compression

---

## 🔌 VS Code Extensions

```
Prettier - Code formatter
ESLint
GitLens
Auto Rename Tag
Path Intellisense
Error Lens
Thunder Client
GitHub Copilot
Live Share
Todo Tree
WakaTime
```

### Best Themes
```
One Dark Pro | Dracula | Catppuccin | Tokyo Night | Night Owl
```

---

## 🎨 Free Design Resources

| Resource | What You Get |
|----------|-------------|
| [Heroicons](https://heroicons.com) | SVG icons |
| [Lucide](https://lucide.dev) | Beautiful icons |
| [Lottiefiles](https://lottiefiles.com) | Animated SVGs |
| [Undraw](https://undraw.co) | Free illustrations |
| [Haikei](https://haikei.app) | Wave/blob generators |
| [Coolors](https://coolors.co) | Color palettes |
| [Google Fonts](https://fonts.google.com) | Free fonts |
| [CSS Gradient](https://cssgradient.io) | Gradient generator |

---

## 📚 Free Learning Resources

### YouTube Channels
- [Traversy Media](https://youtube.com/@TraversyMedia) — Web dev tutorials
- [Fireship](https://youtube.com/@Fireship) — Quick, quality content
- [Kevin Powell](https://youtube.com/@KevinPowell) — CSS mastery
- [Jack Herrington](https://youtube.com/@jherr) — React & frontend

### Free Courses
- [Harvard CS50](https://cs50.harvard.edu) — Best intro to CS
- [Full Stack Open](https://fullstackopen.com) — React full stack
- [Scrimba](https://scrimba.com) — Interactive coding

---

## 🤖 AI Tools for Developers

| Tool | Use Case |
|------|----------|
| [GitHub Copilot](https://copilot.github.com) | Code completion |
| [Cursor](https://cursor.sh) | AI code editor |
| [v0.dev](https://v0.dev) | UI generation |
| [ChatGPT](https://chat.openai.com) | Coding help |
| [Claude](https://claude.ai) | Code explanation |
| [Agent QA](https://github.com/vostride/agent-qa) | Natural-language web and mobile QA |
| [Phind](https://phind.com) | Dev-focused search |
| [Codeium](https://codeium.com) | Free Copilot alternative |

---

## 🤝 Contributing

1. Fork this repo
2. `git checkout -b feat/add-resource`
3. `git commit -m 'feat: add awesome resource'`
4. `git push origin feat/add-resource`
5. Open a Pull Request

---

## ⭐ Show Your Support

If this helped you:
- ⭐ **Star this repo** (it takes 2 seconds!)
- 🍴 **Fork it** and customize for yourself
- 📢 **Share it** with developer friends
- 🐦 **Tweet about it** with `#DevArsenal`

---

<div align="center">

Made with ❤️ by [bunnyvalluri](https://github.com/bunnyvalluri)

**[⬆ Back to Top](#-dev-arsenal)**

</div>
