# Mini Vault separated source files

This folder contains the source for the current Mini Vault prototype, separated by language. Open `index.html` in a browser to launch it. Keep all three files in this same folder so the stylesheet and JavaScript load correctly.

## Files

- `index.html` — HTML5 structure and page content: sign-up/login containers, dashboard shell, navigation, search controls, dialogs, and status areas. It links to `styles.css` and `app.js`.
- `styles.css` — CSS3 visual design: dark/light themes, responsive layouts, forms, dashboard tables, search suggestions, modals, buttons, and mobile breakpoints.
- `app.js` — JavaScript behavior: signup/login and demo OTP flows, password hashing, validation, item add/edit/delete, TTL, search ranking and preview, reveal timers, access logs, JSON import/export, theme and browser storage.

## Technology note

The current prototype uses HTML, CSS, and JavaScript in the browser. It does not contain Bootstrap or Python. OTP and biometrics are simulated, and prototype data is stored in the browser; do not use real passwords or private documents.
