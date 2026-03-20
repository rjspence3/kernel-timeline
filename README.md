# kernel-timeline

A standalone HTML portfolio page telling the Kernel development story.
Single-file, no build step, no dependencies beyond an optional CDN-served D3.

## Deploy to Vercel (one command)

```bash
# From ~/Development/kernel-timeline/
vercel --prod
```

That's it. Vercel detects `index.html` as a static site and deploys it globally.

## Custom domain

After first deploy, add a custom domain in the Vercel dashboard or:

```bash
vercel domains add kernel.nomouthlabs.com
```

## Local preview

```bash
# Any static file server works
npx serve .
# or
python3 -m http.server 8080
# open http://localhost:8080
```

## Structure

```
index.html    # Self-contained — all CSS and JS are inline
README.md     # This file
```

No `package.json`, no `node_modules`, no build step required.
The page is fully functional from the filesystem (`file://` protocol works too).
