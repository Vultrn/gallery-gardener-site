# Gallery Gardener — listing pages

The two public URLs App Store Connect requires, plus a small landing page so the repository root is
not a 404. Static HTML and one stylesheet: no build step, no dependencies, no fonts to fetch.

| File | Used as |
| --- | --- |
| `privacy.html` | **Privacy Policy URL** — App Store Connect → App Information |
| `support.html` | **Support URL** — App Store Connect → the version page |
| `index.html` | Landing page, so the bare repo URL resolves |
| `style.css` | The app's own palette, from `DesignSystem/Theme.swift` |

## Publishing on GitHub Pages

Pages on a **private** repository requires a paid GitHub plan, so this goes in its own public
repository rather than the app's private one.

1. Create a public repo, e.g. `gallery-gardener-site`.
2. Copy the contents of this folder into it and push.
3. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
4. Wait for the first deploy, then confirm both pages load over HTTPS.

The URLs are then:

- `https://<username>.github.io/gallery-gardener-site/privacy.html`
- `https://<username>.github.io/gallery-gardener-site/support.html`

Cloudflare Pages and Netlify work identically if a drag-and-drop is easier; both free tiers permit
commercial use. Vercel's free Hobby tier is non-commercial, and this app sells a one-time unlock.

## Keeping it honest

Every claim on these pages is a claim about the app's behaviour, and
`Scripts/check-network.sh` is what keeps the strongest one true. **If the app ever changes, these
change with it** — particularly the privacy policy's "no network connections" and the support
page's answer about working offline.
