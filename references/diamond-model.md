---
description: "Full description of the Diamond Model of Intrusion Analysis, vertices, meta-features, and usage notes for text analysis."
---

# Diamond Model of Intrusion Analysis

The Diamond Model (Caltagirone, Pendergast, Betz) models an intrusion as an event with four core features connected in a diamond:

- **Adversary** — who is conducting the activity
- **Capability** — what tools, malware, or techniques are used
- **Infrastructure** — what systems or resources enable the activity
- **Victim** — who or what is targeted

These four vertices are connected. Changes or observations on one often illuminate the others.

## Meta-features

Additional analytic features that can be recorded on an event:

- **Timestamp** — when the activity occurred or was observed
- **Phase** — position in a kill chain or attack lifecycle
- **Result** — outcome (success, failure, partial, unknown)
- **Direction** — direction of the activity (e.g., victim → adversary for exfil)
- **Methodology** — the manner in which the activity was conducted
- **Resources** — supporting elements (funding, personnel, external support)

## Analytic principles

- Every intrusion event can be described with these features.
- Features are linked; discovering one helps discover others.
- The model supports both tactical (single event) and strategic (campaign) analysis.
- It is complementary to kill-chain and ATT&CK-style models.

## Application to text

When analyzing a report or paste:

1. Identify distinct activity threads or events.
2. Extract only what the text states.
3. Place each fact on the correct vertex or meta-feature.
4. Record confidence or source for assessments.
5. Explicitly list gaps.

Do not force a complete diamond if the text does not support it.
