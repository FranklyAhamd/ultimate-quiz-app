# Ultimate Quiz App

A browser-based quiz and computer-based testing (CBT) web application built with vanilla HTML, CSS, and JavaScript, using **IndexedDB** for client-side persistence.

## Features

- **Student Quiz Flow (`index.html`, `script.js`):** Captures student name, class, and configurable per-question timer duration before launching the quiz.
- **Question Management (`input-questions.html`, `input-questions.js`):** Dedicated interface for creating and managing quiz questions.
- **Admin Dashboard (`admin.html`, `admin.js`):** Administrative view for reviewing stored quiz records and scores.
- **Client-Side Storage (`db.js`):** Persists quiz scores locally in IndexedDB (`quizDB` / `scores` object store).

## Project Structure

- `index.html` / `script.js` / `styles.css` — Student registration and timed quiz runner
- `input-questions.html` / `input-questions.js` / `input-questions.css` — Question input interface
- `admin.html` / `admin.js` / `admin.css` — Admin management view
- `db.js` — IndexedDB helper module

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/FranklyAhamd/ultimate-quiz-app.git
   ```
2. Serve the project directory with a local static server (required for ES modules in `script.js`), for example:
   ```bash
   npx serve .
   ```
3. Open `index.html` in your browser.
