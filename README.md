# atelier-ds

The design system behind [minhthuan.dev](https://minhthuan.dev/) and the [Atelier6K](https://minhthuan.dev/atelier-keypad/) demo: tokens, components, motion, and menus you can drive with a keyboard or gamepad.

![Style guide showing the Atelier theme and its colours](docs/images/styleguide.jpg)

**Read [DESIGN.md](DESIGN.md) first.** It is the formula every page follows. Every theme is tested for colour contrast.

## Use it

Static site (no build step), e.g. Atelier6K:

```bash
npm run vendor -- /path/to/your/site   # copies dist/ to vendor/atelier-ds/ there
```

```html
<html lang="en" data-ds-theme="sixk">
<link rel="stylesheet" href="vendor/atelier-ds/atelier-ds.css">
<link rel="stylesheet" href="style.css">   <!-- site rules, using --ds-* tokens -->
<script type="module">
  import { mountHud } from './vendor/atelier-ds/js/hud.js';
  import { createNavigator } from './vendor/atelier-ds/js/input.js';
</script>
```

Site with a build step (Astro, Vite and so on):

```bash
pnpm add github:AtelierMizumi/atelier-ds#v0.1.0
```

```js
import '@ateliermizumi/atelier-ds/css';
import { createWater } from '@ateliermizumi/atelier-ds/water';
```

Fonts are not bundled: load Barlow Condensed, Be Vietnam Pro and JetBrains Mono.

## Develop

```bash
npm run build      # tokens/tokens.json + src/ -> dist/
npm test           # contrast for every theme, input logic, HUD math, build output
python3 -m http.server 8080   # then open http://localhost:8080/styleguide.html
```

| Path | What |
|---|---|
| `tokens/tokens.json` | source of truth: colors, type, space, shape, motion, z, themes, contrast pairs |
| `src/css/base.css` | element defaults (layer `ds-base`) |
| `src/css/components.css` | `ds-*` components (layer `ds-components`) |
| `src/js/` | `color`, `input`, `motion`, `hud`, `water` modules |
| `dist/` | build output, committed so sites can depend on a tag without building |
| `styleguide.html` | living catalog of everything above |

Adding a theme: add `themes.<name>.color` overrides in tokens.json, run `npm test` (it must pass every contrast pair), then set `data-ds-theme="<name>"` on the site's `<html>`.
