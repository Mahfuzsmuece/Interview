# Hardware Interview Voice Mock Simulator

Standalone HTML interview simulator for hardware, photonics, EDA, foundry/PDK, and layout automation interview practice.

The default `index.html` is a combined simulator for Apple, Nvidia, TI, GlobalFoundries, and Amazon.

## Files

- `index.html` - main simulator file for direct GitHub Pages hosting.
- `docs/index.html` - same simulator placed in `docs/` for repositories that publish GitHub Pages from the `docs` folder.
- `apple_real_simulation.html`, `nvidia_real_simulation.html`, `ti_real_simulation.html`, `gf_real_simulation.html`, `amazon_real_simulation.html` - focused single-company versions, if included in your repo.

## GitHub Pages

After uploading this folder to a GitHub repository:

1. Open repository `Settings`.
2. Go to `Pages`.
3. Choose either:
   - source: `Deploy from a branch`, branch: `main`, folder: `/root`; or
   - source: `Deploy from a branch`, branch: `main`, folder: `/docs`.
4. Save, then open the generated GitHub Pages URL.

Note: Browser microphone recording may require HTTPS and user permission. GitHub Pages provides HTTPS, so recording is more likely to work there than from a local `file://` URL.
