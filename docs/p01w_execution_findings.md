# P01w campaign closeout

The single registered P01w attempt ran from published admission commit `a220563`
and stopped at the second cell. Of 128 registered cells, one completed, one
failed, and 126 remained unstarted. The engineering and continuation gates failed.
The registered independent audit also failed. The campaign directory and seal
preserve all outcomes and consume the registration.

The first cell, law 6000 and initial state 0, completed 128 epochs and recorded
19 events. Its Python verification and independent event checks passed. The cell
recorded three attached funded births and four later Structural funding events,
with zero detector-visible births, recycling events, or descendant construction
events. Its full-horizon AP label was `not_supported`. The mechanism rule fell
below both registered thresholds over the one eligible trajectory. The other 127
trajectories lack verified full-horizon outcomes, so this result cannot establish
mechanism absence across the panel. Scientific status remains `untested`.

The native stage for law 6000 and initial state 1 returned
`PermissionError(1, 'Operation not permitted')` to the controller. It left
976,535 bytes of stdout with 128 newline-terminated records, empty stderr, and
no guard receipt. The stage had neither a recorded reap nor a worker summary.
Its verified epoch and event counts remain null. The exact failing system call
and the fourth child's terminal state during the attempt remain unresolved. A
subsequent process lookup outside the sandbox found no matching worker.

The seal reports four launches and three reaps. The registered receipt auditor
reached the launch/reap count check and exited with `ValueError: stage launch/reap counts`.
The original audit error is retained. A separate read-only evidence check matched
the seal links, all 18,353 inventory entries, the 18,355 retained files, emitted
bytes, the ordered 128-cell manifest, the completed cell's receipt and hashes,
and the failed stage's missing receipt. These checks coexist with the failed
campaign audit.

The controller reported 7.424 seconds wall time and 5.289 seconds aggregate CPU
at closeout, including its conservative failed-stage CPU allowance. It sealed
788,200,993 bytes and reported no closeout errors. The wall, CPU, and byte totals
are within the original ceilings of 1,200 seconds, 600 seconds, and 2 GiB.
The missing process receipt prevents full launch accounting.

The next bounded milestone is a separately registered read-only diagnosis of
process-group signaling, stage cleanup, and terminal receipt loss, using the
preserved P01w records and authorized inert evidence. The productive attempt is
closed. The [public closeout receipts](evidence/p01w-execution-001/closeout.json)
bind the raw local evidence without publishing world or trace bodies.
