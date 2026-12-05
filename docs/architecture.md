# Architecture

![Conceptual architecture](../assets/architecture.svg)

## Data plane

An infrastructure host and the embedded storage node participate in a backup workflow. Restic provides snapshot-oriented repository management; Rsync supports hot-to-cold replication; Rclone supports offsite synchronization. The diagram is logical rather than a physical topology or a deployment specification.

## Control plane

Storage validation protects the intended cold-storage destination. Time supervision monitors synchronization and RTC policy. Network observation evaluates connectivity without necessarily changing network configuration. Private connectivity is monitored separately from general internet reachability.

Scheduled operations and recovery components use explicit state and locking where implemented. A compatibility adapter candidate was tested to preserve the legacy network health contract for existing consumers; production promotion is not asserted here.

## Trust boundaries

The public case excludes addresses, credentials, access rules, exact storage identifiers and executable recovery commands. Backup integrity and recoverability are distinct properties and require different tests.
