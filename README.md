# Chronicles of Skyrim — Graphic Novel Character Creator

A single-page web app for creating Elder Scrolls–style heroes for a graphic novel and comparing the whole cast side by side.

## Features

- **Character Forge**: name, gender, build, age, 10 Elder Scrolls races, 8 class archetypes, weapon, armor, top skills and a distinctive visual feature
- **AI Comic Bio**: generates a tagline, catchphrase, signature move, quirk and backstory with the Gemini API, or builds one offline if the API isn't available
- **Full-Body Portrait**: generates head-to-toe concept art with a Gemini image model
- **Graphic Novel Cast**: side-by-side roster with load, duplicate, delete, print, and JSON export/import
- The cast is saved in the browser's localStorage

## Running it

Open `index.html` in a browser. There is no build step.

## API key

The Gemini calls in `index.html` use an empty `apiKey` (`const apiKey = '';` in `forgeComicBio` and `generateFullBodyPortrait`). Add your own key there to use the AI features. **Don't commit a real key to this repo.**
