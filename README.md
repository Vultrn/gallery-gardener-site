# Gallery Gardener — listing pages

The two public URLs App Store Connect requires, plus a landing page so the repository root is not a
404 and an overview page that explains the app. Static HTML and one stylesheet: no build step, no
dependencies, no fonts to fetch.

| File | Used as |
| --- | --- |
| `privacy.html` | **Privacy Policy URL** — App Store Connect → App Information |
| `support.html` | **Support URL** — App Store Connect → the version page |
| `overview.html` | Who the app is for, and the seven-step tour. Linked from all three other pages |
| `index.html` | Landing page, so the bare repo URL resolves |
| `favicon.ico`, `img/icon-192.png`, `img/apple-touch-icon.png` | The browser-tab and home-screen icons, made from `Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png`. The first two carry iOS's rounded mask; the touch icon stays square because iOS masks it itself. `favicon.ico` sits at the root because some crawlers ask for it there without reading the page |
| `style.css` | The app's own palette, from `DesignSystem/Theme.swift`. Shared by every page |
| `img/` | The tour screenshots, the landing page's hero (`header.jpg`) and the link-preview image every page names in `og:image` (`share.jpg`). **Generated — see below** |
| `sync-screenshots.sh` | Builds `img/` from the App Store listing's captures and header art |

## Where this is published

Live since **2026-09-06** at [`Vultrn/gallery-gardener-site`](https://github.com/Vultrn/gallery-gardener-site),
a separate **public** repo, because Pages on a private repository requires a paid GitHub plan and
the app repo is private. Deployed from branch `main`, folder `/ (root)`, HTTPS enforced.

- Privacy Policy URL — <https://vultrn.github.io/gallery-gardener-site/privacy.html>
- Support URL — <https://vultrn.github.io/gallery-gardener-site/support.html>
- Overview — <https://vultrn.github.io/gallery-gardener-site/overview.html>
- Landing page — <https://vultrn.github.io/gallery-gardener-site/>

The app went live on **2026-11-04** at <https://apps.apple.com/us/app/gallery-gardener/id6809156824>. The landing page and the overview carry Apple's
**Download on the App Store** badge, `img/app-store-badge.svg`, downloaded from Apple and
unmodified, as Apple's guidelines require. Every page's footer links the store, and every page's
`apple-itunes-app` meta tag shows Safari's Smart App Banner on an iPhone. **The badge is the US/UK
English artwork**; a translated page would need that language's badge.

### This folder is the source. Changing a page is two steps

Nothing syncs the two repos. To update a page:

1. Edit it **here**, and commit it here.
2. Copy the changed files into a clone of `gallery-gardener-site` and push. Pages redeploys in
   about a minute. **`img/` counts as changed files** whenever the screenshots are re-synced.

Do both in the same sitting. A page edited only here is a promise the public copy is not making;
a page edited only there is a change this repo has no record of.

## Keeping it honest

Every claim on these pages is a claim about the app's behaviour, and
`Scripts/check-network.sh` guards developer networking and the narrow PhotoKit exception. **If the
app changes, these pages change with it** — especially the iCloud choice and the support page's
answer about working offline.


## The generated images

`img/` is generated. Do not hand-edit it; run `./sync-screenshots.sh` instead. Only `app-icon.png`
is left alone.

**The tour shows the App Store listing's library**, so the site and the store agree on what a
library looks like. Each slot names its sources in full, in order of preference, and the first that
exists wins:

| Source | What it holds |
| --- | --- |
| `docs/screenshots/listing-6.9/` | 6.9-inch captures for the listing: onboarding, Timeline with months marked Done |
| `docs/store-listing/frames/captures/` | The real-photo captures with their numbers repainted to the listing's library by `render.sh` |
| `docs/screenshots/app-store-6.5-real/` | Real-photo captures that needed no repainting: the completion screen and the card |
| `docs/screenshots/app-store-6.5/` | Placeholder swatches — the last-resort fallback in every row |

Each shot is resampled to 640px wide and written as JPEG, because the page draws them at 230pt and
a 1242px PNG of photographs is roughly ten times the bytes for nothing visible. `sips` does the work
and ships with macOS. The 6.9-inch captures are a hair taller, so their `<img>` height is 1390, not
1385; **re-sourcing a slot to a different device means checking that attribute.**

**The mapping is explicit, and it is the point of the script.** The sets number their files
differently — `09-` is the completion screen in one and the commit sheet in another — so matching
on filename silently puts the wrong picture under a caption. The `slots` table at the top of the
script names every source, and publishes it under a slot name (`5-commit.jpg`) that the HTML refers
to. **Re-numbering a capture set means editing that table, not the HTML.**

The same run builds `header.jpg` and `share.jpg` from the listing's header art,
`docs/store-listing/frames/out/header.png`. `share.jpg` is a centred 1200×630 crop, the size link
previews expect. **The `og:` tags use absolute URLs**, because a preview crawler resolves nothing,
so they name the live address and break if the site moves.

Pass `--base-only` to use only the placeholder set.

### If you re-shoot a screen, re-read its caption

The words beside each screenshot describe what is in that screenshot. Two of them had to change
when the real captures landed: the grid shot is the whole library rather than a screenshots set, and
there is no capture of Home offering **Resume**, so step 7 shows the Timeline and says so. Step 1
changed again on 2026-11-03, when the onboarding copy did. A new
capture of the same slot can quietly make its caption wrong.
