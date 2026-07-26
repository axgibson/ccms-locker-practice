# CCMS Locker Practice

An interactive, browser-based practice tool that teaches students the authentic sequence for opening a traditional school combination locker.

## Live site

[Open CCMS Locker Practice](https://axgibson.github.io/ccms-locker-practice/)

## Features

- Guided and independent practice modes
- Optional three-round Locker Ready Challenge with accuracy stars
- Session-only badge progress, random-code bonus runs, streaks, and best-time tracking
- Visual locker rewards and a teacher-ready mastery screen
- Default practice combination of `24–12–36`
- Random combination generator
- Authentic direction, rotation, and stopping-point validation
- Mouse, touch, keyboard, and accessible button controls
- Responsive layout for Chromebooks, laptops, tablets, and phones
- Reduced-motion and mute controls
- No login, cookies, analytics, data collection, or network requests
- All graphics, styles, and logic contained in one HTML file

## Run locally

Download `index.html` and open it in Chrome, Edge, or another modern browser. No server or internet connection is required.

## Update the practice combination

Open `index.html` and find the `LOCKER_CONFIG` object near the beginning of the script:

```js
const LOCKER_CONFIG = {
  combination: [24, 12, 36],
  minimumClearRotations: 3,
  lockerNumber: "824"
};
```

Change the three values in `combination`, keeping each number between 0 and 39.

## Publishing

GitHub Pages serves `index.html` from the repository's `main` branch. Changes committed to that branch will update the live activity.

---

Camp Creek Middle School • Locker Practice Tool
