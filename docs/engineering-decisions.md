# Engineering decisions

| Decision | Rationale | Evidence / boundary |
|---|---|---|
| Observe before recovering | Avoid turning transient failures into outages | Automatic physical recovery disabled |
| Serialize recovery operations | Prevent overlapping actions | Four controlled lock tests passed |
| Separate DHCP capture from application | Validate lease acquisition without altering live configuration | Real capture-only test passed |
| Preserve legacy health contract | Avoid breaking watchdog and service consumers | Adapter candidate manually validated |
| Use cooldown and sample continuity | Avoid reacting to isolated failures or stale state | Simulated boundary and persistence tests passed |
| Centralize RTC write policy | Avoid competing shutdown-time writers | Manual shutdown-hook invocation validated; full reboot pending |
| Verify synchronization | Detect repository discrepancies | Scheduled post-sync comparison passed; full content download pending |

These decisions prioritize bounded behavior, incremental evidence and reversibility over aggressive self-healing.

![Conceptual recovery policy](../assets/recovery-state-machine.svg)
