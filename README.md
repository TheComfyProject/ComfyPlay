<div align="center">

# ComfyPlay

**English** · [日本語](README.ja.md)

**Four games, one HTML file each.**

ComfyCards, DrawTogether, ComfyReversi, and ComfyWord. No account, no installation,
no server. Open a file and play, against the CPU, on the same screen,
or peer to peer with a room code.

[![Version](https://img.shields.io/badge/version-v1.3--public-blue)](https://github.com/TheComfyProject/ComfyPlay/releases/tag/v1.4-public)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/ComfyPlay/)

### [TRY IT ONLINE](https://thecomfyproject.github.io/ComfyPlay/) &nbsp;·&nbsp; [DOWNLOAD THE RELEASE](https://github.com/TheComfyProject/ComfyPlay/releases/latest)

</div>

## The games

| Game | What it is | Play |
|---|---|---|
| **ComfyCards** | A fast four-player card game. Match color or number, stack draw cards, call Last Card. | [ComfyCards.html](ComfyCards.html) |
| **DrawTogether** | A shared drawing board. One canvas, drawn on together in real time. | [DrawTogether.html](DrawTogether.html) |
| **ComfyReversi** | Reversi against the CPU, a friend on the same screen, or online. | [ComfyReversi.html](ComfyReversi.html) |
| **ComfyWord** | Guess the five-letter word in six tries. | [ComfyWord.html](ComfyWord.html) |

### ComfyCards

![ComfyCards](docs/screenshots/comfycards.png)

- **Four modes**: Quick Match, Wild Arena, 2v2 teams, and P2P rooms
- **House rules**: draw stacking, 7-0 swap and rotate, jump-in, blitz timer
- **Progression**: coins and trophies earned by playing, spent on table themes
- **Private hands online**: each player only ever receives their own cards

### DrawTogether

![DrawTogether](docs/screenshots/drawtogether.png)

- **Shared canvas**: everyone in the room draws on the same board, live
- **Room code and password**: six characters to join, optional password
- **Tools**: colors, custom color, eraser, undo, dark board, save as PNG
- **Host controls**: the host can moderate the room and its drawings

### ComfyReversi

![ComfyReversi](docs/screenshots/comfyreversi.png)

- **Three ways to play**: VS CPU, Local 2P on one screen, and P2P Online
- **Room code and password**: six characters to join, optional password
- **In-game chat**: quick reactions and messages beside the board
- **Checked moves**: online moves are validated, not taken on trust

### ComfyWord

![ComfyWord](docs/screenshots/comfyword.png)

- **Big word list**: 3,443 possible answers and 8,645 accepted guesses
- **Hard mode**: revealed hints must be used in later guesses
- **Statistics**: played, win rate, streaks, and guess distribution
- **Shareable results**: copy a spoiler-free emoji grid

## What is new in v1.4-public

- **ComfyWord:** new fourth game. Guess the five-letter word in six tries, with hard mode, statistics, themes, and shareable results. Word lists are derived from ENABLE (public domain) and SCOWL; full notices are embedded in ComfyWord.html.

## What was new in v1.2-public

- **ComfyCards:** fixed the +4 challenge display, scoreboard hand counts, 2v2 teammate catches, actions after a game ends, duplicate rewards, timer conflicts, and hand sorting.
- **DrawTogether:** fixed eraser width mismatch, strokes drawn while disconnected, ghost lines, redo quota handling, and rooms becoming unusable with a damaged saved key.
- **ComfyReversi:** room passwords now use challenge-response instead of being sent in plain text. Older copies cannot join password-protected rooms hosted by this version.

## How online play works

Online rooms are peer to peer, using PeerJS signaling to connect browsers
directly. There is no game server and no account. Share the six-character
room code with the people you want to play with, and set a password if the
room should stay private.

A few things worth knowing:

- **Internet is required for online rooms**, for the signaling connection.
  CPU and local play work fully offline.
- **Your IP address is visible to the other players** in your room, as with
  any direct peer-to-peer connection. Share codes only with people you trust.
- **The host's browser runs the room.** If the host leaves, the room ends.

## Getting started

### Option 1: Play online

Open the [live demo](https://thecomfyproject.github.io/ComfyPlay/) and pick
a game.

### Option 2: Download and play locally

Download the release, unzip it, and open any of the four HTML files in a
browser. Each file is self-contained and works offline for CPU and local
play.

## Updates

On startup, the app checks `version.json` in this repository. If a newer version is available, a notice appears with a link to the release. When offline or the check fails, it shows that updates could not be checked. The app itself keeps working either way. Only the version file is fetched: no user data is sent.

## Privacy

Nothing is uploaded anywhere. Profiles, coins, settings, drawings, and word-game statistics stay
in your browser's local storage. Online play connects browsers directly,
as described above.

## License

MIT. See [LICENSE](LICENSE).
