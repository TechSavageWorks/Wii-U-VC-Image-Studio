<p align="center">
  <img src="docs/images/logo.png" width="112" alt="Wii U VC Image Studio icon">
</p>

<h1 align="center">Wii U VC Image Studio</h1>

<p align="center"><b>Prepare Wii U Virtual Console artwork and optional boot sounds from your own games.</b></p>

<p align="center">
  <a href="https://github.com/TechSavageWorks/Wii-U-VC-Image-Studio/releases/latest"><img src="https://img.shields.io/github/v/release/TechSavageWorks/Wii-U-VC-Image-Studio?label=latest&color=1765c5" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-x64-0b1f43" alt="Windows x64">
  <img src="https://img.shields.io/badge/runtime-WebView2-0b1f43" alt="Needs the Microsoft Edge WebView2 Runtime">
  <img src="https://img.shields.io/badge/install-portable-ff8b17" alt="Portable, no installer">
</p>

<p align="center">
  <a href="#download">Download</a> · <a href="#getting-started">Get started</a> · <a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#updates-and-settings">Updates</a> · <a href="#development">Development</a>
</p>

<p align="center">
  <img src="docs/images/hero.png" width="900" alt="Wii U VC Image Studio main window">
</p>

## Features

For users preparing artwork for Wii U Virtual Console projects, Studio brings ROM metadata, screenshots, artwork review and boot sounds into one local window.

<table>
  <tr>
    <td width="33%" valign="top"><h3>🎮 Games and metadata</h3>Add ROMs or folders, including drag and drop, and fetch game metadata.</td>
    <td width="33%" valign="top"><h3>🖼️ Artwork</h3>Search optional community artwork, review alternatives and pick sources per output.</td>
    <td width="33%" valign="top"><h3>📸 Capture</h3>Capture title screens with configured emulators, or import your own images.</td>
  </tr>
  <tr>
    <td valign="top"><h3>✂️ Framing</h3>Adjust crop, zoom, source area and metadata overlays with live previews.</td>
    <td valign="top"><h3>🔊 Boot sounds</h3>Import WAV, MP3 or BTSND boot sounds, convert to WAV and preview playback.</td>
    <td valign="top"><h3>🔒 Local and safe</h3>Runs on your PC; updates are verified and only install when you say so.</td>
  </tr>
</table>

### Games and artwork

- **Add games:** add ROMs or folders, including drag and drop, and fetch game metadata.
- **Community artwork:** search optional community artwork, review alternatives and choose different sources for Icon and TV/Gamepad outputs.
- **Screenshots:** capture screenshots with configured emulators or import your own images.
- **Framing:** adjust crop, zoom, source area and metadata overlays with live previews.

### Workspace and sound

- **Previews:** enlarge individual images or detach the complete preview and Activity panels.
- **Boot sounds:** import WAV, MP3 or BTSND boot sounds, convert to WAV and preview playback.
- **Familiar layout:** retains the viewport-fitted v5.05 workspace, original icon and two original chimes.

No ROMs, emulator cores, downloaded community artwork or MyInstants audio are bundled. This independent utility is not affiliated with Nintendo.

## Screenshots

Screens show fictional placeholder games, generated title screens and a generated chime.

<table>
  <tr>
    <td width="50%" align="center"><b>Imported title screen and the Icon, TV and Gamepad images built from it</b><br><img src="docs/images/generated-outputs.png" alt="Imported title screen and the Icon, TV and Gamepad images built from it"></td>
    <td width="50%" align="center"><b>Adjust Crop & Zoom with live previews</b><br><img src="docs/images/crop-and-zoom.png" alt="Adjust Crop & Zoom with live previews"></td>
  </tr>
  <tr>
    <td align="center"><b>Review captured or imported frames and pick the one to export</b><br><img src="docs/images/review-captures.png" alt="Review captured or imported frames and pick the one to export"></td>
    <td align="center"><b>Settings: export folder, emulators, artwork sources and activity logging</b><br><img src="docs/images/settings.png" alt="Settings: export folder, emulators, artwork sources and activity logging"></td>
  </tr>
</table>

<details>
<summary><b>More screenshots</b></summary>

