# Aura Player

A browser-based personal music library and playback workspace built with React, TypeScript and Vite. Created with Google AI Studio.

## What the source includes

- Song library, search, artist filters, liked songs and playlists.
- Playback queue, recently played list and keyboard shortcuts.
- Equalizer, audio visualizer, sleep timer and editable metadata.
- Responsive desktop/mobile navigation and customizable background slideshow.
- Firebase Google sign-in and Firestore user profiles; Supabase-backed song storage and metadata, including duplicate detection by file hash.

## Get started locally

Install Node.js (a supported LTS release) and npm, then:

```sh
git clone https://github.com/sathvikn06/aura-player.git
cd aura-player
npm install
npm run dev
```

Open http://localhost:3000. The dev server binds to all network interfaces; use a trusted network.

## Configure your own services

| Configuration | Purpose |
| --- | --- |
| `firebase-applet-config.json` | Firebase application configuration; configure Google sign-in and the appropriate Firestore database for your own project |
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase public/publishable client key |
| `GEMINI_API_KEY` | Google AI Studio export configuration; not needed for ordinary local playback unless a feature calls it |

Set environment variables in a local `.env.local` file, not the repository. The Supabase song service expects a `songs` table and a storage bucket; inspect [songService.ts](src/services/songService.ts) for the current fields and bucket name. Configure row-level security and storage policies before connecting real data.

**Privacy:** The song service generates public storage URLs. Do not assume files are private. Client-side keys are visible to browsers, and the Vite configuration embeds the Gemini key if supplied; do not supply a production secret or expose it publicly. Use a server-side proxy for any production AI integration.

## First run

Sign in to your configured test Firebase project. Add a track you own, play it, create a playlist, try the equalizer, and refresh to check persistence. If the service is unavailable, check Firebase project settings, authorized domains, Supabase credentials and storage/database policies.

## Source layout

- [src/App.tsx](src/App.tsx): player interface and navigation
- [src/components/](src/components/): control panels and library views
- [src/hooks/](src/hooks/): audio, authentication and interaction hooks
- [src/store/](src/store/): player state
- [src/services/songService.ts](src/services/songService.ts): song storage and metadata


## Project checks

From the project folder, after installing dependencies:

```sh
npm run lint
npm run build
````

The lint command performs TypeScript checking. These are available project commands, not a claim that a fresh build or browser test has passed. Test with a small audio file you own or have permission to use. Never upload private recordings or third-party tracks without authorization.

## Original AI Studio project

[Open in Google AI Studio](https://ai.studio/apps/e06e3b84-6373-46e0-ba4c-dc703ace9917).

<div align="center">
<img width="1200" height="475" alt="Original AI Studio banner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>
