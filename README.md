<p>
<a href="https://captchas.killianherzer.com">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="docs/banner-phone.svg#still">
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/banner.svg#still">
    <source media="(max-width: 600px)" srcset="docs/banner-phone.svg">
    <img src="docs/banner.svg" width="100%" alt="A giant captcha asks to select every square with a human. The squares of the word HUMAN? are ticked one by one, and the question mark cannot make up its mind.">
  </picture>
</a>
</p>

**Eight absurd captchas standing between you and the proof that you are human.**

**[Take the test](https://captchas.killianherzer.com)**. A clock is running, and your best time stays in your browser.

## From mildly strange to not a captcha at all

<p>
  <picture>
    <source media="(max-width: 600px)" srcset="docs/eight-phone.webp">
    <img src="docs/eight.webp" width="100%" alt="The eight captchas, from the least to the most strange: Wordle, hangman, card game, Morse code, patience, desktop cleanup, red button and paradox">
  </picture>
</p>

They look like the real thing on purpose: same blue header, same icons, same button. Only the question goes wrong, a little more each time. The dots are the anomaly level, and the game shows it too.

Stuck? The small **i** at the bottom of each captcha gives a hint. One of them is honest about it: the answer is in the instruction.

## Run it

```bash
npm install
npm run dev
```

## How it is built

Every captcha is a component on its own, in `src/components`, wrapped in the same frame. It only has to call `onValidate(true)`. The page chains them, keeps the time and never knows which one is playing.

To add a ninth, write the component and add one line to `CAPTCHA_ORDER` in `src/App.jsx`.

React 19, Sass, Vite.

---

Made by [Killian Herzer](https://killianherzer.com). Not related to Google or reCAPTCHA, and it protects nothing.
