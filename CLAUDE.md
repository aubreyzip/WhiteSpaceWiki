@AGENTS.md

# WhiteSpaceWiki

Single-page wiki for the Balatro mod [aubreyzip/WhiteSpace](https://github.com/aubreyzip/WhiteSpace). Next.js 16 (App Router, Cache Components), TypeScript, Tailwind CSS 4, Lucide.

Item data and artwork come from the mod repo at build/revalidate time. Don't hard-code them here; the one exception is `src/lib/base-values.ts` (see Description values).

README.md is a short introduction for users. Keep implementation detail in this file.

## Commands

```bash
npm run dev      # http://localhost:3000
npm run build    # fetches the mod repo, so it needs network access
npm run lint
```

There is no test suite.

Env vars (`.env.local`), all optional: `GITHUB_REPO` (default `aubreyzip/WhiteSpace`), `GITHUB_BRANCH` (default `main`), `GITHUB_TOKEN` (raises the GitHub API limit from 60 to 5000 requests/hour). The token is server-only: never give it a `NEXT_PUBLIC_` prefix or pass it to client code.

## Where things are

- `src/lib/categories.ts`: category registry (plain data, shared by server and client)
- `src/lib/github.ts`: all fetching, caching and mapping; `getCatalog()` is the entry point
- `src/lib/lua.ts`: read-only Lua table reader
- `src/lib/loc-vars.ts`, `src/lib/base-values.ts`: starting values for description variables
- `src/lib/gallery.ts`, `src/lib/rarity.ts`: search, sort options, Joker rarity order
- `src/types/content.ts`: item types, `Catalog`, and the `ContentManifest` schema
- `src/components/CardMeta.tsx`: the only category-specific part of a card

## Sync pipeline (`getCatalog`)

1. List files with one GitHub tree API call. If that fails for any reason except a 404 (rate limit, other HTTP error, unreachable), use jsDelivr's mirror.
2. Read mod info from `WhiteSpace.json`, including the key `prefix` (falls back to `aws`).
3. Per category: use the manifest (`wiki/<category>.json`) if it exists, instead of the Lua files. Otherwise read every Lua file in the category's folder and extract literal fields from each `SMODS.Joker({...})` / `SMODS.Voucher({...})`. A file may define several items.
4. Text: `localization/en-us.lua` at `descriptions.<locSet>.<keyPrefix>_<prefix>_<key>` wins over the item's own text (`loc_txt` or manifest `text`).
5. Art: look up `atlas` (mod prefix stripped) in `src/atlases.lua`, take the PNG from `assets/2x/`, and crop the cell at `pos`. `px`/`py` default to 71 × 95 and are doubled for the 2x sheets. Sheet size is read from the PNG header.
6. Without resolvable art, show the category's `fallbackArt` cell of `public/images/placeholder.png`.

Caching: everything runs in one `"use cache"` function with `cacheLife("hours")`, so normal traffic costs about one GitHub API request per hour. Raw downloads from `raw.githubusercontent.com` don't count against the API limit. Don't add per-item API calls.

Failures: categories load independently. If one fails, the others still render, its section shows the error, and the result uses `cacheLife("minutes")` so it retries soon. If the repo can't be listed, the error page is shown. Non-fatal problems go in `warnings`, shown as sync notes at the bottom of the home page.

## Lua reading

Never execute Lua. `lua.ts` keeps only literal strings, numbers, booleans and tables; functions and expressions are skipped (`cost = base + 1` is ignored). This is deliberate: gameplay logic in the mod can change without breaking the wiki.

## Description values (`#1#`, `#2#`, …)

The game fills these at runtime from `loc_vars`. The wiki shows starting values, resolved in this order:

1. `loc-vars.ts` evaluates `loc_vars` statically: `card.ability.extra.*`, locals, arithmetic, `math.*`, `SMODS.get_probability_vars`. A value is `dynamic` if it depends on a config field that the item's code reassigns.
2. `base-values.ts` lists values computed from live game state (money, deck contents, the copied Joker), by full key. They are hand-derived from the mod's code, so re-check an entry when that Joker's code changes.
3. Otherwise the value is `null`: a dashed **?** box plus a sync note.

A new "couldn't be determined" sync note usually means adding a `BASE_VALUES` entry or extending `loc-vars.ts`.

## Adding a category (e.g. Tarot cards)

1. Add an entry to `CATEGORIES` in `src/lib/categories.ts`.
2. Add its item type to `ContentItem` in `src/types/content.ts`.
3. Add a builder to `BUILDERS` in `src/lib/github.ts`, and list it in `sections` in `getCatalog`.
4. Add its metadata line to `src/components/CardMeta.tsx`.

TypeScript reports each missing step. The category button, search, sorting, empty states and card layout need no changes.

Search and the A–Z / Z–A sorts use only `name`, so they work for every category. A sort that fits only one category sets `category` in `SORT_OPTIONS` (`src/lib/gallery.ts`); the others don't offer it and fall back to A–Z.

## Manifest format

The mod repo can provide `wiki/jokers.json` or `wiki/vouchers.json`. A manifest replaces the Lua files for its whole category, so it must list every item. Entries go under the category's id:

```json
{
  "jokers": [
    {
      "key": "caffeine",
      "name": "Caffeine",
      "rarity": 2,
      "cost": 5,
      "atlas": "aws_caffeine",
      "pos": { "x": 0, "y": 0 },
      "text": ["{C:green}#1# in #2#{} chance to", "retrigger each played card"],
      "vars": [1, 3]
    }
  ]
}
```

- Only `key` and `name` are required; entries missing either are skipped with a sync note.
- `text` is used only when `localization/en-us.lua` has no text for the item.
- `vars` fills `#1#`, `#2#`, …. Use `{ "value": 1, "dynamic": true }` for a value that changes during a run.
- `rarity` is for Jokers (1 Common to 4 Legendary, or a custom string). Vouchers use `"requires": ["v_aws_oversupply"]` (full keys).
- A top-level `atlases` list (`[{ "key", "path", "px", "py" }]`) is used alongside `src/atlases.lua`.

The schema is the `ContentManifest` type in `src/types/content.ts`; `readManifestEntry` in `src/lib/github.ts` validates it. Keep this section in step with both.
