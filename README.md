# Talkpetlab

A small desk companion that helps you practise a language by talking. You speak, it answers with its own voice, and it gently corrects your mistakes. An animated speech-bubble face on a round screen shows when it is listening, thinking or talking.

**Website and installer:** https://talkpetlab.github.io/web/

## How it works

- The device connects over Wi-Fi **directly to Google's Gemini Live API**. There is no Talkpetlab server in between.
- You use **your own Gemini API key**. It is sent from your browser to the device over the USB cable and is never stored on the website.
- You choose the language, your level, the language for explanations, the voice and the tutor's character in the web installer.

## What you need

- A supported board (see the website; the round Waveshare ESP32-S3 AMOLED 1.75C is the main target, more boards coming).
- A USB-C data cable.
- A desktop browser with Web Serial (Chrome or Edge).
- A Gemini API key from Google AI Studio. Billing on your Google account is recommended, and required in some regions (EU/EEA, Switzerland, UK).
- Optional: the 3D-printed body.

## Install

1. Open https://talkpetlab.github.io/web/
2. Follow the 7 steps: board, install firmware, API key, Wi-Fi, personality, send, talk.

A printable guide is available in English, Spanish, German and French: [guia.html](https://talkpetlab.github.io/web/guia.html)

## Good to know

- For adults (18+), as required by the Gemini API terms.
- Your conversations go to Google under your own account and its terms. Talkpetlab collects nothing.
- Gemini usage is billed by Google to you. Typical use (about 30 minutes a day) costs roughly 10 CHF or EUR a month.

## Status

Early prototype. Firmware is still being tested on real hardware.

## License

- **Code, website and firmware:** [PolyForm Noncommercial 1.0.0](LICENSE.md). You may read, build, modify and use it for any non-commercial purpose. Selling it, or devices running it, is not allowed.
- **3D-printable body (STL):** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Print it for yourself, remix it with credit, but do not sell prints.

For commercial use, open an issue to get in touch.

## Third-party software

The web installer includes [ESP Web Tools](https://github.com/esphome/esp-web-tools) (Apache License 2.0, see `LICENSE-esp-web-tools.txt`).
