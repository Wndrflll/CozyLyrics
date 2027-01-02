# CozyLyrics (Fabric, Minecraft Java 26.3)

Synced lyrics from LRCLIB for whatever Spotify or your browser (YouTube Music) is playing on Windows 10/11.

## Build
Needs JDK 25 and internet: `gradlew.bat build` (Windows). The jar appears in `build/libs/`.
Or push this folder to GitHub: the included workflow builds it and attaches the jar to the run.

## Install
Put the jar and Fabric API (0.170.0+26.3 or newer) in `mods/`, with Fabric Loader 0.20.1+.

## Keys (rebindable in Controls)
Arrows: Right next song, Left previous, Down play/pause · O settings (HUD style: PILL or CARD) · H on/off · K mode (HUD / Sky / Both / Cinematic) · [ and ] timing · J move sky lyrics to where you face

## Limits
- Browsers all look alike to Windows: any browser media with a title and artist is treated as music.
  Turn off "Browser media" to use Spotify (or an app whose ID contains "youtube") only.
- Sky lyrics are drawn on screen but pinned to a direction in the sky. Blocks and clouds do not cover them;
  they hide when you are under a roof. This keeps shader packs from distorting them.
- No background blur.
- Song title, artist, album and duration are sent to lrclib.net. Lyrics are cached in `config/cozylyrics/cache/`.

## Troubleshooting
Open settings (O): the top line shows why nothing is detected. Errors: `config/cozylyrics/media-error.log`.
