# Evaluation protocol — EXIM multimodal cargo and document framework

## Evaluation separation
Measure document extraction, cross-document consistency, cargo-observation comparison, evidence provenance, sensor dependency, and final review decisions as separate tasks. Do not collapse them into one accuracy score.

## Document extraction
- Compare OCR and field extraction against independently annotated ground truth.
- Report field-level precision, recall, exact match and normalized match by field and document type.
- Require every accepted field to include a source-file digest, page and verbatim OCR evidence span.
- Report ungrounded model suggestions, missing fields, invalid JSON and abstentions separately.
- Treat model confidence as uncalibrated until reliability diagrams and proper scoring rules are evaluated.

## Cross-document consistency
Include missing fields, OCR substitutions, unit errors, inconsistent quantities, weights, package counts, identifiers, copied documents, and version changes. Distinguish a real discrepancy from a source-version ambiguity.

## Cargo observation and sensor fusion
Include declaration-versus-observation mismatches, low-quality measurements, missing channels, correlated channels, shared upstream sensors, and conflicting categories. Authenticate sensor identity and source lineage in future field validation; caller-declared dependency groups are not proof of independence.

## Governance and persistence
Every alert must link to evidence. Consequential actions require an authenticated reviewer. Restored verification flags must be re-authenticated. Test event-chain and snapshot tampering, role enforcement, and audit export.

## Current evidence boundary
The local LLM extractor has strict evidence-span validation and a synthetic invoice smoke workflow. The durable SQLite case store and transitive sensor-lineage fusion are unit-tested. These remain component-level prototypes. No integrated end-to-end evaluation, adjudicated real-shipment dataset, physical scanner calibration, customs integration, or operational validation is claimed.
