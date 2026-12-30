# Group photo fixer

Turns a burst of group shots into one photo where everyone has their eyes open and is looking at the camera.

It is a static site: there is no build step, database or server-side code. Photos are processed in the visitor's browser and are never sent to your server.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: layout, styles and code |
| `vision/face_model.mjs` | Google's MediaPipe face model, stored as text |
| `vision/vision_bundle.mjs` | MediaPipe Tasks Vision 0.10.35 |
| `vision/vision_wasm_internal.js` and `.wasm` | The engine that runs the model |
| `LICENSE-MediaPipe.txt` | Apache 2.0 licence for the MediaPipe files |

## Put it on your server

1. Copy the whole `group_photo_fixer` folder into your web root. Keep `vision` next to `index.html`.
2. Open `https://your-domain/group_photo_fixer/`, including the final slash.

Use HTTPS, because the phone share sheet only works on secure pages. Opening `index.html` by double-clicking won't work: it has to come from a web server.

## Check the file types

Browsers refuse `.mjs` files sent with the wrong type, and some servers don't know it. If the app says "Auto-fix couldn't load", this is the likeliest cause.

### nginx

```nginx
location /group_photo_fixer/ {
    location ~ \.mjs$  { types { } default_type text/javascript; }
    location ~ \.wasm$ { types { } default_type application/wasm; }
}
```

### Apache

Put this in the site config, or in a `.htaccess` file in the folder:

```apache
AddType text/javascript .mjs
AddType application/wasm .wasm
```

### Caddy

```caddy
@mjs path *.mjs
header @mjs Content-Type text/javascript
```

## Optional: lock it down

This Content-Security-Policy header stops the page from contacting any other site:

```
default-src 'none'; script-src 'self' 'unsafe-inline' 'wasm-unsafe-eval'; style-src 'unsafe-inline'; img-src blob: data:; connect-src 'self'; base-uri 'none'; form-action 'none'
```

## Good to know

- The first visit downloads about 16 MB. Turning on gzip or Brotli for `.wasm`, `.js` and `.mjs` files makes that smaller.
- Anyone with the address can use the app. Add a password on your server if you want it private.
- Finished photos are at most 3,000 pixels on the long side. To change that, edit `3000` in the `decode` function in `index.html`. Higher values use more phone memory.
