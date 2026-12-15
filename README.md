<h1 align="center">8dio Majestica - Symphonic Choir Sample Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1f6feb?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>8dio Majestica - symphonic choir library, 200-voice ensemble, vowel morphing, phrase articulations</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="8dio Majestica on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Setup Assistant</h2>

<p align="center">
  <a href="https://wallace-betty05.github.io/8dio-majestica/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a Vowel Morph automation lane to the Ensemble page that crossfades between all five vowel positions with a single CC assignment.
* Fixed phrase articulations cutting off early when the host buffer size was set to 2048 samples or higher.
* Improved streaming performance for the 200-voice ensemble patches, reducing initial load time by roughly 20 percent on NVMe drives.
* Removed the legacy standalone shell in favor of the unified plugin host, so all section and solo patches now load from one window.
* Updated the sample container to Majestica 3 format, with background conversion of older 2.x libraries on first open.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 3.2.1 | 2026-01-14 | Vowel Morph CC lane, phrase timing fix, faster ensemble load |
| 3.2.0 | 2025-11-05 | Unified host window, Majestica 3 container, solo patch browser |
| 3.1.4 | 2025-08-22 | Round-robin consonant fix, lower RAM footprint, Windows 11 audio patch |
| 3.1.0 | 2025-05-09 | Section blend controls, new phrase sets, improved legato transitions |
| 3.0.2 | 2025-02-18 | Vowel morph engine rewrite, patch tagging, installer cleanup |

## Core features

* Ships with a 200-voice symphonic ensemble, plus dedicated section and solo patches.
* Provides continuous vowel morphing across five vowel positions with real-time CC control.
* Includes phrase-based articulations recorded in full ensemble, with tempo-synced playback.
* Supports separate loadouts for soprano, alto, tenor, and bass sections.
* Offers solo choir patches for featured melodic lines and exposed passages.
* Streams samples from disk with adjustable preload settings per patch.
* Exposes host automation for vowel position, section blend, and phrase intensity.
* Uses the unified plugin host window shared across all Majestica patch types.

## Migration from previous versions

Version 3.x replaces the Majestica 2 sample container with the Majestica 3 format, and the old folder structure under `Documents\8DIO\Majestica2` is no longer scanned. Custom CC mappings and user phrase edits saved in 2.x will not open directly in 3.x, and the legacy standalone shell has been removed. Existing projects that reference 2.x patches will load with a missing-library notice until the patches are re-inserted from the new browser.

Before upgrading, back up the whole `C:\ProgramData\8DIO\Majestica` folder plus your host project files; then run the 3.2.1 installer, point the library manager at your sample drive, and let the background conversion finish for each 2.x library. Use the Import Legacy Settings command in the Library Manager to bring over CC assignments and rounded vowel positions, then re-save each converted patch so the mappings persist.

## FAQ

### Can I run the 200-voice ensemble and the solo patches at the same time?

Yes. Each patch type loads into its own slot in the unified host window, and the audio engine shares one sample cache across slots, so mixing ensemble and solo patches in the same project is supported.

### How do the phrase-based articulations follow host tempo?

Phrases are recorded at fixed tempos and tagged with their source BPM. When phrase sync is enabled, the player time-stretches each phrase to match the host tempo, and the pitch stays locked to your project key.

### Do the section patches share microphone positions with the full ensemble?

They do, but the section patches were recorded separately, so their room balance differs slightly. Each patch exposes its own mic mix, and you can save a blend per patch rather than per library.

### Where are my custom vowel morph curves stored?

Curves are saved inside the patch preset as part of the Majestica 3 container, so they travel with the preset file. Exported curves are written as `.mvmorph` files in the folder you choose. Back up that folder before reinstalling or moving drives.

## Notes
​
8dio and Majestica are trademarks of 8DIO. Windows is a trademark of Microsoft Corporation. All other product names are the property of their respective owners. Sample content is licensed for use in music production and may not be redistributed as standalone libraries.

<!-- m:2f1403f5c4 -->
