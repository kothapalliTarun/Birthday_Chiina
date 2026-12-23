# Manikanta Birthday Surprise

## Run on Windows 11
1. Install Node.js 22+ from https://nodejs.org/
2. Extract the ZIP and open this folder in VS Code.
3. Open Terminal > New Terminal.
4. Run `npm install`
5. Run `npm run dev`
6. Open the local address shown in the terminal, usually http://localhost:5173

## Customize
- Open `src/main.jsx`.
- Change `PERSON` for the birthday person's name.
- Change `PASSCODE` for the four-digit secret code.
- Edit the text in the personal letter section.
- Upload a photo using the photo-memory screen.

Background tones are synthesized in the browser. The photo preview is local to the current browser session; no server or database is used.

## Production build
Run `npm run build`. The generated site is in `dist/`.
