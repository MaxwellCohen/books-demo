# Framework capability comparison

> **AI-generated note:** This document was drafted with AI assistance and checked against vendor documentation. It is a check of capability only: nothing here was measured or benchmarked. Capability is described as of the versions in [Versions checked](#versions-checked) for the nine main-table columns, and the **Version** line under each framework in [Additional frameworks](#additional-frameworks) for the nineteen additional columns. Setup links point to vendor documentation and were link-checked on 2026-11-24. Claims flagged as uncertain are listed in [Lower-confidence claims](#lower-confidence-claims).

## How to use this guide

This guide compares what nine framework columns provide (eight frameworks; TanStack Start is split into its React and Solid ports), from vendor docs, and then shows how to switch each feature on. Measured Lighthouse results live in [fcp-groupings.md](./fcp-groupings.md) and are not used here.

**What is compared.** The first table covers seven "critical-path levers": production CSS inlining, font optimization, the image pipeline, data/HTML caching, route prefetching, streaming SSR, and Early Hints / preload headers. Each one removes serialized requests or server wait from the critical path, which should help first paint. We did not measure that here. The [second table](#other-performance-features) covers nine other features: islands/lazy slices, per-route render modes, art-directed images, fine-grained reactivity, bundle analysis, third-party script strategies, multi-host deployment, service worker / offline support, and CSS code splitting. A [third table](#agentic-and-seo-features) scores eight agentic and SEO features: per-route metadata, sitemap, `robots.txt`, LLM-readable content, no-JS form actions, coding-agent support, social images, and JSON-LD structured data. It has its own score and is not part of the completeness ranking.

**Columns.** The TanStack Start column is split into the React and Solid ports. The Solid port runs `@tanstack/solid-start` 2.0.0-rc.12 on Solid 2, while the linked TanStack guides are the `latest` (v1, Solid 1) docs; see [Lower-confidence claims](#lower-confidence-claims). The SolidStart column is not `@solidjs/start`: the port is a Solid 2 app, now on stable Solid 2 (`solid-js` ^2.0.4; Solid 2.0 shipped stable on 2026-11-17, and npm `latest` is 2.0.5 on 2026-12-09), running in `@solidjs/vite-plugin` start mode with Nitro 3 (beta), which the Solid docs say is not SolidStart. Solid 2 and start mode are documented at docs.solidjs.com (`building-apps/*`, `routing/solid-router/*`, `guides/choose-a-rendering-mode`); the SolidStart v1/v2 and Solid Router v1 docs are archived at v1.solidjs.com. Released SolidStart v2 is stable on Solid 1, so the two sets of docs differ in places (for example link preloading and prerendering), and neither may describe this port exactly.

Six more frameworks (Astro, React Router, Qwik City, Angular, Marko, Fresh) are scored from vendor docs in [Additional frameworks](#additional-frameworks); the [completeness ranking](#completeness-score-and-ranking) covers all 28 columns. Analog, Vike, RedwoodSDK, Remix 3, Void, Vinext, Octane, Mastro, Lastro and Blood Web are scored the same way; Void gets one column per UI adapter (React, Vue, Svelte, Solid). Vike, Analog, RedwoodSDK, Remix 3, Vinext, Octane and Mastro now have Books ports; the Books comparison is not applicable to Lastro, which does not support hosting providers, and Blood Web has no port yet. Ports of the first six now exist, each with a `main` baseline and an `optimized` branch (repos and deploys are listed in the [README](./README.md)), but their labels still come from vendor docs, not from the ports.

**How the sections work.** Sections 1 to 24 each follow the same shape: *what it is and why it matters*, then *how to enable it* per framework (with a short code block where one could be sourced), then *gotchas*. Every snippet carries a caption saying whether it comes from this repo's ports or from the linked vendor doc. `<port>-books/<path>` in a caption means that path in the port's own repository (linked in the [README](./README.md)), on the branch the caption names; the ports are separate repos, not tracked here. Where no snippet could be sourced, the entry is prose plus the doc link, and the item is listed under [Lower-confidence claims](#lower-confidence-claims).

## Comparison table

| Item | Next | Nuxt | SvelteKit | SolidStart | TanStack Start (React) | TanStack Start (Solid) | Pracht | Waku | Ember |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Production CSS inlining | 🧪 Experimental | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | 🧪 Experimental | 🧪 Experimental | ✅ 1st-party | 🔧 Manual | 🔧 Manual |
| Font optimization | ✅ 1st-party | ✅ 1st-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | ✅ 1st-party | 🧪 Third-party | 🧪 Third-party |
| Image pipeline | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🧪 Third-party | 🧪 Third-party | ✅ 1st-party | 🧪 Third-party | 🧪 Third-party |
| Data/HTML caching | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🧪 Third-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual |
| Route prefetching | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual |
| Streaming SSR | ✅ 1st-party | 🧪 Experimental | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual |
| Early Hints / preload headers | ✅ 1st-party | 🧪 Experimental | ✅ 1st-party | 🔧 Manual | 🧪 Experimental | 🧪 Experimental | ✅ 1st-party | 🔧 Manual | 🔧 Manual |
| **Score (max 14)** | **13** | **12** | **13** | **8** | **10** | **10** | **14** | **8** | **2** |

### How to read the labels

- ✅ **1st-party / built-in**: the framework covers it with a default, a stable flag, or an official module/package from the framework team. Whether it is on by default or added as a module does not matter: `@nuxt/image`, `@sveltejs/enhanced-img`, and `next/image` all count the same.
- 🧪 **Experimental / third-party**: the only path is a first-party API marked experimental or unstable, or a community package maintained outside the framework team.
- 🧪 **Skill**: nothing in the framework covers it, but a first-party agent skill from the framework team has the coding agent add it (write the file, config or route). The skill must be current, and following its steps must produce the feature. A skill that only points to docs does not count. Applies to every row; each such entry names the skill.
- 🔧 **Manual**: nothing covers it; the app (or this repo) wires it by hand, or goes without.

🧪 third-party applies when a community package or host service usable with that framework provides the whole feature, whether or not the vendor docs mention it. A building block the app still assembles by hand does not count. Each such entry names the package or service. Partytown is credited only where the framework's own docs point to it.

The labels describe **framework capability**. A port may have chosen differently: several took a manual or third-party route even where a first-party primitive existed, and the feature sections below say so and link the vendor docs for each framework. A feature you have to opt into scores the same as one that is on by default.

**Rubric change:** these labels follow a revised rubric (opt-in is no longer penalized; 🔶 and ❌ are removed), so scores are not comparable with earlier versions of this file.

**Evidence:** Each framework entry links the vendor docs for its label; 🔧 (and 🧪 third-party) entries link the docs page that covers the topic without a first-party primitive (worded "no first-party X documented", not "cannot"). Some labels follow the project owner's rubric decision rather than a literal reading of the linked docs; those cells are listed in [Lower-confidence claims](#lower-confidence-claims).

### How scoring works, with a worked example

✅ = 2 points, 🧪 = 1, 🔧 = 0. Each table ends with a score row, which is the sum of its column. To recompute one by hand, read down a column and add:

| Next, first table | Label | Points |
| --- | --- | --- |
| Production CSS inlining | 🧪 | 1 |
| Font optimization | ✅ | 2 |
| Image pipeline | ✅ | 2 |
| Data/HTML caching | ✅ | 2 |
| Route prefetching | ✅ | 2 |
| Streaming SSR | ✅ | 2 |
| Early Hints / preload headers | ✅ | 2 |
| **Total** | | **13** |

That matches the **13** in the score row. The second table works the same way over nine rows (max 18), and the [ranking](#completeness-score-and-ranking) adds the two totals.

## 1. Production CSS inlining

### What it is and why it matters

Inlining puts the page's CSS in a `<style>` tag in the HTML instead of linking a stylesheet. That should remove one render-blocking stylesheet request from the critical path. Where a framework has no inlining option (Waku and Ember, for example), the page links the built stylesheet unless the app inlines it by hand.

### How to enable it

#### 🧪 Next — Experimental

Set [`experimental.inlineCss: true`](https://nextjs.org/docs/app/api-reference/config/next-config-js/inlineCss) in `next.config.ts` (documented as experimental).

```ts
const nextConfig: NextConfig = {
  experimental: {
    inlineCss: true,
  },
};
```

*From this repo's `next-books/next.config.ts` (`optimized` branch; other options omitted).*

#### ✅ Nuxt — 1st-party

Set [`features.inlineStyles: true`](https://nuxt.com/docs/4.x/guide/going-further/features), as this repo's `optimized` branch does; the `main` baseline leaves the global stylesheet linked.

```ts
export default defineNuxtConfig({
  features: {
    // Production SSR embeds entry and component CSS in the HTML.
    inlineStyles: true,
  },
});
```

*From this repo's `nuxt-books/nuxt.config.ts` (`optimized` branch).*

#### ✅ SvelteKit — 1st-party

Set [`inlineStyleThreshold`](https://svelte.dev/docs/kit/@sveltejs-kit-vite) high enough (e.g. `Number.POSITIVE_INFINITY`; the docs define it as the max CSS file length in UTF-16 code units) in `vite.config.ts`. It is one line, but you have to know it exists.

```ts
sveltekit({
  inlineStyleThreshold: Number.POSITIVE_INFINITY,
})
```

*From this repo's `svelte-books/vite.config.ts` (`optimized` branch).*

#### 🔧 SolidStart — Manual

There is no first-party production inlining flag documented in the [styling and assets docs](https://docs.solidjs.com/building-apps/styling-and-assets) (Solid 2 start mode, this port's stack; production output is `<link rel="stylesheet">` tags) or in the archived [SolidStart v2 CSS and styling docs](https://v1.solidjs.com/solid-start/v2/building-your-application/css-and-styling), so you wire it yourself: import the stylesheet with `?inline` (a [Vite CSS feature](https://vite.dev/guide/features#disabling-css-injection-into-the-page)) and render it in a `<style>` tag.

```tsx
import appCss from "./app.css?inline";
// ...
<NoHydration>
  <style>{import.meta.env.SSR ? appCss : ""}</style>
</NoHydration>
```

*From this repo's `solid-books/src/Document.tsx` (`optimized` branch). `NoHydration` keeps the CSS string out of the client bundle.*

#### 🧪 TanStack Start (React) — Experimental

[`server.build.inlineCss`](https://tanstack.com/start/latest/docs/framework/react/guide/css-styling) (experimental) inlines manifest CSS. This port does not use it; it imports the CSS with `?inline` and passes it through `head()`.

```tsx
import appCss from '../styles.css?inline'
// ...
export const Route = createRootRoute({
  head: () => ({
    styles: [{ children: appCss }],
  }),
})
```

*From this repo's `tanstack-books/src/routes/__root.tsx` (`optimized` branch).*

#### 🧪 TanStack Start (Solid) — Experimental

The same [`server.build.inlineCss`](https://tanstack.com/start/latest/docs/framework/solid/guide/css-styling) flag exists. This port does not use it; `src/routes/__root.tsx` imports `app.css?inline` and passes it through `head()`.

```tsx
import appCss from "../app.css?inline";
// ...
head: () => ({
  styles: [{ children: appCss }],
}),
```

*From this repo's `tanstack-solid-books/src/routes/__root.tsx` (`optimized` branch).*

Our feature test turned the flag on in the 2.0.0-rc.8 port. The page got an inline `<style>` with the route's CSS, but the hashed route stylesheet (`/assets/css-inlining-*.css`) was still linked as a render-blocking `<link rel="stylesheet">`. The guide says the flag replaces manifest-managed stylesheet links with one inline `<style>` tag, so on this release line the flag only half works. The label stays Experimental because the flag is documented as experimental.

#### ✅ Pracht — 1st-party

Set [`inlineCss: true`](https://pracht.resynapse.dev/docs/styling) on the `@pracht/vite-plugin` options.

```ts
plugins: [pracht({ adapter, inlineCss: true })],
```

*From this repo's `pracht-books/vite.config.ts` (`optimized` branch; other plugin options omitted).*

#### 🔧 Waku — Manual

Nothing to enable, and no first-party inlining is documented; the HTML links the built stylesheet ([styling docs](https://waku.gg/#styling), [migration guide](https://waku.gg/guides/migrating-from-nextjs) on CSS). No inline example (unsourced).

#### 🔧 Ember — Manual

Nothing to enable. The [Vite guide](https://guides.emberjs.com/release/build-tools/vite) covers build setup only, and no first-party inlining is documented. `index.html` links `/app/styles/app.css`, and the optimized branch does not change that. No inline example (unsourced).

### Gotchas

- Nuxt keeps `inlineStyles` off in dev so stylesheet HMR still works; check the production build.
- A `?inline` import puts the whole stylesheet in every HTML response, so it only suits small stylesheets.

## 2. Font optimization

### What it is and why it matters

The browser finds a web font late, only after the CSS that names it has loaded. Font optimization self-hosts the files, generates the `@font-face` rules, and can preload the file. Self-hosting the font (via either route) should take a cross-origin request off the critical path.

### How to enable it

#### ✅ Next — 1st-party

[`next/font/google`](https://nextjs.org/docs/app/api-reference/components/font) self-hosts, subsets, generates the `@font-face`, and preloads at build time. There is no config beyond using it in the layout.

```tsx
import { Geist } from 'next/font/google';

const geistSans = Geist({
  display: 'block',
  subsets: ['latin'],
  variable: '--font-geist-sans',
});
```

*From this repo's `next-books/app/layout.tsx` (`optimized` branch; the `Geist_Mono` import and instance omitted).*

#### ✅ Nuxt — 1st-party

Add the official [`@nuxt/fonts`](https://nuxt.com/modules/fonts) module. It resolves the fonts used in CSS, downloads them at build time, serves them from your own origin, injects `@font-face` rules, generates fallback metrics for lower CLS, and can subset.

```ts
export default defineNuxtConfig({
  modules: [
    '@nuxt/fonts',
  ]
})
```

*Adapted from [the module page](https://nuxt.com/modules/fonts).* This port names Geist in the Tailwind `--font-sans` / `--font-mono` theme variables; the module resolves them, serves the files from `/_nuxt/fonts`, preloads the variable Geist face, and adds size-adjusted fallback faces:

```ts
fonts: {
  defaults: { subsets: ['latin'] },
  families: [
    { name: 'Geist', provider: 'google', weights: ['100 900'], styles: ['normal'], preload: true },
    { name: 'Geist Mono', provider: 'google', weights: [400], styles: ['normal'] },
  ],
},
```

*From this repo's `nuxt-books/nuxt.config.ts` (`optimized` branch).*

#### 🧪 SvelteKit — Third-party

Import `@fontsource-variable/geist` ([Fontsource](https://fontsource.org)). SvelteKit has no first-party font module and [does not preload fonts by default](https://svelte.dev/docs/kit/performance); the `handle` hook's `resolve(..., { preload })` filter adds the font preload, here for the Latin Geist file only.

```ts
return resolve(event, {
  preload: ({ type, path }) =>
    type === 'js' || type === 'css' || (type === 'font' && PRELOADED_FONT.test(path))
});
```

*From this repo's `svelte-books/src/hooks.server.ts` (`optimized` branch; the Fontsource `@import` is in `src/routes/layout.css`).*

#### 🧪 SolidStart — Third-party

Use `@fontsource-variable/geist` plus an explicit `<link rel="preload" as="font">` with the hashed woff2 URL ([static assets](https://v1.solidjs.com/solid-start/v2/building-your-application/static-assets); no first-party font primitive documented; that page covers `/public` and asset imports only).

```tsx
import geistLatin from "@fontsource-variable/geist/files/geist-latin-wght-normal.woff2?url";
// ...
<link rel="preload" as="font" type="font/woff2" href={geistLatin} crossorigin="" />
```

*From this repo's `solid-books/src/Document.tsx` (`optimized` branch).*

#### 🧪 TanStack Start (React) — Third-party

Import [`@fontsource`](https://fontsource.org) in your global CSS and add the preload yourself through the root route's `head()` links. No first-party font module is documented; the [production checklist](https://tanstack.com/start/latest/docs/framework/react/guide/production-checklist) only says to check font loading.

```tsx
import geistWoff2 from '@fontsource-variable/geist/files/geist-latin-wght-normal.woff2?url'
// head(): links
{ rel: 'preload', href: geistWoff2, as: 'font', type: 'font/woff2', crossOrigin: 'anonymous' },
```

*From this repo's `tanstack-books/src/routes/__root.tsx` (`optimized` branch; the Fontsource `@import` is in `src/styles/global.css`).*

#### 🧪 TanStack Start (Solid) — Third-party

Hand-write `@font-face` rules over the Fontsource woff2 files in `src/app.css`, plus an explicit woff2 preload in `__root.tsx`. No first-party font module is documented (same [production checklist](https://tanstack.com/start/latest/docs/framework/react/guide/production-checklist)).

```css
@font-face {
  font-family: "Geist Variable";
  font-display: optional;
  font-weight: 100 900;
  src: url("@fontsource-variable/geist/files/geist-latin-wght-normal.woff2") format("woff2");
}
```

```tsx
links: [
  { rel: "preload", as: "font", type: "font/woff2", href: geistLatin, crossOrigin: "anonymous" },
],
```

*From this repo's `tanstack-solid-books/src/app.css` and `src/routes/__root.tsx` (`optimized` branch; `font-style` and `unicode-range` omitted).*

#### ✅ Pracht — 1st-party

[`defineFont()`](https://pracht.resynapse.dev/docs/fonts) from `@pracht/core` generates `@font-face` rules and preload links by default. Fallback-metric overrides (`sizeAdjust`, `ascentOverride`, ...) are opt-in with hand-supplied values, and there is no build-time download or subsetting, so it is not equivalent to `next/font`.

```ts
export const interRegular = defineFont({ family: "Inter", src: "/fonts/inter-400.woff2", weight: 400 });
// head: { fonts: [interRegular, interBold] }
```

*Adapted from [the fonts docs](https://pracht.resynapse.dev/docs/fonts).* This port keeps the Geist woff2 files in the repo and passes `defineFont()` results to the shell's `head().fonts`; only Latin Geist is preloaded, with hand-supplied Arial fallback metrics:

```ts
export const geist = defineFont({
  family: 'Geist', weight: '100 900', src: geistLatin, unicodeRange: LATIN,
  metricsFallback: 'Arial', sizeAdjust: '106.28%', ascentOverride: '94.56%',
  descentOverride: '27.76%', lineGapOverride: '0%',
  fallbacks: ['ui-sans-serif', 'system-ui', 'sans-serif'],
});
```

*From this repo's `pracht-books/src/fonts.ts` (`optimized` branch; abridged).*

#### 🧪 Waku — Third-party

Waku's docs recommend `@fontsource/*` because there is no `next/font` equivalent ([migration guide](https://waku.gg/guides/migrating-from-nextjs)). This is the `optimized` branch; `main` still loads Geist from `fonts.googleapis.com` with `display=block`. The preload is React's `preload()`, called from a client component so it dedupes on static and dynamic pages.

```tsx
'use client';
import geistLatin from '@fontsource-variable/geist/files/geist-latin-wght-normal.woff2?url';
import { preload } from 'react-dom';

export function FontPreload() {
  preload(geistLatin, { as: 'font', crossOrigin: 'anonymous', type: 'font/woff2' });
  return null;
}
```

*From this repo's `waku-books/src/components/font-preload.tsx` (`optimized` branch; the Fontsource `@import` is in `src/styles.css`).*

#### 🧪 Ember — Third-party

Import the font from [Fontsource](https://fontsource.org) on `optimized` (the build script `scripts/prepare-server-template.mjs` adds the preload); `main` loads Geist from `fonts.googleapis.com` with `preconnect` and `display=swap`. No first-party font module is documented (the [Vite guide](https://guides.emberjs.com/release/build-tools/vite) covers build setup only).

```css
@import "@fontsource-variable/geist";
```

*From this repo's `ember-books/app/styles/app.css` (`optimized` branch).*

### Gotchas

- Of the frameworks in the main tables, only Next, Nuxt (the official `@nuxt/fonts` module), and Pracht have a first-party font feature, and all three ports use it.
- Importing Fontsource alone does not preload anything. Without a `<link rel="preload">` the browser finds the font only after the stylesheet is parsed.

## 3. Image pipeline

### What it is and why it matters

An image pipeline resizes and re-encodes images per device, emits `srcset`/`sizes`, and often adds lazy loading and a blur placeholder. We would expect it to move LCP more than FCP.

### How to enable it

#### ✅ Next — 1st-party

Use [`next/image`](https://nextjs.org/docs/app/api-reference/components/image) plus the built-in optimizer, `priority` on the first ten covers (deprecated in v16 in favor of `preload`), `sizes`, and `placeholder="blur"` fed by ThumbHash data URIs generated by this port's own code.

```tsx
<Image
  alt={title}
  blurDataURL={thumbhash ? createPngDataUri(thumbhash) : undefined}
  fill
  placeholder={thumbhash ? 'blur' : 'empty'}
  priority={priority}
  sizes={sizes}
  src={resolved}
/>
```

*From this repo's `next-books/features/book/components/book-cover.tsx` (`optimized` branch; some props omitted).*

#### ✅ Nuxt — 1st-party

Install [`@nuxt/image`](https://nuxt.com/modules/image) (a separate official module) and use [`<NuxtImg preload>`](https://nuxt.com/modules/image/usage/nuxt-img) on the first covers.

```ts
modules: ['@nuxt/image'],
image: {
  provider: isCloudflare ? 'none' : 'auto',
  quality: 82,
},
```

```vue
<NuxtImg :src="source" :sizes="sizes" :preload="priority" :width="400" :height="600" />
```

*From this repo's `nuxt-books/nuxt.config.ts` and `app/components/BookCover.vue` (`optimized` branch; some props and options omitted).*

#### ✅ SvelteKit — 1st-party

The framework offers [`@sveltejs/enhanced-img`](https://svelte.dev/docs/kit/images), a build-time plugin that only optimizes image files present at build. For remote images such as this port's covers the same page points to a CDN and names the community `@unpic/svelte`, so this port uses Unpic transforms plus an `ipx` handler (`src/lib/server/ipx-handler.ts`), disabled on Cloudflare. [`adapter-vercel`](https://svelte.dev/docs/kit/adapter-vercel) also has an `images` option (not used here). To use the first-party route for local files:

```ts
enhancedImages(), // must come before the SvelteKit plugin
```

```svelte
<enhanced:img src="./path/to/your/image.jpg" alt="An alt text" />
```

*Adapted from [the images docs](https://svelte.dev/docs/kit/images).*

#### ✅ SolidStart — 1st-party

The Solid team publishes [`@solidjs/image`](https://github.com/solidjs/solid-image) (1.0.0 in the port and npm `latest` 1.0.1 on 2026-12-09, for Solid 2; 0.x for Solid 1): a `SolidImage` component plus `imagePlugin` from `@solidjs/image/vite`, which resizes and re-encodes local images at build time with sharp, emits `srcset`, lazy-loads, and supports blur/BlurHash/ThumbHash previews. It is not mentioned on docs.solidjs.com (package README only). This port renders covers with `SolidImage`, passing a transformer that maps each cover to the per-host Nitro image CDN (Vercel/Netlify) and a ThumbHash placeholder. The Vercel half of that Nitro config looks like this:

```ts
nitro({
  vercel: {
    config: {
      version: 3,
      images: {
        sizes: IMAGE_WIDTHS,
        formats: ["image/avif", "image/webp"],
      },
    },
  },
}),
```

*From this repo's `solid-books/vite.config.ts` (`optimized` branch; `domains`, `remotePatterns`, `minimumCacheTTL` and the Netlify block omitted).*

#### 🧪 TanStack Start (React) — Third-party

Use [Unpic](https://unpic.pics) (`@unpic/react`) URL transforms plus IPX/Nitro or the host CDN, chosen in `vite.config.ts`. No first-party image pipeline is documented ([production checklist](https://tanstack.com/start/latest/docs/framework/react/guide/production-checklist) only says to check large images and dimensions).

```tsx
import { Image as UnpicImage } from '@unpic/react'
// ...
<UnpicImage {...props} cdn={imageCdn} options={options} />
```

*From this repo's `tanstack-books/src/components/ui/image.tsx` (`optimized` branch; options handling simplified).*

#### 🧪 TanStack Start (Solid) — Third-party

Use [Unpic](https://unpic.pics) (`@unpic/solid`) with the same IPX/Nitro or host-CDN setup as the React port. No first-party image pipeline is documented (same [checklist](https://tanstack.com/start/latest/docs/framework/react/guide/production-checklist)).

```tsx
import { Image as UnpicImage } from "@unpic/solid";
```

*From this repo's `tanstack-solid-books/src/components/ui/image.tsx` (`optimized` branch).*

#### ✅ Pracht — 1st-party

[`@pracht/image`](https://pracht.resynapse.dev/docs/images) ships loaders inside the package (`vercelLoader`, `netlifyLoader`, `cloudflareLoader`, `defaultLoader`, `passthroughLoader`; `createImageHandler` from `@pracht/image/node`), plus `placeholder="blur"`, `priority`, and build-time `?pracht` imports. `netlifyLoader` was added in `@pracht/image` 0.5.0; this port uses it on Netlify (`@pracht/image` 0.6.1).

```ts
plugins: [prachtImage(), pracht({ adapter, inlineCss: true })],
```

```tsx
import { Image } from '@pracht/image';
// ...
<Image
  alt={title}
  blurDataURL={placeholder}
  fill
  placeholder={placeholder ? 'blur' : 'empty'}
  priority={priority}
  sizes={sizes}
  src={resolved}
/>
```

*From this repo's `pracht-books/vite.config.ts` and `src/features/book/components/book-cover.tsx` (`optimized` branch; some props omitted).*

#### 🧪 Waku — Third-party

No first-party pipeline is documented: the [migration guide](https://waku.gg/guides/migrating-from-nextjs) says use `<img>` or an image CDN, with no built-in resizing or format negotiation ([static assets](https://waku.gg/#static-assets)). This port rewrites Goodreads' `m` size token to `l` but emits no `srcset`. No inline example (unsourced).

#### 🧪 Ember — Third-party

No first-party image support is documented (the [Vite guide](https://guides.emberjs.com/release/build-tools/vite) covers build setup only). The community [`@responsive-image/ember`](https://responsive-image.dev/frameworks/ember) addon with `@responsive-image/vite-plugin` covers build-time resizing, `srcset`, and AVIF/WebP for Embroider + Vite apps; this port does not use it and renders a plain `<img>` with no `srcset` or `sizes`. No inline example (unsourced).

### Gotchas

- Unpic only builds URLs; something (IPX, a host CDN) still has to serve the resized image.
- Sharp and IPX do not run on Cloudflare Workers, which is why the Nuxt and SvelteKit ports switch optimization off there.

## 4. Data and HTML caching

### What it is and why it matters

Caching stores the result of a catalog query or a rendered HTML page so a request does not hit the database again. It should shorten time to first byte. A cache that lives in isolate memory does not persist across isolates on a host like Workers, so a portable setup needs persistent KV, Blobs, or Cache-API storage. That is why this repo hand-writes host-specific caches.

### How to enable it

#### ✅ Next — 1st-party

Turn on [`cacheComponents: true`](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents) (enabled here), then mark queries with [`'use cache'`](https://nextjs.org/docs/app/api-reference/directives/use-cache) and `cacheLife('hours')`.

```ts
const nextConfig: NextConfig = {
  cacheComponents: true,
};
```

```ts
export async function getBooksPage(query: BookQuery): Promise<BookSummary[]> {
  'use cache';
  cacheLife('hours');
  // ...query the database
}
```

*From this repo's `next-books/next.config.ts` (`optimized` branch; other options omitted) and `features/book/book-queries.ts` (query body omitted).*

#### ✅ Nuxt — 1st-party

Wrap handlers in [`defineCachedEventHandler`](https://v2.nitro.build/guide/cache) (the Nitro v2 API that this Nuxt 4 port runs on, `nitropack` 2.13.4; Nitro v3 calls it `defineCachedHandler`), configure `nitro.storage.cache`, and add a header-only [`routeRules`](https://nuxt.com/docs/4.x/guide/concepts/rendering#hybrid-rendering) cache. The optimized branch picks a driver per host: the Vercel runtime cache, Netlify Blobs, or Cloudflare KV.

```ts
export default defineCachedEventHandler(
  async event => { /* ... */ },
  {
    getKey: event => hashCacheKey(/* filters from the query */),
    maxAge: 60 * 60,
    name: 'books-count',
    swr: true,
  },
);
```

```ts
routeRules: {
  '/**': { cache: { headersOnly: true, maxAge: 3600 } },
  '/api/**': { cache: false },
},
```

*From this repo's `nuxt-books/server/api/books/count.get.ts` (handler body elided) and `nuxt.config.ts` (`optimized` branch).*

#### ✅ SvelteKit — 1st-party

Use [`adapter-vercel`](https://svelte.dev/docs/kit/adapter-vercel)'s per-route `isr` option, exported as `config` from a route, as `src/lib/server/page-isr.ts` does. SvelteKit also has first-party, host-independent pieces: [`setHeaders`](https://svelte.dev/docs/kit/load) in `load` for `cache-control` (this port sets it in `src/routes/+layout.server.ts`) and per-route [`prerender`](https://svelte.dev/docs/kit/page-options). The experimental [remote functions](https://svelte.dev/docs/kit/remote-functions) only dedupe a `query` within one request (and share it on the client while it is in use); their `prerender` variant stores build-time data. This port turns on the `remoteFunctions` flag but defines no remote functions. A cross-request data cache on other hosts is manual: `src/lib/server/catalog-cache.ts` with Vercel Cache, Netlify Blobs, and the Workers KV/Cache API paths.

```ts
export const catalogIsrConfig = {
  isr: { expiration: CATALOG_CACHE_REVALIDATE_SECONDS, allowQuery: ['page', 'search'] }
} satisfies Config;
```

```ts
// src/routes/+page.server.ts
export const config = catalogIsrConfig;
```

*From this repo's `svelte-books/src/lib/server/page-isr.ts` and `src/routes/+page.server.ts` (`optimized` branch; `allowQuery` shortened and spread removed).*

#### 🧪 SolidStart — Third-party

Nitro, the server layer under Solid's start mode, caches routes and handlers: [`routeRules`](https://nitro.build/docs/cache) with `cache`, `swr` or `isr`, plus `defineCachedHandler`. Nitro is maintained by the Nitro project (nitrojs), not the Solid team, so this counts as third-party, the same basis as SolidStart's multi-host cell. Solid Router's first-party [`query`](https://docs.solidjs.com/reference/solid-router/data#query) cache dedupes and caches client-side data only. [Route pre-rendering](https://v1.solidjs.com/solid-start/v2/building-your-application/route-prerendering) covers any route listed in `routes` or crawled via `nitro.prerender`. The `optimized` port sets `isr` on `/` and `/:id`, which Nitro maps to Vercel ISR and Netlify's durable CDN cache; there is no data cache, so a CDN miss queries Postgres. Our feature test sets `routeRules: { "/feature-tests/caching": { cache: { maxAge: 2 } } }` on Nitro 3 beta: the second request inside the TTL returns the same timestamp with `x-cache: HIT`, and a request after the TTL gets a new one.

```ts
const pageIsr = process.env.NETLIFY
  ? PAGE_CACHE_SECONDS
  : { expiration: PAGE_CACHE_SECONDS, passQuery: true };
// routeRules
"/": { isr: pageIsr },
"/:id": { isr: pageIsr },
```

*From this repo's `solid-books/vite.config.ts` (`optimized` branch; the `/_server` and feature-test `isr: false` rules omitted).*

#### ✅ TanStack Start (React) — 1st-party

Use [static prerendering](https://tanstack.com/start/latest/docs/framework/react/guide/static-prerendering) plus per-route `Cache-Control` / `stale-while-revalidate` headers, which the [ISR guide](https://tanstack.com/start/latest/docs/framework/react/guide/isr) describes; the CDN does the revalidating, so there is no framework data cache.

```ts
export const Route = createFileRoute('/posts/$id')({
  headers: () => ({
    'Cache-Control': 'public, s-maxage=3600, stale-while-revalidate=86400',
  }),
})
```

*From [the ISR guide](https://tanstack.com/start/latest/docs/framework/react/guide/isr) (its Vercel example; the guide's generic example also sets `max-age=3600`).* This port uses `src/lib/catalog-cache.ts` for data and sets the document `Cache-Control` through the root route's `headers()`:

```tsx
// Route-level headers() for the HTML document; child routes (e.g.
// /feature-tests/caching) override by returning their own Cache-Control.
headers: () => catalogDocumentHeaders(),
```

*From this repo's `tanstack-books/src/routes/__root.tsx` (`optimized` branch).*

#### ✅ TanStack Start (Solid) — 1st-party

[Static prerendering](https://tanstack.com/start/latest/docs/framework/solid/guide/static-prerendering) and route `headers` work the same way as in React (same snippet), but there is no Solid ISR guide. This port uses its own catalog cache, and home and `/$id` return `Cache-Control` / `CDN-Cache-Control` from route `headers()` (CDN `s-maxage=3600, stale-while-revalidate=86400`).

Our feature test of the router loader cache (`staleTime`) passes on 2.0.0-rc.8: the loader made no server-function request inside `staleTime`, refetched once after it expired, and the new value reached the page. The label rests on prerendering and route headers; the loader cache is a bonus.

#### ✅ Pracht — 1st-party

[`ISG`](https://pracht.resynapse.dev/docs/rendering) (`render: "isg"` with `revalidate: timeRevalidate(3600)`, or `webhookRevalidate()`) is a per-route rendering mode. Routes also take `loaderCache` (seconds). This port uses `isg` on `/:id`; `/` reads the query string, so it is streamed SSR with route headers for the CDN. Both set `loaderCache: 60`, and `src/lib/catalog-cache.ts` adds host-aware data caching.

```ts
route('/', './routes/home.tsx', {
  id: 'home',
  loaderCache: 60,
  render: 'ssr',
  streaming: true,
}),
route('/:id', './routes/book.tsx', {
  id: 'book',
  loaderCache: 60,
  render: 'isg',
  revalidate: timeRevalidate(3600),
}),
```

*From this repo's `pracht-books/src/routes.ts` (`optimized` branch; `shell` omitted).*

#### ✅ Waku — 1st-party

[`waku-cache`](https://waku.gg/guides/explicit-caching) is a separate, still-evolving package from the wakujs org; Waku has no core cache by design, and the [migration guide](https://waku.gg/guides/migrating-from-nextjs) says to add caching explicitly. The current `waku-cache` (0.0.2) requires Waku 1.0.0-rc.4 or later; this port runs rc.5 with `waku-cache` 0.0.2.

```ts
// ./src/lib/cache.ts
import { createCache } from 'waku-cache';
import { memoryStore } from 'waku-cache/stores/memory';
export const cache = createCache({
  store: memoryStore(),
  defaults: { ttl: 60_000 },
});
```

*Adapted from [the explicit-caching guide](https://waku.gg/guides/explicit-caching); the guide notes the memory store is process-local.* On `optimized` this port uses it in `src/lib/catalog-cache.ts`: a memory store in front of each host's shared store (Workers KV, Vercel Runtime Cache or Netlify Blobs) through `unstorageStore`. `src/middleware/html-cache-control.ts` sets the HTML `Cache-Control` (`main` has neither).

#### 🔧 Ember — Manual

On `optimized` this port adds `server/catalog-cache.js` and `public/_headers` (the header for the static SPA shell that the Netlify and Cloudflare deploys serve); `main` has neither. This port server-renders only on the Node server and the Vercel function; the Netlify and Cloudflare deploys serve the un-rendered `index.html` shell plus API functions. Where it does render, SSR comes from `vite-ember-ssr`, a community, experimental package that provides no data cache. It is not official; [FastBoot](https://github.com/ember-fastboot/ember-cli-fastboot) is the official SSR path. WarpDrive/EmberData ships a first-party client request cache with expiry policies ([`CachePolicy` / `DefaultCachePolicy`](https://warp-drive.io/guides/configuration/advanced); [repo](https://github.com/warp-drive-data/warp-drive)), but no server, HTML, or edge caching; this port does not use it.

```text
/
  Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate
```

*From this repo's `ember-books/public/_headers` (`optimized` branch; the `/index.html` rule omitted).*

### Gotchas

- Host cache layers differ (Vercel runtime cache, Netlify Blobs, Cloudflare KV), so a "cache" written for one host needs a storage driver for the others.
- `s-maxage` plus `stale-while-revalidate` only helps if your CDN honors them; TanStack's ISR is a headers pattern, not a framework cache.

## 5. Route prefetching

### What it is and why it matters

Prefetching loads a route's code and data before the click, on hover, focus, or when the link enters the viewport. It speeds up the next navigation and does nothing for first paint, so it matters for how fast the app feels once someone starts clicking.

### How to enable it

#### ✅ Next — 1st-party

Set [`partialPrefetching`](https://nextjs.org/docs/app/api-reference/config/next-config-js/partialPrefetching) (needs `cacheComponents`; 16.3+), pass `prefetch={true}` on high-value links ([`<Link>`](https://nextjs.org/docs/app/api-reference/components/link)), and optionally add the `FastLink` mouse-down navigation.

```ts
const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
};
```

```tsx
<FastLink href={href} prefetch={true}>
```

*Adapted from this repo's `next-books/next.config.ts` (`optimized` branch; other options omitted) and `features/book/components/book-pagination.tsx` (`href` expression simplified; other props omitted); `FastLink` is this repo's wrapper around `Link`.*

#### ✅ Nuxt — 1st-party

[`<NuxtLink>`](https://nuxt.com/docs/4.x/api/components/nuxt-link) prefetches by default, on visibility. The feature is stable and Nuxt has shipped it for years. `prefetch-on="visibility" | "interaction"` tunes it, and `_payload.json` payload prefetch comes with it. This port also turns on the optional [`experimental.prefetchPreloadTags`](https://nuxt.com/docs/4.x/guide/going-further/experimental-features), a separate add-on that the 1st-party label does not depend on.

```vue
<FastLink :prefetch-on="eagerPrefetch ? 'visibility' : 'interaction'" :to="href">
```

```ts
experimental: {
  prefetchPreloadTags: true,
},
```

*From this repo's `nuxt-books/app/components/BookCard.vue` (`FastLink` is this repo's wrapper around `NuxtLink`; class omitted) and `nuxt.config.ts` (`optimized` branch; `early404` omitted).*

#### ✅ SvelteKit — 1st-party

Set [`data-sveltekit-preload-data="hover"`](https://svelte.dev/docs/kit/link-options). This repo's `FastLink` wrapper maps a `preload` prop to that attribute per link (`'hover'` or `'off'`); the pagination and sidebar links pass it explicitly and book cards pass `preload={eagerPrefetch}`. The starter template already sets the attribute on `<body>`, and JS/CSS are preloaded automatically ([performance](https://svelte.dev/docs/kit/performance)).

```html
<body data-sveltekit-preload-data="hover">
```

*From this repo's `svelte-books/src/app.html` (`optimized` branch; class attribute omitted).*

#### ✅ SolidStart — 1st-party

Solid Router v1 and the `2.0.0-next.21` prerelease this port pinned before 2.0.1 [preload](https://v1.solidjs.com/solid-router/advanced-concepts/preloading) on hover (~20ms) and focus by default. In Solid Router 2.0 stable (npm `latest` 2.0.1) link preloading is [opt-in](https://docs.solidjs.com/routing/solid-router/data#preloading-from-links): `createRouter({ routes, preloadLinks: intentPreload() })`, with `tapPreload`, `viewportPreload` and `eagerPreload` as other strategies. [`usePreloadRoute`](https://docs.solidjs.com/reference/solid-router/navigation#usepreloadroute) is the manual API. This port's `FastLink` calls it on hover and focus (and eagerly when its `prefetch` prop is set) and starts the navigation on mouse-down.

```tsx
import { useNavigate, usePreloadRoute } from "@solidjs/router";
```

*From this repo's `solid-books/src/components/ui/fast-link.tsx` (`optimized` branch).*

#### ✅ TanStack Start (React) — 1st-party

Router [preloading](https://tanstack.com/router/latest/docs/framework/react/guide/preloading) is off by default; `defaultPreload: 'intent' | 'viewport' | 'render'` turns it on. This port sets `'intent'` and wraps links with `FastLink`.

```ts
const router = createTanStackRouter({
  routeTree,
  defaultPreload: 'intent',
})
```

*From this repo's `tanstack-books/src/router.tsx` (`optimized` branch; other options omitted).*

#### ✅ TanStack Start (Solid) — 1st-party

The same router [preloading](https://tanstack.com/router/latest/docs/framework/solid/guide/preloading) applies. This port sets `defaultPreload: 'intent'` in `tanstack-solid-books/src/router.tsx` (`optimized` branch) with `@tanstack/solid-router`, but it does not use the router's `<Link>`. Its `FastLink` (`src/components/ui/fast-link.tsx`) is a plain `<a>` that calls `router.preloadRoute()` on hover and focus (and on render when `prefetch` is set). The preloading in this port therefore comes from those hand-wired calls to the manual API, and the `defaultPreload` setting is not what triggers it.

#### ✅ Pracht — 1st-party

Use the [`prefetch`](https://pracht.resynapse.dev/docs/prefetching) route option or `<Link>` prop; the default is `intent` (`hover` is an alias), with `viewport`, `none`, and link-only `render` also available.

```tsx
<Link route="book" prefetch={eagerPrefetch ? 'viewport' : 'intent'} />
```

*Adapted from this repo's `pracht-books/src/features/book/components/book-card.tsx` (`optimized` branch; other props omitted).*

#### ✅ Waku — 1st-party

[`router.prefetch()`](https://waku.gg/#navigation) is the manual API, documented under `useRouter` with no experimental marker. The [navigation-prefetching guide](https://waku.gg/guides/navigation-prefetching) is tagged Experimental and says its prefetch and instant-navigation props are experimental: the `Link` helpers are `unstable_prefetchOnEnter` / `unstable_prefetchOnView`, and `Link` prefetch is off unless a prop is set. This port uses the props on `FastLink` and `HoverPrefetchLink`.

```tsx
<Link
  to={hrefToTarget(href)}
  unstable_prefetchOnEnter={prefetchOnEnter}
  unstable_prefetchOnView={prefetchOnView}
/>
```

*From this repo's `waku-books/src/components/ui/fast-link.tsx` (`optimized` branch; other props omitted).*

#### 🔧 Ember — Manual

No first-party prefetch is documented, so there is nothing to enable. The [linking-between-routes guide](https://guides.emberjs.com/release/routing/linking-between-routes/) describes `<LinkTo>` without prefetching, and you wire it yourself with a custom modifier or service. No inline example (unsourced).

### Gotchas

- TanStack's preloading is off until you set `defaultPreload`; Waku's is off until you pass a prop; SvelteKit needs the `data-sveltekit-preload-data` attribute somewhere (the starter template adds it).
- Prefetching spends bandwidth on routes the user may never visit; `intent` (hover/focus) is the conservative setting.

## 6. Streaming SSR

### What it is and why it matters

Streaming SSR sends the HTML in pieces. The server flushes the page shell (`<head>`, layout, loading placeholders) as soon as it is rendered, and sends each slow part when its data resolves. A buffered server waits for the slowest query before it sends the first byte, so one slow query delays the stylesheet, the fonts, and first paint. The row is 1st-party when the framework's own server renderer can flush the shell before all data is ready, with a documented way to mark the deferred parts. In-order streaming counts the same as out-of-order streaming.

### How to enable it

#### ✅ Next — 1st-party

Streaming is built into the App Router. Add a [`loading.tsx`](https://nextjs.org/docs/app/guides/streaming) file next to a page, or wrap a slow component in `<Suspense>`; the fallback is sent with the shell and the content follows in the same response.

```tsx
import { Suspense } from 'react'

export default function Page() {
  return (
    <Suspense fallback={<p>Loading feed...</p>}>
      <PostFeed />
    </Suspense>
  )
}
```

*Adapted from [the Next streaming guide](https://nextjs.org/docs/app/guides/streaming) (imports of the page's own components omitted).*

#### 🧪 Nuxt — Experimental

Set [`experimental.ssrStreaming: true`](https://nuxt.com/docs/4.x/guide/going-further/experimental-features). The server sends the shell (`<head>`, styles, preload hints, entry scripts) first and then streams the body with Vue's `renderToWebStream`. `routeRules` can switch it off per route.

```ts
export default defineNuxtConfig({
  experimental: {
    ssrStreaming: true,
  },
  routeRules: {
    '/no-stream/**': { streaming: false },
  },
})
```

*From [the Nuxt experimental features docs](https://nuxt.com/docs/4.x/guide/going-further/experimental-features).*

#### ✅ SvelteKit — 1st-party

Return a promise from a server `load` without awaiting it ([streaming with promises](https://svelte.dev/docs/kit/load)). The page renders with the awaited data, and each promise is streamed to the browser when it resolves; `{#await}` shows the placeholder.

```js
export async function load({ params }) {
  return {
    comments: loadComments(params.slug),
    post: await loadPost(params.slug)
  };
}
```

*From [the SvelteKit `load` docs](https://svelte.dev/docs/kit/load) (comments omitted).*

#### ✅ SolidStart — 1st-party

With `ssr: true`, pages stream from the server ([choose a rendering mode](https://docs.solidjs.com/guides/choose-a-rendering-mode)): the shell is sent first, then one HTML fragment per `<Loading>` boundary as its data resolves ([performance guide](https://docs.solidjs.com/guides/performance#server-rendering-and-streaming)).

```ts
plugins: [solid({ start: true, ssr: true })],
```

```tsx
<Loading fallback={<p>Loading product…</p>}>
  <article>
    <h1>{product().name}</h1>
  </article>
</Loading>
```

*Adapted from [the Solid docs](https://docs.solidjs.com/guides/choose-a-rendering-mode) (`vite.config.ts` line and a shortened `<Loading>` example).*

#### ✅ TanStack Start (React) — 1st-party

The default server entry uses `defaultStreamHandler` ([server entry point](https://tanstack.com/start/latest/docs/framework/react/guide/server-entry-point)), so [streaming SSR](https://tanstack.com/router/latest/docs/framework/react/guide/ssr) is on without a flag. Return a promise from a loader without awaiting it and render it with [`<Await>`](https://tanstack.com/router/latest/docs/framework/react/guide/deferred-data-loading).

```tsx
export const Route = createFileRoute('/posts/$postId')({
  loader: async () => {
    const slowDataPromise = fetchSlowData()
    const fastData = await fetchFastData()
    return { fastData, deferredSlowData: slowDataPromise }
  },
})
// ...
<Await promise={deferredSlowData} fallback={<div>Loading...</div>}>
  {(data) => <div>{data}</div>}
</Await>
```

*Adapted from [the TanStack Router deferred data loading guide](https://tanstack.com/router/latest/docs/framework/react/guide/deferred-data-loading) (comments omitted).*

#### ✅ TanStack Start (Solid) — 1st-party

The same setup applies: `defaultStreamHandler` from `@tanstack/solid-start/server` ([server entry point](https://tanstack.com/start/latest/docs/framework/solid/guide/server-entry-point)) and unawaited loader promises rendered with `<Await>` ([deferred data loading](https://tanstack.com/router/latest/docs/framework/solid/guide/deferred-data-loading)).

#### ✅ Pracht — 1st-party

Set the route option [`streaming: true`](https://pracht.resynapse.dev/docs/data-loading) and wrap slow loader values in `defer()`. It needs `render: "ssr"` and full hydration. Pages-router files use `export const STREAMING = true`.

```ts
route("/product/:id", () => import("./routes/product.tsx"), {
  render: "ssr",
  streaming: true,
});
```

*From [the Pracht data loading docs](https://pracht.resynapse.dev/docs/data-loading) ("Streaming the document").*

#### ✅ Waku — 1st-party

Waku renders React Server Components to a stream, and a `<Suspense>` boundary around an async server component sends its fallback with the shell. There is no flag. The docs mention this only in passing, where the [redirects and not-found guide](https://waku.gg/guides/redirects-and-not-found) covers what happens "inside a Suspense boundary after the shell has already been sent". No inline example (unsourced).

#### 🔧 Ember — Manual

No streaming render is documented. The [FastBoot user guide](https://ember-fastboot.com/docs/user-guide) and the community [`vite-ember-ssr`](https://github.com/evoactivity/vite-ember-ssr) layer this port uses both render the whole page and then send it. No inline example (unsourced).

### Gotchas

- The status code and headers are sent with the shell. A redirect or 404 found after that point cannot change them, so frameworks fall back to a client-side redirect or an error boundary.
- A cached or prerendered page is already complete, so streaming changes nothing for it. Nuxt turns streaming off for routes with `cache`, `isr`, or `swr` rules.
- A proxy or CDN that buffers the response removes the benefit. Check that your host passes chunks through.
- Nuxt sends bots the buffered HTML by default. Pracht needs full hydration on a streamed route.

## 7. Early Hints / preload headers

### What it is and why it matters

A `Link: </assets/app.css>; rel=preload; as=style` response header names a critical asset before the browser has parsed any HTML. A `103 Early Hints` response sends those `Link` headers while the server is still rendering, so the stylesheet, font, and script requests start during the server's think time. The row is 1st-party when the framework adds preload `Link` headers for its own built assets, or sends the 103 itself, without the app listing assets by hand. Setting a `Link` header through a generic headers API is Manual. A CDN such as Cloudflare can turn a cached `Link` header into a 103 ([Cloudflare Early Hints](https://developers.cloudflare.com/cache/advanced-configuration/early-hints/)), which is why preload headers count here even when the framework never writes a 103.

### How to enable it

#### ✅ Next — 1st-party

Nothing to enable in the App Router. During prerendering React emits preload headers for fonts, scripts, and stylesheets, and Next adds them to the response. [`reactMaxHeadersLength`](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactMaxHeadersLength) caps their total length (default 6000) for proxies that truncate long headers. Next does not document sending a 103 itself.

```js
module.exports = {
  reactMaxHeadersLength: 1000,
}
```

*From [the reactMaxHeadersLength docs](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactMaxHeadersLength).*

#### 🧪 Nuxt — Experimental

Set [`experimental.writeEarlyHints: true`](https://nuxt.com/docs/4.x/guide/going-further/experimental-features). Nuxt then writes a 103 with the page's preload links. The docs limit it to the Node server.

```ts
export default defineNuxtConfig({
  experimental: {
    writeEarlyHints: true,
  },
})
```

*From [the Nuxt experimental features docs](https://nuxt.com/docs/4.x/guide/going-further/experimental-features).*

#### ✅ SvelteKit — 1st-party

Set [`output.linkHeaderPreload: true`](https://svelte.dev/docs/kit/@sveltejs-kit-vite#output) (SvelteKit 3.0+, default `false`). Pages that are not prerendered then preload their JS and CSS through the HTTP `Link` header instead of `<link>` elements. SvelteKit does not document sending a 103 itself.

```ts
sveltekit({
  output: {
    linkHeaderPreload: true,
  },
})
```

*Adapted from [the `output` config docs](https://svelte.dev/docs/kit/@sveltejs-kit-vite#output); the option sits next to `inlineStyleThreshold` in this repo's `svelte-books/vite.config.ts`, which does not set it.*

#### 🔧 SolidStart — Manual

No first-party preload headers or Early Hints are documented. [`httpHeader`](https://docs.solidjs.com/reference/solid-web/rendering-ssr/http-header) sets a response header during SSR, so you list each asset yourself.

```ts
httpHeader("Link", "</fonts/inter.woff2>; rel=preload; as=font", {
  append: true,
});
```

*From [the Solid `httpHeader` reference](https://docs.solidjs.com/reference/solid-web/rendering-ssr/http-header).*

#### 🧪 TanStack Start (React) — Experimental

[Early Hints](https://tanstack.com/start/latest/docs/framework/react/guide/early-hints) are marked experimental. Start collects route assets and route `head().links` and calls `onEarlyHints` in your server entry; your code sends the 103 with the runtime's own API, because "Start does not send Early Hints automatically". `responseLinkHeader` puts the same links in a `Link` header for a CDN to convert.

```tsx
// src/server.ts
import handler, { createServerEntry } from '@tanstack/react-start/server-entry'

export default createServerEntry({
  fetch(request) {
    return handler.fetch(request, {
      onEarlyHints: ({ phase, links }) => {
        if (phase !== 'static' || !links.length) return

        // Send `links` with your runtime-specific 103 API.
      },
    })
  },
})
```

*From [the TanStack Start Early Hints guide](https://tanstack.com/start/latest/docs/framework/react/guide/early-hints).*

#### 🧪 TanStack Start (Solid) — Experimental

The same experimental [`onEarlyHints`](https://tanstack.com/start/latest/docs/framework/solid/guide/early-hints) hook and `responseLinkHeader` option, imported from `@tanstack/solid-start/server-entry`.

#### ✅ Pracht — 1st-party

Nothing to enable for the header: rendered pages, and prerendered SSG/ISG pages on the Node, Cloudflare, Vercel, and Netlify adapters, send a preload `Link` header for their stylesheets ([performance guide, Early hints](https://pracht.resynapse.dev/docs/performance)). On the [Node adapter](https://pracht.resynapse.dev/docs/adapters/node), `earlyHints: true` sends the 103 itself, including the page's scripts, before the loaders run.

```ts
nodeAdapter({ earlyHints: true });
```

*From [the Pracht performance guide](https://pracht.resynapse.dev/docs/performance).*

#### 🔧 Waku — Manual

No first-party preload headers or Early Hints are documented on [waku.gg](https://waku.gg/). Add a `Link` header at the host or CDN. No inline example (unsourced).

#### 🔧 Ember — Manual

No first-party preload headers or Early Hints are documented in the [FastBoot user guide](https://ember-fastboot.com/docs/user-guide) or in [`vite-ember-ssr`](https://github.com/evoactivity/vite-ember-ssr). Set a `Link` header in the Node server that wraps the renderer, or at the host. No inline example (unsourced).

### Gotchas

- Browsers act on a 103 only over HTTP/2 or HTTP/3, and some proxies mistake a 103 for the final response. Pracht keeps `earlyHints` off by default for that reason.
- Nginx and Apache cap header size, and a long `Link` header can be truncated or rejected. SvelteKit keeps `linkHeaderPreload` off by default and Next caps the length for the same reason.
- A static 103 can go out before a route decides to redirect. TanStack's `dynamic` phase waits for the loaders to avoid that.
- Styles that are already inlined need no preload. Pracht sends no `Link` header for `inlineCss` styles.

## Other performance features

This table covers nine capabilities outside the seven levers. They matter for later interaction, for deployment, or for day-to-day performance work, and Next lacks or only approximates several of them.

> **Scope note:** These labels describe framework capability, drawn from vendor docs (links checked on 2026-11-24). Nothing here was measured, so do not read FCP or INP numbers out of this table.

| Item | Next | Nuxt | SvelteKit | SolidStart | TanStack Start (React) | TanStack Start (Solid) | Pracht | Waku | Ember |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Islands / partial hydration / lazy slices | ✅ 1st-party | 🧪 Experimental | 🔧 Manual | 🧪 Experimental | 🧪 Experimental | 🧪 Experimental | ✅ 1st-party | ✅ 1st-party | 🔧 Manual |
| Per-route render modes | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual |
| Art-directed / modern-format images (`<picture>`) | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual |
| Fine-grained client reactivity | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party |
| Built-in bundle analysis | ✅ 1st-party | ✅ 1st-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | ✅ 1st-party | 🧪 Third-party | 🧪 Third-party |
| Third-party script strategies | ✅ 1st-party | ✅ 1st-party | 🧪 Third-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual |
| Portable multi-host deployment | 🧪 Third-party | ✅ 1st-party | ✅ 1st-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual |
| Service worker / offline support | 🧪 Third-party | 🧪 Third-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual |
| CSS code splitting | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual |
| **Score (max 18)** | **14** | **16** | **14** | **11** | **9** | **9** | **14** | **11** | **3** |

> **Scoring note:** Islands, partial hydration, and server islands/lazy slices are one row. Each framework gets its best label across those capabilities.

**Summary:** Nuxt has the widest set (16 of 18); Next, SvelteKit, and Pracht follow with 14. Nuxt has per-route rules, documented lazy hydration and experimental islands, modern-format images, first-party reactivity, a first-party analyzer, an official script module, Nitro presets, and a community PWA module. Pracht is the only framework where islands are a per-route hydration mode, and it also has server islands, ISG, an analyzer, a script component with loading strategies, and first-party adapters. TanStack Start has per-route SSR control, experimental deferred hydration, and (React only) experimental Server Components. SvelteKit has strong routing and deploy primitives and the only first-party service worker build in this table, but it lacks islands and built-in script or analysis tooling. SolidStart has the same gaps in script and analysis tooling, but gets modern-format `<picture>` output from the Solid team's `@solidjs/image` and experimental server components in Solid 2 (Experimental); its deploy targets rely on Nitro and host-maintained plugins (Experimental). Waku gets per-route rendering, adapters, lazy slices, and the React Compiler. Ember has autotracking and only a community analyzer beyond that. Every framework here except Ember splits CSS by route or component without setup.

**Next's strength is server rendering.** It has React Server Components, Cache Components/PPR, and cache tags, which these tables do not try to score. On the breadth this table does score, it gets Manual on art-direction ergonomics and Experimental on deploy adapters.

## 8. Islands, partial hydration, and lazy slices

### What it is and why it matters

Islands, deferred hydration, and server islands keep most of a page as plain HTML and hydrate (or render on demand) only the parts that need it. Without them every interactive component on the page hydrates, so its JavaScript downloads and runs. This merged row takes each framework's best label across the partial-hydration and server-island capabilities.

### How to enable it

#### ✅ Next — 1st-party

Server Components keep a component's JavaScript out of the browser ([server and client components](https://nextjs.org/docs/app/getting-started/server-and-client-components)). Every Client Component still hydrates, and no hydrate-on-visible/idle/never control is documented (`next/dynamic` with `ssr: false` is client-only rendering, not deferred hydration). React does hydrate each `<Suspense>` boundary as its own unit and prioritizes the one being interacted with ([streaming guide](https://nextjs.org/docs/app/guides/streaming)). Setting [`cacheComponents: true`](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents) (the same flag as in [data and HTML caching](#4-data-and-html-caching), enabled in this port) renders a cached shell and fills request-time holes. That is functionally close to a server island, but the API is an uncached data boundary inside Suspense, not a named island with its own cache entry.

#### 🧪 Nuxt — Experimental

Documented [lazy hydration](https://nuxt.com/docs/4.x/directory-structure/app/components) (`hydrate-on-visible`, `-on-idle`, `-on-interaction`, `-on-media-query`, `hydrate-never` on `Lazy*` components, SFC only; on by default; the switch is `experimental.lazyHydration`) and [`features.noScripts`](https://nuxt.com/docs/4.x/guide/going-further/features) / `noScripts`:

```vue
<template>
  <div>
    <LazyMyComponent hydrate-on-visible />
  </div>
</template>
```

*Adapted from [the components docs](https://nuxt.com/docs/4.x/directory-structure/app/components).* Server components and islands stay experimental: [server components and islands](https://nuxt.com/docs/4.x/guide/concepts/server-components) render a component with no client JS; prop changes refetch the island ([`<NuxtIsland>`](https://nuxt.com/docs/4.x/api/components/nuxt-island)), and props travel as query parameters so island responses can be cached by a CDN. `nuxt-client` selective hydration works only on local `.vue` SFCs, and slots passed to `nuxt-client` components are server-rendered and not interactive.

#### 🔧 SvelteKit — Manual

No first-party islands are documented and all interactive components hydrate. You can disable hydration for a whole route ([page options](https://svelte.dev/docs/kit/page-options)):

```ts
export const csr = false;
```

*From [the page options docs](https://svelte.dev/docs/kit/page-options).*

#### 🧪 SolidStart — Experimental

No first-party islands are documented: released SolidStart v2 reserves `experimental.islands` and only accepts `false` ([config reference](https://v1.solidjs.com/solid-start/v2/reference/config/solid-start)). Solid 2's `@solidjs/web` has experimental server components (a component returned from a `"use server"` function and mounted with `dynamicComponent`; [docs](https://docs.solidjs.com/guides/ai-sdk-chat)), not used by this port. [`clientOnly`](https://docs.solidjs.com/reference/solid-web/rendering-ssr/client-only) skips SSR for a single component, which is not islands. No inline example (unsourced).

#### 🧪 TanStack Start (React) — Experimental

[`<Hydrate when={visible()}>`](https://tanstack.com/start/latest/docs/framework/react/guide/deferred-hydration) keeps the server HTML, splits the child into its own chunk, and defers hydration (`load`, `idle`, `visible`, `media`, `interaction`, `condition`, `never`).

```tsx
import { Hydrate } from '@tanstack/react-start'
import { visible } from '@tanstack/react-start/hydration'

<Hydrate when={visible()}>
  <Reviews />
</Hydrate>
```

*From [the deferred hydration guide](https://tanstack.com/start/latest/docs/framework/react/guide/deferred-hydration).* `<ClientOnly>` skips SSR, which is a different thing from deferring hydration. Experimental [Server Components](https://tanstack.com/start/latest/docs/framework/react/guide/server-components) are also available via `rsc: { enabled: true }` and `@vitejs/plugin-rsc`. This port uses neither.

#### 🧪 TanStack Start (Solid) — Experimental

The same `<Hydrate>` from `@tanstack/solid-start` ([guide](https://tanstack.com/start/latest/docs/framework/solid/guide/deferred-hydration)); the usage mirrors the React snippet. That guide's prose is still copied from the React page, so its runtime behavior is less proven. TanStack Start documents no Server Components for Solid. This port does not use `<Hydrate>`.

```tsx
import { Hydrate } from '@tanstack/solid-start'
import { visible } from '@tanstack/solid-start/hydration'

<Hydrate when={visible({ rootMargin: '400px' })}>
  <Reviews />
</Hydrate>
```

*From [the Solid deferred hydration guide](https://tanstack.com/start/latest/docs/framework/solid/guide/deferred-hydration) (component wrapper omitted; the page's prose still refers to React).*

#### ✅ Pracht — 1st-party

Set `hydration: "islands"` per route, with interactive components discovered from `src/islands/`; `hydration: "none"` gives a zero-JS page ([islands](https://pracht.resynapse.dev/docs/islands)).

```ts
route("/", "./routes/home.tsx", {
  render: "ssg",
  hydration: "islands",
});
```

*Adapted from [the islands docs](https://pracht.resynapse.dev/docs/islands).* [`server islands`](https://pracht.resynapse.dev/docs/server-islands) render a fragment per request with cookies and middleware context while the surrounding page stays SSG/ISG. This port sets neither, so it uses full hydration.

#### ✅ Waku — 1st-party

[`lazy slices`](https://waku.gg/#lazy-slices) are documented as similar to Astro's server islands. There is no partial hydration.

```tsx
<Slice id="two" lazy fallback={<p>Two is loading...</p>} />
```

*Adapted from [the Waku docs](https://waku.gg/#lazy-slices).*

#### 🔧 Ember — Manual

No first-party partial hydration is documented, so there is nothing to enable. SSR is app-wide, both in the community `vite-ember-ssr` this port uses and in the official [FastBoot](https://github.com/ember-fastboot/ember-cli-fastboot). No inline example (unsourced).

### Gotchas

- Nuxt `nuxt-client` hydration and `Lazy*` hydration only work on SFCs; slot content passed to `nuxt-client` components is not interactive.
- `<ClientOnly>` and `clientOnly` skip server rendering; they are not deferred hydration.
- TanStack `<Hydrate>` and Pracht server islands are newer APIs, so check the linked guides for current behavior.

## 9. Per-route render modes

### What it is and why it matters

A render mode decides when a route's HTML is produced: at build time (static), per request (SSR), on the client (SPA), or revalidated on a schedule. A per-route switch lets a mostly static site keep one dynamic page without changing the whole app.

### How to enable it

#### ✅ Next — 1st-party

Next documents stable per-route exports: without Cache Components, `dynamic` and `revalidate` ([previous-model guide](https://nextjs.org/docs/app/guides/caching-without-cache-components#route-segment-config)); with Cache Components, [`ensureStatic`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/ensureStatic) (v16.4.0+; this port sets `ensureStatic = 'shell'` in the root layout) plus `'use cache'` boundaries (see [data and HTML caching](#4-data-and-html-caching)). This port enables Cache Components, where `dynamic`, `revalidate`, `fetchCache`, and `dynamicParams` are removed ([route segment config](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config)). No inline example (unsourced).

#### ✅ Nuxt — 1st-party

In [`routeRules`](https://nuxt.com/docs/4.x/guide/concepts/rendering#hybrid-rendering), globs map to `prerender`, `swr`, `isr`, `ssr: false`, cache headers, redirects, and proxy rules.

```ts
export default defineNuxtConfig({
  routeRules: {
    '/admin/**': { ssr: false },
  },
})
```

*Adapted from [the rendering docs](https://nuxt.com/docs/4.x/guide/concepts/rendering#hybrid-rendering).* This port uses a header-only cache rule on `/**` (needed for `_payload.json` prefetch) and disables caching on `/api/**`, shown under [data and HTML caching](#4-data-and-html-caching).

#### ✅ SvelteKit — 1st-party

Export `prerender`, `ssr`, and `csr` per route ([page options](https://svelte.dev/docs/kit/page-options)).

```ts
export const prerender = true;
export const ssr = false;
export const csr = false;
```

*From [the page options docs](https://svelte.dev/docs/kit/page-options) (each is a separate option; combine as needed).*

#### ✅ SolidStart — 1st-party

[Route prerendering](https://v1.solidjs.com/solid-start/v2/building-your-application/route-prerendering) is set under top-level `nitro: { prerender: { routes, crawlLinks } }` in v2/vite-plugin setups, and Nitro `routeRules` can set `swr`/`cache` per route (see the snippet under [data and HTML caching](#4-data-and-html-caching)); there is no per-route SSR/SPA switch. For the Solid 2 stack, see [deployment](https://docs.solidjs.com/building-apps/deployment) (top-level `nitro` config) and [choose a rendering mode](https://docs.solidjs.com/guides/choose-a-rendering-mode) (`prerender-crawler`).

```ts
export default defineConfig({
  plugins: [solidStart(), nitro()],
  nitro: {
    prerender: {
      routes: ["/", "/about"],
    },
  },
});
```

*From the archived SolidStart v2 [route pre-rendering docs](https://v1.solidjs.com/solid-start/v2/building-your-application/route-prerendering) (uses `@solidjs/start`, not this port's `@solidjs/vite-plugin` setup).*

#### ✅ TanStack Start (React) — 1st-party

Per-route [`ssr: true | false | 'data-only'`](https://tanstack.com/start/latest/docs/framework/react/guide/selective-ssr) with a `defaultSsr`, plus a global [SPA mode](https://tanstack.com/start/latest/docs/framework/react/guide/spa-mode). Prerendering is configured in the plugin, and ISR is a headers pattern rather than a render mode.

```tsx
export const startInstance = createStart(() => ({
  defaultSsr: false,
}))
```

```tsx
export const Route = createFileRoute('/posts/$postId')({
  ssr: false,
  component: () => <div>This component is rendered on the client</div>,
})
```

*From [the selective SSR guide](https://tanstack.com/start/latest/docs/framework/react/guide/selective-ssr). The guide says `'data-only'` keeps `beforeLoad` and `loader` on the server while skipping server rendering of the component.*

#### ✅ TanStack Start (Solid) — 1st-party

The same per-route [`ssr: true | false | 'data-only'`](https://tanstack.com/start/latest/docs/framework/solid/guide/selective-ssr), `defaultSsr`, and global SPA mode; the options match the React snippet.

```tsx
import { createStart } from '@tanstack/solid-start'

export const startInstance = createStart(() => ({
  defaultSsr: false,
}))
```

*From [the Solid selective SSR guide](https://tanstack.com/start/latest/docs/framework/solid/guide/selective-ssr); the per-route `ssr: false` example is the same as the React one.*

#### ✅ Pracht — 1st-party

Set `render: "ssg" | "ssr" | "isg" | "spa"` per route in `src/routes.ts` ([rendering modes](https://pracht.resynapse.dev/docs/rendering)). Both routes in this port use `isg`.

```ts
route('/:id', './routes/book.tsx', {
  id: 'book',
  render: 'isg',
  revalidate: timeRevalidate(3600),
}),
```

*From this repo's `pracht-books/src/routes.ts` (`optimized` branch; `shell` omitted).*

#### ✅ Waku — 1st-party

Export a `getConfig` that returns `render: 'static' | 'dynamic'` per page, layout, or slice ([routing](https://waku.gg/#routing), [slices](https://waku.gg/#slices)).

```tsx
export const getConfig = async () => {
  return {
    render: 'dynamic',
  } as const;
};
```

*From this repo's `waku-books/src/pages/[id].tsx` (`optimized` branch).*

#### 🔧 Ember — Manual

SSR is app-wide in this port (`emberSsr()` from community `vite-ember-ssr`; official [FastBoot](https://github.com/ember-fastboot/ember-cli-fastboot) is also app-wide). `vite-ember-ssr` can also prerender a listed set of routes at build time (`emberSsg({ routes })`), but that is a community build step. React Router's equivalent `prerender` list is first-party, which earns it the 1st-party label. No first-party per-route render mode is documented, so there is nothing to enable. No inline example (unsourced).

### Gotchas

- With Cache Components on, the `dynamic`, `revalidate`, `fetchCache`, and `dynamicParams` exports are removed and `runtime` is unsupported; other segment config such as `maxDuration` and `ensureStatic` remains. Do not expect `export const dynamic` to work.
- TanStack `ssr: false` still runs on the client only; `'data-only'` is the middle option.
- Static modes need an adapter that can serve prerendered output on the host you deploy to.

## 10. Art-directed / modern-format images (`<picture>`)

### What it is and why it matters

A `<picture>` element lets the browser choose between formats (AVIF, WebP, JPEG) and, with `<source media>`, between differently cropped images per breakpoint. That second use is "art direction". The format decides how many bytes the user waits for, and the crop decides what they see.

### How to enable it

#### 🔧 Next — Manual

[`getImageProps()`](https://nextjs.org/docs/app/api-reference/components/image#art-direction) returns per-breakpoint props; you hand-write the `<picture>` and `<source>` elements (hence Manual). `getImageProps()` is stable (v14.1.0) and the built-in optimizer already negotiates AVIF/WebP from the `Accept` header; this feature scores only whether the framework emits a `<picture>` for you.

```jsx
const {
  props: { srcSet: desktop },
} = getImageProps({ ...common, width: 1440, height: 875, quality: 80, src: '/desktop.jpg' })
const {
  props: { srcSet: mobile, ...rest },
} = getImageProps({ ...common, width: 750, height: 1334, quality: 70, src: '/mobile.jpg' })

return (
  <picture>
    <source media="(min-width: 1000px)" srcSet={desktop} />
    <source media="(min-width: 500px)" srcSet={mobile} />
    <img {...rest} style={{ width: '100%', height: 'auto' }} />
  </picture>
)
```

*Adapted from [the image docs](https://nextjs.org/docs/app/api-reference/components/image#art-direction), where `common` is `{ alt: 'Art Direction Example', sizes: '100vw' }`.*

#### ✅ Nuxt — 1st-party

[`<NuxtPicture>`](https://nuxt.com/modules/image/usage/nuxt-picture) serves modern formats with a fallback via `@nuxt/image`; its docs say it does not support multiple image sources, so there is no breakpoint art direction.

```vue
<NuxtPicture
  format="avif,webp"
  src="/nuxt-icon.png"
/>
```

*From [the NuxtPicture docs](https://nuxt.com/modules/image/usage/nuxt-picture).*

#### ✅ SvelteKit — 1st-party

[`enhanced:img`](https://svelte.dev/docs/kit/images) (local files only) is replaced at build time by an `<img>` wrapped in a `<picture>` with multiple formats and sizes; that is modern formats, not breakpoint art direction. Setup is the plugin line shown under [Image pipeline](#3-image-pipeline):

```svelte
<enhanced:img src="./path/to/your/image.jpg" alt="An alt text" />
```

*From [the images docs](https://svelte.dev/docs/kit/images).*

#### ✅ SolidStart — 1st-party

`SolidImage` from the Solid team's [`@solidjs/image`](https://github.com/solidjs/solid-image) renders a `<picture>` with one `<source>` per output format (default `webp` + `jpeg`, AVIF available) and a merged `srcset`; that is modern formats and sizes, not breakpoint art direction. The package is documented in its README only, not on docs.solidjs.com. This port uses it for covers, with host-CDN variants in place of build-time files. No inline example (unsourced).

#### 🔧 TanStack Start (React) — Manual

Nothing to enable: no first-party `<picture>` component is documented ([production checklist](https://tanstack.com/start/latest/docs/framework/react/guide/production-checklist)). Third-party `@unpic/react` exports a [`<Source>`](https://unpic.pics/img/react/) component (`media`, `type`) for use inside a hand-written `<picture>`; this port does not use it, and because the `<picture>` is still hand-written the cell stays Manual, as for Next's `getImageProps()`. No inline example (unsourced).

#### 🔧 TanStack Start (Solid) — Manual

Same as React ([checklist](https://tanstack.com/start/latest/docs/framework/react/guide/production-checklist)), with `@unpic/solid`. No inline example (unsourced).

#### 🔧 Pracht — Manual

[`@pracht/image`](https://pracht.resynapse.dev/docs/images) emits `srcset`/`sizes`; `getImageProps()` likewise returns plain `img` attributes, with no `<picture>` component. Hand-write the `<picture>` from those attributes, as in the Next snippet above. No Pracht-specific inline example (unsourced).

#### 🔧 Waku — Manual

No first-party support is documented ([migration guide](https://waku.gg/guides/migrating-from-nextjs)). Use a plain `<img>`; any `<picture>` would be hand-written. No inline example (unsourced).

#### 🔧 Ember — Manual

The [Vite guide](https://guides.emberjs.com/release/build-tools/vite) covers build setup only, and no first-party support is documented. Use a plain `<img>`, or write the `<picture>` by hand. No inline example (unsourced).

### Gotchas

- Neither `<NuxtPicture>` nor `enhanced:img` does breakpoint art direction; they only negotiate formats and sizes.
- Hand-written `<picture>` still needs `width`/`height` on the `<img>` (and on each `<source>` when the art-directed crops differ in aspect ratio) to avoid layout shift, plus `sizes` so the browser picks the right `srcset` candidate.

## 11. Fine-grained client reactivity

### What it is and why it matters

Fine-grained reactivity limits how much work a state change causes, so only the parts of the UI that read the changed value update. Solid, Svelte, and Marko go furthest and write straight to the affected DOM nodes. Vue and Angular update at component granularity (Vue diffs a compiler-optimized virtual DOM), and Qwik falls back to a vDOM for structural changes. React gets there with the first-party [React Compiler](https://react.dev/learn/react-compiler), which memoizes components, values, and JSX at build time so a state change skips the parts of the tree whose inputs did not change. It changes what an interaction costs after the page has loaded, so it should show up in INP and in memory on long-lived pages. It does nothing for first paint.

### How to enable it

#### ✅ Next — 1st-party

Turn on the first-party [React Compiler](https://react.dev/learn/react-compiler) with [`reactCompiler: true`](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactCompiler) (stable since v16.0.0; enabled in this port). Next runs it through the Babel plugin and applies it only to files with JSX or hooks. Next 16.5 also has an experimental native Rust build of the compiler, `experimental.turbopackRustReactCompiler: true`, used alongside `reactCompiler: true`.

```ts
const nextConfig: NextConfig = {
  reactCompiler: true,
};
```

*From this repo's `next-books/next.config.ts` (`optimized` branch; other options omitted).*

#### ✅ Nuxt — 1st-party

Vue's [`ref`/`reactive`](https://vuejs.org/guide/essentials/reactivity-fundamentals) tracks dependencies and updates the affected effects. Nothing to enable.

```ts
const value = ref('');
```

*From this repo's `nuxt-books/app/components/BookSearch.vue` (`optimized` branch).*

#### ✅ SvelteKit — 1st-party

[Runes](https://svelte.dev/docs/svelte/what-are-runes) (`$state`, `$derived`, `$effect`). Dependencies are picked up at runtime from whatever a [`$derived`](https://svelte.dev/docs/svelte/$derived) or `$effect` reads, not by compile-time analysis, and `$state` proxies trigger granular updates. Nothing to enable.

```ts
let isOpen = $state(false);
```

*From this repo's `svelte-books/src/lib/features/book/components/MobileBookSidebar.svelte` (`optimized` branch).*

#### ✅ SolidStart — 1st-party

Solid's [signals](https://docs.solidjs.com/concepts/reactivity) write updates to the DOM directly, without re-running components.

```tsx
const [isOpen, setIsOpen] = createSignal(false);
```

*From this repo's `solid-books/src/components/mobile-book-sidebar.tsx` (`optimized` branch).*

#### ✅ TanStack Start (React) — 1st-party

React; the first-party [React Compiler](https://react.dev/learn/react-compiler) is added as a Babel preset to the React Vite plugin. It is not enabled in this port (`vite.config.ts` calls `viteReact()` with no compiler preset).

#### ✅ TanStack Start (Solid) — 1st-party

[Signals](https://docs.solidjs.com/concepts/reactivity); updates write to the DOM directly (the same `createSignal` shown for SolidStart).

#### ✅ Pracht — 1st-party

Preact; [signals](https://preactjs.com/guide/v11/signals/) are an opt-in `@preact/signals` package from the Preact team. We count it as first-party the way Vue's reactivity is for Nuxt, although Pracht's own docs do not mention it. This port does not use them, and no inline example was sourced (unsourced).

#### ✅ Waku — 1st-party

React; the first-party [React Compiler](https://react.dev/learn/react-compiler) is enabled via a Babel preset (on both `main` and `optimized` in this port).

```ts
plugins: [tailwindcss(), react(), babel({ presets: [reactCompilerPreset()] })],
```

*From this repo's `waku-books/waku.config.ts` (`optimized` branch).*

#### ✅ Ember — 1st-party

`@tracked` [autotracking](https://guides.emberjs.com/release/in-depth-topics/autotracking-in-depth/).

```js
export default class SidebarService extends Service {
  @tracked isOpen = false;
}
```

*From this repo's `ember-books/app/services/sidebar.js` (`optimized` branch; methods omitted).*

### Gotchas

- The React Compiler is opt-in for every React framework here: nothing changes until you add it to the build.
- This row says nothing about first paint, so do not read it as a loading-speed feature.

## 12. Built-in bundle analysis

### What it is and why it matters

A bundle analyzer shows which modules make up each JavaScript bundle so you can find large dependencies. The feature tests ran an analyzer in each of the 15 tested ports (for example `next experimental-analyze`, `nuxt analyze` and `pracht build --analyze`). The rest of this section is about capability. Vite DevTools ships [DevTools for Rolldown](https://devtools.vite.dev/rolldown/#features) (`@vitejs/devtools-rolldown`), an ecosystem-level analyzer for production builds on Vite 8+. It is available to the ports on Vite 8 (not the Qwik and Fresh ports, which are on Vite 7) and is not counted in these labels.

### How to enable it

#### ✅ Next — 1st-party

The Turbopack bundle analyzer ([guide](https://nextjs.org/docs/app/guides/package-bundling)) shipped in v16.1 as `next experimental-analyze` and is `next analyze` as of v16.4.0 (the old name remains an alias). It opens the Turbopack module graph with per-route client/server filtering; `--output` saves a static report and `next analyze export` (v16.4.0+) streams the saved data. This port runs 16.5.0 and uses `next analyze`. The same guide covers the `@next/bundle-analyzer` plugin for webpack builds.

```bash
npx next analyze
npx next analyze --output
```

*From [the package bundling guide](https://nextjs.org/docs/app/guides/package-bundling).*

#### ✅ Nuxt — 1st-party

[`nuxt analyze`](https://nuxt.com/docs/4.x/api/commands/analyze) builds the app and serves client and Nitro reports; `--json` writes machine-readable output.

```bash
npx nuxt analyze [ROOTDIR] [--serve] [--prerender] [--json]
```

*Adapted from [the analyze command docs](https://nuxt.com/docs/4.x/api/commands/analyze) (other flags omitted).* With Nuxt 5 behavior the Nitro report needs `rollup-plugin-visualizer`. The non-experimental [`build.analyze`](https://nuxt.com/docs/4.x/api/nuxt-config#analyze) config option also writes a client-bundle report during a normal `nuxt build`; with the default Vite builder it loads the community `rollup-plugin-visualizer`, which must be installed in the project (optional peer dependency). The analyze docs page says \"(experimental)\"; the Nuxt team has clarified that this refers to the command's CLI options, not the analyzer, which is stable.

#### 🧪 SvelteKit — Third-party

No built-in analyzer; the [performance docs](https://svelte.dev/docs/kit/performance) suggest [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer) in `vite.config.ts`. Not configured in this port. The docs show no config snippet for it (unsourced).

#### 🧪 SolidStart — Third-party

No first-party analyzer is documented ([archived SolidStart v2 docs](https://v1.solidjs.com/solid-start/v2/building-your-application/static-assets) cover asset handling but no analysis step); you would add [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer), which is not configured here. No inline example (unsourced).

#### 🧪 TanStack Start (React) — Third-party

No first-party analyzer is documented ([production checklist](https://tanstack.com/start/latest/docs/framework/react/guide/production-checklist)); use [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer), which is not configured in this port. No inline example (unsourced).

#### 🧪 TanStack Start (Solid) — Third-party

No first-party analyzer is documented (the [Solid hosting guide](https://tanstack.com/start/latest/docs/framework/solid/guide/hosting) documents no analyzer); use [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer), which is not configured in this port. No inline example (unsourced).

#### ✅ Pracht — 1st-party

[`pracht build --analyze`](https://pracht.resynapse.dev/docs/performance) prints per-route gzip and raw sizes, and `--json` gives the same to scripts. Per-route `budgets` can fail the build (`--no-budget-fail` opts out; [CLI](https://pracht.resynapse.dev/docs/cli)).

```bash
pracht build --analyze
```

*From [the performance guide](https://pracht.resynapse.dev/docs/performance).*

#### 🧪 Waku — Third-party

No first-party analyzer is documented ([migration guide](https://waku.gg/guides/migrating-from-nextjs) covers none); use [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer), which is not configured here. No inline example (unsourced).

#### 🧪 Ember — Third-party

Embroider's [Analyzing Bundles](https://github.com/embroider-build/embroider/blob/main/docs/analyzing.md) page says no Ember-specific analysis tooling is provided and points to Vite's performance guide and the community `vite-bundle-visualizer` (a CLI over [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer)); not configured here. [ember-cli-bundle-analyzer](https://github.com/simonihmig/ember-cli-bundle-analyzer) covers classic and webpack builds. No inline example (unsourced).

### Gotchas

- Run the analyzer against a production build; development bundles are not representative.
- Check each tool's own caveats: Astro's recipe, for instance, warns that a visualizer report may not match what the client downloads.

## 13. Third-party script strategies

### What it is and why it matters

Third-party scripts (analytics, chat widgets, tag managers) compete with your own code. A loading strategy says when each one loads, for example before hydration, after hydration, or at browser idle time. No first-party script primitive is documented for most frameworks here, so ordering and deferral are left to the app.

### How to enable it

#### ✅ Next — 1st-party

Use [`next/script`](https://nextjs.org/docs/app/api-reference/components/script) with `beforeInteractive`, `afterInteractive`, and `lazyOnload` strategies for the App Router. `worker` is experimental, `pages/`-only, and needs `experimental.nextScriptWorkers`. The experimental `@next/third-parties` ([guide](https://nextjs.org/docs/app/guides/third-party-libraries)) wraps common embeds.

```tsx
import Script from 'next/script'

export default function Page() {
  return (
    <>
      <Script src="https://example.com/script.js" strategy="lazyOnload" />
    </>
  )
}
```

*From [the Script docs](https://nextjs.org/docs/app/api-reference/components/script).*

#### ✅ Nuxt — 1st-party

`@nuxt/scripts` is a separate official module ([modules page](https://nuxt.com/modules/scripts), [GitHub](https://github.com/nuxt/scripts)) with per-script strategy and proxying; [`useScript`](https://scripts.nuxt.com/docs/api/use-script)'s `partytown` option loads a script in a web worker and needs `@nuxtjs/partytown` installed and configured separately.

```ts
const { onLoaded, onError, status } = useScript('https://example.com/sdk.js')
```

*From [the useScript docs](https://scripts.nuxt.com/docs/api/use-script).*

#### 🧪 SvelteKit — Third-party

No first-party script primitive is documented; the [performance docs](https://svelte.dev/docs/kit/performance) point to [Partytown's SvelteKit integration](https://partytown.qwik.dev/sveltekit/) (community package `@qwik.dev/partytown`) for running third-party scripts in a web worker. Otherwise add the tag in [`app.html`](https://svelte.dev/docs/kit/project-structure) or a component and manage ordering yourself. Not configured in this port. No inline example (unsourced).

#### 🔧 SolidStart — Manual

No first-party script-loading strategy is documented ([head and metadata](https://docs.solidjs.com/building-apps/head-and-metadata)); `Script` from `@solidjs/meta` only emits a `<script>` tag ([reference](https://docs.solidjs.com/reference/solid-meta/script)). Nothing to enable. No inline example (unsourced).

#### 🔧 TanStack Start (React) — Manual

Route `head().scripts`, `<Scripts/>`, and `ScriptOnce` emit or run tags but have no loading-strategy API ([production checklist](https://tanstack.com/start/latest/docs/framework/react/guide/production-checklist) only says to review third-party scripts). You wire the tag by hand:

```tsx
head: () => ({
  scripts: [{ children: themeScript }],
}),
```

*From this repo's `tanstack-books/src/routes/__root.tsx` (`optimized` branch; here an inline theme script, but the same field emits any script tag).*

#### 🔧 TanStack Start (Solid) — Manual

Same as React ([Solid hosting guide](https://tanstack.com/start/latest/docs/framework/solid/guide/hosting) lists no script API); the same `scripts: [{ children: themeScript }]` field is used in `tanstack-solid-books/src/routes/__root.tsx`.

#### ✅ Pracht — 1st-party

Use [`<Script>`](https://pracht.resynapse.dev/docs/head) from `@pracht/core` with `strategy="beforeHydration" | "afterHydration" (default) | "idle" | "visible"`. On `hydration: "none"` routes only `beforeHydration` runs. This port does not use it; its only script is an inline theme script in the shell's `head()`.

```tsx
import { Script } from "@pracht/core";
// ...
<Script strategy="idle" src="https://example.com/chat-widget.js" />
```

*Adapted from [the head and headers docs](https://pracht.resynapse.dev/docs/head).*

#### 🔧 Waku — Manual

The [migration guide](https://waku.gg/guides/migrating-from-nextjs) documents no `next/script` equivalent; nothing to enable. No inline example (unsourced).

#### 🔧 Ember — Manual

The [Vite guide](https://guides.emberjs.com/release/build-tools/vite) covers build setup only and no first-party script primitive is documented; use a script tag in `index.html` or an addon. No inline example (unsourced).

### Gotchas

- Next's `worker` strategy is experimental and `pages/`-only.
- Nuxt's `partytown` option needs `@nuxtjs/partytown` installed and configured separately.
- Without a strategy API, ordering and deferral are your job: put `async`/`defer` and placement choices in the tag yourself.

## 14. Portable multi-host deployment

### What it is and why it matters

A host adapter builds your app into the shape a platform expects (Node server, serverless functions, edge Worker). A portable framework ships adapters or presets for several hosts, so you can switch without rewriting. Switching hosts still means work the adapter does not cover, which is one reason this repo hand-writes host-specific caches.

### How to enable it

#### 🧪 Next — Third-party

Next has a stable [Adapter API](https://nextjs.org/docs/app/api-reference/config/next-config-js/adapterPath) (`adapterPath`, v16.2+) with verified Vercel and Bun adapters. Cloudflare and Netlify "are working on verified adapters" ([deploying](https://nextjs.org/docs/app/getting-started/deploying)) and use their own integrations today: [OpenNext](https://opennext.js.org/) for Cloudflare and `@netlify/plugin-nextjs` for Netlify in this port. [`output: 'standalone'`](https://nextjs.org/docs/app/api-reference/config/next-config-js/output) covers self-hosting, though this port does not set it.

```js
const nextConfig = {
  adapterPath: require.resolve('./my-adapter.js'),
}
```

*Adapted from [the adapterPath docs](https://nextjs.org/docs/app/api-reference/config/next-config-js/adapterPath).*

#### ✅ Nuxt — 1st-party

Nitro [`presets`](https://nitro.build/deploy) cover every host this repo targets (Node, Vercel, Netlify, Cloudflare). Vercel and Netlify auto-detect their presets, and you set the Workers one yourself:

```ts
nitro: {
  preset: isCloudflare ? 'cloudflare_module' : undefined,
},
```

*From this repo's `nuxt-books/nuxt.config.ts` (`optimized` branch).*

#### ✅ SvelteKit — 1st-party

Pick an [`adapter`](https://svelte.dev/docs/kit/adapters) for Node, Vercel, Netlify, Cloudflare, or static output.

```ts
const adapter = isCloudflare
  ? cloudflareAdapter
  : process.env.NETLIFY
    ? netlifyAdapter
    : vercelAdapter;
// ...
sveltekit({ adapter: adapter() })
```

*From this repo's `svelte-books/vite.config.ts` (`optimized` branch; other options omitted).*

#### 🧪 SolidStart — Third-party

Use Nitro v3 presets, or the host-maintained `@cloudflare/vite-plugin` / `@netlify/vite-plugin`; all three are documented in the Solid deployment guides ([SolidStart v2 deployment plugins](https://v1.solidjs.com/solid-start/v2/guides/deployment-plugins); [Solid 2 start mode](https://docs.solidjs.com/building-apps/deployment), which also emits its own Node server via `start.nodeServer`). None of them is maintained by the Solid team, so the cell is scored Third-party, as for React Router's host-maintained integrations.

```ts
nitro({
  ...(process.env.CLOUDFLARE || process.env.WORKERS_CI
    ? { preset: "cloudflare_module" }
    : {}),
}),
```

*From this repo's `solid-books/vite.config.ts` (`optimized` branch; host image config omitted).*

#### 🧪 TanStack Start (React) — Third-party

Nitro presets (a separate project, `nitrojs/nitro`) plus the host-maintained Cloudflare (`@cloudflare/vite-plugin`) and Netlify (`@netlify/vite-plugin-tanstack-start`) Vite plugins, which the TanStack [hosting](https://tanstack.com/start/latest/docs/framework/react/guide/hosting) guide documents as its official setups; none of the three is published by TanStack. This port implements all three branches; it scores Third-party by the same rule as React Router and Next.

```ts
if (isCloudflare) {
  const { cloudflare } = await import('@cloudflare/vite-plugin')
  plugins.push(cloudflare({ viteEnvironment: { name: 'ssr' } }))
} else if (isNetlify) {
  const netlify = (await import('@netlify/vite-plugin-tanstack-start')).default
  plugins.push(netlify())
} else {
  plugins.push(nitro())
}
```

*From this repo's `tanstack-books/vite.config.ts` (`optimized` branch; Nitro `rollupConfig` option omitted).*

#### 🧪 TanStack Start (Solid) — Third-party

The same options, Nitro plus host-maintained plugins ([hosting](https://tanstack.com/start/latest/docs/framework/solid/guide/hosting)), scored Third-party as for the React variant; this port implements all three branches with the same Cloudflare / Netlify / Nitro structure in `tanstack-solid-books/vite.config.ts` (`optimized` branch).

#### ✅ Pracht — 1st-party

Use [`adapters`](https://pracht.resynapse.dev/docs/adapters) for Node, Vercel, Netlify, and Cloudflare.

```ts
const adapter = isCloudflare
  ? cloudflareAdapter()
  : process.env.NETLIFY
    ? netlifyAdapter()
    : vercelAdapter();
// ...
pracht({ adapter, inlineCss: true })
```

*From this repo's `pracht-books/vite.config.ts` (`optimized` branch; other plugins omitted).*

#### ✅ Waku — 1st-party

Use [`adapters`](https://waku.gg/#deployment) for Node, Vercel, Netlify, and Cloudflare, plus experimental Deno, Bun, and AWS Lambda adapters.

```sh
NETLIFY=1 npm run build
CLOUDFLARE=1 npm run build
```

*From [the Waku deployment docs](https://waku.gg/#deployment).*

#### 🔧 Ember — Manual

Embroider/Vite ([guide](https://guides.emberjs.com/release/build-tools/vite)) plus a community SSR layer (`vite-ember-ssr` here; in this port only the Node server and the Vercel function server-render, while the Netlify and Cloudflare deploys serve a static SPA shell plus API functions). Official [FastBoot](https://github.com/ember-fastboot/ember-cli-fastboot) 6.0.0 documents Ember CLI builds only; Vite-app support is an open draft PR. No first-party host adapters are documented (FastBoot's deploy page covers a Node app server plus Heroku- and community-maintained AWS integrations, not Vercel, Netlify, or Cloudflare), so there is nothing to enable. No inline example (unsourced).

### Gotchas

- Presets and adapters change the build output, not your caching: this repo still hand-writes host-specific caches (see [data and HTML caching](#4-data-and-html-caching)).
- Some host features are experimental or maintained by the host (Next on Cloudflare/Netlify; the Cloudflare and Netlify Vite plugins used by SolidStart and TanStack Start; Waku's Deno, Bun, and Lambda adapters).

## 15. Service worker / offline support

### What it is and why it matters

A service worker is a script the browser keeps between visits. It can answer requests from a cache it filled earlier, so on repeat visits it can serve the built JS and CSS without a network round trip and keep pages working offline. It does nothing for a first visit, because it installs after the page has loaded. The row is 1st-party when the framework builds and registers a service worker and gives it the list of built assets to precache.

### How to enable it

#### 🧪 Next — Third-party

Next has no service worker build step. Its [PWA guide](https://nextjs.org/docs/app/guides/progressive-web-apps) hand-writes `public/sw.js` for push notifications and names the community [Serwist](https://serwist.pages.dev/docs/next) package for offline caching. `@serwist/next` wraps the Next config, compiles your worker, and injects the precache list. Next's own experimental `useOffline` hook retries failed navigations once the network returns; it is not a service worker.

```js
import withSerwistInit from "@serwist/next";

const withSerwist = withSerwistInit({
  swSrc: "app/sw.ts",
  swDest: "public/sw.js",
});

export default withSerwist({
  // Your Next.js config
});
```

*Adapted from [the Serwist getting-started guide](https://serwist.pages.dev/docs/next/getting-started) (revision and offline-fallback entries omitted).*

#### 🧪 Nuxt — Third-party

Add the community [`@vite-pwa/nuxt`](https://vite-pwa-org.netlify.app/frameworks/nuxt) module (listed in the [Nuxt modules directory](https://nuxt.com/modules/vite-pwa-nuxt)). It generates the service worker and the precache manifest with Workbox and registers it.

```ts
export default defineNuxtConfig({
  modules: ['@vite-pwa/nuxt'],
  pwa: {
    /* PWA options */
  },
})
```

*From [the Vite PWA Nuxt docs](https://vite-pwa-org.netlify.app/frameworks/nuxt).*

#### ✅ SvelteKit — 1st-party

Create `src/service-worker.js` (or `src/service-worker/index.ts`). SvelteKit bundles it and registers it automatically, and the [`$service-worker`](https://svelte.dev/docs/kit/service-workers) module gives it the built files, the static files, and a version string.

```js
import { build, files, version } from '$service-worker';

const CACHE = `cache-${version}`;
const ASSETS = [...build, ...files];
```

*Adapted from [the SvelteKit service workers docs](https://svelte.dev/docs/kit/service-workers) (the `install`, `activate`, and `fetch` handlers that use these are omitted).*

#### 🔧 SolidStart — Manual

No service worker support is documented. Put a hand-written `sw.js` in `public/` ([styling and assets](https://docs.solidjs.com/building-apps/styling-and-assets)) and register it yourself; the worker has no list of built assets unless you generate one. No inline example (unsourced).

#### 🔧 TanStack Start (React) — Manual

No service worker or offline guide exists in the [TanStack Start docs](https://tanstack.com/start/latest/docs/framework/react/overview). Hand-write the worker and register it from the root route. No inline example (unsourced).

#### 🔧 TanStack Start (Solid) — Manual

No service worker or offline guide exists in the [Solid variant's docs](https://tanstack.com/start/latest/docs/framework/solid/overview). Hand-write the worker and register it from the root route. No inline example (unsourced).

#### 🔧 Pracht — Manual

No service worker support is documented in the [Pracht docs](https://pracht.resynapse.dev/docs/performance). Hand-write the worker, serve it from `public/`, and register it from the shell. No inline example (unsourced).

#### 🔧 Waku — Manual

No service worker support is documented. Put a hand-written worker in the [`public` folder](https://waku.gg/#static-assets) and register it from a client component. No inline example (unsourced).

#### 🔧 Ember — Manual

No first-party service worker is documented in the [Ember guides](https://guides.emberjs.com/release/). The community [`ember-service-worker`](https://github.com/DockYard/ember-service-worker) addon was last published in 2020 (9.0.1) and plugs into the classic Ember CLI build, which this Vite port does not use. No inline example (unsourced).

### Gotchas

- A service worker has no effect on a first visit, and a cache-first worker can keep serving an old build. Version the cache name (SvelteKit's `version`) and delete old caches on `activate`.
- Precaching every built file downloads routes the visitor may never open.
- The generic `vite-plugin-pwa` works in any Vite build but is built around a static `index.html`. An SSR app still has to wire the navigation fallback by hand, so it is credited only where a framework-specific package exists (`@vite-pwa/nuxt`, `@vite-pwa/astro`).
- Service workers need HTTPS (or `localhost`), and most integrations disable them in dev.

## 16. CSS code splitting

### What it is and why it matters

CSS code splitting means a page loads the styles for the routes and components it renders, not one stylesheet for the whole app. A stylesheet in `<head>` blocks rendering, so rules for other pages add download and parse time before first paint. The row is 1st-party when the framework splits CSS by route or by component and the server HTML links or inlines only the styles the matched page uses. Styles that ship with a lazily loaded component count as well. It is Manual when the build produces one stylesheet for every page. The label says what the framework does with CSS you import from a route or component. An app that keeps all its CSS in one global file, as most Tailwind apps do, loads one stylesheet under any label.

### How to enable it

#### ✅ Next — 1st-party

Nothing to enable. CSS Modules and CSS files imported from a layout or page are bundled per route ([CSS guide](https://nextjs.org/docs/app/getting-started/css)). The [`cssChunking`](https://nextjs.org/docs/app/api-reference/config/next-config-js/cssChunking) option controls how those files are merged into chunks, and "lets a route load close to only the CSS it needs". The option sits under `experimental`, but `true` is the default and it only tunes merging.

```ts
import type { NextConfig } from 'next'

const nextConfig = {
  experimental: {
    cssChunking: true, // default
  },
} satisfies NextConfig

export default nextConfig
```

*From [the `cssChunking` reference](https://nextjs.org/docs/app/api-reference/config/next-config-js/cssChunking).*

#### ✅ Nuxt — 1st-party

Nothing to enable. A component's `<style>` block, and any CSS file the component imports, is built with that component's chunk, and the renderer adds only the styles of the components the page renders ([styling](https://nuxt.com/docs/4.x/getting-started/styling)). [`features.inlineStyles`](https://nuxt.com/docs/4.x/api/nuxt-config#inlinestyles) puts those styles in the HTML instead of linking them. Stylesheets in the `css` array of `nuxt.config` go on every page.

```vue
<template>
  <div class="example">hello world</div>
</template>

<style scoped>
.example {
  color: red;
}
</style>
```

*Adapted from [the Nuxt styling docs](https://nuxt.com/docs/4.x/getting-started/styling).*

#### ✅ SvelteKit — 1st-party

Nothing to enable. [`output.bundleStrategy`](https://svelte.dev/docs/kit/configuration#output) defaults to `'split'`, which builds several `.js` and `.css` files that load as the user navigates. `'single'` builds one of each for the whole app, and `'inline'` puts them in the HTML. The option has existed since SvelteKit 2.13.

```js
// svelte.config.js
export default {
  kit: {
    output: {
      bundleStrategy: 'split' // default
    }
  }
};
```

*Adapted from [the SvelteKit configuration reference](https://svelte.dev/docs/kit/configuration#output).*

#### ✅ SolidStart — 1st-party

Nothing to enable. Import a CSS file or CSS module from a route component; the build emits a stylesheet per lazy route chunk, and the server HTML links only the matched routes' stylesheets. The [styling and assets](https://docs.solidjs.com/building-apps/styling-and-assets) page shows the imports but does not describe the split, so this cell rests on a scratch build (see [Lower-confidence claims](#lower-confidence-claims)). No inline example (unsourced).

#### ✅ TanStack Start (React) — 1st-party

Nothing to enable. Import the CSS from the route that needs it. Start records the CSS each route chunk emits, and [`HeadContent`](https://tanstack.com/start/latest/docs/framework/react/guide/css-styling) renders stylesheet links for the matched routes only. Import in a leaf route "to load it only when that route is matched". A stylesheet imported with `?url` in the root route's `head()` is on every page.

```tsx
// src/routes/index.tsx
import { createFileRoute } from '@tanstack/react-router'
import '../styles/global.css'

export const Route = createFileRoute('/')({
  component: Home,
})

function Home() {
  return <div className="global-container">Global CSS</div>
}
```

*From [the TanStack Start CSS styling guide](https://tanstack.com/start/latest/docs/framework/react/guide/css-styling).*

#### ✅ TanStack Start (Solid) — 1st-party

The same. The [Solid guide](https://tanstack.com/start/latest/docs/framework/solid/guide/css-styling) is the React page with the package name changed to `@tanstack/solid-start`, so its example is the React one above.

#### ✅ Pracht — 1st-party

Nothing to enable. "Each page links the CSS imported by its route, its shell, and the islands it rendered" ([styling](https://pracht.resynapse.dev/docs/styling)). Setting Vite's `build.cssCodeSplit: false` fails the build, and `pracht inspect build` lists the stylesheets each route links.

```tsx
// src/routes/home.tsx
import styles from "./home.module.css";

export default function Home() {
  return (
    <section class={styles.hero}>
      <h1 class={styles.title}>Welcome</h1>
    </section>
  );
}
```

*From [the Pracht styling docs](https://pracht.resynapse.dev/docs/styling).*

#### ✅ Waku — 1st-party

Nothing to enable. Import a CSS file or CSS module from a page or component; the build emits a stylesheet per page, and the HTML links only the stylesheets of the page it renders, including the CSS of its client components. The [styling docs](https://waku.gg/#styling) do not describe the split, so this cell rests on a scratch build (see [Lower-confidence claims](#lower-confidence-claims)). No inline example (unsourced).

#### 🔧 Ember — Manual

No CSS splitting is documented. The app has one stylesheet, `app/styles/app.css`, linked from `index.html` on every page. Embroider's `splitAtRoutes` splits JavaScript by route, not CSS, and the [Vite guide](https://guides.emberjs.com/release/build-tools/vite) covers build setup only. To split by hand, import a route's stylesheet from that route's lazy module and add the `<link>` yourself. No inline example (unsourced).

### Gotchas

- Splitting only helps CSS that is imported from a route or component. One global stylesheet, including a Tailwind build, stays one file.
- More, smaller stylesheets mean more requests. Next merges CSS chunks by default and Astro inlines chunks under 4 kB for this reason.
- A stylesheet imported in a root layout, or listed in a global config array (Nuxt `css`, Angular `styles`), loads on every page whatever the framework splits.
- CSS imported only from a lazily loaded component arrives with that component's JavaScript, so it is not in the server HTML and the component can paint unstyled first. TanStack Start's guide says this for `import()` and `React.lazy`.
- Split files can load in a different order from one page to the next, so rules of equal specificity may win differently. Scoped styles and CSS Modules avoid this; Next has `cssChunking: 'strict'` (webpack only) for it.

## Agentic and SEO features

The tables above score speed. This one scores what a framework gives you so that crawlers and AI agents can find, read and use a site, and so that coding agents can build with the framework: per-route metadata, a sitemap, `robots.txt`, LLM-readable content, forms that work without JavaScript, coding-agent tooling, social images, and JSON-LD structured data. The legend and points are the same (1st-party 2, Experimental/Third-party/Skill 1, Manual 0). For `robots.txt`, `sitemap.xml` and `llms.txt`, a file the official default starter ships counts as 1st-party, even if the file is static.

> **Scoring note:** This is a separate score (max 16). It is not part of the [completeness ranking](#completeness-score-and-ranking), which counts speed features only.

| Item | Next | Nuxt | SvelteKit | SolidStart | TanStack Start (React) | TanStack Start (Solid) | Pracht | Waku | Ember |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Per-route metadata | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🧪 Third-party |
| Sitemap | ✅ 1st-party | 🧪 Third-party | 🧪 Third-party | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | 🧪 Skill | 🔧 Manual | 🔧 Manual |
| robots.txt | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🧪 Skill | ✅ 1st-party | ✅ 1st-party |
| LLM-readable content (llms.txt / markdown) | 🧪 Third-party | ✅ 1st-party | 🧪 Third-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual |
| No-JS form actions | ✅ 1st-party | 🧪 Third-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual |
| Coding-agent support | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🧪 Experimental | 🧪 Third-party |
| Social images | ✅ 1st-party | 🧪 Third-party | 🧪 Third-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🧪 Third-party | 🔧 Manual |
| JSON-LD structured data | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual |
| **Score (max 16)** | **14** | **12** | **12** | **6** | **8** | **8** | **10** | **8** | **4** |

WebMCP (a page registering tools for an in-browser agent through `navigator.modelContext`) is not scored: only Nuxt and Angular (both experimental) and Pracht have helpers of their own. It is listed under each framework's unscored extras.

## 17. Per-route metadata

### What it is and why it matters

Each page needs its own `<title>`, description, canonical URL and Open Graph tags in the HTML the server sends. Search engines, link unfurlers (chat apps, social sites) and AI crawlers read that first response, and most of them do not run JavaScript, so tags set after hydration are often missed. The row is 1st-party when the framework, or the UI library it renders with, documents a way for a route to set these tags from its own data into the server-rendered `<head>`. A page that writes its own `<head>` (Astro) or a UI-library primitive that hoists `<title>` and `<meta>` into the head (React 19, `<svelte:head>`) counts.

### How to enable it

#### ✅ Next — 1st-party

A static `metadata` export or `generateMetadata()` (which can await route params and fetched data) sets title, description, `alternates.canonical` and `openGraph` per route. Next renders them into the server HTML head. ([generate-metadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata))

#### ✅ Nuxt — 1st-party

`useHead`, `useSeoMeta` (title, description, ogTitle, ogImage...), `<Title>`/`<Meta>` components and `definePageMeta` set per-route head tags, rendered by Unhead during SSR. ([seo-meta](https://nuxt.com/docs/4.x/getting-started/seo-meta), [use-seo-meta](https://nuxt.com/docs/4.x/api/composables/use-seo-meta))

#### ✅ SvelteKit — 1st-party

`<svelte:head>` in a page or layout renders `<title>` and `<meta>` into the SSR head. The SEO docs recommend returning SEO data from page `load` and rendering it in the layout's `<svelte:head>`. ([seo](https://svelte.dev/docs/kit/seo))

#### ✅ SolidStart — 1st-party

Solid Meta (`@solidjs/meta`: `<Title>`, `<Meta>`, `<Link rel="canonical">`, og:* tags) sets tags per component or page and renders them into the server-rendered head. Titles can read async data. ([head-and-metadata](https://docs.solidjs.com/building-apps/head-and-metadata))

#### ✅ TanStack Start (React) — 1st-party

A route's `head()` returns title, meta (description, Open Graph), links (canonical) and scripts from loader data, and `<HeadContent />` renders them into the SSR HTML (React). ([seo](https://tanstack.com/start/latest/docs/framework/react/guide/seo))

#### ✅ TanStack Start (Solid) — 1st-party

A route's `head()` returns title, meta (description, Open Graph), links (canonical) and scripts from loader data, and `<HeadContent />` renders them into the SSR HTML (Solid). ([seo](https://tanstack.com/start/latest/docs/framework/solid/guide/seo))

#### ✅ Pracht — 1st-party

A route's `head({ data })` export returns title, meta (description, og:*) and link (canonical) from loader data, and Pracht renders them into the SSR head. ([head](https://pracht.resynapse.dev/docs/head))

#### ✅ Waku — 1st-party

Pages and layouts use React 19 hoisting of `<title>`, `<meta>` and `<link>`, which is rendered on the server. Waku merges title, description and single-value og:* so the page wins over the layout in the served HTML. ([metadata](https://waku.gg/guides/metadata))

#### 🧪 Ember — Third-party

The default app blueprint ships ember-page-title ({{pageTitle}}), which renders `<title>` into the SSR `<head>`, but only the title. Description, canonical and Open Graph need ember-cli-head, a v1 addon (originally ronco's, now in the ember-fastboot org) whose README says it fills the gap 'until' Ember provides a head mechanism. vite-ember-ssr injects whatever Ember renders into `<head>`. ([ember-cli/ember-page-title](https://github.com/ember-cli/ember-page-title), [ember-fastboot/ember-cli-head](https://github.com/ember-fastboot/ember-cli-head), [evoactivity/vite-ember-ssr](https://github.com/evoactivity/vite-ember-ssr))

### Gotchas

- Tags set in a client effect or after a client-side fetch are invisible to crawlers that do not run JavaScript.
- With streaming SSR the `<head>` goes out in the first chunk, so metadata that depends on slow data has to be resolved before the shell is flushed.
- Canonical URLs should be absolute and follow the site's trailing-slash policy, or the same page is indexed under two URLs.

## 18. Sitemap

### What it is and why it matters

`sitemap.xml` lists the URLs a site wants crawled, optionally with last-modified dates. It matters most for dynamic routes (a page per book, per product) that a crawler may not reach through links. The row is 1st-party when the framework or an official package generates the sitemap (including a documented route convention such as a typed `sitemap` file) or the official starter ships one; Third-party when only a community plugin does.

### How to enable it

#### ✅ Next — 1st-party

`app/sitemap.ts` is a typed file convention that returns `MetadataRoute.Sitemap` (a static `app/sitemap.xml` also works). `generateSitemaps()` produces split sitemaps. ([sitemap](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap))

#### 🧪 Nuxt — Third-party

Nuxt core has no sitemap generator, and no `@nuxt/` module adds one. The standard choice is `@nuxtjs/sitemap` (Nuxt SEO, nuxt-modules org). Nuxt's own ecosystem page defines `@nuxtjs/` modules as 'made and maintained by community members'. ([sitemap](https://nuxt.com/modules/sitemap), [ecosystem](https://nuxt.com/docs/4.x/guide/modules/ecosystem))

#### 🧪 SvelteKit — Third-party

The SvelteKit docs only show a hand-written `src/routes/sitemap.xml/+server.js` endpoint. The community package `super-sitemap` (jasongitmail, 2.0.6) generates one. ([seo](https://svelte.dev/docs/kit/seo), [jasongitmail/super-sitemap](https://github.com/jasongitmail/super-sitemap))

#### 🔧 SolidStart — Manual

There is no sitemap generator in the Solid 2 docs, @solidjs/vite-plugin or the solid-v2 templates. The filesystem-routing reference only shows how to escape a hand-written `/[sitemap.xml]` route, and Nitro has no built-in sitemap either. ([styling-and-assets](https://docs.solidjs.com/building-apps/styling-and-assets), [basic](https://github.com/solidjs/templates/tree/main/solid-v2/basic))

#### ✅ TanStack Start (React) — 1st-party

Sitemap generation is built in: `tanstackStart({ prerender: { crawlLinks: true }, sitemap: { enabled: true, host } })` writes sitemap.xml at build time. The option is not marked experimental and is present in @tanstack/start-plugin-core. ([seo](https://tanstack.com/start/latest/docs/framework/react/guide/seo#sitemaps))

#### ✅ TanStack Start (Solid) — 1st-party

Sitemap generation is built in: `tanstackStart({ prerender: { crawlLinks: true }, sitemap: { enabled: true, host } })` writes sitemap.xml at build time. The option is not marked experimental and is present in @tanstack/start-plugin-core. ([seo](https://tanstack.com/start/latest/docs/framework/solid/guide/seo#sitemaps))

#### 🧪 Pracht — Skill

The docs have no sitemap option (we searched with `pracht docs --search sitemap`), and the docs example site generates one with its own hand-written `examples/docs/vite-plugin-sitemap.ts`. The first-party `audit-seo` agent skill (`pracht skills add audit-seo`) generates `sitemap.xml` from the route manifest, as a build-time `public/sitemap.xml` or a `src/api/sitemap.ts` route, and offers it as a draft before writing. ([audit-seo](https://pracht.resynapse.dev/skills/audit-seo/SKILL.md)) ([examples](https://pracht.resynapse.dev/docs/examples), [vite-plugin-sitemap.ts](https://github.com/JoviDeCroock/pracht/blob/main/examples/docs/vite-plugin-sitemap.ts))

#### 🔧 Waku — Manual

The docs have no sitemap feature. In issue #1753 the maintainers point to hand-writing an API route, with the website's rss.xml route as a model. ([1753](https://github.com/wakujs/waku/issues/1753), [waku.gg](https://waku.gg/))

#### 🔧 Ember — Manual

No first-party sitemap in the Ember guides, the app blueprint or vite-ember-ssr (its SSG step takes a routes list but emits no sitemap). The only community generator found, prember-sitemap-generator 0.1.1 (last published 2022), targets classic prember builds. ([evoactivity/vite-ember-ssr](https://github.com/evoactivity/vite-ember-ssr), [vite](https://guides.emberjs.com/release/build-tools/vite/))

### Gotchas

- Generators that read the route graph only see the dynamic URLs you enumerate (a prerender list or a data callback).
- Absolute URLs need the production origin in config; a build on a preview deploy can publish preview URLs.
- A sitemap holds at most 50,000 URLs (50 MB uncompressed); larger sites need a sitemap index.

## 19. robots.txt

### What it is and why it matters

`robots.txt` tells crawlers which paths they may fetch and where the sitemap is. It is also where a site allows or blocks AI crawlers by user agent (for example `GPTBot`, `ClaudeBot`). The row is 1st-party when the framework's official default starter ships a `robots.txt`, even as a static file in `public/`, or when the framework generates one (a typed route convention or an official module); Third-party when only a community plugin covers it; Manual when you add the file yourself.

### How to enable it

#### ✅ Next — 1st-party

`app/robots.ts` is a typed file convention that returns `MetadataRoute.Robots` (a static `app/robots.txt` also works). The create-next-app templates (app, app-tw) ship no robots.txt, so the label rests on the convention. ([robots](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/robots), [ts](https://github.com/vercel/next.js/tree/canary/packages/create-next-app/templates/app-tw/ts))

#### ✅ Nuxt — 1st-party

The default `npm create nuxt` template (`minimal`, default:true -> nuxt/starter branch v4) ships `public/robots.txt`. ([public](https://github.com/nuxt/starter/tree/v4/public), [minimal.json](https://github.com/nuxt/starter/blob/templates/templates/minimal.json))

#### ✅ SvelteKit — 1st-party

The default `sv create` `minimal` template ships `static/robots.txt`, and so does the `demo` template. ([static](https://github.com/sveltejs/cli/tree/main/packages/sv/src/create/templates/minimal/static))

#### 🔧 SolidStart — Manual

The default `npm create solid` -> `basic` (solid-v2) template ships only `public/favicon.ico`, and no solid-v2 template has a robots.txt. The styling-and-assets page says to put `robots.txt` in `public/` yourself. ([basic](https://github.com/solidjs/templates/tree/main/solid-v2/basic), [styling-and-assets](https://docs.solidjs.com/building-apps/styling-and-assets))

#### 🔧 TanStack Start (React) — Manual

The SEO guide says to add a static `public/robots.txt` or hand-write a `src/routes/robots[.]txt.ts` server route. The CLI base template (TanStack/cli project/base) and the start-basic example ship no robots.txt: public/ has only favicons and site.webmanifest. ([seo](https://tanstack.com/start/latest/docs/framework/react/guide/seo#robotstxt), [public](https://github.com/TanStack/router/tree/main/examples/react/start-basic/public), [base](https://github.com/TanStack/cli/tree/main/packages/create/src/frameworks/react/project/base))

#### 🔧 TanStack Start (Solid) — Manual

The SEO guide says to add a static `public/robots.txt` or hand-write a `src/routes/robots[.]txt.ts` server route. The CLI base template (TanStack/cli project/base) and the start-basic example ship no robots.txt: public/ has only favicons and site.webmanifest. ([seo](https://tanstack.com/start/latest/docs/framework/solid/guide/seo#robotstxt), [public](https://github.com/TanStack/router/tree/main/examples/solid/start-basic/public), [base](https://github.com/TanStack/cli/tree/main/packages/create/src/frameworks/solid/project/base))

#### 🧪 Pracht — Skill

create-pracht (packages/start/src/index.js) writes no public/robots.txt (only a noindex meta in one generated file), and the docs never mention robots.txt. Only the repo examples (examples/basic, cloudflare, docs) have one. The first-party `audit-seo` agent skill checks for `public/robots.txt` and, when it is missing, drafts one with a `Sitemap:` line. ([audit-seo](https://pracht.resynapse.dev/skills/audit-seo/SKILL.md)) ([index.js](https://github.com/JoviDeCroock/pracht/blob/main/packages/start/src/index.js), [getting-started](https://pracht.resynapse.dev/docs/getting-started))

#### ✅ Waku — 1st-party

The default `npm create waku` template (templates/01_basic, first in the template list) ships `public/robots.txt` (`User-agent: *`, `Disallow: /RSC/`). The 02_basic-js template does not. ([public](https://github.com/wakujs/waku/tree/main/templates/01_basic/public))

#### ✅ Ember — 1st-party

The official `ember new` blueprint (@ember/app-blueprint, which ember-cli depends on) ships files/public/robots.txt (User-agent: * / Disallow:). ([robots.txt](https://github.com/ember-cli/ember-app-blueprint/blob/main/files/public/robots.txt))

### Gotchas

- A static file in `public/` is the same on every deploy; preview deploys usually want `Disallow: /` or an `X-Robots-Tag: noindex` header, which a generated file can switch per environment.
- `robots.txt` is advisory. A client that ignores it can still fetch every path, so don't treat it as access control.
- An empty `robots.txt` allows everything, the same as having none.

## 20. LLM-readable content (llms.txt / markdown)

### What it is and why it matters

[`/llms.txt`](https://llmstxt.org) is a proposed convention: a markdown file at the site root that tells language models what the site holds and links markdown versions of its pages. Serving `.md` copies of pages, or answering `Accept: text/markdown`, does the same per page. An agent that fetches the page then gets clean text instead of HTML with scripts and navigation. The row is about the site the framework builds: 1st-party when the framework or an official package emits `llms.txt` or markdown versions of the app's own pages, Third-party when a community plugin does. A framework publishing an `llms.txt` of its own docs is not counted here; that is the coding-agent row.

### How to enable it

#### 🧪 Next — Third-party

Next has no first-party llms.txt or markdown output for the app; nextjs.org's own /docs/llms.txt and .md pages cover Next's docs. The community package `next-markdown-mirror` (Jakub Kontra) adds `createLlmsTxtHandler` / `createLlmsFullTxtHandler` route handlers. ([llms-txt](https://jakubkontra.github.io/next-markdown-mirror/docs/llms-txt), [ai-agents](https://nextjs.org/docs/app/guides/ai-agents))

#### ✅ Nuxt — 1st-party

The official `@nuxt/content` docs say that once you add the `nuxt-llms` module (nuxt-content org), `/llms.txt` is 'automatically generated and pre-rendered' from the app's content collections. ([llms](https://content.nuxt.com/docs/integrations/llms), [nuxt-content/nuxt-llms](https://github.com/nuxt-content/nuxt-llms))

#### 🧪 SvelteKit — Third-party

There is nothing first-party for the app (svelte.dev's llms.txt covers the Svelte docs). `vite-plugin-llms` (saschaseniuk), a generic community Vite plugin, lists Svelte among its supported Vite frameworks. ([saschaseniuk/vite-plugin-llms](https://github.com/saschaseniuk/vite-plugin-llms), [seo](https://svelte.dev/docs/kit/seo))

#### 🔧 SolidStart — Manual

Solid documents llms.txt/.md only for its own docs site (guides/ai-tools); nothing emits llms.txt or markdown for the app's content. ([ai-tools](https://docs.solidjs.com/guides/ai-tools))

#### 🔧 TanStack Start (React) — Manual

The GEO guide's llms.txt example is a hand-written server route (`src/routes/llms[.]txt.ts`) that returns a string. There is no generator and no markdown-per-page feature. ([llmo](https://tanstack.com/start/latest/docs/framework/react/guide/llmo))

#### 🔧 TanStack Start (Solid) — Manual

The GEO guide's llms.txt example is a hand-written server route (`src/routes/llms[.]txt.ts`) that returns a string. There is no generator and no markdown-per-page feature. ([llmo](https://tanstack.com/start/latest/docs/framework/solid/guide/llmo))

#### ✅ Pracht — 1st-party

At app level, `pracht({ llmsTxt: { origin } })` emits /llms.txt from the app graph. Routes with a `markdown` export answer `Accept: text/markdown`, SSG pages get `.md` files, and `@pracht/content` `llmsTxtArtifacts()` writes llms.txt + llms-full.txt. (The `pracht llms` command is separate: it prints an authoring guide for coding agents.) ([agents](https://pracht.resynapse.dev/docs/agents), [content](https://pracht.resynapse.dev/docs/content))

#### 🔧 Waku — Manual

waku.gg's llms.txt/llms-full.txt are hand-built routes for Waku's own docs site; nothing generates llms.txt or markdown for the app. ([llms.txt](https://waku.gg/llms.txt), [waku.gg](https://waku.gg/))

#### 🔧 Ember — Manual

No llms.txt or markdown output in the blueprint, the guides or vite-ember-ssr, and no Ember-specific community plugin was found. ([ember-cli/ember-app-blueprint](https://github.com/ember-cli/ember-app-blueprint), [evoactivity/vite-ember-ssr](https://github.com/evoactivity/vite-ember-ssr))

### Gotchas

- `llms.txt` is only a proposal, and crawlers differ in whether they read it.
- Content negotiation on `Accept` needs `Vary: Accept`, or a cache can serve markdown to browsers.
- Markdown generated from server HTML misses content rendered only on the client.

## 21. No-JS form actions

### What it is and why it matters

A no-JS form action is a form that posts to the server and works before the client JavaScript has loaded, or without it (progressive enhancement). Users on slow networks can submit before hydration finishes, and agents that fetch over HTTP or drive a browser can submit through plain form semantics. The row is 1st-party when a first-party form or action primitive is documented to work without client JavaScript; Manual when forms need a client submit handler or a hand-wired POST endpoint.

### How to enable it

#### ✅ Next — 1st-party

Pass a Server Action to `<form action={...}>`. The docs say 'Server Components support progressive enhancement by default, meaning forms that call Server Actions will be submitted even if JavaScript hasn't loaded yet or is disabled'. `next/form` `<Form>` also documents progressive enhancement. ([mutating-data](https://nextjs.org/docs/app/getting-started/mutating-data), [forms](https://nextjs.org/docs/app/guides/forms), [form](https://nextjs.org/docs/app/api-reference/components/form))

#### 🧪 Nuxt — Third-party

Nuxt has no first-party form actions. The community module `@hebilicious/form-actions-nuxt` (0.3.0) adds `/server/actions` handlers for native HTML forms 'that can be progressively enhanced'. ([form-actions](https://nuxt.com/modules/form-actions), [Hebilicious/form-actions-nuxt](https://github.com/Hebilicious/form-actions-nuxt))

#### ✅ SvelteKit — 1st-party

Form actions in `+page.server.js` take a plain `<form method="POST">`, and the docs say 'client-side JavaScript is optional'. `use:enhance` adds progressive enhancement. Form actions are not experimental; only the newer remote `form` function is. ([form-actions](https://svelte.dev/docs/kit/form-actions))

#### ✅ SolidStart — 1st-party

Server functions expose a URL that a plain `<form>` posts to before JS loads (core `createNoJSHandler`), and Solid Router `formAction` keeps forms working without JavaScript (303 redirect flow). ([progressive-enhancement](https://docs.solidjs.com/building-apps/server-functions/progressive-enhancement), [forms](https://docs.solidjs.com/guides/forms), [server-rendering](https://docs.solidjs.com/routing/solid-router/server-rendering))

#### ✅ TanStack Start (React) — 1st-party

Server functions expose a `.url` for plain HTML `<form action>` posts; the server-functions guide has a 'Progressive Enhancement' section ('Use server functions without JavaScript by leveraging the `.url` property with HTML forms'). ([server-functions](https://tanstack.com/start/latest/docs/framework/react/guide/server-functions))

#### ✅ TanStack Start (Solid) — 1st-party

Server functions expose a `.url` for plain HTML `<form action>` posts; the server-functions guide has a 'Progressive Enhancement' section ('Use server functions without JavaScript by leveraging the `.url` property with HTML forms'). ([server-functions](https://tanstack.com/start/latest/docs/framework/solid/guide/server-functions))

#### ✅ Pracht — 1st-party

`<Form>` from @pracht/core posts to an API route or capability; the Forms recipe 'keeps working with JavaScript disabled' with a retry form for no-JS visitors. ([forms](https://pracht.resynapse.dev/docs/recipes/forms))

#### ✅ Waku — 1st-party

Pass a server function to a native `<form action>`. The docs section 'Forms Without JavaScript' says that without JS the form posts to the page and Waku renders it after the action runs (the e2e tests run with javaScriptEnabled: false). ([rerender-after-actions](https://waku.gg/guides/rerender-after-actions), [server-functions](https://waku.gg/#server-functions))

#### 🔧 Ember — Manual

Ember actions are client-side event handlers ({{on 'submit'}}). There is no server action primitive, and vite-ember-ssr documents no form handling, so a no-JS POST needs a hand-wired server endpoint. ([component-state-and-actions](https://guides.emberjs.com/release/components/component-state-and-actions/), [evoactivity/vite-ember-ssr](https://github.com/evoactivity/vite-ember-ssr))

### Gotchas

- Some `Form` components cancel the native submit and post with `fetch`, so they need JavaScript even when the server side is an action.
- Without JavaScript, validation errors need a full round trip: the action has to re-render the page with the errors and the submitted values.
- Redirect after a successful POST, or a reload resubmits the form.

## 22. Coding-agent support

### What it is and why it matters

Coding-agent support is tooling from the framework team that helps AI coding agents build apps with the framework: an MCP server (for the docs or for the running dev server) or installable agent skills. Models trained before a release guess at APIs; version-matched docs and tools correct that. The row is 1st-party for a first-party MCP server or agent skills; Third-party when a community package provides it; Experimental when the only help is a generated `AGENTS.md` or agent rules, an `llms.txt` of the docs, or a pre-release version. This row says nothing about the site the framework builds; the other agentic and SEO rows cover that.

### How to enable it

#### ✅ Next — 1st-party

create-next-app writes AGENTS.md by default (`--agents-md`) and `next dev` maintains managed agent rules that point at the bundled docs in node_modules/next/dist/docs. There is a built-in `/_next/mcp` dev endpoint plus `next-devtools-mcp`, and Next.js skills you can install with `npx skills add vercel/next.js`. ([ai-agents](https://nextjs.org/docs/app/guides/ai-agents), [mcp](https://nextjs.org/docs/app/guides/mcp), [index.ts](https://github.com/vercel/next.js/blob/canary/packages/create-next-app/index.ts))

#### ✅ Nuxt — 1st-party

Nuxt hosts a docs MCP server at https://nuxt.com/mcp (HTTP transport), documented under Guide > AI alongside /llms.txt and /llms-full.txt for the docs. ([mcp](https://nuxt.com/docs/4.x/guide/ai/mcp), [llms-txt](https://nuxt.com/docs/4.x/guide/ai/llms-txt))

#### ✅ SvelteKit — 1st-party

Official Svelte MCP server (`@sveltejs/mcp`), Svelte skills, sub-agents and plugins; `npx sv add ai-tools` writes MCP config, AGENTS.md, skills and sub-agents into the project. ([overview](https://svelte.dev/docs/ai/overview), [ai-tools](https://svelte.dev/docs/cli/ai-tools))

#### ✅ SolidStart — 1st-party

solid-js/@solidjs/web/@solidjs/diagnostics ship SKILL.md agent skills and a CHEATSHEET.md in node_modules, and every solid-v2 template from `npm create solid` contains an AGENTS.md. There is also a dev diagnostics endpoint, `/__solid/diagnostics`. ([ai-tools](https://docs.solidjs.com/guides/ai-tools), [basic](https://github.com/solidjs/templates/tree/main/solid-v2/basic))

#### ✅ TanStack Start (React) — 1st-party

@tanstack/react-start, start-client-core and router-core ship Agent Skills (`skills/**/SKILL.md`) in their npm tarballs; `npx @tanstack/intent@latest install` wires them into AGENTS.md/CLAUDE.md. ([overview](https://tanstack.com/intent/latest/docs/overview))

#### ✅ TanStack Start (Solid) — 1st-party

@tanstack/solid-start, start-client-core and router-core ship Agent Skills (`skills/**/SKILL.md`) in their npm tarballs; `npx @tanstack/intent@latest install` wires them into AGENTS.md/CLAUDE.md. ([overview](https://tanstack.com/intent/latest/docs/overview))

#### ✅ Pracht — 1st-party

Pracht has a hosted docs MCP (https://pracht.resynapse.dev/mcp), the `pracht dev-mcp` authoring MCP over stdio, Claude Code skills through `pracht skills` and an agent authoring guide from `pracht llms`. create-pracht writes AGENTS.md (+CLAUDE.md alias), .mcp.json and core skills. ([coding-agents](https://pracht.resynapse.dev/docs/coding-agents), [index.js](https://github.com/JoviDeCroock/pracht/blob/main/packages/start/src/index.js))

#### 🧪 Waku — Experimental

Waku offers only an llms.txt / llms-full.txt of its docs. It has no skills or MCP server, and the templates have no AGENTS.md. ([llms.txt](https://waku.gg/llms.txt), [llms-full.txt](https://waku.gg/llms-full.txt))

#### 🧪 Ember — Third-party

Community only: ember-mcp (docs MCP server, npm 0.1.0) and agent-skills in the ember-tooling GitHub org, which describes itself as 'a community organization'. emberjs.com/llms.txt returns the HTML app shell, not an llms.txt, and the blueprint generates no AGENTS.md. ([ember-tooling/ember-mcp](https://github.com/ember-tooling/ember-mcp), [ember-tooling/agent-skills](https://github.com/ember-tooling/agent-skills), [ember-cli/ember-app-blueprint](https://github.com/ember-cli/ember-app-blueprint))

### Gotchas

- Skills and rules copied into a project go stale after an upgrade; versions that ship inside the framework package stay matched.
- A docs MCP server needs network access; a dev-server MCP needs the dev server running.
- Almost every framework here now ships some agent tooling, so this row separates little.

## 23. Social images

### What it is and why it matters

A link shared in a chat app or on a social site shows the page's `og:image`. A site with many pages (posts, products, docs) needs one image per page, drawn from that page's title and data, which means rendering markup or text to a PNG (usually 1200x630) at build time or on request. The row is 1st-party when the framework team ships a stable API, file convention or official package that produces the image for a route from its data. It is Third-party when a community package made for the framework does it, or when the framework's own docs give a recipe that names a third-party renderer. It is Manual when the app picks a generic renderer (Satori and resvg, `@vercel/og`, Takumi) and writes the endpoint with no help from the docs. Setting the `og:image` tag itself is the per-route metadata row.

### How to enable it

#### ✅ Next — 1st-party

`opengraph-image.tsx` and `twitter-image.tsx` file conventions: the default export receives the route `params` and returns `ImageResponse` from `next/og` (JSX rendered with Satori and resvg, 1200x630 PNG by default), and the `alt`, `size` and `contentType` exports become the `og:image:*` tags. Images are generated at build time and cached unless they use request-time APIs or uncached data. Relative image URLs resolve against `metadataBase`. ([opengraph-image](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/opengraph-image), [image-response](https://nextjs.org/docs/app/api-reference/functions/image-response), [generate-metadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata))

#### 🧪 Nuxt — Third-party

Nuxt core does not generate share images, and no `@nuxt/` module does either. The SEO guide only sets `ogImage` as a URL string. `nuxt-og-image` 7.3.1 (Nuxt SEO, Harlan Wilton, nuxt-modules org) renders a Vue component per page with `defineOgImage()` / `defineOgImageComponent()`, using Takumi, Satori or a headless browser, at prerender or at runtime (72h default TTL for runtime images). ([og-image](https://nuxt.com/modules/og-image), [introduction](https://nuxtseo.com/docs/og-image/getting-started/introduction), [seo-meta](https://nuxt.com/docs/4.x/getting-started/seo-meta))

#### 🧪 SvelteKit — Third-party

The SvelteKit SEO docs do not cover share images. Community `@ethercorps/sveltekit-og` 4.4.0 (etherCorps) returns an `ImageResponse` from a `+server` endpoint, rendering HTML/CSS or a Svelte component to PNG with Satori and resvg. ([sveltekit-og](https://sveltekit-og.dev), [seo](https://svelte.dev/docs/kit/seo))

#### 🔧 SolidStart — Manual

No first-party share-image generation documented; the head-and-metadata page only shows a static `<Meta property="og:image">`. The one Solid package, `@solid-mediakit/og` 0.4.1 (last published 2025-05), peer-depends on Solid 1 and `@solidjs/start` 1, so it is not counted for this Solid 2 port. The app wires Satori and resvg (or Takumi) into an API route. ([head-and-metadata](https://docs.solidjs.com/building-apps/head-and-metadata), [@solid-mediakit/og](https://www.npmjs.com/package/@solid-mediakit/og))

#### 🔧 TanStack Start (React) — Manual

No first-party share-image generation documented; the SEO guide only sets `og:image` from loader data. The app wires a renderer (Satori and resvg, `@vercel/og`, Takumi) into a server route. ([seo](https://tanstack.com/start/latest/docs/framework/react/guide/seo))

#### 🔧 TanStack Start (Solid) — Manual

No first-party share-image generation documented; the SEO guide only sets `og:image` from loader data. The app wires a renderer (Satori and resvg, `@vercel/og`, Takumi) into a server route. ([seo](https://tanstack.com/start/latest/docs/framework/solid/guide/seo))

#### 🔧 Pracht — Manual

No first-party share-image generation documented (`pracht docs --search "og image"` finds nothing; the Images docs cover `<Image>` and the optimizer endpoint only). No catalog skill adds it: `audit-seo` only checks that `og:image` is an absolute URL of at least 1200x630. The app sets `og:image` through `head({ data })` and writes its own renderer endpoint. ([head](https://pracht.resynapse.dev/docs/head), [images](https://pracht.resynapse.dev/docs/images), [audit-seo](https://pracht.resynapse.dev/skills/audit-seo/SKILL.md))

#### 🧪 Waku — Third-party

Waku has no API for share images. The official Migrating from Next.js guide maps `opengraph-image.tsx` to an API route using `satori` and `@resvg/resvg-js` (both generic, not Waku packages), and the waku-examples `nextjs-commerce` example implements that route. A repeated or relative `og:image` is emitted as written. ([migrating-from-nextjs](https://waku.gg/guides/migrating-from-nextjs), [opengraph-image.ts](https://github.com/wakujs/waku-examples/blob/main/fs-router/nextjs-commerce/src/pages/_api/opengraph-image.ts), [metadata](https://waku.gg/guides/metadata))

#### 🔧 Ember — Manual

No first-party share-image generation documented, and no Ember addon for it was found on npm. vite-ember-ssr renders HTML routes only; `ember-cli-head` can emit the `og:image` tag, and the image itself comes from a separate script or server. ([evoactivity/vite-ember-ssr](https://github.com/evoactivity/vite-ember-ssr), [ember-fastboot/ember-cli-head](https://github.com/ember-fastboot/ember-cli-head))

### Gotchas

- Crawlers want an absolute `og:image` URL. Some frameworks resolve a relative one against the request or a configured base, and a prerendered page usually has no request origin to resolve against.
- Social apps cache the image by URL for days. Purging your own cache does not clear theirs, so change the URL (a version or hash in the path) to update a cover.
- Satori-based renderers support a flexbox-only CSS subset and need fonts passed in as bytes. Browser-based renderers support full CSS but need a headless browser at build time or a paid binding at runtime.
- An image rendered on request is slow and costs compute on every miss; set a long `Cache-Control` or generate at build time.

## 24. JSON-LD structured data

### What it is and why it matters

JSON-LD is a `<script type="application/ld+json">` block of schema.org data (Article, Product, BreadcrumbList, FAQPage). Search engines use it for rich results, and AI crawlers read it as a clean statement of what the page is. It has to be in the server HTML, built from the route's data, and escaped: an unescaped `<` in a product name or user review can close the script tag. The row is 1st-party only when the framework team ships a dedicated structured-data API: a field, helper or component that takes an object and serializes and escapes it, or typed schema.org builders. It is Third-party when a community package made for the framework does that. It is Manual when the app writes the script tag and calls `JSON.stringify` itself, even where the vendor docs show that as a recipe or a generic head `script` entry carries the string. Most columns are Manual.

### How to enable it

#### 🧪 Next — Third-party

No JSON-LD field in the Metadata API. The official guide is a hand-written `<script type="application/ld+json" dangerouslySetInnerHTML>` with `JSON.stringify(jsonLd).replace(/</g, '\\u003c')`, since `JSON.stringify` alone does not guard against XSS. Community `next-seo` 7.3.0 (garmeeh; peer `next >=13.4.0`) ships typed JSON-LD components (`ArticleJsonLd`, `ProductJsonLd` and others) that render the script. ([json-ld](https://nextjs.org/docs/app/guides/json-ld), [garmeeh/next-seo](https://github.com/garmeeh/next-seo))

#### 🧪 Nuxt — Third-party

No structured-data API documented on nuxt.com. `nuxt-schema-org` 7.1.3 (Nuxt SEO, Harlan Wilton; built on `@unhead/schema-org`) gives `useSchemaOrg([defineWebPage({...})])` with typed `define*` node builders, rendered during SSR. Unhead, which Nuxt bundles, also serializes an object passed as a script's `textContent` and escapes `<`, but the nuxt.com `useHead` page does not document that. ([schema-org](https://nuxt.com/modules/schema-org), [use-schema-org](https://nuxtseo.com/docs/schema-org/api/use-schema-org), [use-head](https://nuxt.com/docs/4.x/api/composables/use-head))

#### 🧪 SvelteKit — Third-party

The SvelteKit SEO docs have no structured-data section. Community `svelte-meta-tags` 5.0.3 (oekazuma) ships a `JsonLd` component with typed schema props that stringifies the object, escapes `<` and renders the script tag. ([svelte-meta-tags](https://oekazuma.github.io/svelte-meta-tags/), [seo](https://svelte.dev/docs/kit/seo))

#### 🔧 SolidStart — Manual

No structured-data API documented. `@solidjs/meta` 2.0.0 has a `<Script>` component whose README names JSON-LD as a use case, but it takes a string body, so the app calls `JSON.stringify` itself; nothing serializes an object or builds schema.org nodes. ([head-and-metadata](https://docs.solidjs.com/building-apps/head-and-metadata), [@solidjs/meta](https://www.npmjs.com/package/@solidjs/meta))

#### 🔧 TanStack Start (React) — Manual

The SEO guide's recipe is a route `head()` returning `scripts: [{ type: 'application/ld+json', children: JSON.stringify({...}) }]`: the app stringifies, and the guide does not mention escaping. ([seo](https://tanstack.com/start/latest/docs/framework/react/guide/seo))

#### 🔧 TanStack Start (Solid) — Manual

The SEO guide's recipe is a route `head()` returning `scripts: [{ type: 'application/ld+json', children: JSON.stringify({...}) }]`: the app stringifies, and the guide does not mention escaping. ([seo](https://tanstack.com/start/latest/docs/framework/solid/guide/seo))

#### 🔧 Pracht — Manual

The head docs show a "Structured data (JSON-LD)" recipe: route `head()` returns a `script` entry whose `children` is a string, so the app calls `JSON.stringify` itself. Pracht does escape the body of `application/*json` scripts (`<`, `>`, `&`, U+2028, U+2029). The `audit-seo` skill can scaffold the same snippet. Because that only repeats the recipe and adds no builder, it is not scored as Skill. ([head](https://pracht.resynapse.dev/docs/head), [audit-seo](https://pracht.resynapse.dev/skills/audit-seo/SKILL.md))

#### 🔧 Waku — Manual

No structured-data API or recipe in the docs. Waku has no head API beyond React 19 hoisting of `<title>`, `<meta>` and `<link>`; the app renders `<script type="application/ld+json" dangerouslySetInnerHTML>` in JSX and does its own stringify and escaping. ([metadata](https://waku.gg/guides/metadata))

#### 🔧 Ember — Manual

No structured-data API in Ember, and no Ember JSON-LD addon was found on npm. `ember-cli-head` renders an app-written `head.hbs` into `<head>`, and its README only shows `<meta>` tags, so the app hand-writes the script tag there. ([ember-fastboot/ember-cli-head](https://github.com/ember-fastboot/ember-cli-head))

### Gotchas

- `JSON.stringify` does not escape `<`. Replace it with `\u003c` (or use a helper that does), or data containing `</script>` breaks out of the tag.
- With nested layouts, two components can each emit the same schema type. Search engines read both, so pick one owner per type or use a helper that de-duplicates by `@type` and `@id`.
- The types-only `schema-dts` package checks the object's shape at compile time; it does not render or escape anything.
- Structured data that does not match the visible page content can be ignored or penalized. Build it from the same loader data the page renders.

## Other performance features not scored

These capabilities are in neither table and carry no score.

- **Next** — [`next/dynamic`](https://nextjs.org/docs/app/guides/lazy-loading) lazy loading; [`optimizePackageImports`](https://nextjs.org/docs/app/guides/package-bundling).
- **Nuxt** — `crossOriginPrefetch`, `payloadExtraction` ([experimental features](https://nuxt.com/docs/4.x/guide/going-further/experimental-features)); WebMCP tools through `experimental.webmcp` ([webmcp](https://nuxt.com/docs/4.x/guide/ai/webmcp)).
- **SolidStart** — `deferStream`, which holds the stream until a given async value resolves ([performance guide](https://docs.solidjs.com/guides/performance#server-rendering-and-streaming); option listed in the [`createMemo` reference](https://docs.solidjs.com/reference/solid-js/reactivity/create-memo)).
- **TanStack Start** — experimental [`transformAssets`](https://tanstack.com/start/latest/docs/framework/react/guide/cdn-asset-urls) for CDN asset URLs.
- **Pracht** — see the [performance guide](https://pracht.resynapse.dev/docs/performance); WebMCP tools from capabilities declared with `expose: { webmcp: true }`.
- **Waku** — instant navigation ([v1 RC post](https://waku.gg/blog/waku-v1-rc)).

Read the two tables together, and treat the [completeness score](#completeness-score-and-ranking) as a rough capability count. The first table covers the critical-path levers; this one covers what each framework can do once the page is loaded.

## Additional frameworks

Labels for these nineteen columns come from vendor documentation and the package registry (npm; JSR for Fresh; the Git repository for Blood Web), at the versions listed under each framework, using the same legend and scoring as above. Ports of the first six now exist (`astro-books`, `react-router-books`, `qwik-books`, `angular-books`, `marko-books`, `fresh-books`; see the [README](./README.md) for repos and deploys), each with a `main` baseline and an `optimized` branch (cache + self-hosted fonts) deployed to Vercel, Netlify, and Cloudflare. The labels below were not derived from those ports.

Vike, Analog, RedwoodSDK and Remix 3 have ports too (`vike-books`, `analog-books`, `redwoodsdk-books`, `remix3-books`, same branches and hosts; see the [README](./README.md)), built after their labels were set. Void has four ports, one per adapter ([`void-react-books`](https://github.com/MaxwellCohen/void-react-books), [`void-vue-books`](https://github.com/MaxwellCohen/void-vue-books), [`void-svelte-books`](https://github.com/MaxwellCohen/void-svelte-books), [`void-solid-books`](https://github.com/MaxwellCohen/void-solid-books)), built after their labels were set. Only their `main` branches are deployed, to Cloudflare Workers with `void deploy`; each also has a `feature-tests` branch. Vinext has a port too ([`vinext-books`](https://github.com/MaxwellCohen/vinext-books), made from `next-books`), with `main` and `optimized` on Vercel, Netlify and Cloudflare; a few labels were checked in its builds, as the Vinext bullets say. Octane has a port too ([`octane-books`](https://github.com/MaxwellCohen/octane-books)), with `main` and `optimized` on Vercel, Netlify and Cloudflare, built after its labels were set; what the build showed is under the Octane notes. Mastro has a port too ([`mastro-books`](https://github.com/MaxwellCohen/mastro-books)), with `main` and `optimized` on Vercel, Netlify and Cloudflare, built after its labels were set; what the build showed is under the Mastro notes. The Books comparison is not applicable to Lastro, because it does not support hosting providers, so it has no port and will not get one. It is a parody framework with a public docs site and repository, so its labels come from its docs, checked against its source; every one of its rows is 🔧 Manual, so it scores 0 everywhere and is the floor of the ranking. Blood Web has no port yet.

**Why these frameworks:** widely used alternatives with an SSR/SSG story. Analog is the Angular meta-framework. Vike is a Vite meta-framework with React, Vue and Solid renderers. RedwoodSDK is a React Server Components framework for Cloudflare Workers. Remix 3 (npm `remix` 3.x) is a new framework with its own component runtime and no React, so it is scored separately from React Router. Void (npm `void`) is VoidZero's Vite 8 framework and deploy CLI for Cloudflare Workers, with React, Vue, Svelte and Solid page adapters. It gets one column per adapter because the UI library changes how its pages stream, hydrate and react, as TanStack Start is split into React and Solid. Vinext (npm `vinext`) is Cloudflare's reimplementation of the Next.js API on Vite, scored separately from Next because its features come from its own shims and adapters. Octane (npm `octane`, beta) keeps React's programming model but compiles it ahead of time with no virtual DOM; it calls itself the successor to Inferno and ships its own app router and host adapters. Lastro (npm `@maxwellcohen/lastro` 0.0.3, "last place, guaranteed") is a deliberately terrible meta-framework added as a parody and as a floor for the ranking. Mastro (npm `@mastrojs/mastro`) is a small server framework and static site generator with no build step and no client JavaScript by default: routes return `Response`s built from `html` tagged templates, and interactivity comes from the optional Reactive Mastro library. Blood Web (`anomalyco/blood-web`) is a framework for the Blood language with no npm packages; it is included as an early look at a framework whose islands are WebAssembly, and its labels are pinned to one commit because it has no releases. Not included: Gatsby, Eleventy, Remix v2 (superseded by React Router), HonoX (0.1.x; its README says it is in alpha and may break without a major release), and SvelteKit-adjacent projects.

## Critical-path levers (additional frameworks)

| Item | Astro | React Router | Qwik City | Angular (SSR) | Marko | Fresh | Analog | Vike | RedwoodSDK | Remix 3 | Void (React) | Void (Vue) | Void (Svelte) | Void (Solid) | Vinext | Octane | Mastro | Lastro | Blood Web |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Production CSS inlining | ✅ 1st-party | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🧪 Experimental | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual |
| Font optimization | ✅ 1st-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | ✅ 1st-party | 🧪 Third-party | 🧪 Third-party | 🔧 Manual | 🧪 Third-party |
| Image pipeline | ✅ 1st-party | 🧪 Third-party | ✅ 1st-party | ✅ 1st-party | 🧪 Third-party | 🧪 Third-party | ✅ 1st-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | ✅ 1st-party | 🧪 Third-party | ✅ 1st-party | 🔧 Manual | 🧪 Third-party |
| Data/HTML caching | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual |
| Route prefetching | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🧪 Third-party | 🔧 Manual | 🔧 Manual | ✅ 1st-party |
| Streaming SSR | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🧪 Experimental | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | ✅ 1st-party |
| Early Hints / preload headers | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual |
| **Score (max 14)** | **12** | **8** | **11** | **9** | **4** | **2** | **8** | **10** | **6** | **8** | **8** | **8** | **10** | **8** | **13** | **9** | **5** | **0** | **6** |

## Other performance features (additional frameworks)

| Item | Astro | React Router | Qwik City | Angular (SSR) | Marko | Fresh | Analog | Vike | RedwoodSDK | Remix 3 | Void (React) | Void (Vue) | Void (Svelte) | Void (Solid) | Vinext | Octane | Mastro | Lastro | Blood Web |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Islands / partial hydration / lazy slices | ✅ 1st-party | 🧪 Experimental | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🧪 Experimental | ✅ 1st-party | 🔧 Manual | ✅ 1st-party |
| Per-route render modes | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual |
| Art-directed / modern-format images (`<picture>`) | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual |
| Fine-grained client reactivity | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual |
| Built-in bundle analysis | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🔧 Manual | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🧪 Third-party | 🔧 Manual | 🔧 Manual | ✅ 1st-party |
| Third-party script strategies | ✅ 1st-party | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual |
| Portable multi-host deployment | ✅ 1st-party | 🧪 Third-party | ✅ 1st-party | 🔧 Manual | ✅ 1st-party | 🔧 Manual | ✅ 1st-party | 🧪 Third-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🧪 Third-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual |
| Service worker / offline support | 🧪 Third-party | 🔧 Manual | 🧪 Experimental | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual |
| CSS code splitting | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual |
| **Score (max 18)** | **16** | **9** | **14** | **11** | **9** | **7** | **11** | **8** | **7** | **4** | **9** | **9** | **9** | **9** | **12** | **8** | **8** | **0** | **4** |

## Agentic and SEO features (additional frameworks)

| Item | Astro | React Router | Qwik City | Angular (SSR) | Marko | Fresh | Analog | Vike | RedwoodSDK | Remix 3 | Void (React) | Void (Vue) | Void (Svelte) | Void (Solid) | Vinext | Octane | Mastro | Lastro | Blood Web |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Per-route metadata | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | ✅ 1st-party |
| Sitemap | ✅ 1st-party | 🧪 Third-party | ✅ 1st-party | 🧪 Third-party | 🔧 Manual | 🧪 Third-party | ✅ 1st-party | 🧪 Third-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party |
| robots.txt | 🧪 Third-party | 🧪 Third-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🧪 Third-party | 🔧 Manual | 🧪 Third-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party |
| LLM-readable content (llms.txt / markdown) | 🧪 Third-party | 🔧 Manual | 🧪 Third-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party |
| No-JS form actions | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | ✅ 1st-party |
| Coding-agent support | ✅ 1st-party | ✅ 1st-party | 🧪 Experimental | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🧪 Third-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🧪 Third-party | 🔧 Manual | 🔧 Manual |
| Social images | 🧪 Third-party | 🔧 Manual | 🧪 Third-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🧪 Third-party | 🔧 Manual | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | ✅ 1st-party | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual |
| JSON-LD structured data | 🧪 Third-party | ✅ 1st-party | 🔧 Manual | 🧪 Third-party | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | 🔧 Manual | ✅ 1st-party | 🔧 Manual | 🔧 Manual | 🔧 Manual |
| **Score (max 16)** | **12** | **10** | **11** | **6** | **4** | **8** | **12** | **6** | **4** | **6** | **6** | **6** | **6** | **6** | **12** | **8** | **7** | **0** | **10** |

## Astro

**Version:** Astro 7.4.13 (npm `latest` on 2026-11-20, 7.4.14 on 2026-12-09; labels were drafted against 7.4.10, and the `astro-books` port now locks 7.4.13).

- **Production CSS inlining** — ✅ 1st-party: `build.inlineStylesheets: 'always' | 'auto' | 'never'` (stable, astro@2.6.0+). Default `auto` inlines styles under 4kB and links larger ones; `'always'` inlines all. ([configuration-reference](https://docs.astro.build/en/reference/configuration-reference/), [styling](https://docs.astro.build/en/guides/styling/))
- **Font optimization** — ✅ 1st-party: The Fonts API is a top-level `fonts` config (astro@6.0.0+) plus `<Font cssVariable preload />` from `astro:assets`, and neither is behind an experimental flag. Providers include Google, Bunny, Fontsource, Fontshare, Adobe, local; fonts are downloaded, cached, served from `_astro/fonts`, with a `subsets` option (default `latin`) and optimized fallbacks. `preload` defaults to false. ([fonts](https://docs.astro.build/en/guides/fonts/), [astro-assets](https://docs.astro.build/en/reference/modules/astro-assets/))
- **Image pipeline** — ✅ 1st-party: `<Image />` from `astro:assets` optimizes local and authorized remote images; Sharp is the default service; responsive `layout`/`srcset` since astro@5.10.0; `public/` images are not optimized. Cloudflare, Vercel, and Netlify adapters have host image services. ([images](https://docs.astro.build/en/guides/images/), [cloudflare](https://docs.astro.build/en/guides/integrations-guide/cloudflare/), [vercel](https://docs.astro.build/en/guides/integrations-guide/vercel/), [netlify](https://docs.astro.build/en/guides/integrations-guide/netlify/))
- **Data/HTML caching** — ✅ 1st-party: Route caching for on-demand pages (astro@7.0.0+): top-level `cache: { provider }` with `memoryCache()`, `Astro.cache.set({ maxAge, swr, tags })`, `routeRules`, `cache.invalidate()`. Host providers (`cacheNetlify()`, `cacheVercel()`, `cacheCloudflare()`) are experimental and manually enabled. Also Vercel `isr: true` and Netlify `cacheOnDemandPages`. ([caching](https://docs.astro.build/en/guides/caching/), [astro-7](https://astro.build/blog/astro-7/), [vercel](https://docs.astro.build/en/guides/integrations-guide/vercel/), [netlify](https://docs.astro.build/en/guides/integrations-guide/netlify/))
- **Route prefetching** — ✅ 1st-party: `prefetch: true` adds the script; links opt in via `data-astro-prefetch` or `prefetch.prefetchAll: true`. Strategies `hover` (default), `tap`, `viewport`, `load`; falls back to `tap` on data saver. `<ClientRouter />` pages prefetch by default. `eagerness` and Speculation Rules need experimental `clientPrerender`. ([prefetch](https://docs.astro.build/en/guides/prefetch/))
- **Streaming SSR** — ✅ 1st-party: On-demand pages use HTML streaming: the document is sent in chunks, in order, as each component renders, so `<head>` and the top of the page go out before a slow `await` further down finishes. Streaming needs no setting. Move slow fetches into child components so they do not block the parts above them; `server:defer` server islands cover content that should arrive out of order. ([on-demand-rendering](https://docs.astro.build/en/guides/on-demand-rendering/#html-streaming))
- **Early Hints / preload headers** — 🔧 Manual: No first-party preload `Link` headers or 103 Early Hints documented; the configuration reference has no option for either. Set a `Link` header by hand with `Astro.response.headers` or at the host. ([configuration-reference](https://docs.astro.build/en/reference/configuration-reference/), [on-demand-rendering](https://docs.astro.build/en/guides/on-demand-rendering/))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: Zero client JS by default; `client:load`, `client:idle`, `client:visible`, `client:media`, `client:only`. `server:defer` server islands need an adapter; props travel in an encrypted query string. Server islands were experimental in astro@4.12 (`experimental.serverIslands`) and the flag was removed in astro@5.0, where the feature is available without it; the guide carries no experimental label. ([islands](https://docs.astro.build/en/concepts/islands/), [framework-components](https://docs.astro.build/en/guides/framework-components/), [server-islands](https://docs.astro.build/en/guides/server-islands/), [upgrade-to/v5](https://docs.astro.build/en/guides/upgrade-to/v5/), [astro-4120](https://astro.build/blog/astro-4120/))
- **Per-route render modes** — ✅ 1st-party: Default static; `export const prerender = false` per page/endpoint for on-demand rendering; with `output: 'server'`, `prerender = true` opts back in. On-demand pages need an adapter. ([on-demand-rendering](https://docs.astro.build/en/guides/on-demand-rendering/))
- **Art-directed / modern-format images (`<picture>`)** — ✅ 1st-party: `<Picture />` (astro@3.3.0+) emits `<picture>` with `formats` (default `webp`) plus a fallback `<img>`. Breakpoint art direction is not in the component docs; the official recipe uses `getImage()` and a hand-written `<picture>`/`<source media>`. ([astro-assets](https://docs.astro.build/en/reference/modules/astro-assets/), [build-custom-img-component](https://docs.astro.build/en/recipes/build-custom-img-component/))
- **Fine-grained client reactivity** — ✅ 1st-party: `.astro` components have no reactivity of their own; the official Astro-team integrations `@astrojs/solid-js`, `@astrojs/svelte`, and `@astrojs/vue` (installed with `astro add`) bring Solid signals, Svelte runes, and Vue refs to islands. ([framework-components](https://docs.astro.build/en/guides/framework-components/), [solid-js](https://docs.astro.build/en/guides/integrations-guide/solid-js/), [svelte](https://docs.astro.build/en/guides/integrations-guide/svelte/), [vue](https://docs.astro.build/en/guides/integrations-guide/vue/))
- **Built-in bundle analysis** — 🧪 Third-party: No first-party analyzer documented; the official recipe adds `rollup-plugin-visualizer`, with a caveat that the report may not match what the client downloads. ([analyze-bundle-size](https://docs.astro.build/en/recipes/analyze-bundle-size/))
- **Third-party script strategies** — ✅ 1st-party: Official `@astrojs/partytown` integration: `astro add partytown`, then `type="text/partytown"` on scripts. ([partytown](https://docs.astro.build/en/guides/integrations-guide/partytown/))
- **Portable multi-host deployment** — ✅ 1st-party: Official adapters for Node (standalone/middleware), Vercel, Netlify, and Cloudflare; the on-demand rendering page names all four as official, and `astro add <adapter>` installs them. ([on-demand-rendering](https://docs.astro.build/en/guides/on-demand-rendering/), [deploy](https://docs.astro.build/en/guides/deploy/), [node](https://docs.astro.build/en/guides/integrations-guide/node/), [vercel](https://docs.astro.build/en/guides/integrations-guide/vercel/), [netlify](https://docs.astro.build/en/guides/integrations-guide/netlify/), [cloudflare](https://docs.astro.build/en/guides/integrations-guide/cloudflare/))
- **Service worker / offline support** — 🧪 Third-party: No first-party service worker documented. The community `@vite-pwa/astro` integration (2.0.4) generates the worker and precache manifest with Workbox and registers it; the Astro docs do not mention it. ([vite-pwa astro](https://vite-pwa-org.netlify.app/frameworks/astro))
- **CSS code splitting** — ✅ 1st-party: There is nothing to enable. "Each page on your site gets its own chunk, and additionally, CSS that is shared between multiple pages is further split off into their own chunks for reuse." Chunks under 4 kB are inlined by default; `build.inlineStylesheets` (`'auto'`, `'always'`, `'never'`) changes that. ([styling](https://docs.astro.build/en/guides/styling/#bundle-control))
- **Per-route metadata** — ✅ 1st-party: Each `.astro` page/layout writes its own `<head>` (title, meta, canonical, og:*) in the server-rendered HTML, with values from frontmatter/props/fetched data. ([astro-pages](https://docs.astro.build/en/basics/astro-pages/))
- **Sitemap** — ✅ 1st-party: Official `@astrojs/sitemap` integration ('Other official integrations') generates sitemap-index.xml/sitemap-0.xml at build. ([sitemap](https://docs.astro.build/en/guides/integrations-guide/sitemap/))
- **robots.txt** — 🧪 Third-party: The `basics`/`minimal` starters ship only favicons in `public/`; Astro docs show hand-writing `public/robots.txt` or a `robots.txt.ts` endpoint. Community `astro-robots-txt` (alextim/astro-lib) generates one. ([public](https://github.com/withastro/astro/tree/main/examples/basics/public), [sitemap](https://docs.astro.build/en/guides/integrations-guide/sitemap/), [alextim/astro-lib](https://github.com/alextim/astro-lib))
- **LLM-readable content (llms.txt / markdown)** — 🧪 Third-party: No first-party llms.txt for the site. Community integrations: `astro-llms-generate` (llms.txt / llms-full.txt) and `@nuasite/llm-enhancements` (.md per page + /llms.txt). ([nermalcat69/astro-llms-generate](https://github.com/nermalcat69/astro-llms-generate), [llm-enhancements](https://www.pkgstats.com/pkg:@nuasite/llm-enhancements))
- **No-JS form actions** — ✅ 1st-party: Astro Actions (`defineAction({ accept: 'form' })`) set as a `<form method="POST" action={actions.x}>` give 'zero-JS form submissions'; not experimental (added astro@4.15). ([actions](https://docs.astro.build/en/guides/actions/))
- **Coding-agent support** — ✅ 1st-party: Astro Docs MCP server at https://mcp.docs.astro.build/mcp (Build with AI guide), and create-astro writes a default AGENTS.md into new projects (`writeAgentsMd`). ([build-with-ai](https://docs.astro.build/en/guides/build-with-ai/), [template.ts](https://github.com/withastro/astro/blob/main/packages/create-astro/src/actions/template.ts))
- **Social images** — 🧪 Third-party: No first-party share-image module documented (`@astrojs/og` 0.0.4 on npm is an abandoned 2022 experiment). Community `astro-og-canvas` 0.13.3 (delucis; peer `astro ^5 || ^6 || ^7`) provides `OGImageRoute`, which builds `getStaticPaths` and `GET` for a `[...route].ts` endpoint, so images are written at build time. It draws title, description and logo on a canvas and does not render arbitrary markup. ([astro-og-canvas](https://github.com/delucis/astro-og-canvas), [endpoints](https://docs.astro.build/en/guides/endpoints/))
- **JSON-LD structured data** — 🧪 Third-party: The Astro docs show the hand-written route: `set:html={JSON.stringify(schema)}` on a `<script type="application/ld+json">`, with escaping left to the author. Community `astro-seo-schema` 7.0.2 (Codiume; peer `astro ^7`) ships a `<Schema>` component, typed with `schema-dts`, that escapes and renders the JSON. ([directives-reference](https://docs.astro.build/en/reference/directives-reference/), [astro-seo-schema](https://www.npmjs.com/package/astro-seo-schema))

Unscored extras:

- `<ClientRouter />` view transitions with a simulated `animate` fallback. ([view-transitions](https://docs.astro.build/en/guides/view-transitions/))
- Node adapter standalone sends `Cache-Control: public, max-age=31536000, immutable` for hashed `_astro/` assets. ([node](https://docs.astro.build/en/guides/integrations-guide/node/))
- Astro 7: Rolldown via Vite 8, Rust `.astro` compiler, queued rendering stable and default. ([astro-7](https://astro.build/blog/astro-7/))
- `security.csp` (astro@6.0.0+, default false) adds a per-page CSP `<meta>` with `script-src`/`style-src` hashes for bundled scripts and styles; it is not supported in dev mode and does not work with `<ClientRouter />` view transitions or Shiki. ([configuration-reference](https://docs.astro.build/en/reference/configuration-reference/))

## React Router

**Version:** `react-router` / `@react-router/dev` 8.5.1, the version labeled (the port and npm `latest` are both 8.5.3 on 2026-12-09). Framework mode is the Remix successor, formerly "React Router v7"; reactrouter.com docs now default to v8 (7.18.x still maintained).

- **Production CSS inlining** — 🔧 Manual: No first-party CSS inlining documented; CSS handling is left to Vite (side-effect imports, `links` export with `?url`, React 19 `<link precedence>`). Inline by hand, e.g. `?inline`. ([styling](https://reactrouter.com/explanation/styling))
- **Font optimization** — 🧪 Third-party: No first-party font primitive documented; the styling page does not cover fonts (use Fontsource or a CDN by hand). ([styling](https://reactrouter.com/explanation/styling))
- **Image pipeline** — 🧪 Third-party: No first-party image component or optimizer documented (only a `?url` asset import is shown); use a community package such as `@unpic/react` or a host image CDN by hand. ([styling](https://reactrouter.com/explanation/styling))
- **Data/HTML caching** — ✅ 1st-party: Route `headers` export sets `Cache-Control` (deepest route wins; `parentHeaders` merges). `prerender` config is build-time only, with no ISR/revalidate option. Vercel's docs show `s-maxage=1, stale-while-revalidate=59` via `headers`. ([headers](https://reactrouter.com/how-to/headers), [pre-rendering](https://reactrouter.com/how-to/pre-rendering), [react-router](https://vercel.com/docs/frameworks/frontend/react-router))
- **Route prefetching** — ✅ 1st-party: `<Link prefetch="none|intent|render|viewport">`, default `none`, uses `<link rel="prefetch">`. Lazy route discovery is on by default and batch-discovers rendered links; `discover="none"` opts out. ([Link](https://reactrouter.com/api/components/Link), [lazy-route-discovery](https://reactrouter.com/explanation/lazy-route-discovery), [react-router.config.ts](https://reactrouter.com/api/framework-conventions/react-router.config.ts))
- **Streaming SSR** — ✅ 1st-party: Return a promise from a `loader` without awaiting it, then render it with `<Await resolve={...}>` inside `<Suspense>`; the awaited data renders first and the rest streams in. The loader must return an object with keys, not a single promise. ([suspense](https://reactrouter.com/how-to/suspense))
- **Early Hints / preload headers** — 🔧 Manual: No first-party preload `Link` headers or 103 Early Hints documented. The route `headers` export can set a `Link` header by hand, with the asset URLs listed by the app. ([headers](https://reactrouter.com/how-to/headers))
- **Islands / partial hydration / lazy slices** — 🧪 Experimental: Experimental RSC (React 19+): `unstable_reactRouterRSC` from `@react-router/dev/vite` plus experimental `@vitejs/plugin-rsc`; `unstable_`-prefixed and still unstable in 8.5.2. No islands or partial-hydration primitive documented. `splitRouteModules` only splits client exports. ([react-server-components](https://reactrouter.com/how-to/react-server-components), [code-splitting](https://reactrouter.com/explanation/code-splitting))
- **Per-route render modes** — ✅ 1st-party: `prerender` (stable config) takes a per-URL list, so listed paths are static while the rest are server-rendered (`ssr: true`) or served from the SPA fallback (`ssr: false`); `clientLoader` skips server data per route. `ssr` itself is global, with no per-route export; `ssr: "unstable_api-only"` is experimental (v8.5.0). ([rendering](https://reactrouter.com/start/framework/rendering), [pre-rendering](https://reactrouter.com/how-to/pre-rendering), [spa](https://reactrouter.com/how-to/spa))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: No first-party `<picture>` helper documented; hand-write the markup. ([styling](https://reactrouter.com/explanation/styling))
- **Fine-grained client reactivity** — ✅ 1st-party: React-based; the first-party [React Compiler](https://react.dev/learn/react-compiler) is added as a Babel preset to the React Vite plugin (not enabled in this port). v8.4.0 also split internal router contexts to reduce router re-renders. ([react-compiler](https://react.dev/learn/react-compiler), [changelog](https://reactrouter.com/changelog))
- **Built-in bundle analysis** — 🧪 Third-party: No first-party analyzer documented, and the code-splitting page does not mention one. The third-party route is a community Vite/Rollup visualizer such as [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer), added by hand; no React Router page recommends one. ([code-splitting](https://reactrouter.com/explanation/code-splitting))
- **Third-party script strategies** — 🔧 Manual: No first-party strategy documented. `<Scripts>` renders the app runtime and only spreads attributes (`crossOrigin`, `nonce`); the docs describe no `async`/`defer` strategy for it. ([Scripts](https://reactrouter.com/api/components/Scripts))
- **Portable multi-host deployment** — 🧪 Third-party: React Router-maintained adapters: `@react-router/serve` and `@react-router/express` (Node), `@react-router/cloudflare`, and `@react-router/architect` (AWS); v8 removed the Cloudflare dev proxy in favor of `@cloudflare/vite-plugin`. Vercel (`@vercel/react-router` preset) and Netlify (`@netlify/vite-plugin-react-router`) are maintained by the hosts, so two of the four hosts this repo targets rely on host packages. ([adapter](https://reactrouter.com/api/other-api/adapter), [deploying](https://reactrouter.com/start/framework/deploying), [react-router](https://vercel.com/docs/frameworks/frontend/react-router), [react-router](https://docs.netlify.com/build/frameworks/framework-setup-guides/react-router/), [react-router](https://developers.cloudflare.com/workers/framework-guides/web-apps/react-router/))
- **Service worker / offline support** — 🔧 Manual: No service worker support documented. The community `@vite-pwa/remix` package (0.2.0, published 2025-03-30) targets Remix and does not state React Router v8 support, so we do not credit it. Hand-write the worker in `public/` and register it. ([vite-pwa remix](https://vite-pwa-org.netlify.app/frameworks/remix))
- **CSS code splitting** — ✅ 1st-party: There is nothing to enable. CSS imported from a route module is built with that route's chunk, and `<Links />` renders the stylesheet links for the matched routes from the build manifest. The styling page does not describe the split; we saw it in a scratch build. ([styling](https://reactrouter.com/explanation/styling))
- **Per-route metadata** — ✅ 1st-party: Route module `meta` export (descriptors rendered by `<Meta />` in the root `<head>`, with loader data available). Since React 19 the docs recommend the built-in `<title>`/`<meta>` elements, which React hoists into the SSR `<head>`. ([route-module](https://reactrouter.com/start/framework/route-module))
- **Sitemap** — 🧪 Third-party: No first-party sitemap, so you write a resource route by hand. The community @forge42/seo-tools (1.4.5) has a Remix/React Router v7 module that generates sitemap.xml from the route tree. ([forge42dev/seo-tools](https://github.com/forge42dev/seo-tools), [resource-routes](https://reactrouter.com/how-to/resource-routes))
- **robots.txt** — 🧪 Third-party: The default create-react-router template (react-router-templates/default) has only favicon.ico in public/. The community @forge42/seo-tools provides a robots.txt generator for a resource route. ([public](https://github.com/remix-run/react-router-templates/tree/main/default/public), [forge42dev/seo-tools](https://github.com/forge42dev/seo-tools))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: No first-party llms.txt or markdown page output for apps, and we found no React Router-specific community plugin. Hand-write a resource route. ([resource-routes](https://reactrouter.com/how-to/resource-routes))
- **No-JS form actions** — ✅ 1st-party: `<Form>` plus a route `action` export. The progressive-enhancement explanation says apps built this way work without JavaScript, and JS then adds client-side submission. ([progressive-enhancement](https://reactrouter.com/explanation/progressive-enhancement), [route-module](https://reactrouter.com/start/framework/route-module), [Form](https://reactrouter.com/api/components/Form))
- **Coding-agent support** — ✅ 1st-party: create-react-router 8.5.3 asks 'Include the React Router agent skill?' (--agent-skills / --no-agent-skills) and copies dist/agent-skills/react-router/SKILL.md into the new app. The skill lives in remix-run/react-router/.agents/skills/react-router and replaces the archived remix-run/agent-skills repo. ([react-router](https://github.com/remix-run/react-router/tree/main/.agents/skills/react-router), [remix-run/agent-skills](https://github.com/remix-run/agent-skills))
- **Social images** — 🔧 Manual: No first-party share-image generation documented. The resource routes guide says a route can serve images but shows no OG recipe and names no renderer; the app wires Satori and resvg or `@vercel/og` into a resource route. `remix-og-image` 0.6.12 has Remix v2 and Vite 5 peers, so we do not count it. ([resource-routes](https://reactrouter.com/how-to/resource-routes), [route-module](https://reactrouter.com/start/framework/route-module))
- **JSON-LD structured data** — ✅ 1st-party: The route `meta` export accepts a `{ "script:ld+json": object }` descriptor, documented as rendering a `<script type="application/ld+json">` from "a serializable object that is stringified and injected". The 8.5.3 source runs `JSON.stringify` and then `escapeHtml` on it. ([meta](https://reactrouter.com/how-to/meta))

Unscored extras:

- Lazy route discovery by default. ([lazy-route-discovery](https://reactrouter.com/explanation/lazy-route-discovery))
- `splitRouteModules` on by default in v8.0.0; `"enforce"` available. Server-only exports (`loader`, `action`, `headers`) are removed from browser bundles. ([code-splitting](https://reactrouter.com/explanation/code-splitting))
- Web Streams server entry by default for non-Node apps (v8.2.0); `ssr: "unstable_api-only"` (Framework mode, v8.5.0) is experimental, as is `future.unstable_routePatternMatching` (v8.4.0), which is a Data Mode flag passed to `createBrowserRouter`, not a `react-router.config.ts` option. ([changelog](https://reactrouter.com/changelog))

## Qwik City

**Version:** `@builder.io/qwik` / `@builder.io/qwik-city` 1.20.4 (the `qwik-books` port; npm `latest` is 1.20.5 on 2026-12-09); the cited docs use these v1 imports. Qwik v2 (`@qwik.dev/core` / `@qwik.dev/router` 2.0.0-rc.6 on 2026-12-09) is a release candidate whose behavior is not verified here.

- **Production CSS inlining** — ✅ 1st-party: A small global stylesheet is inlined automatically in production; larger files load separately. The styles page puts the cutoff at 10KB, while the `inlineStylesUpToBytes` option in `@builder.io/qwik` 1.20.4 documents a default of 20,000 bytes. `useStyles$` / `useStylesScoped$` are lazy-loadable. ([styles](https://qwik.dev/docs/core/styles/))
- **Font optimization** — 🧪 Third-party: The cookbook recommends Fontsource, manual `@font-face`, `unicode-range`, and Fontaine for fallback metrics. It gives no preload guidance, and no first-party font module is documented. ([fonts](https://qwik.dev/docs/cookbook/fonts/))
- **Image pipeline** — ✅ 1st-party: The built-in `?jsx` import suffix (the `qwikCity()` Vite plugin bundles `vite-imagetools`; the docs call it "a built-in feature ... no additional packages or components need to be installed") emits an `<img>` with `srcset` (200-1200w webp), `loading=lazy`, `decoding=async` and width/height. Per the docs it handles local `src` images only; `@unpic/qwik` is third-party (the docs say so) and `qwik-image` is a separate CDN-loader component whose repo now sits in the QwikDev org. ([image-optimization](https://qwik.dev/docs/integrations/image-optimization/))
- **Data/HTML caching** — ✅ 1st-party: `cacheControl({ staleWhileRevalidate, maxAge, sMaxAge, public })` in `onGet` per layout/route. SSG via the static adapter; no data cache and no ISR documented. ([caching](https://qwik.dev/docs/caching/), [static-site-generation](https://qwik.dev/docs/guides/static-site-generation/))
- **Route prefetching** — ✅ 1st-party: `<Link>` prefetches on hover by default (`prefetch={false}` disables). The preloader adds `<link rel="modulepreload">` for handlers and dependencies using a bundle graph; works only in preview/production builds. ([routing](https://qwik.dev/docs/routing/), [modules-prefetching](https://qwik.dev/docs/advanced/modules-prefetching/), [speculative-module-fetching](https://qwik.dev/docs/advanced/speculative-module-fetching/))
- **Streaming SSR** — ✅ 1st-party: Return an async function from `routeLoader$` and render it with `<Resource>`; Qwik streams the HTML up to that point and sends the rest when the function resolves. Streaming is in order, tuned by the `streaming.inOrder` render options. ([streaming-deferred-loaders](https://qwik.dev/docs/cookbook/streaming-deferred-loaders/), [qwik-server](https://qwik.dev/api/qwik-server/))
- **Early Hints / preload headers** — 🔧 Manual: No first-party preload `Link` headers or 103 Early Hints documented; the preloader works through `<link rel="modulepreload">` tags in the HTML. Set a `Link` header by hand with `headers.set()` in a request handler. ([speculative-module-fetching](https://qwik.dev/docs/advanced/speculative-module-fetching/), [caching](https://qwik.dev/docs/caching/))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: Qwik uses resumability and has no hydration step: state and listeners are serialized in the HTML and handler chunks load lazily. The FAQ says Qwik does not use partial hydration (islands). `qwikify$` (`@builder.io/qwik-react`) gives React islands with `client:visible`/`client:idle`. ([resumable](https://qwik.dev/docs/concepts/resumable/), [faq](https://qwik.dev/docs/faq/), [react](https://qwik.dev/docs/integrations/react/))
- **Per-route render modes** — ✅ 1st-party: SSG and SSR can be mixed per route; dynamic routes export `onStaticGenerate`. The docs describe no other per-route options; the Cloudflare Pages adapter has `ssg` `include`/`exclude`. ([static-site-generation](https://qwik.dev/docs/guides/static-site-generation/), [cloudflare-pages](https://qwik.dev/docs/deployments/cloudflare-pages/))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: `?jsx` emits `<img>`/`srcset` as webp (format overridable); the docs mention no `<picture>` or `sizes`, so no first-party `<picture>` documented. ([image-optimization](https://qwik.dev/docs/integrations/image-optimization/))
- **Fine-grained client reactivity** — ✅ 1st-party: Signals/stores re-run dependent components; the FAQ says Qwik uses the vDOM "only sometimes" and otherwise updates the DOM directly for non-structural changes, without saying where the line falls. ([faq](https://qwik.dev/docs/faq/), [state](https://qwik.dev/docs/core/state/))
- **Built-in bundle analysis** — 🧪 Third-party: No visualizer/analyzer documented. First-party knobs: `qwikVite` `entryStrategy` and `qsymbol`-event analytics. The Insights lab is prototyping-stage. ([bundle](https://qwik.dev/docs/guides/bundle/), [insights](https://qwik.dev/docs/labs/insights/))
- **Third-party script strategies** — ✅ 1st-party: `qwik add partytown` (CLI integration shipped in `@builder.io/qwik`; it installs `@qwik.dev/partytown`, published from the QwikDev/partytown repo): render `QwikPartytown` with `forward=[...]`, mark scripts `type="text/partytown"`. The docs page itself names no npm package. ([partytown](https://qwik.dev/docs/integrations/partytown/))
- **Portable multi-host deployment** — ✅ 1st-party: `qwik add` adapters: Node (`express`, `fastify`), `vercel-edge`, `netlify-edge`, `cloudflare-pages`, `cloudflare-workers`. Vercel and Netlify are Edge-runtime adapters only; the docs do not label adapters "first-party" (source is the QwikDev/qwik repo). ([deployments](https://qwik.dev/docs/deployments/), [node](https://qwik.dev/docs/deployments/node/), [vercel-edge](https://qwik.dev/docs/deployments/vercel-edge/), [netlify-edge](https://qwik.dev/docs/deployments/netlify-edge/), [cloudflare-pages](https://qwik.dev/docs/deployments/cloudflare-pages/), [cloudflare-workers](https://qwik.dev/docs/deployments/cloudflare-workers/))
- **Service worker / offline support** — 🧪 Experimental: `@qwikdev/pwa` (0.0.4, published 2024-02-26 from the QwikDev org) adds a `qwikPwa()` Vite plugin and a `setupPwa()` call in `src/routes/service-worker.ts` that precaches built assets; its README says it is in its early stages, and qwik.dev does not document it. Qwik's own service worker only prefetched bundles and the preloader has replaced it. ([QwikDev/pwa](https://github.com/QwikDev/pwa), [bundle](https://qwik.dev/docs/guides/bundle/))
- **CSS code splitting** — ✅ 1st-party: `useStyles$()` and `useStylesScoped$()` load a component's styles only when the component renders: in the server HTML when it renders there, and on demand when it first renders in the browser. A plain `import './x.css'` does not split; the build merges those imports into one stylesheet. ([styles](https://qwik.dev/docs/core/styles/))
- **Per-route metadata** — ✅ 1st-party: Each route exports `head` (DocumentHead: title, meta, links incl. canonical). The function form gets `resolveValue` to read routeLoader$/routeAction$ data, and the result is rendered via `<RouterHead>` in SSR. ([pages](https://qwik.dev/docs/pages/))
- **Sitemap** — ✅ 1st-party: SSG builds generate sitemap.xml by default (path set by the static adapter's `sitemapOutFile` option). For SSR the docs give a dynamic sitemap route recipe. ([sitemaps](https://qwik.dev/docs/advanced/sitemaps/), [static-site-generation](https://qwik.dev/docs/guides/static-site-generation/))
- **robots.txt** — ✅ 1st-party: The default `npm create qwik` starter (starters/apps/empty, priority 1, 'Empty App (Qwik City + Qwik)') and the base starter both ship public/robots.txt. The sitemaps guide says to add a Sitemap line to it. ([public](https://github.com/QwikDev/qwik/tree/%40builder.io/qwik%401.20.3/starters/apps/empty/public), [sitemaps](https://qwik.dev/docs/advanced/sitemaps/))
- **LLM-readable content (llms.txt / markdown)** — 🧪 Third-party: No first-party llms.txt. The community Vite plugin qwik-llms-txt (0.2.0, 2026-04) generates llms.txt and llms-full.txt from Qwik City SSG pages. ([qwik-llms-txt](https://registry.npmjs.org/qwik-llms-txt), [pkg:qwik-llms-txt](https://www.pkgstats.com/pkg:qwik-llms-txt))
- **No-JS form actions** — ✅ 1st-party: routeAction$ with `<Form>`. The docs state '`<Form/>` component uses a native HTML `<form>` element, so it will work without JavaScript'. ([action](https://qwik.dev/docs/action/))
- **Coding-agent support** — 🧪 Experimental: First-party @qwik.dev/mcp (qwikMcp() Vite plugin plus a qwik-mcp CLI that connects agents to the running dev server) exists only for Qwik v2, at 2.0.0-rc.5. qwik.dev has no llms.txt (404) and v1 starters generate no agent rules. ([mcp](https://github.com/QwikDev/qwik/tree/main/packages/mcp), [mcp](https://registry.npmjs.org/@qwik.dev/mcp))
- **Social images** — 🧪 Third-party: The Qwik docs have an OG Image integration page that names `og-img` (fabian-hiller, 0.2.1, last published 2024-04; Satori and resvg, framework-agnostic): an `onGet` handler returns its `ImageResponse`, and the route's `head` export points `og:image` at the endpoint with an absolute URL. ([og-img](https://qwik.dev/docs/integrations/og-img/))
- **JSON-LD structured data** — 🔧 Manual: The Pages docs show a recipe: the `head` export's `scripts` entry takes `script: JSON.stringify({...})` (a string, not an object), and the app edits its `RouterHead` component to render `head.scripts` with `dangerouslySetInnerHTML`. The API reference marks `DocumentScript` as an alpha preview. ([pages](https://qwik.dev/docs/pages/), [qwik-city](https://qwik.dev/api/qwik-city/))

Unscored extras:

- `qwikify$` hydration eagerness options. ([react](https://qwik.dev/docs/integrations/react/))
- Optimizer `$` boundaries make many lazy-loadable symbols. ([optimizer](https://qwik.dev/docs/advanced/optimizer/), [think-qwik](https://qwik.dev/docs/concepts/think-qwik/))

## Angular (SSR)

**Version:** `@angular/ssr` 22.2.6 and `@angular/core` 22.2.5 (npm `latest` when checked; on 2026-12-09 `latest` is `@angular/ssr` 22.3.0 and `@angular/core` 22.3.2, and angular.dev was built at v22.3.0). The `angular-books` port now locks both at 22.3.0.

- **Production CSS inlining** — ✅ 1st-party: `optimization.styles.inlineCritical` defaults to `true`; critical CSS is inlined and the rest loads async. It is on in the default `production` config. ([workspace-config](https://angular.dev/reference/configs/workspace-config), [build](https://angular.dev/tools/cli/build))
- **Font optimization** — 🧪 Third-party: `optimization.fonts.inline` (default `true`) inlines external Google Fonts and Adobe Fonts CSS into the index HTML (needs internet at build). That removes one render-blocking stylesheet request, but the font files still load from the font host; no self-hosting, subsetting, or preload is documented. Self-hosting needs a package such as Fontsource, as for React Router, Qwik City, Marko, and Fresh. In our feature test with `fonts.inline` on, the Google CSS was inlined and the font file was still fetched from `fonts.gstatic.com`. ([workspace-config](https://angular.dev/reference/configs/workspace-config), [Fontsource](https://fontsource.org/docs/getting-started/introduction))
- **Image pipeline** — ✅ 1st-party: `NgOptimizedImage`: `priority` (fetchpriority=high, eager, SSR preload link), auto `srcset`, `placeholder` blur, lazy by default. Built-in loaders for Cloudflare Image Resizing, Cloudinary, ImageKit, Imgix, Netlify; it does not resize itself (the default loader is a no-op). ([image-optimization](https://angular.dev/guide/image-optimization))
- **Data/HTML caching** — ✅ 1st-party: `RenderMode.Prerender` build-time HTML; the `HttpClient` transfer cache (`withHttpTransferCacheOptions`) reuses SSR responses on hydration; per-route `headers`. No ISR/revalidate or server data cache documented. ([ssr](https://angular.dev/guide/ssr), [withHttpTransferCacheOptions](https://angular.dev/api/platform-browser/withHttpTransferCacheOptions))
- **Route prefetching** — ✅ 1st-party: Opt-in `withPreloading(PreloadAllModules)` preloads lazy route chunks; `@defer` has `prefetch on idle/viewport/hover`. No link hover/viewport prefetch documented. The default strategy is `NoPreloading`, so nothing is preloaded until `withPreloading(...)` is added. ([NoPreloading](https://angular.dev/api/router/NoPreloading), [PreloadAllModules](https://angular.dev/api/router/PreloadAllModules), [defer](https://angular.dev/guide/templates/defer))
- **Streaming SSR** — 🔧 Manual: No streaming render documented. The SSR guide describes rendering the page to a complete HTML document and then sending it, and the word "stream" does not appear in it. ([ssr](https://angular.dev/guide/ssr))
- **Early Hints / preload headers** — 🔧 Manual: No first-party preload `Link` headers or 103 Early Hints documented. Per-route `headers` in `ServerRoute` and `RESPONSE_INIT` can set a `Link` header by hand. ([ssr](https://angular.dev/guide/ssr))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: Incremental hydration via `@defer` with `hydrate on idle/viewport/interaction/hover/immediate/timer/when` and `hydrate never`; the v22 guide says it is enabled by default with `provideClientHydration()`. Stable since v20 per the [roadmap](https://angular.dev/roadmap) (developer preview in v19), and on by default since v22.0.0, when `withIncrementalHydration` was deprecated ([withIncrementalHydration](https://angular.dev/api/platform-browser/withIncrementalHydration)); the v22 guide pages carry no stability label. ([incremental-hydration](https://angular.dev/guide/incremental-hydration), [hydration](https://angular.dev/guide/hydration))
- **Per-route render modes** — ✅ 1st-party: `ServerRoute[]` in `app.routes.server.ts` with `RenderMode.Server/Client/Prerender`; `getPrerenderParams`, `fallback`, per-route `headers`/`status`; `outputMode: "static"` for static builds with no server. Stable since v20 per the [roadmap](https://angular.dev/roadmap) (developer preview in v19); the guide itself carries no stability label. ([ssr](https://angular.dev/guide/ssr))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: The `NgOptimizedImage` page says `<picture>` is not supported yet ("on our roadmap"); no art direction or `<source type>` format fallback is documented. Format is left to the configured image-CDN loader (the page says only that the loader sets "size, format, and image quality transformations"). Until then, hand-write the `<picture>` markup. ([image-optimization](https://angular.dev/guide/image-optimization))
- **Fine-grained client reactivity** — ✅ 1st-party: Signals (`signal`, `computed`, `linkedSignal`, `effect`, `resource`) track dependencies dynamically; zoneless is default from v21. The page gives no stability label. ([signals](https://angular.dev/guide/signals), [zoneless](https://angular.dev/guide/zoneless))
- **Built-in bundle analysis** — 🧪 Third-party: `ng build --stats-json` writes a stats file, and the viewer for it is an external esbuild analyzer. Default budgets warn at 500 kB and error at 1 MB on `initial`. ([build](https://angular.dev/cli/build), [build](https://angular.dev/tools/cli/build))
- **Third-party script strategies** — 🔧 Manual: No first-party script-loading primitive is documented; the runtime-performance page lists none. ([runtime-performance](https://angular.dev/best-practices/runtime-performance))
- **Portable multi-host deployment** — 🔧 Manual: Web-standard `AngularAppEngine` / `createRequestHandler` is portable, with `AngularNodeAppEngine` for Node and `outputMode: "static"`. SSR is documented for Node (first-party), Netlify (host-maintained `@netlify/angular-runtime`, Edge Function) and Cloudflare Workers. On Cloudflare, `create-cloudflare --framework=angular` scaffolds an SSR Worker (`AngularAppEngine`, `ssr.platform: "neutral"`). Cloudflare maintains it, not the Angular team, and the guide page itself does not mention SSR and its automatic-configuration example is assets-only. Vercel lists Angular only as a zero-config frontend framework and no Vercel Angular SSR page was found, so the four hosts this repo targets are not all covered. The deployment page also lists third-party `ng deploy` builders. We have lower confidence in this portability judgment. ([ssr](https://angular.dev/guide/ssr), [angular](https://docs.netlify.com/build/frameworks/framework-setup-guides/angular/), [angular](https://developers.cloudflare.com/workers/framework-guides/web-apps/more-web-frameworks/angular/), [frontend](https://vercel.com/docs/frameworks/frontend), [deployment](https://angular.dev/tools/cli/deployment))
- **Service worker / offline support** — ✅ 1st-party: `ng add @angular/pwa` adds `@angular/service-worker`, registers it, and creates `ngsw-config.json`; the build writes the hashed asset manifest, and the worker caches the app shell and configured data groups. ([getting-started](https://angular.dev/ecosystem/service-workers/getting-started), [service-workers](https://angular.dev/ecosystem/service-workers))
- **CSS code splitting** — ✅ 1st-party: Component styles (`styles`, `styleUrl`) are compiled into the component, so the styles of a lazy route or a `@defer` block arrive with its JavaScript chunk, and the server HTML carries the styles of the components it rendered. The global `styles` array in `angular.json` is one stylesheet for every page. ([styling](https://angular.dev/guide/components/styling), [workspace-config](https://angular.dev/reference/configs/workspace-config))
- **Per-route metadata** — ✅ 1st-party: Route `title` property (TitleStrategy) plus the Title and Meta services from @angular/platform-browser. Tags set during server rendering are serialized into the SSR `<head>`, and resolvers can feed them data. ([define-routes](https://angular.dev/guide/routing/define-routes), [Meta](https://angular.dev/api/platform-browser/Meta), [Title](https://angular.dev/api/platform-browser/Title))
- **Sitemap** — 🧪 Third-party: No first-party sitemap in @angular/ssr or prerendering. The community CLI ngx-sitemaps (0.5.0, 2026-08) builds a sitemap from prerendered routes after `ng build`. ([json-derulo/ngx-sitemaps](https://github.com/json-derulo/ngx-sitemaps), [ssr](https://angular.dev/guide/ssr))
- **robots.txt** — 🔧 Manual: `ng new` (application schematic common-files/public) ships only favicon.ico. No robots generation in @angular/ssr. ([public](https://github.com/angular/angular-cli/tree/main/packages/schematics/angular/application/files/common-files/public))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: No first-party or Angular-specific community llms.txt or markdown output for apps found. angular.dev/llms.txt covers Angular's own docs only. ([ssr](https://angular.dev/guide/ssr))
- **No-JS form actions** — 🔧 Manual: Angular forms (reactive, template-driven, signal forms) submit through client-side handlers. @angular/ssr has no server action/POST primitive, so a no-JS POST needs a hand-wired route in server.ts. ([forms](https://angular.dev/guide/forms), [ssr](https://angular.dev/guide/ssr))
- **Coding-agent support** — ✅ 1st-party: `ng new --ai-config` (claude-code, cursor, gemini-cli, open-ai-codex, vscode) generates AGENTS.md/CLAUDE.md/GEMINI.md-style rules. The Angular CLI MCP server (`npx @angular/cli mcp`: get_best_practices, search_documentation, devserver tools) and Agent Skills are listed on angular.dev/ai. ([schema.json](https://github.com/angular/angular-cli/blob/main/packages/schematics/angular/ng-new/schema.json), [mcp](https://angular.dev/ai/mcp), [develop-with-ai](https://angular.dev/ai/develop-with-ai))
- **Social images** — 🔧 Manual: No first-party share-image generation documented; the `Meta` service only adds and updates `<meta>` tags, and no Angular package for generating the image was found on npm. The app builds an endpoint or build script with a generic renderer. ([ssr](https://angular.dev/guide/ssr), [Meta](https://angular.dev/api/platform-browser/Meta))
- **JSON-LD structured data** — 🧪 Third-party: No structured-data API in Angular; the `Meta` service handles `<meta>` tags only. Community `@davidlj95/ngx-meta` 22.0.0 (davidlj95; peers `@angular/core ^20 || ^21 || ^22`) sets Open Graph, Twitter Card and JSON-LD structured data with SSR support. `ngx-json-ld` and `@ngx-lite/json-ld` are stale. ([ngx-meta](https://github.com/davidlj95/ngx-meta), [Meta](https://angular.dev/api/platform-browser/Meta))

Unscored extras:

- `@defer` `prefetch` triggers, event replay, `withAppShell`, `RESPONSE_INIT` for runtime headers. ([defer](https://angular.dev/guide/templates/defer), [hydration](https://angular.dev/guide/hydration), [ssr](https://angular.dev/guide/ssr))
- Zoneless default (v21+). ([zoneless](https://angular.dev/guide/zoneless))
- Experimental WebMCP tools through `provideExperimentalWebMcpTools`. ([webmcp](https://angular.dev/ai/webmcp))

## Marko

**Version:** `marko` 6.5.1, `@marko/run` 0.11.19 (pre-1.0), `@marko/vite` 6.1.14 (npm `latest` when labeled; on 2026-12-09 it is 6.5.6 / 0.11.21 / 6.1.15); the `marko-books` port now resolves `marko` 6.5.2 / `@marko/run` 0.11.19 / `@marko/vite` 6.1.15.

- **Production CSS inlining** — 🔧 Manual: `<style>` is bundled and loaded once, and no first-party inlining option is documented (a Vite `?inline` import would be by hand). ([styling](https://markojs.com/docs/guide/styling))
- **Font optimization** — 🧪 Third-party: No font primitive documented; self-host by hand with a community package such as Fontsource (as the `marko-books` `optimized` branch does). The Core Tags reference only shows a Google Fonts `@import` inside `<html-style>` (a raw `<style>` tag). ([core-tag](https://markojs.com/docs/reference/core-tag), [styling](https://markojs.com/docs/guide/styling))
- **Image pipeline** — 🧪 Third-party: No image component or optimizer documented; the native-tag page and the full reference contain only an `og:image` meta example and plain `<img>`. `@marko/vite` rewrites static relative `<img src>` paths to hashed Vite assets but does not resize or convert. A host image CDN wired by hand is the third-party route, as for React Router and Ember. ([native-tag](https://markojs.com/docs/reference/native-tag))
- **Data/HTML caching** — 🔧 Manual: Marko Run documents no data cache, ISR, or cache-header API. `@marko/run-adapter-static` builds the whole app into static files by crawling relative links (`urls` option for extras), with no revalidation and no per-route choice, so it does not cache a server-rendered app. Otherwise the app hand-sets `Cache-Control` on web-standard Request/Response, the same basis as Fresh. Our feature test passed only by setting `Cache-Control` by hand in the route's `GET` handler. ([adapters](https://markojs.com/docs/marko-run/adapters))
- **Route prefetching** — 🔧 Manual: No prefetch/preload API in the Marko Run docs or full reference. Lazy `load` triggers (`visible`, `idle`, `media`, events) defer a tag's JS only and do not prefetch routes. ([lazy-loading](https://markojs.com/docs/reference/lazy-loading))
- **Streaming SSR** — ✅ 1st-party: Streaming is the default. Marko flushes HTML up to each `<await>` and sends the rest when its promise resolves; a `<try>` with `@placeholder` opts into out-of-order streaming and shows the placeholder first. ([streaming](https://markojs.com/docs/explanation/streaming))
- **Early Hints / preload headers** — 🔧 Manual: No first-party preload `Link` headers or 103 Early Hints documented. Handlers return web-standard `Response` objects, so a `Link` header is set by hand in a `+handler` or `+middleware` file. ([file-based-routing](https://markojs.com/docs/marko-run/file-based-routing))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: Zero JS by default; the compiler ships only interactive code and the client resumes instead of re-running templates; `import X from "<tag>" with { load: "visible#hero" }` defers a tag bundle. The docs describe an islands-like result without a server/client component split. ([fine-grained-bundling](https://markojs.com/docs/explanation/fine-grained-bundling), [why-is-marko-fast](https://markojs.com/docs/explanation/why-is-marko-fast), [lazy-loading](https://markojs.com/docs/reference/lazy-loading))
- **Per-route render modes** — 🔧 Manual: Marko Run documents streaming SSR; the static adapter is app-wide and `+meta.*` is static metadata only. No per-route render-mode switch documented. ([file-based-routing](https://markojs.com/docs/marko-run/file-based-routing), [adapters](https://markojs.com/docs/marko-run/adapters))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: All native HTML tags are supported, so `<picture>` is hand-written. No first-party image helper documented on the native-tag page or in the full reference. ([native-tag](https://markojs.com/docs/reference/native-tag))
- **Fine-grained client reactivity** — ✅ 1st-party: The compiler resolves reactivity per expression; "no dependency tracking happens at runtime"; `<let>` / `<const>`. ([why-is-marko-fast](https://markojs.com/docs/explanation/why-is-marko-fast))
- **Built-in bundle analysis** — 🧪 Third-party: The CLI has only `dev`, `build`, `preview`; the Vite plugin options are `routesDir`, `adapter`, `trailingSlashes`. No first-party analyzer documented; Marko Run builds with Vite, so the third-party route is a community visualizer such as [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer). ([cli](https://markojs.com/docs/marko-run/cli), [vite-plugin](https://markojs.com/docs/marko-run/vite-plugin))
- **Third-party script strategies** — 🔧 Manual: `<script>` is effect-like, not a loader; `<html-script>` emits a raw tag. No loading strategies documented. ([core-tag](https://markojs.com/docs/reference/core-tag))
- **Portable multi-host deployment** — ✅ 1st-party: Official adapters for Node, Static and Netlify (Functions or Edge, needs `netlify.toml`) are on the adapters page. Cloudflare Workers (`@marko/run-adapter-cloudflare`) is announced as an official adapter in the markojs.com [October 2026 newsletter](https://markojs.com/docs/newsletter/october-2026) but is not yet on the adapters page. `@marko/run-adapter-vercel` (npm 0.1.1) is published from the `marko-js/run` repository by the same maintainers as `@marko/run` and is documented only in its repo README, not on markojs.com. None is labeled experimental. The `marko-books` port deploys with all three. ([adapters](https://markojs.com/docs/marko-run/adapters))
- **Service worker / offline support** — 🔧 Manual: No service worker support documented in the Marko or Marko Run docs. Hand-write the worker, serve it as a static file, and register it from a `<script>`. ([file-based-routing](https://markojs.com/docs/marko-run/file-based-routing))
- **CSS code splitting** — ✅ 1st-party: There is nothing to enable. Styles in a component's `<style>` block or in a CSS file it imports are bundled per route, and each page's HTML links only its own route's stylesheets. The styling page does not describe the split; we saw it in a scratch build. ([styling](https://markojs.com/docs/guide/styling))
- **Per-route metadata** — 🔧 Manual: Marko has no head API or `<title>` hoisting. Marko Run's +meta.* files only attach static route metadata as ctx.meta/$global.meta, and handler data reaches $global.data. The global +layout.marko `<head>` must read and render these by hand. ([file-based-routing](https://markojs.com/docs/marko-run/file-based-routing), [data-loading](https://markojs.com/docs/marko-run/data-loading))
- **Sitemap** — 🔧 Manual: The Marko Run routing docs show a hand-written `sitemap.xml`/+handler.ts route (escaped path) as the example. The static adapter crawls links but emits no sitemap. ([file-based-routing](https://markojs.com/docs/marko-run/file-based-routing), [adapters](https://markojs.com/docs/marko-run/adapters))
- **robots.txt** — 🔧 Manual: create-marko's DEFAULT_TEMPLATE is 'basic' (marko-js/examples/examples/basic), which has no robots.txt. Marko Run does not generate one. ([create.ts](https://github.com/marko-js/cli/blob/main/packages/create/src/create.ts), [basic](https://github.com/marko-js/examples/tree/master/examples/basic))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: No first-party or Marko-specific community llms.txt/markdown output for apps. markojs.com/llms.txt covers Marko's own docs. ([file-based-routing](https://markojs.com/docs/marko-run/file-based-routing))
- **No-JS form actions** — ✅ 1st-party: Marko Run 'Forms': a route with a +page.marko and a Run.POST handler (form validator) answers a plain `<form method="post">` with HTML. next({issues}) re-renders the page with errors, or ctx.redirect does Post/Redirect/Get. Neither path needs client JS. ([data-loading](https://markojs.com/docs/marko-run/data-loading), [validation](https://markojs.com/docs/marko-run/validation))
- **Coding-agent support** — ✅ 1st-party: The Marko team publishes agent skills in marko-js/marko/skills (marko-best-practices, marko-5-to-6-migration), installed with `npx skills add marko-js/marko`. markojs.com also serves a docs llms.txt aimed at AI assistants. ([skills](https://github.com/marko-js/marko/tree/main/skills), [llms.txt](https://markojs.com/llms.txt))
- **Social images** — 🔧 Manual: No first-party share-image generation documented, and no Marko package for it was found on npm. A Marko Run handler file can return a non-HTML response, so the app wires a generic renderer (Satori, `@vercel/og`) into one. ([file-based-routing](https://markojs.com/docs/marko-run/file-based-routing))
- **JSON-LD structured data** — 🔧 Manual: No structured-data API and no head API. The app writes `<html-script type="application/ld+json">${JSON.stringify(obj)}</html-script>` itself; Marko escapes `</script`, `<script` and `<!--` in the body, and the runtime changelog names `application/ld+json` among the covered types. ([native-tag](https://markojs.com/docs/reference/native-tag), [CHANGELOG](https://github.com/marko-js/marko/blob/main/packages/runtime-tags/CHANGELOG.md))

Unscored extras:

- Lazy `load` triggers; automatic fine-grained bundling; CSP nonce support (`$global.cspNonce`). ([lazy-loading](https://markojs.com/docs/reference/lazy-loading), [fine-grained-bundling](https://markojs.com/docs/explanation/fine-grained-bundling), [template](https://markojs.com/docs/reference/template))

## Fresh

**Version:** Fresh 2.3.3 (`jsr:@fresh/core`, JSR latest; Deno; docs at usefresh.dev).

- **Production CSS inlining** — 🔧 Manual: No first-party CSS inlining documented. Vite bundles CSS imported from `client.ts`; a per-route `css` export adds stylesheets. A Vite `?inline` import is hand-wired: Fresh's docs do not cover it, and the Fresh port's feature test needed a small `resolveId` plugin in `vite.config.ts` to keep the query. ([vite](https://usefresh.dev/docs/advanced/vite), [file-routing](https://usefresh.dev/docs/concepts/file-routing))
- **Font optimization** — 🧪 Third-party: No first-party font handling documented; fonts appear only as files in `static/` referenced by URL. The third-party route is [Fontsource](https://fontsource.org) packages, which the Fresh docs do not mention. ([static-files](https://usefresh.dev/docs/concepts/static-files))
- **Image pipeline** — 🧪 Third-party: The docs say there is no built-in optimization pipeline and suggest `vite-imagetools` or a CDN. Fresh adds long-lived cache headers to `src`/`srcset` (opt out with `data-fresh-disable-lock`); `asset()` / `assetSrcSet()` exist in `fresh/runtime`. ([static-files](https://usefresh.dev/docs/concepts/static-files), [api-reference](https://usefresh.dev/docs/advanced/api-reference))
- **Data/HTML caching** — 🔧 Manual: No first-party cache documented; set `Cache-Control` by hand via `page(data, { headers })`. Build-time prerender exists only as an open, unmerged PR. It is not in the docs and we do not credit it. ([data-fetching](https://usefresh.dev/docs/concepts/data-fetching), [3766](https://github.com/freshframework/fresh/pull/3766))
- **Route prefetching** — 🔧 Manual: No first-party prefetch documented; partials (`f-client-nav`, `f-partial`) fetch on click only. ([partials](https://usefresh.dev/docs/advanced/partials))
- **Streaming SSR** — 🔧 Manual: No streamed page rendering documented. The docs show a `ReadableStream` returned from an API handler only, and describe no way to flush part of a page early. ([common-patterns](https://usefresh.dev/docs/examples/common-patterns), [data-fetching](https://usefresh.dev/docs/concepts/data-fetching))
- **Early Hints / preload headers** — 🔧 Manual: No first-party preload `Link` headers or 103 Early Hints documented. Set a `Link` header by hand through `page(data, { headers })` or a middleware. ([data-fetching](https://usefresh.dev/docs/concepts/data-fetching))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: Islands are the core model: only island JS ships and bundles are code-split; files live in `islands/` or `(_islands)`; props must be serializable. No lazy/idle/visible hydration timing is documented; Preact `lazy()` + `<Suspense>` is documented for code-splitting an island. ([islands](https://usefresh.dev/docs/concepts/islands), [architecture](https://usefresh.dev/docs/concepts/architecture), [common-patterns](https://usefresh.dev/docs/examples/common-patterns))
- **Per-route render modes** — 🔧 Manual: Pages render to HTML on the server; no per-route prerender/SPA/ISR option is documented (`RouteConfig` covers `routeOverride`, `skipAppWrapper`, `skipInheritedLayouts`, `csp` and `methods`; none selects a render mode). ([architecture](https://usefresh.dev/docs/concepts/architecture), [routing](https://usefresh.dev/docs/concepts/routing), [file-routing](https://usefresh.dev/docs/concepts/file-routing))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: No first-party `<picture>` component documented; the docs point to `vite-imagetools` or a CDN, with markup hand-written. ([static-files](https://usefresh.dev/docs/concepts/static-files))
- **Fine-grained client reactivity** — ✅ 1st-party: Preact signals (`useSignal` from `@preact/signals`, a dependency of `@fresh/core` and part of the `@fresh/init` scaffold). Fresh serializes signal props so islands share state. ([signals](https://usefresh.dev/docs/concepts/signals), [sharing-state-between-islands](https://usefresh.dev/docs/examples/sharing-state-between-islands))
- **Built-in bundle analysis** — 🧪 Third-party: No first-party analyzer documented; the Vite page mentions only `vite-plugin-inspect` as a debugging aid. ([vite](https://usefresh.dev/docs/advanced/vite))
- **Third-party script strategies** — 🔧 Manual: No first-party script primitive documented; the head page lists `<script>` with no loading-strategy guidance. ([head](https://usefresh.dev/docs/advanced/head))
- **Portable multi-host deployment** — 🔧 Manual: The docs cover Deno Deploy, `deno compile`, Docker, and Cloudflare Workers (via `@cloudflare/vite-plugin` and a hand-written `server.js`; stability not stated). Node, Vercel, and Netlify are not documented; no official guide was found. ([deployment](https://usefresh.dev/docs/deployment), [cloudflare-workers](https://usefresh.dev/docs/deployment/cloudflare-workers), [docker](https://usefresh.dev/docs/deployment/docker), [deno-deploy](https://usefresh.dev/docs/deployment/deno-deploy))
- **Service worker / offline support** — 🔧 Manual: No service worker support documented. Put a hand-written worker in `static/` and register it from an island. ([static-files](https://usefresh.dev/docs/concepts/static-files))
- **CSS code splitting** — ✅ 1st-party: There is nothing to enable with the Vite build. CSS imported from a route or island is emitted per route, and the server HTML links only the matched route's stylesheets. The docs do not describe the split; we saw it in a scratch build. ([vite](https://usefresh.dev/docs/advanced/vite))
- **Per-route metadata** — ✅ 1st-party: `<Head>` from `fresh/runtime` in a route page sets `<title>`/`<meta>`, overriding `_app.tsx` defaults via the same `key`; data can come from the handler or `ctx.state`. ([head](https://usefresh.dev/docs/advanced/head))
- **Sitemap** — 🧪 Third-party: No first-party sitemap; the community JSR package `@elsoul/fresh-sitemap` (for Fresh v2) scans `routes/` and writes sitemap.xml at build time. ([fresh-sitemap](https://jsr.io/@elsoul/fresh-sitemap), [docs](https://usefresh.dev/docs))
- **robots.txt** — 🧪 Third-party: The starter (`jsr:@fresh/init`) writes only favicon.ico, logo.svg and styles to `static/`, so there is no robots.txt. The community `@elsoul/fresh-sitemap` example calls `saveSitemapAndRobots` with `robotsPath: static/robots.txt`. ([init.ts](https://github.com/freshframework/fresh/blob/main/packages/init/src/init.ts), [fresh-sitemap](https://jsr.io/@elsoul/fresh-sitemap))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: No first-party or Fresh-specific llms.txt/markdown output found, and the starter ships none. Hand-write a static file or route. ([init.ts](https://github.com/freshframework/fresh/blob/main/packages/init/src/init.ts), [docs](https://usefresh.dev/docs))
- **No-JS form actions** — ✅ 1st-party: Forms guide: Fresh 'relies on native browser support' for `<form method="post">`; a `define.handlers` POST reads `ctx.req.formData()` and returns 303 with no client JS. ([forms](https://usefresh.dev/docs/advanced/forms))
- **Coding-agent support** — ✅ 1st-party: Deno's official agent skills (`denoland/skills`, installable Claude plugin) include `deno-frontend` with a Fresh 2.x reference (`references/FRESH.md`). usefresh.dev has no llms.txt (404). ([SKILL](https://github.com/denoland/skills/blob/main/skills/deno-frontend/SKILL.md), [agents](https://deno.com/agents.md))
- **Social images** — 🔧 Manual: No first-party share-image generation documented in the Fresh docs, the `@fresh/*` packages or `denoland/skills`; Fresh's own site only sets `og:image` from `ctx.state`. The app wires a generic renderer into a route handler. ([head](https://usefresh.dev/docs/advanced/head), [routing](https://usefresh.dev/docs/concepts/routing), [_app.tsx](https://github.com/denoland/fresh/blob/main/www/routes/_app.tsx))
- **JSON-LD structured data** — 🔧 Manual: No structured-data API or recipe in the docs; `<Head>` takes JSX children only. The app writes `<script type="application/ld+json" dangerouslySetInnerHTML={{ __html: JSON.stringify(obj) }} />` and escapes `<` itself. ([head](https://usefresh.dev/docs/advanced/head), [rendering-raw-html](https://usefresh.dev/docs/examples/rendering-raw-html))

Unscored extras:

- View Transitions via `f-view-transition` with `f-client-nav`, no polyfill. ([view-transitions](https://usefresh.dev/docs/advanced/view-transitions))
- Built-in OpenTelemetry support. ([introduction](https://usefresh.dev/docs/introduction))
- Streaming handler and `Server-Timing` middleware examples. ([common-patterns](https://usefresh.dev/docs/examples/common-patterns))
- Vite-hashed assets; `asset()` one-year cache lifetime. ([static-files](https://usefresh.dev/docs/concepts/static-files))

## Analog

**Version:** `@analogjs/platform` 3.0.0 (npm `latest` on 2026-11-25; analogjs.org documents v3). The Books port (`analog-books`) runs it with Angular 22.3 and Nitro 2.14.

- **Production CSS inlining** — 🔧 Manual: No first-party CSS inlining documented. Analog builds with Vite and its `index.html` links `src/styles.css`; Angular CLI's `inlineCritical` is an `angular.json` build option and is not listed among the `analog()` options. Inline by hand. ([style-pipeline](https://analogjs.org/docs/guides/style-pipeline), [migrating](https://analogjs.org/docs/guides/migrating))
- **Font optimization** — 🧪 Third-party: No first-party font handling documented; the style pipeline guide covers stylesheet preprocessing only. The third-party route is [Fontsource](https://fontsource.org) packages imported from the global stylesheet. ([style-pipeline](https://analogjs.org/docs/guides/style-pipeline))
- **Image pipeline** — ✅ 1st-party: Angular's `NgOptimizedImage` from `@angular/common`, a required dependency of every Analog app: `ngSrc`, `priority`, automatic `srcset`, lazy loading, and loaders for Cloudflare, Cloudinary, ImageKit, Imgix and Netlify. It is an Angular-team package, and the Analog docs do not cover images. ([image-optimization](https://angular.dev/guide/image-optimization))
- **Data/HTML caching** — ✅ 1st-party: `analog({ prerender: { routes } })` renders listed routes to static HTML at build time, `static: true` builds a server-less site, and prerendered server-side data is written as static files. Set response headers with h3 `setResponseHeader` in middleware or API routes. No ISR or revalidate option documented. ([static-site-generation](https://analogjs.org/docs/features/server/static-site-generation), [middleware](https://analogjs.org/docs/features/routing/middleware))
- **Route prefetching** — ✅ 1st-party: Angular Router preloading: pass `withPreloading(PreloadAllModules)` to `provideFileRouter(...)`, which accepts Angular router features, to preload lazy route chunks. The Analog docs show other router features there (`withComponentInputBinding`, `withNavigationErrorHandler`) and no preloading example. No link hover or viewport prefetch documented. ([routing](https://analogjs.org/docs/features/routing/overview), [PreloadAllModules](https://angular.dev/api/router/PreloadAllModules))
- **Streaming SSR** — 🧪 Experimental: The streaming SSR page says it "is experimental and opt-in". Set `analog({ experimental: { streaming: true } })` in the Vite config and export `renderStream(AppComponent, config)` from `@analogjs/router/server` in `main.server.ts`; it needs Angular 21+ and Vite 6+, and builds on incremental hydration (`@defer` blocks). The default SSR path stays buffered. ([streaming-ssr](https://analogjs.org/docs/features/server/streaming-ssr))
- **Early Hints / preload headers** — 🔧 Manual: No first-party preload `Link` headers or 103 Early Hints documented. Set a `Link` header by hand with h3 `setResponseHeader` in server middleware. ([middleware](https://analogjs.org/docs/features/routing/middleware))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: Angular incremental hydration: `@defer (hydrate on viewport | idle | interaction | immediate)` blocks, enabled with `provideClientHydration(withIncrementalHydration())` on Angular 21 and by default on Angular 22. Analog's streaming SSR page builds on it; streaming itself is experimental (`experimental.streaming`). ([streaming-ssr](https://analogjs.org/docs/features/server/streaming-ssr), [incremental-hydration](https://angular.dev/guide/incremental-hydration))
- **Per-route render modes** — ✅ 1st-party: SSR is the default; `routeRules: { '/admin/**': { ssr: false } }` in the Nitro config renders matching routes on the client only, and `prerender.routes` lists the routes built as static HTML. ([server-side-rendering](https://analogjs.org/docs/features/server/server-side-rendering), [static-site-generation](https://analogjs.org/docs/features/server/static-site-generation))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: The `NgOptimizedImage` page says `<picture>` is not supported yet; hand-write the markup. ([image-optimization](https://angular.dev/guide/image-optimization))
- **Fine-grained client reactivity** — ✅ 1st-party: Angular signals (`signal`, `computed`, `resource`); Analog's own `injectServerFn` returns an Angular `resource` that refetches when a signal it reads changes. Zoneless change detection is the default from Angular 21. ([server-functions](https://analogjs.org/docs/features/data-fetching/server-functions), [signals](https://angular.dev/guide/signals))
- **Built-in bundle analysis** — 🧪 Third-party: No first-party analyzer documented; Analog builds with Vite, so the third-party route is a community visualizer such as [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer). ([deployment](https://analogjs.org/docs/features/deployment/overview))
- **Third-party script strategies** — 🔧 Manual: No first-party script-loading primitive documented in the Analog docs. ([server-side-rendering](https://analogjs.org/docs/features/server/server-side-rendering))
- **Portable multi-host deployment** — ✅ 1st-party: Nitro presets ship inside Analog's own `@analogjs/vite-plugin-nitro`. Node is the default output, Vercel and Netlify deploy "with no additional configuration", and Cloudflare Pages needs `BUILD_PRESET=cloudflare-pages`. ([deployment](https://analogjs.org/docs/features/deployment/overview), [providers](https://analogjs.org/docs/features/deployment/providers), [vite-plugin-nitro](https://analogjs.org/docs/packages/vite-plugin-nitro/overview))
- **Service worker / offline support** — 🔧 Manual: No service worker support documented in the Analog docs. Angular's `ng add @angular/pwa` "enables service worker build support in the CLI", and Analog replaces the Angular CLI build with Vite, so the `ngsw.json` asset manifest is not generated for you. Hand-write the worker and register it. ([angular service workers](https://angular.dev/ecosystem/service-workers/getting-started), [migrating](https://analogjs.org/docs/guides/migrating))
- **CSS code splitting** — ✅ 1st-party: Angular component styles (`styles`, `styleUrl`) ship with the component, so a lazy route's styles arrive with its chunk and the server HTML carries the styles of the rendered components. A plain `import './x.css'` in a page file also splits, but that CSS arrives only with the client chunk and is not in the server HTML, so use component styles. The Analog docs do not cover this; we saw it in a scratch build. ([style-pipeline](https://analogjs.org/docs/guides/style-pipeline), [Angular styling](https://angular.dev/guide/components/styling))
- **Per-route metadata** — ✅ 1st-party: `routeMeta: RouteMeta` exports `title` and a `meta` array (incl. og:title etc.) per route, merged from parent to child; Angular Title/Meta render into the SSR head. ([metadata](https://analogjs.org/docs/features/routing/metadata))
- **Sitemap** — ✅ 1st-party: `analog({ prerender: { sitemap: { host, defaults, include, exclude, transform } } })` writes sitemap.xml for prerendered routes. ([static-site-generation](https://analogjs.org/docs/features/server/static-site-generation))
- **robots.txt** — 🔧 Manual: create-analog `latest` (default) and `minimal` templates ship no robots.txt in `public/` (favicons/svgs only), and the Analog docs document no robots generation; add `public/robots.txt` by hand. ([public](https://github.com/analogjs/analog/tree/v3.0.1/packages/create-analog/template-latest/public), [static-site-generation](https://analogjs.org/docs/features/server/static-site-generation))
- **LLM-readable content (llms.txt / markdown)** — ✅ 1st-party: Prerender option `outputSourceFile` emits the source Markdown alongside each prerendered route (`/blog/my-post.md`) 'to make prerendered pages more accessible to LLMs'. No llms.txt generator for apps (analogjs.org's own llms.txt is site-specific). ([static-site-generation](https://analogjs.org/docs/features/server/static-site-generation))
- **No-JS form actions** — 🔧 Manual: `FormAction` directive + `.server.ts` `action` is described as 'progressive-enhancement-style', but the directive calls `preventDefault()` and fetches `/api/_analog/pages/<path>`; page actions are only registered under that API path, so a no-JS native POST to the page URL never reaches the action (and actions return `json()`). No-JS needs a hand-wired server route. ([forms](https://analogjs.org/docs/guides/forms), [form-action.directive.ts](https://github.com/analogjs/analog/blob/beta/packages/router/src/lib/form-action.directive.ts), [get-page-handlers.ts](https://github.com/analogjs/analog/blob/beta/packages/vite-plugin-nitro/src/lib/utils/get-page-handlers.ts))
- **Coding-agent support** — ✅ 1st-party: create-analog templates (latest, minimal, blog) ship AGENTS.md and CLAUDE.md pointing at `node_modules/@analogjs/platform/AGENTS.md`; the platform package also ships an Agent Plugins manifest with an `analogjs` SKILL.md. ([ai](https://analogjs.org/docs/integrations/ai), [template-latest](https://github.com/analogjs/analog/tree/v3.0.1/packages/create-analog/template-latest))
- **Social images** — ✅ 1st-party: `ImageResponse` from `@analogjs/content/og` (`@analogjs/content` 3.0.1) renders HTML or Tailwind `tw` markup to a 1200x630 PNG with Satori, satori-html and sharp, from an API route the app writes (for example `src/server/routes/api/v1/og-images.ts`); route meta points `og:image` and `twitter:image` at it. Not marked experimental. You get the module and write the endpoint yourself; there is no per-route file convention. ([og-image-generation](https://analogjs.org/docs/features/api/og-image-generation), [metadata](https://analogjs.org/docs/features/routing/metadata))
- **JSON-LD structured data** — ✅ 1st-party: `RouteMeta.jsonLd` takes an object, an array of objects, or a resolver function; Analog serializes it into `<script type="application/ld+json">`, "included in SSR and prerendered HTML", and updates it on route changes. The `@analogjs/router` 3.0.1 serializer escapes `<`, `>`, `&`, U+2028 and U+2029. The docs example types the object with `schema-dts`. ([metadata](https://analogjs.org/docs/features/routing/metadata))

Unscored extras:

- A server function read resolved during SSR is transferred to the client, so the browser does not refetch it on hydration. ([server-functions](https://analogjs.org/docs/features/data-fetching/server-functions))
- Automatic `sitemap.xml` for prerendered pages, and prerendering of Markdown pages from a content directory. ([static-site-generation](https://analogjs.org/docs/features/server/static-site-generation))

## Vike

**Version:** `vike` 0.4.270 with `vike-react` 0.6.32, `vike-vue` 0.9.16 and `vike-solid` 0.8.8 (npm `latest` on 2026-11-25). Vike is pre-1.0. The labels assume one of the three UI extensions is installed. The Books port (`vike-books`) uses `vike-react`.

- **Production CSS inlining** — 🔧 Manual: No first-party CSS inlining documented; Vike injects `<link rel="stylesheet">` tags for a page's CSS. `injectFilter()` only moves or drops injected tags. Inline by hand, for example with a Vite `?inline` import. ([preloading](https://vike.dev/preloading))
- **Font optimization** — 🧪 Third-party: No first-party font module documented. Vike injects `<link rel="preload" as="font">` for font files a page imports, but it does not download, subset or self-host fonts; the third-party route is [Fontsource](https://fontsource.org). ([preloading](https://vike.dev/preloading))
- **Image pipeline** — 🧪 Third-party: No image component or optimizer documented; the `+image` setting only sets the `og:image` preview. Use a community package such as `@unpic/react` or a host image CDN. ([image](https://vike.dev/image), [static-directory](https://vike.dev/static-directory))
- **Data/HTML caching** — ✅ 1st-party: `prerender: true` renders pages to static HTML at build time, per page or for the whole app. `+headersResponse` sets response headers such as `Cache-Control` per page; it is marked beta. On Vercel, `vercel: { isr: { expiration: 30 } }` in a page's `+config.js` opts into ISR through `vite-plugin-vercel`. No data cache documented. ([pre-rendering](https://vike.dev/pre-rendering), [headersResponse](https://vike.dev/headersResponse), [vercel](https://vike.dev/vercel))
- **Route prefetching** — ✅ 1st-party: `prefetchStaticAssets: 'hover' | 'viewport' | false`, default `'hover'`, per page, with a per-link `data-prefetch-static-assets` override and a programmatic `prefetch('/url')`. Only static assets are prefetched; page data is not. ([prefetchStaticAssets](https://vike.dev/prefetchStaticAssets), [prefetch](https://vike.dev/prefetch))
- **Streaming SSR** — ✅ 1st-party: Set `stream: true` in a `+config.js`, for the whole app or per page; it needs `ssr: true` and one of `vike-react`, `vike-vue` or `vike-solid`. The default is `false`. The deferred parts are the UI framework's own async boundaries: `vike-react` streams through `react-streaming`, and `vike-react-query`'s `useSuspenseQuery()` shows a `<Suspense>` fallback while the rest of the page renders. ([stream](https://vike.dev/stream), [streaming](https://vike.dev/streaming), [vike-react-query](https://github.com/vikejs/vike-react/tree/main/packages/vike-react-query))
- **Early Hints / preload headers** — ✅ 1st-party: Vike builds the list of a page's assets as `pageContext.httpResponse.earlyHints` (each entry has an `earlyHintLink` value), so the app does not list assets by hand. The server sends the 103 with its runtime's API, e.g. `res.writeEarlyHints({ link: earlyHints.map((e) => e.earlyHintLink) })` on Node 18+. Not marked experimental or beta. ([preloading](https://vike.dev/preloading))
- **Islands / partial hydration / lazy slices** — 🔧 Manual: No islands or partial hydration documented. `<ClientOnly>` renders a component in the browser only, which is client-only rendering. The React Server Components extension `vike-react-rsc` is listed as work in progress (npm 0.0.0) and is not credited. ([ClientOnly](https://vike.dev/ClientOnly), [extensions](https://vike.dev/extensions))
- **Per-route render modes** — ✅ 1st-party: Per-page `ssr: false` (SPA) and `prerender: true | false` (SSG) in `+config.js`, inherited by every page under that directory; `stream` is per page too. ([ssr](https://vike.dev/ssr), [pre-rendering](https://vike.dev/pre-rendering), [stream](https://vike.dev/stream))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: No first-party `<picture>` helper documented; hand-write the markup. ([image](https://vike.dev/image))
- **Fine-grained client reactivity** — ✅ 1st-party: The Vike-team UI extensions bring the UI framework's own reactivity: Solid signals with `vike-solid`, Vue refs with `vike-vue`, and the first-party [React Compiler](https://react.dev/learn/react-compiler) for `vike-react`, added to the React Vite plugin. ([vike-solid](https://vike.dev/vike-solid), [vike-vue](https://vike.dev/vike-vue), [vike-react](https://vike.dev/vike-react))
- **Built-in bundle analysis** — 🧪 Third-party: No first-party analyzer documented; Vike is a Vite plugin, so the third-party route is a community visualizer such as [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer). ([settings](https://vike.dev/settings))
- **Third-party script strategies** — 🔧 Manual: No first-party script-loading strategy documented; add scripts by hand in `+Head` and `+client.js`. ([head-tags](https://vike.dev/head-tags))
- **Portable multi-host deployment** — 🧪 Third-party: `+server` gives a built-in server for Node, Bun and Deno self-hosting. Cloudflare uses Cloudflare's `@cloudflare/vite-plugin`, Netlify uses Netlify's `@netlify/vite-plugin`, and Vercel uses `vite-plugin-vercel`; none of the three is a `vike` package. ([self-host](https://vike.dev/self-host), [cloudflare](https://vike.dev/cloudflare), [vercel](https://vike.dev/vercel), [netlify](https://vike.dev/netlify))
- **Service worker / offline support** — 🔧 Manual: No service worker support documented in the Vike docs or its extension list. Hand-write the worker, serve it from `public/`, and register it from `+client.js`. ([static-directory](https://vike.dev/static-directory), [extensions](https://vike.dev/extensions))
- **CSS code splitting** — ✅ 1st-party: There is no setting to turn on. CSS imported from a `+Page` or `+Layout` file is built with that page's chunk, and the server HTML links only the matched page's stylesheets. Vike has no page on CSS splitting; we saw this in a scratch build. ([preloading](https://vike.dev/preloading))
- **Per-route metadata** — ✅ 1st-party: `+title`, `+description`, `+image` settings (also as functions of `pageContext`), `useConfig()` from `+data` for loader-driven values, and `+Head` for canonical/OG tags, from vike-react/vue/solid. ([head-tags](https://vike.dev/head-tags), [useConfig](https://vike.dev/useConfig))
- **Sitemap** — 🧪 Third-party: No official sitemap; community Vite plugin `@qalisa/vike-plugin-sitemap` generates sitemap.xml from `pages/` (also `vike-sitemap-generator`). ([vike-plugin-sitemap@1.6.1](https://unpkg.com/@qalisa/vike-plugin-sitemap@1.6.1/README.md), [llms.txt](https://vike.dev/llms.txt))
- **robots.txt** — 🧪 Third-party: Bati starter (`npm create vike`) ships no robots.txt; `@qalisa/vike-plugin-sitemap` also writes robots.txt (`robots: false` to disable). ([vike-plugin-sitemap@1.6.1](https://unpkg.com/@qalisa/vike-plugin-sitemap@1.6.1/README.md), [files](https://github.com/vikejs/bati/tree/main/boilerplates/react/files))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: No Vike or community package emits llms.txt/markdown for the app; vike.dev/llms.txt covers the framework's own docs. ([ai](https://vike.dev/ai), [llms.txt](https://vike.dev/llms.txt))
- **No-JS form actions** — 🔧 Manual: No form/action primitive; the docs send mutations to RPC (Telefunc, a JS call) or `+server.js` endpoints and do not cover forms that work without JS. ([data-fetching](https://vike.dev/data-fetching), [api-routes](https://vike.dev/api-routes))
- **Coding-agent support** — ✅ 1st-party: The `vike` package ships `skills/vike/SKILL.md` (`npx skills add vikejs/vike`, auto-linked with skills-npm, `ai.skill` config), and the Bati scaffolder writes `.agents/skills` plus a `.claude/skills` mirror into every app. ([ai](https://vike.dev/ai), [after.ts](https://github.com/vikejs/bati/blob/main/boilerplates/shared-agents/hooks/after.ts))
- **Social images** — 🔧 Manual: No first-party share-image generation documented. The `+image` setting only sets `og:image` and `twitter:card` from a static value or a `pageContext` function; no recipe names a renderer, and we found no Vike OG package on npm. ([image](https://vike.dev/image), [head-tags](https://vike.dev/head-tags))
- **JSON-LD structured data** — 🔧 Manual: No dedicated setting. The Head docs show an app-written `<script type="application/ld+json" dangerouslySetInnerHTML={{ __html: JSON.stringify({...}) }} />` through `vike-react`'s `<Head>` (a `useConfig()` vnode in Vue); the head API takes a component or raw HTML and does not serialize or escape an object. ([Head](https://vike.dev/Head), [head-tags](https://vike.dev/head-tags))

Unscored extras:

- `+precompress` writes `.br` and `.gz` files at build time. ([precompress](https://vike.dev/precompress))
- `+csp` adds a per-request nonce; `csp: { sri: true }` adds Subresource Integrity hashes to injected tags. ([csp](https://vike.dev/csp))

## RedwoodSDK

**Version:** `rwsdk` 1.7.5 (npm `latest` on 2026-11-25). RedwoodSDK runs on Cloudflare Workers only; the Books port runs the same Worker bundle in a Node wrapper on Vercel and Netlify.

- **Production CSS inlining** — 🔧 Manual: No first-party CSS inlining documented; the Document links a stylesheet imported with `?url` (`<link rel="stylesheet" href={styles} />`). Inline by hand. ([tailwind](https://docs.rwsdk.com/guides/frontend/tailwind), [documents](https://docs.rwsdk.com/guides/frontend/documents))
- **Font optimization** — 🧪 Third-party: No first-party font handling documented; the docs show font files in `public/fonts` with a hand-written `@font-face`. The third-party route is [Fontsource](https://fontsource.org). ([public-assets](https://docs.rwsdk.com/guides/frontend/public-assets))
- **Image pipeline** — 🧪 Third-party: No image component or optimizer documented; images are plain `<img>` tags served from `public/`. The third-party route is the host's [Cloudflare Images transformations](https://developers.cloudflare.com/images/transform-images/), wired by hand. ([public-assets](https://docs.rwsdk.com/guides/frontend/public-assets))
- **Data/HTML caching** — 🔧 Manual: No prerender, ISR or cache API documented; set `Cache-Control` by hand on the response headers. The client-navigation guide says RSC payload requests are GETs so browsers and CDNs can cache them. ([routing](https://docs.rwsdk.com/core/routing), [client-side-nav](https://docs.rwsdk.com/guides/frontend/client-side-nav))
- **Route prefetching** — ✅ 1st-party: With client-side navigation on, `<link rel="x-prefetch" href="/about" />` makes RedwoodSDK fetch that route in the background after each navigation and store the response in the browser Cache API. It needs the `onHydrated` callback from `initClientNavigation()`. No hover or viewport trigger documented. ([client-side-nav](https://docs.rwsdk.com/guides/frontend/client-side-nav))
- **Streaming SSR** — ✅ 1st-party: Server components are "rendered on the server as HTML and then streamed to the client". Wrap an async server component in `<Suspense fallback={...}>` to show a loading state while its data is fetched. This needs no configuration. ([react-server-components](https://docs.rwsdk.com/core/react-server-components))
- **Early Hints / preload headers** — 🔧 Manual: No first-party preload `Link` headers or 103 Early Hints documented; the Document example hand-writes `<link rel="modulepreload" href="/src/client.tsx" />`. Set a `Link` header by hand with `requestInfo.response.headers` in middleware. ([documents](https://docs.rwsdk.com/guides/frontend/documents), [routing](https://docs.rwsdk.com/core/routing))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: React Server Components are the default; only components marked `"use client"` ship JavaScript and hydrate. ([react-server-components](https://docs.rwsdk.com/core/react-server-components))
- **Per-route render modes** — ✅ 1st-party: `render(Document, routes, { ssr: false })` renders a group of routes on the client only, and `{ rscPayload: false }` serves a group as static HTML with no hydration. No build-time prerender documented. ([sdk-router](https://docs.rwsdk.com/reference/sdk-router))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: No first-party `<picture>` helper documented; hand-write the markup. ([public-assets](https://docs.rwsdk.com/guides/frontend/public-assets))
- **Fine-grained client reactivity** — ✅ 1st-party: React-based; the RedwoodSDK guide adds the first-party [React Compiler](https://react.dev/learn/react-compiler) as a Babel plugin on `@vitejs/plugin-react`, placed before the Cloudflare and RedwoodSDK plugins. ([react-compiler](https://docs.rwsdk.com/guides/optimize/react-compiler))
- **Built-in bundle analysis** — 🧪 Third-party: No first-party analyzer documented; RedwoodSDK is a Vite plugin, so the third-party route is a community visualizer such as [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer). ([hosting](https://docs.rwsdk.com/core/hosting))
- **Third-party script strategies** — 🔧 Manual: No first-party script-loading strategy documented; scripts go in the Document by hand, and the security page covers only the CSP nonce they need. ([documents](https://docs.rwsdk.com/guides/frontend/documents), [security](https://docs.rwsdk.com/core/security))
- **Portable multi-host deployment** — 🔧 Manual: Cloudflare Workers is the only documented host; no Node, Vercel or Netlify target is documented. ([hosting](https://docs.rwsdk.com/core/hosting))
- **Service worker / offline support** — 🔧 Manual: No service worker support documented; the public assets guide shows only a `<link rel="manifest">` tag. Hand-write the worker in `public/` and register it from a client component. ([public-assets](https://docs.rwsdk.com/guides/frontend/public-assets))
- **CSS code splitting** — 🔧 Manual: No CSS splitting documented; the docs link one stylesheet from the Document with `?url`. In a scratch build, CSS imported from a client component was linked on every page, and a CSS import in a server component was dropped from the output. To split by hand, give each route group its own Document that links its own stylesheet. ([tailwind](https://docs.rwsdk.com/guides/frontend/tailwind), [documents](https://docs.rwsdk.com/guides/frontend/documents))
- **Per-route metadata** — ✅ 1st-party: Metadata guide: render React 19 `<title>`, `<meta>` (OG, Twitter) and `<link rel="canonical">` in the page component from its props/data; React hoists them into the document head. ([metadata](https://docs.rwsdk.com/guides/frontend/metadata))
- **Sitemap** — 🔧 Manual: No sitemap helper in docs or llms.txt index; hand-write a `route('/sitemap.xml', ...)` returning XML. ([llms.txt](https://docs.rwsdk.com/llms.txt))
- **robots.txt** — 🔧 Manual: The default `create-rwsdk` starter (the GitHub release of `starter/`) has only favicon-dark/light.svg in `public/`. There is no robots.txt and no generator. ([public](https://github.com/redwoodjs/sdk/tree/main/starter/public), [create-rwsdk](https://docs.rwsdk.com/reference/create-rwsdk))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: No app-level llms.txt/markdown output; docs' llms.txt covers RedwoodSDK's own docs. ([build-with-ai](https://docs.rwsdk.com/guides/build-with-ai))
- **No-JS form actions** — 🔧 Manual: Docs show `<form action={serverFn}>` only in a `"use client"` component and do not document pre-hydration/no-JS submits. Native form-post handling (`decodeAction`) was fixed on main on 2026-10-29, after 1.7.5. ([react-server-components](https://docs.rwsdk.com/core/react-server-components), [afb41bdc](https://github.com/redwoodjs/sdk/commit/afb41bdc))
- **Coding-agent support** — 🧪 Third-party: Agent rules only: `rwsdk/llms` exports 4 rules that the third-party `vibe-rules` CLI installs; docs publish llms.txt / llms-full.txt. No first-party MCP server or installable skills. ([index.ts](https://github.com/redwoodjs/sdk/blob/main/sdk/src/llms/index.ts), [build-with-ai](https://docs.rwsdk.com/guides/build-with-ai))
- **Social images** — 🧪 Third-party: The Open Graph Images guide installs `workers-og` (kvnang, 0.0.27, last published 2025-06; Satori-based, generic to Workers) and returns its `ImageResponse` from a hand-written `route("/og", ...)` in `worker.tsx`; the page then sets `<meta property="og:image" content="/og">`. `rwsdk` itself has no OG module. ([og-images](https://docs.rwsdk.com/guides/frontend/og-images), [kvnang/workers-og](https://github.com/kvnang/workers-og))
- **JSON-LD structured data** — 🔧 Manual: No structured-data API or recipe in the docs (the metadata and documents guides and `llms-full.txt` do not mention JSON-LD). Metadata is React 19 `<title>` and `<meta>` JSX, and the app writes and escapes the `<script type="application/ld+json">` itself. ([metadata](https://docs.rwsdk.com/guides/frontend/metadata), [documents](https://docs.rwsdk.com/guides/frontend/documents))

Unscored extras:

- Streaming responses from React server functions. ([rsc-streams](https://docs.rwsdk.com/guides/rsc-streams))
- Different Documents per route group, so one app can mix a static document, an SSR document and a client-only document. ([documents](https://docs.rwsdk.com/guides/frontend/documents))
- Security headers and a per-request CSP nonce by default. ([security](https://docs.rwsdk.com/core/security))

## Remix 3

**Version:** `remix` 3.4.0 (npm `latest` on 2026-12-08; 3.3.0 was `latest` on 2026-11-25; docs at docs.remix.run). Remix 3 is a new framework with its own component runtime (`remix/component`); it does not use React and is separate from React Router.

- **Production CSS inlining** — ✅ 1st-party: Styles written with the `css(...)` mixin from `remix/component` are collected during server rendering, deduplicated and emitted as `<style data-rmx-style>` tags in the document head. Global stylesheets added with `<link rel="stylesheet">` and `assets.getHref()` stay linked files. ([rendering-ui](https://docs.remix.run/rendering-ui/#styling-with-css), [component](https://docs.remix.run/api/component/))
- **Font optimization** — 🧪 Third-party: No first-party font module documented. The asset server rewrites `url()` references in CSS, and a font preload is a hand-written `<link rel="preload" as="font">` using `assets.getHref()`; the third-party route is [Fontsource](https://fontsource.org). ([files-and-assets](https://docs.remix.run/files-and-assets/))
- **Image pipeline** — 🧪 Third-party: The asset server has built-in transform hooks: `files.transforms` defined with `defineFileTransform`, requested as `assets.getHref(path, { transform: [["resize", "400"], "webp"] })`, with `createFsFileCache()` for results. The app writes the resize and format code itself with the third-party Sharp library, and there is no image component or `srcset` helper. ([files-and-assets](https://docs.remix.run/files-and-assets/), [assets](https://docs.remix.run/api/assets/))
- **Data/HTML caching** — 🔧 Manual: No prerender, ISR or data cache documented; actions return standard `Response` objects and set `Cache-Control` by hand. Fingerprinted assets are served with `Cache-Control: public, max-age=31536000, immutable`. ([request-handling](https://docs.remix.run/request-handling/), [assets](https://docs.remix.run/api/assets/))
- **Route prefetching** — ✅ 1st-party: `<a href="/products/shirt" data-rmx-prefetch="intent">` or `"viewport"` loads the destination before navigation; `prefetch()` from `remix/component` does it from code. ([component](https://docs.remix.run/api/component/#prefetching), [interactivity](https://docs.remix.run/interactivity/))
- **Streaming SSR** — ✅ 1st-party: Give a `<Frame src="...">` a `fallback`; the fallback is part of the initial HTML, and when the frame's route finishes Remix streams its HTML and replaces the fallback. The `render()` middleware from `remix/middleware/render` streams the component tree. A frame without a fallback blocks the first chunk. ([streaming-ui-with-frames](https://docs.remix.run/streaming-ui-with-frames/))
- **Early Hints / preload headers** — 🔧 Manual: No first-party preload `Link` headers or 103 Early Hints documented; the asset server returns module `preloads` that the document renders as `<link rel="modulepreload">` tags. Set a `Link` header by hand on the returned `Response`. ([assets](https://docs.remix.run/api/assets/), [files-and-assets](https://docs.remix.run/files-and-assets/))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: Pages are server-rendered HTML; only components wrapped in `clientEntry(import.meta.url, Component)` hydrate. `<Frame src="..." fallback={...}>` streams a server-rendered region into the page and can load it lazily. ([interactivity](https://docs.remix.run/interactivity/#cliententry), [streaming-ui-with-frames](https://docs.remix.run/streaming-ui-with-frames/))
- **Per-route render modes** — 🔧 Manual: Routes render on the server per request. `remix/spa` runs a whole app as a client-rendered app; no per-route prerender or SPA switch is documented. ([spa](https://docs.remix.run/api/spa/), [request-handling](https://docs.remix.run/request-handling/))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: No first-party `<picture>` helper documented; hand-write `<picture>` with transform URLs from `assets.getHref()`. ([files-and-assets](https://docs.remix.run/files-and-assets/))
- **Fine-grained client reactivity** — 🔧 Manual: State is a plain variable and the component re-renders only when the app calls `handle.update()`; there are no signals and no dependency tracking. ([interactivity](https://docs.remix.run/interactivity/), [component](https://docs.remix.run/api/component/))
- **Built-in bundle analysis** — 🔧 Manual: The asset server compiles modules on request and the browser loads them one by one, so there are no bundles to analyze. `remix assets` lists every reachable file and `remix assets inspect <url-or-file>` explains one mapping; neither reports sizes. ([files-and-assets](https://docs.remix.run/files-and-assets/), [assets](https://docs.remix.run/api/assets/))
- **Third-party script strategies** — 🔧 Manual: No first-party script-loading strategy documented; add `<script>` tags to the document by hand. ([rendering-ui](https://docs.remix.run/rendering-ui/))
- **Portable multi-host deployment** — 🔧 Manual: The router is a Fetch handler. Node runs it through `remix/node-fetch-server`, and the docs show Bun, Deno and Cloudflare Worker entries; the static-file and compression middleware are Node-only. No Vercel or Netlify setup is documented, and the Production chapter covers the Node server. ([request-handling](https://docs.remix.run/request-handling/#alternate-runtimes-bun-deno-workers), [production](https://docs.remix.run/production/), [node-fetch-server](https://docs.remix.run/api/node-fetch-server/))
- **Service worker / offline support** — 🔧 Manual: No service worker support documented in the Remix 3 guides or API reference. Hand-write the worker, serve it through the asset server or a static route, and register it from a client entry. ([files-and-assets](https://docs.remix.run/files-and-assets/))
- **CSS code splitting** — ✅ 1st-party: Styles written with the `css(...)` mixin are collected for the components a request renders and emitted as `<style data-rmx-style>` tags, so a page carries only the styles it uses. Nothing is bundled, so a global stylesheet added with `<link rel="stylesheet">` is one file on every page that links it. ([rendering-ui](https://docs.remix.run/rendering-ui/#styling-with-css), [component](https://docs.remix.run/api/component/))
- **Per-route metadata** — ✅ 1st-party: Each route renders the full document. The starter's `Document` component (`app/actions/document.tsx`) takes per-route `title` and `head` props rendered into the SSR `<head>`, and the Rendering UI guide says to put title/meta/link in it. ([rendering-ui](https://docs.remix.run/rendering-ui.md), [document.tsx](https://github.com/remix-run/remix/blob/main/template/app/actions/document.tsx))
- **Sitemap** — 🔧 Manual: No sitemap helper in docs or the `remix new` template; hand-write a route. ([template](https://github.com/remix-run/remix/tree/main/template), [docs.remix.run](https://docs.remix.run/))
- **robots.txt** — 🔧 Manual: The `remix new` template's `public/` contains only favicon.svg. ([public](https://github.com/remix-run/remix/tree/main/template/public))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: No app-level llms.txt/markdown; the `.md` page variants are a docs-site feature (docs.remix.run), not a framework API. ([docs.remix.run](https://docs.remix.run/), [template](https://github.com/remix-run/remix/tree/main/template))
- **No-JS form actions** — ✅ 1st-party: Native `<form method="post">` to a route action with `formData()` middleware from `remix/middleware/form-data`; 'With JavaScript disabled, the browser still sends those fields to the action and displays its response.' `run()` upgrades it to frame navigation. ([forms-and-mutations](https://docs.remix.run/forms-and-mutations.md))
- **Coding-agent support** — ✅ 1st-party: The `remix new` template ships `AGENTS.md` pointing to `.agents/skills/remix/SKILL.md`, and the `remix` package ships `INDEX.md` plus guides in node_modules for agents. ([AGENTS](https://github.com/remix-run/remix/blob/main/template/AGENTS.md), [docs.remix.run](https://docs.remix.run/))
- **Social images** — 🔧 Manual: No first-party share-image generation documented; `remix` 3.4.0 has no image-generation export, and no guide gives an OG recipe or names a renderer. ([rendering-ui](https://docs.remix.run/rendering-ui/), [packages](https://github.com/remix-run/remix/tree/main/packages))
- **JSON-LD structured data** — 🔧 Manual: No structured-data API or recipe. The template `Document` renders a `head` node as given, so the app passes a `<script type="application/ld+json">` element and calls `JSON.stringify` itself; in `remix` 3.4.0 the renderer escapes only the `</script` sequence inside the script's content. ([rendering-ui](https://docs.remix.run/rendering-ui/), [document.tsx](https://github.com/remix-run/remix/blob/main/template/app/actions/document.tsx))

Unscored extras:

- There is no application build step. The asset server compiles TypeScript and JSX per module, and an import map keeps fingerprints per module so one changed file does not invalidate the files that import it. ([files-and-assets](https://docs.remix.run/files-and-assets/))
- `<Frame>` regions can be reloaded without a full navigation. ([streaming-ui-with-frames](https://docs.remix.run/streaming-ui-with-frames/))
- The asset server generates module preloads for client entries. ([assets](https://docs.remix.run/api/assets/))

## Void (React)

**Version:** `void` 1.12.2 with `@void/react` 1.12.2 (npm `latest` on 2026-11-28, 1.13.1 on 2026-12-09; the Social images label was checked against 1.13.0), by VoidZero. Void is a Vite 8 framework and deploy CLI that targets Cloudflare Workers by default. These labels are for Pages Routing with the React adapter (`voidReact()` from `@void/react/plugin`); the other adapters have their own pages. Books port: [`void-react-books`](https://github.com/MaxwellCohen/void-react-books), `main` only, deployed to Cloudflare Workers with `void deploy`.

- **Production CSS inlining** — 🔧 Manual: No first-party CSS inlining documented. The render API's `assetTags.css` is "Stylesheet links for `<head>`", and Pages mode inserts the same links. Inline by hand, for example with a Vite `?inline` import. ([ssr](https://void.cloud/guide/ssr), [handlers](https://void.cloud/reference/api/handlers))
- **Font optimization** — 🧪 Third-party: No first-party font handling documented; the docs mention fonts only as CSS variables for the Markdown theme. The third-party route is [Fontsource](https://fontsource.org) packages imported from a stylesheet. ([markdown](https://void.cloud/guide/pages-routing/markdown), [static-assets](https://void.cloud/guide/edge/static-assets))
- **Image pipeline** — 🧪 Third-party: No image component or optimizer documented; the head guide covers only `og:image` URLs, and Markdown images are lazy-loaded. Use a community package such as Unpic or a host image CDN. ([head](https://void.cloud/guide/pages-routing/head), [markdown](https://void.cloud/guide/pages-routing/markdown))
- **Data/HTML caching** — ✅ 1st-party: ISR with `routing.revalidate` (global or per path), a per-page `export const revalidate = 120`, an `x-revalidate` response header, and on-demand purge with `revalidate({ paths })` from `void/isr`. Pages can be prerendered at deploy time (`export const prerender = true`) or at build time (`output: "static"`). ISR and edge prerendering need the Cloudflare target, where Void provisions the cache itself; `routing.revalidate` is ignored on Node, Bun and Deno. The client keeps prefetched page data for `cacheFor` (default `'30s'`). ([revalidation](https://void.cloud/guide/edge/revalidation), [prerendering](https://void.cloud/guide/edge/prerendering), [ssg](https://void.cloud/guide/ssg), [cloudflare](https://void.cloud/integrations/cloudflare), [nodejs-bun-deno](https://void.cloud/integrations/nodejs-bun-deno))
- **Route prefetching** — ✅ 1st-party: `<Link href="/dashboard" prefetch>` from `@void/react`, with strategies `'hover' | 'click' | 'mount' | 'visible'` (or an array), an app-wide `prefetch.defaultStrategy` on `voidReact()` (default `false`), `hoverDelay` (75 ms) and `cacheFor`, plus `router.prefetch()`. Prefetching runs the destination's loader, so page data is prefetched as well as code. Links skip it on data saver or 2G. ([overview](https://void.cloud/guide/pages-routing/overview), [pages adapters](https://void.cloud/reference/api/pages))
- **Streaming SSR** — ✅ 1st-party: Wrap slow loader values in `defer()`: "The page renders immediately and receives the result when it is ready." The page reads the value with `use()` under `<Suspense>`; "React Pages requires React 19 and uses streaming SSR for the initial deferred shell". `defer('group', fn)` resolves several props from one call. ([loaders](https://void.cloud/guide/pages-routing/loaders), [pages adapters](https://void.cloud/reference/api/pages))
- **Early Hints / preload headers** — 🔧 Manual: No preload `Link` response headers or 103 Early Hints documented. `assetTags.preloads` puts `<link rel="modulepreload">` tags in the HTML `<head>`, not in headers. Set a `Link` header by hand with `routing.headers` or `c.header()`. ([handlers](https://void.cloud/reference/api/handlers), [headers](https://void.cloud/guide/edge/headers))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: Name a page `*.island.tsx` and import interactive components with `import Counter from './_Counter' with { island: 'load' }`. The strategies are `load`, `visible`, `idle` and `media:(query)`. Components imported without the attribute ship no JavaScript. Island pages have no client router (full-page navigation), and island pages without a loader are prerendered automatically. ([islands](https://void.cloud/guide/pages-routing/islands))
- **Per-route render modes** — ✅ 1st-party: Per-page `ssr = false` (client-mounted shell, loader still runs), `prerender = true | false`, and `revalidate = <seconds>` exports in the `.server.ts` companion. App-wide `output: "static"` flips the prerender default, and island and Markdown pages are a further static mode. ([overview](https://void.cloud/guide/pages-routing/overview), [ssg](https://void.cloud/guide/ssg), [revalidation](https://void.cloud/guide/edge/revalidation))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: No first-party `<picture>` helper documented; hand-write the markup. ([head](https://void.cloud/guide/pages-routing/head))
- **Fine-grained client reactivity** — ✅ 1st-party: React-based; you add the first-party [React Compiler](https://react.dev/learn/react-compiler) to `@vitejs/plugin-react` through `voidReact({ react: { ... } })`. The Void docs do not mention the compiler. ([pages adapters](https://void.cloud/reference/api/pages), [react-compiler](https://react.dev/learn/react-compiler))
- **Built-in bundle analysis** — 🧪 Third-party: No first-party analyzer documented, and the CLI has no analyze command. Void is a Vite plugin, so the third-party route is a community visualizer such as [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer). ([cli](https://void.cloud/reference/cli))
- **Third-party script strategies** — 🔧 Manual: No first-party script-loading strategy documented. `head()` and middleware `headDefaults` accept `script` entries, which add tags by hand, and Markdown pages take a `<script>` block. ([head](https://void.cloud/guide/pages-routing/head), [markdown](https://void.cloud/guide/pages-routing/markdown))
- **Portable multi-host deployment** — 🔧 Manual: `target` is `"cloudflare"` (default, deployed with `void deploy`), `"node"`, `"bun"` or `"deno"`. Non-Cloudflare targets build a Hono server in `dist/ssr` for you to host, and they drop D1, KV, R2, auth, ISR and edge prerendering. `output: "static"` builds files any static host can serve (the docs name GitHub Pages). No Vercel or Netlify adapter is documented, so this is scored like Remix 3 (Node, Bun, Deno, Cloudflare). ([config](https://void.cloud/reference/config), [nodejs-bun-deno](https://void.cloud/integrations/nodejs-bun-deno), [deployment](https://void.cloud/guide/deployment), [ssg](https://void.cloud/guide/ssg))
- **Service worker / offline support** — 🔧 Manual: No service worker support documented. Hand-write the worker, serve it from `public/`, and register it from client code. ([static-assets](https://void.cloud/guide/edge/static-assets))
- **CSS code splitting** — ✅ 1st-party: There is nothing to enable: CSS imported from a page or layout file is built with that page's chunk, and the server HTML links the stylesheets of the matched page and its layout chain. Pages rendered as islands share one stylesheet. The docs do not describe the split; we saw it in the port's build manifest. ([ssr](https://void.cloud/guide/ssr), [pages adapters](https://void.cloud/reference/api/pages))
- **Per-route metadata** — ✅ 1st-party: Adapter-agnostic `export const head = defineHead((c, props) => ({ title, meta: [...] }))` in the page's .server.ts runs server-side after the loader and receives loader props; `link` entries cover canonical, `meta` covers description/og:*, with config `head.titleTemplate` and middleware `headDefaults` as layered defaults. Markdown frontmatter also sets title/description. ([head](https://void.cloud/guide/pages-routing/head))
- **Sitemap** — 🔧 Manual: We found no sitemap generation, convention or official integration in the Void docs index or the void 1.12.2 package (the string 'sitemap' does not appear in its docs or dist), and the `void init` starter ships no sitemap. Hand-write a routes/ handler or a public/ file. ([llms.txt](https://void.cloud/llms.txt), [quickstart](https://void.cloud/guide/quickstart))
- **robots.txt** — 🔧 Manual: The `void init` starter writes only public/icons.svg, stack.svg and void.svg (per void 1.12.2 dist/init), so there is no robots.txt. The Void docs mention robots.txt only as a path Zero Trust protects. Add public/robots.txt yourself. ([quickstart](https://void.cloud/guide/quickstart), [zero-trust](https://void.cloud/guide/platform/administration/zero-trust))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: Void has no llms.txt or markdown-output feature for your app; void.cloud/llms.txt is Void's own docs. The docs note only that `Accept: text/markdown` requests bypass the ISR cache so middleware you write can answer them; pages/*.md files render to HTML only. ([revalidation](https://void.cloud/guide/edge/revalidation), [markdown](https://void.cloud/guide/pages-routing/markdown), [llms.txt](https://void.cloud/llms.txt))
- **No-JS form actions** — 🔧 Manual: Page actions (`export const action` in .server.ts) with `useForm`/`Form` are documented, but the docs never claim no-JS submission and the adapter source is JS-only: `Form` renders `<form action={form.post}>` with a client function as the action (a React 19 client action, not a server function), so the SSR form has no usable action/method without JS. ([actions-and-forms](https://void.cloud/guide/pages-routing/actions-and-forms), [index.mjs](https://unpkg.com/@void/react@1.12.2/dist/index.mjs))
- **Coding-agent support** — ✅ 1st-party: `void init` writes AGENTS.md (from AGENTS_TEMPLATE.md) pointing at version-pinned docs in node_modules/void/docs, and links two bundled agent skills (`void`, `migrate-vite-cloudflare-to-void`) into .claude/skills or .agents/skills. ([agents](https://void.cloud/integrations/agents), [AGENTS_TEMPLATE](https://unpkg.com/void@1.12.2/AGENTS_TEMPLATE.md))
- **Social images** — ✅ 1st-party: `OgImageResponse` from `void/image` renders an `html` template or Hono JSX to a 1200x630 PNG from a server route such as `routes/og/[slug].ts`, and the page's `defineHead` points `og:image` at it; `renderOgImage()` returns the bytes instead. Both arrived in `void` 1.13.0 (2026-12-03), after the 1.12.2 release the other labels were checked against, and neither is marked experimental. Rendering uses Chromium: a local one in dev and prerender, a Cloudflare Browser Run binding when deployed. Production responses default to `Cache-Control: public, max-age=86400`. A relative `og:image` is made absolute from the request; prerendered pages need a full URL. The route is adapter-independent. ([og-images](https://void.cloud/guide/og-images), [image-generation](https://void.cloud/guide/image-generation), [head](https://void.cloud/guide/pages-routing/head))
- **JSON-LD structured data** — 🔧 Manual: No first-party JSON-LD or structured-data API documented. `defineHead` takes `script` entries of string attributes plus `innerHTML`, so the app sets `type: 'application/ld+json'` and passes `JSON.stringify(...)` itself; the head serializer in `void` 1.13.1 writes `innerHTML` without escaping. `script` entries are SSR-only. This is the same for all four adapters. ([head](https://void.cloud/guide/pages-routing/head))

Unscored extras:

- View transitions: `voidReact({ viewTransitions: true })` cross-fades navigations, with a per-link `viewTransition` prop and CSS customization. ([view-transitions](https://void.cloud/guide/pages-routing/view-transitions))
- Hashed build files get `Cache-Control: public, max-age=31536000, immutable` and ETag/304 handling at the edge, and an open tab whose build was replaced by a deploy recovers with a document load (`deployRecovery`). ([static-assets](https://void.cloud/guide/edge/static-assets), [overview](https://void.cloud/guide/pages-routing/overview))

## Void (Vue)

**Version:** `void` 1.12.2 with `@void/vue` 1.12.2 (npm `latest` on 2026-11-28, 1.13.1 on 2026-12-09; the Social images label was checked against 1.13.0), by VoidZero. Void is a Vite 8 framework and deploy CLI that targets Cloudflare Workers by default. These labels are for Pages Routing with the Vue adapter (`voidVue()` from `@void/vue/plugin`); the other adapters have their own pages. Books port: [`void-vue-books`](https://github.com/MaxwellCohen/void-vue-books), `main` only, deployed to Cloudflare Workers with `void deploy`.

- **Production CSS inlining** — 🔧 Manual: No first-party CSS inlining documented. The render API's `assetTags.css` is "Stylesheet links for `<head>`", and Pages mode inserts the same links. Inline by hand, for example with a Vite `?inline` import. ([ssr](https://void.cloud/guide/ssr), [handlers](https://void.cloud/reference/api/handlers))
- **Font optimization** — 🧪 Third-party: No first-party font handling documented; the docs mention fonts only as CSS variables for the Markdown theme. The third-party route is [Fontsource](https://fontsource.org) packages imported from a stylesheet. ([markdown](https://void.cloud/guide/pages-routing/markdown), [static-assets](https://void.cloud/guide/edge/static-assets))
- **Image pipeline** — 🧪 Third-party: No image component or optimizer documented; the head guide covers only `og:image` URLs, and Markdown images are lazy-loaded. Use a community package such as Unpic or a host image CDN. ([head](https://void.cloud/guide/pages-routing/head), [markdown](https://void.cloud/guide/pages-routing/markdown))
- **Data/HTML caching** — ✅ 1st-party: ISR with `routing.revalidate` (global or per path), a per-page `export const revalidate = 120`, an `x-revalidate` response header, and on-demand purge with `revalidate({ paths })` from `void/isr`. Pages can be prerendered at deploy time (`export const prerender = true`) or at build time (`output: "static"`). ISR and edge prerendering need the Cloudflare target, where Void provisions the cache itself; `routing.revalidate` is ignored on Node, Bun and Deno. The client keeps prefetched page data for `cacheFor` (default `'30s'`). ([revalidation](https://void.cloud/guide/edge/revalidation), [prerendering](https://void.cloud/guide/edge/prerendering), [ssg](https://void.cloud/guide/ssg), [cloudflare](https://void.cloud/integrations/cloudflare), [nodejs-bun-deno](https://void.cloud/integrations/nodejs-bun-deno))
- **Route prefetching** — ✅ 1st-party: `<Link href="/dashboard" prefetch>` from `@void/vue`, with strategies `'hover' | 'click' | 'mount' | 'visible'` (or an array), an app-wide `prefetch.defaultStrategy` on `voidVue()` (default `false`), `hoverDelay` (75 ms) and `cacheFor`, plus `router.prefetch()`. Prefetching runs the destination's loader, so page data is prefetched as well as code. Links skip it on data saver or 2G. ([overview](https://void.cloud/guide/pages-routing/overview), [pages adapters](https://void.cloud/reference/api/pages))
- **Streaming SSR** — ✅ 1st-party: Wrap slow loader values in `defer()`: "The page renders immediately and receives the result when it is ready." The Vue page gets a `{ loading, value, error }` object and renders the loading branch first; the value is streamed into the same response when it resolves. `defer('group', fn)` resolves several props from one call. ([loaders](https://void.cloud/guide/pages-routing/loaders), [pages adapters](https://void.cloud/reference/api/pages))
- **Early Hints / preload headers** — 🔧 Manual: No preload `Link` response headers or 103 Early Hints documented. `assetTags.preloads` puts `<link rel="modulepreload">` tags in the HTML `<head>`, not in headers. Set a `Link` header by hand with `routing.headers` or `c.header()`. ([handlers](https://void.cloud/reference/api/handlers), [headers](https://void.cloud/guide/edge/headers))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: Name a page `*.island.vue` and import interactive components with `import Counter from './_Counter' with { island: 'load' }`. The strategies are `load`, `visible`, `idle` and `media:(query)`. Components imported without the attribute ship no JavaScript. Island pages have no client router (full-page navigation), and island pages without a loader are prerendered automatically. ([islands](https://void.cloud/guide/pages-routing/islands))
- **Per-route render modes** — ✅ 1st-party: Per-page `ssr = false` (client-mounted shell, loader still runs), `prerender = true | false`, and `revalidate = <seconds>` exports in the `.server.ts` companion. App-wide `output: "static"` flips the prerender default, and island and Markdown pages are a further static mode. ([overview](https://void.cloud/guide/pages-routing/overview), [ssg](https://void.cloud/guide/ssg), [revalidation](https://void.cloud/guide/edge/revalidation))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: No first-party `<picture>` helper documented; hand-write the markup. ([head](https://void.cloud/guide/pages-routing/head))
- **Fine-grained client reactivity** — ✅ 1st-party: Vue refs and `computed` track dependencies; a change re-renders only the components that read it. ([pages adapters](https://void.cloud/reference/api/pages), [vue reactivity](https://vuejs.org/guide/essentials/reactivity-fundamentals.html))
- **Built-in bundle analysis** — 🧪 Third-party: No first-party analyzer documented, and the CLI has no analyze command. Void is a Vite plugin, so the third-party route is a community visualizer such as [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer). ([cli](https://void.cloud/reference/cli))
- **Third-party script strategies** — 🔧 Manual: No first-party script-loading strategy documented. `head()` and middleware `headDefaults` accept `script` entries, which add tags by hand, and Markdown pages take a `<script>` block. ([head](https://void.cloud/guide/pages-routing/head), [markdown](https://void.cloud/guide/pages-routing/markdown))
- **Portable multi-host deployment** — 🔧 Manual: `target` is `"cloudflare"` (default, deployed with `void deploy`), `"node"`, `"bun"` or `"deno"`. Non-Cloudflare targets build a Hono server in `dist/ssr` for you to host, and they drop D1, KV, R2, auth, ISR and edge prerendering. `output: "static"` builds files any static host can serve (the docs name GitHub Pages). No Vercel or Netlify adapter is documented, so this is scored like Remix 3 (Node, Bun, Deno, Cloudflare). ([config](https://void.cloud/reference/config), [nodejs-bun-deno](https://void.cloud/integrations/nodejs-bun-deno), [deployment](https://void.cloud/guide/deployment), [ssg](https://void.cloud/guide/ssg))
- **Service worker / offline support** — 🔧 Manual: No service worker support documented. Hand-write the worker, serve it from `public/`, and register it from client code. ([static-assets](https://void.cloud/guide/edge/static-assets))
- **CSS code splitting** — ✅ 1st-party: There is nothing to enable: CSS imported from a page or layout file is built with that page's chunk, and the server HTML links the stylesheets of the matched page and its layout chain. Pages rendered as islands share one stylesheet. The docs do not describe the split; we saw it in the port's build manifest. ([ssr](https://void.cloud/guide/ssr), [pages adapters](https://void.cloud/reference/api/pages))
- **Per-route metadata** — ✅ 1st-party: Adapter-agnostic `export const head = defineHead((c, props) => ({ title, meta: [...] }))` in the page's .server.ts runs server-side after the loader and receives loader props; `link` entries cover canonical, `meta` covers description/og:*, with config `head.titleTemplate` and middleware `headDefaults` as layered defaults. Markdown frontmatter also sets title/description. ([head](https://void.cloud/guide/pages-routing/head))
- **Sitemap** — 🔧 Manual: We found no sitemap generation, convention or official integration in the Void docs index or the void 1.12.2 package (the string 'sitemap' does not appear in its docs or dist), and the `void init` starter ships no sitemap. Hand-write a routes/ handler or a public/ file. ([llms.txt](https://void.cloud/llms.txt), [quickstart](https://void.cloud/guide/quickstart))
- **robots.txt** — 🔧 Manual: The `void init` starter writes only public/icons.svg, stack.svg and void.svg (per void 1.12.2 dist/init), so there is no robots.txt. The Void docs mention robots.txt only as a path Zero Trust protects. Add public/robots.txt yourself. ([quickstart](https://void.cloud/guide/quickstart), [zero-trust](https://void.cloud/guide/platform/administration/zero-trust))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: Void has no llms.txt or markdown-output feature for your app; void.cloud/llms.txt is Void's own docs. The docs note only that `Accept: text/markdown` requests bypass the ISR cache so middleware you write can answer them; pages/*.md files render to HTML only. ([revalidation](https://void.cloud/guide/edge/revalidation), [markdown](https://void.cloud/guide/pages-routing/markdown), [llms.txt](https://void.cloud/llms.txt))
- **No-JS form actions** — 🔧 Manual: Page actions (`export const action` in .server.ts) with `useForm`/`Form` are documented, but the docs never claim no-JS submission and the adapter source is JS-only: `Form` renders `h('form')` with an async submit handler that calls `form[method]()` (fetch); no action/method attributes are rendered. ([actions-and-forms](https://void.cloud/guide/pages-routing/actions-and-forms), [index.mjs](https://unpkg.com/@void/vue@1.12.2/dist/index.mjs))
- **Coding-agent support** — ✅ 1st-party: `void init` writes AGENTS.md (from AGENTS_TEMPLATE.md) pointing at version-pinned docs in node_modules/void/docs, and links two bundled agent skills (`void`, `migrate-vite-cloudflare-to-void`) into .claude/skills or .agents/skills. ([agents](https://void.cloud/integrations/agents), [AGENTS_TEMPLATE](https://unpkg.com/void@1.12.2/AGENTS_TEMPLATE.md))
- **Social images** — ✅ 1st-party: `OgImageResponse` from `void/image` renders an `html` template or Hono JSX to a 1200x630 PNG from a server route such as `routes/og/[slug].ts`, and the page's `defineHead` points `og:image` at it; `renderOgImage()` returns the bytes instead. Both arrived in `void` 1.13.0 (2026-12-03), after the 1.12.2 release the other labels were checked against, and neither is marked experimental. Rendering uses Chromium: a local one in dev and prerender, a Cloudflare Browser Run binding when deployed. Production responses default to `Cache-Control: public, max-age=86400`. A relative `og:image` is made absolute from the request; prerendered pages need a full URL. The route is adapter-independent. ([og-images](https://void.cloud/guide/og-images), [image-generation](https://void.cloud/guide/image-generation), [head](https://void.cloud/guide/pages-routing/head))
- **JSON-LD structured data** — 🔧 Manual: No first-party JSON-LD or structured-data API documented. `defineHead` takes `script` entries of string attributes plus `innerHTML`, so the app sets `type: 'application/ld+json'` and passes `JSON.stringify(...)` itself; the head serializer in `void` 1.13.1 writes `innerHTML` without escaping. `script` entries are SSR-only. This is the same for all four adapters. ([head](https://void.cloud/guide/pages-routing/head))

Unscored extras:

- View transitions: `voidVue({ viewTransitions: true })` cross-fades navigations, with a per-link `viewTransition` prop and CSS customization. ([view-transitions](https://void.cloud/guide/pages-routing/view-transitions))
- Hashed build files get `Cache-Control: public, max-age=31536000, immutable` and ETag/304 handling at the edge, and an open tab whose build was replaced by a deploy recovers with a document load (`deployRecovery`). ([static-assets](https://void.cloud/guide/edge/static-assets), [overview](https://void.cloud/guide/pages-routing/overview))

## Void (Svelte)

**Version:** `void` 1.12.2 with `@void/svelte` 1.12.2 (npm `latest` on 2026-11-28, 1.13.1 on 2026-12-09; the Social images label was checked against 1.13.0), by VoidZero. Void is a Vite 8 framework and deploy CLI that targets Cloudflare Workers by default. These labels are for Pages Routing with the Svelte adapter (`voidSvelte()` from `@void/svelte/plugin`); the other adapters have their own pages. Books port: [`void-svelte-books`](https://github.com/MaxwellCohen/void-svelte-books), `main` only, deployed to Cloudflare Workers with `void deploy`.

- **Production CSS inlining** — ✅ 1st-party: Void itself has no CSS inlining (`assetTags.css` is "Stylesheet links for `<head>`"), but the Svelte compiler's `<svelte:options css="injected" />` (or `compilerOptions.css: 'injected'` through `voidSvelte({ svelte: { ... } })`) puts each component's styles in an inline `<style>` in the server-rendered HTML. Global stylesheets imported from a layout stay linked files. Scored like Remix 3's `css()` mixin. ([svelte-options](https://svelte.dev/docs/svelte/svelte-options), [ssr](https://void.cloud/guide/ssr), [pages adapters](https://void.cloud/reference/api/pages))
- **Font optimization** — 🧪 Third-party: No first-party font handling documented; the docs mention fonts only as CSS variables for the Markdown theme. The third-party route is [Fontsource](https://fontsource.org) packages imported from a stylesheet. ([markdown](https://void.cloud/guide/pages-routing/markdown), [static-assets](https://void.cloud/guide/edge/static-assets))
- **Image pipeline** — 🧪 Third-party: No image component or optimizer documented; the head guide covers only `og:image` URLs, and Markdown images are lazy-loaded. Use a community package such as Unpic or a host image CDN. ([head](https://void.cloud/guide/pages-routing/head), [markdown](https://void.cloud/guide/pages-routing/markdown))
- **Data/HTML caching** — ✅ 1st-party: ISR with `routing.revalidate` (global or per path), a per-page `export const revalidate = 120`, an `x-revalidate` response header, and on-demand purge with `revalidate({ paths })` from `void/isr`. Pages can be prerendered at deploy time (`export const prerender = true`) or at build time (`output: "static"`). ISR and edge prerendering need the Cloudflare target, where Void provisions the cache itself; `routing.revalidate` is ignored on Node, Bun and Deno. The client keeps prefetched page data for `cacheFor` (default `'30s'`). ([revalidation](https://void.cloud/guide/edge/revalidation), [prerendering](https://void.cloud/guide/edge/prerendering), [ssg](https://void.cloud/guide/ssg), [cloudflare](https://void.cloud/integrations/cloudflare), [nodejs-bun-deno](https://void.cloud/integrations/nodejs-bun-deno))
- **Route prefetching** — ✅ 1st-party: `<Link href="/dashboard" prefetch>` from `@void/svelte`, with strategies `'hover' | 'click' | 'mount' | 'visible'` (or an array), an app-wide `prefetch.defaultStrategy` on `voidSvelte()` (default `false`), `hoverDelay` (75 ms) and `cacheFor`, plus `router.prefetch()`. Prefetching runs the destination's loader, so page data is prefetched as well as code. Links skip it on data saver or 2G. ([overview](https://void.cloud/guide/pages-routing/overview), [pages adapters](https://void.cloud/reference/api/pages))
- **Streaming SSR** — ✅ 1st-party: Wrap slow loader values in `defer()`: "The page renders immediately and receives the result when it is ready." The Svelte page gets a `{ loading, value, error }` object and renders the loading branch first; the value is streamed into the same response when it resolves. `defer('group', fn)` resolves several props from one call. ([loaders](https://void.cloud/guide/pages-routing/loaders), [pages adapters](https://void.cloud/reference/api/pages))
- **Early Hints / preload headers** — 🔧 Manual: No preload `Link` response headers or 103 Early Hints documented. `assetTags.preloads` puts `<link rel="modulepreload">` tags in the HTML `<head>`, not in headers. Set a `Link` header by hand with `routing.headers` or `c.header()`. ([handlers](https://void.cloud/reference/api/handlers), [headers](https://void.cloud/guide/edge/headers))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: Name a page `*.island.svelte` and import interactive components with `import Counter from './_Counter' with { island: 'load' }`. The strategies are `load`, `visible`, `idle` and `media:(query)`. Components imported without the attribute ship no JavaScript. Island pages have no client router (full-page navigation), and island pages without a loader are prerendered automatically. ([islands](https://void.cloud/guide/pages-routing/islands))
- **Per-route render modes** — ✅ 1st-party: Per-page `ssr = false` (client-mounted shell, loader still runs), `prerender = true | false`, and `revalidate = <seconds>` exports in the `.server.ts` companion. App-wide `output: "static"` flips the prerender default, and island and Markdown pages are a further static mode. ([overview](https://void.cloud/guide/pages-routing/overview), [ssg](https://void.cloud/guide/ssg), [revalidation](https://void.cloud/guide/edge/revalidation))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: No first-party `<picture>` helper documented; hand-write the markup. ([head](https://void.cloud/guide/pages-routing/head))
- **Fine-grained client reactivity** — ✅ 1st-party: Svelte 5 runes (`$state`, `$derived`) update the bound DOM nodes; the component script runs once. ([pages adapters](https://void.cloud/reference/api/pages), [$state](https://svelte.dev/docs/svelte/$state))
- **Built-in bundle analysis** — 🧪 Third-party: No first-party analyzer documented, and the CLI has no analyze command. Void is a Vite plugin, so the third-party route is a community visualizer such as [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer). ([cli](https://void.cloud/reference/cli))
- **Third-party script strategies** — 🔧 Manual: No first-party script-loading strategy documented. `head()` and middleware `headDefaults` accept `script` entries, which add tags by hand, and Markdown pages take a `<script>` block. ([head](https://void.cloud/guide/pages-routing/head), [markdown](https://void.cloud/guide/pages-routing/markdown))
- **Portable multi-host deployment** — 🔧 Manual: `target` is `"cloudflare"` (default, deployed with `void deploy`), `"node"`, `"bun"` or `"deno"`. Non-Cloudflare targets build a Hono server in `dist/ssr` for you to host, and they drop D1, KV, R2, auth, ISR and edge prerendering. `output: "static"` builds files any static host can serve (the docs name GitHub Pages). No Vercel or Netlify adapter is documented, so this is scored like Remix 3 (Node, Bun, Deno, Cloudflare). ([config](https://void.cloud/reference/config), [nodejs-bun-deno](https://void.cloud/integrations/nodejs-bun-deno), [deployment](https://void.cloud/guide/deployment), [ssg](https://void.cloud/guide/ssg))
- **Service worker / offline support** — 🔧 Manual: No service worker support documented. Hand-write the worker, serve it from `public/`, and register it from client code. ([static-assets](https://void.cloud/guide/edge/static-assets))
- **CSS code splitting** — ✅ 1st-party: There is nothing to enable: CSS imported from a page or layout file is built with that page's chunk, and the server HTML links the stylesheets of the matched page and its layout chain. Pages rendered as islands share one stylesheet. The docs do not describe the split; we saw it in the port's build manifest. ([ssr](https://void.cloud/guide/ssr), [pages adapters](https://void.cloud/reference/api/pages))
- **Per-route metadata** — ✅ 1st-party: Adapter-agnostic `export const head = defineHead((c, props) => ({ title, meta: [...] }))` in the page's .server.ts runs server-side after the loader and receives loader props; `link` entries cover canonical, `meta` covers description/og:*, with config `head.titleTemplate` and middleware `headDefaults` as layered defaults. Markdown frontmatter also sets title/description. ([head](https://void.cloud/guide/pages-routing/head))
- **Sitemap** — 🔧 Manual: We found no sitemap generation, convention or official integration in the Void docs index or the void 1.12.2 package (the string 'sitemap' does not appear in its docs or dist), and the `void init` starter ships no sitemap. Hand-write a routes/ handler or a public/ file. ([llms.txt](https://void.cloud/llms.txt), [quickstart](https://void.cloud/guide/quickstart))
- **robots.txt** — 🔧 Manual: The `void init` starter writes only public/icons.svg, stack.svg and void.svg (per void 1.12.2 dist/init), so there is no robots.txt. The Void docs mention robots.txt only as a path Zero Trust protects. Add public/robots.txt yourself. ([quickstart](https://void.cloud/guide/quickstart), [zero-trust](https://void.cloud/guide/platform/administration/zero-trust))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: Void has no llms.txt or markdown-output feature for your app; void.cloud/llms.txt is Void's own docs. The docs note only that `Accept: text/markdown` requests bypass the ISR cache so middleware you write can answer them; pages/*.md files render to HTML only. ([revalidation](https://void.cloud/guide/edge/revalidation), [markdown](https://void.cloud/guide/pages-routing/markdown), [llms.txt](https://void.cloud/llms.txt))
- **No-JS form actions** — 🔧 Manual: Page actions (`export const action` in .server.ts) with `useForm`/`Form` are documented, but the docs never claim no-JS submission and the adapter source is JS-only: `Form.svelte` renders `<form onsubmit={...}>` that calls `form[method]()` (fetch); no action/method attributes are rendered. ([actions-and-forms](https://void.cloud/guide/pages-routing/actions-and-forms), [Form.svelte](https://unpkg.com/@void/svelte@1.12.2/src/runtime/Form.svelte))
- **Coding-agent support** — ✅ 1st-party: `void init` writes AGENTS.md (from AGENTS_TEMPLATE.md) pointing at version-pinned docs in node_modules/void/docs, and links two bundled agent skills (`void`, `migrate-vite-cloudflare-to-void`) into .claude/skills or .agents/skills. ([agents](https://void.cloud/integrations/agents), [AGENTS_TEMPLATE](https://unpkg.com/void@1.12.2/AGENTS_TEMPLATE.md))
- **Social images** — ✅ 1st-party: `OgImageResponse` from `void/image` renders an `html` template or Hono JSX to a 1200x630 PNG from a server route such as `routes/og/[slug].ts`, and the page's `defineHead` points `og:image` at it; `renderOgImage()` returns the bytes instead. Both arrived in `void` 1.13.0 (2026-12-03), after the 1.12.2 release the other labels were checked against, and neither is marked experimental. Rendering uses Chromium: a local one in dev and prerender, a Cloudflare Browser Run binding when deployed. Production responses default to `Cache-Control: public, max-age=86400`. A relative `og:image` is made absolute from the request; prerendered pages need a full URL. The route is adapter-independent. ([og-images](https://void.cloud/guide/og-images), [image-generation](https://void.cloud/guide/image-generation), [head](https://void.cloud/guide/pages-routing/head))
- **JSON-LD structured data** — 🔧 Manual: No first-party JSON-LD or structured-data API documented. `defineHead` takes `script` entries of string attributes plus `innerHTML`, so the app sets `type: 'application/ld+json'` and passes `JSON.stringify(...)` itself; the head serializer in `void` 1.13.1 writes `innerHTML` without escaping. `script` entries are SSR-only. This is the same for all four adapters. ([head](https://void.cloud/guide/pages-routing/head))

Unscored extras:

- View transitions: `voidSvelte({ viewTransitions: true })` cross-fades navigations, with a per-link `viewTransition` prop and CSS customization. ([view-transitions](https://void.cloud/guide/pages-routing/view-transitions))
- Hashed build files get `Cache-Control: public, max-age=31536000, immutable` and ETag/304 handling at the edge, and an open tab whose build was replaced by a deploy recovers with a document load (`deployRecovery`). ([static-assets](https://void.cloud/guide/edge/static-assets), [overview](https://void.cloud/guide/pages-routing/overview))

## Void (Solid)

**Version:** `void` 1.12.2 with `@void/solid` 1.12.2 (npm `latest` on 2026-11-28, 1.13.1 on 2026-12-09; the Social images label was checked against 1.13.0), by VoidZero. Void is a Vite 8 framework and deploy CLI that targets Cloudflare Workers by default. These labels are for Pages Routing with the Solid adapter (`voidSolid()` from `@void/solid/plugin`); the other adapters have their own pages. Books port: [`void-solid-books`](https://github.com/MaxwellCohen/void-solid-books), `main` only, deployed to Cloudflare Workers with `void deploy`.

- **Production CSS inlining** — 🔧 Manual: No first-party CSS inlining documented. The render API's `assetTags.css` is "Stylesheet links for `<head>`", and Pages mode inserts the same links. Inline by hand, for example with a Vite `?inline` import. ([ssr](https://void.cloud/guide/ssr), [handlers](https://void.cloud/reference/api/handlers))
- **Font optimization** — 🧪 Third-party: No first-party font handling documented; the docs mention fonts only as CSS variables for the Markdown theme. The third-party route is [Fontsource](https://fontsource.org) packages imported from a stylesheet. ([markdown](https://void.cloud/guide/pages-routing/markdown), [static-assets](https://void.cloud/guide/edge/static-assets))
- **Image pipeline** — 🧪 Third-party: No image component or optimizer documented; the head guide covers only `og:image` URLs, and Markdown images are lazy-loaded. Use a community package such as Unpic or a host image CDN. ([head](https://void.cloud/guide/pages-routing/head), [markdown](https://void.cloud/guide/pages-routing/markdown))
- **Data/HTML caching** — ✅ 1st-party: ISR with `routing.revalidate` (global or per path), a per-page `export const revalidate = 120`, an `x-revalidate` response header, and on-demand purge with `revalidate({ paths })` from `void/isr`. Pages can be prerendered at deploy time (`export const prerender = true`) or at build time (`output: "static"`). ISR and edge prerendering need the Cloudflare target, where Void provisions the cache itself; `routing.revalidate` is ignored on Node, Bun and Deno. The client keeps prefetched page data for `cacheFor` (default `'30s'`). ([revalidation](https://void.cloud/guide/edge/revalidation), [prerendering](https://void.cloud/guide/edge/prerendering), [ssg](https://void.cloud/guide/ssg), [cloudflare](https://void.cloud/integrations/cloudflare), [nodejs-bun-deno](https://void.cloud/integrations/nodejs-bun-deno))
- **Route prefetching** — ✅ 1st-party: `<Link href="/dashboard" prefetch>` from `@void/solid`, with strategies `'hover' | 'click' | 'mount' | 'visible'` (or an array), an app-wide `prefetch.defaultStrategy` on `voidSolid()` (default `false`), `hoverDelay` (75 ms) and `cacheFor`, plus `router.prefetch()`. Prefetching runs the destination's loader, so page data is prefetched as well as code. Links skip it on data saver or 2G. ([overview](https://void.cloud/guide/pages-routing/overview), [pages adapters](https://void.cloud/reference/api/pages))
- **Streaming SSR** — ✅ 1st-party: Wrap slow loader values in `defer()`: "The page renders immediately and receives the result when it is ready." The Solid page gets a `{ loading, value, error }` object and renders the loading branch first; the value is streamed into the same response when it resolves. `defer('group', fn)` resolves several props from one call. ([loaders](https://void.cloud/guide/pages-routing/loaders), [pages adapters](https://void.cloud/reference/api/pages))
- **Early Hints / preload headers** — 🔧 Manual: No preload `Link` response headers or 103 Early Hints documented. `assetTags.preloads` puts `<link rel="modulepreload">` tags in the HTML `<head>`, not in headers. Set a `Link` header by hand with `routing.headers` or `c.header()`. ([handlers](https://void.cloud/reference/api/handlers), [headers](https://void.cloud/guide/edge/headers))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: Name a page `*.island.tsx` and import interactive components with `import Counter from './_Counter' with { island: 'load' }`. The strategies are `load`, `visible`, `idle` and `media:(query)`. Components imported without the attribute ship no JavaScript. Island pages have no client router (full-page navigation), and island pages without a loader are prerendered automatically. ([islands](https://void.cloud/guide/pages-routing/islands))
- **Per-route render modes** — ✅ 1st-party: Per-page `ssr = false` (client-mounted shell, loader still runs), `prerender = true | false`, and `revalidate = <seconds>` exports in the `.server.ts` companion. App-wide `output: "static"` flips the prerender default, and island and Markdown pages are a further static mode. ([overview](https://void.cloud/guide/pages-routing/overview), [ssg](https://void.cloud/guide/ssg), [revalidation](https://void.cloud/guide/edge/revalidation))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: No first-party `<picture>` helper documented; hand-write the markup. ([head](https://void.cloud/guide/pages-routing/head))
- **Fine-grained client reactivity** — ✅ 1st-party: Solid signals (`createSignal`) update the bound DOM nodes; the component function runs once. `@void/solid` requires `solid-js` ^1.9 (Solid 1, not Solid 2). ([pages adapters](https://void.cloud/reference/api/pages), [signals](https://docs.solidjs.com/concepts/signals))
- **Built-in bundle analysis** — 🧪 Third-party: No first-party analyzer documented, and the CLI has no analyze command. Void is a Vite plugin, so the third-party route is a community visualizer such as [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer). ([cli](https://void.cloud/reference/cli))
- **Third-party script strategies** — 🔧 Manual: No first-party script-loading strategy documented. `head()` and middleware `headDefaults` accept `script` entries, which add tags by hand, and Markdown pages take a `<script>` block. ([head](https://void.cloud/guide/pages-routing/head), [markdown](https://void.cloud/guide/pages-routing/markdown))
- **Portable multi-host deployment** — 🔧 Manual: `target` is `"cloudflare"` (default, deployed with `void deploy`), `"node"`, `"bun"` or `"deno"`. Non-Cloudflare targets build a Hono server in `dist/ssr` for you to host, and they drop D1, KV, R2, auth, ISR and edge prerendering. `output: "static"` builds files any static host can serve (the docs name GitHub Pages). No Vercel or Netlify adapter is documented, so this is scored like Remix 3 (Node, Bun, Deno, Cloudflare). ([config](https://void.cloud/reference/config), [nodejs-bun-deno](https://void.cloud/integrations/nodejs-bun-deno), [deployment](https://void.cloud/guide/deployment), [ssg](https://void.cloud/guide/ssg))
- **Service worker / offline support** — 🔧 Manual: No service worker support documented. Hand-write the worker, serve it from `public/`, and register it from client code. ([static-assets](https://void.cloud/guide/edge/static-assets))
- **CSS code splitting** — ✅ 1st-party: There is nothing to enable: CSS imported from a page or layout file is built with that page's chunk, and the server HTML links the stylesheets of the matched page and its layout chain. Pages rendered as islands share one stylesheet. The docs do not describe the split; we saw it in the port's build manifest. ([ssr](https://void.cloud/guide/ssr), [pages adapters](https://void.cloud/reference/api/pages))
- **Per-route metadata** — ✅ 1st-party: Adapter-agnostic `export const head = defineHead((c, props) => ({ title, meta: [...] }))` in the page's .server.ts runs server-side after the loader and receives loader props; `link` entries cover canonical, `meta` covers description/og:*, with config `head.titleTemplate` and middleware `headDefaults` as layered defaults. Markdown frontmatter also sets title/description. ([head](https://void.cloud/guide/pages-routing/head))
- **Sitemap** — 🔧 Manual: We found no sitemap generation, convention or official integration in the Void docs index or the void 1.12.2 package (the string 'sitemap' does not appear in its docs or dist), and the `void init` starter ships no sitemap. Hand-write a routes/ handler or a public/ file. ([llms.txt](https://void.cloud/llms.txt), [quickstart](https://void.cloud/guide/quickstart))
- **robots.txt** — 🔧 Manual: The `void init` starter writes only public/icons.svg, stack.svg and void.svg (per void 1.12.2 dist/init), so there is no robots.txt. The Void docs mention robots.txt only as a path Zero Trust protects. Add public/robots.txt yourself. ([quickstart](https://void.cloud/guide/quickstart), [zero-trust](https://void.cloud/guide/platform/administration/zero-trust))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: Void has no llms.txt or markdown-output feature for your app; void.cloud/llms.txt is Void's own docs. The docs note only that `Accept: text/markdown` requests bypass the ISR cache so middleware you write can answer them; pages/*.md files render to HTML only. ([revalidation](https://void.cloud/guide/edge/revalidation), [markdown](https://void.cloud/guide/pages-routing/markdown), [llms.txt](https://void.cloud/llms.txt))
- **No-JS form actions** — 🔧 Manual: Page actions (`export const action` in .server.ts) with `useForm`/`Form` are documented, but the docs never claim no-JS submission and the adapter source is JS-only: `Form` renders `<form onSubmit={...}>` that awaits `form[method]()` (fetch); no action/method attributes are rendered. ([actions-and-forms](https://void.cloud/guide/pages-routing/actions-and-forms), [index.mjs](https://unpkg.com/@void/solid@1.12.2/dist/runtime/index.mjs))
- **Coding-agent support** — ✅ 1st-party: `void init` writes AGENTS.md (from AGENTS_TEMPLATE.md) pointing at version-pinned docs in node_modules/void/docs, and links two bundled agent skills (`void`, `migrate-vite-cloudflare-to-void`) into .claude/skills or .agents/skills. ([agents](https://void.cloud/integrations/agents), [AGENTS_TEMPLATE](https://unpkg.com/void@1.12.2/AGENTS_TEMPLATE.md))
- **Social images** — ✅ 1st-party: `OgImageResponse` from `void/image` renders an `html` template or Hono JSX to a 1200x630 PNG from a server route such as `routes/og/[slug].ts`, and the page's `defineHead` points `og:image` at it; `renderOgImage()` returns the bytes instead. Both arrived in `void` 1.13.0 (2026-12-03), after the 1.12.2 release the other labels were checked against, and neither is marked experimental. Rendering uses Chromium: a local one in dev and prerender, a Cloudflare Browser Run binding when deployed. Production responses default to `Cache-Control: public, max-age=86400`. A relative `og:image` is made absolute from the request; prerendered pages need a full URL. The route is adapter-independent. ([og-images](https://void.cloud/guide/og-images), [image-generation](https://void.cloud/guide/image-generation), [head](https://void.cloud/guide/pages-routing/head))
- **JSON-LD structured data** — 🔧 Manual: No first-party JSON-LD or structured-data API documented. `defineHead` takes `script` entries of string attributes plus `innerHTML`, so the app sets `type: 'application/ld+json'` and passes `JSON.stringify(...)` itself; the head serializer in `void` 1.13.1 writes `innerHTML` without escaping. `script` entries are SSR-only. This is the same for all four adapters. ([head](https://void.cloud/guide/pages-routing/head))

Unscored extras:

- View transitions: `voidSolid({ viewTransitions: true })` cross-fades navigations, with a per-link `viewTransition` prop and CSS customization. ([view-transitions](https://void.cloud/guide/pages-routing/view-transitions))
- Hashed build files get `Cache-Control: public, max-age=31536000, immutable` and ETag/304 handling at the edge, and an open tab whose build was replaced by a deploy recovers with a document load (`deployRecovery`). ([static-assets](https://void.cloud/guide/edge/static-assets), [overview](https://void.cloud/guide/pages-routing/overview))

## Vinext

**Version:** `vinext` 1.4.7 with `@vinext/cloudflare` 1.5.0 (npm `latest` on 2026-11-30), by Cloudflare. vinext is a Vite plugin that reimplements the public Next.js 16 API (App and Pages Router, `next/*` imports, `next.config`), so a Next.js app runs on Vite without the Next.js compiler. Cloudflare Workers is the native target; Vercel, Netlify and other hosts build through the [Nitro](https://v3.nitro.build/) Vite plugin. Books port: [`vinext-books`](https://github.com/MaxwellCohen/vinext-books), made from `next-books`.

- **Production CSS inlining** — 🧪 Experimental: Next's `experimental.inlineCss` flag is recognized and listed as supported: "App Router production HTML inlines stylesheet links as `<style>` in `<head>`". In 1.4.7 only the Node production server (`vinext start`) loads the inline-CSS manifest; Workers and Nitro builds still link the stylesheet. ([compatibility](https://vinext.dev/compatibility), [differences](https://vinext.dev/docs/reference/differences))
- **Font optimization** — ✅ 1st-party: `next/font/google` and `next/font/local` are shimmed. Google fonts are downloaded at build time, self-hosted under `/_next/static/_vinext_fonts/` with fallback metrics and preload links, and fall back to the Google Fonts CDN only when the options are not statically analyzable. ([compatibility](https://vinext.dev/compatibility), [module shims](https://github.com/cloudflare/vinext#module-shims))
- **Image pipeline** — ✅ 1st-party: `next/image` is shimmed. Local images are served through `/_next/image` and resized when an image optimizer is configured; on Workers that is `imagesOptimizer()` from `@vinext/cloudflare` with the Cloudflare Images binding (`vinext init --image-optimization=cloudflare-images`). Remote images with width and height go through `@unpic/react`, which writes a `srcset` for the 28 image CDNs it knows. ([compatibility](https://vinext.dev/compatibility), [cloudflare](https://vinext.dev/docs/deploying/cloudflare))
- **Data/HTML caching** — ✅ 1st-party: `"use cache"` (file and function level) with `cacheLife()` and `cacheTag()`, `revalidateTag` / `revalidatePath`, `unstable_cache`, ISR with stale-while-revalidate, and route segment `revalidate`. Cache storage is pluggable: in-memory by default, a Workers KV data adapter and CDN adapters (Workers Cache, static assets, response store) from `@vinext/cloudflare`. Full `cacheComponents` / Partial Prerendering is still incomplete. ([caching](https://vinext.dev/docs/guides/caching), [server features](https://github.com/cloudflare/vinext#server-features))
- **Route prefetching** — ✅ 1st-party: `next/link` with "all props including `prefetch` (IntersectionObserver)", plus `router.prefetch()`. ([module shims](https://github.com/cloudflare/vinext#module-shims))
- **Streaming SSR** — ✅ 1st-party: Streaming SSR in both routers; React Server Components stream through `@vitejs/plugin-rsc`, and `loading.tsx` / `<Suspense>` boundaries flush a shell first. Nothing to enable. ([server features](https://github.com/cloudflare/vinext#server-features))
- **Early Hints / preload headers** — ✅ 1st-party: App Router responses carry a `Link` header built from React's preload hints and the `next/font` preloads (`reactMaxHeadersLength` applies). On the deployed port, `/` sends `rel=preload` for the above-the-fold covers and the two Geist fonts. vinext sends no 103 of its own, but Cloudflare can turn the header into Early Hints. ([compatibility](https://vinext.dev/compatibility))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: React Server Components are the default in the App Router; only `"use client"` components ship JavaScript and hydrate. `next/dynamic` with `ssr: false` lazy-loads a client slice. ([server features](https://github.com/cloudflare/vinext#server-features), [module shims](https://github.com/cloudflare/vinext#module-shims))
- **Per-route render modes** — ✅ 1st-party: Route segment config (`dynamic`, `revalidate`, `dynamicParams`), `generateStaticParams`, ISR, and `connection()` to force a dynamic render; the build output marks each route static, ISR or dynamic. `runtime` does not pick where a route runs and `preferredRegion` is ignored. ([server features](https://github.com/cloudflare/vinext#server-features), [differences](https://vinext.dev/docs/reference/differences))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: `getImageProps()` is shimmed, so the Next.js art-direction recipe (one `getImageProps()` call per `<source>`, hand-written `<picture>`) applies, as it does for Next. ([compatibility](https://vinext.dev/compatibility))
- **Fine-grained client reactivity** — ✅ 1st-party: React Compiler through `vinext({ react: { compiler: true } })` (needs `@vitejs/plugin-react` 6.1+ and `oxc-transform-react`); the `next.config` `reactCompiler` key is ignored. ([react compiler](https://github.com/cloudflare/vinext#react-compiler))
- **Built-in bundle analysis** — 🧪 Third-party: No analyzer and no `next experimental-analyze` equivalent documented. vinext is a Vite plugin, so the third-party route is a community visualizer such as [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer). ([cli reference](https://github.com/cloudflare/vinext#cli-reference))
- **Third-party script strategies** — ✅ 1st-party: `next/script` with "all 4 strategies (`beforeInteractive`, `afterInteractive`, `lazyOnload`, `worker`)". ([module shims](https://github.com/cloudflare/vinext#module-shims))
- **Portable multi-host deployment** — 🧪 Third-party: Cloudflare Workers is native (`vinext init --platform=cloudflare`, `vinext-cloudflare deploy`). Vercel, Netlify, AWS, Deno Deploy and others build through the Nitro Vite plugin, which is not a vinext package; `vinext start` runs a Node server. ([other platforms](https://vinext.dev/docs/deploying/other-platforms), [cloudflare](https://vinext.dev/docs/deploying/cloudflare))
- **Service worker / offline support** — 🔧 Manual: No service worker support documented, and Next's Serwist integration (`@serwist/next`) hooks the Next.js build, which vinext replaces. Hand-write the worker in `public/` and register it from a client component. ([differences](https://vinext.dev/docs/reference/differences))
- **CSS code splitting** — ✅ 1st-party: Vite splits CSS per client chunk and the App Router links each route's stylesheets; nothing to enable. ([server features](https://github.com/cloudflare/vinext#server-features))
- **Per-route metadata** — ✅ 1st-party: The README compatibility table marks the Metadata API as supported (`metadata`, `generateMetadata`, `viewport`, `generateViewport`, title templates), so Next-style per-route title, description, alternates.canonical and openGraph render into the SSR `<head>`. ([cloudflare/vinext](https://github.com/cloudflare/vinext#readme), [compatibility](https://vinext.dev/compatibility))
- **Sitemap** — ✅ 1st-party: The README lists Metadata file routes as supported (sitemap.xml, robots.txt, manifest, favicon, OG images — static and dynamic), which is Next's app/sitemap.ts convention, and Next's sitemap-group e2e suite passes on the compatibility page. ([cloudflare/vinext](https://github.com/cloudflare/vinext#readme), [compatibility](https://vinext.dev/compatibility))
- **robots.txt** — ✅ 1st-party: vinext implements robots.txt (static file or app/robots.ts); it is in the README's 'Metadata file routes' row. ([cloudflare/vinext](https://github.com/cloudflare/vinext#readme))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: No llms.txt or markdown-output feature in vinext's README/docs or 1.4.7 dist (the only llms.txt in the repo is a Link header in a test fixture's next.config). Hand-write a route handler or public file. ([cloudflare/vinext](https://github.com/cloudflare/vinext#readme), [main](https://github.com/cloudflare/vinext/tree/main/docs))
- **No-JS form actions** — ✅ 1st-party: The README marks Server Actions and `next/form` as supported. dist/server/app-server-action-execution.js handles 'progressive (no-JS form POST)' multipart requests via decodeAction/decodeFormState, and Next's app-action-progressive-enhancement e2e suite passes (4/4) on the compatibility page. ([cloudflare/vinext](https://github.com/cloudflare/vinext#readme), [compatibility](https://vinext.dev/compatibility), [app-server-action-execution.js](https://unpkg.com/vinext@1.4.7/dist/server/app-server-action-execution.js))
- **Coding-agent support** — ✅ 1st-party: Official Agent Skill `migrate-to-vinext`, installed with `npx skills add cloudflare/vinext` (Claude Code, Cursor, Codex, etc.), handles compatibility checks, dependency install, config generation and dev-server startup. ([cloudflare/vinext](https://github.com/cloudflare/vinext#readme), [migrate-to-vinext](https://github.com/cloudflare/vinext/tree/main/.agents/skills/migrate-to-vinext))
- **Social images** — ✅ 1st-party: The vinext README lists `next/og` as supported ("OG image generation via `@vercel/og` (Satori + resvg)") and metadata file routes including static and dynamic OG images, so the Next `opengraph-image.tsx` convention carries over. The compatibility page lists the `og-api`, `metadata-image-files` and `metadata-dynamic-routes` Next.js e2e suites. We did not check this in the `vinext-books` builds. ([README](https://github.com/cloudflare/vinext), [compatibility](https://vinext.dev/compatibility))
- **JSON-LD structured data** — 🔧 Manual: No JSON-LD helper in the vinext README, compatibility page or package. Apps follow the Next.js guide: a hand-written `<script type="application/ld+json">` with `JSON.stringify` and a `<` replace. We did not check `next-seo` against vinext. ([README](https://github.com/cloudflare/vinext), [json-ld](https://nextjs.org/docs/app/guides/json-ld))

Unscored extras:

- Deploy-time cache warming: `vinext-cloudflare deploy --warm-cache` pre-renders cacheable routes, and `--traffic-aware-warm-cache` picks them from zone analytics. ([traffic-aware pre-warming](https://github.com/cloudflare/vinext#traffic-aware-pre-warming))
- Cloudflare bindings (D1, R2, KV, AI) from `cloudflare:workers` in server code, and a typed `cloudflare.config.ts` instead of `wrangler.jsonc`. ([cloudflare](https://vinext.dev/docs/deploying/cloudflare))
- `vinext check` reports which `next.config` options and `next/*` imports of an existing app are supported. ([migrating](https://vinext.dev/docs/getting-started/migrating))

## Octane

**Version:** `octane` 0.27.3 (npm `latest` on 2026-11-30) with `@octanejs/vite-plugin` 0.7.2, `@octanejs/app-core` 0.3.10, `@octanejs/adapter-cloudflare` 0.0.74 and `@octanejs/adapter-vercel` 0.0.81, by Dominic Gannaway. Octane describes itself as the successor to Inferno and as beta software ("pin versions when you use it in a real project"). It keeps React's programming model (hooks, Suspense, transitions, actions) but compiles components ahead of time to direct DOM writes, with no virtual DOM; components are `.tsrx` or `.tsx`. The app mode declares `RenderRoute` and `ServerRoute` entries in `octane.config.ts` and builds through the Vite or Rsbuild plugin.

- **Production CSS inlining** — ✅ 1st-party: Scoped `<style>` blocks compile into the component's JavaScript. On the server a request collects only the sheets of the components it rendered, and the streaming renderers "send each scoped `<style data-octane>` tag inline with the content that uses it"; the client skips sheets the server already sent. Global `.css` files stay linked stylesheets. ([styling](https://octanejs.dev/docs/styling))
- **Font optimization** — 🧪 Third-party: No first-party font handling documented; the styling guide sends fonts to "a `.css` file the page links". The third-party route is [Fontsource](https://fontsource.org) imported from that stylesheet, with a preload through `preload()` from `octane`. ([styling](https://octanejs.dev/docs/styling), [core-apis](https://octanejs.dev/docs/core-apis#api-index))
- **Image pipeline** — 🧪 Third-party: No first-party image component or optimizer documented, and no `@octanejs` image package is on npm. Use a community package such as Unpic or a host image CDN; `vercel({ images })` only passes Vercel's image settings through to its config. ([bindings](https://octanejs.dev/docs/bindings), [adapter-vercel](https://www.npmjs.com/package/@octanejs/adapter-vercel))
- **Data/HTML caching** — ✅ 1st-party: `octane/data` is a first-party data cache: `read()` contracts set `fresh`, `keep`, `expire` and `tags`, writes mark tagged reads stale, a per-request server store `dehydrate()`s its values into the HTML so the browser does not fetch them again, and `persist` keeps values in IndexedDB between visits. On Vercel, `vercel({ isr: { expiration } })` caches the rendered response for the whole app (one function, so not per route); that option is in the adapter's types, not the docs. Otherwise there is no HTML cache or per-route prerender config; `prerender` from `octane/static` is a render API, and response headers are set by hand. ([data](https://octanejs.dev/docs/data#freshness), [data ssr](https://octanejs.dev/docs/data#ssr), [persistence](https://octanejs.dev/docs/data#persistence), [adapter-vercel](https://www.npmjs.com/package/@octanejs/adapter-vercel))
- **Route prefetching** — 🧪 Third-party: No first-party prefetch documented. The app router in `octane.config.ts` is server-rendered and navigates with full page loads, with no `Link` component. Client routing and preloading come from router bindings: `@octanejs/tanstack-router` (TanStack Router's preload), `@octanejs/remix-router` and `@octanejs/wouter`, ports of third-party routers. `<Hydrate prefetch>` fetches an island's code, not a route. ([bindings](https://octanejs.dev/docs/bindings), [build-tools](https://octanejs.dev/docs/build-tools))
- **Streaming SSR** — ✅ 1st-party: `renderToReadableStream` / `renderToPipeableStream` flush each Suspense boundary out of order as its data resolves, and the app's `server.render` defaults to `'streaming'` (`'buffered'` waits for everything). Nothing to enable. ([server-rendering](https://octanejs.dev/docs/core-apis#server-rendering), [build-tools](https://octanejs.dev/docs/build-tools))
- **Early Hints / preload headers** — 🔧 Manual: No `Link` response header or 103 documented. The production handler adds per-route `<link rel="stylesheet">` and `<link rel="modulepreload">` tags to the HTML head, and `preload()` / `preinit()` add head tags, not headers. ([core-apis](https://octanejs.dev/docs/core-apis#api-index))
- **Islands / partial hydration / lazy slices** — 🧪 Experimental: `<Hydrate when={visible()}>` (also `load`, `idle`, `media`, `interaction`, `condition`, `never`) keeps server HTML dormant, splits the children into their own chunk and hydrates them when the trigger fires; the docs say "`Hydrate` is experimental". A `RenderRoute` with `hydrate: 'islands'` ships no page JavaScript and activates only its `<Hydrate>` islands; that option is in the `@octanejs/app-core` types, not the docs. `attachBehaviorRoot` adds behavior to server HTML without hydrating it. ([deferred-hydration](https://octanejs.dev/docs/core-apis#deferred-hydration), [behavior-only-roots](https://octanejs.dev/docs/core-apis#behavior-only-roots))
- **Per-route render modes** — 🔧 Manual: Every `RenderRoute` renders on the server per request; the per-route `hydrate: 'full' | 'islands'` switch changes hydration, not when the HTML is produced. Streaming versus buffered is app-wide, and no per-route prerender, SPA or revalidate option is documented. ([build-tools](https://octanejs.dev/docs/build-tools))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: No image component; write `<picture>` and `<source>` by hand. ([core-apis](https://octanejs.dev/docs/core-apis))
- **Fine-grained client reactivity** — ✅ 1st-party: The compiler turns components into template clones and direct DOM writes with inferred dependencies, and `octane/signals` (`signal$`, `derived$`, `query$`) is documented as "a stable API". ([signals](https://octanejs.dev/docs/signals), [differences-from-react](https://octanejs.dev/docs/differences-from-react))
- **Built-in bundle analysis** — 🧪 Third-party: No first-party analyzer documented; `octane analyze` reports compiler diagnostics, not bundle sizes. The Vite plugin's third-party route is a community visualizer such as [rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer). ([cli](https://octanejs.dev/docs/cli))
- **Third-party script strategies** — 🔧 Manual: No script component or loading strategy documented; `preinit(src, { as: 'script' })` only loads a script early. ([core-apis](https://octanejs.dev/docs/core-apis#api-index))
- **Portable multi-host deployment** — ✅ 1st-party: The generated server entry runs a Node server by default; `@octanejs/adapter-cloudflare` builds a Workers module with Static Assets (`adapter: cloudflare()`), and `@octanejs/adapter-vercel` emits Vercel's Build Output API (`.vercel/output`). Both adapters are published from the Octane repository. No Netlify adapter exists. octanejs.dev documents only the Cloudflare adapter; the Vercel adapter is in its package list and is described in the repository's SSR guide. ([build-tools](https://octanejs.dev/docs/build-tools), [ssr guide](https://github.com/octanejs/octane/blob/main/docs/ssr.md), [adapter-vercel](https://www.npmjs.com/package/@octanejs/adapter-vercel))
- **Service worker / offline support** — 🔧 Manual: No service worker support documented. `octane/data` persistence keeps data and queued writes in IndexedDB, but it does not cache pages or assets. ([persistence](https://octanejs.dev/docs/data#persistence))
- **CSS code splitting** — ✅ 1st-party: Scoped styles travel with each component's module, so a request sends only the sheets it rendered, and the production handler links each route's (and layout's) CSS files from the client manifest. Nothing to enable. ([styling](https://octanejs.dev/docs/styling), [build-tools](https://octanejs.dev/docs/build-tools))
- **Per-route metadata** — ✅ 1st-party: The Core APIs docs say 'Render `<title>` directly and Octane hoists it to the document head', and the SSR template's `<!--ssr-head-->` marker receives head output. ([core-apis](https://octanejs.dev/docs/core-apis), [build-tools](https://octanejs.dev/docs/build-tools))
- **Sitemap** — 🔧 Manual: No sitemap API or package documented; the `create` templates (spa/fullstack/data) ship none. Hand-write a `ServerRoute`. ([cli](https://octanejs.dev/docs/cli), [templates.js](https://github.com/octanejs/octane/blob/main/packages/cli/src/commands/init/templates.js))
- **robots.txt** — 🔧 Manual: `npm create octane` templates (spa, fullstack, data) write no robots.txt, and no generator is documented. ([cli](https://octanejs.dev/docs/cli), [templates.js](https://github.com/octanejs/octane/blob/main/packages/cli/src/commands/init/templates.js))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: No app-level llms.txt/markdown output; octanejs.dev/llms.txt is the framework's own docs. ([llms.txt](https://octanejs.dev/llms.txt))
- **No-JS form actions** — ✅ 1st-party: In `octane/data`, a write with `form: {...}` accepts native POSTs, `useForm(write)` returns `<form>` attrs, and `await handler.forms(request)` runs it on the server. The docs section 'Forms that work before JavaScript' says 'Before hydration, or with JavaScript turned off, the browser sends a native POST and the server runs the write.' ([data](https://octanejs.dev/docs/data))
- **Coding-agent support** — ✅ 1st-party: `octane mcp add` registers the Octane MCP server (skills, bindings catalog, React-to-Octane bridging tools) with Claude Code, Codex, Cursor or VS Code; octanejs.dev also serves llms.txt. ([cli](https://octanejs.dev/docs/cli), [llms.txt](https://octanejs.dev/llms.txt))
- **Social images** — 🔧 Manual: No first-party image renderer documented. `@octanejs/seo` handles the tags only: `<Seo openGraph={{ images: [...] }} />` emits `og:image` and `twitter:image` and makes them absolute against the app's `site`. The app supplies the image or writes its own endpoint. ([seo README](https://github.com/octanejs/octane/blob/main/packages/seo/README.md), [llms.txt](https://octanejs.dev/llms.txt))
- **JSON-LD structured data** — ✅ 1st-party: `@octanejs/seo` 0.0.69 (in the Octane monorepo, `packages/seo`) ships `<JsonLd data={obj} />`, `<Script type="application/ld+json" json={obj} />` and `<Seo jsonLd={obj} />`. It stringifies the object and keys entries by `@type` and `@id`, so a page's Article replaces the layout's but sits beside a BreadcrumbList; the server runtime escapes `<script` and `</script` in the body. The script renders where the outlet sits, not in `<head>`. It is documented in the repo README, not on octanejs.dev. ([seo README](https://github.com/octanejs/octane/blob/main/packages/seo/README.md), [components.tsrx](https://github.com/octanejs/octane/blob/main/packages/seo/src/components.tsrx))

Unscored extras:

- Strong mode (`"use strong"`) adds compile-time checks for effects and render purity, and `octane analyze` reports them per file. ([strong-mode](https://octanejs.dev/docs/strong-mode), [cli](https://octanejs.dev/docs/cli))
- `profile: true` builds record per-component render causes and engine counters for Chrome's performance panel. ([profiling](https://octanejs.dev/docs/profiling))
- Bindings port many React libraries (`@octanejs/tanstack-query`, `@octanejs/radix`, `@octanejs/motion` and more), and `ReactCompat` / `OctaneCompat` mount one renderer inside the other. ([bindings](https://octanejs.dev/docs/bindings), [react-compat](https://octanejs.dev/docs/react-compat))

## Mastro

**Version:** `@mastrojs/mastro` 0.9.2 (npm `latest` on 2026-11-25) with `@mastrojs/reactive` 0.4.4 and `@mastrojs/images` 0.0.8, by Mauro Bieg. Mastro calls itself "a simple web framework and site generator" with no dependencies and no build step, about 900 lines of TypeScript. Node.js (24+, using its built-in type stripping), Bun and Cloudflare Workers run the same `.ts` files. A route is a `*.server.ts` file in `routes/` that exports `GET`, `POST` and other method handlers taking a `Request` and returning a `Response`. Pages are built with the `html` tagged template. Version 0.9 moved the package from JSR to npm, dropped Deno and added fetch-style middleware.

- **Production CSS inlining** — 🔧 Manual: Nothing inlines CSS. Stylesheets are files in `routes/` that the page links. The component-scoped CSS article shows hand-written routes that read and join CSS files, or a `<style>` the template writes itself. ([routing](https://mastrojs.github.io/docs/routing/#unprocessed-static-files), [component-scoped CSS](https://mastrojs.github.io/blog/2026-05-26-component-scoped-css-without-build-step/))
- **Font optimization** — 🧪 Third-party: No font handling documented; the bundling guide only warns that `@font-face` and `@import` cause request waterfalls. The third-party route is [Fontsource](https://fontsource.org), whose files the app copies into `routes/_assets/` (there is no bundler to resolve them from `node_modules`), with a preload written by hand. ([bundling-assets](https://mastrojs.github.io/guide/bundling-assets/))
- **Image pipeline** — ✅ 1st-party: `@mastrojs/images` (from the Mastro monorepo) provides `createImagesRoute` for a route such as `routes/_images/[...slug].server.ts`. Named presets resize and re-encode an image (WebP by default) at URLs like `/_images/hero/blue-marble.jpg.webp`. Set `pregenerate = true` to build the images ahead of time. `srcset` is written by hand in a plain `<img>`. ([bundling-assets](https://mastrojs.github.io/guide/bundling-assets/#transforming-images), [images](https://github.com/mastrojs/mastro/tree/main/libs/images))
- **Data/HTML caching** — 🔧 Manual: There is no data cache and no HTML cache for server-rendered responses. The caching guide sets `Cache-Control` by hand through `htmlToResponse(html, 200, headers)`. Files in `routes/_assets/` are fingerprinted, and the Node server serves them with a one-year lifetime. Other hosts need a `_headers` file for that. Pages that never change can be built ahead of time with `pregenerate` (see render modes). ([caching](https://mastrojs.github.io/guide/caching-service-workers-streaming/#http-caching), [fingerprinting](https://mastrojs.github.io/guide/caching-service-workers-streaming/#fingerprinting-assets-with-hash-based-file-names))
- **Route prefetching** — 🔧 Manual: Navigation uses the browser's own page loads, and the routing docs say Mastro "does not use special `<Link>` or `<Image>` constructs". No prefetch or Speculation Rules helper is documented. ([routing](https://mastrojs.github.io/docs/routing/#links-to-other-pages))
- **Streaming SSR** — ✅ 1st-party: Promises and AsyncIterables can be placed directly in an `html` template without `await`. `htmlToResponse` then sends each chunk as soon as it is ready. Chunks arrive in document order (in-order streaming). ([html-components](https://mastrojs.github.io/docs/html-components/#html-streaming), [caching guide](https://mastrojs.github.io/guide/caching-service-workers-streaming/#http-streaming))
- **Early Hints / preload headers** — 🔧 Manual: No `Link` header and no 103 response is documented. Headers are set through the generic headers argument of `htmlToResponse`. ([caching](https://mastrojs.github.io/guide/caching-service-workers-streaming/#http-caching))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: A page sends no client JavaScript unless the app adds some, and there is no hydration step. Reactive Mastro (`@mastrojs/reactive`, 2.8 kB) defines custom elements. Each element attaches its signals and event handlers to the HTML the server already rendered, through `data-bind` and `data-on*` attributes. Only those elements become interactive. The Reactive Mastro docs call each custom element "an interactive island in your otherwise static (or server-rendered) HTML page". ([reactive usage](https://mastrojs.github.io/reactive/usage/#client-side-rendering-islands), [reactive](https://mastrojs.github.io/reactive/), [why Reactive Mastro](https://mastrojs.github.io/reactive/why-reactive-mastro/))
- **Per-route render modes** — ✅ 1st-party: The same routes run either as a server (SSR on demand) or through `mastro generate` (a static site). On a server, `export const pregenerate = true` builds that one route at build time, and `getStaticPaths` lists the paths to build for a route with parameters. ([setup](https://mastrojs.github.io/docs/setup/#static-site-generation-vs-server), [build step](https://mastrojs.github.io/guide/bundling-assets/#build-step))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: No image component. The images guide writes a plain `<img srcset>`, and `<picture>` with `<source>` is written by hand. ([bundling-assets](https://mastrojs.github.io/guide/bundling-assets/#transforming-images))
- **Fine-grained client reactivity** — ✅ 1st-party: Reactive Mastro uses signals (from `maverick-js/signals`). Each signal updates only the DOM nodes bound to it with `data-bind`, with no virtual DOM. ([reactive usage](https://mastrojs.github.io/reactive/usage/), [why Reactive Mastro](https://mastrojs.github.io/reactive/why-reactive-mastro/))
- **Built-in bundle analysis** — 🔧 Manual: Mastro has no bundler, so it has no bundle to analyze. The bundling guide adds esbuild by hand when an app needs it. ([bundling-assets](https://mastrojs.github.io/guide/bundling-assets/#bundling-javascript))
- **Third-party script strategies** — 🔧 Manual: No script component or loading strategy. Scripts are plain `<script>` tags. ([routing](https://mastrojs.github.io/docs/routing/#unprocessed-static-files))
- **Portable multi-host deployment** — ✅ 1st-party: The app is a fetch handler (`app.createHandler()`). Official templates run it on Node.js (with `srvx`), on Bun and on Cloudflare Workers (`pnpm create @mastrojs/mastro --cloudflare`, with Static Assets serving `generated/`). `mastro generate` writes a static site for any CDN. The deploy docs list Netlify Functions, Render, Railway, Fly.io and Docker as server hosts. There is no Vercel or Netlify adapter: a function wrapper around the handler is written by hand. ([deploy](https://mastrojs.github.io/docs/deploy/), [getting-started](https://mastrojs.github.io/docs/getting-started/))
- **Service worker / offline support** — 🔧 Manual: The caching guide links an article on writing service workers yourself, including running Mastro inside one. Mastro does not build or register a service worker. ([caching](https://mastrojs.github.io/guide/caching-service-workers-streaming/#service-workers), [service workers](https://mastrojs.github.io/blog/2026-03-09-whatever-happened-to-js-service-workers/))
- **CSS code splitting** — 🔧 Manual: Mastro does not process CSS. Each page links the stylesheets its template names. Per-component CSS uses the hand-written patterns in the component-scoped CSS article. ([component-scoped CSS](https://mastrojs.github.io/blog/2026-05-26-component-scoped-css-without-build-step/))
- **Per-route metadata** — ✅ 1st-party: Each route renders its whole document, `<head>` included, through a layout component that takes the title and other props from the route's own data. ([html-components](https://mastrojs.github.io/docs/html-components/))
- **Sitemap** — 🔧 Manual: No sitemap package or generator. `@mastrojs/feed` writes Atom feeds, not sitemaps. A sitemap is a hand-written `sitemap.xml.server.ts` route. ([routing](https://mastrojs.github.io/docs/routing/#files-and-folders), [feed](https://github.com/mastrojs/mastro/tree/main/libs/feed))
- **robots.txt** — 🔧 Manual: The `create` templates ship no `robots.txt`. A static file in `routes/` is served as written. ([routing](https://mastrojs.github.io/docs/routing/#unprocessed-static-files))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: No llms.txt or markdown output. `@mastrojs/markdown` turns markdown into HTML, which is the opposite direction. ([markdown](https://github.com/mastrojs/mastro/tree/main/libs/markdown))
- **No-JS form actions** — ✅ 1st-party: A route exports a `POST` handler that reads `await req.formData()` and returns HTML or a redirect. A plain `<form method="post">` submits to it with no client JavaScript. ([forms](https://mastrojs.github.io/guide/forms-and-rest-apis/))
- **Coding-agent support** — 🧪 Third-party: `pnpm create @mastrojs/mastro` offers to write an `AGENTS.md`. The blog has an article on using agents with Mastro. Mastro ships no MCP server or agent skills, and its docs have no llms.txt. ([templates.ts](https://github.com/mastrojs/mastro/blob/main/libs/create-mastro/src/templates.ts), [agents article](https://mastrojs.github.io/blog/2026-04-16-no-build-step-typescript-full-stack-web-framework-for-agents-humans/))
- **Social images** — ✅ 1st-party: `@mastrojs/og-image` (npm 0.1.0, in the Mastro monorepo under `libs/og-image`) exports `renderImage(text, { fontFile, background, fontColor, fontSize, ... })`, which returns a `Response` with a 1200x630 PNG drawn with `canvaskit-wasm`. The README's blog recipe serves the page and `<slug>/og.png` from one `[...slug].server.ts` route and lists both in `getStaticPaths`, so it works for static output. It renders text over a canvas background, not HTML markup, and sets no cache headers. ([og-image README](https://github.com/mastrojs/mastro/blob/main/libs/og-image/README.md), [ogImage.ts](https://github.com/mastrojs/mastro/blob/main/libs/og-image/src/ogImage.ts))
- **JSON-LD structured data** — 🔧 Manual: No structured-data helper in the Mastro libs or docs, and no head API: `<head>` is plain template text. The `html` template entity-escapes interpolated strings, so the app writes `<script type="application/ld+json">${unsafeInnerHtml(JSON.stringify(obj))}</script>` and escapes `<` itself. ([html-components](https://mastrojs.github.io/docs/html-components/), [html.ts](https://github.com/mastrojs/mastro/blob/main/libs/mastro/src/core/html.ts))

Unscored extras:

- Everything is a route: CSS, images, JSON APIs and feeds are `*.server.ts` handlers with the same `Request` → `Response` API, and `mastro generate` writes any of them to files. ([everything is a route](https://mastrojs.github.io/blog/2026-01-29-everything-is-a-route-one-interface-for-servers-static-sites-and-assets/))
- `sseResponse()` streams server-sent events from an AsyncIterable. ([caching guide](https://mastrojs.github.io/guide/caching-service-workers-streaming/#server-sent-events-(sse)))
- Browser packages load through an import map from a CDN such as esm.sh, so no bundler is needed. ([install npm packages](https://mastrojs.github.io/docs/install-npm-packages-with-no-build-step/))

## Lastro

**Version:** `@maxwellcohen/lastro` 0.0.3, the version labeled (npm `latest` is 0.0.7 on 2026-12-09) ("Last place, guaranteed. Ships zero speed by default."). Lastro is a parody framework with a public docs site ([maxwellcohen.github.io/lastro](https://maxwellcohen.github.io/lastro/), built with Lastro itself) and a public repository ([MaxwellCohen/lastro](https://github.com/MaxwellCohen/lastro)); the labels come from those docs, checked against `packages/lastro` in the repository. The Books comparison is not applicable: Lastro does not support hosting providers. Most of the performance features are banned: prefetching, `async` scripts, `<picture>`, `font-display: swap` and per-route render modes each fail the build with `OptimizationBannedError`. Others are switched off for good, such as caching (`no-store` on every response) and CSS splitting (one global stylesheet). Every feature is Manual because the comparison has no lower label, and the score is zero on every scale.

- **Production CSS inlining** — 🔧 Manual: Lastro links `shared/base.css` and one global stylesheet, as render-blocking `<link>` tags. Nothing is inlined and there is no option for it. Write a `<style>` element with `dangerouslySetInnerHTML` in the page if you need the rules in the HTML. ([docs](https://maxwellcohen.github.io/lastro/guides/performance/#css-inlining))
- **Font optimization** — 🔧 Manual: **Banned.** Lastro self-hosts one font for itself (Roboto as `Lastro Sans`, `font-display: block`, not preloaded) and has no font API: the `fonts` option of `useHeadache` is ignored, `font-display: swap` fails the build and preloading is banned. Put your own font file in `public/` and write the `@font-face` rule in a CSS file you import. ([docs](https://maxwellcohen.github.io/lastro/guides/performance/#fonts))
- **Image pipeline** — 🔧 Manual: **Banned.** `____Picture1000WordsComponent` is first-party but is not a pipeline. It serves the original file at its original size, inlined as base64 on the server and fetched again in the browser, and `srcset`, `sizes`, lazy loading, dimensions and formats all fail the build. Resize and convert images before they reach `public/`. ([docs](https://maxwellcohen.github.io/lastro/guides/images/))
- **Data/HTML caching** — 🔧 Manual: **Forced off.** Every response carries `cache-control: no-store, no-cache, must-revalidate, max-age=0` and loaders run on every request. There is no setting. To cache, put a reverse proxy in front of `lastro start`. The proxy has to ignore the query string because `?v=` changes on every request in a server build. ([docs](https://maxwellcohen.github.io/lastro/guides/performance/#caching))
- **Route prefetching** — 🔧 Manual: **Banned.** `___ChainComponent` fetches the next page on click, with a synchronous request. A `prefetch` prop and `<link rel="prefetch">` fail the build, so there is no supported manual route either. ([docs](https://maxwellcohen.github.io/lastro/guides/performance/#prefetching))
- **Streaming SSR** — 🔧 Manual: **Disabled.** The server renders the page to a string, compresses it and sends it whole, with a `content-length`. `renderToPipeableStream`, `renderToReadableStream` and `Suspense` are stubs that throw. ([docs](https://maxwellcohen.github.io/lastro/guides/performance/#streaming))
- **Early Hints / preload headers** — 🔧 Manual: **Banned.** No `Link` header and no `103` response, and the server has no API for adding headers. Preload hints in your markup are banned. A reverse proxy can add a `Link` header for the unversioned font URL, but the other assets carry a `?v=` that changes on every request in a server build. ([docs](https://maxwellcohen.github.io/lastro/guides/performance/#early-hints))
- **Islands / partial hydration / lazy slices** — 🔧 Manual: **Disabled.** The browser discards the server markup and renders the whole page again (Hydration via Replacement™). `lazy` and `Suspense` throw, and there is no partial or deferred hydration. ([docs](https://maxwellcohen.github.io/lastro/guides/performance/#hydration-and-islands))
- **Per-route render modes** — 🔧 Manual: **Banned.** `render: 'server'` or `'client'` (`lastro build --csr`) sets one mode for the whole app. A route that exports `ssr` from its `.server.ts` file fails the build, and there is no per-route static generation or revalidation. To mix modes you build two apps, one static export and one server build, and route between them at the host. ([docs](https://maxwellcohen.github.io/lastro/guides/performance/#render-modes))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: **Banned.** `<picture>`, `<source>` and the `picture`, `source`, `sources` and `artDirection` props fail the build, as do `format`, `quality` and placeholder props. There is no way to serve a second format. ([docs](https://maxwellcohen.github.io/lastro/guides/images/#banned-optimizations))
- **Fine-grained client reactivity** — 🔧 Manual: **Banned.** Any state change re-renders the whole tree from the root and replaces the container's contents, so an input loses focus. Jact has no virtual DOM, and a page or component that names the S-word fails the build, which rules out importing a reactive library built on it. ([docs](https://maxwellcohen.github.io/lastro/guides/performance/#reactivity))
- **Built-in bundle analysis** — 🔧 Manual: No analyzer and no size report. `lastro build` prints a line per route and the elapsed time. The output is one minified file per module under `dist/`, never bundled together, which you can measure yourself. ([docs](https://maxwellcohen.github.io/lastro/guides/performance/#bundle-analysis))
- **Third-party script strategies** — 🔧 Manual: **Banned.** Every script is synchronous and render-blocking. `async`, `defer` and `type="module"` fail the build, and the `scripts` option of `useHeadache` is ignored, so there is no loading strategy to choose. ([docs](https://maxwellcohen.github.io/lastro/guides/performance/#scripts))
- **Portable multi-host deployment** — 🔧 Manual: **Blocked on three hosts.** There are two targets: a static export (`lastro build --csr`, any file host such as GitHub Pages) and a Node server (`lastro start`, any host that runs Node). `adapters` must be `[]`, and the host guard exits with code 1 on Vercel, Cloudflare and Netlify. ([docs](https://maxwellcohen.github.io/lastro/guides/deploying/))
- **Service worker / offline support** — 🔧 Manual: No service worker is built or registered, and no asset list is recorded for one. Write `public/sw.js` and register it yourself. ([docs](https://maxwellcohen.github.io/lastro/guides/performance/#offline-support))
- **CSS code splitting** — 🔧 Manual: **Forced off.** The build puts the CSS of every route into one global stylesheet (`shared/styles.css`), and every page links it, so a page downloads the styles of all the others. There is no option to split. To keep a route's CSS out of the global file, leave it out of the imports: put it in `public/` and render a `<link rel="stylesheet">` from that page, which lands in the body. ([docs](https://maxwellcohen.github.io/lastro/guides/performance/#css-splitting))
- **Per-route metadata** — 🔧 Manual: `useHeadache` sets the `<title>` and a `<meta name="description">` in the browser, after hydration. The server HTML of every page, and every shell of a static export, has the title `Lastro` and no description, so a crawler that does not run JavaScript sees neither. `links`, `scripts` and `fonts` are validated and ignored, so canonical and Open Graph tags cannot be set. A `<title>` or `<meta>` in JSX is in the server HTML, but in the body, not the head. ([docs](https://maxwellcohen.github.io/lastro/guides/head/), [SEO and agents](https://maxwellcohen.github.io/lastro/guides/seo-and-agents/#titles-and-descriptions))
- **Sitemap** — 🔧 Manual: No sitemap is generated, and a static export writes no list of its pages. Write `public/sitemap.xml` yourself; a server build sends it as `application/octet-stream` because its content-type table has no `.xml` entry. ([docs](https://maxwellcohen.github.io/lastro/guides/seo-and-agents/#sitemap))
- **robots.txt** — 🔧 Manual: Not generated, and the starter has no `public/` folder, so `/robots.txt` is a 404 until you add `public/robots.txt` (sent as `application/octet-stream` by a server build). ([docs](https://maxwellcohen.github.io/lastro/guides/seo-and-agents/#robots-txt))
- **LLM-readable content (llms.txt / markdown)** — 🔧 Manual: No `llms.txt` and no Markdown output for your pages. A page's server render is HTML, and a static export is an empty shell until the browser has rendered it. ([docs](https://maxwellcohen.github.io/lastro/guides/seo-and-agents/#llms-txt-and-markdown))
- **No-JS form actions** — 🔧 Manual: No form or action primitive, and no route can receive a `POST`: the server ignores the method and body, and every file in `pages/` is a page. Point a plain `<form action>` at an endpoint you host elsewhere. ([docs](https://maxwellcohen.github.io/lastro/guides/seo-and-agents/#forms))
- **Coding-agent support** — 🔧 Manual: No MCP server, skills, `AGENTS.md` or agent rules for apps built with Lastro, and no `llms.txt` of the docs. The repository's AI policy and contributing guide are for agents changing Lastro itself. ([docs](https://maxwellcohen.github.io/lastro/guides/seo-and-agents/#coding-agents))
- **Social images** — 🔧 Manual: No share-image generation, and no way to set `og:image` in the head. The only image Lastro makes is its own logo, a 360 by 360 PNG of random noise. ([docs](https://maxwellcohen.github.io/lastro/guides/seo-and-agents/#social-images))
- **JSON-LD structured data** — 🔧 Manual: No structured-data helper. A raw `<script type="application/ld+json">` works with `dangerouslySetInnerHTML`, and you escape `<` yourself; it renders in the body, and only after the browser has rendered in a static export. ([docs](https://maxwellcohen.github.io/lastro/guides/seo-and-agents/#json-ld))

Unscored extras:

- `lastro dev` runs the full production build before it listens (port 3737), watches only `pages/`, and runs the whole build again on every change. There is no hot reload. ([docs](https://maxwellcohen.github.io/lastro/api/cli/#lastro-dev))

## Blood Web

**Version:** blood-web at commit [`8c85c3e`](https://github.com/anomalyco/blood-web/tree/8c85c3e72a82c64792a0ede1a312526b9948f596) (`dev` branch, 2027-01-01), with Blood 0.0.30. blood-web is a web framework for the [Blood](https://blood-lang.org) language, by Anomaly. Pages, servers and interactive islands are written in Blood; islands compile to WebAssembly, and the framework ships its own small JavaScript runtime. It has no published releases and is added as a Git dependency. Its README says it is "experimental and very early" and "may change entirely or be removed without notice". The docs are Markdown files in the repository; no hosted copy was found, so the links below point to the files at this commit.

- **Production CSS inlining** — 🔧 Manual: Nothing inlines CSS. `web.Head.styles` takes stylesheet URLs and writes `<link rel="stylesheet">` tags. To inline, read the file in the build program and push a `<style>` tag into `Head.more`, whose body is written without escaping. ([landing-page guide](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/docs/migrating-a-landing-page.md), [types.blood](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/pkg/web/types.blood))
- **Font optimization** — 🧪 Third-party: `web.Head.preload_fonts` writes the font preload tags with the right `type` and `crossorigin`, and that is all the framework does for fonts: it does not download, subset or write `@font-face` rules or fallback metrics. The third-party route is [Fontsource](https://fontsource.org), whose files the app copies into `public/` because Blood has no npm packages. ([landing-page guide](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/docs/migrating-a-landing-page.md), [views](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/views.md))
- **Image pipeline** — 🧪 Third-party: No image component or optimizer documented; `public/` images are copied as they are. A host image CDN wired by hand is the third-party route, as for React Router, Marko and Ember. ([landing-page guide](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/docs/migrating-a-landing-page.md))
- **Data/HTML caching** — 🔧 Manual: No data cache and no HTML cache for server-rendered pages. `Cache-Control` is set by hand on the response. The static builder does fingerprint files added with `add_asset` and writes a one-year `immutable` rule for `/assets/*` into `_headers`, which Cloudflare and Netlify read. `web.Query` holds loaded data in an island's state; it is not a cache shared between requests or pages. ([deploy](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/deploy.md), [rpc](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/rpc.md))
- **Route prefetching** — ✅ 1st-party: Opt-in Speculation Rules. `site.prefetch = true` makes the static builder write `speculation-rules.json` and the matching `Speculation-Rules` header, which prefetches same-origin documents at `moderate` eagerness (about a 200 ms hover) with no script. `web.http.speculation_rules_response()` does the same for a server. Only browsers that support Speculation Rules prefetch, and the header file works only on hosts that read `_headers`. ([prefetch.blood](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/pkg/web/http/prefetch.blood), [build.blood](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/pkg/web/build/build.blood))
- **Streaming SSR** — ✅ 1st-party: `web.PageStream` sends the head and the first chunks before the slow part is ready, and the rest in document order. It is more work than `web.http.page`: the docs say you keep the page open between the two calls yourself and need an `http.Exchange`. Workers get no documented streaming path. ([deploy](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/deploy.md#send-the-first-part-early), [stream.blood](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/pkg/web/http/stream.blood))
- **Early Hints / preload headers** — 🔧 Manual: No preload `Link` header and no 103 response. Preloads (`Head.preload`, `preload_fonts` and the island WebAssembly preload from `route_island`) are tags in the HTML. Set a `Link` header by hand with `site.header(...)` or on the response. ([deploy](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/deploy.md), [landing-page guide](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/docs/migrating-a-landing-page.md))
- **Islands / partial hydration / lazy slices** — ✅ 1st-party: Pages are plain HTML, and only components mounted with `v.mount` load code. `boot` picks the moment: `.Eager` (default), `.Idle`, `.Visible`, `.Interact` or `.Manual`. A page with no island and no Tap button ships no JavaScript and no WebAssembly. Islands hydrate by running once; they do not resume. ([islands](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/islands.md), [how it works](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/how-it-works.md))
- **Per-route render modes** — 🔧 Manual: No per-route switch. Static pages come from a build program (`web.build.Site`) and per-request pages from a server you write (`web.http.page`), so a site that mixes both is two programs that share their view functions. `client_only` turns off server rendering for one island, not for a route. ([deploy](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/deploy.md), [islands](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/islands.md#browser-only-islands))
- **Art-directed / modern-format images (`<picture>`)** — 🔧 Manual: No `<picture>` helper documented; write the elements with `v.el("picture")` and `v.el("source")`. ([views](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/views.md))
- **Fine-grained client reactivity** — 🔧 Manual: After each message the framework calls the island's whole `draw` again and diffs the result, so there are no signals and no dependency tracking. `v.memo` skips a part whose version number the app keeps itself. Slots, the lower-level mode, writes straight to named DOM places, but the app decides which ones to write: "If you forget to write, the page keeps showing the old value." ([how it works](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/how-it-works.md#finding-what-changed), [state](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/state.md#skipping-unchanged-parts), [slots](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/slots.md))
- **Built-in bundle analysis** — ✅ 1st-party: `site.build()` returns a `Report` with the HTML, JavaScript and WebAssembly bytes of every page and raw and gzip totals for the runtime, lazy chunks, your own scripts and WebAssembly. `format_table()` prints it, and `build-manifest.json` records it. It reports files, not the modules inside a `.wasm` file, and covers static builds only. ([deploy](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/deploy.md#static-sites), [report.blood](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/pkg/web/build/report.blood))
- **Third-party script strategies** — 🔧 Manual: No loading strategy documented. Scripts are tags added to `Head.more`, and the framework only sorts them: async scripts before stylesheets, deferred ones after. ([landing-page guide](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/docs/migrating-a-landing-page.md))
- **Portable multi-host deployment** — 🔧 Manual: `web.build.Site` writes static files for any host, with a `_headers` file that Cloudflare and Netlify read. A server is a native program you run behind a proxy. A Cloudflare Worker uses a separate API (`web.worker`), so server routes have to be rewritten for it. No Vercel or Netlify server path is documented, so this is scored like Void and Remix 3. ([deploy](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/deploy.md))
- **Service worker / offline support** — 🔧 Manual: The docs say "blood-web has no service worker, so your site still doesn't open without a connection". Synced rooms can keep data in the browser, but not the page. ([sync](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/sync.md#keep-changes-after-the-tab-closes), [what's missing](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/limits.md))
- **CSS code splitting** — 🔧 Manual: The framework does not process CSS. Each page links the stylesheets its `Head.styles` lists, so an app splits CSS by listing different files per page. `add_css_bundle` joins files and does not split them. ([views](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/views.md), [build.blood](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/pkg/web/build/build.blood))
- **Per-route metadata** — ✅ 1st-party: Each page takes a typed `web.Head` with title, description, canonical URL, icons, Open Graph and Twitter fields. It is rendered into the server HTML in a fixed order, with unsafe URLs rejected. ([views](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/views.md), [landing-page guide](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/docs/migrating-a-landing-page.md))
- **Sitemap** — ✅ 1st-party: The static builder writes `sitemap.xml` once `origin` is set, and leaves out pages marked `noindex`. An app that runs as a server writes its own. ([deploy](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/deploy.md#static-sites))
- **robots.txt** — ✅ 1st-party: The static builder writes `robots.txt` by default, with a `Sitemap` line when `origin` is set. ([deploy](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/deploy.md#static-sites), [report.blood](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/pkg/web/build/report.blood))
- **LLM-readable content (llms.txt / markdown)** — ✅ 1st-party: The first-party `web.docs` package has `llms_txt()`, which lists a site's pages with links to their Markdown versions, and its page shell links each page's Markdown copy. This covers sites built with `web.docs`. Other sites write the file by hand with `site.add_raw("llms.txt", ...)`. ([llms.blood](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/pkg/web/docs/llms.blood), [docs site](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/site/main.blood))
- **No-JS form actions** — ✅ 1st-party: `v.typed_form` with an `action` posts to the server without any script, and the handler reads the same typed struct with `web.Form.from_urlencoded` and `FromForm`, checks the origin with `check_csrf` and redirects with `see_other`. ([views](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/views.md), [islands](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/islands.md#clicks-before-the-code-arrives), [form sample](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/samples/server/form.blood))
- **Coding-agent support** — 🔧 Manual: No MCP server, skill or generated `AGENTS.md` for apps built with blood-web: the repository's `AGENTS.md` is for work on the framework, and `blood-web new` writes none. The Blood language has an agent skill, but it does not cover the framework. ([AGENTS.md](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/AGENTS.md), [new_cmd.blood](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/pkg/web/cli/new_cmd.blood), [Blood skill](https://github.com/anomalyco/blood/blob/HEAD/skills/blood/SKILL.md))
- **Social images** — 🔧 Manual: No image generation. `web.Social` only writes the `og:image` and `twitter:image` tags for an image you already have. ([landing-page guide](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/docs/migrating-a-landing-page.md))
- **JSON-LD structured data** — 🔧 Manual: No structured-data helper. The guide pushes a `<script type="application/ld+json">` tag into `Head.more` with a trusted JSON string, and the app escapes `</script>` itself. ([landing-page guide](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/docs/migrating-a-landing-page.md))

Unscored extras:

- Tap, a ready-made script of about 1 kB (Brotli), runs copy buttons, tabs, toggles and theme switches without any app code in the browser. ([tap](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/tap.md))
- `web.dev` reloads WebAssembly, CSS and the server while an island keeps its state. ([deploy](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/deploy.md#hot-reload))
- Endpoints share one typed definition between server and browser, and `web.sync` keeps shared rooms in step. ([rpc](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/rpc.md), [sync](https://github.com/anomalyco/blood-web/blob/8c85c3e72a82c64792a0ede1a312526b9948f596/examples/docs/content/sync.md))

## Completeness score and ranking

### How to read the ranking

Completeness % = (critical-path levers + other features) / 32, rounded to a whole percent. It counts first-party and ecosystem performance features and says nothing about speed, because no measurements go into it. Items are unweighted, rows are not normalized against each other, and the islands row merges partial hydration, server islands, and lazy slices (best label). Ties share a rank (2, 2, 4) and keep the earlier column order. Scores use the revised rubric and are not comparable with earlier versions.

### How to recompute it

1. Score each cell: ✅ = 2, 🧪 = 1, 🔧 = 0.
2. Sum each table's column to get the score row (max 14 for the critical-path levers, max 18 for the other features).
3. Add the two scores for the total (max 32), then divide by 32 for the completeness percentage. For example, Pracht: 14 + 14 = 28, and 28 / 32 rounds to 88%.

The [agentic and SEO](#agentic-and-seo-features) score (max 16) is reported on its own and is not added here.

| Rank | Framework | Critical-path levers (max 14) | Other features (max 18) | Total (max 32) | Completeness |
| --- | --- | --- | --- | --- | --- |
| 1 | Nuxt | 12 | 16 | 28 | 88% |
| 1 | Pracht | 14 | 14 | 28 | 88% |
| 1 | Astro | 12 | 16 | 28 | 88% |
| 4 | Next | 13 | 14 | 27 | 84% |
| 4 | SvelteKit | 13 | 14 | 27 | 84% |
| 6 | Qwik City | 11 | 14 | 25 | 78% |
| 6 | Vinext | 13 | 12 | 25 | 78% |
| 8 | Angular (SSR) | 9 | 11 | 20 | 63% |
| 9 | SolidStart | 8 | 11 | 19 | 59% |
| 9 | TanStack Start (React) | 10 | 9 | 19 | 59% |
| 9 | TanStack Start (Solid) | 10 | 9 | 19 | 59% |
| 9 | Waku | 8 | 11 | 19 | 59% |
| 9 | Analog | 8 | 11 | 19 | 59% |
| 9 | Void (Svelte) | 10 | 9 | 19 | 59% |
| 15 | Vike | 10 | 8 | 18 | 56% |
| 16 | React Router | 8 | 9 | 17 | 53% |
| 16 | Void (React) | 8 | 9 | 17 | 53% |
| 16 | Void (Vue) | 8 | 9 | 17 | 53% |
| 16 | Void (Solid) | 8 | 9 | 17 | 53% |
| 16 | Octane | 9 | 8 | 17 | 53% |
| 21 | RedwoodSDK | 6 | 7 | 13 | 41% |
| 21 | Marko | 4 | 9 | 13 | 41% |
| 21 | Mastro | 5 | 8 | 13 | 41% |
| 24 | Remix 3 | 8 | 4 | 12 | 38% |
| 25 | Blood Web | 6 | 4 | 10 | 31% |
| 26 | Fresh | 2 | 7 | 9 | 28% |
| 27 | Ember | 2 | 3 | 5 | 16% |
| 28 | Lastro | 0 | 0 | 0 | 0% |

Treat this as a rough capability count. It does not predict performance.

## Versions checked

The versions below come from npm and from each port's `package.json` in the port repositories linked from the [README](./README.md). Capability was checked against the vendor docs for these versions.

| Framework | Version checked | Notes |
| --- | --- | --- |
| Next | `next` 16.5.0 (npm latest when deployed, 16.5.1 on 2026-12-09; Cloudflare deploys stay on 16.4.6 until OpenNext supports 16.5) | `optimized` branch: Cache Components, `inlineCss`, `reactCompiler`, `partialPrefetching`, `ensureStatic = 'shell'` (`main` is the baseline with these off) |
| Nuxt | `nuxt` ^4.7.0 on `optimized`, compatibilityVersion 5 | `optimized` branch (`main` is `nuxt` ^4.5.2); `features.inlineStyles`; Nitro cache on Vercel runtime cache, Netlify Blobs and Cloudflare KV; `routeRules`; `@nuxt/fonts` |
| SvelteKit | `@sveltejs/kit` ^3.4.1, Vite ^8.1.5 | `optimized` branch; Vercel ISR adapter; Unpic + IPX; Fontsource with a `resolve` font preload |
| TanStack Start (React) | `@tanstack/react-start` 1.169.7 (pinned), Vite ^8.0.0 | `?inline` CSS; Unpic; own catalog cache; route `headers()`; Fontsource + `head()` preload |
| TanStack Start (Solid) | `@tanstack/solid-start` 2.0.0-rc.12, Vite ^8.0.0 | `?inline` CSS; hand-written `@font-face`; own catalog cache; route `headers()` |
| Pracht | `@pracht/core` 1.0.1 (npm latest), `@pracht/image` 0.6.1, Vite ^8.3.2 | `inlineCss`, `@pracht/image`, ISG, streamed SSR on `/`, `loaderCache`, prefetch; `defineFont()` |
| Waku | `waku` 1.0.0-rc.5 (npm `latest` is 1.0.0-rc.6 on 2026-12-09; no stable 1.0 yet), `waku-cache` 0.0.2 | `optimized` branch; `waku-cache`; React `preload()` for Geist; no CSS inline or images |
| SolidStart | Not `@solidjs/start`: `solid-js` ^2.0.4, `@solidjs/router` ^2.0.1, Nitro 3.0.260903-beta (npm latest 3.0.261103-rc) via `@solidjs/vite-plugin` ^3.0.1 | `optimized` branch: `?inline` CSS; Fontsource + woff2 preload; `@solidjs/image` with Nitro host image config; `FastLink` preload helper; Nitro `isr` route rules |
| Ember | `ember-source` ~7.4.1 (latest 7.4.2 on 2026-12-09; the linked /release guides are v7.3), `vite-ember-ssr` ^0.4.1 (latest 0.7.0) | Embroider/Vite + `vite-ember-ssr`, not FastBoot |

## Lower-confidence claims

- Social images, generic renderers: `satori`, `@vercel/og` and Takumi work in any framework that can return a `Response`, so by the general 🧪 third-party rule nearly every 🔧 column could be read as 🧪. This row counts a generic renderer only where the framework's own docs name it in a recipe (Waku, Qwik City, RedwoodSDK); read the other way, each 🔧 column in the row gains 1 point.
- TanStack Start social images 🔧: the community `@vahlcode/og` 0.1.6 (Satori, `createOgRoute`, React only, first released 2026-02) targets TanStack Start but is too new and little-used to credit; counted, the React column would gain 1 point.
- TanStack Start JSON-LD 🔧: `@tanstack/react-router` and `@tanstack/solid-router` ship a typed `meta` entry `{ 'script:ld+json': object }` that serializes and escapes the object, but it appears only in the package source, not in the TanStack docs, which show the `JSON.stringify` recipe. Counted as documented, both columns would be ✅ (+2).
- Void social images ✅: `void/image` first shipped in `void` 1.13.0 on 2026-12-03, after the 1.12.2 the Void columns were otherwise checked at. The docs carry no experimental flag; read as too new to be stable, the four cells would be 🧪 (-1 each).
- Astro and Mastro social images: `astro-og-canvas` and `@mastrojs/og-image` draw text on a canvas and do not render arbitrary markup. They are credited because they produce a per-route image from route data.
- Vinext social images ✅ rests on the README and the listed e2e suites; prerendered output and `metadataBase` handling were not checked.
- Nuxt JSON-LD 🧪: bundled Unhead serializes and escapes an object passed as a script's `textContent`, which would arguably meet the ✅ bar, but nuxt.com does not document it; the cell credits `nuxt-schema-org` instead.
- Octane JSON-LD ✅: `@octanejs/seo` is 0.0.69 and documented only in the repo README; nothing flags it experimental beyond Octane's own beta status.
- TanStack Start (Solid)'s `<Hydrate>` guide has prose copied from the React variant, and its runtime behavior was not confirmed by building the Solid port.
- TanStack Start (Solid) has no ISR guide; its caching label leans on the React ISR guide and the static-prerendering docs.
- The 🧪 third-party labels for the TanStack ports' fonts, images, and analysis, and the 🔧 label for scripts, mean that the docs make no first-party mention. All of these can still be added by hand. The TanStack production checklist tells readers to inspect fonts, images, and third-party scripts and names no primitive for any of them.
- TanStack Start and SolidStart multi-host deployment (🧪): Nitro is a separate project and the Cloudflare and Netlify Vite plugins are host-maintained, although the TanStack hosting guide and the Solid deployment docs present them as the official setups. Scored ✅ on that basis, as before this revision, each of the three columns would gain 1 point.
- The TanStack Start (Solid) doc links are the `latest` guides, which describe the v1 line (npm `latest` 1.170.1 on 2026-12-09, Solid 1, `vite-plugin-solid`); the port runs `@tanstack/solid-start` 2.0.0-rc.12 on Solid 2 with `@solidjs/vite-plugin`, and tanstack.com publishes no separate v2 docs. The cited APIs (`Hydrate`, `server.build.inlineCss`, route `ssr` and `headers`, `defaultPreload`) were confirmed present in the 2.0.0-rc.8 packages, but the guides may not describe that line exactly.
- Waku scripts (🔧): the linked migration page does not mention third-party scripts; the label rests on no primitive being documented there.
- Ember's 🔧 cells (CSS, scripts) and 🧪 third-party cells (fonts, images via the community `@responsive-image/ember`, analysis) rest on the absence of a first-party primitive. The Ember Vite guide covers build setup only. The guides' only CSS and asset material is a generic HTML/CSS/JavaScript primer and the tutorial's CSS-and-assets section (`app/styles/app.css`, `public/` for images and fonts). Embroider's [Analyzing Bundles](https://github.com/embroider-build/embroider/blob/main/docs/analyzing.md) page defers to Vite tooling. The older cli.emberjs.com asset-compilation page is deprecated and covers the classic pipeline, so it is not cited.
- Cells where the project owner's label differs from what the linked docs show (kept as given): SolidStart per-route render modes ✅ (an app-level Nitro prerender list plus Nitro `routeRules`; Nitro is not a Solid-team package and there is no per-route SSR/SPA switch); Next and Pracht art direction 🔧 (stable first-party `getImageProps()` helpers exist; scored 🔧 because neither ships a `<picture>`-emitting component); Waku data caching ✅ ([`waku-cache`](https://waku.gg/guides/explicit-caching) is a separate, still-evolving package, and the migration guide says to add caching explicitly); Ember data caching 🔧 (WarpDrive ships a first-party client request cache, [docs](https://warp-drive.io/guides/configuration/advanced)). In the Data/HTML caching row, ✅ is given where vendor docs describe build-time prerender or static output plus response cache headers, even with no framework data cache (SvelteKit, TanStack Start, React Router, Qwik City, Angular). SolidStart is 🧪 because its cache (Nitro `routeRules` and `defineCachedHandler`) comes from Nitro, which the Solid team does not maintain; counted as first-party, as the Solid docs present Nitro, it would gain 1 point. Marko and Fresh stay 🔧 because they document only a hand-set `Cache-Control` header (Marko's static adapter exports the whole app and does not cache a server-rendered one).
- Nuxt lazy hydration is on by default and documented without a warning on the components page, but its config key is `experimental.lazyHydration` on the [Experimental Features](https://nuxt.com/docs/4.x/guide/going-further/experimental-features) page; the islands cell is Experimental on that basis, as are experimental server components and `<NuxtIsland>`.
- Nuxt bundle analysis ✅: the [`nuxt analyze`](https://nuxt.com/docs/4.x/api/commands/analyze) page says "(experimental)", but a Nuxt maintainer clarified that the command is stable and only its CLI options are still in flux. Nuxt route prefetching ✅: `<NuxtLink>` prefetching is on by default and carries no experimental label; only the optional `experimental.prefetchPreloadTags` add-on is experimental.
- `@sveltejs/enhanced-img` is 1.0.1 on npm and the svelte.dev images page carries no experimental label, but the package README (npm and GitHub main) still says "This package is experimental. It uses pre-1.0 versioning"; the SvelteKit image-pipeline and `<picture>` cells (✅) treat that README text as stale. Read literally, both cells would be Experimental and SvelteKit's total would be 25 (78%).
- SolidStart image pipeline and `<picture>` (✅): `@solidjs/image` is a Solid-team package (GitHub solidjs/solid-image, npm) but is absent from docs.solidjs.com; the labels rest on the package README.
- Astro, React Router, Qwik City, Angular, Marko and Fresh have `main` and `optimized` ports but are not in the Lighthouse runs yet. Analog, Vike, RedwoodSDK and Remix 3 have ports built after their labels were set. Every label comes from vendor docs under the same rubric, and none comes from a port. Qwik and Astro rows were judged against the rubric as noted in their bullets.
- Marko multi-host deployment (✅): the Cloudflare adapter is announced as official on markojs.com (October 2026 newsletter) but is not yet on the adapters page; the Vercel adapter is a first-party package documented only on npm and in the marko-js/run repo, not on markojs.com.
- Marko data/HTML caching (🔧): if the app-wide `@marko/run-adapter-static` export were accepted as caching, the cell would be 1st-party and Marko's first-table score would be 6 (total 15, 47%).
- Qwik v2 (2.0.0-rc.5) differences are unverified; the Qwik labels use v1 docs. Qwik City 1.20.4 ships no Vercel Node/serverless adapter (`vercel-edge` only); a `cloudflare-workers` adapter is documented alongside `cloudflare-pages` and reuses the same adapter code.
- Fresh build-time prerender exists only as an open PR and is not credited.
- Fresh multi-host deployment (🔧) is a judgment from the documented hosts, as for Angular: Deno Deploy, `deno compile`, Docker and Cloudflare Workers (through Cloudflare's own `@cloudflare/vite-plugin`) are documented, but Node, Vercel and Netlify are not. Counting the Cloudflare page as third-party coverage would make this cell 🧪 and Fresh's second-table score 8.
- Angular multi-host portability (🔧) is a judgment: Node is first-party and Netlify and Cloudflare SSR are host-maintained, but no Vercel SSR path is documented, so the cell is scored like Fresh (partial host coverage). If three of four hosts were accepted as Experimental, Angular's total would be 21 (66%). Angular font optimization (🧪): `optimization.fonts.inline` is first-party but only inlines the Google/Adobe font CSS; if that counted as font optimization the cell would be 1st-party and Angular's total 21 (66%).
- Angular bundle analysis (🧪): the `--stats-json` flag, the build size summary and size budgets are first-party and stable; only the module-level viewer (esbuild's analyze page) is external. Pracht is scored ✅ for a first-party size report plus budgets, so if that standard is applied Angular's cell becomes ✅ and its total 21 (66%).
- React Router multi-host (🧪) is a judgment: Node, Cloudflare, and AWS adapters are maintained by the React Router team, while Vercel and Netlify are host-maintained; read literally, the rubric could give ✅.
- Marko Run is 0.x (0.11.21 on npm on 2026-12-09; 0.11.19 in the port), pre-1.0.
- Ember per-route render modes (🔧): community `vite-ember-ssr` can prerender a listed set of routes (`emberSsg({ routes })`), the same mechanism that earns React Router and SolidStart their ✅ when first-party. Credited as a community package it would be 🧪, giving Ember 6 (19%), still below every framework except Lastro.
- React Router naming: "v7" in older material is the same framework mode that docs now call v8 (npm latest 8.5.3 on 2026-12-09); the how-to pages give no minimum versions, but the [changelog](https://reactrouter.com/changelog) dates the `prerender` config to v7.0.0, unstable RSC Data Mode APIs to v7.7.0, and unstable RSC Framework Mode to v7.9.2.
- Angular incremental-hydration and route-level render-mode stability (stable since v20) comes from the [Angular roadmap](https://angular.dev/roadmap), not from the guides.
- Also flagged UNSOURCED inline and not affecting any label: Angular's default router preloading strategy (not stated on the fetched page), and the behavior of Astro's `security.csp` (unscored extra). A Vite `?inline` CSS import in Fresh was unsourced in the docs and is now covered by the port's feature test.
- Streaming SSR for Waku (✅): waku.gg has no streaming section. The label rests on the redirects and not-found guide, which describes behavior "inside a Suspense boundary after the shell has already been sent", and on React Server Components streaming by design.
- Streaming SSR for Qwik City (✅) is in-order streaming with deferred loaders. Out-of-order streaming exists only in the Qwik v2 release candidate's labs docs and is not credited. Astro is also in-order; both are ✅ because the row asks only that the shell is flushed before slow data.
- Streaming SSR for Angular, Fresh, and Ember (🔧) rests on the SSR docs describing no streamed page render. Angular's guide and Fresh's docs never say that streaming is unsupported.
- Early Hints / preload headers for Next (✅): the `reactMaxHeadersLength` page says React emits preload headers "during prerendering" and that Next adds them to the response. It does not say whether fully dynamic responses get them, and Next documents no 103 of its own. Read as experimental-grade coverage the cell would be Experimental and Next's total 26 (81%).
- Early Hints / preload headers for SvelteKit and Pracht (✅): both add preload `Link` headers for built assets; only Pracht's Node adapter and Nuxt's experimental flag write a 103 from the framework. If the row required the framework to send the 103 on every host, SvelteKit would be Manual and Pracht would keep ✅ on Node only.
- Early Hints / preload headers 🔧 cells (SolidStart, Waku, Ember, Astro, React Router, Qwik City, Angular, Marko, Fresh, Analog, RedwoodSDK, Remix 3) rest on the absence of a documented primitive. Cloudflare's Early Hints feature converts a cached `Link` header into a 103 on any framework; it is a host building block that still needs the app to set the header, so it is not credited as 🧪 third-party.
- Service worker 🧪 third-party cells follow one rule: a framework-specific community package earns the credit (Serwist for Next, `@vite-pwa/nuxt`, `@vite-pwa/astro`), and the generic `vite-plugin-pwa` does not, because an SSR app still wires the navigation fallback by hand. Under a looser rule every Vite-based column (SolidStart, TanStack Start, Pracht, Waku, React Router, Marko, Fresh, Analog, Vike, RedwoodSDK) would be Experimental and gain 1 point. Remix 3 has no Vite build.
- Service worker for Qwik City (🧪 experimental): `@qwikdev/pwa` is published by the QwikDev org but is 0.0.4, was last published on 2024-02-26, and is not in the qwik.dev docs. If it is not accepted the cell is Manual and Qwik City's total 24 (75%).
- Service worker for Ember (🔧): `ember-service-worker` 9.0.1 (2020) targets the classic Ember CLI pipeline. Counted as a community package the cell would be Experimental and Ember's total 6 (19%). Service worker for React Router (🔧): `@vite-pwa/remix` targets Remix and was not confirmed against React Router v8.
- Links for the three rows added on 2026-11-25 (streaming SSR, Early Hints / preload headers, service worker / offline support) were checked on that date. The ports were not changed for these rows, so none of the new snippets comes from a port. The Analog, Vike, RedwoodSDK and Remix 3 cells for these rows were read from the vendor docs on 2026-11-26.
- CSS code splitting (added 2026-11-30) scores what the framework does with CSS imported from a route or component. The Books ports keep their CSS in one Tailwind stylesheet, so no port shows a split and no CSS code splitting snippet comes from a port. Links were checked on 2026-11-30.
- CSS code splitting ✅ cells whose docs do not describe the split: SolidStart, Waku, React Router, Marko, Fresh, Vike, Analog and the four Void columns. Each was checked in a scratch copy of the port with one stylesheet imported per route (for Void, in the port's existing build manifest): the build emitted a stylesheet per route and the server HTML linked only the matched route's. Nuxt's docs describe component styles but not the per-page selection, which was also seen in a scratch build. These builds are not in any repo.
- CSS code splitting ✅ for Qwik City, Angular, Analog, Remix 3 and Nuxt follows the project owner's rule that lazy per-component styles count as first-party splitting. Qwik City splits only through `useStyles$()` / `useStylesScoped$()` (its Vite plugin turns `build.cssCodeSplit` off, so plain imports merge into one stylesheet), and Remix 3 only through the `css()` mixin. If the row required splitting of plain stylesheet imports, both cells would be Manual and the totals 23 (72%) for Qwik City and 10 (31%) for Remix 3.
- CSS code splitting for Next (✅): the `cssChunking` option is under `experimental`, but splitting is the default behavior and the option only tunes how chunks merge. Scored on the flag's status the cell would be Experimental and Next's total 26 (81%).
- CSS code splitting for Ember (🔧): in a scratch build, turning on route splitting moved route JavaScript into lazy chunks but left one `app.css`, and it broke the port's `vite-ember-ssr` render. CSS code splitting for RedwoodSDK (🔧): in a scratch build on `rwsdk` 1.7.5, client-component CSS was linked on every page and a server-component CSS import was missing from the output; neither behavior is documented.
- Next `worker` strategy and Bun adapter status are taken from the linked docs as of this edit; Cloudflare/Netlify verified adapters are described there as in progress.
- The linked Pracht docs are unversioned, so they describe the current release (1.0.1, which the port runs). Several ports pin pre-release builds: Waku (1.0.0-rc.5; rc.6 is the newest release on 2026-12-09), TanStack Start Solid (2.0.0-rc.12), and the SolidStart pieces (Nitro 3 beta). `@tanstack/react-start` itself is on stable 1.170.x on 2026-12-09 (the React port pins 1.169.7), but both TanStack ports use a Nitro 3 beta. Vendor docs can change week to week.
- SolidStart is not `@solidjs/start` here: Solid 2 (the port uses `solid-js` ^2.0.4; 2.0.5 is npm `latest` on 2026-12-09) in `@solidjs/vite-plugin` start mode plus Nitro 3 beta. SolidStart v2 itself is stable on Solid 1 and its docs are at v1.solidjs.com. The doc links in this file are references and do not describe this port's build. Links to v1.solidjs.com describe released SolidStart v2 / Solid Router v1; links to docs.solidjs.com describe Solid 2 start mode.
- These have no inline example (unsourced) because no repo file or linked doc page supplied one: CSS inlining for Waku and Ember; images for Waku and Ember; prefetching for Ember; islands for SolidStart and Ember; Next islands (prose only; the flag snippet is under islands); Next and Ember per-route render modes; `<picture>` for SolidStart, TanStack Start (React and Solid), Pracht, Waku, and Ember; TanStack Start (React) and Pracht reactivity; CSS code splitting for SolidStart, Waku, and Ember; bundle analysis for SvelteKit, SolidStart, TanStack Start, Waku, and Ember; third-party scripts for SvelteKit, SolidStart, Waku, and Ember; multi-host deployment for Ember; streaming SSR for Waku and Ember; Early Hints / preload headers for Waku and Ember; service workers for SolidStart, TanStack Start (React and Solid), Pracht, Waku, and Ember. The TanStack Start (Solid) streaming and Early Hints entries, and its caching, prefetching, scripts, and deployment entries reuse the React snippet instead of repeating it, and its reactivity entry reuses the SolidStart one.
- None of the Analog, Vike, RedwoodSDK or Remix 3 labels was tried in a build: the Vike, Analog, RedwoodSDK and Remix 3 ports were built after their labels were set. Every label is read from the vendor docs at the version on the framework's **Version** line.
- Analog image pipeline, route prefetching, islands and reactivity (✅) rest on Angular-team packages (`NgOptimizedImage`, router preloading, incremental hydration, signals), following the rule that credits React Compiler to the React meta-frameworks. The Analog docs mention incremental hydration and signals but not `NgOptimizedImage` or `withPreloading`. If only Analog-team packages counted, the image and prefetching cells would be Experimental and Analog's total 17 (53%).
- Analog CSS inlining (🔧): the Analog docs list no critical-CSS option, and Angular CLI's `inlineCritical` belongs to the `angular.json` build that Analog replaces with Vite. Whether an Analog build can run that step was not confirmed.
- Vike data/HTML caching (✅) rests on stable build-time pre-rendering; `+headersResponse` is marked beta and ISR is Vercel-only through `vite-plugin-vercel`. Vike multi-host (🧪) follows the TanStack Start and React Router cells: the Cloudflare, Netlify and Vercel plugins are not `vike` packages, although the Vike docs present them as the standard setup. Scored ✅, Vike's total would be 19 (59%).
- Vike is 0.4.x and its React, Vue and Solid extensions are 0.x; the docs do not call the core experimental, so no cell is marked 🧪 for that.
- RedwoodSDK per-route render modes (✅) covers client-only and static-HTML route groups; there is no build-time prerender. RedwoodSDK image pipeline (🧪) names Cloudflare Images, which the RedwoodSDK docs do not mention. RedwoodSDK data/HTML caching (🔧) is scored like Fresh: only hand-set headers are documented.
- Remix 3 CSS inlining (✅) covers styles written with the `css(...)` mixin; a global stylesheet is still a linked file. If only whole-stylesheet inlining counted, the cell would be Manual and Remix 3's total 10 (31%).
- Remix 3 image pipeline (🧪): the transform pipeline, URL syntax and file cache are first-party, but the resize code is written by the app with Sharp. Counting the pipeline alone would make the cell ✅ and the total 13 (41%).
- Remix 3 reactivity, bundle analysis, render modes and multi-host (🔧) rest on the docs describing a different model (explicit `handle.update()`, unbundled modules, per-request rendering) or documenting no primitive. The Remix docs name Node, Bun, Deno and Cloudflare Workers; if that counted as partial host coverage the multi-host cell would be 🧪.
- Analog streaming SSR (🧪 experimental): the Analog page calls it experimental and opt-in. Counted as stable it would be 1st-party and Analog's total 20 (63%).
- Vike Early Hints (✅): Vike computes the asset list (`pageContext.httpResponse.earlyHints`), but the app's server writes the 103; Vike documents no preload `Link` response header. TanStack Start's `onEarlyHints` hook works the same way and is 🧪 only because it is marked experimental. If the row required the framework to send the 103 or the header itself, the cell would be Manual and Vike's total 16 (50%).
- Analog service worker (🔧): `@angular/service-worker` is an Angular-team package, but its asset manifest comes from the Angular CLI build, which Analog replaces with Vite, and the Analog docs do not cover it. Credited like Analog's other Angular-team cells, it would be 1st-party and Analog's total 21 (66%).
- Vinext labels come from the vinext README, vinext.dev and the 1.4.7 sources, and several were checked in the `vinext-books` builds. Where the README's API table and `vinext check` disagree, the newer `vinext check` data and the build win: the README table still says `next/font/google` is "runtime CDN loading" and `next/image` has "no build-time optimization/resizing", but the 1.4.7 build self-hosted the Geist fonts with preload links. Read from the README table alone, font optimization would be Experimental and Vinext's total 24 (75%).
- Vinext image pipeline (✅): resizing covers local images, and on Workers it needs the Cloudflare Images binding; remote images are optimized only when `@unpic/react` recognizes their CDN (the Books covers on `images.gr-assets.com` pass through unchanged). If only remote-image optimization counted, the cell would be Experimental and the total 24 (75%).
- Vinext CSS inlining (🧪) is scored on the flag, as Next's is. In a 1.4.7 Workers build the HTML still linked the stylesheet: only the Node `vinext start` server loads the inline-CSS manifest, and the function that would add it to other builds is never called. Scored on the Workers and Nitro output, the cell would be Manual and the total 24 (75%).
- Vinext multi-host (🧪) follows Next and Vike: Cloudflare is native and the other hosts use Nitro, which vinext documents but does not ship.
- Octane labels come from octanejs.dev, its `llms.txt` and the npm sources of `octane` 0.27.3, `@octanejs/app-core` 0.3.10, `@octanejs/vite-plugin` 0.7.2 and the two adapters, set before the `octane-books` port was built. Octane is beta, and its docs say APIs can still change.
- Octane CSS inlining and splitting (✅) cover scoped `<style>` blocks, which the streaming renderer sends inline next to the content that uses them, as Remix 3's `css()` mixin is scored. That this also holds in the production handler comes from `@octanejs/app-core` 0.3.10, where global and route CSS files are still linked (`<link rel="stylesheet">`). If only whole-stylesheet inlining counted, CSS inlining would be Manual and Octane's total 15 (47%).
- Octane data/HTML caching (✅) rests on the `octane/data` store: a client and per-request data cache with freshness, tags, SSR seeding and IndexedDB persistence, like Angular's HTTP transfer cache. It does not keep a server from querying the database on each request. The only HTML cache is the Vercel adapter's app-wide `isr` option, which is undocumented outside the adapter's types; Node and Cloudflare have none. If the row required a documented server-side or HTML cache, the cell would be Manual and the total 15 (47%).
- Octane in the `octane-books` port (0.27.3, vite-plugin 0.7.2): islands (🧪) worked as documented. `hydrate: 'islands'` with `<Hydrate>` cut the home page's JavaScript at phone width from about 481 KB to 79 KB. They came with limits the docs mention only in passing: a static shell may not use hooks or event handlers (the build rejects them), island props must be serializable (`SignalSerializationError` otherwise), islands do not inherit context, and each island renders inside a wrapper `<div>` that needs layout CSS. Multi-host (✅) held for Node, Cloudflare and Vercel; Netlify has no adapter, so the port writes a Functions v2 wrapper around the web-worker server bundle. That web-worker build (Cloudflare and Netlify) replaces a literal `process.env` with `{}`, so a server module has to read `globalThis.process.env`. The config file runs on the server too, so the host adapter is picked at build time with a Vite `define`. There is no client router, so navigation is full page loads, as the prefetching label (🧪) says.
- Octane route prefetching (🧪): the built-in app router does full page loads, so prefetching needs a client router binding such as `@octanejs/tanstack-router`. The bindings are published by the Octane team, but the preload behavior comes from the third-party router; credited as first-party, the cell would be 1st-party and the total 18 (56%).
- Octane islands (🧪 Experimental) follows the docs, which call `<Hydrate>` experimental. The `hydrate: 'islands'` route option is not marked experimental in its type comments, but it is not in the docs and it only activates `<Hydrate>` islands. Counted as stable, the cell would be 1st-party and the total 18 (56%).
- Octane multi-host (✅) is a judgment: first-party Cloudflare and Vercel adapters plus the default Node server cover three of the four hosts this repo targets, with no Netlify path. Only the Cloudflare adapter has a section on octanejs.dev; the Vercel adapter (npm 0.0.81) is covered in the repository's `docs/ssr.md` and the site's package list. Scored like Angular, which also misses a host, the cell would be Manual and the total 15 (47%).
- Several snippets are shortened (marked "omitted" or "abridged" in their captions) and some doc snippets are adapted from short quotes.

---

*Capability labels, versions, and setup links were checked against vendor docs and npm (JSR for Fresh); nothing in this document was measured.*
- Void streaming SSR (✅): the docs describe `defer()` ("The page renders immediately and receives the result when it is ready") and, for React only, say it "uses streaming SSR for the initial deferred shell". That Vue, Svelte and Solid also flush the HTML before deferred values resolve comes from the 1.12.2 source: `streamDeferredResponse()` in `void` writes the rendered HTML first, then one `<script>` per resolved group. Vue and Solid render that HTML with `renderToString` / `renderToStringAsync`, so a slow `await` outside `defer()` still holds the first byte.
- Void route prefetching (✅): the docs say prefetching "runs the destination's loader"; that it also imports the page and layout chunks (and adds `<link rel="prefetch" as="document">` for island pages) comes from `router.prefetch()` in `void/dist/pages/client.mjs`, not the docs. The default strategy is `false` (opt-in, not penalized).
- Void CSS inlining (🔧 for React, Vue and Solid) and Early Hints (🔧 for all four): confirmed in source; the asset-tag builder emits only `<link rel="stylesheet">` and `<link rel="modulepreload">` strings, and no `Link` header or 103 is written.
- Void data/HTML caching (✅) rests on ISR and deploy-time prerendering, which are Cloudflare-target features; on Node, Bun and Deno only build-time `output: "static"` and hand-set headers remain. Scored ✅ because the default target is Cloudflare and Void provisions the cache itself, not through a host plugin.
- Void multi-host (🔧) is a judgment that follows Remix 3 and Fresh: first-party Cloudflare plus Node, Bun and Deno servers, with no documented Vercel or Netlify path. If self-hosted Node/Bun/Deno plus Cloudflare counted as partial host coverage the cell would be Experimental and the React, Vue and Solid columns would total 18 (56%) and Void (Svelte) 20 (63%); if the four first-party runtime targets counted as "several hosts" it would be 1st-party and the totals 19 (59%) and 21 (66%).
- Void reactivity (✅) for `@void/react` assumes React Compiler can be enabled through the passed-through `@vitejs/plugin-react` options (`@void/react` depends on `@vitejs/plugin-react` ^6.3.0); the Void docs do not mention React Compiler, and this was not tried in a build. The Solid adapter peers on `solid-js` ^1.9 (Solid 1), not Solid 2.
- Void is scored as four columns (React, Vue, Svelte, Solid) because the adapter decides how a page streams, hydrates islands, reacts and inlines CSS; the Void-level rows (caching, early hints, render modes, multi-host, bundle analysis) are the same in every column. Only CSS inlining differs in label.
- Void is post-1.0 (1.12.2) and the docs mark none of the cited features experimental. The npm name `void` dates from 2014 with older unrelated 0.x releases; the 1.x line is VoidZero's (`repository` github.com/voidzero-dev/void, homepage void.cloud).
- Void labels come from void.cloud docs and the 1.12.2 package sources. Four Books apps (one per adapter: React, Vue, Svelte, Solid; `main` deployed to Cloudflare Workers only) then ran feature tests on a production build for 13 rows, and all passed with the approach the labels describe. Two results differ by adapter. React reactivity passed with `@preact/signals-react`; React Compiler was not tried. Svelte inlined CSS with `<svelte:options css="injected" />`, which is an option of the Svelte compiler and not of Void. It is scored 1st-party in the Void (Svelte) column, as Remix 3's `css()` mixin is, and stays Manual for the other adapters. The local apps did not test ISR or edge prerendering, which need the Cloudflare platform; caching passed with `routing.headers` `Cache-Control` on Node.
- Void React streaming (1.12.2): in the local React app, the production HTML for a `defer()` page held a React error for the aborted `VOID_DEFERRED_SHELL` boundary, with a stack trace that included absolute server file paths, and the deferred value arrived after `</html>`. The page still worked.
- Agentic and SEO rows (added 2026-11-30) are scored from vendor docs, official starters and npm, checked on that date; the ports were not changed for them. Judgment calls:
  - Third-party credit rests on community packages: Nuxt sitemap (`@nuxtjs/sitemap`, in the nuxt-modules org but community-maintained) and LLM-readable content (`nuxt-llms`); SvelteKit LLM-readable content (`vite-plugin-llms`); React Router sitemap and `robots.txt` (`@forge42/seo-tools`); Fresh `robots.txt` (`@elsoul/fresh-sitemap`); Ember per-route metadata (`ember-cli-head`).
  - Qwik City `robots.txt` (✅): the default starter ships `public/robots.txt`, but the file is empty.
  - 🧪 Skill (added 2026-12-02): every 🔧 cell was checked against the framework team's published agent skills. Only Pracht's `audit-seo` qualified (sitemap, `robots.txt`); its robots step says "recommend creating" and gives the file, which is counted. The other skills (Svelte, Solid, TanStack, React Router, Remix, Angular, Analog, Marko, Deno/Fresh, Vike, Void, Vinext, Octane) are coding guides or docs pointers and add none of the 🔧 features. Astro and Qwik publish no app-facing skills.
  - Marko per-route metadata (🔧): Marko Run's `+meta` files need the layout to render the tags. Marko no-JS forms (✅) rest on `Run.POST` handlers taking a native form post.
  - TanStack Start no-JS forms (✅) rest on one sentence in the server-functions guide; TanStack Start (Solid) agent skills were not checked against 2.0.0-rc.12.
  - Analog no-JS forms (🔧): `FormAction` posts with `fetch`. RedwoodSDK no-JS forms (🔧): a fix for native form posts is merged (commit afb41bdc) but not released. Remix 3 per-route metadata (✅) rests on the `Document` props example.
  - Coding-agent support: Qwik City's `@qwik.dev/mcp` is for the v2 release candidate only (🧪); Fresh's credit is Deno's agent skills, which cover Fresh (✅); Vinext's only skill is for migrating from Next (✅, but narrow); RedwoodSDK's rules install through the third-party `vibe-rules` CLI (🧪).
- Mastro labels come from mastrojs.github.io (docs, guide, Reactive Mastro pages and blog, read from the site's source repo) and the npm source of `@mastrojs/mastro` 0.9.2. Islands (✅) rests on the Reactive Mastro docs, which describe each custom element as an island; Mastro has no hydration step or island API of its own. Scored 🔧 for having no island API, Mastro's total would drop to 11 (34%).
- Mastro multi-host deployment (✅) is a judgment: there are official templates for Node.js, Bun and Cloudflare Workers, and a static build that any CDN can serve. Vercel and Netlify Functions need a hand-written wrapper around `app.createHandler()`. Scored 🔧, Mastro's total would be 11 (34%).
- Mastro in the `mastro-books` port (0.9.2): streaming (✅) worked as documented, in document order only. A slow region holds back everything after it, so the `optimized` branch sends a skeleton first, then the content plus a style that hides the skeleton. Multi-host (✅) needed a hand-written function entry for Vercel (`api/index.ts`) and Netlify (`netlify/functions/server.mts`). The port also lists its routes statically, because the dynamic imports in `.routes.ts` might not be traced. `asset()` fingerprinting does not work in serverless functions until the app imports `generatedAssets.json` itself and sets the map.
- Blood Web labels come from the Markdown docs and sources in the blood-web repository at commit `8c85c3e`, as no hosted docs were found. The whole framework is marked experimental; as with Octane (beta), labels describe each feature and no 🧪 is given for the framework's own status. If it were, each ✅ would be 🧪 and the total 6 (19%).
- Blood Web bundle analysis (✅) is a judgment that follows Pracht, whose per-route size report is 1st-party. Blood Web's report lists bytes per page and file, not the modules inside a `.wasm` file. Scored 🔧, its total would be 8 (25%).
- Blood Web multi-host (🔧) follows Void and Remix 3: static output for any host, a self-hosted server and a separate Cloudflare Worker API, with no documented Vercel or Netlify server path. Scored ✅ as Mastro is, its total would be 12 (38%).
- Blood Web image pipeline (🧪) rests on a host image CDN wired by hand, as for React Router, Marko and Ember; its docs do not mention one.
- Blood Web LLM-readable content (✅) covers sites built with the first-party `web.docs` package, not every blood-web site.
