# Tag — Marketing Site

Public GitHub Pages site for the Tag: Pet Journal & Records iOS app.

## What this is

Three static HTML files that serve as the app's public presence. Apple App Review requires a live, accessible privacy policy and support URL before approving any app submission. These URLs must be live before the first `git tag v1.0.0` build is submitted to App Store Connect.

## How to publish

1. Create a new **public** repository at https://github.com/new
   - Owner: `nalhamzy`
   - Repository name: `tag-web`
   - Visibility: Public
   - Do NOT initialise with a README (you will push these files directly)

2. From this folder, run:
   ```
   git init -b main
   git add .
   git commit -m "chore: initial marketing site for Tag"
   git remote add origin https://github.com/nalhamzy/tag-web.git
   git push -u origin main
   ```

3. Enable GitHub Pages:
   - Go to https://github.com/nalhamzy/tag-web/settings/pages
   - Source: Deploy from a branch
   - Branch: `main` / `/ (root)`
   - Click Save

4. Wait ~60 seconds for Pages to build, then verify:
   - https://nalhamzy.github.io/tag-web/
   - https://nalhamzy.github.io/tag-web/privacy.html
   - https://nalhamzy.github.io/tag-web/support.html

## URLs to paste into App Store Connect

| Field | URL |
|---|---|
| Privacy Policy URL | `https://nalhamzy.github.io/tag-web/privacy.html` |
| Support URL | `https://nalhamzy.github.io/tag-web/support.html` |
| Marketing URL | `https://nalhamzy.github.io/tag-web/` |

These URLs also go into `apps/tag/store/compliance.yaml` under the `urls:` block.

## CRITICAL — must be live before App Store submission

Apple Review will reject the submission if either URL returns a 404 or is not publicly accessible without a login. Do not submit the app until both URLs load correctly in a private browsing window.
