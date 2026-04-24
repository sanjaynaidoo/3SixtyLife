# 3Sixty Life Static Mobile App

A static, app-like mobile web application for 3Sixty Life member support.

## Build Type

- React + Vite
- Static deployment
- Netlify-ready
- No backend
- No database
- No login
- No member data capture
- PWA manifest included

## Run Locally

```bash
npm install
npm run dev
```

## Build for Netlify

```bash
npm run build
```

Netlify settings:

- Build command: `npm run build`
- Publish directory: `dist`

## Edit Service Copy

Service content is managed in:

```text
src/data/benefits.js
```

## Replace Images

Add final images to:

```text
public/images/
```

Then update the image handling in `src/App.jsx` or replace the placeholder image block with real image URLs.
