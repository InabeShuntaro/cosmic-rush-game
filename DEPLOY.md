# Deploy guide

This project is a static web game (`index.html`), so deployment is simple.

## Fastest: Netlify Drop (no git needed)
1. Open [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop `index.html`
3. A public URL is created immediately

## GitHub Pages (auto deploy on push)
This repo already includes a Pages workflow:
- `.github/workflows/deploy-pages.yml`

Follow these commands from the project folder:

```bash
git init
git add .
git commit -m "Initial game"
git branch -M main
git remote add origin https://github.com/<YOUR_ID>/<YOUR_REPO>.git
git push -u origin main
```

Then in GitHub:
1. Open your repository
2. Go to `Settings` -> `Pages`
3. Under `Build and deployment`, set `Source` to `GitHub Actions`
4. Wait for workflow `Deploy static site to GitHub Pages` to pass
5. Your site will be available at:
   - `https://<YOUR_ID>.github.io/<YOUR_REPO>/`

## Update deploy
After code changes:

```bash
git add .
git commit -m "Update game"
git push
```

Pages redeploys automatically.
