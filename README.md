# Rafael Rodrigues · Portfolio v1

This repository preserves the first version of my personal website, originally hosted at `rafaelrm.dev`. I built it to share my work on healthcare scheduling and fleet management systems, alongside six personal projects.

## Desktop · English

[![Rafael Rodrigues’s homepage with section navigation, a short introduction and contact links](docs/screenshots/desktop-home.png)](docs/screenshots/desktop-full.png)

[View the full page](docs/screenshots/desktop-full.png) · [Experience timeline](docs/screenshots/desktop-experience.png) · [Project gallery](docs/screenshots/desktop-projects.png)

## Mobile · Brazilian Portuguese

<p>
  <a href="docs/screenshots/mobile-home.png"><img src="docs/screenshots/mobile-home.png" width="32%" alt="Mobile introduction with contact and GitHub links"></a>
  <a href="docs/screenshots/mobile-skills.png"><img src="docs/screenshots/mobile-skills.png" width="32%" alt="Technical skills grouped by languages, frameworks and tools"></a>
  <a href="docs/screenshots/mobile-contact.png"><img src="docs/screenshots/mobile-contact.png" width="32%" alt="Contact section and footer on a phone"></a>
</p>

Both layouts support English and Brazilian Portuguese. The site uses the browser language on the first visit and remembers the visitor’s choice.

## Run locally

With Node.js 22.12 or later and npm installed, run these commands from the repository root.

```sh
npm ci
npm run dev
```

Open the local URL that Vite prints in the terminal.

| Command | Purpose |
| --- | --- |
| `npm run build` | Check types and build the site in `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Check the source with ESLint |
| `npm run format` | Format the source with Prettier |

## Source guide

The site uses React 19, TypeScript, Vite, CSS Modules and Framer Motion.

| Directory | Contents |
| --- | --- |
| [`src/features`](src/features) | Page sections, including the timeline and project gallery |
| [`src/components`](src/components) | Shared layout components, buttons, badges and cards |
| [`src/data`](src/data) | Translations, skills, work history and project details |
| [`src/context`](src/context) | Language detection and saved preferences |
| [`src/styles`](src/styles) | Global styles, colors, type sizes and spacing |

## License

MIT © Rafael Rodrigues
