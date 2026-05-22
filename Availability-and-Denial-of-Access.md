# Availability and Denial of Access

Most threat-model discussion about extensions focuses on the first two legs of the **CIA triad**: keeping data secret (Confidentiality) and uncorrupted (Integrity). Clio's wiki gives both a dedicated treatment — [[Privacy Architecture]] for the first, [[Provenance and Auditability]] for the second.

The third leg — **Availability**, the "A" in CIA, the "D" in **STRIDE** — turns out to be central to what Clio actually defends against, and deserves its own page.

## The unusual threat-actor profile

In conventional information security, denial-of-access threats come from adversaries: DDoS attackers, ransomware operators, hostile insiders. The defender knows what an attacker looks like.

For a user's own LLM conversations, the threat surface is inverted. The party most likely to deny the user access to their own conversations is not a *malicious adversary* — it is the *legitimate custodian* of the data: the LLM provider itself. And it usually denies access through routine, policy-compliant, well-intentioned operations:

| Denial vector | Example | Provider's perspective |
|---------------|---------|------------------------|
| Account suspension | TOS violation flagged (manual or automated) | Legitimate enforcement |
| Account deletion | Inactivity, billing dispute, user error | Routine retention policy |
| Single-conversation removal | Post-hoc moderation, content-policy change | Compliance |
| Terms-of-service change | "We no longer retain past conversations beyond N days" | Business decision |
| Regional restriction | Service withdrawn from the user's country | Regulatory compliance |
| Subscription downgrade | User cancels paid plan; loses access to historical conversations | Per the subscription contract |
| Provider data loss | Backup failure, infrastructure incident | An accident |
| Provider shutdown | Bankruptcy, acquisition, product sunset | Business reality |
| Network unavailability | User offline, captive portal, ISP outage | Routine |

Each row is a "denial of access" event. None of them is an *attack* in the conventional sense. All of them result in the user losing access to data they had relied on.

This is the threat class Clio's local archive directly addresses. A conversation extracted to local JSON is immune to every row in that table.

## Why this is the right framing for governance contexts

For regulated industries, legal-hold scenarios, audit, and AI-governance work, availability is often *the* operative concern. Privacy and integrity matter — but availability is what determines whether the record exists at all when someone asks for it later.

Examples where the availability dimension dominates:

- **Legal discovery.** A subpoena reaches a user for "all interactions with AI assistants during the period X–Y." If the provider has since deleted the conversations under their retention policy, the user faces a duty-to-preserve problem they could not have unilaterally fulfilled.
- **Regulated decision-making.** A regulated industry actor (healthcare, finance, critical infrastructure) consults an LLM. Auditors later ask what the model said. If the provider's UI has changed or the conversation is gone, the auditor's question is unanswerable.
- **Personal continuity.** A user's reasoning, drafts, or research conducted through an LLM is part of their own intellectual record. Provider-side denial of access to that record is a personal continuity problem, not a security incident in the usual sense — but it is still an availability failure.

In each case the *integrity* and *confidentiality* of the original conversation are mostly fine. The thing that's broken is *access*.

## The three pillars, restated

The wiki's structure maps cleanly onto CIA:

- **C** — Confidentiality — [[Privacy Architecture]]
- **I** — Integrity — [[Provenance and Auditability]]
- **A** — Availability — this page

This is intentional. The threat model in [[Threat Model]] is largely about C and I (what an attacker might extract or corrupt). Availability is structurally different — the defense is *user-side retention*, not *attacker-side prevention*.

## What Clio's local archive purchases

For every row in the table above, the user's local copy survives:

- Provider deletes the account → local copy persists
- Provider sunsets a feature → local copy persists
- Provider modifies a conversation post-hoc → local copy is the pre-modification snapshot
- Provider goes bankrupt → local copy persists
- User loses subscription access → local copy persists

The cost is custody: the user becomes responsible for keeping the archive intact. That cost is real but well-understood (it's the same cost users already accept for their personal documents, photos, and email archives).

## What Clio does *not* protect against

Shifting custody from the provider to the user moves the availability problem; it does not eliminate it. The user's local archive can itself become unavailable through:

- **Local disk loss or corruption** — failed drive, file-system damage
- **Hardware loss or theft** — laptop stolen, phone lost
- **Encryption with a forgotten key** — BitLocker, FileVault, dm-crypt
- **Accidental deletion** — `rm`, emptying the Trash, ZIP file overwritten
- **Ransomware on the user's machine** — local-side denial-of-access at machine speed
- **Forgotten location** — extracted ZIPs scattered across `Downloads/`, never indexed

Clio writes plain JSON + images to a directory the user picks. Standard local-data hygiene applies — backup, versioning, multi-device sync. Clio does not duplicate or replicate the archive on the user's behalf; the user is the custodian, and that custody comes with its own discipline.

A future iteration could integrate with the user's existing backup pipeline (e.g., output paths that line up with Time Machine / OneDrive / Backblaze defaults). For now, the user does that wiring.

## Implications for development

The most leveraged change to Clio's availability posture is **anything that affects fidelity at the moment of capture**. If extraction is incomplete (missing turns, truncated content, dropped images), the archive's value as an availability hedge degrades. The repository's fail-closed-for-text design (see [[Defense in Depth]]) is therefore not just a UX choice — it is an availability decision: better a loud failure than a silent partial capture that the user later relies on as a complete record.

Conversely, anything that lets the user produce *more* archives more easily — batch enumeration (planned for Clio 2.0), scheduled extraction, format-stable output — strengthens the availability posture by reducing the operational cost of staying current.

## Related

- [[Threat Model]] — confidentiality and integrity threat discussion (the conventional adversarial framing)
- [[User Data Sovereignty]] — the framing that motivates user-side custody in the first place
- [[Provenance and Auditability]] — the integrity counterpart
- [[Defense in Depth]] — why fail-closed-for-text is an availability decision, not just a UX one
- [[Known Limitations]] — the local-custody limitations spelled out honestly
