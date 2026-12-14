<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />

<img src="https://skillicons.dev/icons?i=ts,react,html,nodejs&theme=dark" alt="Tech stack"/>

</div>

# NECTRA AI

NECTRA AI is a static website built with React and TypeScript. The [development app](App.tsx) combines an interactive background, an ecosystem overview, tokenomics and a roadmap. Scrolling a section into view triggers its entrance animation and updates the background.

**To preview the published site**, use the [checksummed release](#serving-the-production-release) in `site/`. The development source produces a different navigation layout.

## Run the development app

With Node.js and npm installed, run these commands from the repository root.

```sh
npm install
npm run dev
```

Use `npm run build` and `npm run preview` to check a local Vite build. The static interface runs without a Gemini API key.

[Original AI Studio project](https://ai.studio/apps/drive/1rd8horhhKa21avBpeM8YZnvsNm7BfejU)

## Serving the production release

The distributed website is in `site/`. It contains the HTML entry point, the bundled JavaScript and CSS, and four Rajdhani font weights. Run `sha256sum -c production.sha256` from the repository root to check every published file. Preview this release with `python3 -m http.server 8000 --bind 127.0.0.1 --directory site`.

The React/TypeScript project at the repository root is the development source. Its HTML loads Tailwind and fonts from external providers. The deployed CSS loads four local Rajdhani files for weights 400, 500, 600 and 700. The JavaScript bundle identifies React 19.2.0, within the development constraint `^19.2.0`.

An isolated render of `components/Header.tsx` produced the text links About, Features, Ecosystem, Tokenomics and Roadmap. The release opened in Chromium produced Home, Roadmap, Tokenomics and Whitepaper. The eight published files are available here. Reproducing the exact bundle from source would also require the matching component revision and dependency lockfile. The release includes no JavaScript source map. Use the checksummed `site/` directory to restore this version.

## Licensing

Licensing scope and preserved third-party permissions are documented in [LICENSING.md](LICENSING.md). The [0xfunboy Non-Commercial License](LICENSE.md) covers eligible original material only.
