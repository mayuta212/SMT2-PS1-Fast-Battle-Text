# SMT2 PS1 Fast Battle Text

[日本語](README.ja.md)

A PlayStation (PS1/PSX) cheat code for the corrected Japanese version of **Shin Megami Tensei II** that reduces battle message delays without a global game speed-up.

## Cheat code — EXP06 (fast battle text)

```text
8008B4FC 0000
8008B504 001F
8008B506 2416
8008B55C 4000
8008B55E 3082
8008B570 1023
8008B572 02C2
8008B574 FFF0
8008B576 1C40
8008B578 FFFF
8008B57A 26D6
8008B596 AE54
```

[Download plain-text codes](codes/EXP06.txt)

Apply all 12 lines together using a PS1-compatible cheat device or emulator that supports this code format. Tested on the Japanese Game Archives edition (NPJJ-00435) using CWCheat POPS on a real PSP. Other versions and devices are not yet verified. Back up your save before trying the code.

The patch processes up to 32 ordinary characters per update, retaining message control and end-marker handling. It does not deliberately alter the game clock, gameplay speed or animation speed.

## Compatibility

| Environment | Status |
| --- | --- |
| Japanese PlayStation Game Archives edition (NPJJ-00435), PSP-3000, 6.61 ARK-5, CWCheat POPS | EXP06 tested in gameplay; noticeably faster battle logs |
| CWCheat POPS reporting game ID `UNKNOWN` | Database loading and EXP06 tested |
| Normal recognized ID entry (`NPJJ_00435`) | Provided, not independently tested |
| Physical PS1 discs, other revisions or emulators | Not tested |

This is the corrected Japanese Game Archives edition. Do not assume the original buggy PS1 release or the SFC version is compatible. Long-term stability and other text call sites have not been exhaustively tested.

## Optional: PSP / CWCheat database

1. Back up your existing `ms0:/seplugins/cwcheat/cheatpops.db` and your game save.
2. Download [the ordinary-ID database](codes/cheatpops.db). If CWCheat actually displays `UNKNOWN` **for this game**, use [the UNKNOWN fallback](codes/unknown/cheatpops.db) instead.
3. Merge the relevant entry into your existing database, or replace it if you do not need other entries. Keep separate backups.
4. Fully restart the game, open CWCheat POPS, select **Fast Battle Text (EXP06, 32 chars)**, then enable cheats.
5. To remove the patch, disable it and fully restart the game. Disabling a continuously applied instruction patch alone may not restore the original instructions.

**Important:** `UNKNOWN` is not a unique game identifier. Never enable the fallback in another game. Do not combine this patch with other codes that change the same instructions or global game speed. Enable only for the intended Japanese release.

## Tune text speed

Edit the value of `8008B504 001F` (EXP06). In a CWCheat database, this is `_L 8008B504 001F`:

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
