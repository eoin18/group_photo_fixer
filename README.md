# Group photo fixer

Turns a burst of group shots into one photo where everyone has their eyes open and is looking at the camera.

**Try it:** <https://eoin18.github.io/group_photo_fixer/>

Everything happens in your browser. Your photos are never uploaded anywhere, not even to the site you opened it from. There is no build step, database or server-side code: it is a folder of static files you can host anywhere.

## How to use it

1. Take a burst of the same group: 2 to 20 shots, a few seconds apart, from the same spot. A phone's burst mode or a few quick taps both work.
2. Open the app, press **Choose photos** and pick the shots.
3. Auto-fix finds every face, checks each person's eyes, gaze and smile in every shot, and swaps in their best look.
4. Tap anyone to see how they looked in every shot and choose for yourself. The key under the photo explains the outlines: solid means changed, dashed means as taken, red is the one you're editing.
5. **Hide outlines** previews the photo exactly as it will be saved. Tap a face to bring them back.
6. **Share or save photo** (or **Download photo** on a computer).
7. **Start over** clears everything and frees the phone's memory. If you haven't saved or shared the photo yet, it asks you to tap again first.

It works best when people stay roughly in place between shots. If someone moved a lot, the app says so, and a bigger or smaller circle usually hides the join.

## Host it yourself

The app is the whole folder: `index.html` plus the `vision` folder next to it. Any web server that sends the right file types will do. Use HTTPS, because the phone share sheet only works on secure pages. Opening `index.html` by double-clicking won't work: it has to come from a web server.

### Free, with no server: GitHub Pages

Fork this repository, then go to **Settings → Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save. A minute later the app is live at `https://<your-username>.github.io/group_photo_fixer/`. Cloudflare Pages and Netlify work the same way: point them at the repository, with no build command.

### Try it on your computer

```sh
git clone https://github.com/eoin18/group_photo_fixer.git
cd group_photo_fixer
python3 -m http.server 8080
```

Then open <http://localhost:8080/>.

### Docker

[Caddy](https://caddyserver.com) knows every file type the app uses, so it needs no configuration:

```sh
docker run -d --name group-photo-fixer -p 8080:8080 -v "$PWD":/srv:ro \
  caddy:2-alpine caddy file-server --root /srv --listen :8080
```

Put it behind your usual HTTPS proxy, or let Caddy get a certificate itself (`caddy file-server --domain photos.example.com`).

### Your own web server

Copy the folder into your web root, for example as `group_photo_fixer`, and open `https://your-domain/group_photo_fixer/` (keep the final slash).

Browsers refuse `.mjs` files sent with the wrong type, and some servers don't know it. If the app says "Auto-fix couldn't load", this is the likeliest cause. The official nginx Docker image, for example, gets it wrong.

**nginx**

```nginx
location /group_photo_fixer/ {
    location ~ \.mjs$  { types { } default_type text/javascript; }
    location ~ \.wasm$ { types { } default_type application/wasm; }
}
```

**Apache** (site config, or a `.htaccess` file in the folder)

```apache
AddType text/javascript .mjs
AddType application/wasm .wasm
```

Caddy, GitHub Pages, Cloudflare Pages, Netlify and Python's `http.server` already get these right.

### Make it smaller

The first visit downloads about 15 MB; after that the browser keeps a copy. Turning on Brotli for `.html`, `.js`, `.mjs`, `.wasm` and `.task` files brings the first visit down to about 5.5 MB, or about 7 MB with gzip. GitHub Pages, Cloudflare Pages and Netlify compress automatically.

### Lock it down

`index.html` already carries a Content-Security-Policy that stops the page from loading code from, or sending anything to, any other site. If your server can send headers, sending the same policy as a header also covers framing:

```
default-src 'none'; script-src 'self' 'unsafe-inline' 'wasm-unsafe-eval'; style-src 'unsafe-inline'; img-src blob: data:; connect-src 'self'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'
```

Anyone with the address can use the app. Add a password on your server if you want it private.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: layout, styles and code |
| `vision/vision_bundle.mjs` | [MediaPipe Tasks Vision](https://www.npmjs.com/package/@mediapipe/tasks-vision) 0.10.35, the JavaScript side |
| `vision/vision_wasm_internal.js` and `.wasm` | The MediaPipe engine that runs the model (from the same package, `wasm/` folder) |
| `vision/face_landmarker.task` | Google's [Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) model, float16 |
| `LICENSE` | MIT licence for this app |
| `LICENSE-MediaPipe.txt` | Apache 2.0 licence for the MediaPipe files |

### Check the MediaPipe files

The `vision` files are Google's, unchanged, apart from one source-map comment line removed from `vision_bundle.mjs`. To check yours against these SHA-256 hashes, run `sha256sum vision/*`:

```
64184e229b263107bc2b804c6625db1341ff2bb731874b0bcc2fe6544e0bc9ff  vision/face_landmarker.task
a49662816f15f3e2ab2230c37504d411b7e2e7c63322f2c148127ab5ba13ba42  vision/vision_bundle.mjs
e7fd9858e8e8f221d9b96eddc11f8e077f263e0b7bbd79d3cbe882b134274f8c  vision/vision_wasm_internal.js
6a5c64584c2ab61c763b6e204afbdbc7ce1caf7f5216187322bca8df94f646bc  vision/vision_wasm_internal.wasm
```

The engine files match `npm pack @mediapipe/tasks-vision@0.10.35`, and the model matches <https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/latest/face_landmarker.task>. To update MediaPipe, replace the three engine files from a newer version of that package and test a few bursts before publishing.

## Good to know

- It needs a current browser: Safari 17.5 or later (iOS/iPadOS 17.5), Chrome or Edge 123 or later, or Firefox 120 or later.
- Finished photos are at most 3,000 pixels on the long side. To change that, edit `3000` in the `decode` function in `index.html`. Higher values use more phone memory, and very large bursts can run older phones out of memory.
- Finding faces is the slow part, especially on older phones. The spinner keeps turning while it works.

## Licence

The app is MIT-licensed: see [`LICENSE`](LICENSE). The MediaPipe files in `vision/` are © Google, under the Apache 2.0 licence in [`LICENSE-MediaPipe.txt`](LICENSE-MediaPipe.txt).
