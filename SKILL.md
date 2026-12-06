---
name: diamond-model
description: "Analyze cyber threat text or reports using the Diamond Model of Intrusion Analysis. Use when the user asks to map adversaries, capabilities, infrastructure, and victims from an incident description, CTI report, or text."
type: workflow
lifecycle: active
---

# Diamond Model — Intrusion Analysis

Map intrusion events from text into the Diamond Model: Adversary, Capability, Infrastructure, Victim, plus meta-features.

## When to use

User provides text (report, paste, alert, article) and asks for Diamond Model analysis, diamond mapping, adversary-capability-infrastructure-victim breakdown, or "analyze this with Diamond Model".

## Workflow

1. Extract all observable facts from the provided text. Do not invent.
2. Classify each fact into one or more vertices or meta-features.
3. Produce a structured Diamond for each distinct intrusion event or activity thread identified.
4. Note gaps explicitly (what is not established).
5. Output in the template below. Keep language precise; use the source's own terms where possible.

## Vertices

| Vertex | Definition | Typical indicators from text |
|--------|------------|------------------------------|
| **Adversary** | The actor or group performing the intrusion | Named group, persona, suspected nation-state, criminal entity |
| **Capability** | Tools, malware, techniques, exploits used | Malware names, exploit kits, specific TTPs, scripts |
| **Infrastructure** | Physical or logical resources used to deliver or control | Domains, IPs, servers, email accounts, certificates, C2 |
| **Victim** | Target of the activity | Organization, sector, individual, system type, geography |

## Meta-features

- Timestamp (when)
- Phase (kill-chain phase if stated)
- Result (success, failure, partial)
- Direction (inbound, outbound, lateral)
- Methodology (how the activity was conducted)
- Resources (funding, personnel, supporting systems)

## Output template

```
## Diamond Analysis

**Event / thread:** [short label]

### Adversary
- [facts with source pointers]

### Capability
- [facts]

### Infrastructure
- [facts]

### Victim
- [facts]

### Meta-features
- Timestamp: 
- Phase: 
- Result: 
- Direction: 
- Methodology: 
- Resources: 

### Gaps / Not established
- [list what the text does not support]
```

If multiple related events exist, produce one diamond per event and note relationships (e.g., shared infrastructure).

## Rules

- Ground every claim in the supplied text. Cite the relevant sentence or phrase.
- Distinguish fact from assessment. Label assessments clearly.
- Do not fill empty vertices with speculation.
- If the text is thin, state the limitation and list what additional data would be needed.

## References

See `references/diamond-model.md` for full model description, original paper concepts, and worked examples.