<table>
  <tr>
    <td width="50%" align="center"><b>Edit Game Details: name, year, players, product code, region, publisher and developer</b><br><img src="docs/images/edit-details.png" alt="Edit Game Details: name, year, players, product code, region, publisher and developer"></td>
    <td width="50%" align="center"><b>Capture tab: warm-up, scan duration, sampling and candidate settings</b><br><img src="docs/images/capture-tab.png" alt="Capture tab: warm-up, scan duration, sampling and candidate settings"></td>
  </tr>
  <tr>
    <td align="center"><b>Template Placement: the artwork rectangle on the 1280 x 720 TV template</b><br><img src="docs/images/template-placement.png" alt="Template Placement: the artwork rectangle on the 1280 x 720 TV template"></td>
    <td align="center"><b>A preview enlarged into its own window</b><br><img src="docs/images/enlarged-preview.png" alt="A preview enlarged into its own window"></td>
  </tr>
  <tr>
    <td align="center"><b>The whole preview panel detached, here showing a Dark Frame icon</b><br><img src="docs/images/detached-preview-panel.png" alt="The whole preview panel detached, here showing a Dark Frame icon"></td>
    <td align="center"><b>A WAV imported as a stored per-game boot sound</b><br><img src="docs/images/boot-sound.png" alt="A WAV imported as a stored per-game boot sound"></td>
  </tr>
  <tr>
    <td align="center"><b>Documentation Center</b><br><img src="docs/images/help.png" alt="Documentation Center"></td>
    <td></td>
  </tr>
</table>
</details>

## Download

<p>
  <a href="https://github.com/TechSavageWorks/Wii-U-VC-Image-Studio/releases/latest"><b>⬇️ Get the latest release</b></a> · <a href="https://github.com/TechSavageWorks/Wii-U-VC-Image-Studio/releases">All releases</a>
</p>

Each release has these files (`<version>` is the release number, for example `5.06.1`):

| File | What it is |
| --- | --- |
| `Wii_U_VC_Image_Studio_v<version>_Windows_x64_Portable.zip` | The app: one folder with the stable `Wii_U_VC_Image_Studio.exe` filename. |
| `Wii_U_VC_Image_Studio_v<version>_Source.zip` | Clean source for development, not a prebuilt application. |
| `update-manifest.json` | The manifest the built-in updater reads. |
| `SHA256SUMS.txt` | SHA-256 hashes for the release files. |

The releases index also lists previous releases and clearly labeled prereleases. Only published release assets are approved downloads; an Actions artifact is not a release. Builds are not publisher-signed; SHA-256 verifies the download against the release manifest, not publisher identity.

## Requirements

- Windows x64 with Microsoft Edge WebView2 Runtime for the portable build. Windows 10/11 are the intended targets; check release notes for tested systems.
- A writable extraction folder and per-user settings storage. Normal use does not require administrator rights.
- Internet access only for metadata, repository content and update checks.
- RetroArch and suitable cores for automatic capture; Dolphin may be used for GameCube/Wii/WiiWare. Emulators are optional for imported screenshots.
- Python 3.12 x64 is used for development and packaging, not required by recipients.

## Getting started

