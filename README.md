# Dejoke_Craft Website

A luxury single-file website for **Dejoke_Craft** — handmade bead jewelry and bags based in Lagos & Ilorin, Nigeria.

## 🚀 Deploy to GitHub Pages (easiest)

1. Upload this folder to a new GitHub repository
2. Go to **Settings → Pages**
3. Set Source to **Deploy from a branch → main → / (root)**
4. Your site will be live at `https://yourusername.github.io/repo-name`

## 🚀 Deploy to Vercel (recommended)

1. Push this folder to GitHub
2. Go to [vercel.com](https://vercel.com) and import the repo
3. Click Deploy — done

## ⚡ Fix the Tailwind CDN warning (optional)

The site works perfectly as-is. The warning only appears in browser dev tools, not to your customers.

If you want to remove it for production:

```bash
# Install Node.js first if you don't have it: https://nodejs.org

npm install -D tailwindcss
echo "@tailwind base; @tailwind components; @tailwind utilities;" > input.css
npx tailwindcss -i ./input.css -o ./tailwind.css --content ./index.html --minify
```

Then in `index.html`, replace:
```html
<script src="https://cdn.tailwindcss.com"></script>
```
with:
```html
<link rel="stylesheet" href="tailwind.css"/>
```

And remove the `tailwind.config = {...}` script block.

Then deploy both `index.html` and `tailwind.css`.

## 📦 What's included

- `index.html` — the complete website (51 products, all images embedded)
- All product photos are embedded as base64 — no external image hosting needed

## 📞 Contact

- WhatsApp: +234 808 276 9964
- Lagos: Iju Station, Lagos
- Ilorin: Sanrab Item 7, Harmony Crescent, University Road, Ilorin
- Delivery: Nigeria-wide · UK · US
