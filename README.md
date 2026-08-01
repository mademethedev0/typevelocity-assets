# typevelocity-assets

Public image assets for **[TypeVelocity](https://typevelocity-nu.vercel.app/)**.

This repo holds images only. The application code lives in a separate private repo.

## Why this exists

Images used to ship with the code deploy. That deploy rebuilds the repo from a
hand-maintained file list on every push, so any image missing from that list was
silently deleted — from GitHub, and therefore from the live site. It happened
twice, and went unnoticed for weeks both times.

Splitting images out means a code deploy can no longer delete them.

## How it's served

Files are served straight from this repo by [jsDelivr](https://www.jsdelivr.com/),
which requires a public repo — that's the only reason this one isn't private.

```
https://cdn.jsdelivr.net/gh/mademethedev0/typevelocity-assets@main/<path>
```

Mirror, used automatically as a fallback:

```
https://raw.githubusercontent.com/mademethedev0/typevelocity-assets/main/<path>
```

The site walks jsDelivr → raw.githubusercontent → same-origin, then falls back to
a styled placeholder. A missing image never renders as a broken-image icon.

## Don't edit this repo by hand

It's written by `assets.js` in the main project. `assets.json` there is the
source of truth.

```bash
node assets.js status     # what's local vs live on the CDN
node assets.js push       # upload local images here
node assets.js pull       # restore images to a machine that lost them
node assets.js recover    # mine the private repo's git history for lost images
node assets.js purge      # clear jsDelivr's edge cache after overwriting a file
```

## Caching

`@main` URLs are cached 12h at the CDN (`s-maxage=43200`) and 7 days in browsers
(`max-age=604800`). New filenames appear immediately. **Overwriting** an existing
filename serves stale bytes until that expires — run `node assets.js purge`, and
prefer a new filename when the image content genuinely changes.

## Contents

| Path | Used by |
|---|---|
| `og-image.png` | Open Graph / Twitter card for the site root |
| `blogs/assets/typevelocity-before-any-optimization-on-lighthouse-*.png` | [Lighthouse 100 devlog](https://typevelocity-nu.vercel.app/blogs/typevelocity-lighthouse-100-march-2026) |
| `blogs/assets/typevelocity-100-on-lighthouse-*.png` | [Lighthouse 100 devlog](https://typevelocity-nu.vercel.app/blogs/typevelocity-lighthouse-100-march-2026) |
| `blogs/assets/typevelocity-update-old-ui-*.png` | [Lives & ranks update](https://typevelocity-nu.vercel.app/blogs/typevelocity-update-lives-ranks-march-2026) |
| `blogs/assets/typevelocity-update-new-ui-*.png` | [Lives & ranks update](https://typevelocity-nu.vercel.app/blogs/typevelocity-update-lives-ranks-march-2026) |
| `blogs/assets/typevelocity-profile-implementation.png` | [Profile page devlog](https://typevelocity-nu.vercel.app/blogs/typevelocity-profile-page-devlog-march-2026) |
