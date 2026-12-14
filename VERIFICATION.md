# Distribution verification guide

## Partner snapshot verification

1. Open the official [Distribution Explorer](https://riftapp.click/audit/).
2. Enter the exact partner distribution ID supplied for the snapshot.
3. Confirm that the returned snapshot is SEALED and corresponds to the intended campaign and reward asset.
4. Review the public integrity anchors and audit timeline.
5. For your own beneficiary proof, use the exact participant ID, wallet address, displayed amount and issued JSON Merkle proof in the official verification form.
6. Review the result. A successful proof establishes the relationship checked by the verifier against its snapshot commitment, not an actual transfer or independent smart contract security audit.

Do not submit beneficiary details or proofs in public GitHub issues. Independently validate the commitment and encoding rules before treating a proof as independently reproducible.

## Community vesting verification

Wait for official publication of the final allocation snapshot and applicable proof records. Check that the root corresponds to the intended distribution and verified contract, if available. A transaction ID, correct token master, recipient, amount and on-chain execution status are needed to verify a transfer separately.

The current documentation contains no live proof or verified transaction. Missing records are not a successful verification.

---
Source: [RIFT Network Whitepaper](https://riftapp.click/whitepaper/), [FAQ](https://riftapp.click/faq/), [Distribution Explorer](https://riftapp.click/audit/) and supplied project configuration (documentation prepared December 14, 2026). Published project statements are not independent verification of funds, contract deployment or transfers.
