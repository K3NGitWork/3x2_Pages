# 3x2_Pages

Public web pages for 3x2 Studio's apps and hardware, served with GitHub Pages.

| Path | Page |
| --- | --- |
| `/` | 3x2 Studio |
| `/unfold/` | Unfold overview |
| `/unfold/help/` | Unfold guide (opened from the app) |
| `/unfold/release-notes/` | Unfold release notes, Mac and iPhone & iPad |
| `/unfold/support/` | Unfold support (App Store "Support URL") |
| `/unfold/privacy/` | Unfold privacy policy (App Store "Privacy Policy URL") |
| `/encode/` | Encode overview |
| `/encode/support/` | Encode support |
| `/encode/release-notes/` | Encode release notes (Mac) |
| `/encode/privacy/` | Encode privacy policy |
| `/encode/licenses/` | Encode's libraries, their licenses and the GPL source download |
| `/spinzero/` | SpinZero overview (M5Stack CardputerZero) |
| `/spinzero/support/` | SpinZero install, settings (`config.yaml`) and FAQ |
| `/spinzero/release-notes/` | SpinZero release notes |
| `/spinzero/privacy/` | SpinZero privacy policy |
| `/spinzero/licenses/` | SpinZero's libraries and typefaces, and their licenses |
| `/spinpi/` | SpinPi overview (Raspberry Pi 2B with the 7-inch touchscreen) |
| `/spinpi/support/` | SpinPi install, updates, settings (`config.yaml`) and FAQ |
| `/spinpi/release-notes/` | SpinPi release notes |
| `/spinpi/privacy/` | SpinPi privacy policy |
| `/spinpi/licenses/` | The software and typefaces SpinPi uses, and their licenses |
| `/musicplayers/` | MusicPlayers overview and downloads (DIY hardware, three ESP32-S3 boards) |
| `/musicplayers/install/` | Installs the firmware over USB from the browser, sets up the Wi-Fi |
| `/musicplayers/build/` | MusicPlayers parts, wiring and breadboard drawings |
| `/musicplayers/support/` | MusicPlayers support |
| `/musicplayers/release-notes/` | MusicPlayers release notes |
| `/musicplayers/privacy/` | MusicPlayers privacy policy |
| `/musicplayers/licenses/` | MusicPlayers' libraries, their licenses and the GPL source download |

Plain HTML and one stylesheet (`assets/style.css`, light and dark mode); no build step. The look
follows the Unfold Web design system; Encode's pages add `class="theme-encode"` on `<html>`, which
swaps the accent and icon colors (Encode Web design system, in the Encode repo's `docs/web-design/`); SpinZero's pages add
`class="theme-spinzero"` the same way (SpinZero Web design system 3.0.1: orange accent, the CardputerZero DeviceMock and
the 320 × 170 screenshots in `spinzero/img/`, copied from the SpinZero repo's `docs/screenshots/`); icons are Material Symbols Rounded (Apache 2.0) in
`assets/icons.svg`. Sources of the texts: `design/appstore_brief/` in the Unfold repository.

**Release notes:** `unfold/release-notes/releases.json` is the list; `tools/release-notes.py`
adds a version, rewrites the page and points every download link at the newest DMG (run it with `--help`). `scripts/release-direct.sh` in the
Unfold repo runs it for every download release; App Store versions are added by hand (see
`Distribution/AppStore/README.md` there).

**App Store links:** one app record serves Mac and iPhone/iPad (Apple ID 6822054531):
`https://apps.apple.com/app/id6822054531` for iOS, with `?platform=mac` for the Mac App Store.
They only open once the app is live.

**Search engines:** every page has a description, a canonical URL and Open Graph tags (shared
links show `assets/social.jpg`); the Unfold page adds schema.org `SoftwareApplication` data and
Safari's App Store banner. `sitemap.xml` lists the pages: submit
`https://k3ngitwork.github.io/3x2_Pages/sitemap.xml` once in Google Search Console and Bing
Webmaster Tools. (A `robots.txt` only counts at the domain root, which a project page can't serve.)

**Encode:** `encode/release-notes/releases.json` and `tools/encode-release-notes.py` work like
Unfold's, for Encode's pages only; `encode/appcast.xml` is its update feed. The DMG and the GPL
source tarballs (x265, FFmpeg) are assets of the GitHub release `encode-<version>`.

**SpinPi:** pages use `class="theme-spinzero theme-spinpi"` on `<html>`: SpinZero's look with SpinPi's icon and the 7-inch touchscreen.
The 800 × 480 screenshots in `spinpi/img/` come from the app itself: `python tools/shots.py OUT` in the SpinPi repo. The repo is private,
so the pages link no download; add it on the overview, in Support › Install and in the release notes once there is one.

**MusicPlayers:** pages add `class="theme-musicplayers"` on `<html>`. Each version has a folder in
`musicplayers/firmware/` with one full firmware (`.factory.bin`), one update file (`.ota.bin`) and one
install manifest (`.json`) per board, plus the source zip the GPL asks for. The firmware has to be here and not
only on a GitHub release, because the install page can't load files from another site. All three boards
use the same chip, so the installer can't tell them apart: each needs its own button and manifest.
`assets/esp-web-tools/` is ESP Web Tools 10.5.2 (Apache 2.0), copied unchanged. The screens in
`musicplayers/img/` are rendered from the firmware's own display code, and `player-light.webp` and
`player-dark.webp` are drawn from the 3D model of the case.
