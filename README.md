# Serene 🌿

> A minimal, distraction-free Pomodoro timer for deep focus — built with vanilla JS, GSAP animations, and zero build steps.

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen?style=for-the-badge&logo=github)](https://sarangnayak.github.io/Serene/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Vanilla JS](https://img.shields.io/badge/vanilla-js-yellow?style=for-the-badge&logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![No Build Step](https://img.shields.io/badge/build-none-success?style=for-the-badge)](https://github.com/sarangnayak/Serene)
[![GSAP](https://img.shields.io/badge/animated%20with-GSAP-88ce02?style=for-the-badge&logo=greensock)](https://gsap.com/)
[![Accessibility](https://img.shields.io/badge/a11y-WCAG%202.1%20AA-blue?style=for-the-badge&logo=accessibility)](https://www.w3.org/WAI/WCAG21/quickref/)

<p align="center">
  <img src="./preview.png" alt="Serene Pomodoro Timer — dark minimalist UI with circular progress ring, focus/break modes, and settings panel" width="800" style="border-radius: 12px; margin: 20px 0; box-shadow: 0 4px 20px rgba(0,0,0,0.15);">
</p>

---

## ✨ Features

| Category | Details |
|----------|---------|
| **Timer Modes** | Focus (25m), Short Break (5m), Long Break (15m) — all configurable |
| **Auto-Flow** | Completes focus → auto-starts break; 4 focus sessions → long break |
| **Persistence** | Settings + timer state saved to `localStorage` (survives tab close) |
| **Audio Cues** | Session start/end sounds (CDN + base64 fallback, works offline) |
| **Animations** | GSAP-powered progress ring, modal transitions, floating particles |
| **Keyboard First** | <kbd>Space</kbd>/<kbd>Enter</kbd> play-pause · <kbd>←/→</kbd> prev/next · <kbd>Esc</kbd> close modal |
| **Accessibility** | ARIA labels, focus management, 44px touch targets, `prefers-reduced-motion` |
| **Responsive** | 300px timer desktop → 250px mobile; stacks cleanly ≤480px |
| **Theming Ready** | CSS custom properties for colors, spacing, fonts — swap in 10 lines |

---

## 🚀 Quick Start

### Option 1: Open Directly (no server needed)
```bash
git clone https://github.com/sarangnayak/Serene.git
cd Serene
open index.html          # macOS
# start index.html       # Windows
# xdg-open index.html    # Linux
```

### Option 2: Local Server (recommended for audio + ES modules)
```bash
# Python 3
python3 -m http.server 8000

# Node.js (npx)
npx serve .

# PHP
php -S localhost:8000
```
Then open `http://localhost:8000`

> **Note:** A local server avoids CORS issues with GSAP/Font Awesome CDN loads and enables audio autoplay policies.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| <kbd>Space</kbd> / <kbd>Enter</kbd> | Play / Pause |
| <kbd>←</kbd> / <kbd>→</kbd> | Previous / Next mode |
| <kbd>R</kbd> | Reset timer |
| <kbd>Esc</kbd> | Close settings modal |
| <kbd>Tab</kbd> | Navigate focusable elements |

---

## ⚙️ Configuration (No Code Edits)

Open the **Settings** modal (gear icon ⚙️) to customize:

| Setting | Default | Range | Persisted |
|---------|---------|-------|-----------|
| Focus Duration | 25 min | 1–120 min | ✅ |
| Short Break | 5 min | 1–30 min | ✅ |
| Long Break | 15 min | 1–60 min | ✅ |
| Long Break Interval | 4 sessions | 1–12 | ✅ |
| Auto-start Breaks | Off | On/Off | ✅ |
| Auto-start Focus | Off | On/Off | ✅ |

All settings save to `localStorage` under key `pomodoroSettings`.

---

## 🏗️ Architecture

```
Serene/
├── index.html      # Semantic HTML5, CDN links, accessibility attributes
├── style.css       # CSS custom properties, BEM, reduced-motion, responsive
├── script.js       # PomodoroTimer class (ES6), GSAP animations, state mgmt
├── preview.png     # 800w screenshot for README/social
├── LICENSE         # MIT
└── README.md       # This file
```

### Key Design Decisions

| Concern | Approach |
|---------|----------|
| **State** | Single `PomodoroTimer` class instance; config + runtime state separated |
| **Persistence** | `localStorage` for settings + `sessionCount`; no backend |
| **Animations** | GSAP 3.12 (UMD via CDN) — progress ring, modal, entrance, particles |
| **Timing** | `requestAnimationFrame` via GSAP ticker — drift-free, pauses on tab blur |
| **Audio** | `<audio>` elements with CDN MP3 + base64 WAV fallback |
| **Particles** | 8 DOM elements, CSS animations, respects `prefers-reduced-motion` |
| **Fonts** | Google Fonts: Poppins (display) + Montserrat (UI), preconnected |

### Browser Support

| Feature | Minimum Version |
|---------|-----------------|
| ES6 Classes / `const` / `let` | Chrome 60 / Firefox 55 / Safari 12 / Edge 79 |
| `localStorage` | All above |
| Page Visibility API | All above |
| CSS Custom Properties | All above |
| `requestAnimationFrame` | All above |
| GSAP 3 UMD | Requires ES5 + `requestAnimationFrame` |

---

## 🛠️ Development

### Prerequisites
- Any static server (see Quick Start)
- Browser DevTools for debugging

### Common Customizations

**Change colors (CSS variables in `:root`):**
```css
:root {
  --focus-color: #6366f1;       /* indigo */
  --short-break-color: #10b981; /* emerald */
  --long-break-color: #f59e0b;  /* amber */
}
```

**Add a new timer mode:**
1. Add config entry in `constructor()`:
   ```js
   'deep-work': { duration: 50 * 60, color: '#8b5cf6', label: 'Deep Work' }
   ```
2. Add mode tab in `index.html`
3. Update `modes` array in `changeMode()`
4. Handle in `completeSession()` logic

**Replace audio:**
```js
// In setupAudioFallbacks()
this.elements.startSound.src = "path/to/custom-start.mp3";
this.elements.endSound.src = "path/to/custom-end.mp3";
```

**Disable particles:**
```css
/* In style.css */
.floating-particle { display: none; }
```

---

## 🧪 Testing (Manual Checklist)

- [ ] Timer counts down accurately (±1s over 25min)
- [ ] Pause/resume preserves remaining time
- [ ] Mode switch resets to mode's default duration
- [ ] Session counter increments on focus completion
- [ ] Long break triggers every N focus sessions
- [ ] Settings persist after reload
- [ ] Audio plays on start/end (allow autoplay)
- [ ] Keyboard shortcuts work in all modes
- [ ] Modal traps focus, closes on Esc/backdrop
- [ ] Responsive: 375px, 768px, 1440px viewports
- [ ] Reduced motion: particles static, transitions instant
- [ ] Offline: base64 audio fallback works

> No automated test suite yet — contributions welcome (Jest + Playwright recommended).

---

## 🤝 Contributing

### Quick Contribution Flow
```bash
# 1. Fork & clone
git clone https://github.com/YOUR_USERNAME/Serene.git
cd Serene

# 2. Create branch
git checkout -b feat/your-feature

# 3. Make changes (follow existing code style)

# 4. Test manually (see checklist above)

# 5. Commit (Conventional Commits)
git commit -m "feat: add session history export"

# 6. Push & open PR
git push origin feat/your-feature
```

### Code Style
- **ES6+** — classes, arrow functions, `const`/`let`, template literals
- **BEM** CSS — `.block__element--modifier`
- **No linting configured** — match existing formatting (2-space indent, single quotes)
- **Accessibility first** — every interactive element needs ARIA label/role

### Ideas for Contributors
- 📊 Session history / statistics view
- 🌙 Dark/light theme toggle (CSS vars ready)
- 📱 PWA: service worker + manifest + offline support
- 🔔 Browser notifications API (permission-based)
- 🎵 Custom sound upload (FileReader + blob URL)
- 📤 Export/import settings JSON
- 🌐 i18n (current strings are inline)

---

## 📄 License

MIT © [Sarang Nayak](https://github.com/sarangnayak)

See [LICENSE](LICENSE) for full text.

---

## 🎨 Design Philosophy

> "Perfection is achieved, not when there is nothing more to add, but when there is nothing left to take away."
> — Antoine de Saint-Exupéry

Serene embodies **intentional minimalism**:
- **No frameworks** — every byte is purposeful
- **No tracking** — your focus data never leaves your browser
- **No bloat** — ~30KB total (HTML + CSS + JS), loads in <100ms
- **Accessible by default** — not an afterthought

Built for developers, students, and anyone who values deep work.

---

## 🔗 Links

- **Live Demo:** https://sarangnayak.github.io/Serene/
- **Issues:** https://github.com/sarangnayak/Serene/issues
- **Author:** [GitHub](https://github.com/sarangnayak) · [LinkedIn](https://www.linkedin.com/in/nayaksarang/) · [Hashnode](https://hashnode.com/@sarangnayakbala) · [Dev.to](https://dev.to/sarangnayakbala)