# Snapshot records

## Community vesting snapshot

The supplied `vesting_snapshot.json` uses schema version 2 and reports `NOT_PUBLISHED`. Its message states that a final RFT allocation snapshot and an explicit vesting publish operation are required before proofs become available.

The supplied `campaign_config.json` identifies the target as `2027-02-21T00:00:00Z`. This is a campaign target, not a recorded snapshot timestamp or executed transaction.

## Partner distribution snapshots

The public explorer accepts an exact partner distribution ID and returns public records for SEALED snapshots. This is separate from the community vesting status.

## Recommended future publication record

When actual community records are available, publish only approved public metadata: snapshot identifier, actual snapshot time (UTC), schema and allocation version, aggregate eligible count and allocation, integrity commitment with encoding specification, and any verified contract reference. Identify revisions and their relationship to earlier records. This is a proposed publication format, not a claim that such a record exists today.

No individual user records, wallet lists or private proofs should be committed to this repository.

---
Source: [RIFT Network Whitepaper](https://riftapp.click/whitepaper/), [FAQ](https://riftapp.click/faq/), [Distribution Explorer](https://riftapp.click/audit/) and supplied project configuration (documentation prepared December 14, 2026). Published project statements are not independent verification of funds, contract deployment or transfers.
