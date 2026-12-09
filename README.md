# AccessAble — static front-end (design-matched)

Pages: `index.html` (landing), `signup.html` (4-step profile), `browse.html` (faceted filters), `opportunity.html` (list + detail + AI guide), `post.html` (employer form).
Run: `npx serve .` (or open index.html). Data in `js/data.js`; posts/profiles persist in localStorage.
TODO for production: real Google OAuth, backend + file upload, LLM calls for Simplify/Check my fit/AI Find.

Backgrounds: assets/bg-blue.jpg (landing hero, browse, detail) and assets/bg-dunes.jpg (sign-up, AI card); both dimmed via CSS gradient overlays in css/styles.css.
Place your waterfall photo at assets/hero-water.jpg (optional)
