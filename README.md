# akis-gizlilik

Privacy policy page for the game Akış, served with GitHub Pages. It is a static page with no build step.

## Before publishing

Replace `ILETISIM@ornek.com` in `index.html` with the real contact email. It appears 4 times: twice in the Turkish section and twice in the English one.

## Publishing

1. Create a **public** GitHub repository named `akis-gizlilik`. The free plan serves Pages only from public repositories.
2. Push this folder:
   ```
   git remote add origin https://github.com/emirhancopoglu/akis-gizlilik.git
   git push -u origin main
   ```
3. In the repository, open Settings > Pages. Under Source, choose "Deploy from a branch", then branch `main` and folder `/ (root)`. Save.
4. After 1–2 minutes the page is live at https://emirhancopoglu.github.io/akis-gizlilik/
5. Open it in a private window to check that it needs no login.

## Where the URL goes

- Play Console > App content > Privacy policy.
- Inside the game: a link on the settings screen (Play requires it there too).

## Files

- `index.html`: the policy, Turkish (`#tr`) and English (`#en`).
- `favicon.png`, `assets/icon.png`, `assets/apple-touch-icon.png`: the game icon (placeholder until the final art).
- `assets/fonts/PixelifySans_700Bold.ttf`: heading font, SIL Open Font License (`assets/fonts/OFL.txt`).
- `.nojekyll`: serves the files as they are, without Jekyll.

If the policy changes, update the effective date at the top of both sections.
