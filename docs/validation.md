# Validation record

Baseline: December 4–5, 2026. Results below summarize recorded project observations; raw logs and production configuration are not included in this public case.

| Test or observation | Outcome | Evidence class |
|---|---|---|
| DHCP capture-only acquisition | Lease acquired; IPv4, routes and DNS unchanged | Real controlled test |
| Recovery API lock ownership | Four tests passed | Controlled tests |
| DHCP hook | Eight synthetic tests passed | Synthetic |
| Guardian v2 cooldown | Eight isolated tests passed | Simulated |
| Guardian v2 mode and persistence | Nine tests passed | Simulated |
| Recovery requested without enable flag | Effective observe mode; no recovery action | Real controlled test |
| Compatibility adapter | Legacy and detailed states emitted | Manual candidate test |
| Shutdown RTC hook | Returned success without writing RTC | Manual invocation |
| Scheduled offsite backup | 24 snapshots; structural check passed; 186 matching files; zero differences in post-sync comparison; 273 seconds | Real scheduled run |
| Hot-to-cold replication | 32.54 GiB reported transferred | Real scheduled cycle |
| Transient DNS and peer failures | Recovered without restarting Tailscale in recorded observations | Operational observation |

## Interpretation

The DHCP test validates acquisition and hook behavior, not physical reconnection or periodic renewal. The backup comparison does not establish full remote byte-level integrity or restorability. Simulated state-machine tests do not establish physical recovery. A manual shutdown hook test is not a reboot test.
