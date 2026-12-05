# Octopus Control

> **No longer available.** Octopus Control closed after two years due to
> technical difficulties. [octopuscontrol.com](https://octopuscontrol.com) now
> only shows a closure notice. More about the person behind it and their
> current projects at [martinezharo.com](https://martinezharo.com).

Octopus Control was a Spanish e-commerce specialized in remote controls and
related accessories, built as a static Astro storefront that linked products to
Fewya for checkout.

## Current state

The site is a single static closure page (`src/components/Closure.astro`),
served at `/` and as the 404 page. `public/_redirects` sends the former
storefront URLs (products, legal pages, FAQ, contact, sitemap) to `/`.

The storefront pages were removed; they remain in the git history before the
closure commit. The catalog library (`src/lib/catalog`), its data, and its
tests are kept but no longer used by any page.

## Development

Requires Node.js and pnpm.

```sh
pnpm install
pnpm dev
pnpm build      # astro check, lint, static build
pnpm deploy     # build, then deploy dist/ to Cloudflare Pages
```

See [`CONTRIBUTING.md`](CONTRIBUTING.md) and the [MIT license](LICENSE).
