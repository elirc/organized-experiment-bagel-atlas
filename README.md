> Snapshot note: this repo is an organized snapshot of the code behind `elirc/g1` (Bagel Atlas). The code is identical except for one line: `elirc/g1` later added a city-existence guard to `createShopStore` in `src/lib/store.ts`, which is absent here. That repo's learning course lives in `astraupskill/`, which is not part of this snapshot. This README replaces the original `create-next-app` boilerplate (about 155 words) with a guide grounded in this code. Every claim below cites a file, and every **Check** can be run without `npm install`.

# Bagel Atlas

A critic-sourced bagel guide. Shops are scored from editorial mentions (publication tier times sentiment), not user reviews. An admin pastes research JSON, reviews the drafts, and publishes them. Public pages show only published shops.

## Getting started

```bash
npm install
npm run dev    # next dev, then open http://localhost:3000
```

The home page is `src/app/page.tsx`, not `app/page.tsx` as the generated README used to say. Set `ADMIN_SECRET` before using `/admin`. Every admin API route returns 500 `ADMIN_SECRET is not configured.` without it (`src/lib/admin-auth.ts:27-35`).

## What actually runs (and what does not)

- **Storage is one JSON file.** Every read and write goes through `src/lib/store.ts`, which reads and writes `local-data/store.json` relative to `process.cwd()` (`store.ts:76`, `87-97`). The committed file holds 6 cities, 29 shops (all published) and 58 source mentions.
- **`db/` and `drizzle/` are not used by `src/`.** No file under `src/` imports `db/`. The Drizzle/Neon schema (`db/schema.ts`) is where the intended constraints live, such as the unique `(cityId, slug)` index at `db/schema.ts:65`. However, `vercel.json` still runs `npm run db:migrate` before `next build`, so a Vercel build needs `DATABASE_URL` even though the running app never queries Postgres.
- **The Anthropic client is not used either.** `src/lib/anthropic.ts` and `getRequiredEnv` (`src/lib/env.ts`) have no callers in `src/`. "Research" is manual: `/admin/research` shows a prompt (`src/lib/manual-research-prompt.ts`) that you run in an outside assistant. You then paste the JSON it returns into the import form.
- `BAGEL_ATLAS_CODEX_PROMPT.md` describes the original Postgres-plus-AI design. Read it as intent, not as a description of this code.

## Feature traces

**Public shop page:** `GET /cities/new-york-city/<shop>`
1. `src/app/cities/[citySlug]/[shopSlug]/page.tsx:23` calls `getPublishedShop` (`src/lib/data.ts`).
2. `getPublishedShopStore` (`store.ts:179-197`) finds the city by slug, then the first shop that matches city, slug and `isPublished`. Otherwise it returns `null`, and the page calls `notFound()`.
3. `enrichShop` (`117-125`) attaches the city and the mentions, sorted newest-first, with undated mentions last (`99-115`).

**Admin edit:** `PATCH /api/admin/shops/:id`
1. `ensureAdminRequest` (`src/lib/admin-auth.ts:27-52`) accepts `Authorization: Bearer <secret>`, or Basic auth where the password part is used. The browser admin keeps the secret in `localStorage` and sends it as a Bearer token (`src/app/admin/_components/admin-secret.tsx:31-38`, `115-120`).
2. Zod validates the whole shop and its mentions (`src/app/api/admin/shops/[id]/route.ts:9-40`).
3. `updateShopByIdStore` (`store.ts:355-400`) recomputes `bagelScore` from the submitted mentions, regenerates the slug from the name, replaces **all** of the shop's mentions with fresh ids, and writes the whole file.

**Research import:** `POST /api/research`
1. The route validates `{ cityName, cityId, rawJson }` (`src/app/api/research/route.ts:7-11`). `cityName` is required but never used by the store.
2. `ingestManualResearchStore` (`store.ts:446-533`) parses the JSON against `researchResponseSchema` (`src/lib/research-schema.ts`). It then de-duplicates shops by slug, keeps at most 15 (`443`), and upserts by `(cityId, slug)`. Existing `isPublished`, `hours` and `instagram` values survive; everything else is replaced.

