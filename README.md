# D2R Multigate Launcher

## Multigate 0.19.0 · December 31, 2026

[Installer](https://github.com/celloboy126/D2R-Multigate-Launcher/releases/download/v0.19.0/D2R-Multigate-Launcher-0.19.0-Setup.exe) · [Portable ZIP](https://github.com/celloboy126/D2R-Multigate-Launcher/releases/download/v0.19.0/D2R-Multigate-Launcher-0.19.0-Portable.zip) · [Checksums](https://github.com/celloboy126/D2R-Multigate-Launcher/releases/download/v0.19.0/SHA256SUMS.txt) · [한국어](https://github.com/celloboy126/D2R-Multigate-Launcher/blob/main/README.ko.md)

### Setting up a group

1. Keep a backup of your configuration and any customized mod folders. Close the old launcher before installing. Existing extracted mod folders need to be updated separately through the mod installer or a fresh extraction. Reapply personal edits after updating.
2. Configure each account, select its mod and check the launch arguments. Test one character first. Choose the account that will make or join games, then enable Follow for the other eligible accounts. Excluded, benched and parked accounts have their own participation rules.
3. For ordinary fillers, enable **Low-resource idle** in account details. Multigate gives a newly detected window ten seconds to finish starting up. Afterward it minimizes an inactive client when work permits. Switching to it or starting a workflow wakes it. Capture, active input and ongoing routines can hold it awake. The thumbnail idle marker follows actual automatic minimization.
4. Use **Ctrl+J** from an account already in the desired game to bring eligible followers in. Make/Join can start from gameplay, the lobby or character selection where configured. Help-panel entry is the default for applicable follower joins and takes precedence over the quest-panel exit route. Followers can submit together. Use the stagger setting if simultaneous submissions are too demanding.

### Entry timing and foreground controls

These are delays before checking the result of a submission. They do not delay sending Enter to the next eligible client. Lobby transitions are checked separately.

| Account | Help join | Other game entry | Later checks |
| --- | ---: | ---: | ---: |
| Active source | No added background delay | No added background delay | Workflow-specific |
| Active BO or Enchant support | 5 s | 3 s | 300 ms |
| Ordinary background account | 7 s | 5 s | 1 s |

Once the source is confirmed in-game, its buff sequence can run locally while followers load. Follow, Broadcast, maker/joiner, overlay, thumbnail and stopwatch controls are available during this wait. Starting another make/join sequence is still blocked. Keep the source focused. Stop Actions cancels the current operation. The reduced capture rate is intended to reduce frame and input interruptions when several clients are loading together.

### Background support and waypoints

Assign Battle Orders or Enchant, select the destination and configure movement bindings. Use the tested **1920 × 1200 client**, readable normal centered automap and English game UI for automatic travel. Unlock the act and waypoint first. Test one support before adding more. Enchant provides positioning only. BO can travel and cast outside town according to its selected delivery mode.

The support worker waits for a confirmed entry and a usable HUD. It can start before ordinary fillers finish. It registers visible map landmarks, walks the route, stops near the waypoint and calculates a click from a fresh frame. For the tested borderless layout it can temporarily align the background window under the current pointer, deliver the click and restore the window. It checks the waypoint panel, act tab and destination rows before selecting a destination. A manual pointer move can interrupt alignment. If travel stalls, check client dimensions, map visibility, English labels, key bindings and waypoint access first.

**Loot Filter travel is currently broken and defaults to off.** Leave “Use waypoint hotkey for support travel” unchecked under BO barb & enchantress setup. An existing saved opt-in is retained. This experimental shortcut concerns River of Flame. Normal waypoint clicks remain available.

### What changed in idle mode

Idle uses minimization. It does not suspend D2R, impose a hard RAM limit or change process priorities. The startup grace period avoids minimizing a window during its initial resize. If Windows briefly reports no foreground window on restore, the launcher allows a short settling interval. It does not repeatedly force windows behind the active game. An exact cropped borderless startup layout can be fitted back to the monitor. Force-windowed accounts are excluded from that correction. Performance still depends on the number of clients and the machine.

## Choosing a mod and using the automap

| Package | Best fit | Navigation in this release |
| --- | --- | --- |
| lowHDmain | Active play with substantial scene and effect reductions | Map overlay, symbols and in-world entrance cues |
| lowHDpartial | Active play with more terrain, walls and objects retained | Map overlay, symbols and in-world entrance cues |
| QoL | A mostly original HD presentation with targeted interface changes | Map overlay and symbols, without the added in-world chevrons and auras |
| lowHDfiller | A secondary client that needs little visual detail | No new navigation overlay |
| lowHDmin | A minimal client where visual information is a low priority | No new navigation overlay |

**For a filler using any of the five mods, turn off automatic automap opening on game entry in D2R's in-game settings.** Leave the map closed when the client is just occupying a slot. That avoids drawing the map and its visible layers on every frame. Background effects and other game work can still run. A support character that needs to navigate should use the normal centered map at readable brightness. Multigate may open it during travel.

**Online use carries risk.** Main, partial and QoL can reveal information outside the ordinary display. Treat those builds as uncharted territory for online play. The author considers min and filler lower risk based on experience with graphics reductions. Past experience cannot establish what Blizzard will permit. No version, file rename or launcher setting guarantees account safety. Use the unmodified game if you need to avoid mod-related risk.

[How to remove navigation or stop static areas filling in on entry](https://github.com/celloboy126/lowHD/blob/main/CLEANUP.md) · [Download all five packages](https://github.com/celloboy126/lowHD/releases/tag/v2026.12.31)

## How navigation works

**The navigation mod does not read D2R process memory.** It runs without Multigate. It ships as replacement game data and compiled graphics shaders loaded by D2R. There is no companion scanner opening the game process, reading character structures, following pointers or querying a server for the map. Like every shader, these programs read data in graphics resources supplied by the game. That distinction matters because the renderer can contain useful information that the ordinary interface never shows.

### Three different things you see on the map

1. **Preset geometry.** D2R builds levels from authored map pieces. The two copies of `global/excel/lvlprest.txt` in these mods enable the `AutoMap` field on additional presets. When D2R instantiates one of these pieces, it can put its geometry on the automap immediately. A fixed level can consequently look explored on arrival. In a generated level, the effect depends on which pieces the game has instantiated. The town tile artwork and the automap drawing rules are separate from this flag.
2. **Directions and destination symbols.** The modified light-processing passes use scene information supplied to the GPU. They recognize the camera and landing area, test candidate map layouts against observations, and use level-specific rules for rooms, connections, entrances and exits. For supported layouts, the shader code can infer a procedural map seed from the scene and reproduce relevant room-generation decisions. It can then predict a target before that target is visible. Known static targets use stored layout information. Observed waypoint locations and transitions between areas can refine the result. A direction line points toward a target. It does not guarantee a walkable path through the intervening terrain.
3. **Monsters, bosses and combat cues.** The monster, skill, stat, state and missile tables work together. Extra marker effects encode recognizable signals in the scene's light data. The shader looks for those signals and groups them by position. The resulting overlay uses dots and symbols for enemies, bosses, affixes and immunity information. The boss glyph replaces the old letter label. These indicators depend on the game supplying the corresponding scene data. An empty patch of map is no guarantee that it is safe.

### How the picture reaches the screen

The compute overrides `cs_light_bin_c.bin` and `cs_light_grid_c.bin` participate in the game's tiled lighting pipeline. The navigation work is folded into this pipeline. It writes compact records into space in the graphics buffers and retains limited history so a result can survive between frames. The lighting and attenuation stages carry the signals forward. The UI vertex and pixel shaders handle placement and drawing, translating map-relative positions into the current view and rendering the lines, markers and symbols. The five shader overrides must match the marker tables. Mixing versions can leave misleading symbols or missing effects.

For example, a fixed area can already have walls drawn because of its preset flags while a predicted exit is still being resolved. Conversely, the overlay can point through a blank part of a generated map. A monster dot is a separate observation again. Closing the automap hides its display. It does not undo preset discovery or unload the shaders. Removing only the preset overrides leaves the directional and monster systems installed.

**Limits.** An ambiguous landing, difficulty, changed game build, nonstandard layout, map scale or another mod replacing the same resources can produce a wrong direction or missing marker. Expect a short settling period after transitions. Verify the actual entrance before committing to it. Navigation here is the mod's display feature. Multigate's support travel is a separate feature that observes rendered window images, checks landmarks, and sends movement and interaction inputs.

Navigation was inspired by **gjy991229 on GitHub**. Other inspirations include Balance/taste12 and the contributors credited in each mod's modinfo file.

## Earlier releases and reference

## December 17 update

Multigate 0.18.18 refreshes all five bundled mods, improves scouting reliability and map startup, and reduces rendering and capture overhead.

## December 9 update

Multigate 0.18.17 fixes cold follower joins with empty game-name/password fields, improves background BO waypoint travel and help-panel join retries, and sends mass waypoint travel once. It also improves capture sharing and automatic tomb recognition and removes the experimental far-tele hotkey.

The mod release includes [d2r_downscale.py](https://github.com/celloboy126/lowHD/blob/main/d2r_downscale.py), a texture-downscaling utility with additional experimental functions. Review notes are included directly in the file; those notes do not change its behavior. Keep backups and review the options before processing a mod. The lightweight MPQ Converter remains included; lowHDpartial has demonstrated improved performance in true MPQ form in the author's testing.

Launch and manage your D2R accounts, share configurable macros, and set up
lowHD/QoL mods from one self-contained Windows tool.

By **celloboy126**, with Codex.

**[Download the latest release](https://github.com/celloboy126/D2R-Multigate-Launcher/releases/latest)**
— choose **Setup.exe** to install or **Portable.zip** to extract and run.

**0.17.9: [Secure online Make/Join](#new--secure-online-makejoin) · [한국어 빠른 설정](#한국어-빠른-설정)**

**[한국어 설치 및 문제 해결 안내](README.ko.md)**

**New in 0.17.10:** Regular follow verifies the full game name and can retry a game-unavailable error. Set the interval and limit under Configure → Make / join.

**New in 0.18.0:** Fresh mods, scouting and navigation improvements, more reliable make/join, and the bundled custom-mod compatibility guide.


## December 6 update

Fresh lowHD/QoL packages are bundled with Multigate 0.18.0. This update improves visual recognition, make/join reliability, navigation configuration, and lowHDpartial town surfaces and character-selection scenery. QoL restores the original in-game panels while retaining its quick make/join lobby, and omits redundant stock assets when layered over extracted data.

Scouting builds on recent groundbreaking work by Balance/taste12 on Inven on the Summoner arrow. Thanks to their work and the wider modding community.

- **MPQ tool:** the release includes the lightweight D2R MPQ Converter for packing/unpacking mod folders. **lowHDpartial has demonstrated improved performance in true MPQ form** in the author's testing; results depend on hardware and setup. Close D2R before converting/swapping a mod and retain a backup.
- **Support travel** uses ordinary waypoint clicks by default. The experimental Loot Filter travel shortcut is currently broken.
- Restart D2R after replacing mods. Keep partial on the lowest graphics settings. Preserve existing mod overrides when copying extracted assets.


## lowHD / QoL mod downloads

**Last updated: December 31, 2026.** Download the standalone mods from the **[lowHD/QoL release Assets](https://github.com/celloboy126/lowHD/releases/tag/v2026.12.31)**: [main](https://github.com/celloboy126/lowHD/releases/download/v2026.12.31/lowHDmain.zip), [filler](https://github.com/celloboy126/lowHD/releases/download/v2026.12.31/lowHDfiller.zip), [min](https://github.com/celloboy126/lowHD/releases/download/v2026.12.31/lowHDmin.zip), [partial](https://github.com/celloboy126/lowHD/releases/download/v2026.12.31/lowHDpartial.zip), or [QoL](https://github.com/celloboy126/lowHD/releases/download/v2026.12.31/QoL.zip). The launcher bundles all five variants. Its lowHDmin includes the Escape-menu fixes described below.

**November 12 refresh:** lowHDpartial ships 16 empty cinematic video/audio files to avoid copying about 2.15 GiB of duplicate assets during layering. All five variants include HUD/panel recognition markers and rectangular player-count markers.

## Interface previews

These previews are rendered from the actual interface with **fictional accounts
and sample TZ/D-Clone values**. Running statuses are simulated for demonstration.
No personal account information, private settings or live game screenshots are shown.

| Ember | Portal |
| --- | --- |
| [![Ember palette: sample account batch and compact TZ/D-Clone panel](screenshot-ember.png)](screenshot-ember.png) | [![Portal palette with pink and violet accents](screenshot-portal.png)](screenshot-portal.png) |
| **Moonlight** | **Forest** |
| [![Moonlight palette with cool blue accents](screenshot-moonlight.png)](screenshot-moonlight.png) | [![Forest palette with brown and green accents](screenshot-forest.png)](screenshot-forest.png) |

Click an image to view it at full size. Accounts can launch individually or in
batches; batch members are highlighted without changing the row layout.

<details>
<summary><strong>See Make/Join and support configuration</strong></summary>

The following panels show generic demo/default settings, not an author's profile.

![Make/Join configuration, online/offline modes and game-number defaults](screenshot-make-join.png)

![BO barbarian and enchantress configuration with fictional accounts](screenshot-support.png)

</details>

## Features

- Individual and batch account launching, region selection and shared macros.
- Configurable hotkeys, broadcasting, held input and live clickable thumbnails.
- Online make/join, follow, benching, exclusions and automatic or dedicated offline entry.
- BO support, positioning-only Enchantress and parking, with guarded visual recognition.
- Compact TZ/D-Clone information from [d2emu.com](https://d2emu.com).
- Bundled lowHDmain, lowHDfiller, lowHDmin, lowHDpartial and QoL mods.
- Four dark palettes, twenty interface languages and project-verified updates.

## New in 0.17.9

### New · Secure online Make/Join

**Enable it in Configure → Make / join → Make-game target → Online · secure panels.** This opt-in mode uses the in-game Party/Create and Help/Join panels supplied by the current bundled lowHD and QoL mods. Panel clients send keyboard shortcuts and paste the fields without OCR, badge checks, or screen captures.

1. Start each participating character in an online game with panels closed. From the title screen, you can use Broadcast to advance the accounts manually together, then turn Broadcast off.
2. In Make / join, match **Party panel hotkey** and **Help panel hotkey** to your in-game bindings. The defaults are **P** and **H**. You can also enable **Use the regular lobby workflow for the active host** for faster hosting.
3. Turn on Follow and press **Ctrl+Space**. Enter the exact destination game name and password the first time. Later presses increment and paste the full name. **Ctrl+J** brings followers into the last requested game. **Ctrl+Shift+Space** clears the session details so the next Ctrl+Space asks again.
4. Check the thumbnails or player count for arrivals. Secure panel clients submit the request without verifying that the server accepted it.

The panel interval is adjustable and defaults to 250 ms. Follower grace, stagger, parallel preparation, exclusions, and benching still apply. Routine Ctrl+Space overlays can be turned off while errors and reset messages remain visible.

### 한국어 빠른 설정

**설정 → 방 만들기 / 참가 → 방 만들기 방식 → 온라인 · 안정 모드 (패널)**을 선택하세요.

- 최신 lowHD 또는 QoL 모드를 사용하고, 참여할 캐릭터를 모두 온라인 방에 입장시킨 뒤 패널을 닫아 주세요. 타이틀 화면에서 시작한다면 브로드캐스트로 함께 입장한 뒤 브로드캐스트를 끄면 됩니다.
- **파티 패널 단축키**와 **도움말 패널 단축키**를 게임 설정과 맞추세요. 기본값은 **P**와 **H**입니다. 방장만 기존 대기실 방식으로 진행하도록 설정할 수도 있습니다.
- 따라가기 기능을 켜고 **Ctrl+Space**를 누르세요. 처음에는 만들거나 참가할 방 이름과 비밀번호를 직접 입력합니다. 이후에는 방 번호가 자동으로 올라갑니다. **Ctrl+Shift+Space**를 누르면 다음 Ctrl+Space에서 방 정보를 다시 입력할 수 있습니다.
- 패널 방식은 화면을 읽거나 입장 성공 여부를 확인하지 않습니다. 썸네일 또는 방 인원수로 입장을 확인해 주세요.

### Other improvements

- First in-game arrival now has up to 15 seconds for confirmation in regular Make/Join. Successful arrivals still advance immediately.
- Make/Join settings place follower grace and stagger side by side. Diagnostics remain available next to the language selector.
- Updated translations for secure Make/Join, related settings, and status messages, with a dedicated Korean wording pass.

## New in 0.17.8

- Fixed the bundled lowHDmin Escape menus so Save and Exit is selected by default and all Garden menu buttons share one keyboard focus group. Also corrected large-font party badge scaling and unavailable waypoint labels in lowHDmin.
- Improved follower exits for Ctrl+Space and Ctrl+J. The launcher checks that the Escape menu is open and Save and Exit is selected before submitting. A follower that cannot exit no longer prevents the others from joining.
- Reduced unnecessary waiting before follower preparation and added optional spacing between follower join submissions. Spacing defaults to off.
- Title-screen followers now use timed background keyboard input. Background Enter temporarily releases held Ctrl, Shift, and Alt. Diagnostics record title input and focus changes.

If you already have lowHDmin installed, apply the refreshed mod from the launcher and restart the affected Diablo II: Resurrected windows to load the updated layouts.

## New in 0.17.7

- Password verification now reads the full lobby field so a small first asterisk near the edge can be counted. With OCR enabled, the count must match the pasted password length.
- Added **Use OCR for game text** under Make/Join, enabled by default. Turning it off skips OCR reads and uses badge, clipboard, and pixel checks where available.
- Diagnostics now test Windows OCR on a generated image and report whether it was read correctly.

## New in 0.17.6

- Lobby joins verify that the password paste registered. D2R validates the actual password.
- Ctrl+J tries the saved password even if the on-screen mask appears to have a different number of characters.
- Parking can recognize the requested game by its name and password presence when the exact mask count is unclear. Repeat joins still reuse previously verified passwords.

## New in 0.17.5

- Follow uses the configured default game password when one is saved, even if the main account's lobby password field looks empty. The main account's Create password is left as entered.
- Ctrl+J's game-name recovery verifies the paste before returning focus to the main account.
- Launcher updates can refresh QoL already applied to extracted Direct-mode data. Enable bundled-mod updates and **Keep bundled QoL applied when updating**, then close all D2R windows.

## New in 0.17.4

- Followers and parked accounts reuse the lobby password after a successful join when the next game uses the same password. This skips focusing, pasting into, and checking the password field on repeat joins.
- First joins and password changes still verify the field. A join error resets reuse so the next attempt can enter the password again.
- Bundled lowHDmain files match the current mod. The [standalone mod downloads](https://github.com/celloboy126/lowHD/releases/tag/v2026.11.12) are unchanged.

## New in 0.17.3

- Fixed a clipboard timing issue that could paste a verification marker into the lobby game-name field.
- Verifies password entry before submitting and overlaps password-field checks across followers. A single follower has no extra fixed wait.
- Bundles the latest lowHDmain and lowHDpartial files alongside lowHDfiller, lowHDmin and QoL. All five match the [standalone mod downloads](https://github.com/celloboy126/lowHD/releases/tag/v2026.11.12).

## New in 0.17.2

- Updated lowHDmain and lowHDpartial packages.
- More reliable BO waypoint arrival recognition, with A, X and E as the default shout keys for new setups.
- BO casts and waypoint interactions wait for held modifiers. Outside-town waypoint opening tries a background click.

## New in 0.17.0

- Badge-first screen/panel recognition and compact player counters across all bundled mods, with legacy fallbacks.
- Automatic online/offline make-game detection, a separate preferred offline difficulty, and faster confirmed offline entry. Online lobby difficulty stays user-controlled.
- More reliable cold Ctrl+J game-name reading, panel cleanup, background startup and BO waypoint/shout handling.
- Refreshed lowHD/QoL downloads, updated translations, and make/join configuration refinements.

## New in 0.16.5

- More reliable screen recognition with outside thumbnails, short/wide windows and automatic layout recovery.
- Parking fixes for live maker/joiner changes, stale lobby fields, failed joins and support handoffs.
- Solo commands preserve unrelated accounts' idle states.
- Clearer diagnostics privacy wording and small About refinements.

## New in 0.16.4

- Private diagnostics and feedback, optional reviewed attachments, and replies in the launcher.
- Capture/calibration improvements for Windows 10 and different window borders/scaling.
- Faster active make/join startup and shared follower grace timing.
- Reliable reopening from shortcuts, expanded language packs, and clearer hotkey guidance.

## New in 0.16.3

- Per-account low-resource idle with automatic script/observer wake-up.
- More reliable autonomous parking, title-screen startup, and retries while waiting for the host.
- Live parking timing controls and cleaner account selection.
- Faster repeated follower joins and hardened waypoint-panel recovery.

## New in 0.16.2

- Optional clickable, highlighted account rows that replace the Details button; disabled by default.
- Game window titles can use the original title, launch number, or account label.
- Optional lowHDpartial expansion from already extracted game data; only missing files are copied.
- More reliable parking, improved support routes and background waypoint controls.
- All five November 5 mod packages bundled.

## Getting started

Install **Setup.exe**, or extract **Portable.zip** and run
**D2RMultigateLauncher.exe**. No separate .NET or AutoHotkey installation is needed.
The launcher requests administrator permission for its game-window operations.
Add accounts, set their region and arguments in Details, and launch individually
or by batch. Configure opens expandable settings; the language selector stays at
the lower right. Source-code archives generated automatically by GitHub are not
the launcher download. This public repository contains binaries and documentation.

The five bundled mod packages match the checksum-verified
[lowHD/QoL release](https://github.com/celloboy126/lowHD/releases/tag/v2026.11.12).

## Compatibility and script behavior

Both built-in online make/join modes check visible game screens. Learning uses
small-region pixel/pattern checks and occasional local OCR. Custom deterministic
macros are also available. No game-process memory is read or written, and no game
code is injected. This is not Blizzard approval or a guarantee against enforcement;
read **Configure → How scripts operate** and choose which features to use.

Automatic support navigation currently requires **1920 × 1200**, with a readable normal centered automap and English game UI. Authored town-to-waypoint routes for Acts I–V and all waypoint destinations are enabled, along with Act I just outside town. Other resolutions are unsupported for automatic support travel. Enchantress positioning can also stay in towns; **automatic Enchant casting remains disabled**. Changes wait for the next scripted game entry. Town waypoint opening and panel selection use background clicks; the game's own panel-opening cursor shift is immediately reversed. Older interaction fallbacks may briefly borrow the pointer. Unavailable acts/waypoints show an error and select Act I outside for the next game. Make/join has broader calibration support than support navigation.

Language packs include advanced operating help; community review is welcome and
untranslated messages fall back to English.

For offline play, select Offline Hell, Offline Nightmare or Offline Normal.
Normal sends Enter only for characters without a difficulty selector. Switch
back to Online before using an online character.

## Settings and updates

Settings remain in `%APPDATA%\D2RSuite\Preview`. Updates and uninstall preserve
them. Login secrets use the current Windows user's protection and do not transfer
automatically to another Windows account or computer. Game files change only
through the corresponding mod install or extracted-data operation.

The launcher checks for updates at startup and shows brief change notes. Updates
require a project-signed manifest and matching installer SHA-256. This is separate
from Windows Authenticode signing: Windows may show **Unknown publisher** because
there is no commercial Windows publisher certificate. Download the initial copy
only from this project's official releases; no security settings need disabling.
Uninstall removes launcher files and shortcuts, not profiles, game files or mods.

## Contact and credits

**Discord:** [celloboy126](https://discord.com/users/754143383978508379)
for suggestions, bug reports and language requests. Include version, mod,
resolution, action and error text; never post passwords, login tokens or profiles.

Built by celloboy126 on jsp / Nexus Mods / Traderie, with Codex. Inspired by
shupershuff's D2R launcher, Gimli's Tinymod, [miniS](https://www.caimogu.cc/post/2345582.html) by [老司机阿猫](https://www.caimogu.cc/user/560236.html) on Caimogu, numerous modders on
inven. Third-party notices are included in the package's `licenses`.

Optional support: [Venmo @celloboy126](https://venmo.com/celloboy126).



## Optional lowHDpartial expansion

After installing partial and extracting game data, use **Configure → lowHD / QoL mods → Copy extracted data into lowHDpartial**. The launcher previews missing-file count and disk space. It copies from `Data/global`, `Data/hd` and `Data/local`, preserving every existing partial asset, empty override and mod build marker. No other mod is expanded. Launch with `-mod lowHDpartial`; `-direct` is not needed. This can use tens of GB of additional disk space. A permitted bundled-mod update replaces the mod folder, so update extracted data and repeat the copy afterward. Loading improvements depend on storage and the assets being used.

## Custom mod compatibility

Open **Custom mod make/join compatibility guide** in Make/Join → Details & Behavior, or read [the guide online](docs/CUSTOM-MOD-MAKE-JOIN.md). The guide is included with installer and portable downloads.
