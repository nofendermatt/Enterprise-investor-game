# Empire Investor website

A lightweight GitHub Pages website for the **Empire Investor** iOS game.

It includes:

- Marketing page
- Support page
- Privacy Policy
- Custom 404 page
- Responsive styling
- No framework or build step

## Files

```text
.
├── index.html
├── support.html
├── privacy.html
├── 404.html
├── styles.css
├── .nojekyll
└── README.md
```

## Publish with GitHub Pages

1. Add all files to the root of your public repository.
2. Open the repository on GitHub.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)`.
6. Click **Save**.
7. Wait for GitHub to publish the site.

The project URL normally has this format:

```text
https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/
```

## App Store Connect URLs

Replace the example username and repository name:

```text
Marketing URL:
https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/

Support URL:
https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/support.html

Privacy Policy URL:
https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/privacy.html
```

## Before publishing

Review these items:

- Confirm that `post@fenne.com` is the support email you want to publish.
- Confirm that the privacy policy matches the app's actual data practices.
- Name every advertising, analytics and crash-reporting SDK used by the app.
- Confirm whether progress is stored only on the device or also synced to a server/cloud service.
- Confirm whether the app contains in-app purchases.
- Update the copyright owner if it should show a company or another legal name.
- Replace “Coming soon” with an App Store link after the app is live.
- Keep the App Store privacy answers consistent with the published Privacy Policy.

## Important privacy note

The included privacy page is a starter based on the following assumptions:

- No user account is required.
- Player name and game progress are stored locally.
- The developer does not operate a server that receives gameplay data.
- Optional rewarded advertising may be present.
- Apple handles payment processing for any in-app purchases.

Edit the policy before publication if any assumption is incorrect. This template is not legal advice.

## Local preview

You can open `index.html` directly in a browser, or run a small local web server:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Updating the App Store button

After the app is published, replace:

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

Do this in `index.html`.
