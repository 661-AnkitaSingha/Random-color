# 🎨 Random Paper Color Change

A lightweight, interactive web app that dynamically creates colored paper elements with randomized background colors — right in your browser.

🔗 **Live Demo:** [https://661-ankitasingha.github.io/Random-color/](https://661-ankitasingha.github.io/Random-color/)

---

## ✨ Features

- **Dynamic Element Creation** — Click a button to generate new paper elements on the fly
- **Random Color Generation** — Each element is assigned a unique, randomly generated background color
- **Minimal & Clean UI** — Simple interface focused on the core interaction
- **No Dependencies** — Pure HTML, CSS, and JavaScript; no frameworks or libraries required

---

## 🚀 Getting Started

### Prerequisites

All you need is a modern web browser. No installs, no build tools.

### Running Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/661-ankitasingha/Random-color.git
   ```

2. **Navigate into the project folder**
   ```bash
   cd Random-color
   ```

3. **Open `index.html` in your browser**
   ```bash
   open index.html
   # or just double-click the file in your file explorer
   ```

---

## 🛠️ How It Works

1. Click the **"Create Element"** button
2. A new paper-style `div` is created and appended to the page
3. A random hex color is generated and applied as the element's background
4. Repeat for a satisfying rainbow of paper tiles!

**Core logic (simplified):**
```javascript
function getRandomColor() {
  return '#' + Math.floor(Math.random() * 16777215).toString(16).padStart(6, '0');
}

function createElement() {
  const paper = document.createElement('div');
  paper.classList.add('paper');
  paper.style.backgroundColor = getRandomColor();
  document.body.appendChild(paper);
}
```

---

## 📁 Project Structure

```
Random-color/
├── index.html      # Main HTML file
├── style.css       # Styling for paper elements and layout
└── script.js       # Random color logic and DOM manipulation
```

---

## 🤝 Contributing

Contributions, ideas, and improvements are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👩‍💻 Author

**Ankita Singha**
- GitHub: [@661-ankitasingha](https://github.com/661-ankitasingha)
