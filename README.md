# Prompt-based Mental Health Support Chatbot – Portfolio

This is a static portfolio showcasing a prompt-first, safety-focused mental health support chatbot. It includes a landing page, project overview, ethics/privacy, and a local-only interactive demo that simulates responses.

## Quick Start

1. Open `index.html` in your browser.
2. Try the demo at `demo.html` (no backend; data stays in your browser).

## Structure

- `index.html` – Landing page
- `project.html` – Objectives, design, prompts, evaluation plan
- `demo.html` – Interactive mock chat with editable system prompt
- `ethics.html` – Ethics, privacy, accessibility, limitations
- `assets/styles.css` – Styles
- `assets/script.js` – Theme toggle, chat simulation, UX

## Deploy

- GitHub Pages
  - Commit and push this folder to a GitHub repo
  - In repo settings → Pages → Source: `main` branch `/root`
  - Site will be available at `https://<user>.github.io/<repo>/`

- Netlify / Vercel
  - Drag-and-drop this folder in the dashboard, or connect the repo

## Notes on Safety

- The demo is not a medical device and should not be used for diagnosis or treatment.
- Crisis language triggers a crisis-safe message with hotline signposts.
- No data leaves the browser in this static version.

## Customization

- Edit copy in the HTML files.
- Tweak styling in `assets/styles.css`.
- Adjust crisis keywords/logic in `assets/script.js`.


