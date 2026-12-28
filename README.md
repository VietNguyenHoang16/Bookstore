# Bookstore

A responsive React reading-space prototype built with Vite.

## Features
- Discover a curated sample collection with search and category filters.
- Book detail modal with metadata and save-to-library action.
- Personal library and reading history views.
- Reading preview with adjustable progress.
- Responsive desktop and mobile navigation.

## Run locally
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

## Notes
The app currently uses sample book metadata and remote cover images. The reading screen is a demo preview, not a full ebook parser. EPUB/PDF upload, authentication, cloud sync, and persistent storage are natural next steps. Reading progress and saved books currently live in component state and reset on refresh.

## Deploy
Import this repository into Vercel or Netlify. Use `npm run build` as the build command and `dist` as the output directory.