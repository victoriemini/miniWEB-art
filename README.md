# miniWEB-art

Cover art for [miniWEB](https://github.com/victoriemini/miniWEB), extracted from the original game files of
[Flashpoint Archive](https://flashpointarchive.org) games. Game data lives in
[miniWEB-db](https://github.com/victoriemini/miniWEB-db); this repository holds only images.

## Layout
`games/<flashpoint id>/`:
- `logo.png`, `logo.svg`: the game's logo as the title screen shows it, with the franchise name when the title
  screen shows it, else only the game title.
- `hero.png`, `hero.svg`: the title screen background with its characters, without logo and buttons.

PNG always; SVG when the art is vector (bitmaps inside stay embedded). The app lays the logo over the hero for
covers and game pages, and falls back to Flashpoint's own images for games without art here.

## Rights
The images belong to the owners of the games. They are kept here, for free and with no commercial use, so old Flash
games can be shown well in a game library. They are not covered by any license of this project. If you own a game
and want its images removed, open an issue and they will be taken down.
