# GWEN™

**Gaming World Entertainment Network — developed by Ghozt910.**

GWEN Lite **1.19.51** is a Windows x64 portable app with PS5 Remote Play, controller and touchscreen controls, Multi-view, and a compact handheld interface.

**[Download GWEN Lite 1.19.51 Portable](https://github.com/Ghozt910/GWEN/releases/download/v1.19.51-lite/GWEN-Lite-1.19.51-Portable.zip)** · [Release page](https://github.com/Ghozt910/GWEN/releases/tag/v1.19.51-lite) · [Printable Lite guide](HOW-TO-USE-LITE.txt)

This release is a **standalone portable**, not an update for Public 1.19.28. The older [1.19.28 release](https://github.com/Ghozt910/GWEN/releases/tag/v1.19.28) and its update feed remain unchanged. No 1.19.51 update ZIP is currently published.

![GWEN Lite 1.19.51 Home](https://github.com/user-attachments/assets/70704f86-dfed-4b3b-91e0-09ffe80afe8b)

## Install and start

1. Download **GWEN-Lite-1.19.51-Portable.zip** onto your Windows PC or ROG Ally X.
2. Right-click the ZIP and choose **Extract All**. Keep the complete extracted folder together.
3. Open the extracted **GWEN-Lite-1.19.51-Portable** folder and run **GWEN.exe**. Do not launch it from inside the ZIP.
4. Connect your controller by USB/Bluetooth, or use your handheld's built-in gamepad.
5. Open **PlayStation → Remote Play** to pair your own PS5, then choose **Play**.

Windows 10/11 **x64** is required. Python and the app runtime are included. Embedded provider pages may require Microsoft's [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). This ZIP is not a Linux, macOS, iPhone or iPad installer.

The portable has **no personal accounts, passwords, PS5 pairings or saved settings** bundled. Settings are stored in its **UserData** folder. To keep an existing portable profile on the **same Windows PC and user account**, close both copies, back up the old folder, then copy its UserData folder into the new portable folder. Encrypted credentials should not be assumed to transfer to another PC or Windows account.

## Pair and play your PS5

1. Start with Windows and the PS5 on the same home network. Enable Remote Play on your PS5.
2. In GWEN, open **Home → … → Manage consoles** and add/select your PS5. Enter the console's current IPv4 address, not a screenshot's demo address.
3. Open the selected console's pairing action. On the PS5, open **Settings → System → Remote Play → Link Device / Pair Device** for a fresh eight-digit PIN.
4. Enter that PS5 user's **Account-ID** and the PIN in GWEN. Choose the matching **Base64, Decimal or Hexadecimal** format. Account-ID is not your PSN name, email or password; use your own trusted method to obtain it.
5. Finish pairing, then use **Play** on Home or **Play PS5** on the Remote Play page.

Normal Play requests **video and audio**. **Audio only** is a separate action in **More**. Pair each console separately. A standard PS5 does not require a jailbreak for Remote Play.

If the PS5's address changes, stop its session, open its saved-console details and choose **Edit IP address**. This keeps the existing registration; it does not pair the console again. **Wake + Play** is for a reachable, correctly configured console in Rest Mode.

If GWEN reports that Remote Play is already in use, disconnect the other Remote Play client before retrying. For a timeout, check the saved IP, console power state and network route. A private home IP is not automatically reachable from a different network.

## Main buttons and pages

| Control | What it does |
| --- | --- |
| Home console picker / Play | Select a saved PS5 and start video + audio, or return to its existing session. |
| Home **…** | Console management and additional Home actions. |
| PlayStation dropdown | Choose **Remote Play** or **Cloud Play**. |
| Remote **More** | Wake + Play, Audio only, video/controller settings and console management. |
| Playback Home / Fullscreen / Volume / More | Navigate, change picture mode/audio, or open the retained session controls and detailed stats. |
| Disconnect | End the selected Remote Play connection. |
| Record | Start/stop recording a supported native source. |
| Battery badge | **D** is the Windows device battery; **C** is an external controller report. Unknown values stay unknown. Select Auto/Device/Controller under Settings → Controllers → Battery display. |
| Top power button | Open GWEN's exit/power menu. Controller power actions are separate and device-dependent. |
| Settings tiles | Open the corresponding controls without filling the page with every option. |

During native video playback, the picture fills the app. Move the pointer or tap once to reveal the small control bar; it hides after about three seconds away from the controls. Full-picture playback can be changed under **Settings → Video → Picture fit**. No L3 + R3 quick-menu shortcut is reserved.

### Multi-view

Open **Multi-view** and select a saved console's **…** menu to **Connect**, choose **Use controls**, **Stop**, **Retry**, **Details**, **Detach**, reorder, or change that tile's quality/volume. Only the selected controls/audio target should be used for gameplay.

Choose **1 / 2 / 4 / 6 screens** with the screen-count button, or swipe left/right to cycle layouts. Changing layout does not reconnect streams. Tap a tile to select it; double-tap/double-click for its fullscreen view. **Layout** contains the additional layout controls. **Main view** returns to the main session; **Close grid** closes the grid.

### Appearance, sound and other pages

- **Settings → Appearance:** handheld layout, tab visibility/order, colors/theme, card finish and Home motion. **Home motion** has an on/off switch and animation quality. Decoration pauses during playback, while inactive or hidden, and respects Windows reduced motion.
- **Colors & theme:** choose the PS 30th Anniversary look, card transparency and game artwork. App color matching and controller game-event colors have separate switches. Automatic artwork needs a detected game and available artwork; disabling it restores the selected theme.
- **Settings → Video / Picture:** quality requests, Smart Playback Profiles, picture fit and image adjustments. Stream-quality changes generally apply on the next connection.
- **Settings → Audio:** output device, playback audio and interface sounds. Lower requested resolution/bitrate can reduce connection load; no setting guarantees a good Internet connection.
- **Settings → Recording:** browse, play and edit recordings. **…** contains recording options, folder/view/sort actions and clip actions. Native game/local-video capture is supported; embedded browser-player recording is unavailable.
- **Movies:** add your own local files, choose a poster, then Play/Resume. The auto-hiding bar keeps Library, Play/Pause, volume, fullscreen and More. More holds seeking, audio tracks, subtitles and **Load .srt**. The selected-film sidebar and metadata overlay remain available.
- **Manage consoles:** add/select/rename/delete a saved profile and edit its details. In Lite it is available from Home's **…** menu.
- **Settings → Diagnostics:** connection health, performance and support reports. Review a report before sharing it.

Lite starts with Xbox, PC, Consoles and Updates top tabs hidden; optional pages can be enabled in **Settings → Appearance → Navigation tabs**. Updates is also inside Settings. The optional PC page opens your installed games; game files and separate emulator installations are not included.

**Xbox Remote Play and Xbox Cloud Play are under construction.** The Xbox preview below shows the optional interface, not verified Xbox gameplay.

## Controller buttons

Focus GWEN before using its menus. Choose the built-in Ally gamepad or your external controller under **Settings → Controllers → Controller & power**, and enable menu navigation if needed.

| GWEN menu action | DualSense | Xbox / ROG Ally gamepad |
| --- | --- | --- |
| Move focus | D-pad or left stick | D-pad or left stick |
| Select / press / toggle | Cross (×) | A |
| Back / close a menu | Circle (○) | B |
| Previous / next visible top tab | L1 / R1 | LB / RB |
| Scroll a scrollable page | Right stick up/down | Right stick up/down |
| Adjust a focused slider/choice | D-pad left/right; select to open where needed | D-pad left/right; A to open where needed |
| Enter text | Select the text field to open the on-screen keyboard | Select the text field to open the on-screen keyboard |
| Start / stop supported recording | L2 + click R3 | LT + click RS |

Release **both** recording-chord buttons before repeating. Recording is an app shortcut. **L3 + R3 / LS + RS stays available to the game**; it does not open a GWEN quick menu.

<details>
<summary>PS5 gameplay mapping for Xbox/Ally controllers</summary>

| PS5 control | Xbox / Ally control |
| --- | --- |
| Cross / Circle / Square / Triangle | A / B / X / Y |
| L1 / R1 | LB / RB |
| L2 / R2 | LT / RT |
| L3 / R3 | Click LS / RS |
| Left / right analog sticks and D-pad | Corresponding sticks and D-pad |
| Options | Menu / Start |
| Create | View / Back |
| PS | Guide button when Windows delivers it to the app; touchscreen PS gesture is another option. |
| Touchpad click on a pad without a touch surface | **View/Back + Menu/Start together**. This is a click, not a swipe. |

A DualSense uses its corresponding PS buttons and supported physical touchpad. Feedback and adaptive-trigger availability depend on the game, connection and device. **Settings → Controllers → Vibration & haptics** has the switches, strength and vibration test.

</details>

## Keyboard, mouse and touch

| Shortcut | Action |
| --- | --- |
| **F11** | Toggle supported picture/fullscreen view. |
| **Esc** | Release captured mouse/game input first; close supported menus/dialogs or leave fullscreen when applicable. |
| **F8** | Toggle PS5 Remote Play keyboard + mouse mode. |
| **Ctrl + R** | Start/stop supported native recording. |
| **Tab / Shift + Tab** | Move focus through native app controls when gameplay capture is off. |
| **Enter / Space** | Activate a focused native button, where supported. |
| **Double-click the picture** | Toggle that picture's fullscreen view. |
| **Space / media Play-Pause** | Toggle local-movie playback when the movie picture has keyboard focus. |

Enable and customize gameplay controls under **Settings → Controllers → Keyboard & mouse**. Click the connected Remote Play picture to capture input. **Esc, switching to another app, opening a menu, leaving Remote Play or disconnecting releases the game inputs.** Click the picture again to resume. Mouse aiming emulates the right stick; sensitivity, smoothing, minimum stick output and invert-Y can be changed. This keyboard/mouse gameplay mode is for **single-console PS5 Remote Play**, not Cloud, Multi-view or Xbox.

<details>
<summary>Complete default PS5 keyboard/mouse bindings</summary>

| PS5 action | Default |
| --- | --- |
| Move forward / backward / left / right | W / S / A / D |
| Aim / right stick | Mouse movement |
| Cross | Space |
| Circle | C |
| Square | R |
| Triangle | E |
| L1 / R1 | Q / F |
| L2 / R2 | Right / left mouse button |
| L3 | Shift |
| R3 | Middle mouse button |
| D-pad | Arrow keys |
| Options | Tab |
| Create | V |
| PS | G |
| Touchpad click | T |

Click a binding in settings to reassign it, or use Reset bindings to defaults. Esc, F8, F11 and the Windows key are reserved. Ctrl + R remains the recording shortcut.

The on-screen keyboard uses a traditional QWERTY layout with Shift, Caps Lock, Backspace, Delete, cursor arrows, Space, Enter and Cancel. Enter commits the text; Cancel keeps the original value. Provider sign-in and Windows dialogs keep their own controls.

</details>

### Handheld touchscreen gestures

| On the native PS5 Remote/Cloud game picture | Action |
| --- | --- |
| Two fingers: tap / double-tap / drag | Emulate **one PS5 touchpad finger** for tapping, double-tapping or swiping. |
| Three fingers: **double-tap** | Send the PS button. One three-finger tap does not send PS. |
| One finger: double-tap | Toggle picture fullscreen. |
| One finger: tap or pointer movement | Reveal the playback controls. |

Gestures need a Windows multi-touch screen and can be switched off under **Settings → Controllers → Touch gestures**. Native menus/lists/settings support touch scrolling. Multi-view gestures target the selected console; a one-finger grid swipe changes the layout.

## Screenshots

Fresh captures of the shipped **1.19.51 Lite** UI use isolated demo consoles and the PS 30th Anniversary theme. They contain no private account, pairing credentials or live gameplay. The Xbox image was supplied by the developer and is an under-construction preview.

<details>
<summary>PS5 Remote Play</summary>

![PS5 Remote Play](https://github.com/user-attachments/assets/82c2944e-b43e-4980-a3a1-670e04ffb7f6)

</details>

<details>
<summary>Multi-view</summary>

![Multi-view — demo consoles](https://github.com/user-attachments/assets/7d097de9-cd09-45b0-823d-6a77423eb9ff)

</details>

<details>
<summary>Settings</summary>

![Settings — Appearance](https://github.com/user-attachments/assets/33296362-f123-4b32-aa57-e3c1127c3840)

</details>

<details>
<summary>Controller settings</summary>

![Controller settings](https://github.com/user-attachments/assets/a74731dd-6024-408b-b09d-21d9544d0b13)

</details>

<details>
<summary>Xbox preview — under construction</summary>

![Xbox preview — under construction](https://github.com/user-attachments/assets/90b92c08-3b1c-4f41-beab-3b07c70403da)

</details>

## Credits and source

**Developed by Ghozt910**, with development assistance from **OpenAI Codex**. GWEN means **Gaming World Entertainment Network**.

| Contribution | Credit |
| --- | --- |
| Remote Play protocol/media foundation | Rothen / chiaki-py and chiaki-ng contributors |
| Native PlayStation Cloud interoperability | tertiumndatur / chiaki-ngc and contributors |
| Controller colors and anniversary helpers | PSbridge 1.11.3 contributors |
| Interface and runtime | Riverbank Computing / PyQt6; The Qt Company and Qt contributors; Python Software Foundation |
| Video, audio and recording | FFmpeg and PyAV contributors |
| Controllers and native dependencies | SDL, hidapi, Opus, OpenSSL, curl and other bundled component contributors |
| Additional libraries and icons | NumPy, Requests, Pydantic, PyCryptodomeX and other bundled Python contributors; Font Awesome / Fonticons |
| Artwork and service marks | Sony Interactive Entertainment, Microsoft and the respective rights holders; Wikipedia/Wikimedia contributors where movie metadata is requested |

See **[CREDITS.txt](CREDITS.txt)** for the complete acknowledgements. The custom application/launcher source retains **AGPL-3.0-only**; third-party components keep their own licenses. The portable includes **Source**, build materials and **licenses**. GitHub's automatic repository source ZIP contains this repository's files; use the portable's bundled source for the application. Product images and trademarks have separate rights. No Sony/Microsoft affiliation or endorsement is claimed.

## Verification and support

**43 Lite checks passed**, along with managed portable startup, ZIP-content checks and package-hash verification. Physical ROG Ally X, game-specific feedback and provider/network acceptance remain separate from automated checks.

Portable SHA-256:

```text
b480274500790be4c93ffa8a082b1e5eab28cac1824bbd957a76bd5e2d5a63a9
```

For an issue, open **Settings → Diagnostics → Reports & support** and save a report while the problem is happening. Review it before sharing. Do not publish UserData, passwords, sign-in tokens or console pairing files.

The older Public installer and iPhone/iPad Xcode project remain on the [1.19.28 release page](https://github.com/Ghozt910/GWEN/releases/tag/v1.19.28). They are separate downloads and have not been replaced by this Lite portable.
