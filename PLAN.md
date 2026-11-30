# PLAN — render 33.3 ms (30 fps) → Smooth Motion 2× → 60 presented

**Goal (HANDOFF line 4836):** 33.3 ms rendered at 30 fps, FG doubles to 60. Every ms off the render is fps now.
**Base is now upstream foxhound v0.8.1** (tag `v0.8.1-base`, commit `6c67166`), merged as `0754bc7` on 2026-11-29:
v0.8/v0.8.1 already rewrote the shadow/watch/host/descriptor lanes we were hand-tuning (JournalRead/
`nothing_new_in`, `ahead_contains`, `written_fast`, `Copied` + `plan_stale`/`take_all`). Local work is preserved
on branch `local/wip-20261129` (`42670f1`) + `/tmp/foxhound-safety`; the additive modules not upstreamed
(`frametime.rs`, `overlay.rs`, `popwatch.rs`, `inplace.rs`, audio) survive the merge. Re-baselining against
v0.8.1 now (cold shader recompile for the new tree).
**Prior baseline (diag, HANDOFF 10505):** 73.4 ms = 57.0 prepare + 2.6 GPU + 11.1 copy-back (pre-v0.8.1).
Inside prepare: copies 31.2 ms (11 ms memcpy + ~20 ms bookkeeping), textures 2.6 ms, other ~23 ms.
**Gap to close: ~40 ms.**

## Method (HANDOFF rules, line 4858 + 10440)
- One cell at a time. Control + one switch/change, matched draws. Keep only if median AND p95 beat control.
- `wt/check.ps1` before every build; diag build only for counters (not comparable to release).
- Reboot after any `nvlddmkm` Event 153. Only `-More` sets a switch (play-foxhound.ps1:106).
- Before each cell: grep HANDOFF for the lever to confirm it is not already closed.

## Already closed — do NOT redo
- Journal snapshot per flush (my 2026-11-29 attempt): timer still charges BTreeMap scan; journal unchanged 3.5–4.9 ms vs 3.8; reverted.
- Shadow lock batching `nothing_new_batch` (10379): neutral.
- Guard-refresh coalescing (7435): ask is cheap, anyx 121 ms frame.
- Card-memory copies / `touchedq` (6602); fills by volume (4879); copy-plain / watch4k / constants (4234–4300).
- Texture aliasing, disk cache, `CARD_BUFFERS=0`, fallback path (10314), PCIe ceiling (10272).
- `CARD_AWAKE`: already ON by default (10445); card 82–84 % busy, 8 ms idle — leave alone.
- `VICTORY_INPLACE` 1+2, `CARD_COPIES`, all `PORT_*`, `FILLS_PARALLEL/JOIN/SHARE`, `SCRATCH_SAME`,
  `MERGE_RUNS`, `RELAY_WIDE_MERGE`, `PARALLEL_SEGMENTS`, `GUARD_HOT`, `LATE_WAIT_LISTS`, `WINDOW_REBAR`,
  `CARD_REHASH_RUNS`.
- **Lever #3 `VICTORY_ASK_RANGED`** (skip journal when `ranged` == current asking): tested 2026-11-29, matched-draw
  A/B — journal ns/ask 623–698 vs control 718–895 = ~0.7–1.5 ms, frame-level confounded (lighter scene + GPU
  storm). **Reverted** (under ~1 ms / within noise). See HANDOFF 2026-11-29 cell.
