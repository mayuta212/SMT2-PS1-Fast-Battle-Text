# SMT2 PS Fast Battle Text

[日本語](README.ja.md) | [Raw PS1 codes](codes/EXP06.txt) | [Technical notes](docs/technical-notes.md)

A small runtime quality-of-life patch for the Japanese PlayStation version of **Shin Megami Tensei II**. It reduces battle text typing delays and processes up to 32 ordinary characters per update while retaining message control handling.

Unlike global speed-up codes, it does not change the game's clock or deliberately accelerate gameplay or animations.

## Compatibility

| Environment | Status |
| --- | --- |
| Japanese PlayStation Game Archives edition (NPJJ-00435), PSP-3000, 6.61 ARK-5, CWCheat POPS | EXP06 tested in gameplay; noticeably faster battle logs |
| CWCheat POPS reporting game ID `UNKNOWN` | Database loading and EXP06 tested |
| Normal recognized ID entry (`NPJJ_00435`) | Provided, not independently tested |
| Physical PS1 discs, other revisions or emulators | Not tested |

This is the corrected Japanese Game Archives edition. Do not assume the original buggy PS1 release or the SFC version is compatible. Long-term stability and other text call sites have not been exhaustively tested.

## Install on PSP

1. Back up your existing `ms0:/seplugins/cwcheat/cheatpops.db` and your game save.
2. Download [the ordinary-ID database](codes/cheatpops.db). If CWCheat actually displays `UNKNOWN` **for this game**, use [the UNKNOWN fallback](codes/unknown/cheatpops.db) instead.
3. Merge the relevant entry into your existing database, or replace it if you do not need other entries. Keep separate backups.
4. Fully restart the game, open CWCheat POPS, select **Fast Battle Text (EXP06, 32 chars)**, then enable cheats.
5. To remove the patch, disable it and fully restart the game. Disabling a continuously applied instruction patch alone may not restore the original instructions.

**Important:** `UNKNOWN` is not a unique game identifier. Never enable the fallback in another game. Do not combine this patch with other codes that change the same instructions or global game speed. Enable only for the intended Japanese release.

## Tune text speed

Edit the value of the line `_L 8008B504 001F` (EXP06):

| Value | Maximum ordinary characters processed in a batch |
| --- | ---: |
| `0007` | 8 (EXP05; tested) |
| `000F` | 16 |
| `001F` | 32 (EXP06; tested) |

The numbers are batch limits, not measured frame-rate multipliers. If there is a freeze, garbled text or other unexpected behavior, stop, restart the game with the patch disabled, and try a smaller limit. The patch stops its inner loop on message control tokens or end markers.

## Development

The patch was derived from inspection of runtime RAM and iterative testing on a real PSP. The [technical notes](docs/technical-notes.md) explain the approach and known limits. Related work consulted during research: [Roman215's SMT2 PSX translation project](https://github.com/Roman215/smt2-psx-translation). This is a standalone runtime code, not the translation patch.

No ROM, EBOOT, game assets, or RAM dumps are distributed. The game and its trademarks belong to their respective rights holders.

Bug reports with the game edition, hardware, CFW, CWCheat ID, and symptoms are welcome.