## Concept: the Bagel Score

`computeBagelScore` (`src/lib/scoring.ts`) groups mentions by tier and keeps only the best `TIER_CAPS[tier]` mentions per tier (major 2, local 3, blogger 4). Each kept mention adds `TIER_WEIGHTS[tier]` (20 / 12 / 6) times its sentiment multiplier (1, 0.8, 0.5, 0.3). The result is rounded and clamped to 0..100. The caps are what make 100 reachable and not exceedable: 2×20 + 3×12 + 4×6 = 100.

**Practice ladder.** Node 22 can run `scoring.ts` directly, because it has no imports:

```bash
node --experimental-strip-types --no-warnings --input-type=module -e "
import { computeBagelScore as s } from './src/lib/scoring.ts';
const m = (t, x) => ({ publicationTier: t, sentiment: x });
console.log(s([m('major','highly_praised'), m('major','highly_praised'), m('major','highly_praised')]));
console.log(s([m('major','mixed'), m('major','mixed'), m('major','highly_praised')]));
"
```

1. Goal: predict the first line before running it. **Check:** it prints `40`, because the third major mention is capped away.
2. Goal: explain why the second line is not 20 + 6 + 6. **Check:** it prints `26`, because the sort keeps the praised mention plus only *one* mixed mention.
3. Goal: find the smallest input that scores exactly 100. **Check:** nine `highly_praised` mentions (2 major, 3 local, 4 blogger) print `100`, and adding a tenth changes nothing.

## Verified review findings

Each finding was confirmed by reading this snapshot's code.

1. **No city check on shop create.** `createShopStore` (`store.ts:315-353`) stores any `cityId`, so a shop can point at a city that does not exist. It never appears publicly, and the admin list shows `city: null`. (The parent repo later added the guard.)
2. **Slugs are not unique.** Shop slugs come from the name with no collision check (`334`, `367`). Two "Good Shop"s in one city both get `good-shop`, the city page lists both, and both cards open the first one (`find` at `187-190`). `upsertCityStore` *updates* a city whose slug already exists, but the route still answers 201 (`src/app/api/admin/cities/route.ts:44`). `updateCityByIdStore` can also give two cities the same slug (`287`).
3. **Renaming a shop changes its public URL.** `updateShopByIdStore` re-slugs on every save (`367`), so old links return 404.
4. **Lost updates.** Every write is read-file, modify, write-file (`87-97`) with no lock. Two concurrent admin saves can both compute the same `nextId`, and the second write wins silently. The `writeFile` also overwrites the file in place, so a crash mid-write can leave invalid JSON that `readStore` cannot parse.
5. **Basic auth splits on every colon.** `decoded.split(":")` keeps only the second piece (`admin-auth.ts:17`), so a secret that contains `:` never matches over Basic auth. Bearer works.

**Check** for finding 1, with no install needed: `node -e "const s=require('./local-data/store.json'); console.log(s.shops.filter(x=>!s.cities.some(c=>c.id===x.cityId)).length)"` prints `0` on the committed data. Run it again after creating a shop with `cityId: 999` through the API, and it prints `1`.

## Debugging scenarios

- *A shop is published but its page 404s.* Check whether its slug changed in `local-data/store.json` after a rename (finding 3), or whether another shop in the same city has the same slug (finding 2).
- *All admin calls return 401.* The secret in browser `localStorage` (`admin-secret.tsx:31`) does not match `ADMIN_SECRET`. Clear it in the admin UI and re-enter it.
- *An import returns 400 with a long Zod message.* The pasted JSON failed `researchResponseSchema`. Common causes: `editorialSummary` under 40 characters, an empty `specialties` list, or `publishedAt` not in `YYYY-MM-DD` format (`research-schema.ts:8-30`).
