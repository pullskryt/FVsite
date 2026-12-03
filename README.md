# FreeVisuals website

Static landing page for FreeVisuals. GitHub Pages serves the repository root; `dist/` mirrors the same page for the retained Sites hosting manifest.

- Support: https://boosty.to/zh3telsh
- Mod source: https://github.com/pullskryt/FreeVisuals
- 12 visible feature groups plus performance settings, based on the mod catalog.
- Canvas cursor ribbon uses a continuous sampled curve and damping in seconds; it stops when idle, hidden or reduced motion is requested.

No build step. For a local preview: `python -m http.server 8767 --bind 127.0.0.1`.

Keep `index.html` and `dist/index.html` synchronized when publishing.

Download buttons point to the FreeVisuals 0.7.0-beta-pre.4 STANDARD bundle release. The hero also links to the standalone JAR and release notes; update both HTML copies together.

Alpha.18 adds Freecam, pearl binding, projectile trajectories/impact, kill fragments/skull, local media HUD, room microphone toggle, opt-in UNO and visible-auction notifications. Standard and Legit have separate downloads; both are published in the beta-pre.4 release. Production deploy: GitHub Actions → `freev.surge.sh`.

FreeVisuals Legit has a separate crossed-wings icon and download button. Its archive contains only the stripped FreeVisuals edition and Fabric API. ReallyWorld approval is pending; the site does not claim approval.

Pet update: Patrick the rabbit, hedgehog and dog. The pre-beta button downloads the explicit `-standard` bundle; the lower Legit button downloads only the `-legit` bundle. Both archives are checked against the compiled edition constant before publication.
