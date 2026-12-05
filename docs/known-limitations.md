# Known limitations

- Full local Restic data verification for the updated repository remains pending.
- Full remote content verification using a download-based comparison remains pending.
- A restoration test remains pending.
- Main repository deletion/prune behavior is not yet validated by the observed offsite run.
- Physical network recovery, periodic DHCP renewal and full reboot behavior remain unverified.
- Automatic physical network recovery is disabled; candidate integration tests do not imply production authorization.
- RTC retention across a full reboot and other potential RTC writers remain unverified.
- The external health dashboard and infrastructure-host timer exit statuses remain pending verification.
- Embedded platform lifecycle and support risks remain relevant; this is not an enterprise availability or security guarantee.

No throughput benchmark, uptime SLA or recovery-time objective is claimed.
