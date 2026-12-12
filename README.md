# Lite Lens

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Point your camera at anything and learn what you see. Built for slow data: the photo is shrunk on your phone before it is sent, so answers arrive fast on 3G.

Live: https://polli-lite-lens.surge.sh/

![Lite Lens](screenshot.png)

## What it does

- **Camera or photo.** Open the rear camera, or choose a photo.
- **Five ways to ask.** What is it, how do I use or fix it, is it safe, read and translate text, what is it worth.
- **Your language.** Answers in English, Nigerian Pidgin, Yoruba, Igbo, Hausa, French, Swahili, Spanish or Arabic.
- **Read aloud and copy.** Uses the phone's own speech, so it costs nothing extra.
- **Data saver.** A 4000x3000 photo (618 KB in testing) is sent as a 39 KB JPEG. The page shows the saving.

## How it uses Pollinations

- Sign in with **Pollinations Connect** (`<polli-connect>`). Each user pays from their own balance with a limited key (budget $1, 7 days). No key is stored in this repo.
- The vision call goes to `gen.pollinations.ai/v1/chat/completions` with the `openai/gpt-5.4-nano` model, which accepts images and is not paid-only.
- Measured on one test: 5.3 s and 1,220 tokens for a full answer.

## Privacy

The photo goes only to the Pollinations model the user pays for. Nothing is stored by this page. The Pollinations key lives in `sessionStorage`, so it ends when the tab closes.

## Run it

It is one static file. Open `index.html` over any web server.
