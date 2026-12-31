<img width="1919" height="1029" alt="image" src="https://github.com/user-attachments/assets/ab4c42b9-7199-494e-9ca2-4a99af339894" /># Spotifast Visualizer

An unofficial mod of [Spotifast](https://github.com/crmne/spotifast) that swaps the MilkDrop window for a music-video style visualizer.

## [Download for Windows](https://github.com/ajcl4wzz/my-spotifast/releases/latest)

## Features

- Album cover inside a spectrum ring that moves to the music
- Song title and artists
- Progress bar you can click to skip
- Particles, glow and beat effects

<img width="1919" height="1029" alt="image" src="https://github.com/user-attachments/assets/43527616-1559-41f5-aff3-2a61deb6a451" />



## How to install

1. Download the zip from the link above.
2. Right-click it and choose **Extract All**.
3. Fully quit Spotifast if it is already running.
4. Run `spotifast.exe`. The app is not signed, so if Windows warns you, click **More info**, then **Run anyway**.
5. Sign in with your own Spotify account by following the steps in the app.
6. Play a song on your PC and press **Ctrl+Shift+K**.

You need Spotify Premium to play music.

## Controls

| Action | How |
| --- | --- |
| Open or close | Ctrl+Shift+K or the MilkDrop button |
| Close | Esc |
| Full screen | Double-click |
| Skip through a song | Click the progress bar |

## Good to know

- The bars only move when music is playing on this computer.
- Installing an official Spotifast update removes the visualizer.
- Producer names are only built in for some songs. To add your own, create `producers.txt` in Spotifast's config folder, with lines like `Song title = Producer`.

## Build it yourself

`showtime.patch` contains the changes and `.github/workflows/build.yml` builds the app using GitHub Actions.

## Credits

Spotifast is made by Carmine Paolino and released under the [MIT licence](https://github.com/crmne/spotifast/blob/main/LICENSE). This mod is not affiliated with or endorsed by Spotifast or Spotify.
