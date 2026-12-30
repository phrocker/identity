# An independent ledger for bank debits

*This design moved out of the [banking case study](../banking.md). It is research. Under [Option C](../banking.md#who-checks-the-bank), each bank verifies the signature for its account when the same person owns both accounts. For a payment to someone else, the receiving bank relies on the sender’s statement.*

An independent operator would stand between a bank and every debit. It would refuse a debit that lacks the owner’s authorization, including one inside a single bank. That prevents what the current model can only detect. It needs an institution that does not exist, and that institution would see every debit it approves.

## How a transfer becomes final

For the pilot, two simulated banks use a common settlement service for a single test asset. Each bank has an application identity, but neither has administrative access to the service. The service checks the owner’s authorization independently and maintains both account partitions.

```mermaid
sequenceDiagram
    participant A as Bank A
    participant S as Settlement service
    participant B as Bank B
    Note over S: Holds both test accounts
    A->>S: Send signed transfer T17 for $500
    S->>S: Debit A, credit B and record T17 in one transaction
    S--xA: Reply lost after commit
    Note over B: The credit can be read later
    A->>S: Retry T17 with the same terms
    S-->>A: Return the original receipt
    B->>S: Reconcile T17 after reconnecting
```

*Figure 1. Both postings commit together. The original receipt resolves a lost reply.*

## One durable decision per transfer

A sender that times out queries the existing transfer ID or retries it with identical terms. The service authenticates the caller before disclosing the result. Once T17 commits, the recipient can reconcile it even if its bank was offline. A request that reuses T17 with a new destination fails.

If the banks operate separate ledgers, each must reserve its side. Each must honor the same durable decision to commit or abort. A participant that loses contact keeps its reservation until it learns the outcome. A timeout alone cannot safely reverse an irrevocable transfer.

## The boundary of the guarantee

The pilot trusts the independent service to run the checks and order conflicting requests. Tolerating a compromised operator takes more: independent validators would have to verify the evidence before finality, and they would also have to prevent conflicting decisions. An audit log alone can only expose an invalid entry after the fact.

Actual interbank settlement also moves value between institutions. A pilot using a single simulated asset leaves funding, finality across payment systems, and the identity of the real asset issuer open.
