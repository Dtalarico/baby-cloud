# Baby Cloud — Research References

This register preserves external research provenance and records its relevance to the parent Baby Cloud project. External observations, vendor claims and reader comments are not Baby Cloud engineering results. Append future entries with stable reference identifiers, dates and source links. Derivative-project research remains in its relevant repository, such as [Baby Cloud Pocket's research register](https://github.com/Dtalarico/Baby-Cloud-Pocket/blob/main/docs/REFERENCES.md).

## REF-001 — Nextcloud, self-hosted services and data resilience

- **Author:** Parth Shah
- **Publisher:** XDA Developers
- **Published:** 2026-12-26 (8:30 a.m. EST, as supplied)
- **Recorded:** 2026-12-27
- **Title:** I replaced 4 paid subscriptions with one open-source tool
- **Source:** https://www.xda-developers.com/i-replaced-4-paid-subscriptions-with-one-open-source-tool/
- **Source verification:** Full article text and reader comments supplied by David M. Talarico; publisher page not independently retrieved for this entry.
- **Status:** External research only; pending project-specific evaluation.
- **Provenance:** Article selected by the project author; reference summary prepared with assistant assistance; repository entry authorized by the author.

### Reported findings

- The article describes Nextcloud as a self-hosted platform combining file storage and synchronization with optional office editing (Collabora), Deck project boards, Photos, Talk and password management.
- The author reports using containerized deployment, mobile camera uploads and a reverse proxy. This suggests possible modular services and reduced dependence on commercial subscriptions, not guaranteed savings, security or performance.
- Self-hosting transfers responsibility for service availability, data protection, capacity, maintenance and recovery to the operator. The deployment described is not a Baby Cloud test or a specification for its Raspberry Pi hardware.

### Reader-reported counterpoints and engineering implications

- Commenters report unintended file and folder deletion during synchronization or when deselecting folders, and difficulties with mobile clients during server outages. These are anecdotal failure reports; their cause and reproducibility have not been independently established.
- Other comments raise power, internet, hardware failure, theft, fire and single-location data-loss risks. No cloud or self-hosted arrangement should be presumed immune to data loss.
- **Synchronization is not an independent backup.** A synchronized deletion may propagate to other copies. Candidate safeguards include independent versioned backups, an offline or separately protected copy, an off-site recovery option, and deliberate restoration testing.
- Evaluate storage capacity, resource consumption, availability, offline behavior, deletion propagation and actual recovery against representative test data in an isolated environment before considering production use. Use no irreplaceable personal files for initial experiments.

### Relationship to existing project objectives

- [Architecture](architecture.md): informs future storage, services, and recovery questions without changing the founding Beowulf-style compute priority.
- [BC-P4 — Backup, restore and fault recovery](portfolio-readiness.md#bc-p4--backup-restore-and-fault-recovery): reinforces the existing requirement to prove restoration, not merely create a copy.
- [BC-P5 — Monitoring, security and operations](portfolio-readiness.md#bc-p5--monitoring-security-and-operations): potential future service availability and fault-recovery evaluation, subject to approval.
- Nextcloud is only a candidate for later evaluation. No software selection, installation, data migration, architecture decision, procurement, or verified Nextcloud behavior follows from this reference.

### Continuity

Preserve the immediate two-node MPI milestone. Evaluate storage and services only at an appropriate later, separately authorized stage. No node or storage configuration changed and no backup/restore test was performed during this research capture.
