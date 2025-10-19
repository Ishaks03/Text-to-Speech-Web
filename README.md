# Text to Speech Web

A small, lightweight Text-to-Speech web app that uses the browser SpeechSynthesis API to convert text to spoken audio and offers an option to download generated speech via an external TTS API (VoiceRSS). This project is a simple front-end demo built with HTML, CSS and vanilla JavaScript.

## Features

- Convert typed text to speech using the browser's TTS
- Select available voices and accents
- Adjust pitch and playback rate
- Download generated audio (requires VoiceRSS API key)
- Responsive, modern UI

## Files

- `index.html` — main UI and JS logic
- `style.css` — styles and responsive layout
- `zoro.jpg` — optional image used in the demo (if included)

## Usage

1. Open `index.html` in a modern browser (Chrome, Edge, Firefox). For best results use Chrome or Edge.
2. Type your text into the input field.
3. Pick a voice from the dropdown.
4. Adjust pitch and speed as needed.
5. Click "Generate" to speak the text.
6. Click "Download" to save an MP3 using VoiceRSS (replace `YOUR_API_KEY_HERE` in `index.html` with your VoiceRSS API key).

## Notes

- Browser TTS voices depend on the OS and browser. Not all voices support all languages.
- The translation feature (Language Mode) uses a public Google Translate endpoint and may be rate-limited or blocked.
- To enable download without external APIs, you can integrate a server-side TTS or use browser MediaRecorder to capture speech synthesis audio (advanced).

## Contributing

PRs welcome. Please keep changes small and focused.

## License

This repository is unlicensed. Add a license if you plan to publish the project publicly.
