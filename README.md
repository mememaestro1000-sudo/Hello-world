# Yash Srivastava — AI Creative Portfolio

Netlify-ready Next.js portfolio with the scroll-driven chrome portal experience.

## Run locally

1. Install Node.js 22.
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open `http://localhost:3000`.

## Deploy on Netlify

### Recommended: deploy through GitHub

1. Create a new GitHub repository and upload this folder.
2. In Netlify, select **Add new project → Import an existing project**.
3. Connect GitHub and select the repository.
4. Netlify will read `netlify.toml`; keep the build command as `npm run build` and publish directory as `.next`.
5. Select **Deploy**.

Every future push to GitHub will update the live website automatically.

### Manual upload

Netlify's basic drag-and-drop uploader expects already-built static files. This portfolio uses Next.js, so GitHub import or the Netlify CLI is the reliable method.

With the Netlify CLI installed, run:

```bash
npx netlify-cli deploy
npx netlify-cli deploy --prod
```

## Change the Netlify address

After deployment, open **Site configuration → Site details → Change site name**. You can also attach a custom domain later.
