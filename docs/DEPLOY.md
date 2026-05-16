# Deployment Guide

BlueSentinel-Grid is a static single-file application — no server, no build step required.

## GitHub Pages (Recommended)

1. Push `index.html` and `README.md` to your `main` branch
2. Go to **Settings → Pages** in your GitHub repo
3. Source: `Deploy from a branch` → Branch: `main` → Folder: `/ (root)`
4. Click **Save**
5. Your site will be live at `https://yourusername.github.io/BlueSentinel-Grid/`

## Netlify (1-click)

1. Log in to [Netlify](https://netlify.com)
2. Drag and drop the project folder onto the Netlify dashboard
3. Done — your site is deployed instantly with HTTPS

Or connect your GitHub repo for automatic deployments on every push.

## Vercel

```bash
npm i -g vercel
cd BlueSentinel-Grid
vercel
```

## Custom Domain

Point your domain's DNS to your hosting provider's servers, then configure HTTPS.
Update the `og:url` meta tag in `index.html` to match your domain.

## Environment Variables (for production API key)

If you want to hide your Anthropic API key, deploy a simple backend proxy:

```javascript
// Simple Node.js proxy (api-proxy.js)
const express = require('express');
const app = express();
app.use(express.json());

app.post('/api/claude', async (req, res) => {
  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': process.env.ANTHROPIC_API_KEY,
      'anthropic-version': '2023-06-01'
    },
    body: JSON.stringify(req.body)
  });
  const data = await response.json();
  res.json(data);
});

app.listen(3000);
```

Then update `API_URL` in `index.html` to point to your proxy.

## Performance Tips

- The app loads Chart.js (~200KB) and Google Fonts from CDN — these are cached after first visit
- Images in the pollution report form are not uploaded to any server until Formspree receives the form
- The SVG map has CSS animations — disable with `prefers-reduced-motion` media query if needed
