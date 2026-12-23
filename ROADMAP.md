# Research and system roadmap

## Original framework ambition

The intended system is an evidence-preserving multimodal cargo and customs-assistance framework connecting:

- trade documents and declarations (commercial invoice, packing list, Bill of Entry, Shipping Bill and related records);
- shipment identity and logistics observations (truck/container identifiers, declared and observed weights, seal and package information);
- future physical sensing streams (for example, X-ray, RFID and other scanner modalities) and item-level cargo observations;
- HS/RITC classification context and customs workflow references;
- source provenance, timestamps/freshness, confidence, dependence/correlation and conflicts;
- human verification, action authorization, escalation and an auditable evidence trail.

The long-term objective is not to make an opaque scanner or an autonomous customs decision-maker. It is to reconcile declared, documentary and observed evidence, identify discrepancies, explain uncertainty, and route consequential decisions to authorized human reviewers.

## Research sequence

1. Formalize a typed multimodal evidence schema with source identity, lineage, timestamps, calibration status, uncertainty and decision consequence.
2. Connect executable synthetic document and cargo-observation experiments.
3. Define sensor-data evaluation protocols, including calibration, false positives/negatives, occlusion, domain shift, sensor dependence and adversarial manipulation.
4. Compare document-only, sensor-only and fused evidence policies; retain disagreement instead of hiding it through naive fusion.
5. Add permissioned adapters for scanner/RFID and shipment systems only when real interfaces and lawful data are available.
6. Evaluate cross-document and document-to-observation consistency, including HS/RITC mismatch, weight variance, container identity and package-level discrepancies.
7. Add human-review and action-gating experiments with traceable reasons and reversible decisions.
8. Add empirical results only when data provenance, evaluation code and reproduction are available.

## Current implementation boundary

This repository is an architecture manuscript and research protocol. It does not implement physical scanners, X-ray/THz/RFID hardware, live customs integrations, or a deployed cargo system. Its ambition is preserved here as a target architecture, not as a claim of completed capability.
