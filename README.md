# Fortune Caster

Crack open a cookie. Discover your destiny.

Fortune Caster is a playful fortune cookie experience that lives inside [Farcaster](https://farcaster.xyz). Tap to break open a 3D fortune cookie, reveal a message meant just for you, and share it with your friends.

**Live on Farcaster:** https://fortune-caster.vercel.app

![Fortune Caster](public/home.png)

## Features

- Interactive 3D fortune cookies with a satisfying crack animation
- A fresh fortune with every cookie
- One-tap sharing to Farcaster
- Atmospheric visuals with animated particles and glow
- Mobile-first, opens instantly inside Farcaster with no install

## Tech Stack

Next.js, React, TypeScript, Three.js (react-three-fiber), Tailwind CSS, Framer Motion, Farcaster Mini App SDK

## Getting Started

```bash
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

Other scripts:

```bash
npm run build   # production build
npm run start   # serve the production build
npm run lint    # run ESLint
```

## Project Structure

```
src/
  app/          # Next.js app router: pages, layout, frame API route
  components/   # Fortune cookie (CSS and 3D versions), particle background
  data/         # Fortune messages
  utils/        # Farcaster helpers
public/
  .well-known/  # Farcaster mini app manifest
```

## Publishing as a Farcaster Mini App

See [FARCASTER_PUBLISHING.md](FARCASTER_PUBLISHING.md) for the manifest and publishing steps.
