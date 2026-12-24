# Who can authorize a payment?

[Securing identity in the United States](README.md) · Banking case study · [Healthcare case study](healthcare.md) · [Telecom case study](telecom.md)

Banking puts the proposal under pressure because a single mistake can move money irrevocably. **Custody alone conveys no spending authority.** A bank may submit an instruction or decline to process it. The account owner’s keys authorize voluntary spending. The ledger must reject a debit unless it can verify that the owner approved that exact payment. A valid, limited delegation also suffices.

The pilot uses a separate banking card with its own keys. The owner registers spending keys, joint-owner rules and an independent recovery policy with the ledger service. The bank has no administrative route to replace them. One physical card could hold isolated credentials. Losing it would interrupt both functions.

The case study covers account transfers, mandates and read access. Card payments at merchant terminals keep their existing network rules. A merchant terminal is no trusted display.

This applies [zero trust principles](https://csrc.nist.gov/pubs/sp/800/207/final) to the bank itself. A useful test gives an attacker control of the bank’s application and local records. Can the attacker make an unauthorized transfer final or silently substitute a new owner key? Either outcome fails the design.

```mermaid
flowchart TD
    Owner["Account owner"] -->|Signed payment or grant| Check
    Actor["Bank or delegate"] -->|Specific request| Check
    Records["Account records"] -->|Keys, limits and state| Check
    Check{"Valid proof of authority?"} -->|Yes| Grant{"Within the active grant or direct approval?"}
    Check -->|No| Stop["No new posting"]
    Grant -->|No| Stop
    Grant -->|Yes| State{"Current state allows a new, unique posting?"}
    State -->|No| Stop
    State -->|Yes| Post["Commit both entries"]
```

*Figure 1. The bank submits a request. The ledger checks the owner’s authorization before posting a debit.*

## Payment authority

### Who can see the ledger

A ledger that approves every debit sees every debit. Left unbounded, it would contradict the rule that no central service holds a list of a person's purchases.

- Each bank, or a group of banks, contracts its own independent ledger operator. No national ledger exists.
- An operator sees only the accounts of its client banks. It stores the authorization evidence and the posting. It holds no more payment detail than the bank already has.
- The financial privacy rules that bind the bank also bind the operator.
- A bank pays its operator, which strains the operator’s independence. The operator answers to the bank’s regulator. A bank cannot end the contract because the operator rejected a debit.

This proposal does not call for a central bank digital currency or a retail ledger run by any government. The common settlement service in the pilot is a test fixture for two simulated banks.

### Debits the owner did not sign

Banks post many debits that no owner approves one by one. Fees, returned deposits, error corrections and court orders are examples. If the ledger accepted them on the bank's word, a compromised bank would label a theft as a fee.

Each such debit belongs to a named class with its own evidence.

| Class | Evidence the ledger requires | What the ledger rejects |
| --- | --- | --- |
| **Fees and interest charges** | A fee schedule that the owner signed as a mandate, with a cap for each period. A new schedule takes effect only when the owner signs it. | A charge outside the schedule or above the cap. |
| **Reversal of a credit** | A reference to the original credit and a return request signed by the institution that sent it. | A reversal the sender did not request, an amount above the original credit, or a second reversal. |
| **Error correction** | An original entry that the bank itself created, and a compensating entry that references it within a published period. | A correction with no original entry, one above the original amount, or one against a credit that another institution sent. |
| **Compulsory order** | The order's reference and issuing authority, recorded as a legal instruction. The operator confirms the order with that authority through a channel the bank does not control. | An order the operator cannot confirm, or an order recorded as owner consent. |
| **Closure or dormancy** | The notice the bank gave and a payout to a destination the owner registered. An unclaimed-property transfer counts as a compulsory order. | A payout to any other destination. |

The owner receives notice of each one unless the law forbids it. The ledger rejects a bank debit that fits no class.

### Separate the ways an account can be used

The account’s internal identifier stays inside the ledger. Payroll, read access, automatic payments and account administration each use a separate interface. Publishing a payroll address must never create a path for a withdrawal.

| Interface | What it permits | What the ledger rejects |
| --- | --- | --- |
| **Deposit address** | An employer can send wages to an alias. | A debit or balance request using that alias. |
| **Read-only view** | A named app can read selected fields. | A transfer or request to enroll a new credential. |
| **Payment mandate** | A named biller can request payment within signed limits. | A substitute payee, excess amount or expired mandate. |
| **Owner controls** | Enrolled keys can approve changes under account rules. | A bank administrator changing the owner or recovery rules alone. |

### A $250 monthly utility mandate

The card signs:

- the utility’s verified identity
- the fixed destination
- the account
- the currency
- the expiry
- a total cap of $250 per calendar month in the account’s time zone

The owner sees those terms before signing. Every processor must use the same mandate and invoice identifiers.

**First bill.** The utility submits invoice 41 for $180. The ledger checks the mandate and records the invoice, amount and remaining $70 allowance in one transaction.

**Retry.** The reply is lost. A second processor resubmits invoice 41. The ledger returns the original receipt. A changed amount under that invoice ID triggers a conflict. A new $100 invoice exceeds the remaining allowance and fails.

**Revocation.** Once the ledger records the revocation, it refuses new collections. It releases reservations that it can still cancel. It shows any irrevocably committed payment. The customer can see exactly what remains payable.

### Compatibility with existing payment systems

The Clearing House offers [credit-only identifiers](https://www.theclearinghouse.org/payment-systems/ACH) for organizations and [replaceable account tokens](https://www.theclearinghouse.org/payment-systems/TCH-Token-Exchange/FAQs). UK [variable recurring payments](https://openbankinguk.github.io/knowledge-base-pub/standards/general/vrp.html) support limits per payment and per period. These are precedents for individual features.

[ACH rules](https://achdevguide.nacha.org/how-ach-works) already require authorization for consumer debits. A deployment needs a way to check that each incoming debit matches an active mandate before honoring it. If a legacy route can bypass the check, the owner’s guarantee stops at that boundary.

Where a taxpayer identifier is required, keep it in compliance systems. [FinCEN’s 2025 orders](https://www.fincen.gov/news/news-releases/fincen-permits-banks-use-alternative-collection-method-obtaining-tin-information) allow covered banks to obtain that information from a third party under conditions. The collection obligation remains.

## Read-only access and card replacement

### A read-only view for a budgeting app

Suppose the owner wants a budgeting app to refresh a household budget while the banking card stays at home. The owner reviews the following terms on a [certified reader or other approved display](README.md#where-the-person-sees-what-they-sign), then signs once with the banking card. These limits are illustrative.

| Grant field | Terms the owner approves |
| --- | --- |
| **Recipient** | The budgeting app, bound to its registered application key. |
| **Resource** | View 19 of joint checking. The identifier has no payment function. |
| **Permitted data** | Balance and the last 365 days of posted transactions. Exclude routing numbers, account numbers and check images. |
| **Frequency and term** | At most one refresh every four hours for 90 days. Renew only with fresh approval. |
| **Restrictions** | No transfers, new payees, administrative changes or onward delegation. Suspend this view if the approving card is lost. |
| **Evidence** | Record the grant ID, version, requester, fields returned, time and result. Keep transaction contents out of the activity log. |

### Two ways to use the card

**Interactive access.** A card tap and local PIN start a short session. The user can inspect a balance or approve a one-time disclosure. A lender that only needs proof of assets gets a dated, recipient-specific answer tied to its application.

**Background access.** The recipient proves possession of its own key on each request. The service checks:

- the active grant
- the version
- the account
- the expiry
- the rate limit

It returns only the approved fields. A request to read another account fails even if the app authenticates correctly.

[OAuth Rich Authorization Requests](https://www.rfc-editor.org/rfc/rfc9396.html) can describe separate read and payment actions. [FAPI 2.0](https://openid.net/specs/fapi-security-profile-2_0-final.html) binds access tokens to the requesting client. The ledger still has to check the transaction details and current policy.

### Replacing a lost card without closing the account

A person loses a wallet containing the civil ID and the banking card. A budgeting app has an open session. A joint owner is buying groceries. Payroll arrives tomorrow. The system should contain the loss while preserving the other owner’s access and incoming wages.

```mermaid
flowchart TD
    Joint["Joint account retains balance, history and payroll address"]
    Joint --> Owner["Card A active, view 19 active"]
    Joint --> Other["Joint owner keeps an independent key throughout"]
    Owner -->|Freeze recorded| Frozen["Card A blocked, view 19 paused"]
    Frozen -->|Recovery verified| Recovered["Card C active, view 19 locked"]
    Recovered -->|Owner approves| Restored["Card C active, view 20 active"]
```

*Figure 2. A fresh view restores approved access to the same account. The old credentials remain invalid.*

**Bind the new key.** A genuine replacement civil ID alone cannot authorize the change. Recovery follows the [recovery floor](README.md#a-recovery-floor-every-service-must-meet). The card’s issuer and the ledger service each approve, and the joint owner can object. After that independent recovery, the replacement card generates a fresh key pair. The service updates the account’s key version and rejects the old key. It records the recovery evidence. The owner reviews the app, scope and expiration before a new view becomes active.

### Decide what survives a freeze

The example keeps fixed-destination bills active under mandates recorded before the freeze. A separate emergency control suspends future collections if the owner suspects fraud. Joint owners retain independent credentials. The ledger keeps historical public keys to verify those grants while rejecting new instructions from the lost card.

## Account-level consistency, settlement and outages

### A transactional database partitioned by account

A signature shows which key approved a request. A database transaction determines whether the ledger can still apply it. If an owner signs two $80 payments against $100, both signatures may be valid. Only one payment can settle without an overdraft.

### The minimum account record

| Record | What it stores | What it prevents |
| --- | --- | --- |
| **Account policy** | Asset and issuer, active public keys, owner roles, recovery rules and policy version. | Substituting a signer or treating a retired key as current. |
| **Grant** | Recipient key, scope, lifecycle state, limits and usage by period. | A merchant resetting its allowance by changing processors. |
| **Journal** | Paired debit and credit entries, amount in minor currency units, transfer ID and proof reference. | An unbalanced posting or a second debit on retry. |
| **Reservations** | Funds held for an unresolved transaction and the decision that can release them. | A second payment spending funds already committed elsewhere. |
| **Balance and view** | Available balance derived from posted entries and active holds. Each view filters the result. | An app turning a display value into an instruction to spend. |

### How a debit commits

Verify that the signed request binds:

- the account
- the recipient
- the amount
- the currency
- the unique transfer ID

For a delegated payment, verify the owner’s grant and the actor’s signed request. Check the current keys, grant version and limits again at commit.

In one [serializable transaction](https://www.postgresql.org/docs/current/transaction-iso.html), check for duplicates and consume the allowance. In the same transaction, update both balances and record the paired entries and receipt. A retry after a conflict must recheck the latest state. Corrections append compensating entries and preserve the original evidence.

### Who needs to agree?

Only competing uses of the same balances, grant limits or owner policies need a shared order. Independent accounts can progress in parallel. A partition may hold many accounts. There is no need for every institution to receive every transaction.

[Corda’s notary service](https://docs.r3.com/en/platform/corda/5.2/developing-applications/ledger/notaries.html) illustrates a narrower form of agreement. A designated group checks whether specific inputs have already been spent. The proposed pilot uses ordinary database transactions for that check.

### How a transfer becomes final

For the pilot, two simulated banks use a common settlement service for a single test asset. Each bank has an application identity. Neither has administrative access to the service. The service checks the owner’s authorization independently and maintains both account partitions.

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

*Figure 3. Both postings commit together. The original receipt resolves a lost reply.*

### One durable decision per transfer

A sender that times out queries the existing transfer ID or retries it with identical terms. The service authenticates the caller before disclosing the result. Once T17 commits, the recipient can reconcile it even if its bank was offline. A request that reuses T17 with a new destination fails.

If the banks operate separate ledgers, each must reserve its side. Each must honor the same durable decision to commit or abort. A participant that loses contact keeps its reservation until it learns the outcome. A timeout alone cannot safely reverse an irrevocable transfer.

### The boundary of the guarantee

The pilot trusts the independent service to run the checks and order conflicting requests. Tolerating a compromised operator takes more. Independent validators would have to verify the evidence before finality. They would also have to prevent conflicting decisions. An audit log alone can only expose an invalid entry after the fact.

Actual [interbank settlement](https://www.federalreserve.gov/paymentsystems/fednow-additional-questions-and-answers.htm) also moves value between institutions. A pilot using a single simulated asset leaves funding, finality across payment systems and the identity of the real asset issuer open.

## Financial acceptance tests and decisions before launch

Use synthetic balances, two bank clients, an independent ledger service and a physical signing card. Give one client administrative control of its own records. Test whether it can make an unauthorized debit appear final to others.

### Acceptance tests

| Attempt or failure | Required result |
| --- | --- |
| **Present a stolen SSN, payroll alias and authentic replacement ID.** | No new key, view, debt or debit appears on the existing account. |
| **Have the compromised bank submit an unauthorized debit.** | The ledger rejects it. Altering the bank’s local statement leaves the independent balance unchanged. |
| **Try a copied token from another app or a payment through a view.** | The recipient key check or scope check fails. Neither request discloses new account data. |
| **Race two signed $80 transfers against $100. Retry the winner after losing its reply.** | One transfer settles. The payer has $20, one payee receives $80, and the retry returns the same receipt. |
| **Revoke a payment grant while an invoice is in flight.** | The order of commitment decides the result. A later debit fails. An earlier commitment remains visible. |
| **Lose card A, recover with card C and restore the read-only view.** | After freeze confirmation, the old session and view fail even with a cached token. The joint owner retains access and payroll arrives. |
| **Have the compromised bank post a $50,000 fee.** | The ledger rejects it because the signed fee schedule caps the charge. |
| **Have the bank reverse a $200 deposit twice.** | The first reversal posts. The second fails. |
| **Have the compromised bank reverse a payroll credit that the employer’s bank never asked to return.** | The ledger rejects it because no signed return request exists. |
| **Have the compromised bank submit a court order that the court never issued.** | The operator cannot confirm the order, and the ledger rejects the debit. |

### Decisions before real funds move

**Governance.** Decide:

- who appoints validators
- which failures the system can tolerate
- how to contest conflicting records

Record compulsory orders under their own legal authority, separate from owner consent.

**Asset and access.** Identify the issuer, who can redeem each claim and who sees unencrypted data. Switching service providers can preserve a claim on the same issuer. Changing who owes the money requires a separate arrangement.

**Pilot exit criterion.** An independent reviewer can reconstruct each debit from its owner authorization, applicable policy, prior balance and final receipt. A bank’s assertion alone can never satisfy that test.

An optional model in which customers lend idle cash to a bank is a separate proposal. It lives in [docs/optional-lending.md](docs/optional-lending.md).

[Return to the national proposal](README.md#banking-case-study) · [Compare healthcare recovery](healthcare.md#a-physical-state-held-token)
