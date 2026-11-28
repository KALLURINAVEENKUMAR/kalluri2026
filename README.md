# Kalluri Portfolio

React portfolio built with Vite.

## Local development

Run `npm ci`, then `npm run dev`.

Run `npm run build` to generate the production site in `dist`.

Add a portrait at `public/photo.jpg` to replace the NK monogram.

## Theme and navigation

Use the header toggle or command palette to switch between dark and light.
The initial theme follows the system preference; manual choices are saved locally.
On smaller screens, the header menu button opens all six section links. Selecting
a link, tapping outside, or pressing Escape closes the menu.

## GitHub Pages deployment

The `main` branch automatically builds and deploys the site to GitHub Pages.
To enable deployment, open the repository's **Settings → Pages**, then set
**Build and deployment → Source** to **GitHub Actions**. The first deployment
runs on the next push to `main` (or from the Actions tab using **Run workflow**).

Once the workflow succeeds, the site is available at
https://kallurinaveenkumar.github.io/kalluri2026/.

## Contact form

The form posts to `https://formspree.io/f/mzeejekv` rather than opening the
visitor's email app. In Formspree, verify your email and ensure this form's
notification recipient is your intended inbox. Provider quotas and spam
filtering apply.

The form shows submission feedback and retains input on failure. A successful
submission confirms provider acceptance, not inbox delivery. After deployment,
send a real test message and check both Formspree submissions and your inbox
(including spam) to verify end-to-end delivery.
