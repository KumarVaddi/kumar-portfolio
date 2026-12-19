# Kumar Vaddi · Portfolio

Personal portfolio site for Kumar Vaddi, Full Stack Developer (Node.js, Express, MongoDB, React).

A single static page (`index.html`) with no build step.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
npx serve .
```

## Deploy (Vercel)

Hosted on Vercel as a static site. `vercel.json` holds the config.

**From GitHub (recommended):** on vercel.com, choose *Add New → Project*, import `KumarVaddi/kumar-portfolio`, set *Framework Preset* to **Other**, leave the build command and output directory empty, and click *Deploy*. Every push to `main` redeploys automatically.

**From the CLI:**

```sh
npx vercel        # preview deploy
npx vercel --prod # production deploy
```
