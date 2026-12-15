# Socily invite-link site (GitHub Pages)

Published at **https://socilydev-hub.github.io/** from the public repository
`socilydev-hub/socilydev-hub.github.io` (branch `main`, root folder). This folder is
the source; copy its files to that repository to publish a change.

| File | Purpose |
| --- | --- |
| `join/index.html` | Target of **Share Society** links: `https://socilydev-hub.github.io/join/?code=<GROUP ID>`. On Android it opens the Socily app (`intent://join?code=...`, scheme `socily`), or the Play Store when the app is not installed. Shows the Group ID for typing in by hand. |
| `.well-known/assetlinks.json` | Android App Links: lets Android open `https://socilydev-hub.github.io/join...` straight in the app (no browser) for an APK signed with a listed certificate. |
| `.nojekyll` | Makes GitHub Pages serve the `.well-known` folder. |
| `index.html`, `socily-logo.png` | Plain landing page. |

## Certificates in assetlinks.json

Android opens links straight in the app only when the SHA-256 fingerprint of the
certificate that signed the installed APK is listed. Today the test APKs are signed
with the debug keystore:

    FA:C6:17:45:DC:09:03:78:6F:B9:ED:E6:2A:96:2B:39:9F:73:48:F0:BB:6F:89:9B:83:32:66:75:91:03:3B:9C

When the app is signed with the upload key, and again when it is on Google Play (Play
App Signing: Play Console > Setup > App signing), add those fingerprints to the
`sha256_cert_fingerprints` list (keep the old ones while old APKs are in use).

Without a matching fingerprint the link still works: it opens this page, which then
opens the app.

The Play Store link works once the app is published on Google Play.
