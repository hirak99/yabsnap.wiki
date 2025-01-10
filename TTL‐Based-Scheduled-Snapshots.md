Status: This is currently a draft proposal and has not been implemented yet. See [Issue #42](https://github.com/hirak99/yabsnap/issues/42) for tracking.

## TTL Based Scheduling & Cleanup

The TTL based scheduling and cleanup system has the following two main properties -

1. Conformance: IIn a steady state, the scheduled snapshots will reflect the `keep_...=~ configurations. For example, if `keep_daily=3`, at any point in time there will be at least 3 snapshots that are a day or more old, and none of those snapshots will be too old (i.e., they will not exceed the retention period).
2. Transparency: Scheduled snapshots will have a TTL attached to them, indicating how long they will last.

## Schedule Snapshots - Intuitive Explanation
Suppose we set only the following setting -

```
keep_daily = 3
```

In steady state, the system will ensure that there are 3 snapshots which are at least a day old.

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

You can see that starting from day 3, there will be exactly 3 snapshots at any given time.

To maintain this, we run an algorithm that determines at any instant if new snapshots should be created.

The actual algorithm will also have to handle mixed rules (e.g. `keep_hourly=2; keep_daily=3; keep_weekly=1`).

## Scheduled Snapshot TTL Algorithm

To ensure correct retention at the time of snapshot creation, the algorithm must create the correct steady state.

The algorithm does not assume a fixed schedule frequency, which makes it robust and adaptable to varying scheduling intervals.

Below is the pseudo-code for the algorithm that yabsnap follows.

```
Initialize snapshot_ttl to a very small value

For each retention rule (period, count):
    Set skip_creation to False
    Initialize valid_snapshot_count to 0
    
    For each existing snapshot:
        If snapshot does not have TTL, skip it

        If snapshot duration is too short (shorther than period), don't count it
        
        If snapshot was created too recently (within the current period), skip creation of new snapshot
        
        If snapshot will expire soon (within the next period), don't count it
        
        If snapshot is too old (older than the retention period), don't count it
        
        Otherwise, increment valid_snapshot_count
    
    If skip_creation is False and valid_snapshot_count is less than required:
        Update snapshot_ttl to match the rule's required TTL

If snapshot_ttl was not updated, return None (i.e. do not create snapshot)

Otherwise, return snapshot_ttl
```

## Future & Backwards Compatibility

By attaching TTL to each snapshot, users gain better transparency into the lifespan of each snapshot. Thus this should be the default way of managing scheduled snapshots going forward.

At the time of feature launch, there will be existing scheduled snapshots without TTL. In this case, yabsnap will revert to non-TTL management for those snapshots. Eventually all non-TTL snapshots will get removed following the retention rules, and we will end up fully migrating to a TTL-based scheduled snapshot system for all users.