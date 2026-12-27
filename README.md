# Private Archive

A small encrypted static site. All content lives in `data.enc.json`, encrypted with AES-256-GCM from a password (PBKDF2-HMAC-SHA256, 210,000 iterations). The page decrypts it in your browser with WebCrypto only after the password is entered; nothing is readable without it.

- `index.html` — lock screen and archive viewer
- `data.enc.json` — encrypted archive payload
- `.nojekyll` — serve files as-is on GitHub Pages
