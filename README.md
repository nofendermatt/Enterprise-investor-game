# Empire Investor website

A lightweight GitHub Pages site for the **Empire Investor** iOS game — marketing, player guide, support, and legal pages. No framework or build step.

## Pages

| Page | File | Purpose |
|------|------|---------|
| Home | `index.html` | Marketing landing page with hero, features, and App Store CTA |
| How to Play | `how-to-play.html` | Game guide — tabs, objectives, investing, dividends, tips |
| Support | `support.html` | Contact email and FAQ |
| Privacy Policy | `privacy.html` | Data practices for App Store and in-app Settings link |
| Not found | `404.html` | Custom 404 page |

Shared styling lives in `styles.css`. Brand images are in `images/` (copied from the iOS project).

## Files

```text
.
├── index.html
├── how-to-play.html
├── support.html
├── privacy.html
├── 404.html
├── styles.css
├── images/
│   ├── app-icon.png      # App Store icon (1024×1024)
│   ├── hero-banner.png   # Marketing hero background
│   ├── splash.png        # Splash / phone showcase
│   └── promo-icon.png    # Callout icon
├── .nojekyll
└── README.md
```

### Image sources

Images are copied from the main iOS repo when updating the site:

```bash
# From stockexchange/ios/
cp EmpireInvestor/EmpireInvestor/Assets.xcassets/AppIcon.appiconset/1024.png \
   GithubPages/Enterprise-investor-game/images/app-icon.png
cp stort-bilde.png GithubPages/Enterprise-investor-game/images/hero-banner.png
cp splash.png GithubPages/Enterprise-investor-game/images/splash.png
cp ios-app.png GithubPages/Enterprise-investor-game/images/promo-icon.png
```

## Publish with GitHub Pages

1. Push all files to the root of the public repository (`Enterprise-investor-game` or your Pages repo).
2. On GitHub: **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` branch and `/ (root)`.
5. Click **Save** and wait for the site to build.

Default URL format:

```text
https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/
```

## App Store Connect URLs

Replace the placeholders with your live Pages URL (or custom domain):

```text
Marketing URL:
https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/

Support URL:
https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/support.html

Privacy Policy URL:
https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/privacy.html
```

The in-app Settings screen currently points to `https://empireinvestor.app/privacy` and `https://empireinvestor.app/terms`. Point that domain at these pages (or update `SettingsLinks` in `SettingsView.swift`) before App Store submission.

## Before publishing

- Confirm `post@fenne.com` is the correct support and privacy contact.
- Keep the privacy policy aligned with App Store privacy answers and actual app behavior.
- Document **Google AdMob** (rewarded + interstitial ads) and **Google UMP** consent — already described in `privacy.html`.
- Confirm local-only save data (SwiftData on device; no gameplay backend).
- In-app purchases are not wired yet — update the policy if that changes.
- Replace **Coming soon on the App Store** with a real App Store link in `index.html` when the app is live.
- Update the copyright line in page footers if the legal entity name differs.

## Privacy policy summary

`privacy.html` reflects the current app design:

- No user account required.
- Player name and progress stored locally on device.
- No developer-operated server receiving gameplay data.
- Optional Google AdMob ads (rewarded and return interstitial) with UMP consent where required.
- Apple would handle payment processing for any future in-app purchases.

This is not legal advice — have a lawyer review before launch if needed.

## Local preview

From this directory:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000/
http://localhost:8000/how-to-play.html
http://localhost:8000/support.html
http://localhost:8000/privacy.html
```

## Updating the App Store button

After the app is on the App Store, replace both **Coming soon** buttons in `index.html`:

```html
<span class="button button-primary">Coming soon on the App Store</span>
```

with:

```html
<a class="button button-primary"
   href="YOUR-APP-STORE-URL"
   rel="noopener">
  Download on the App Store
</a>
```
