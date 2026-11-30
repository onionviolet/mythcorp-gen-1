# mythcorp-gen-1

The first version of my personal site: a glowing 3D thing with a settings panel. **Superseded by [mythcorp-gen2](https://github.com/onionviolet/mythcorp-gen2), which is the real site now. This repo is kept as a fossil.**

## Huh?

Gen 1 was my first try at react-three-fiber, all committed on one day in July 2025. It is a menu screen, a spinning 3D model on a starfield, and a pile of sliders. I kept it public so the start of the site stays on record. If you want the actual site, go to gen2.

## The fun parts

- **Glowing spectre.** A `.glb` model spins in the middle of a black starfield with bloom on top. You pick the glow color and intensity.
- **Control panel.** Sliders paired with number boxes for rotation speed, position on all three axes, and star density, with the fiddly ones hidden behind an Advanced Settings fold.
- **Randomize All.** One button scrambles every setting, color included. Reset to Defaults puts it back. This is the best part and I stand by it.
- **Mouse tracker.** A helicopter image chases your cursor, with adjustable size and smoothness, because I wanted to see lerp work.
- **Main menu.** MYTHCORP in wide letters over a slowly panning background, plus a "More Choices (Coming Soon)" button that is permanently disabled.

## How?

Next.js 15 (app router), React 19, Tailwind v4. The whole experience lives in `app/Scene.tsx`, a client-only component (SSR off) built on `@react-three/fiber`, drei and postprocessing's `Bloom`. GSAP is installed and never used. It was meant for Cloudflare Workers, but the Wrangler config got deleted somewhere in the build-fix commits.

## Run it

1. Install. The lockfile is `bun.lock`, but I checked this with npm, which needs a flag for a peer dependency conflict plus one package the project forgot to list:
   ```bash
   npm install --legacy-peer-deps
   npm install postprocessing --no-save --legacy-peer-deps
   ```
2. Start the dev server and open http://localhost:3000:
   ```bash
   npm run dev
   ```
3. Or make a production build (this one passes):
   ```bash
   npx next build --no-lint
   ```

## Jank

- The menu background points at `/city-bg.jpg`, which isn't in the repo, so the menu is just dark.
- The page title is still "Create Next App".
- `npm run deploy` calls `wrangler deploy`, but Wrangler isn't a dependency and its config is gone, so that script is dead.
- `postprocessing` is missing from `package.json`, hence the extra install step.
- Half the commits are "changed build...." as I fought the deploy. I'm leaving them.
- `public/` still has the default Next and Vercel SVGs.

## License

None, all rights reserved. I didn't record where `spectre.glb` and `heli.jpg` came from, so don't reuse them.
