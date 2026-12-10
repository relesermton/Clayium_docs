# Clayium Web Browser Docs

A standalone, responsive, Chromium-style documentation page for [Clayium](https://github.com/UserArham/clayium), covering:

- **Download:** hosted Clayium, source ZIP, and Git clone options
- **Fork:** GitHub fork, clone, upstream, and branch instructions
- **How to install:** static local serving on macOS, Linux, Windows, and Node.js; secure-context and Wisp notes; deployment
- **Docs:** project structure, requirements, built-in `clayium://` pages, features, and troubleshooting

There is no build step. The page uses only `index.html` and `styles.css`.

## Run this documentation page

From this directory:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. On Windows, use `py -m http.server 8000`.

## Clayium upstream

- Repository: <https://github.com/UserArham/clayium>
- Hosted app: <https://userarham.github.io/clayium/>
- License notices: <https://github.com/UserArham/clayium/blob/main/LICENSE> and <https://github.com/UserArham/clayium/blob/main/LICENSE.txt>

Instructions on this page reflect the upstream README: Clayium is a static web app and does not require `npm install` or `npm run build`. Ordinary web browsing requires access to a configured Wisp server.
