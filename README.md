# ▌▌ BINGE ▐▐

**The channel that never signs off.** Search for something, pick it, and watch it, all from your terminal.

```text
  ▌▌ B I N G E ▐▐   ch. 00
  ~~~~~~~~~~~~~~~~~~~~~~~~~~

LADIES AND GENTLEMEN, look who's back! Where were we?

And now, back to our program:
▶ 01  Wall-E (2008)
  02  Firefly  · 2 of 14 · S01E02 The Train Job
  03  Search for something new
```

## What it plays

| Source | What's there |
| --- | --- |
| `youtube` | YouTube search. You can also paste a video or playlist link from most sites [yt-dlp](https://github.com/yt-dlp/yt-dlp) supports. |
| `archive` | Classic films, old TV, cartoons, newsreels and live concerts from the [Internet Archive](https://archive.org) |
| `files` | Your own movies, shows and music, grouped into seasons and episodes |

Availability and copyright depend on the source and where you live.

## Install

You need `curl`, `jq`, `fzf` and a player: [IINA](https://iina.io), [mpv](https://mpv.io) or [VLC](https://www.videolan.org).
`yt-dlp` adds YouTube and web links. `ffmpeg` gives web downloads their best quality.

On a Mac with [Homebrew](https://brew.sh):

```sh
brew install fzf jq yt-dlp ffmpeg
brew install --cask iina
```

Then:

```sh
git clone https://github.com/mishastarrrr-ctrl/binge
mkdir -p ~/.local/bin
cp binge/binge ~/.local/bin/
```

Make sure `~/.local/bin` is in your `PATH`.

## Use

```sh
binge                                   # pick up where you left off, or search
binge night of the living dead          # search everything
binge -f archive beverly hillbillies    # search one source
binge -f files                          # browse your own files
binge "https://www.youtube.com/..."     # play a link or playlist
binge -c                                # continue the last thing you watched
binge -f files -S 1 -e S01E02 firefly   # first result, straight to an episode
binge -q 720 -d night tide              # download in 720p or lower
```

Leaving the menu saves your spot. Choose **Finished it, quit** to move on to the next episode, or to clear a finished movie from your list.
With mpv, a video also resumes at the minute you stopped.

Run `binge --help` for every option.

## Settings

Set these in your shell profile:

| Variable | Default | Meaning |
| --- | --- | --- |
| `BINGE_LIBRARY` | `~/Movies` | Folder with your media |
| `BINGE_PLAYER` | first one found | Player command |
| `BINGE_PLAYER_FLAGS` | | Extra player options |
| `BINGE_QUALITY` | `best` | `best`, `worst` or a height such as `720` |
| `BINGE_DOWNLOAD_DIR` | current folder | Where downloads go |
| `BINGE_MENU` | `fzf` | `fzf`, `rofi` or `dmenu` |
| `BINGE_HIST_DIR` | `~/.local/state/binge` | Where watch history lives |
| `NO_COLOR` | | Set it to turn the neon off |

## File names binge understands

```text
Firefly.S01E02.The.Train.Job.mkv
Seinfeld 3x04 The Dog.avi
The Office (2005)/Season 2/01 - The Dundies.mkv
Wall-E (2008).mp4
```

## Credits

binge is a fork of [ani-cli](https://github.com/pystardust/ani-cli) by pystardust and contributors, under the [GPL-3.0 license](LICENSE).
