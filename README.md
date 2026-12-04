# LyricEng

Learn English through the world of music. A responsive, buildless web app for Indonesian learners.

## Features

- 401 catalog entries from eight artists, including 261 Taylor Swift songs plus 20 each from Adele, Ed Sheeran, Billie Eilish, Ariana Grande, Olivia Rodrigo, Bruno Mars, and Coldplay, with concise Indonesian editorial theme summaries, artist/collection filters, accent-insensitive search, recommended/new/A–Z sorting, favorites, and official listening links.
- 68 vocabulary words and phrases (IPA, articulation tips, original example sentences, Indonesian meanings). Theme-linked learning sets are shared across songs; these are not claimed to be words from the lyrics.
- Meaning multiple choice, fill-the-gap, typed translation, and a date-based five-question daily challenge.
- XP, local-date streaks, seven-day activity, learned words, and completed song quizzes. A unique quiz item earns XP once per local calendar day.
- US/UK text-to-speech with slow playback and separate word/phrase and full-sentence speech targets. IPA notes use American English.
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

The catalog covers selected Taylor Swift studio/deluxe/vault editions, including The Encore, 15 additional single/soundtrack/holiday tracks, and seven curated artist Essentials collections. It is not an exhaustive list of all singles, features, live versions, remixes, or unreleased recordings. Duplicate alternate recordings within an album are collapsed. Theme summaries are interpretations, not artist-confirmed biographies; no real person is identified as a song's subject. Learning levels refer approximately to the exercises, not an official CEFR assessment.

Metadata, artwork, and preview URLs were retrieved from the [Apple iTunes lookup API](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/LookupExamples.html) on 2026-12-04. Links and media availability can change. See [Taylor Swift's official site](https://www.taylorswift.com/), [Apple Music](https://music.apple.com/us/artist/taylor-swift/159260351), and [The Encore context](https://www.vanityfair.com/story/taylor-swift-showgirl-encore-lyrics-breakdown). Artist names, cover art, and music remain the property of their respective rights holders. Independent educational project; not affiliated with the artists.

## Privacy and browser support

Progress, favorites, notes, and pasted text use localStorage on the current browser/origin. No accounts, analytics, cross-device sync, or backend/API keys. Clearing site data removes progress and notebooks. Recording is temporary and does not upload to this app's server. Speech recognition depends on the browser's service and may require network access. Fonts load from Google Fonts and album artwork/previews load from Apple CDN. Use HTTPS for microphone features. Availability of voices, recognition, and recording varies by browser; unsupported modes show a fallback message. Typed-translation answers use a small accepted-answer list, not AI semantic grading.

## Validation

JavaScript syntax checked with Node. Browser checks covered song opening, fill-the-gap answer feedback/XP, bilingual notebook save and reveal, and speaking studio controls. Actual microphone audio/recognition quality requires testing on the learner's device.

## UI audit and improvements — 4 December 2026

| Finding | Change |
| --- | --- |
| Wide artist filters can expand the page | Constrain grid columns and allow main content to shrink; carousel scroll remains local |
| Large hero delays access to the catalog | Shorter hero, compact statistics, direct browse action |
| First page repeats debut album artwork and one artist | Mixed artist recommendations; new collection badges |
| More songs need easier discovery | Eight artist filters, collection filter, normalized title/artist/album search, sort and reset controls |
| Returning learners lack a clear resume path | Last lesson resume card preserving existing saved IDs |
| Artwork looks clickable but only title opens lessons | Accessible cover buttons and visible play affordance |
| Mobile navigation scrolls out of reach | Fixed bottom navigation with space reserved for content |
| Learners say a full sentence in a word-only exercise | Explicit word/sentence selector, displayed target, contextual mismatch feedback |
| Accent resets between words; XP header appears stale | Preserve chosen accent and refresh XP after rewarded answers |
| Empty favorites and filtered-out results are ambiguous | Separate empty-library guidance from no-result filter reset |

### Regression validation

JavaScript syntax checked with Node. DOM integration checks passed for 401-song counts, eight-artist filtering, diverse recommendations, normalized search, correct lesson artist, preserved accent and sentence target, escaped notebook text, bilingual reveal, complete six-question quiz scoring, filter reset, and migration of original favorites/song IDs. Microphone recognition remains browser-dependent and compares transcription, not phonetic accuracy.
