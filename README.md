# palm-traceability-system

This repository contains the smart contracts, research instruments, and evaluation data for a governance analytics framework for compliance-driven traceability in Indonesia's palm oil export supply chain. The framework links standardized evidence objects, role-based validation, explicit workflow states, and tamper-evident records to support audit readiness under RSPO, ISPO, and EUDR requirements.

## Contents

### Smart contracts (Solidity)

| File | Function | Corresponding algorithm |
|---|---|---|
| `StakeholderRegistry.sol` | Stakeholder registration and role-based access control | StakeholderRegistrationSystem (Algorithm C.1) |
| `StakeholderDataRecording.sol` | Batch-level recording of traceability events and certification document hashes | StakeholderDataRecording (Algorithm C.2) |
| `TraceabilityViewQR.sol` | Read-only, QR-based provenance and certification verification for downstream actors and consumers | QR-BasedConsumerAccess (Algorithm C.3) |

The contracts were written in Solidity, developed in Remix IDE, and tested on the Polygon Amoy Testnet. Supporting documents are stored on IPFS, and their content identifiers are anchored on-chain.

### Research instruments

- `Expert-Interview-Guide.md`: semi-structured interview guide for palm oil supply chain actors.
- `Evaluation-Instruments-Round2.md`: instruments used in the current evaluation round, namely a 14-item access-governance instrument and an 8-item overall satisfaction instrument (5-point Likert scale).
- `Evaluation-Questionnaire.md`: summary of an earlier validation round of a prototype version, which used a different 15-item instrument and a different respondent group. It is retained for transparency and is not part of the current evaluation.

### Evaluation data (current round)

- `data/questionnaire_round2.csv`: item-level ratings from nine role-based respondents (R1 to R9), one per stakeholder role, for the 14 access-governance items (AG01 to AG14) and the 8 satisfaction items (OS01 to OS08).
- `data/comparative_cases.csv`: case-level results of the scenario-based comparison between the baseline (manual records) and the proposed system across eight cases (C1 to C8). Retrieval time (RT) and verification latency (VL) are in minutes and are means of three independent experts.

## Citation

Citation details will be added once the associated article is published.

## License

This repository is licensed under the MIT License. See `LICENSE` for details.
