# AXIOM Package SDK v1

Create a `.axiom` or `.json` file with this format:

```json
{
  "format": "axiom-app-v1",
  "id": "hello-axiom",
  "name": "Hello AXIOM",
  "version": "1.0",
  "description": "My first AXIOM package",
  "html": "<style>body{font:16px system-ui;padding:24px}</style><h1>Hello AXIOM</h1>"
}
```

Open App Store → Install package. The app appears in the launcher. Choose installed apps to remove them. Package IDs use 2–40 lowercase letters, digits and hyphens, starting with a letter. HTML is limited to 200,000 characters. HTML/CSS runs in a sandboxed iframe with scripts, forms, external resource loading and host storage access restricted. There is no native execution or OS API in this SDK preview. Only install packages from sources you trust. Optional built-in apps use AXIOM’s internal registry; custom packages cannot access those internal APIs.
