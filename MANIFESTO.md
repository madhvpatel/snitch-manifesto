# Snitch — Company Manifesto

> **Snitch is evidence infrastructure for music-rights operations.**
> We exist to turn unstructured field observations of public music playback into cryptographically bound, forensically structured, and human-governed case pipelines—without confusing technical signals for legal truth.

## 1. The Thesis

Public venues play copyrighted recorded music commercially every day without appropriate public-performance licenses. Rights holders, labels, and collecting societies know the gap exists at massive scale, yet enforcement has historically been trapped between two broken extremes:

1. **Slow, expensive manual field visits** by dedicated investigators that cannot scale across cities and venues.
2. **Unusable, unverified tips**—raw phone clips with no chain of custody, no clock or location integrity, no distinction between a patron's Bluetooth speaker and a venue's PA system, and no structured link to repertoire or licensing records.

Snitch bridges that gap. We turn a 15–20 second live mobile capture into a versioned, auditable **evidence package** and route it through role-isolated operational workflows—so investigators, analysts, authorities, and legal teams act on verified facts and explicit uncertainty rather than guesswork.

## 2. Core Principles

- **I. Evidence Integrity Outranks Convenience** — Media SHA-256 digests, server-synchronized timing, start/end geolocation, venue context, and enrolled P-256 device signatures bound at creation, followed by write-once capture facts and monotonic hash-linked custody events.
- **II. Technical Signals Are Never Legal Truth** — Strict separation of recording identity, composition/work rights, and venue licensing; conservative system states (`candidate`, `unresolved`, `not_evaluated`, `pending_analyst_review`, `not actionable`).
- **III. Field Safety, Restraint, and Bystander Privacy** — Short, deliberate, one-handed live captures with zero gallery-upload bypasses, zero confrontation incentives, and proxy-level bystander privacy mitigations.
- **IV. Multi-Signal Rigor Over Single-Gate Shortcuts** — Independent acoustic, spectral, room-reverb, dynamic, and visual/radio corroboration layers, with contributor declarations quarantined as routing hints.
- **V. Aligned Incentives, Not Noise Farming** — Invite-only staged rewards gated on proof quality, primary case-window contribution, confirmed `unlicensed` or `expired` status, and realized outcomes.
- **VI. Institutional Clarity and Role Isolation** — Dedicated surfaces for `/capture`, `/portal`, `/authority`, and `/admin`.

## 3. What Snitch Refuses to Be

- Not a social camera or creator app
- Not a gamified surveillance tool
- Not casual SaaS
- Not a black-box verdict machine

## 4. Who We Serve

- **Field Contributors & Investigators**
- **Rights Holders & Collecting Societies**
- **Authorities & Enforcement Teams**
- **Legal Counsel & Compliance** (India-first BSA 2023 §63 planning assumptions)

## 5. The Standard We Build Toward

Our measure of success is never the raw volume of clips uploaded. It is the **integrity of every captured byte, the precision of every triaged lead, the safety of every operator, and the speed with which rightful value is recovered.**
