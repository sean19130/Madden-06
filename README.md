# Madden 27 (2006 Edition) v1.0

**A modern football experience built on the classic Madden NFL 06 for PlayStation 2.**

Madden 27 (2006 Edition) brings the 2026 NFL season to Madden 06, with updated rosters, HD visuals, refreshed presentation and improvements to gameplay and Franchise mode, while preserving the classic PS2 experience. The optional Historical Collection also lets you revisit NFL seasons and drafts from 1987 through 2026.

## Choose Your Football Era

| Collection | Description |
| --- | --- |
| Madden 27 (2006 Edition) | Modern NFL rosters, portraits and presentation |
| Historical Collection | Historical rosters and draft classes (1987–2026) |

Install the base mod first, then choose the roster collection you want to play.

## Downloads

Get the release files from the [GitHub Releases page](https://github.com/sean19130/Madden-06/releases).

### Essentials v1.0

The initial release contains five downloads needed to set up the mod. The player portraits are packaged separately from the main texture pack.

| Download | Description |
| --- | --- |
| Delta Patcher | Windows utility for applying the xdelta patch |
| Madden 27 (2006 Edition) `.xdelta` | Game modification patch |
| HD texture pack | PCSX2 replacement textures for uniforms, stadiums, menus and presentation |
| Player portrait pack (Put into replacements folder) | Matching player portraits, supplied separately |
| Roster memory card `.ps2` | Updated roster save for PCSX2 |

### Monthly Roster Updates

| Download | Description |
| --- | --- |
| Updated roster memory card `.ps2` | Latest roster update |
| Updated player portrait pack (Put into replacements folder) | Matching portraits for the updated roster |
| Updated `.xdelta` (only when needed) | Included only when the game ISO has changed |

Returning players should retain their existing patched ISO and full texture pack. For roster-only updates, install the new memory card and matching portrait pack; there is no need to repatch the ISO or download the full texture pack again. Back up existing saves and textures before updating. If an updated xdelta is included, follow the release-specific patching instructions.

### Historical Collection — 1987–2026

Explore 40 years of NFL history with historical rosters and draft classes converted for PlayStation 2.

| Download | Description |
| --- | --- |
| Historical rosters (1987–2026) | Choose a historical season to play |
| Historical draft classes (1987–2026) | Import historical rookie classes during Franchise mode |

Historical player portrait packs are not included.

**Switching to historical rosters:** Back up your modern memory card and Portraits folder. Install the desired historical roster save on a separate compatible memory card, load it in-game and start a new Franchise. Import the desired historical draft class at the game's draft-class import prompt. Move the modern replacement `Portraits` folder outside the replacements directory to avoid mismatched custom portraits. The base patched ISO and general HD textures can remain installed; historical rosters do not require repatching the ISO. Modern schedule, playoff, team branding and other base-mod features may remain in effect.

To return to the modern experience, restore your modern memory card and matching player portrait pack.

<!-- Update asset filenames and links after uploading. If Delta Patcher is not redistributed, link to its official releases instead. -->

## What's New

### Madden 27 (2006 Version)

- Updated Rosters & Coaches
- Modern 18-Week Regular Season (17 Games per Team, 1 Bye Week)
- Modern 14-Team Playoff Format (7 Teams per Conference)
- Updated & Revamped Menu Video
- Direct NCAA Next Draft Import
- Player Appearance Editing Unlocked
- Player Attribute Editing Unlocked
- Player Position Editing Unlocked
- Improved Draft Position Distribution
- Player Portraits
- Updated Stadiums
- Updated Uniforms
- Updated Loading Screen Players & Stats
- Improved Franchise Sim Stat Logic
- Improved Kick Meter Speed
- QB Vision Disabled for CPU (Optional for Human Players)
- Best of Tony Bruno Show (Merged clips from 2005-2007)
- Revised Body Size Proportions

## Installation

### 1. Requirements

- Your own clean USA copy of Madden NFL 06 (SLUS-21213) in ISO format, matching the required patch source.
- [PCSX2](https://pcsx2.net/) with a compatible PS2 BIOS obtained from your own console.
- For initial installation: Delta Patcher, the xdelta patch, the roster memory card, the HD texture pack and the separate player portrait pack.
- [7-Zip](https://www.7-zip.org/) or another compatible archive extractor.
- Sufficient free storage to retain the original ISO and an additional patched copy, plus the extracted textures.

**Required original ISO SHA-256 (Madden NFL 06 USA, SLUS-21213):**

```text
B5480CC101AA4E81DCF00CD3547B93823A809D42D45394159127B497EE85690D
```

**Patched ISO SHA-256 (Madden 27 (2006 Edition) v1.0):**

```text
6B134B3325573F2E499E7309B276CE4E180B379D7E6D66D98E231E1B42F61FC4
```

On Windows, use PowerShell to verify the ISO before and after patching:

```powershell
Get-FileHash "C:\Path\To\YourGame.iso" -Algorithm SHA256
```

Compare the original ISO against the first checksum and the patched ISO against the second. SHA-256 values are case-insensitive.

### 2. Apply the game patch

1. Make a separate copy of your clean ISO. Keep your original ISO untouched.
2. Open Delta Patcher.
3. In **Original file**, select the ISO copy.
4. In **XDelta patch**, select the downloaded Madden 27 (2006 Edition) `.xdelta` file.
5. Click **Apply patch**. Keep checksum verification enabled if offered.
6. After a successful patch, rename the patched ISO `Madden 27 (2006 Edition).iso` if desired.
7. Add the folder containing your patched ISO to PCSX2's game library.

If the patch fails, confirm your original ISO matches the required source. Do not apply the patch twice or force a checksum mismatch.

### 3. Install the roster memory card

1. Close any running game in PCSX2.
2. Open **Settings > Memory Cards** and browse to the memory card directory.
3. Copy the supplied `.ps2` file into that directory without overwriting your existing cards.
4. Select the supplied card for Slot 1.
5. Launch Madden 27 (2006 Edition) and load the included roster through the game's load menu if it does not load automatically.
6. Start a new Franchise using the updated roster for the intended experience.

Back up your own saves before changing memory cards. Existing Franchise saves do not automatically inherit all roster and database changes.

### 4. Install the HD texture pack and player portraits

1. Download [Texture Pack.7z](https://github.com/sean19130/Madden-06/releases/download/v1.0/Texture.Pack.7z) from the Essentials release and extract it using 7-Zip or a compatible extractor. If you use **Extract to Texture Pack**, open the resulting `Texture Pack` folder and locate the `SLUS-21213` folder inside.
2. Open PCSX2's data directory (Tools > Open Data Directory), or locate your emulator's configured textures directory.
3. Copy only the `SLUS-21213` folder into the emulator's `textures` folder, preserving its three subfolders: `alternames`, `dumps` and `replacements`. The final replacement texture path must be `textures/SLUS-21213/replacements/`. Do not copy the outer `Texture Pack` folder or create a second nested `SLUS-21213` folder. If you previously extracted the older archive into `SLUS-21213/SLUS-21213/`, move the inner folder to the emulator's `textures` directory instead.
4. Extract the separate player portrait pack. Place the supplied `Portraits` folder directly inside `textures/SLUS-21213/replacements/`, preserving its contents and folder structure. Do not put the archive itself into the replacements folder.
5. In PCSX2, right-click Madden 27 (2006 Edition) and open **Properties > Graphics > Texture Replacement** (labels may vary by version).
6. Enable **Load Textures**. Use a hardware renderer and disable texture dumping unless you are making your own pack.
7. Boot or restart the game to check the updated textures.

For future roster updates, back up the old `Portraits` folder outside the replacements directory, then install the new matching `Portraits` folder in its place. Keep the other texture folders intact.

Example folder layout:

```text
PCSX2 data directory/
├── memcards/
│   └── Madden 06 - December.ps2
└── textures/
    └── SLUS-21213/
        ├── alternames/
        ├── dumps/
        └── replacements/
            ├── Portraits/
            └── [other supplied texture folders and PNG files]
```

## Recommended emulator settings

- Use a recent compatible PCSX2 build and a hardware renderer.
- Enable texture replacements.
- Increase internal resolution to suit your hardware; lower it if performance suffers.
- Begin with default game settings and avoid stacking unrelated patches or old cheat files.

<!-- Add tested renderer, resolution, deinterlacing, and any required PNACH instructions here once verified on the final release. -->

## Troubleshooting

| Problem | What to check |
| --- | --- |
| xdelta fails | Clean source ISO, correct region/revision, matching checksum |
| HD textures are missing | Game serial, replacement folder nesting, hardware renderer, Load Textures enabled |
| Roster is not updated | Correct memory card in Slot 1; load roster in game |
| Franchise uses old data | Start a new Franchise with the updated roster |
| Game freezes or crashes | Test a clean patched ISO, disable unrelated cheats and old replacement packs, report exact steps |

## Known limitations

- This is a community mod of an older game, not a new official Madden release.
- Some historical and alternate uniform textures may retain original artwork.
- Long-term Franchise stability, all kick types, and every alternate texture have not been exhaustively verified.
- The separate Customizer is not included in this release.

## Support and feedback

Report bugs through [GitHub Issues](https://github.com/sean19130/Madden-06/issues). Include your PCSX2 version, game mode, steps to reproduce the issue and screenshots if possible. Do not upload your original ISO, BIOS or personal save data to an issue.

## Credits

- **Mr. Alex** — Stadiums, Uniforms, Texture Mods, Gameplay patches
- **Joshua Blackstone** — Roster Building Blueprint.
- **Antdroid, JDHalfrack & NCAA/Madden Next Team** — DB Editor & textures.
- **Roger Jinx** — Roster and Portraits.
- **FI/FF Modders** — Information contributing towards database editing.
- **PCSX2 team** — PlayStation 2 emulator and texture replacement support.
- [Marco Calautti / Delta Patcher contributors](https://github.com/marco-calautti/DeltaPatcher) — patching utility.

### Historical Collection credits

- Rosters converted to PS2 using files from Footballidiot, Roger Jinx, Fang, NFLDraftBuzz, MaddenRatings, Flashback Football Community, Madden Modding Community.

## Disclaimer

Madden 27 (2006 Edition) is an unofficial fan-made modification and is not affiliated with or endorsed by Electronic Arts, EA Sports, the NFL or their partners. All third-party trademarks and assets remain the property of their respective owners. No original game ISO or PS2 BIOS is provided. Users must supply their own legitimate game copy.

## Useful links

- [PCSX2](https://pcsx2.net/)
- [PCSX2 memory card documentation](https://pcsx2.net/docs/configuration/memcards/)
- [Official Delta Patcher project](https://github.com/marco-calautti/DeltaPatcher)
