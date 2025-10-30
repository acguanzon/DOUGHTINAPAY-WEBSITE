# 🥖 doughtinapay — Freshly Baked Daily

Delicious artisan bakery landing site featuring a smooth, CSS-only carousel, a stylish glassy navbar, and a neat shopping cart icon. Built for clarity, beauty, and performance.

## ✨ Features
- 🧁 CSS-only auto carousel (no JS) with buttery-smooth timing
- 🍞 Responsive, uniform images (no black bars)
- 🍯 Elegant captions with soft blur and glow
- 🍪 Modern navbar with animated links and cart badge
- 🥐 Clean, accessible HTML + Bootstrap CSS

## 📁 Project Structure
```
.
├── assets/
│   ├── bakery.jpg
│   ├── baguette.jpg
│   ├── cinnamon-rolls.jpg
│   ├── croissants.jpg
│   ├── muffins.jpg
│   └── whole-wheat.jpg
├── index.html
└── styles.css
```

## 🚀 Getting Started
1) Open locally
```
# Windows
start index.html
```
2) Or serve with any static server
```
# Node
npx serve .
```

## 🧭 Navigation
- Home, Our Breads, Pastries, About, Contact in the top navbar
- Shopping cart icon with badge on the right

## 🧑‍🍳 Customizing
- Hero background: edit `styles.css` → `.hero-section` to point to `assets/bakery.jpg`
- Carousel timing: edit `@keyframes carousel-slide-6` in `styles.css`
- Colors and brand palette: see CSS `:root` variables

## 📝 Commit Message Emojis
Use these emojis to keep history tidy and fun:
- ✨ feat: add new feature
- 🐛 fix: bug fix
- 🎨 style: UI/UX or styling change
- ♻️ refactor: code refactor
- 🧹 chore: maintenance, configs, deps
- 📝 docs: documentation updates
- 🚀 perf: performance improvements
- ✅ test: add or update tests

Examples:
```
git commit -m "✨ feat: add shopping cart icon to navbar"
git commit -m "🎨 style: refine carousel caption with blur and glow"
git commit -m "🐛 fix: prevent carousel splitting by aligning widths"
```

## 🤝 Contributing
Please read CONTRIBUTING for workflow and emoji legend. PRs welcome!

## 📜 License
MIT (or your preferred license)
