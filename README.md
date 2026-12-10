# homebrew-craft

Homebrew casks for the command-line tools of the [storytold](https://github.com/storytold)
Craft apps (PhotoCraft, WordCraft, PdfCraft…). Unofficial: this tap only points at the
`<app>-cli-<version>-macos-universal.zip` assets each app attaches to its GitHub releases.
The binaries are universal (Apple silicon and Intel), signed and notarized by storytold.

## Install

```sh
brew tap cattz/craft
brew trust cattz/craft                  # Homebrew 7 loads third-party casks only from trusted taps
brew install --cask photocraft-cli      # or any cask below
photocraft-cli --help
```

`brew upgrade` picks up new versions once the tap has them. To trust only the casks you
use instead of the whole tap: `brew trust --cask cattz/craft/photocraft-cli`.

| Cask | Binary | App |
|---|---|---|
| `anicraft-cli` | `anicraft-cli` | AniCraft, 2D animation |
| `cadcraft-cli` | `cadcraft-cli` | CADCraft, CAD and drafting |
| `craft-anything-cli` | `craft-anything-cli` | Craft Anything |
| `deckcraft-cli` | `deckcraft-cli` | DeckCraft, presentations |
| `designcraft-cli` | `designcraft-cli` | DesignCraft, page layout |
| `effectcraft-cli` | `effectcraft-cli` | EffectCraft, motion graphics |
| `figcraft-cli` | `figcraft-cli` | FigCraft, interface design |
| `filmcraft-cli` | `filmcraft-cli` | FilmCraft, video editing |
| `gridcraft-cli` | `gridcraft-cli` | GridCraft, spreadsheets |
| `lightcraft-cli` | `lightcraft-cli` | LightCraft, photo development |
| `materialcraft-cli` | `materialcraft-cli` | MaterialCraft, material design |
| `pdfcraft-cli` | `pdfcraft-cli` | PdfCraft, PDF editing |
| `photocraft-cli` | `photocraft-cli` | PhotoCraft, photo editing |
| `soundcraft-cli` | `soundcraft-cli` | SoundCraft, audio workstation |
| `texturecraft-cli` | `texturecraft-cli` | TextureCraft, texture painting |
| `vectorcraft-cli` | `vectorcraft-cli` | VectorCraft, vector art |
| `wordcraft-cli` | `wordcraft-cli` | WordCraft, word processing |

LoopCraft is listed in the generator but gets a cask only once it has a stable release.

## How it stays current

`.github/workflows/update.yml` runs daily (and on demand). It calls `scripts/update.py`,
which reads each app's latest **stable** release (nightlies are pre-releases and are
skipped), takes the zip's sha256 from the release's `SHA256SUMS.txt`, rewrites
`Casks/<app>-cli.rb` and commits any change. `check.yml` runs `brew style` on every change.

Casks are generated: change `scripts/update.py` (the `APPS` table or the template), not
the `.rb` files.

```sh
GH_TOKEN=$(gh auth token) python3 scripts/update.py            # all apps
GH_TOKEN=$(gh auth token) python3 scripts/update.py pdfcraft   # one app
```

To add an app, add it to `APPS` and run the script.
