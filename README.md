# DEEP BLUE

**Swim free. Scan every creature.** Created by ASHFAQ.

A free-swimming underwater exploration game that runs in the browser (phone, tablet, laptop).
It is one static page (`index.html`) with its own WebGL2 renderer: no build step, no libraries, nothing to install.

## Deploy on Vercel
Files in this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `vercel.json`.

**Easiest (GitHub)**
1. Create a new GitHub repository and upload every file in this folder (drag and drop works on github.com).
2. Go to https://vercel.com/new, import that repository.
3. Framework Preset: **Other**. Leave Build Command, Output Directory and Install Command empty. Press **Deploy**.

**Or with the Vercel CLI**
```bash
npm i -g vercel
cd this-folder
vercel --prod
```
(accept the defaults; Framework: Other)

Vercel serves it over HTTPS, which the game needs for fullscreen, sound, read-aloud and install-to-home-screen.

## For players
- **Phone:** use landscape. Left thumb = joystick, drag the right side to look. Buttons: swim up/down, SCAN, torch, boost, sonar, creature camera, photo. 📖 opens the Databank, ☰ the menu.
- **Desktop:** WASD swim, click or drag to look, Space/C up and down, Shift boost, hold E or right-click to scan, P sonar, F photo, L torch, V creature camera, B Databank, Esc menu.
- Hold **SCAN** on a creature to add it to the Databank. Facts are in English, Hindi, Bengali, Tamil, Telugu and Marathi, with read-aloud.

## Saving and sharing
- Progress saves automatically in the browser (species, achievements, position, language, settings, dive stats).
- Menu → **Export progress** saves a `.json` file; **Import progress** restores it on any device.
- Menu → **Download game** saves a copy of the whole game as `DeepBlue.html` that runs offline.
- Menu → **Install app** adds it to your home screen. After the first visit it also works offline.
- Menu → **Credits** plays the credits with your dive stats. They also play when the Databank is complete.

## Notes
- Please have native speakers proofread the Hindi, Bengali, Tamil, Telugu and Marathi texts before publishing widely.
- Resolution adapts automatically to keep the frame rate smooth; Menu → Graphics lets players force High or Low.
