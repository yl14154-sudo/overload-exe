# OVERLOAD.exe

An interactive desktop experiment about digital information overload, inspired by classic Mac OS 8 and Infinite Mac.

## Run locally

Requires Node.js 22 or later.

```sh
npm ci
npm run dev
```

## Production build

```sh
npm run build
```

Deploy the generated `dist/` directory to a static web host at the domain root.

## Interaction

- The initial desktop is empty and silent.
- Every click creates exactly one random window, notification, folder, file, or avatar.
- Enter and Space also add one element; M toggles sound.
- The sound becomes more broken after 10 and 20 clicks.
- The 31st click triggers visual distortion, a crashing modem sound, and connection loss.
- Reload the page to restart. No backend, camera, or microphone is used.
- Respects the system reduced-motion preference.

## Stack

React, TypeScript, Vite, CSS, and the Web Audio API. The soundtrack is synthesized locally; there are no external audio downloads.

## Credits

Fonts and Platinum button textures are reused from [Infinite Mac](https://github.com/mihaip/infinite-mac). See `public/infinite-mac/NOTICE.txt` and `public/infinite-mac/LICENSE` for attribution and font provenance. This is a custom interface, not a full Mac emulator.
