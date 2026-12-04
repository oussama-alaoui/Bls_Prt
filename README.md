# Bls_Prt

A Node.js automation script built around **Puppeteer**, with supporting utilities for e-mail reading (IMAP), OCR and captcha handling.

> Features are inferred from the code structure and `package.json` dependencies (`puppeteer`, `imap`, `mailparser`, `node-tesseract-ocr`, `googleapis`, `fluent-ffmpeg`, `proxy-chain`). This repository is a personal automation tool, not a published product.

## Tech stack

- Node.js (ES modules)
- Puppeteer for browser automation
- `dotenv` for configuration — see `.env.example`

## Getting started

```bash
npm install
cp .env.example .env   # fill in your own values
node index.js
```

## Project structure

```
index.js        # entry point
parent.js / player.js
CaptchaService/ # captcha-related code
Data/ , src/    # data and source helpers
```

Output/result files and audio files are **not** source code and are no longer tracked (see `.gitignore`).

## License

MIT — see [LICENSE](LICENSE).
