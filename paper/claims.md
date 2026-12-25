# Claims Ledger

| Claim | Status | Boundary |
|---|---|---|
| Field-level evidence records preserve value, source hash, page and evidence span | Implemented | Caller-supplied metadata; no origin authentication |
| Duplicate file hashes are not counted as independent support | Implemented | Byte identity only |
| Multiple hashes under one logical document ID trigger version ambiguity | Implemented | No authenticated document lineage |
| Categorical fusion counts caller-declared dependency groups once | Implemented | Group independence is not authenticated |
| Synthetic threshold benchmark reports confusion metrics and Wilson intervals | Implemented | Generated scenarios only |
| Physical cargo scanner integration exists | No | External sensor input only |
| Customs-system integration or regulatory approval exists | No | Not implemented |
| Real-shipment accuracy or operational safety is validated | Not established | No adjudicated operational benchmark |
| Peer-reviewed publication or arXiv submission | No | Manuscript in preparation |

| Local LLM extraction candidates are accepted only with OCR-grounded evidence spans | Implemented and unit-tested | Does not validate semantic correctness or calibrate confidence |
| Transitive declared sensor lineage merges dependent observations | Implemented and unit-tested | Lineage assertions are caller-declared, not authenticated |
| Case snapshots and event records are hash-checked in SQLite | Implemented and unit-tested | Local hashes are not tamper-proof; no signed external checkpoint |
