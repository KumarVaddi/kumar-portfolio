# Kumar Vaddi · Portfolio

Personal portfolio site for Kumar Vaddi, Full Stack Developer (Node.js, Express, MongoDB, React).

A single static page (`index.html`) with no build step.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
npx serve .
```

## Deploy (Vercel)

Live at https://kumar-portfolio-sage.vercel.app (Vercel, static site). `vercel.json` holds the config.

**From GitHub (recommended):** on vercel.com, choose *Add New → Project*, import `KumarVaddi/kumar-portfolio`, set *Framework Preset* to **Other**, leave the build command and output directory empty, and click *Deploy*. Every push to `main` redeploys automatically.

**From the CLI:**

```sh
npx vercel        # preview deploy
npx vercel --prod # production deploy
```

## Resume

`resume.pdf` is generated from `resume.html`. After editing the HTML, regenerate it with Edge or Chrome:

```sh
msedge --headless=new --no-pdf-header-footer --print-to-pdf=resume.pdf file:///<full-path>/resume.html
```

## Screenshots

`assets/` holds product screenshots for the case studies (VerifySnag from its `web/public/showcase`, SchoolConnect from its landing page).