- **Frame-level range join `VICTORY_FRAME_JOIN`** (join the frame's accumulated declared ranges before `hand_back`):
  tested 2026-11-29, matched declared-bytes (~18.7–19.2 GB) — pieces 382–397→293–302, hash passes 220–232→149–155,
  but **compare passes 368→370 unchanged** and change run GPU-bound. **Reverted.** See HANDOFF 2026-11-29 cell.

## Open levers, in priority (by size, doc-referenced)
1. **Refresh range/watch COUNT** — HANDOFF 10505: "the next lever is the number of refresh ranges and
   watches, not the bytes and not copy-back. Nothing else is within 11 ms." ~9,000 asks/frame, 99.4 %
   find nothing. Investigate: where the 9,000 come from (heap buffer views once a frame), what fraction
   can be dismissed without the journal, whether ranges can be coalesced by region. Code + cell.
2. **Journal #3 (10497):** skip the journal when `ranged` is the asking in progress — taken whole this
   asking. Upper bound ~1–2 ms. Small; do only if it pairs with (1).
3. **Copy-back 11.1 ms** — read the readback path; what is copied back and why. Potential unknown.
4. **"Other prepare" ~23 ms** — fills / heap pass / descriptor sync / planning. Instrument to split, then
   attack the biggest. (Era-2 ledger items here are mostly closed; verify each against HANDOFF first.)
5. **`PIPELINE_WAIT_MS=0`** — already ran inconclusive (223627, "0 being made"). Needs unseen-content walk
   + p99 tail. Parked; low expected value.

## Honest arithmetic
Even eliminating ALL copies (31.2 ms) leaves 42 ms. 33.3 ms needs cuts across copies, copy-back, and other
prepare simultaneously. This is a long sequence of small wins, each measured; no single lever reaches it.

## Measured control (2026-11-29, log foxhound-20261129-032150.log)
Matched ~5,700–6,100 draws (game driven unattended, one instance, killed clean):

    43.8 ms/frame = 34.0 preparing (copies 18.0 ms 56.9 MB, textures 0.8) + 1.0 GPU + 5.6 copy-back
    asking: 8,388 ranges in 8.6 ms (1.0 us each), 7,245 dismissed, 1,143 copied
    inside asking: journal 5.7 ms, block bits 0.3, page scan 0.2, 7,917 asks (788 ns)
    moving: 7.7–8.2 ms for 71–76 MB (9.2 GB/s)
    submitting-thread split (41.8 ms): asking 3.9, lists' steps 22.9 (refreshes 16.3 in 39 flushes of 8,165 / 7,098 dismissed; copies+fills 3.5), copies in card memory 6.4, planning on card 4.9, sending 1.5

**Draw-scaling insight:** 43.8 ms @ ~5,700 draws vs 73.4 ms @ ~9,500 draws ⇒ ~7.7 us/draw. The goal line
is "~33 ms at 4,300+ draws" — at ~4,300 draws this build extrapolates to ~33 ms. So the headline 73.4 is a
heavy-scene number; the goal is draw-count-sensitive. Next cells must record draws and compare at matched draws.

## v0.8.1 measured (2026-11-29) — reference, NOT a baseline
Same console, same switch list as the 03:21 control (v0.8.1's own `FAULT_UNLOCKED`/`STORE_BESIDE`/`GUARD_HOT`
forced off to match it), release build of the v0.8.1 base (`main`), one instance, killed clean, 0 faults:

    5,720 draws: 50.7 ms = 30.1 preparing (copies 13.0 ms 47.4 MB, textures 1.2 ms 25.1 MB) + 1.6 GPU + 7.1 copy-back
    against 5,742 draws: 43.8 ms (the control above)

Prepare improved 3.5 ms and the copies lane 5.4 ms, but copy-back got 2.3 ms worse, GPU 1.6 ms worse, and the
time outside the three logged terms went 4.3 -> 11.9 ms. **That residual, not the copy lane, is the regression.**
Not a cold-shader artifact: `shaders from the cache and translated so far hits=2324 misses=0`, frame time flat
48-65 ms across 90 s and 2,000 draws. Log `foxhound-20261129-105344.log`; 5,159 draws -> 51.3 ms.

With v0.8.1's own three switches **on** (`foxhound-20261129-110051.log`): 5,375-5,646 draws -> 49.5-58.3 ms,
median ~52.5, copies 20-27 ms 77-107 MB — worse, and it adds copy traffic.

**43.8 ms stays the authoritative baseline**: v0.8.1 is ~+7 ms at matched draws on two cells and has not
produced a better number. Do not re-run this control; go straight to lane grafts (shadow copy-back half,
then watch/nothing_new) on the fast tree.

### Where the 7.6 ms is — instrumented (diag build, `foxhound-20261129-110738.log`)
The waits are already instrumented (`settle_now(WHY_*)`, the relay's own waiter, heap-sync at submit); no code
was added for this. Per frame, same counters both sides:

    control (5,742 draws, 42.7 ms)   relay: waited 14.2 ms for the card with nothing to land, 1.7 ms fetching
    v0.8.1  (5,375-8,024 draws)      relay: waited 29.8-33.2 ms, 3.7-3.9 ms fetching, 12.3-13.1 ms landing
    v0.8.1  (7,974 draws, 04:35 log) relay: waited 33.3 ms, 3.5 ms fetching
    both: settles 0.0 ms waiting for the card; heap-sync submit wait 0.49 -> 0.68-0.90 ms

**The growth is the relay/landing lane, not the copies lane**: the thread that copies back idles on the card
about twice as long and its piece fetches double, while the submitter's own settles stay 0.0. So the lane
to **reject** next is v0.8.1's relay/landing schedule; the copies lane (13.0 vs 18.4 ms) is still the part
worth grafting. Draw counts differ (5,742 vs 7,600-8,000), which is why the graft cell must be measured at
5,72x.

### Copies-lane graft (v0.8.1's one journal read a flush): REJECTED, 2026-11-29
What was taken: `watch::JournalRead` + `read_journal()` + `nothing_new_in` (`nothing_new` kept as a wrapper),
`Shadow::nothing_new_in`, `shadow::wide_chunks`, and `refresh_front` asking a run of 32 spans under one
journal read instead of one lock an ask. Built clean on the fast tree (`42670f1`) on branch
`perf/copies-journal`, release, same console and switch list. Back-to-back in one session:

    graft    (log 111716)  5,937 draws  50.6 ms  copies 21.0 ms / 56.6 MB
                           5,970 draws  50.0 ms  copies 19.4 ms / 52.7 MB
    ungrafted same tree    4,852 draws  45.0 ms  copies 15.3 ms / 43.9 MB   (log 112515)
                           4,895 draws  49.1 ms  copies 14.8 ms / 43.1 MB
                           5,009 draws  48.8 ms  copies 15.9 ms / 45.7 MB

### Copies bytes, 57.5 vs 47.4 MB at the matched point: LANE RULED OUT (2026-11-29, source pass)
No code path in the copies lane accounts for the ~10 MB. The same tree copies 39.3 MB in one scene and 57.5 MB
in another, so the figure follows what the title wrote, not which build copied it:

    same binary (42670f1, release), log 112515   4,811 draws  39.3 MB in 10.2 ms  (3.85 GB/s)
                                                 4,868 draws  40.1 MB in  9.9 ms  (4.05 GB/s)
    same binary, log 032150                      5,742 draws  57.5 MB in 18.4 ms  (3.13 GB/s)
    v0.8.1, log 105344                           5,720 draws  47.4 MB in 13.0 ms  (3.65 GB/s)

Code evidence that the planner is the same in both trees:
- `host.rs::front_spans` (ours 8393, v0.8.1 8693): `git diff` between the trees is **empty**.
- the stale planner: `shadow.rs::copy_stale` (ours 4351) against `plan_stale` (v0.8.1 4592) - same page walk,
  same `ranged` short-circuit, same `by_parts`, same `take_all`; only the lock layout differs (`Copied` struct).
- the copy itself: `shadow.rs::copy_wide` (ours 1487, v0.8.1 1615) - unchanged.
- what differs is the volume declared: **19,175.9 MB/frame** into write-combined memory in the control against
  **13,089.0 MB/frame** in v0.8.1, with 8,135 ranges asked (7,002 dismissed, 1,133 copied) in the control.

The 3.13 vs 3.65 GB/s is inside our own spread (the same binary hits 4.05 GB/s at 40.1 MB), so there is no
throughput gap to chase either. **Verdict: no candidate patch - the copies lane has no byte gap to close with
v0.8.1's code, because there is no byte gap in the code.** The remaining frame-time lever is not here; it stays
with the relay/landing wait and the non-copy part of prepare.

**Rejected**: the graft does not beat 43.8, does not reach v0.8.1's 13.0 ms copies, and its copies are
*worse* than the same tree ungrafted (19.4-21.0 against 13.2-17.1 ms). The journal lock was not what the
copies cost; v0.8.1's 13.0 comes from the smaller byte count (47.4 MB against our 57.5 at the control point)
and the rest of its rewritten copies path, not from holding the lock once a flush. Branch deleted, tree
clean, nothing merged. **Do not re-try the lock-sharing alone.**

**Biggest term = the copies refresh lane (16.3 ms), asking 8.6 of it.** 7,098 of 8,388 ranges dismissed
(nothing changed). Reducing range COUNT (HANDOFF 8856–8888: overlapping ranges not joined; duplication is
across the frame's ~39 flushes) is the lever, not bytes and not copy-back. Journal is 5.7 ms of the 8.6.

## Execution sequence
- **Phase 0 (done):** journal snapshot reverted, release+diag rebuilt, backups at
  `backups/20261129-031219-journal-snapshot/`.
- **Phase 1 (done):** control cell at ~5,700 draws = 43.8 ms; split above; game killed clean.
- **Phase 2 (done):** lever #3 tested and **reverted** (~1 ms, confounded — see HANDOFF 2026-11-29).
- **Phase 2b (done):** frame-level range join tested and **reverted** (compare passes unchanged 368→370 — see
  HANDOFF 2026-11-29).
- **Phase 2c (exhausted, re-checked 2026-11-29):** all three named candidates are already tested/closed —
  `CARD_REHASH_RUNS` switch: no change; unmapped-slot 9280: investigated, counters exhausted; texture starvation:
  0 waits, resolved. The top-priority lever's sub-changes are also closed (journal snapshot/batching neutral;
  `ASK_RANGED` reverted) or **already implemented**: `ByCopy::add` already merges each copy's refresh spans, and
  `hand_back` already sorts+joins the declared ranges (which is why the frame-join read compare 368→370). See
  HANDOFF 2026-11-29 "Phase 2c re-check" cell. No redo — nothing untested remained.
- **Phase 3+:** lever (3) copy-back 5–11 ms, then (4) the 6.4 ms card-memory copies + 4.9 ms card planning.

## Automation
- Launch: exact `play-gta6-diag.cmd` powershell line via direct background invoke (this path worked earlier).
- Drive: Enter until `draws >= 800`, then W to walk; sample ~180 s.
- Always `taskkill //F //T //IM victory.exe` at end. Never two instances.
- Read: newest `%LOCALAPPDATA%\victory\logs\foxhound-*.log`, parse `ms/frame (… preparing: copies …)`,
  `inside the asking`, `ranges asked whether anything changed`.

## Standing rule: close every game this project starts
Every game started or tested here — `victory.exe` and the title `game_scarlett_master.exe` — is closed at
the end of that same pass: `taskkill /F /T /IM victory.exe` (and the title), including after a refused,
aborted or unfinished run. Never leave a title running while another cell, build or measurement begins, and
never end a pass with one alive. Verified 2026-11-29: zero game-title processes were left running.

## Baseline tree (2026-11-29 sync) — do not build the baseline from `main`
The baseline above was measured on the local perf tree, preserved at branch `local/base-tree`
(`d18eddc` = upstream v0.8.1 merged with `local/wip-20261129` `42670f1`); `target/release/victory.exe` is that
tree's build. `main` is now the fork's remote main (`976f6c5`: upstream v0.8.1 + merged clippy + these records,
no local wip) — it is the v0.8.1 reference (50.7 ms), never the baseline. Build and measure the baseline from
`local/base-tree`, then compare cells back against the 43.8 line.

## Flaky watch tests: notes keyed by block number (2026-11-29)
CI failed on a different `watch` test in each of three runs (`a_block_guarded_before_we_were_told_of_its_view_can_be_written` 4023,
`a_refresh_leaves_open_what_the_kernel_is_writing` 3779, and before those `a_block_written_again_and_again_rests_longer`). Cause, read
from the code: the guards' notes are keyed by block number (`Guards::{protected, clean, absent, held, aliased, opened}`, `BESIDE`,
`PUBLISHED`, `OPENING`, `TOLD`) or by address (`kernel`, `changing`, `inplace::views`), and they outlive the mapping they are about.
Tests map wherever the allocator puts them, so a block some other test's memory has been at carries that test's notes into this one: a
rest (a block left writable), a kernel write (a block left open), a page shown elsewhere (the other view opened), a mapping going.

Reproduction, before the fix: `cargo test -p victory-gpu --lib -- --test-threads=64` — 2 of 12 runs failed
(`a_write_opens_the_view_it_goes_through`, `many_askers_tests::no_write_is_lost_when_faults_take_no_lock`); mid-fix, 1 of 20
(`what_is_left_alone_is_no_known_hole`). Default parallelism passed those, so it is load that widens the window, not the assertions.

Fix (test code only, no assertion changed): every view a test maps comes from `tests::mine(blocks)`, a bump allocator over
`MINE = 0x0000_0700_0000_0000` that hands each block out once. `two_views` (16 tests), `map_at`, `placeholder` and the write-watched
`VirtualAlloc`s take their blocks from it. `two_views_at`/`drop_views_at` are gone: `MapViewOfFileEx` maps at those blocks directly,
so `drop_views` tears down. After: 20 of 20 runs clean at 64 threads, 10 of 10 at the default, clippy clean both feature sets.

Then every other test in the file that maps memory of its own took blocks of `MINE` too (2026-11-29, second pass): the kernel-read
destinations, the change-of-mapping and `bits_go_with_the_guard` views, the reserved and partly committed section, the two placeholders
of ranged asks, the placeholder of three with the view in the books beside it, and the `many_askers_tests` section views and pages.
`map_at` is `pub(super)` for the sibling modules. No test in `watch.rs` now maps at an address the allocator chose: `MapViewOfFile` is
gone from the file, and every `VirtualAlloc`/`VirtualAlloc2`/`MapViewOfFileEx` names blocks of `MINE`. A reservation has to be sized in
blocks, by `bytes.div_ceil(BLOCK)`: one call that reserved a block and mapped two (`bits_go_with_the_guard`, `2 * PAGE`; PAGE is 64 KiB
and BLOCK is PAGE) failed the first run until it reserved `(2 * PAGE).div_ceil(BLOCK)`. After: 20 of 20 runs clean at 64 threads, two
full runs at the default, clippy clean both feature sets.

## The non-copy preparing, split (2026-11-29, log foxhound-20261129-180312.log)
Fills and the waited texture slots are now their own terms on the submitting thread's split line. At ~5.0k draws, 126 working
samples: 20.2 ms of non-copy preparing = lists' steps 9.5 (refreshes 5.8, copies and fills 1.0, fills 0.1) + copies in the card's
memory 3.5 + asking 2.7 + planning on the card 2.1 + title bytes under flights' writes 1.2 + sending 0.9 + heaps 0.3. The biggest
term is the refresh lane, not fills (0.1), the heap pass (0.1) or the waited slots (0.0). Open lever 4's split is done; the lane to
attack stays lever 1 (refresh range count / journal), with the card's copies second.
