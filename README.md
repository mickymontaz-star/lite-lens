# Lite Lens

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Point your camera at anything, learn what you see, then prove you learned it. After each explanation, Lite Lens asks one quiz question about your photo, marks your answer, and adds the photo to a collection kept on your phone. Built for slow data: the photo is shrunk on your phone before it is sent, so answers arrive fast on 3G.

Live: https://polli-lite-lens.surge.sh/

![Lite Lens](screenshot.png)

## What it does

- **Camera or photo.** Open the rear camera, or choose a photo.
- **Five ways to ask.** What is it, how do I use or fix it, is it safe, read and translate text, what is it worth.
- **Your language.** Answers in English, Nigerian Pidgin, Yoruba, Igbo, Hausa, French, Swahili, Spanish or Arabic.
- **Quiz me.** One multiple choice question written from your own photo and the explanation you just read. The right answer turns green, a wrong one turns red, and a one-line reason is shown.
- **My collection.** Each quizzed photo is saved as a small thumbnail with a score (for example 1 of 1 answered right). It stays in the phone's local storage, is capped at 24 items, and can be cleared with one tap.
- **Read aloud and copy.** Uses the phone's own speech, so it costs nothing extra.
- **Data saver.** A 4000x3000 photo (618 KB in testing) is sent as a 39 KB JPEG. The page shows the saving.

## How it uses Pollinations

- Sign in with **Pollinations Connect** (`<polli-connect>`). Each user pays from their own balance with a limited key (budget $1, 7 days). No key is stored in this repo.
- The vision call goes to `gen.pollinations.ai/v1/chat/completions` with the `openai/gpt-5.4-nano` model, which accepts images and is not paid-only.
- The quiz is a second call to the same model, asking for a small JSON question. If the reply is not valid JSON, the app shows a retry button instead of failing.
- Measured on one test photo on 2026-12-12: explanation in 4.8 s, quiz question in 5.3 s, no page errors.

## Privacy

The photo goes only to the Pollinations model the user pays for. The only thing stored is your collection (small thumbnails and scores) in this browser's local storage, never on a server. The Pollinations key lives in `sessionStorage`, so it ends when the tab closes.

## Run it

It is one static file. Open `index.html` over any web server.