1. Open the [latest release](https://github.com/TechSavageWorks/Wii-U-VC-Image-Studio/releases/latest) and download the Windows x64 Portable ZIP.
2. Extract its entire folder to a writable location. Do not run inside the ZIP.
3. Launch `Wii_U_VC_Image_Studio.exe`. Keep that name for a stable shortcut target.
4. Choose an Export folder. Configure emulators only if you want automatic capture.
5. Select **Add ROMs** or **Add Folder**, then select a game.
6. Use **Import Screenshot** or **Search Artwork** to create the first preview and output images.

<details>
<summary><b>Coming from Image Builder v5.05</b></summary>

Image Builder v5.05 has no updater. Close it, extract Studio separately and launch the new filename once. Repoint any old shortcut explicitly; do not delete the old application until Studio works. Existing settings are read from the same location.
</details>

## How to use

- **Game:** edit details, choose icon frames and source areas, or open **Adjust Crop & Zoom**. **Review Artwork Matches** can assign an image to all outputs, Icon only, or TV/Gamepad only. Low-confidence matches require review.
- **Capture:** configure capture timing, output choices and metadata overlays. **Capture ROM Screens** processes checked ROMs. **Stop and Use Captures** keeps available frames for review.
- **Boot Sound:** choose a built-in sound, **Browse for Game** or **Set Console Sound**, then **Play Boot Sound**. Imports are converted to persistent private WAV copies.
- **Removing games:** **Remove Checked** and per-row removal affect list entries, not source ROM files.
- **Previews:** click previews to enlarge. **Detach Preview** and Activity **Detach** open separate windows.

| Keys | What they do |
| --- | --- |
| F1 | Open the Documentation Center |
| Ctrl+O | Add ROMs |
| Ctrl+Shift+O | Add a folder |
| Delete | Remove checked games from the list (not from disk) |
| Ctrl+click / Shift+click | Select several games in the list |
| Esc | Close the open dialog |

<details>
<summary><b>What gets exported</b></summary>

The selected export folder receives per-game folders containing `title_screen.png`, `Icon Image.png`, `TV Image.png`, `Gamepad Image.png`, `metadata.txt` and optional `bootSound.wav`. Disabling an output removes that stale generated output during rebuild. Review source rights before redistributing downloaded images or sounds.
</details>

## Updates and settings

Studio checks the stable release feed at startup, every five minutes while online, and on focus return after at least two minutes. The **Updates** button starts a manual check. An available update shows installed/latest versions and short notes. **Download** is explicit, and **Install and restart** is a separate action, blocked during active work. The current ROM list closes on restart; exported files and saved settings remain.

<details>
<summary><b>How updates are checked and verified</b></summary>

Checks run in the background and use conditional requests, cached results, cooldowns and failure backoff. Failed/offline checks report a failure, not "up to date". Cached successful results do not erase a visible offline error.

The installer verifies package size, SHA-256, application/version identity, ZIP contents and Windows x64 executable resources, then waits for a visible healthy window. It preserves the running executable filename, including custom names. From 5.06.1, updates keep working after the repository moves from TechSavage1989 to the TechSavageWorks organization: GitHub's redirect is followed only to this same repository under either owner.

One previous executable is retained per installation path. Only app-owned successful staging is cleaned after the helper exits; failed staging is retained for diagnosis. No user ROMs, exports or settings are cleaned by the updater.
</details>

| What | Where |
| --- | --- |
| Settings | `%APPDATA%/Wii_U_VC_Image_Builder/settings.json` |
| Custom configuration pointer | `config_location.json` in that same directory |
| Update cache, staging, diagnostics and rollback | `%LOCALAPPDATA%/Wii_U_VC_Image_Studio/updates` |
| Exports | Per-game folders in the Export folder you choose |

See [upgrade and recovery guidance](docs/updates.md) and [release history](docs/releases/README.md).

## Troubleshooting

- **The window can't render:** verify that the Microsoft Edge WebView2 Runtime is installed.
- **An update check fails:** check connectivity and retry after the displayed delay. GitHub outages or throttling do not mean the installed version is current.
- **An update can't write to the app folder:** move the extracted app to a writable location. Do not disable antivirus or run it elevated as a workaround.
- **The app fails to start after an update:** the helper attempts to restore the prior executable. Review `last-result.json` and `helper-error.json` in update storage.
- **Crop controls don't change downloaded artwork:** downloaded finished Wii U artwork is already rendered. Source-image crop controls apply to source screenshots, not those completed output assets.

## Development

Read [AGENTS.md](AGENTS.md) and [DEVELOPMENT_HANDOFF.md](DEVELOPMENT_HANDOFF.md) first. The Python package and its WebUI live in `vc_extractor/`. Build and validation tools are in `scripts/`, tests in `tests/` and original resources in `assets/`.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt -r requirements-dev.txt
.\.venv\Scripts\python.exe app.py
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe scripts/check_root.py
.\.venv\Scripts\python.exe scripts/check_docs.py
.\.venv\Scripts\python.exe scripts/build_windows.py
```

`Build_Windows_EXE.bat` is the convenience wrapper. Release assets appear in `artifacts/`. A clean Source ZIP can run the same checks/build without Git metadata. See [architecture](docs/architecture.md), [validation](docs/validation.md) and [third-party notices](THIRD_PARTY_NOTICES.txt). No application-wide license has been selected; public repository visibility does not imply one.
