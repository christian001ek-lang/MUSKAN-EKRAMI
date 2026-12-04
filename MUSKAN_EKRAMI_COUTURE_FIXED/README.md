# MUSKAN EKRAMI — House of Couture

## Run the website

1. Extract this ZIP file.
2. Open the **MUSKAN_EKRAMI_COUTURE_FIXED** folder in VS Code.
3. Open **Terminal → New Terminal**.
4. Run these commands one at a time:

```bash
npm install
npm run dev
```

5. Wait until the terminal shows a local address, usually `http://localhost:5173/`.
6. Open that exact address in Chrome.

If the page is blank, stop the server with `Ctrl + C`, then run:

```bash
npm install
npm run dev
```

Do not open `index.html` directly in Chrome. The site must run through Vite.

## Production build

```bash

npm run build
npm run preview
```

The project uses React, Vite, React Router, Framer Motion and Lucide icons. Product images are stored locally in `public/images`.
