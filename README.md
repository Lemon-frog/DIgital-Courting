# To Jai, The Love of My Life

> A handcrafted, interactive digital love letter told through illustrated scenes, gentle animation, poetry, and music.

**Live experience:** [to-jai-the-love-of-my-life.vercel.app](https://to-jai-the-love-of-my-life.vercel.app/)

[![HTML5](https://img.shields.io/badge/HTML5-62.5%25-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-27.2%25-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![CSS3](https://img.shields.io/badge/CSS3-10.3%25-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![GSAP](https://img.shields.io/badge/GSAP-Animation-88CE02?style=for-the-badge&logo=greensock&logoColor=white)](https://gsap.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Play_CDN-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vercel](https://img.shields.io/badge/Vercel-Deployed-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)
[![License](https://img.shields.io/badge/License-Unspecified-lightgrey?style=for-the-badge)](#license)

This project is a personalized, browser-based story that turns a digital page into an intimate narrative. It combines original illustrations, character dialogue, gentle motion, handwritten-style poetry, and a moonlit soundtrack into an interactive experience.

## Highlights

- Seven chapters connected by smooth, story-like transitions
- A personalized greeting and interactive courtship question
- Original SVG illustrations and handcrafted visual details
- Moonlit serenade scene with synchronized lyrics and ambient animation
- Three original poem cards: **Lantern**, **Serenade**, and **Vow**
- Interactive finale and invitation to a final dance
- Looping background music activated after the visitor proceeds
- Responsive layouts for desktop, tablet, and mobile devices
- Reduced-motion support for visitors who prefer less animation
- Off-screen animation pausing to reduce visual activity and resource usage

## Story Flow

1. **A Greeting** — A character introduces the story and offers a flower.
2. **The Question** — The visitor helps a flower bloom and is asked a question.
3. **The Serenade** — A moonlit guitar scene is accompanied by animated lyrics.
4. **A Declaration** — Three poetic vows are presented on illustrated cards.
5. **Thank You** — The story pauses to celebrate the response.
6. **The Last Dance** — An invitation leads into the final interactive scene.
7. **A Final Note** — The experience closes with a personal message.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Inline SVG artwork
- GSAP and ScrollToPlugin
- Tailwind CSS Play CDN
- Google Fonts

The project uses external CDNs for Tailwind CSS, GSAP, and typography. An internet connection is required for the complete styling and animation experience.

## Project Structure

```text
.
├── index.html                 # Main markup and inline illustrations
├── base.css                   # Shared layout and foundational styles
├── scene0-greeting.css        # Greeting scene styles
├── scene1-question.css        # Flower and proposal scene styles
├── scene2-serenade.css        # Serenade scene styles
├── scene3-vows.css            # Poem card styles
├── scene4-finale.css          # Finale styles
├── scene5-dance.css           # Dance scene styles
├── reduced-motion.css         # Reduced-motion overrides
├── scene0-greeting.js         # Greeting dialogue and character animation
├── scene1-question.js         # Flower and question interactions
├── scene2-serenade.js         # Serenade, lyrics, and music behavior
├── scene3-vows.js             # Poem and chapter interactions
├── scene4-finale.js           # Finale scene behavior
├── scene5-dance.js            # Dance scene behavior
├── story-glue.js              # Scene transitions and chapter titles
├── tailwind-config.js         # Tailwind configuration
├── audio.mp3                  # Background music asset
└── README.md
```

## Run Locally

This is a static website. It does not require a database, package manager, or build process.

### Option 1: Python

From the project directory, run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

### Option 2: VS Code Live Server

1. Open the project folder in Visual Studio Code.
2. Install the **Live Server** extension.
3. Open `index.html`.
4. Select **Open with Live Server**.

Serving the project over HTTP is recommended so the audio and related assets load consistently.

## Customization

The experience can be adapted to another recipient or occasion.

- Edit dialogue and story text in `index.html` and the scene-specific JavaScript files.
- Update the poems in `index.html`.
- Replace or adjust artwork in the inline SVG markup.
- Customize visual styling in `base.css` and the scene-specific CSS files.
- Modify chapter names or transitions in `story-glue.js`.
- Replace `audio.mp3` with an audio file you are authorized to use.

### Audio

The audio element is defined in `index.html`:

```html
<audio id="bgm" src="audio.mp3" loop preload="auto"></audio>
```

Keep the filename unchanged or update the `src` attribute to match the replacement audio file. Browsers generally begin audio only after a visitor interacts with the page.

## Deployment

Because this project is fully static, it can be deployed to any static hosting service, including GitHub Pages, Vercel, Netlify, or Cloudflare Pages.

Keep all project files in the same directory structure and ensure `audio.mp3` and the external CSS and JavaScript references remain accessible in the deployed build.

For a typical Vercel deployment, import the repository and use the following settings:

- **Framework preset:** Other
- **Build command:** None
- **Output directory:** `.`

## Accessibility

The project includes:

- Semantic HTML elements
- Accessible button labels
- Decorative SVGs marked as hidden from assistive technology where appropriate
- `prefers-reduced-motion` support
- A dedicated reduced-motion stylesheet

When editing, avoid removing text alternatives from meaningful illustrations and preserve visible focus states for interactive controls.

## Browser Support

A modern browser is recommended:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

Some effects rely on current browser support for SVG, CSS features, GSAP, and JavaScript APIs.

## Audio and Visual Asset Notice

Before remixing or redistributing this project, ensure that replacement artwork, fonts, music, illustrations, and story content are appropriately licensed or created by you.

## Contributing

Suggestions and improvements are welcome.

1. Fork the repository.
2. Create a branch for your change.
3. Test the experience at desktop and mobile widths.
4. Confirm reduced-motion behavior.
5. Open a pull request with a clear description.

## License

No license has currently been specified. All rights to the original story, poems, illustrations, and personal content remain with the author unless a license is added.

## Author

Created by [Lemon-frog](https://github.com/Lemon-frog).
