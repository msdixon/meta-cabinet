# Security notes — site/

## Open: findings with no safe fix yet — 2026-12-30

`npm audit` still reports 12 entries in `site/`. They all trace back to two
packages inside TinaCMS; the rest are parents listed because they depend on
these:

- **zod 3.x** (high) — [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5),
  memory exhaustion on oversized constrained collections. Fixed only in
  zod 4.6.6+; `tinacms@3.15.4` and `@tinacms/cli@4.0.7` still depend on
  zod 3. Astro's own copy (4.6.7) is not affected.
- **katex** (low) — [GHSA-238p-pmpm-9mq7](https://github.com/advisories/GHSA-238p-pmpm-9mq7),
  trust bypass that needs an existing prototype pollution. Reached through
  `tinacms → mermaid@11`, which resolves to katex 0.16.x; fixed after 0.18.1.

Both sit in the Tina CLI and `/admin` editor, not the public page. **Don't
force either with `overrides`** without testing `/admin`: they cross breaking
version lines that TinaCMS wasn't built against. **Don't run
`npm audit fix --force`**: it proposes downgrading to `tinacms@1.2.1` and
`@tinacms/cli@1.6.7`.

Re-check after each `tinacms` / `@tinacms/cli` bump.

## Why each override and pin exists

| Entry in `package.json` | Why | Remove when |
|---|---|---|
| `cookie` (direct dependency) | Astro's build imports cookie 2.x by name. Without this, npm can hoist Express's 0.7.x over it and break the build. | Astro no longer needs it hoisted |
| `domutils`, `css-what` | `astro → svgo@4.1.0 → css-select@6` pins vulnerable versions | svgo moves to `css-select ^7` |
| `postcss-selector-parser` | `@tinacms/cli → @tailwindcss/typography` pins 6.0.10 | typography moves to 6.1.6+ |
| `altair-express-middleware` | `@tinacms/cli` declares 7.x, which is vulnerable. The CLI no longer loads it. | the CLI drops it or moves to 8.5.8+ |

**Don't bring back a global `cookie` override.** react-router 7 needs cookie
1.x, and forcing 2.x on it makes `tinacms build` fail with
`No matching export ... for import "parse"`. Plain `astro build` doesn't catch
this, so run `build:cms`, which is what Vercel runs.

## Resolved: react-router — 2026-12-30

GHSA-wrjc-x8rr-h8h6 and GHSA-337j-9hxr-rhxg (open since 2026-09-01) closed
when TinaCMS moved to react-router 7 in the 3.15 line.

## Testing a Tina bump without credentials

- `npx tinacms build --local --skip-cloud-checks` bundles the admin UI and
  regenerates `tina/__generated__`. Don't commit the `cacheDir` path it writes
  into `client.ts`.
- `TINA_CLIENT_ID=placeholder TINA_TOKEN=placeholder npm run build:cms` runs
  the Vercel build command, but can't check login or cloud sync.
- `npm run dev`, then edit and save a room at `/admin/index.html`.
