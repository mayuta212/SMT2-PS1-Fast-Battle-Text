# Technical notes — EXP06

## Goal

Reduce the time taken to finish battle log messages in the Japanese corrected PlayStation Game Archives release, without raising the overall game speed. This is a runtime PS1 halfword-write code, used through CWCheat POPS.

## Patch design

Runtime inspection showed a separate blocking text update loop around `0x8008B474`. In a RAM snapshot taken during a battle message, the stack contained return addresses `0x8008B54C` and `0x8008B584`, consistent with that loop being used. Changes to another text path around `0x800544F4` (EXP04) did not noticeably speed the battle logs in the reported test.

EXP05/06 modifies the blocking loop:

- Remove its per-character countdown mask.
- Initialize a bounded batch counter at `0x8008B504` once for each eligible update.
- Process the ordinary character via the game's existing decoder and renderer; reuse the updated message pointer.
- If the decoded control-word bit `0x4000` is set, or the end marker `0xFFFF` is reached, return to the native control/end handling instead of continuing the inner loop.
- Otherwise send additional ordinary characters, up to the configured cap, before returning to the normal frame-service path.
- Preserve the global-base register used by the exit path by using the equivalent saved base register there.

The 12 PS1 halfword writes are in [EXP06.txt](../codes/EXP06.txt). The immediate at `0x8008B504` equals the batch cap minus one. EXP05 = 7 (8 characters), EXP06 = 31 (32 characters).

The instruction encodings and pre-patch words of this patch were checked against all three runtime RAM snapshots collected for investigation. Branch target and bounded-loop behavior were checked statically. User testing on real PSP hardware confirmed that the 32-character build substantially improved battle message flow.

## Limitations

- The patch is intended for the tested Japanese Game Archives edition. Other disc revisions, region variants and emulators require separate verification.
- The altered routine may also be called from non-battle contexts. The code does not enforce a battle-only game-mode predicate.
- The original per-character timer is bypassed; this does not eliminate all message control or animation waits. Global gameplay speed was not deliberately changed; timings outside the tested gameplay were not measured.
- Larger batches can stress text buffering or rendering. 32 is the current tested setting, not a guarantee for all possible messages.
- Disable the code and restart to restore the original executable instructions. Never enable the UNKNOWN fallback for an unrelated game.

## Revisions

| Experiment | Result |
| --- | --- |
| EXP04 | Batch acceleration of a different text path; battle logs still slow |
| EXP05 | Targeted the blocking message path; maximum 8 characters; effective in battle |
| EXP06 | Increased batch limit to 32; battle text flow substantially improved in PSP testing |

No original executable, copyrighted assets or RAM dump files are published here.
