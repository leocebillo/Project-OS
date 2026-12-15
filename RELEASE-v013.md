# AXIOM OS 0.13 — POLISH

Public alpha preparation. Browser-based OS environment, not a native operating system.

- Settings → Diagnostics: local runtime status, storage estimate, backup, diagnostic report, restart and Safe Mode.
- Safe Mode pauses third-party packages without uninstalling them or deleting their data. Exit by restarting normally.
- Window drag/resize operations are animation-frame batched. Window bounds are recalculated on viewport changes; phone windows remain fullscreen-style.
- Reduced motion, focus outlines, accessible window controls and smaller-screen layout improvements.
- App initialization error recovery, Notes save feedback and background timer reductions.

## Manual alpha checks

Test on iOS Safari, Android Chrome, desktop Chrome/Edge/Firefox/Safari. Verify startup including reduced motion, profile unlock, Files create/import/recycle/restore, switching Spaces, window resize/orientation changes, Studio save/build, package permissions, encrypted transfer, offline reload, backup import, diagnostics and Safe Mode. Verify existing files survive every update. Report browser, viewport and reproducible steps; never attach sensitive workspace data.

Known limitations: no automatic sync, no native filesystem access, local profile passwords are not disk encryption, third-party runtime not independently security-audited. Actual device and offline tests are required before public alpha.
