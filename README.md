# Life RPG (Vite + Capacitor)

## What was actually broken

The previous `www/`-only version had no build step, but `database.js` and
`permissions.js` used bare package imports:

```js
import { Preferences } from '@capacitor/preferences';
import { CapacitorSQLite, SQLiteConnection } from '@capacitor-community/sqlite';
```

A browser (or Android WebView) has no way to resolve `@capacitor/preferences`
to an actual file — that only works when a bundler rewrites it into a real
relative path (or inlines the code) at build time. With no bundler, that
import fails at parse time, `app.js` (which imports `database.js`) never
finishes loading, and the WebView never gets a working page to render —
consistent with the hard `ERR_CONNECTION_REFUSED` rather than a blank page
or 404.

The earlier `strings.xml` / `custom_url_scheme` fix was a real, separate bug
and worth keeping fixed, but it was never going to produce a working app on
its own while this import problem also existed.

## The fix

This project adds Vite as an actual build step:

- Source lives in `src/js/` and `src/css/`, referenced from `index.html`
  via `/src/...` paths.
- `npm run build` runs `vite build`, which resolves every `@capacitor/*`
  import against `node_modules` and bundles it into `dist/`.
- `capacitor.config.json`'s `webDir` now points at `dist`, not raw `www`/`src`.
- **No game logic changed.** `app.js`, `database.js`, `player.js`,
  `quests.js`, `permissions.js` are byte-identical to what you already had —
  verified with `diff` before packaging this. Only their location and how
  they get loaded changed.

## Setup

```bash
npm install
npm run build          # produces dist/ — do this before cap add/sync
npx cap add android
npx cap sync android
```

Confirm the build actually bundled the imports:

```bash
grep -r "@capacitor/preferences" dist/
```

This should find nothing in `dist/assets/*.js` as a literal import
statement — Vite will have inlined the package's real code instead. If you
still see a literal `import ... from '@capacitor/preferences'` string in the
built output, the build didn't run correctly and Capacitor would hit the
same failure as before.

Then also re-check the thing that broke last time:

```bash
cat android/app/src/main/res/values/strings.xml
```

`custom_url_scheme` should read `capacitor`. Since this is a clean
`cap add android` with no hand-edits, it should generate correctly.

## Build order matters

`npm run build` must run **before** `npx cap sync android`, every time you
change source — sync only copies whatever is currently sitting in `dist/`.
The `npm run sync` and `npm run android` scripts in `package.json` already
chain these in the right order for you.

## What I could not verify here

I don't have network access in this sandbox, so I could not run
`npm install` or `vite build` myself. What I did verify:
- Every `src/js/*.js` file passes `node --check` (no syntax errors).
- Every game-logic file is byte-identical to your previous version —
  diffed directly, not just eyeballed.
- `index.html`'s stylesheet/script paths were updated to match the new
  `src/` layout Vite expects.

Please run `npm install && npm run build` on your machine and tell me the
exact output/error if anything fails — especially the `grep` check above,
since that's the one that actually confirms the root-cause fix worked.
