# Together Booth

A lightweight browser-based photo booth starter. Upload up to four photos or capture photos with your camera, choose a visual theme, add a caption, preview the strip, and export a PNG.

## Publish with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The workflow in `.github/workflows/pages.yml` deploys the site after every push to `main`.
4. Once the workflow succeeds, visit https://nizzarss.github.io/together-booth/.

## Current limitations
- The LDR tab is currently an informational placeholder, not real-time multi-device sync.
- The included themes are starter layouts and do not yet reproduce all uploaded reference artwork exactly.
- Photos are processed locally in the browser; this starter does not upload photos to a server.
- Camera access requires HTTPS and user permission.
