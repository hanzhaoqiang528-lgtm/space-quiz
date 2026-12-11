# Copilot instructions

## Project shape

- The app is a self-contained, dependency-free space quiz in `index.html`. Keep its HTML, CSS, question data, and JavaScript together; it runs directly from a local file.
- The script owns quiz state (`current`, `score`, and `answered`). `renderQuestion` updates the display, `selectAnswer` handles feedback and scoring, and `finishQuiz` presents the result.
- Each entry in `questions` has a category, question, four answers, a zero-based `correct` index, and a fact shown after answering.

## Commands

- There are no configured build, lint, or automated test commands. Run the app by opening `index.html` in a browser.
- For a manual smoke test, answer questions to check score and feedback, advance through all ten, verify results, and try restarting.

## Conventions

- Keep the app offline and avoid external libraries, fonts, assets, or server requirements.
- Use the existing element IDs as JavaScript hooks. Insert question and answer content with `textContent` rather than interpolating it into HTML.
- Preserve native button controls and keyboard focus management: focus the new question after advancing and the result heading at completion.
- Preserve accessible progress and feedback announcements, visible focus styling, and reduced-motion handling.
- Use the existing CSS custom properties for colors and keep both `prefers-color-scheme` themes in sync when changing the interface.
