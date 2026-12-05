<p align="center"><img src="assets/banner.svg" alt="HALOT NAS — Embedded Linux engineering" width="100%"></p>

# HALOT NAS

**Repurposing an embedded device into a storage and backup node.**

HALOT NAS is an internal infrastructure engineering project within the Blacksmith ecosystem. It explores how constrained embedded hardware can support useful storage workloads through incremental validation, explicit failure handling and conservative operational controls.

> Technical showcase, not a distribution of firmware or production configuration. Operational baseline: December 5, 2026.

## 01 / Engineering challenge

The project combines a TinaLinux environment with persistent storage, scheduled backup operations, private connectivity and lightweight service supervision. The challenge is not simply running a backup command: it is preserving data integrity and predictable behavior when network, time or storage dependencies become unreliable.

## 02 / Architecture

![Conceptual architecture](assets/architecture.svg)

- **Storage Guard:** validates the expected cold-storage target.
- **Time Guardian:** monitors time synchronization and manages RTC-related policy.
- **Network Observer / Guardian:** samples connectivity and tracks network health.
- **Tailscale supervision:** monitors private connectivity and service health.
- **Backup pipeline:** combines Restic, Rsync and Rclone for repository management, local replication and offsite synchronization.

## 03 / Selected validation results

| Observation | Result | Scope |
|---|---|---|
| Scheduled offsite backup | 24 snapshots; 186 matching files | Structural check and post-sync comparison |
| Scheduled offsite runtime | 273 seconds | One observed run |
| Hot-to-cold Rsync | 32.54 GiB reported transferred | One observed cycle |
| DHCP capture | Lease acquired; active configuration unchanged | Capture-only test |
| Recovery locking | Four lock tests passed | Controlled tests |
| Guardian v2 cooldown | Eight isolated tests passed | Simulated conditions |
| Guardian v2 integration | Nine mode/persistence tests passed | Simulated conditions |

These are engineering observations, not availability guarantees or performance benchmarks. Full restore, full remote content verification and physical network recovery are not yet established.

## 04 / Reliability design

![Recovery policy](assets/recovery-state-machine.svg)

Observation and remediation are deliberately separated. Recovery candidates are tested in isolation before being authorized in production. A transient DNS or peer-connectivity failure does not automatically justify restarting services.

## 05 / Technical documentation

- [Project background](docs/project-background.md)
- [Architecture](docs/architecture.md)
- [Engineering decisions](docs/engineering-decisions.md)
- [Validation record](docs/validation.md)
- [Known limitations](docs/known-limitations.md)
- [Roadmap](docs/roadmap.md)

## 06 / Project status

**Operational backup node; recovery hardening under validation.** Automatic physical network recovery remains disabled. The public documentation omits credentials, network identifiers, storage identifiers, private paths and operational scripts.

Part of the [Blacksmith ecosystem](https://github.com/hknorst/blacksmith-infrastructure-showcase) · [Knorst Labs](https://knorstlabs.com) · [Author profile](https://github.com/hknorst)
