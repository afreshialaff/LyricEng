# LyricEng

Learn English through the world of music. A responsive, buildless web app for Indonesian learners.

## Features

- 246 catalog entries from 12 selected Taylor Swift album editions, with concise Indonesian editorial theme summaries, album filters, search, favorites, and official listening links.
- 48 vocabulary words and phrases (IPA, articulation tips, original example sentences, Indonesian meanings). Theme-linked learning sets are shared across songs; these are not claimed to be words from the lyrics.
- Meaning multiple choice, fill-the-gap, typed translation, and a date-based five-question daily challenge.
- XP, local-date streaks, seven-day activity, learned words, and completed song quizzes. A unique quiz item earns XP once per local calendar day.
- US/UK text-to-speech with slow playback. IPA notes use American English.
- Optional browser speech recognition compares recognized words, not phonetic accuracy or accent. Browser speech services may process audio remotely.
- Optional 15-second microphone recording and local playback. Tracks are stopped when leaving practice.
- Private bilingual notebook: paste authorized English text and your own Indonesian translation, save per song, reveal translation by line, and listen with TTS.
- Song reflection notes, saved locally.

## Run

Serve this directory using any static server, for example:

```sh
python3 -m http.server 8080
```

Then visit http://localhost:8080. There is no install or build step. GitHub Pages can deploy directly from main / (root).

## Content and scope

Full copyrighted song lyrics and translations are **not bundled**. Use official lyric videos/listening links or supply text you are authorized to use in the private notebook. Notebook content is never committed to the repository by the app. It does not automatically translate text.

The catalog covers selected studio/deluxe/vault editions, including The Encore. It is not an exhaustive list of all singles, features, live versions, remixes, or unreleased recordings. Duplicate alternate recordings within an album are collapsed. Theme summaries are interpretations, not artist-confirmed biographies; no real person is identified as a song's subject. Learning levels refer approximately to the exercises, not an official CEFR assessment.

Metadata, artwork, and preview URLs were retrieved from the [Apple iTunes lookup API](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/LookupExamples.html) on 2026-12-04. Links and media availability can change. See [Taylor Swift's official site](https://www.taylorswift.com/), [Apple Music](https://music.apple.com/us/artist/taylor-swift/159260351), and [The Encore context](https://www.vanityfair.com/story/taylor-swift-showgirl-encore-lyrics-breakdown). Artist names, cover art, and music remain the property of their respective rights holders. Independent educational project; not affiliated with Taylor Swift.

## Privacy and browser support

Progress, favorites, notes, and pasted text use localStorage on the current browser/origin. No accounts, analytics, cross-device sync, or backend/API keys. Clearing site data removes progress and notebooks. Recording is temporary and does not upload to this app's server. Speech recognition depends on the browser's service and may require network access. Fonts load from Google Fonts and album artwork/previews load from Apple CDN. Use HTTPS for microphone features. Availability of voices, recognition, and recording varies by browser; unsupported modes show a fallback message. Typed-translation answers use a small accepted-answer list, not AI semantic grading.

## Validation

JavaScript syntax checked with Node. Browser checks covered song opening, fill-the-gap answer feedback/XP, bilingual notebook save and reveal, and speaking studio controls. Actual microphone audio/recognition quality requires testing on the learner's device.
