# Synth

A standalone, static music-library web app designed for Vercel.

## Deploy
1. Create a GitHub repository and upload `index.html` and `vercel.json`.
2. In Vercel, choose **Add New → Project**, import the repository.
3. Framework preset: **Other**. Build command: leave blank. Output directory: `.`.
4. Deploy.

You can also deploy the folder with Vercel's CLI (`vercel`).

## Features
- Import local audio files (MP3, M4A, WAV, OGG, FLAC where supported by the browser).
- Store audio blobs and playlists in the browser's IndexedDB.
- Create playlists, search, play, pause, seek, and skip tracks.
- Save YouTube, TikTok, Spotify, and Instagram URLs as source links and open them on their original platforms.

## Important limitations
Synth does not download or extract audio from arbitrary YouTube, TikTok, Spotify, or Instagram URLs. Those services restrict direct audio extraction, and Spotify streams are not exposed as downloadable MP3 files. Saved URLs remain source links. To add a track to the playable library, import an audio file that you own or are licensed to use.

Library data is stored locally in the browser on the device where it was imported. Clearing site data or using a different browser/device can remove or hide that local library. This starter has no account sync or cloud storage.
