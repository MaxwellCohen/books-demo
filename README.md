# Books Demo

The same Goodreads catalog app, ported across frameworks. This repo is the launch page for that comparison. Each app lives in its own GitHub repository with its own CI and deploys.

Vite-based ports ship **two** hosted versions on each provider:

- `main` — baseline app (pre cache / font optimizations)
- `optimized` — cache + self-hosted Geist fonts

`next-books` and `nuxt-books` use the same two branches:

- `next-books` — `main` is the baseline (Cache Components, Partial Prefetching, `inlineCss` and the React Compiler off). `optimized` is the tuned build with those turned on, and it holds the feature tests. The existing next-books deploys follow `main`, so they show the baseline after their next deploy. The `optimized` deploys are live on all three hosts; the Cloudflare worker deploys from a GitHub Actions workflow on pushes to `optimized`.
- `nuxt-books` — `main` is the baseline vibe port. `optimized` is [atinux/nuxt-books](https://github.com/atinux/nuxt-books) (payload prefetching + runtime cache) plus inlined CSS (`features.inlineStyles`) and a persistent Nitro cache on every host (Vercel runtime cache, Netlify Blobs, Cloudflare KV), deployed to Vercel, Netlify, and Cloudflare.

The six newer ports (Astro, React Router, Qwik City, Angular, Marko, Fresh) ship a `main` baseline and an `optimized` branch (cache + self-hosted fonts) on each provider. They are not part of the Lighthouse runs below yet.


| App          | Framework       | Source                                                                    | Branch                     | Vercel                                                                             | Netlify                                                                                  | Cloudflare                                                                                                     | Notes                                                                 |
| ------------ | --------------- | ------------------------------------------------------------------------- | -------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| next-books   | Next.js         | [MaxwellCohen/next-books](https://github.com/MaxwellCohen/next-books)     | `main`                     | [next-books-olive.vercel.app](https://next-books-olive.vercel.app)                 | [max-next-books.netlify.app](https://max-next-books.netlify.app)                         | [next-books.to-email-max.workers.dev](https://next-books.to-email-max.workers.dev)                             | baseline (Next's tuned options off)                 |
| next-books   | Next.js         | same                                                                      | `optimized`                | [next-books-optimized.vercel.app](https://next-books-optimized.vercel.app)         | [next-books-max-optimized.netlify.app](https://next-books-max-optimized.netlify.app)     | [next-books-optimized.to-email-max.workers.dev](https://next-books-optimized.to-email-max.workers.dev)         | fork from work by [aurorascharff](https://github.com/aurorascharff) |
| ember-books  | Ember           | [MaxwellCohen/ember-books](https://github.com/MaxwellCohen/ember-books)   | `main`                     | [ember-books.vercel.app](https://ember-books.vercel.app)                           | [ember-books.netlify.app](https://ember-books.netlify.app)                               | [ember-books.to-email-max.workers.dev](https://ember-books.to-email-max.workers.dev)                           | vibe port                                                             |
| ember-books  | Ember           | same                                                                      | `optimized`                | [ember-books-optimized.vercel.app](https://ember-books-optimized.vercel.app)       | [ember-books-max-optimized.netlify.app](https://ember-books-max-optimized.netlify.app)   | [ember-books-optimized.to-email-max.workers.dev](https://ember-books-optimized.to-email-max.workers.dev)       | cache + fonts                                                         |
| nuxt-books   | Nuxt            | [MaxwellCohen/nuxt-books](https://github.com/MaxwellCohen/nuxt-books)     | `main`                     | [nuxt-books-navy.vercel.app](https://nuxt-books-navy.vercel.app)                   | [nuxt-books.netlify.app](https://nuxt-books.netlify.app)                                 | [nuxt-books.to-email-max.workers.dev](https://nuxt-books.to-email-max.workers.dev)                             | vibe port                                                             |
| nuxt-books   | Nuxt            | [MaxwellCohen/nuxt-books](https://github.com/MaxwellCohen/nuxt-books)     | `optimized`                | [nuxt-books-optimized.vercel.app](https://nuxt-books-optimized.vercel.app)         | [nuxt-books-max-optimized.netlify.app](https://nuxt-books-max-optimized.netlify.app)     | [nuxt-books-optimized.to-email-max.workers.dev](https://nuxt-books-optimized.to-email-max.workers.dev)         | fork from work by [atinux](https://github.com/atinux) — thanks; + inlined CSS and persistent Nitro cache on Netlify and Cloudflare|
| solid-books   | SolidStart      | [MaxwellCohen/solid-books](https://github.com/MaxwellCohen/solid-books)   | `main`                     | [solid-books.vercel.app](https://solid-books.vercel.app)                           | [max-solid-books.netlify.app](https://max-solid-books.netlify.app)                       | [solid-books.to-email-max.workers.dev](https://solid-books.to-email-max.workers.dev)                           | fork from work by [brenelz](https://github.com/brenelz)               |
| solid-books   | SolidStart      | same                                                                      | `optimized`                | [solid-books-optimized.vercel.app](https://solid-books-optimized.vercel.app)       | [solid-books-max-optimized.netlify.app](https://solid-books-max-optimized.netlify.app)   | [solid-books-optimized.to-email-max.workers.dev](https://solid-books-optimized.to-email-max.workers.dev)       | cache + fonts                                                         |
| svelte-books  | SvelteKit       | [MaxwellCohen/svelte-books](https://github.com/MaxwellCohen/svelte-books) | `main`                     | [svelte-books.vercel.app](https://svelte-books.vercel.app)                         | [svelte-books.netlify.app](https://svelte-books.netlify.app)                             | [svelte-books.to-email-max.workers.dev](https://svelte-books.to-email-max.workers.dev)                         | vibe port                                                             |
| svelte-books  | SvelteKit       | same                                                                      | `optimized`                | [svelte-books-optimized.vercel.app](https://svelte-books-optimized.vercel.app)     | [svelte-books-max-optimized.netlify.app](https://svelte-books-max-optimized.netlify.app) | [svelte-books-optimized.to-email-max.workers.dev](https://svelte-books-optimized.to-email-max.workers.dev)     | cache + fonts                                                         |
| waku-books    | Waku            | [MaxwellCohen/waku-books](https://github.com/MaxwellCohen/waku-books)     | `main`                     | [waku-books.vercel.app](https://waku-books.vercel.app)                             | [waku-books.netlify.app](https://waku-books.netlify.app)                                 | [waku-books.to-email-max.workers.dev](https://waku-books.to-email-max.workers.dev)                             | vibe port                                                             |
| waku-books    | Waku            | same                                                                      | `optimized`                | [waku-books-optimized.vercel.app](https://waku-books-optimized.vercel.app)         | [waku-books-max-optimized.netlify.app](https://waku-books-max-optimized.netlify.app)     | [waku-books-optimized.to-email-max.workers.dev](https://waku-books-optimized.to-email-max.workers.dev)         | cache + fonts                                                         |
| pracht-books   | Pracht (Preact) | [MaxwellCohen/pracht-books](https://github.com/MaxwellCohen/pracht-books)   | `main`                     | [pracht-books.vercel.app](https://pracht-books.vercel.app)                           | [pracht-books.netlify.app](https://pracht-books.netlify.app)                               | [pracht-books.to-email-max.workers.dev](https://pracht-books.to-email-max.workers.dev)                           | vibe port                                                             |
| pracht-books   | Pracht (Preact) | same                                                                      | `optimized`                | [pracht-books-optimized.vercel.app](https://pracht-books-optimized.vercel.app)       | [pracht-books-max-optimized.netlify.app](https://pracht-books-max-optimized.netlify.app)   | [pracht-books-optimized.to-email-max.workers.dev](https://pracht-books-optimized.to-email-max.workers.dev)       | cache + fonts                                                         |
| tanstack-books | TanStack Start  | [MaxwellCohen/tanstack-books](https://github.com/MaxwellCohen/tanstack-books) | `main`                  | [tanstack-books.vercel.app](https://tanstack-books.vercel.app)                       | [tanstack-books.netlify.app](https://tanstack-books.netlify.app)                           | [tanstack-books.to-email-max.workers.dev](https://tanstack-books.to-email-max.workers.dev)                       | vibe port                                                             |
| tanstack-books | TanStack Start  | same                                                                      | `optimized`                | [tanstack-books-optimized.vercel.app](https://tanstack-books-optimized.vercel.app)   | [tanstack-books-max-optimized.netlify.app](https://tanstack-books-max-optimized.netlify.app)       | [tanstack-books-optimized.to-email-max.workers.dev](https://tanstack-books-optimized.to-email-max.workers.dev)   | cache + fonts                                                         |
| tanstack-solid-books | TanStack Start (Solid) | [MaxwellCohen/tanstack-solid-books](https://github.com/MaxwellCohen/tanstack-solid-books) | `main` | [tanstack-solid-books.vercel.app](https://tanstack-solid-books.vercel.app) | [tanstack-solid-books.netlify.app](https://tanstack-solid-books.netlify.app) | [tanstack-solid-books.to-email-max.workers.dev](https://tanstack-solid-books.to-email-max.workers.dev) | vibe port |
| tanstack-solid-books | TanStack Start (Solid) | same                                                                  | `optimized`            | [tanstack-solid-books-optimized.vercel.app](https://tanstack-solid-books-optimized.vercel.app) | [tanstack-solid-books-optimized.netlify.app](https://tanstack-solid-books-optimized.netlify.app) | [tanstack-solid-books-optimized.to-email-max.workers.dev](https://tanstack-solid-books-optimized.to-email-max.workers.dev) | cache + fonts |
| astro-books | Astro | [MaxwellCohen/astro-books](https://github.com/MaxwellCohen/astro-books) | `main` | [astro-books-eta.vercel.app](https://astro-books-eta.vercel.app) | [max-astro-books.netlify.app](https://max-astro-books.netlify.app) | [astro-books.to-email-max.workers.dev](https://astro-books.to-email-max.workers.dev) | vibe port |
| astro-books | Astro | same | `optimized` | [astro-books-optimized.vercel.app](https://astro-books-optimized.vercel.app) | [astro-books-max-optimized.netlify.app](https://astro-books-max-optimized.netlify.app) | [astro-books-optimized.to-email-max.workers.dev](https://astro-books-optimized.to-email-max.workers.dev) | cache + fonts |
| react-router-books | React Router | [MaxwellCohen/react-router-books](https://github.com/MaxwellCohen/react-router-books) | `main` | [react-router-books-tau.vercel.app](https://react-router-books-tau.vercel.app) | [react-router-books.netlify.app](https://react-router-books.netlify.app) | [react-router-books.to-email-max.workers.dev](https://react-router-books.to-email-max.workers.dev) | vibe port |
| react-router-books | React Router | same | `optimized` | [react-router-books-optimized.vercel.app](https://react-router-books-optimized.vercel.app) | [react-router-books-max-optimized.netlify.app](https://react-router-books-max-optimized.netlify.app) | [react-router-books-optimized.to-email-max.workers.dev](https://react-router-books-optimized.to-email-max.workers.dev) | cache + fonts |
| qwik-books | Qwik City | [MaxwellCohen/qwik-books](https://github.com/MaxwellCohen/qwik-books) | `main` | [qwik-books.vercel.app](https://qwik-books.vercel.app) | [qwik-books.netlify.app](https://qwik-books.netlify.app) | [qwik-books.to-email-max.workers.dev](https://qwik-books.to-email-max.workers.dev) | vibe port |
| qwik-books | Qwik City | same | `optimized` | [qwik-books-optimized-eight.vercel.app](https://qwik-books-optimized-eight.vercel.app) | [qwik-books-max-optimized.netlify.app](https://qwik-books-max-optimized.netlify.app) | [qwik-books-optimized.to-email-max.workers.dev](https://qwik-books-optimized.to-email-max.workers.dev) | cache + fonts |
| angular-books | Angular (SSR) | [MaxwellCohen/angular-books](https://github.com/MaxwellCohen/angular-books) | `main` | [angular-books-sigma.vercel.app](https://angular-books-sigma.vercel.app) | [max-angular-books.netlify.app](https://max-angular-books.netlify.app) | [angular-books.to-email-max.workers.dev](https://angular-books.to-email-max.workers.dev) | vibe port |
| angular-books | Angular (SSR) | same | `optimized` | [angular-books-optimized.vercel.app](https://angular-books-optimized.vercel.app) | [angular-books-max-optimized.netlify.app](https://angular-books-max-optimized.netlify.app) | [angular-books-optimized.to-email-max.workers.dev](https://angular-books-optimized.to-email-max.workers.dev) | cache + fonts |
| marko-books | Marko (Marko Run) | [MaxwellCohen/marko-books](https://github.com/MaxwellCohen/marko-books) | `main` | [marko-books.vercel.app](https://marko-books.vercel.app) | [marko-books.netlify.app](https://marko-books.netlify.app) | [marko-books.to-email-max.workers.dev](https://marko-books.to-email-max.workers.dev) | vibe port |
| marko-books | Marko (Marko Run) | same | `optimized` | [marko-books-optimized.vercel.app](https://marko-books-optimized.vercel.app) | [marko-books-max-optimized.netlify.app](https://marko-books-max-optimized.netlify.app) | [marko-books-optimized.to-email-max.workers.dev](https://marko-books-optimized.to-email-max.workers.dev) | cache + fonts |
| fresh-books | Fresh (Deno, Preact) | [MaxwellCohen/fresh-books](https://github.com/MaxwellCohen/fresh-books) | `main` | [fresh-books.vercel.app](https://fresh-books.vercel.app) | [fresh-books.netlify.app](https://fresh-books.netlify.app) | [fresh-books.to-email-max.workers.dev](https://fresh-books.to-email-max.workers.dev) | vibe port |
| fresh-books | Fresh (Deno, Preact) | same | `optimized` | [fresh-books-optimized-seven.vercel.app](https://fresh-books-optimized-seven.vercel.app) | [fresh-books-max-optimized.netlify.app](https://fresh-books-max-optimized.netlify.app) | [fresh-books-optimized.to-email-max.workers.dev](https://fresh-books-optimized.to-email-max.workers.dev) | cache + fonts |
| vike-books | Vike (vike-react) | [MaxwellCohen/vike-books](https://github.com/MaxwellCohen/vike-books) | `main` | [vike-books.vercel.app](https://vike-books.vercel.app) | [vike-books.netlify.app](https://vike-books.netlify.app) | [vike-books.to-email-max.workers.dev](https://vike-books.to-email-max.workers.dev) | baseline |
| vike-books | Vike (vike-react) | same | `optimized` | [vike-books-optimized.vercel.app](https://vike-books-optimized.vercel.app) | [vike-books-max-optimized.netlify.app](https://vike-books-max-optimized.netlify.app) | [vike-books-optimized.to-email-max.workers.dev](https://vike-books-optimized.to-email-max.workers.dev) | prefetch + cacheControl + Vercel ISR + fonts + data cache |
| analog-books | Analog (Angular) | [MaxwellCohen/analog-books](https://github.com/MaxwellCohen/analog-books) | `main` | [analog-books.vercel.app](https://analog-books.vercel.app) | [analog-books.netlify.app](https://analog-books.netlify.app) | [analog-books.to-email-max.workers.dev](https://analog-books.to-email-max.workers.dev) | baseline |
| analog-books | Analog (Angular) | same | `optimized` | [analog-books-optimized.vercel.app](https://analog-books-optimized.vercel.app) | [analog-books-max-optimized.netlify.app](https://analog-books-max-optimized.netlify.app) | [analog-books-optimized.to-email-max.workers.dev](https://analog-books-optimized.to-email-max.workers.dev) | Nitro route rules + cached functions + NgOptimizedImage + preloading + fonts |
| redwoodsdk-books | RedwoodSDK | [MaxwellCohen/redwoodsdk-books](https://github.com/MaxwellCohen/redwoodsdk-books) | `main` | [redwoodsdk-books.vercel.app](https://redwoodsdk-books.vercel.app) | [redwoodsdk-books.netlify.app](https://redwoodsdk-books.netlify.app) | [redwoodsdk-books.to-email-max.workers.dev](https://redwoodsdk-books.to-email-max.workers.dev) | baseline |
| redwoodsdk-books | RedwoodSDK | same | `optimized` | [redwoodsdk-books-optimized.vercel.app](https://redwoodsdk-books-optimized.vercel.app) | [redwoodsdk-books-max-optimized.netlify.app](https://redwoodsdk-books-max-optimized.netlify.app) | [redwoodsdk-books-optimized.to-email-max.workers.dev](https://redwoodsdk-books-optimized.to-email-max.workers.dev) | x-prefetch + fonts + catalog cache + cover preloads + asset headers |
| remix3-books | Remix 3 | [MaxwellCohen/remix3-books](https://github.com/MaxwellCohen/remix3-books) | `main` | [remix3-books.vercel.app](https://remix3-books.vercel.app) | [remix3-books.netlify.app](https://remix3-books.netlify.app) | [remix3-books.to-email-max.workers.dev](https://remix3-books.to-email-max.workers.dev) | baseline |
| remix3-books | Remix 3 | same | `optimized` | [remix3-books-optimized.vercel.app](https://remix3-books-optimized.vercel.app) | [remix3-books-max-optimized.netlify.app](https://remix3-books-max-optimized.netlify.app) | [remix3-books-optimized.to-email-max.workers.dev](https://remix3-books-optimized.to-email-max.workers.dev) | streamed frames + prefetch + fonts + catalog cache + cover preloads + asset headers |
| void-react-books | Void (React) | [MaxwellCohen/void-react-books](https://github.com/MaxwellCohen/void-react-books) | `main` | — | — | [void-react-books.to-email-max.workers.dev](https://void-react-books.to-email-max.workers.dev) | vibe port; `void deploy` from GitHub Actions |
| void-vue-books | Void (Vue) | [MaxwellCohen/void-vue-books](https://github.com/MaxwellCohen/void-vue-books) | `main` | — | — | [void-vue-books.to-email-max.workers.dev](https://void-vue-books.to-email-max.workers.dev) | vibe port; `void deploy` from GitHub Actions |
| void-svelte-books | Void (Svelte) | [MaxwellCohen/void-svelte-books](https://github.com/MaxwellCohen/void-svelte-books) | `main` | — | — | [void-svelte-books.to-email-max.workers.dev](https://void-svelte-books.to-email-max.workers.dev) | vibe port; `void deploy` from GitHub Actions |
| void-solid-books | Void (Solid) | [MaxwellCohen/void-solid-books](https://github.com/MaxwellCohen/void-solid-books) | `main` | — | — | [void-solid-books.to-email-max.workers.dev](https://void-solid-books.to-email-max.workers.dev) | vibe port; `void deploy` from GitHub Actions |
| vinext-books | vinext (Next.js API on Vite) | [MaxwellCohen/vinext-books](https://github.com/MaxwellCohen/vinext-books) | `main` | [vinext-books.vercel.app](https://vinext-books.vercel.app) | [vinext-books.netlify.app](https://vinext-books.netlify.app) | [vinext-books.to-email-max.workers.dev](https://vinext-books.to-email-max.workers.dev) | baseline; port of next-books, Nitro on Vercel and Netlify |
| vinext-books | vinext (Next.js API on Vite) | same | `optimized` | [vinext-books-optimized.vercel.app](https://vinext-books-optimized.vercel.app) | [vinext-books-max-optimized.netlify.app](https://vinext-books-max-optimized.netlify.app) | [vinext-books-optimized.to-email-max.workers.dev](https://vinext-books-optimized.to-email-max.workers.dev) | 'use cache' + React Compiler |
| octane-books | Octane | [MaxwellCohen/octane-books](https://github.com/MaxwellCohen/octane-books) | `main` | [octane-books.vercel.app](https://octane-books.vercel.app) | [octane-books.netlify.app](https://octane-books.netlify.app) | [octane-books.to-email-max.workers.dev](https://octane-books.to-email-max.workers.dev) | baseline; full hydration, Octane Data store, hand-written Netlify adapter |
| octane-books | Octane | same | `optimized` | [octane-books-optimized.vercel.app](https://octane-books-optimized.vercel.app) | [octane-books-max-optimized.netlify.app](https://octane-books-max-optimized.netlify.app) | [octane-books-optimized.to-email-max.workers.dev](https://octane-books-optimized.to-email-max.workers.dev) | islands + cache + fonts |
| mastro-books | Mastro | [MaxwellCohen/mastro-books](https://github.com/MaxwellCohen/mastro-books) | `main` | [mastro-books.vercel.app](https://mastro-books.vercel.app) | [mastro-books.netlify.app](https://mastro-books.netlify.app) | [mastro-books.to-email-max.workers.dev](https://mastro-books.to-email-max.workers.dev) | baseline; awaited queries, Google Fonts, hand-written Vercel/Netlify function wrappers |
| mastro-books | Mastro | same | `optimized` | [mastro-books-optimized.vercel.app](https://mastro-books-optimized.vercel.app) | [mastro-books-max-optimized.netlify.app](https://mastro-books-max-optimized.netlify.app) | [mastro-books-optimized.to-email-max.workers.dev](https://mastro-books-optimized.to-email-max.workers.dev) | streaming + fingerprinted assets + cache + fonts |

Void ([void.cloud](https://void.cloud)) has one Books app per UI adapter. Each deploys only its `main` branch, to Cloudflare Workers with `void deploy` (Void's default target), from a GitHub Actions workflow; there is no `optimized` branch and no Vercel or Netlify deploy. Each repo also has a `feature-tests` branch with Playwright tests run against a local production build.




## Deploys

Every port deploys from GitHub Actions on pushes to `main` and `optimized`: one workflow per host (`vercel-deploy.yml`, `netlify-deploy.yml`, `deploy-cloudflare.yml`). Each starts with a gate (`.github/scripts/deploy-gate.mjs`) that looks at the commits since that host's last successful run and skips the deploy when none of them need it. The Vercel and Netlify gates wait 10 minutes first, so a burst of pushes becomes one deploy. Netlify builds only from build hooks; plain git builds are cancelled by the `ignore` command in `netlify.toml`.

Commit-message markers pick which hosts deploy. Put them in the subject line or on a line of their own; a marker mentioned inside a sentence is ignored.

| Marker | Effect |
| --- | --- |
| `[skip deploy]` | no host deploys |
| `[skip vercel]`, `[skip netlify]`, `[skip cf]` | that host does not deploy (lists work: `[skip vercel, netlify]`) |
| `[only cf]` | only that host deploys (lists work: `[only cf, netlify]`) |
| `[skip ci]` | GitHub skips every workflow |

`cf` can also be written `cloudflare` or `workers`. Commits that change only docs, tests or feature-test specs never deploy. Running a workflow by hand (`workflow_dispatch`) always deploys. Every site serves a `robots.txt` that blocks crawlers.

## Lighthouse scores

Mobile Lighthouse scores from Unlighthouse’s [bulk PageSpeed](https://unlighthouse.dev/tools/bulk-pagespeed) tool. Spot-checked locally and against Google [PageSpeed Insights](https://pagespeed.web.dev/); the results match.

### What the optimizations do

Vite-based ports ship a baseline (`main`) and an `optimized` branch. The optimized builds make two changes:

1. **HTTP caching** for static assets and HTML where the host allows it — repeat visits and warm PageSpeed runs skip network round-trips for JS/CSS.
2. **Self-hosted Geist fonts** instead of a remote font CDN — the browser no longer waits on a third-party origin before text can paint.

Those two changes are the whole story. Layout stability (CLS) and main-thread work (TBT) were already fine on every port; the gains show up almost entirely in **FCP** and **LCP**.

### Impact (9/22/2026 run)

On baseline builds, frameworks cluster tightly: roughly **~2.5s FCP** and **~4.5–4.7s LCP**, with Perf scores in the mid-70s to low-80s. Host choice barely moves the needle — Vercel, Netlify, and Cloudflare land within a few points of each other.

After cache + fonts:

- **FCP** drops by about **1–1.5s** (typically into the green ~1.2–1.5s band).
- **LCP** improves by roughly **1–3s**, depending on the framework — enough to push several ports from red LCP into orange/green.
- **Perf** jumps from the 70s/low-80s into the **90s** for the strongest ports (Svelte 99, Solid/Waku/Nuxt 98 on Netlify).
- **Next** was measured on its tuned build (then on `main`, now the `optimized` branch), which ships with caching/fonts, so it sits in that same high band (~88–93 Perf, 0.9s FCP).

The win is not “framework X is faster.” Unoptimized, they look the same. Caching and local fonts remove shared waterfalls; once those are gone, framework and host differences show up as smaller LCP gaps rather than a 2-second FCP cliff.


| Framework | Build     | Avg Perf | Avg FCP (s) | Avg LCP (s) |
| --------- | --------- | -------- | ----------- | ----------- |
| Next      | cached    | 91       | 0.9         | 3.2         |
| Ember     | baseline  | 83       | 2.7         | 3.8         |
| Ember     | optimized | 90       | 1.6         | 3.1         |
| Nuxt      | baseline  | 78       | 2.6         | 4.6         |
| Nuxt      | optimized | 91       | 1.3         | 2.9         |
| Solid     | baseline  | 80       | 2.4         | 4.6         |
| Solid     | optimized | 92       | 1.4         | 2.7         |
| Svelte    | baseline  | 77       | 2.6         | 4.6         |
| Svelte    | optimized | 95       | 1.5         | 2.2         |
| Waku      | baseline  | 79       | 2.5         | 4.7         |
| Waku      | optimized | 96       | 1.4         | 2.4         |
| Pracht    | baseline  | 80       | 2.5         | 4.5         |
| Pracht    | optimized | 88       | 1.3         | 3.9         |




### CWV tests from 11/16/2026 (no vite caching)



#### next-books

![next-books Lighthouse scores](docs/next-books-lighthouse.png)

#### nuxt-books (streaming disabled)

![nuxt-books Lighthouse scores](docs/nuxt-books-lighthouse.png)

#### solid-books

![solid-books Lighthouse scores](docs/solid-books-lighthouse.png)

#### svelte-books

![svelte-books Lighthouse scores](docs/svelte-books-lighthouse.png)

#### waku-books

![waku-books Lighthouse scores](docs/waku-books-lighthouse.png)

#### pracht-books (streaming disabled)

![pracht-books Lighthouse scores](docs/pracht-books-lighthouse.png)

### CWV tests from 11/17/2026 with vite basic cache



#### next-books

![next-books Lighthouse scores](docs/next-books-lighthouse-basic-cache.png)

#### nuxt-books

![nuxt-books Lighthouse scores](docs/nuxt-books-lighthouse-basic-cache.png)

#### solid-books

![solid-books Lighthouse scores](docs/solid-books-lighthouse-basic-cache.png)

#### svelte-books

![svelte-books Lighthouse scores](docs/svelte-books-lighthouse-basic-cache.png)

#### waku-books

![waku-books Lighthouse scores](docs/waku-books-lighthouse-basic-cache.png)

#### pracht-books

![pracht-books Lighthouse scores](docs/pracht-books-lighthouse-basic-cache.png)

### CWV tests from 9/22/2026 with cache + fonts

Baseline (`main`) and optimized (`optimized`) deploys side-by-side on each host. Averages and takeaways are in the summary above.

#### next-books

![next-books Lighthouse scores](docs/next-books-lighthouse-optimized.png)

#### ember-books

![ember-books Lighthouse scores](docs/ember-books-lighthouse-optimized.png)

#### nuxt-books

![nuxt-books Lighthouse scores](docs/nuxt-books-lighthouse-optimized.png)

#### solid-books

![solid-books Lighthouse scores](docs/solid-books-lighthouse-optimized.png)

#### svelte-books

![svelte-books Lighthouse scores](docs/svelte-books-lighthouse-optimized.png)

#### waku-books

![waku-books Lighthouse scores](docs/waku-books-lighthouse-optimized.png)

#### pracht-books

![pracht-books Lighthouse scores](docs/pracht-books-lighthouse-optimized.png)

### CWV tests from 9/27/2026 — nuxt-books

Baseline and optimized deploys on Vercel, Netlify, and Cloudflare.

![nuxt-books Lighthouse scores](docs/nuxt-books-lighthouse-2026-09-27.png)
