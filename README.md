# Gallery Gardener — listing pages

The two public URLs App Store Connect requires, plus a small landing page so the repository root is
not a 404. Static HTML and one stylesheet: no build step, no dependencies, no fonts to fetch.

| File | Used as |
| --- | --- |
| `privacy.html` | **Privacy Policy URL** — App Store Connect → App Information |
| `support.html` | **Support URL** — App Store Connect → the version page |
| `index.html` | Landing page, so the bare repo URL resolves |
| `style.css` | The app's own palette, from `DesignSystem/Theme.swift` |

## Where this is published

Live since **2026-09-06** at [`Vultrn/gallery-gardener-site`](https://github.com/Vultrn/gallery-gardener-site),
a separate **public** repo, because Pages on a private repository requires a paid GitHub plan and
the app repo is private. Deployed from branch `main`, folder `/ (root)`, HTTPS enforced.

- Privacy Policy URL — <https://vultrn.github.io/gallery-gardener-site/privacy.html>
- Support URL — <https://vultrn.github.io/gallery-gardener-site/support.html>
- Landing page — <https://vultrn.github.io/gallery-gardener-site/>

### This folder is the source. Changing a page is two steps

Nothing syncs the two repos. To update a page:

1. Edit it **here**, and commit it here.
2. Copy the changed files into a clone of `gallery-gardener-site` and push. Pages redeploys in
   about a minute.

Do both in the same sitting. A page edited only here is a promise the public copy is not making;
a page edited only there is a change this repo has no record of.

## Keeping it honest

Every claim on these pages is a claim about the app's behaviour, and
`Scripts/check-network.sh` is what keeps the strongest one true. **If the app ever changes, these
change with it** — particularly the privacy policy's "no network connections" and the support
page's answer about working offline.
