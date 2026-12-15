# AXIOM FORGE SDK 2

FORGE apps are single-file JSON packages (.axiom or .json). They run inside an opaque-origin sandboxed iframe. Version 1 packages remain static HTML/CSS.

## Package format

```json
{
  "format": "axiom-app-v2",
  "id": "my-app",
  "name": "My App",
  "version": "1.0",
  "description": "An interactive application",
  "permissions": [
    "storage",
    "notifications"
  ],
  "html": "<button onclick=\"AXIOM.notify('Hello','From my app').catch(e=>alert(e.message))\">Notify</button>"
}
```

IDs contain 2–40 lowercase letters, digits or hyphens and start with a letter. HTML is limited to 200,000 characters. The import file limit is 300 KB. Use inline CSS and JavaScript. No external dependencies are required.

## APIs

All methods return promises. Handle rejection when permission is absent.

- AXIOM.info(): SDK version, app ID, requested and granted permissions.
- AXIOM.storage.get(key): JSON value or null.
- AXIOM.storage.set(key, value): write a JSON value; 32 KB serialized per app, per profile.
- AXIOM.storage.remove(key): remove a value.
- AXIOM.notify(title, text): local AXIOM notification, rate limited.

Permissions are off by default. Users grant or revoke them in Settings → Permissions. Replacing an app resets grants. Uninstalling removes its private data. Backups include app data but imported profiles must grant permissions again.

## Build and install

Open Studio, write HTML/CSS/JS, choose Preview for static rendering or Run JS for a sandboxed test (without host APIs). Choose Build app to specify metadata and permissions, then export or install. App Store → Developer includes a working counter example.

## Security and limitations

Packages are third-party code: install only trusted sources. Frames omit allow-same-origin and are restricted by CSP; no shared filesystem, profile credentials, arbitrary host APIs, native execution, device permissions, or general network API is provided. External navigation within the frame may still be possible. This is a preview runtime, not a security-audited application platform. JavaScript can consume CPU or memory. A static package uses no script permissions.
