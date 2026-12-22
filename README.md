# Tutu Cat · トゥトゥ猫 — installable web app

A squishy ginger maths cat who talks, listens and wobbles on a discrete Laplacian.
Computational Classnotes · CC BY-NC-SA 4.0

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole app (Tutu, chat, mic, voices) |
| `manifest.webmanifest` | App name, colours and icons, so it can be installed |
| `sw.js` | Service worker: lets Tutu open offline |
| `release.ff` | The releases; its News cell is shown in the News of CCN's website |
| `icons/` | App icons (192, 512, maskable 512, Apple touch, favicon) |

Keep the folder structure as it is.

## 1. Put it online (HTTPS is required)

Installing only works from an `https://` address (or `localhost` for testing).
Upload the **whole folder** to any static host, for example:

- **GitHub Pages:** new repository → upload the files → Settings → Pages → deploy from the main branch.
- **Netlify:** drag the folder onto app.netlify.com/drop.
- **Your own server:** copy the folder into a web directory served over HTTPS.

To try it on your own computer first: in this folder run `python3 -m http.server 8000`,
then open http://localhost:8000.

## 2. Install it

- **Chrome / Edge (desktop, Android):** press **Install app** next to "Blobby cat edition",
  or use the install icon in the address bar.
- **iPhone / iPad (Safari):** Share → **Add to Home Screen**.

## 3. Wake Tutu's cloud brain (TUTUKernel)

Tutu answers through the CCN Cloud chat proxy at
`https://www.wolframcloud.com/obj/ccn2/TUTUKernel` (set in the config block at the top of `index.html`).
Deploy TUTUKernel from a signed-in Wolfram notebook, then type your CCN Cloud key into the app
and press **Connect**. Without it, Tutu answers from his built-in phrasebook.

## Notes

- **Default voice:** set once for every device in the `TUTU_VOICE` block near the top of `index.html`
  (pitch, speed, and an ordered list of voice names; the first one found on the device is used).
  Each person's own changes are remembered on their device; **Default voice** resets them.

- **Offline:** Tutu, his phrasebook and the browser voices work offline. cloud replies and
  Chrome's speech recognition need a connection.
- **Mic:** works in Chrome, Edge and Safari, not Firefox.
- **Updating:** after changing any file, raise `VERSION` in `sw.js` (for example `tutu-v2`)
  so installed copies pick up the change.
- **Announcing a release:** in the same commit, add one line at the top of the News cell in `release.ff`.
  The website shows it within about twenty minutes, with no publish.
