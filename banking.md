# Who can authorize a payment?

[Securing identity in the United States](README.md) · Banking case study · [Healthcare case study](healthcare.md) · [Telecom case study](telecom.md)

Banking puts the proposal under pressure because a single mistake can move money irrevocably. **Custody alone conveys no spending authority.** A bank may submit an instruction or decline to process it. The account owner’s key authorizes voluntary spending. A bank at either end of a transfer must refuse it unless the owner approved that exact payment. A valid, limited grant also suffices.

The owner signs with an account key that the state card creates for that bank alone. Each bank keeps the key it first saw for an owner. The bank has no administrative route to replace it.

In this page, “the ledger” means the paying bank’s own ledger.

The case study covers account transfers, mandates and read access. Card payments at merchant terminals keep their existing network rules. A merchant terminal is no trusted display.

This applies [zero trust principles](https://csrc.nist.gov/pubs/sp/800/207/final) to the bank itself. A useful test gives an attacker control of the bank’s application and local records. Can the attacker move money to another bank or silently substitute a new owner key? Either outcome fails the design. Three checks stand in the way: the bank at the other end, the owner’s own ledger and an audit. A false posting inside the one bank is a weaker case. The design detects it and does not prevent it.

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

*Figure 1. A bank checks the owner’s authorization before it posts a debit or accepts a transfer.*

## Payment authority

### Opening an account

No account opens unless the card is present. The person taps the card in a branch or on their own phone and enters the PIN. The bank checks the state’s certificate on the identity key and the signed claims. The card then creates an account key for that bank, and the bank keeps it for the life of the relationship.

A thief with a name, a birth date and a Social Security number has no card and opens nothing. An invented person has no card either. The rule takes effect in each state at [the banks’ stage](rollout.md#the-staged-end-to-copies-as-proof). A person with no card asks the state for one, free and ahead of renewal. The one exception is [a state that issues no chip card](rollout.md#a-state-that-issues-no-chip-card). What a recent arrival or a visitor presents is an [open question](README.md#open-questions).

### Who checks the bank

- **The bank at the other end.** A transfer between banks carries the owner’s signature. The sending bank refuses to send without it. The receiving bank checks it against the state’s certificate and refuses to accept without it.
- **The owner’s own ledger.** The owner keeps every grant and every receipt. Comparing that record with the bank’s postings exposes an entry that matches nothing.
- **An audit.** An examiner can reconstruct each debit from its authorization.

A posting inside one bank crosses no boundary. Only the last two checks reach it, and they detect a false entry after the fact. An earlier draft placed an independent ledger operator between the bank and every debit. That design prevents more and needs an institution that does not exist. It now lives in [docs/independent-ledger.md](docs/independent-ledger.md) as research.

This proposal does not call for a central bank digital currency or a retail ledger run by any government.

### Debits the owner did not sign

Banks post many debits that no owner approves one by one. Fees, returned deposits, error corrections and court orders are examples. On the bank's word alone, a compromised bank would label a theft as a fee.

Each such debit resolves under a grant the owner signed or under a named exception with its own evidence.

| Class | Evidence required | What is invalid |
| --- | --- | --- |
| **Fees and interest charges** | A fee schedule that the owner signed as a mandate, with a cap for each period. A new schedule takes effect only when the owner signs it. | A charge outside the schedule or above the cap. |
| **Reversal of a credit** | A reference to the original credit and a return request signed by the institution that sent it. | A reversal the sender did not request, an amount above the original credit, or a second reversal. |
| **Error correction** | An original entry that the bank itself created, and a compensating entry that references it within a published period. | A correction with no original entry, one above the original amount, or one against a credit that another institution sent. |
| **Compulsory order** | The order's reference and issuing authority, recorded as a legal instruction. An auditor can confirm the order with that authority through a channel the bank does not control. | An order the authority does not confirm, or an order recorded as owner consent. |
| **Closure or dormancy** | The notice the bank gave and a payout to a destination the owner registered. An unclaimed-property transfer counts as a compulsory order. | A payout to any other destination. |

The owner receives notice of each one unless the law forbids it. A bank debit that fits no class is invalid. The owner’s ledger shows it as unresolved, and an audit treats it as a false entry.

### Separate the ways an account can be used

The account’s internal identifier stays inside the ledger. Payroll, read access, automatic payments and account administration each use a separate interface. Publishing a payroll address must never create a path for a withdrawal. An account number receives. It never authorizes. A thief who copies one can send money in and take none out.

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

A mandate is a grant with a lane. The utility can create one kind of entry: a charge to itself within the cap. The bank issues short-lived tokens under the mandate. Each token names the mandate and is bound to the utility’s key, so a stolen token is useless to anyone else.

**First bill.** The utility submits invoice 41 for $180. The ledger checks the mandate and records the invoice, amount and remaining $70 allowance in one transaction.

**Retry.** The reply is lost. A second processor resubmits invoice 41. The ledger returns the original receipt. A changed amount under that invoice ID triggers a conflict. A new $100 invoice exceeds the remaining allowance and fails.

**Revocation.** Once the ledger records the revocation, it refuses new collections. It releases reservations that it can still cancel. It shows any irrevocably committed payment. The customer can see exactly what remains payable.

### Compatibility with existing payment systems

The Clearing House offers [credit-only identifiers](https://www.theclearinghouse.org/payment-systems/ACH) for organizations and [replaceable account tokens](https://www.theclearinghouse.org/payment-systems/TCH-Token-Exchange/FAQs). UK [variable recurring payments](https://openbankinguk.github.io/knowledge-base-pub/standards/general/vrp.html) support limits per payment and per period. These are precedents for individual features.

[ACH rules](https://achdevguide.nacha.org/how-ach-works) already require authorization for consumer debits. A deployment needs a way to check that each incoming debit matches an active mandate before honoring it. If a legacy route can bypass the check, the owner’s guarantee stops at that boundary.

Where a taxpayer identifier is required, keep it in compliance systems. [FinCEN’s 2025 orders](https://www.fincen.gov/news/news-releases/fincen-permits-banks-use-alternative-collection-method-obtaining-tin-information) allow covered banks to obtain that information from a third party under conditions. The collection obligation remains.

## Read-only access and card replacement

### A read-only view for a budgeting app

Suppose the owner wants a budgeting app to refresh a household budget while the card stays at home. The owner reviews the following terms on their own phone, then signs once with the card. A read-only grant moves no money, so it needs no [certified reader](chip.md#where-the-person-sees-what-they-sign). These limits are illustrative.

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

A person loses a wallet containing the card. A budgeting app has an open session. A joint owner is buying groceries. Payroll arrives tomorrow. The system should contain the loss while preserving the other owner’s access and incoming wages.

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

**Bind the new key.** A genuine replacement civil ID alone cannot authorize the change. Recovery follows the [recovery floor](recovery.md#a-recovery-floor-every-service-must-meet). The issuer supplies the new card and the bank applies its own wait and notice, with no call between them. The joint owner can object. After that independent recovery, the replacement card generates a fresh key pair. The service updates the account’s key version and rejects the old key. It records the recovery evidence. The owner reviews the app, scope and expiration before a new view becomes active.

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

### How a transfer crosses between banks

The sending bank checks the owner’s signature against the account key it holds and keeps the signed receipt. When the owner also holds the receiving account, the owner signs there too, and the receiving bank checks its own key. When the receiving account belongs to someone else, the receiving bank relies on the sender’s statement that the owner signed. The sender must produce the receipt in a dispute. [The chip page](chip.md#how-a-receiver-checks-a-signer) gives the reason. Both banks record the same transfer ID, so a retry returns the original receipt.

Each bank must reserve its side and honor the same durable decision to commit or abort. A participant that loses contact keeps its reservation until it learns the outcome. A timeout alone cannot safely reverse an irrevocable transfer.

Actual [interbank settlement](https://www.federalreserve.gov/paymentsystems/fednow-additional-questions-and-answers.htm) also moves value between institutions. This case study leaves funding and finality across payment systems open.

## Financial acceptance tests and decisions before launch

Use synthetic balances, two banks and a physical card. Give one client administrative control of its own records. Test whether it can make an unauthorized debit appear final to others.

### Acceptance tests

| Attempt or failure | Required result |
| --- | --- |
| **Present a stolen SSN, payroll alias and authentic replacement ID.** | No new key, view, debt or debit appears on the existing account. |
| **Present a full identity dossier and no card to open an account.** | The bank refuses. |
| **Have the compromised bank send an unsigned transfer to another bank.** | The receiving bank refuses it. The owner’s ledger shows no matching approval. |
| **Present a token that names no mandate.** | The receiving bank refuses it. |
| **Try a copied token from another app or a payment through a view.** | The recipient key check or scope check fails. Neither request discloses new account data. |
| **Race two signed $80 transfers against $100. Retry the winner after losing its reply.** | One transfer settles. The payer has $20, one payee receives $80, and the retry returns the same receipt. |
| **Revoke a payment grant while an invoice is in flight.** | The order of commitment decides the result. A later debit fails. An earlier commitment remains visible. |
| **Lose card A, recover with card C and restore the read-only view.** | After freeze confirmation, the old session and view fail even with a cached token. The joint owner retains access and payroll arrives. |
| **Have the compromised bank post a $50,000 fee inside its own ledger.** | No other bank sees it. The owner’s ledger flags it as unresolved because the signed fee schedule caps the charge. The audit treats it as a false entry. |
| **Have the bank reverse a $200 deposit twice.** | The first reversal resolves. The owner’s ledger flags the second. |
| **Have the compromised bank reverse a payroll credit that the employer’s bank never asked to return.** | The owner’s ledger flags it because no signed return request exists. |
| **Have the compromised bank submit a court order that the court never issued.** | The auditor cannot confirm the order. The owner’s ledger shows the debit as unresolved. |

### Decisions before real funds move

**Governance.** Decide:

- who audits entries inside a single bank
- how fast a flagged entry must be reversed
- how to contest conflicting records

Record compulsory orders under their own legal authority, separate from owner consent.

**Asset and access.** Identify the issuer, who can redeem each claim and who sees unencrypted data. Switching service providers can preserve a claim on the same issuer. Changing who owes the money requires a separate arrangement.

**Pilot exit criterion.** An independent reviewer can reconstruct each debit from its owner authorization, applicable policy, prior balance and final receipt. A bank’s assertion alone can never satisfy that test.

An optional model in which customers lend idle cash to a bank is a separate proposal. It lives in [docs/optional-lending.md](docs/optional-lending.md).

[Return to the national proposal](README.md#case-studies) · [Compare healthcare recovery](healthcare.md#a-physical-state-held-token)
