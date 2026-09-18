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
| `style.css` | The app's own palette, from `DesignSystem/Theme.swift`. Shared by every page |
| `img/` | The screenshots `overview.html` draws. **Generated — see below** |
| `sync-screenshots.sh` | Builds `img/` from the App Store capture set |

## Where this is published

Live since **2026-09-06** at [`Vultrn/gallery-gardener-site`](https://github.com/Vultrn/gallery-gardener-site),
a separate **public** repo, because Pages on a private repository requires a paid GitHub plan and
the app repo is private. Deployed from branch `main`, folder `/ (root)`, HTTPS enforced.

- Privacy Policy URL — <https://vultrn.github.io/gallery-gardener-site/privacy.html>
- Support URL — <https://vultrn.github.io/gallery-gardener-site/support.html>
- Overview — <https://vultrn.github.io/gallery-gardener-site/overview.html>
- Landing page — <https://vultrn.github.io/gallery-gardener-site/>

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


## The overview page's screenshots

`img/` is generated. Do not hand-edit it; run `./sync-screenshots.sh` instead. It reads from two
capture sets and the first one wins:

| Source | What it holds |
| --- | --- |
| `docs/screenshots/app-store-6.5-real/` | Captures against a library of **real photographs** — preferred |
| `docs/screenshots/app-store-6.5/` | The same screens with placeholder swatches — fallback |

Each shot is resampled to 640px wide and written as JPEG, because the page draws them at 230pt and
a 1242px PNG of photographs is roughly ten times the bytes for nothing visible. `sips` does the work
and ships with macOS.

**The mapping is explicit, and it is the point of the script.** The two sets number their files
differently — `09-` is the completion screen in one and the commit sheet in the other — so matching
on filename silently puts the wrong picture under a caption. The `slots` table at the top of the
script names the source file in each set, and publishes it under a slot name (`5-commit.jpg`) that
the HTML refers to. **Re-numbering a capture set means editing that table, not the HTML.**

Pass `--base-only` to ignore the real set while it is mid-capture.

### If you re-shoot a screen, re-read its caption

The words beside each screenshot describe what is in that screenshot. Two of them had to change
when the real captures landed: the grid shot is the whole library rather than a screenshots set, and
there is no capture of Home offering **Resume**, so step 7 shows the Timeline and says so. A new
capture of the same slot can quietly make its caption wrong.
