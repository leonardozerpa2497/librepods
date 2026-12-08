# Fork patch ledger (branch `fold/main`, base upstream `v1.0.4`)

Personal build for one unrooted Galaxy Z Fold8 Ultra (One UI 9) with AirPods 4 ANC. A patch stays only while
upstream lacks it. "On device" is filled after the test on the phone.

| # | Commit subject | Source | Serves | On device | Retire when |
|---|---|---|---|---|---|
| 1 | fix crash when the activity is destroyed before the service is bound | marcoilla c761948e | stability | pending | upstream fixes the crash |
| 2 | allow Galaxy S26 on One UI 9 without root (Samsung socket creation, fd=-1) | miner7222 a6be5702 (upstream PR 744) | disconnections on Samsung | pending | PR 744 merged |
| 3 | Resume media after a takeover | miner7222 1675826d (upstream PR 792) | Mac to phone switch | pending | PR 792 merged |
| 4 | Re-check playback after a debounced callback burst | miner7222 dc0a4064 (upstream PR 790) | Mac to phone switch | pending | PR 790 merged |
| 5 | treat untyped media as media; take over on unknown state only when worn | miner7222 0aed1dec (upstream PR 820) | Mac to phone switch | pending | PR 820 merged |
| 6 | fix battery shown as 127% and make reconnections more reliable | marcoilla ee8fa21d (ported; AACP last-known-level hunk dropped, helper not in v1.0.4) | battery, disconnections | pending | upstream issue 614 fixed |
| 7 | do not ship Xposed module files | own (upstream issue 970) | unrooted hygiene | pending | issue 970 fixed |
| 8 | docs: fork patch ledger | own | bookkeeping | n/a | never (fork only) |
| 9 | port the unknown-state takeover check to this base (status read once, media only, no status = refuse) | own, completes row 5 | Mac to phone switch | pending | PR 820 merged |
| 10 | review fixes for rows 3, 4 and 6 (reader releases its own socket, one cancellable reconnect job, quiet intermediate attempts, takeover expiry clears its flag, unknown battery keeps the last level) | own, from the independent review | disconnections, battery | pending | with rows 3, 4, 6 |
| 11 | add JUnit so the cherry-picked unit tests run | own (same line as miner7222) | verification | n/a | with row 5 |
| 12 | keep screen content at a readable width on wide windows | own (upstream issue 772) | foldable layout | pending | issue 772 fixed |
| 13 | narrow the emphasized fonts | own, owner request 2026-12-08 | foldable layout | pending | never (owner taste) |
| 14 | bump fork build number | own | identification | n/a | never |
| 15 | connection popup shows the connected model's artwork; battery row spacing and bottom padding | own, owner request 2026-12-08 | foldable layout, UI | pending | upstream popup supports non-Pro models |
| 16 | compact top notice; both notices use the saved model's artwork; popup battery row centered | own, owner request 2026-12-08 | UI | pending | upstream notices support non-Pro models |
| 17 | smaller bottom popup (320 dp card, shorter); top notice at most 300 dp wide | own, owner request 2026-12-08 | UI | pending | never (owner taste) |
| 18 | gaps between both notices and the screen edges | own, owner request 2026-12-08 | UI | pending | never (owner taste) |
| 19 | mark fork builds with a -fold.N version suffix | own | identification | pending | never (fork only) |

Rollback: `adb install -r <previous apk>` (same signing key keeps the app data).
