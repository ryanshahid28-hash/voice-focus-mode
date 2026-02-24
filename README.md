# 🎯 Voice-Controlled Focus Mode

> A distraction-free, Pomodoro-style productivity web application with **5 interaction modes** — keyboard, mouse, touch, voice, and visual — built with semantic HTML5, CSS3, and Vanilla JavaScript.

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Features](#features)
3. [Technology Stack](#technology-stack)
4. [Architecture & Code Structure](#architecture--code-structure)
5. [Design System](#design-system)
6. [Interaction Modes](#interaction-modes)
7. [Voice Commands Reference](#voice-commands-reference)
8. [Accessibility (a11y)](#accessibility-a11y)
9. [How to Run](#how-to-run)
10. [Browser Compatibility](#browser-compatibility)
11. [File Structure](#file-structure)
12. [Screenshots](#screenshots)
13. [Known Limitations](#known-limitations)
14. [Future Enhancements](#future-enhancements)
15. [License](#license)

---

## Project Overview

**Voice-Controlled Focus Mode** is a single-page web application designed to help users enter deep focus using the Pomodoro technique (25-minute focus sessions). The app features a clean, minimal interface centered around three core sections — **Timer**, **Task**, and **Controls** — and supports five distinct interaction paradigms to accommodate all users, including those with accessibility needs.

### Key Goals

- **Distraction-free environment**: Minimal UI with generous whitespace and soft modern colors
- **Multi-modal interaction**: Keyboard, mouse, touch, voice, and visual feedback
- **Accessibility-first**: WCAG-compliant contrast, ARIA attributes, screen reader support
- **Zero dependencies**: No frameworks, no build tools — just open and use

---

## Features

### ⏱ Focus Timer
- Default **25:00** countdown timer (Pomodoro standard)
- **Start**, **Pause**, and **Reset** functionality
- Animated **SVG circular progress ring** with glow effect
- Dynamic status labels: *Ready* → *Focusing* → *Paused* → *Done!*
- Completion celebration notification

### 📝 Task Bubble
- Input field to add a single active focus task
- **Task bubble** with animated entrance/exit
- Mark task as **completed** (visual strikethrough)
- **Remove** task to clear and start fresh
- Voice-populated tasks via speech recognition

### 🌗 Theme Toggle
- **Light Mode**: Warm off-white background, white card, soft borders
- **Dark Mode**: True dark surfaces with elevated card, maintained contrast
- Smooth CSS transitions between themes
- Theme preference persisted in `localStorage`

### 🔔 Visual Feedback
- **Toast notifications** for every user action (animated in/out)
- **Live voice transcript** banner during speech recognition
- **Micro-animations**: hover lifts, press scales, focus rings, shimmer borders
- **Icon swaps** for play/pause and sun/moon states

---

## Technology Stack

| Layer        | Technology                                           |
|-------------|------------------------------------------------------|
| **Markup**   | HTML5 (semantic elements)                            |
| **Styling**  | CSS3 (custom properties, animations, media queries)  |
| **Logic**    | Vanilla JavaScript (ES6+, IIFE pattern)              |
| **Voice**    | Web Speech API (`SpeechRecognition`)                 |
| **Fonts**    | Google Fonts — [Inter](https://fonts.google.com/specimen/Inter) (400–800) |
| **Storage**  | `localStorage` (theme persistence)                   |
| **Build**    | None — zero-dependency, single-file solution         |

---

## Architecture & Code Structure

The application follows a **single-file architecture** with clearly separated concerns:

```
index.html
├── <head>
│   ├── Meta tags (SEO, viewport, charset)
│   ├── Google Fonts preconnect + import
│   └── <style> — Complete CSS design system
│
├── <body>
│   ├── Skip navigation link
│   ├── Screen reader live region (#sr-announcer)
│   ├── Voice transcript banner (#voiceTranscript)
│   ├── Toast notification container (#toastContainer)
│   └── <main> — Focus Card
│       ├── Header (title + mic/theme buttons)
│       ├── Timer Section (SVG ring + controls)
│       ├── Task Section (input + bubble)
│       └── Keyboard hints
│
└── <script> — Application logic (IIFE)
    ├── DOM References
    ├── Constants & State
    ├── Helper Functions (pad, formatTime, announce, showToast)
    ├── Progress Ring Renderer
    ├── Timer Logic (start, pause, reset, toggle)
    ├── Task Logic (set, complete, remove, submit)
    ├── Theme Logic (get, set, apply, toggle)
    ├── Voice Logic (init, start, stop, toggle, handleCommand)
    └── Event Listeners (click, keydown, input)
```

### JavaScript Module Pattern

All JavaScript is wrapped in an **IIFE (Immediately Invoked Function Expression)** to avoid polluting the global scope:

```javascript
(function () {
  'use strict';
  // All application logic encapsulated here
})();
```

### State Management

The application uses simple module-scoped variables for state:

```javascript
let secondsLeft  = TOTAL_SECONDS;  // Remaining seconds (countdown)
let timerInterval = null;           // setInterval reference
let isRunning     = false;          // Timer running state
let activeTask    = '';             // Current task text
let taskCompleted = false;          // Task completion flag
```

---

## Design System

### CSS Custom Properties (Design Tokens)

The entire visual system is driven by CSS custom properties, enabling instant theme switching:

#### Shared Tokens
| Token              | Value            | Usage                    |
|-------------------|------------------|--------------------------|
| `--font-family`    | Inter, system    | All typography           |
| `--radius-sm`      | 10px             | Small elements           |
| `--radius-md`      | 16px             | Medium elements          |
| `--radius-lg`      | 24px             | Large elements           |
| `--radius-xl`      | 32px             | Card container           |
| `--radius-full`    | 9999px           | Pill-shaped buttons      |
| `--transition-fast`| 180ms            | Hover/press states       |
| `--transition-base`| 300ms            | Theme transitions        |

#### Light Theme Colors
| Token              | Value                      | Usage                 |
|-------------------|----------------------------|-----------------------|
| `--bg-primary`     | `#f4f1ee`                  | Page background       |
| `--bg-card`        | `#ffffff`                  | Card surface          |
| `--accent`         | `#e8643a`                  | Primary actions       |
| `--text-primary`   | `#1a1a1a`                  | Headings, body text   |
| `--text-secondary` | `#6b6560`                  | Supporting text       |
| `--success`        | `#2d9d6a`                  | Completion states     |

#### Dark Theme Colors
| Token              | Value                      | Usage                 |
|-------------------|----------------------------|-----------------------|
| `--bg-primary`     | `#121212`                  | Page background       |
| `--bg-card`        | `#1e1e1e`                  | Card surface          |
| `--accent`         | `#ff7b54`                  | Primary actions       |
| `--text-primary`   | `#ececec`                  | Headings, body text   |
| `--text-secondary` | `#a0a0a0`                  | Supporting text       |
| `--success`        | `#3dd68c`                  | Completion states     |

### Typography

- **Font family**: Inter (Google Fonts) with system font fallbacks
- **Timer display**: 3.2rem / 800 weight / tabular-nums for stable digit widths
- **Headings**: 1.15rem / 700 weight / tight letter-spacing (-0.02em)
- **Body text**: 0.95rem / 500 weight
- **Labels**: 0.78rem / 600 weight / uppercase / wide letter-spacing (0.08em)

### Animations

| Animation    | Duration | Easing       | Purpose                        |
|-------------|----------|--------------|--------------------------------|
| `shimmer`    | 3s       | ease         | Top border gradient animation  |
| `micPulse`   | 1.2s     | ease-in-out  | Pulsing mic indicator          |
| `bubbleIn`   | 0.35s    | ease         | Task bubble entrance           |
| `toastIn`    | 0.35s    | ease         | Toast notification entrance    |
| `toastOut`   | 0.35s    | ease         | Toast notification exit        |
| `dotBlink`   | 1s       | ease         | Voice transcript activity dot  |

---

## Interaction Modes

### 1. ⌨️ Keyboard

| Key       | Action                      | Context              |
|-----------|----------------------------|----------------------|
| `Space`   | Start / Pause timer         | When not in input    |
| `R`       | Reset timer to 25:00        | When not in input    |
| `Enter`   | Submit task from input      | When input focused   |
| `Tab`     | Navigate between elements   | Global               |

**Focus states**: All interactive elements have visible `:focus-visible` ring outlines using `box-shadow: 0 0 0 3px var(--ring-focus)`.

> **Note**: Keyboard shortcuts are disabled when the task input field is focused to prevent conflicts with typing.

### 2. 🖱 Mouse

- **Click** events on all buttons and interactive elements
- **Hover states**: Subtle lift (`translateY(-1px)`) with enhanced shadows
- **Active/Press states**: Scale down (`scale(0.94–0.96)`) for tactile feedback
- **Cursor**: `pointer` on all interactive elements

### 3. 👆 Touch

- **Minimum tap targets**: 40×40px for icon buttons, generous padding on action buttons
- **No tap highlight**: `-webkit-tap-highlight-color: transparent` for clean touch feedback
- **Touch-friendly spacing**: 12px gaps between controls
- **Mobile-first CSS**: Responsive breakpoints adapt layout for touch devices

### 4. 🎤 Voice (Web Speech API)

The application uses the **Web Speech API** (`SpeechRecognition` / `webkitSpeechRecognition`) for hands-free voice control.

#### How to Use
1. Click the **microphone** icon button in the header
2. Grant microphone permission when prompted
3. Speak one of the [supported commands](#voice-commands-reference)
4. The **live transcript banner** shows what's being heard
5. Click the mic button again to stop listening

#### Technical Details
- **Language**: `en-US`
- **Mode**: Continuous recognition with interim results
- **Auto-restart**: Recognition automatically restarts if it stops while voice mode is active
- **Error handling**: Graceful degradation for denied permissions, unsupported browsers, and unrecognized commands

### 5. 👁 Visual

- **Toast notifications**: Appear at the bottom center for every action, auto-dismiss after 2.6 seconds
- **Progress ring**: Animated SVG circle with glow effect, updates every second
- **Status labels**: Dynamic text updates (*Ready*, *Focusing*, *Paused*, *Done!*)
- **Icon transitions**: Play ↔ Pause, Sun ↔ Moon swaps
- **Animated shimmer**: Gradient animation on the card's top border
- **Task bubble animation**: Slide-up entrance with scale and opacity

---

## Voice Commands Reference

| Command                     | Action                                           |
|----------------------------|--------------------------------------------------|
| `"Start focus"`             | Starts the countdown timer                       |
| `"Start timer"`            | Starts the countdown timer (alias)               |
| `"Pause timer"`            | Pauses the running timer                         |
| `"Pause focus"`            | Pauses the running timer (alias)                 |
| `"Reset timer"`            | Resets timer back to 25:00                       |
| `"Reset focus"`            | Resets timer back to 25:00 (alias)               |
| `"Add task [your task]"`   | Sets the spoken text as the active task           |
| `"Complete task"`          | Marks the current task as completed              |
| `"Finish task"`            | Marks the current task as completed (alias)      |
| `"Remove task"`            | Clears the active task                           |
| `"Clear task"`             | Clears the active task (alias)                   |
| `"Delete task"`            | Clears the active task (alias)                   |
| `"Enable dark mode"`       | Switches to dark theme                           |
| `"Dark mode"`              | Switches to dark theme (alias)                   |
| `"Enable light mode"`      | Switches to light theme                          |
| `"Light mode"`             | Switches to light theme (alias)                  |

> **Tip**: Commands are case-insensitive and punctuation is stripped before matching.

---

## Accessibility (a11y)

### Semantic HTML5
- `<main>` for primary content landmark
- `<header>` for the application header
- `<section>` elements with `aria-label` for Timer and Task regions
- Proper heading hierarchy (`<h1>` for app title)

### ARIA Attributes
| Element              | ARIA Attribute                         | Purpose                              |
|---------------------|----------------------------------------|--------------------------------------|
| Skip link            | Standard anchor                       | Bypass navigation for keyboard users |
| `#sr-announcer`      | `aria-live="assertive"`, `role="status"` | Screen reader announcements       |
| Timer display        | `aria-live="off"`                     | Prevents constant SR interruptions   |
| Task bubble          | `role="status"`, `aria-label`         | Task state announcements             |
| All buttons          | `aria-label`                          | Descriptive button purposes          |
| Voice transcript     | `aria-hidden="true"`                  | Hidden from SR (visual-only)         |
| Keyboard hints       | `aria-hidden="true"`                  | Decorative, not for SR               |

### Screen Reader Support
- **Live region** (`#sr-announcer`): All toast messages are duplicated to this assertive live region, ensuring screen reader users hear every notification
- **Dynamic ARIA labels**: Button labels update based on state (e.g., "Start timer" ↔ "Pause timer", "Switch to dark mode" ↔ "Switch to light mode")

### Color Contrast
- Light mode: `#1a1a1a` on `#ffffff` — contrast ratio **≥ 15:1** ✅
- Dark mode: `#ececec` on `#1e1e1e` — contrast ratio **≥ 13:1** ✅
- Accent on background: Both themes maintain WCAG AA compliance for large text

### Keyboard Navigation
- All interactive elements are natively focusable (`<button>`, `<input>`)
- Visible focus rings using `box-shadow` (not outline, for consistent rendering)
- Skip navigation link for jumping to main content
- No keyboard traps

---

## How to Run

### Prerequisites
- A modern web browser (Chrome, Firefox, Edge, Safari)
- No server, build tools, or dependencies required

### Steps

1. **Open the file** — Simply double-click `index.html` or open it in your browser:

   ```
   file:///path/to/HCI/index.html
   ```

2. **Or serve locally** (optional, for full Web Speech API support):

   ```bash
   # Using Python
   python -m http.server 8000

   # Using Node.js
   npx serve .

   # Using PHP
   php -S localhost:8000
   ```

   Then navigate to `http://localhost:8000`

3. **Use the app**:
   - Press **Start** or hit `Space` to begin the 25-minute focus session
   - Type a task and press `Enter` or click **+** to set your focus task
   - Click the **🎤 mic** to enable voice commands
   - Click the **☀️/🌙** icon to toggle themes

> **Note**: Voice control requires microphone permission and works best in Google Chrome. Some browsers may require HTTPS for the Web Speech API.

---

## Browser Compatibility

| Browser            | Timer | Task | Theme | Voice | Keyboard |
|-------------------|-------|------|-------|-------|----------|
| Chrome 90+         | ✅    | ✅   | ✅    | ✅    | ✅       |
| Edge 90+           | ✅    | ✅   | ✅    | ✅    | ✅       |
| Firefox 100+       | ✅    | ✅   | ✅    | ⚠️*   | ✅       |
| Safari 15+         | ✅    | ✅   | ✅    | ⚠️*   | ✅       |
| Mobile Chrome      | ✅    | ✅   | ✅    | ✅    | ✅       |
| Mobile Safari      | ✅    | ✅   | ✅    | ⚠️*   | ✅       |

> *⚠️ Web Speech API has limited or experimental support in Firefox and Safari. The app gracefully degrades — all other features continue to work, and a toast notification informs the user if voice is unavailable.*

---

## File Structure

```
HCI/
├── index.html          # Complete application (HTML + CSS + JS)
└── README.md           # This documentation file
```

### Code Statistics

| Section     | Approximate Lines | Description                           |
|------------|-------------------|---------------------------------------|
| HTML        | ~100              | Semantic markup, ARIA attributes      |
| CSS         | ~280              | Design system, themes, animations     |
| JavaScript  | ~220              | Timer, task, theme, voice, events     |
| **Total**   | **~600**          | Single-file application               |

---

## Screenshots

### Light Mode
The application renders a centered white card on a warm off-white background with an orange accent color for the timer progress ring and primary buttons.

### Dark Mode
Switching themes reveals a dark surface hierarchy with elevated card, maintained readability, and a brighter warm orange accent for visibility.

> *Open `index.html` in a browser to see the live application.*

---

## Known Limitations

1. **Voice API Browser Support**: Web Speech API is best supported in Chromium-based browsers. Firefox and Safari have limited or experimental support.
2. **Single Task Only**: The task system supports one active task at a time by design (focus-oriented).
3. **No Persistence of Timer State**: Refreshing the page resets the timer. Only the theme preference is persisted.
4. **Voice Recognition Language**: Currently hardcoded to `en-US`. Multilingual support would require configuration.
5. **No Audio Notifications**: The timer completion relies on visual toast only (no audio alarm).

---

## Future Enhancements

- [ ] **Audio alarm** on timer completion (with optional chime sound)
- [ ] **Custom timer durations** (15, 25, 45, 60 minutes)
- [ ] **Session history** — Track completed Pomodoro sessions with `localStorage`
- [ ] **Multiple tasks** — Task queue with drag-and-drop reordering
- [ ] **Break timer** — Automatic 5-minute break after each focus session
- [ ] **Statistics dashboard** — Weekly/monthly focus analytics
- [ ] **PWA support** — Service worker for offline usage + install prompt
- [ ] **Multilingual voice** — Support for multiple speech recognition languages
- [ ] **Sound customization** — Ambient sounds (rain, cafe, white noise) during focus

---

## License

This project is created for **HCI (Human-Computer Interaction)** coursework. Free to use and modify for educational purposes.

---

<p align="center">
  Built with ❤️ using HTML, CSS & Vanilla JavaScript<br>
  <em>No frameworks. No dependencies. Just focus.</em>
</p>
