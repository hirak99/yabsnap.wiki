# TTL-Based Scheduled Snapshot Scheduling

Status: This is currently not implemented, and is a draft proposal, for [Issue #42](https://github.com/hirak99/yabsnap/issues/42) implementation.

## TTL Based Scheduling & Cleanup

The TTL based scheduling and cleanup system has the following two properties -

1. Conformance: In steady state, the scheduled snapshots will reflect the `keep_...=` configurations. E.g. if `keep_daily=3`, at any point of time there will be at least 3 snapshots which are a day or more old.
2. Transparency: Scheduled snapshots will have a TTL attached to them which will tell the user how long it shall last.

## Schedule Snapshots - Intuitive Explanation
Suppose we set only the following to be non-zero -

```
keep_daily = 3
```

Then at steady state, the system will ensure that there are 3 snapshots which are at least a day old.

Then everyday a new snapshot with TTL=3 days will be created. Each snapshot will be automatically cleaned up once it meets TTL.

The snapshots will look like the following; where `[ ]` denotes the duration a snapshot lives -

```
|Day 1 |Day 2 |Day 3 |Day 4 |Day 5 |Day 6 | ...
[Daily snap 1       ]
       [Daily snap 2       ]
              [Daily snap 3       ]
                     [Daily snap 4       ]
                            [Daily snap 5       ]
...
```

You can see that beginning of day 3 onwards, at any point of time there are exactly 3 daily snapshots.

To maintain this, we run an algorithm that determines at any instant if new snapshots should be created.

Here's the algorithm which is used, where _n_ is the `keep_daily` value, or 3 in our example.

## Algorithm: Special Case as Example (with only keep_daily = 3)
- Clean up all snapshots that currently have expired TTL.
- Are there less than `n` snapshots?  # Note: `n` is `3` in our example of `keep_daily = 3`.
- Yes:
  - Has it been a day since the last snapshot?
    - Yes:
      - Create a new snapshot, and set TTL to `n` days from now.

## Algorithm: General Case

Here is the generalized version of the above algorithm which we use. It works consistently even when multiple different `keep_...=` variables are non-zero.

1. `To_Cleanup` = Scheduled snapshots that currently have expired TTL
    - `Remaining_Snapsots` = `All_Snapshots` \ `To_Cleanup`
1. `Snapshot_TTL` = `0`
1. For (`period`, `n`) in SCHEDULE (# E.g. `SCHEDULE=[(period=day, n=3), ...]`)
    - Is _Len_(`Remaining_Snapshots` with TTL < `Now` + `period`) < `n`?
    - Yes:
        - Has it been `period` since the last snapshot?
        - Yes:
            - `Snapshot_TTL` = `max(Snapshot_TTL, n * period)`
1. Is `Snapshot_TTL` > `0`?
    - Yes:
       - Create a new snapshot, and set TTL to `Now` + `Snapshot_TTL`.
1. Delete all snaps in `To_Cleanup`.

_Note:_ For simplicity, the pseudocode omits certain epsilon checks we perform for inequality operations.

_Note:_ Instead of deleting expired snaps in the beginning, we do it in the end to ensure at any moment there are at least _n_ snapshots, even if the program runs into an error.

This can be run as frequently as desired - every minute or even every second.
However, we run this every 30 minutes (set in the yabsnap systemd timer) to balance system load.
