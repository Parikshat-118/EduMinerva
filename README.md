# EduMinerva

An independent frontend assignment exploring how students browse events, find learning resources, and track quiz results. The project includes a static first-week edition and a JavaScript edition with search, filters, quizzes, and a downloadable learner card. [Open the site](https://eduminerva-ivory.vercel.app)

![Desktop view of EduMinerva](docs/desktop-preview.png)

## Explore the two editions

- [Week 1](week1/) presents the HTML and CSS version and supports browsing with JavaScript disabled.
- [Week 2](week2/) adds interactive learning activities and loads resources from JSON.
- The root site combines the experience. Try filtering events, completing a quiz, or saving a learner card in the browser.

## Run locally

Use Node.js 20 or newer with npm. Run these commands from the repository root.

```sh
npm ci
npm run dev
```

Open http://127.0.0.1:3000/. The server also serves `/week1/` and `/week2/`.

## Build and test

```sh
npm run build
npx playwright install chromium
npm test
```

The build copies both editions into `dist/`. The [Playwright tests](tests/site.spec.js) cover quiz scoring, learner-card storage, event filters, mobile navigation, and the first edition with JavaScript disabled.

## Credits

This student assignment adapts content and imagery from EduMinerva. Its visual direction takes inspiration from Lando Norris’s website. The edition notes document the sources. [Assignment credits](week2/README.md) · [EduMinerva](https://www.eduminerva.in/)
