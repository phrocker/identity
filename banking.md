# Who can authorize a payment?

[Securing identity in the United States](README.md) · Banking case study · [Healthcare case study](healthcare.md)

Banking puts the proposal under pressure because a single mistake can move money irrevocably. **Custody alone conveys no spending authority.** A bank may submit an instruction or decline to process it. The account owner’s keys authorize voluntary spending. The ledger must reject a debit unless it can verify the owner’s approval of that exact payment or a valid, limited delegation.

The pilot uses a separate banking card with its own keys. The owner registers spending keys, joint-owner rules and an independent recovery policy with the ledger service. The bank has no administrative route to replace them. One physical card could hold isolated credentials, but losing it would interrupt both functions.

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

### Separate the ways an account can be used

The account’s internal identifier stays inside the ledger. Payroll, read access, automatic payments and account administration each use a separate interface. Publishing a payroll address must never create a path for a withdrawal.

| Interface | What it permits | What the ledger rejects |
| --- | --- | --- |
| **Deposit address** | An employer can send wages to an alias. | A debit or balance request using that alias. |
| **Read-only view** | A named app can read selected fields. | A transfer or request to enroll a new credential. |
| **Payment mandate** | A named biller can request payment within signed limits. | A substitute payee, excess amount or expired mandate. |
| **Owner controls** | Enrolled keys can approve changes under account rules. | A bank administrator changing the owner or recovery rules alone. |

### A $250 monthly utility mandate

The card signs the utility’s verified identity, fixed destination, account, currency, expiry and a total cap of $250 per calendar month in the account’s time zone. The owner sees those terms before signing. Every processor must use the same mandate and invoice identifiers.

**First bill.** The utility submits invoice 41 for $180. The ledger checks the mandate and records the invoice, amount and remaining $70 allowance in one transaction.

**Retry.** The reply is lost. A second processor resubmits invoice 41. The ledger returns the original receipt. A changed amount under that invoice ID triggers a conflict. A new $100 invoice exceeds the remaining allowance and fails.

**Revocation.** Once the ledger records the revocation, it refuses new collections. It releases reservations that can still be canceled and shows any irrevocably committed payment. The customer can see exactly what remains payable.

### Compatibility with existing payment systems

The Clearing House offers [credit-only identifiers](https://www.theclearinghouse.org/payment-systems/ACH) for organizations and [replaceable account tokens](https://www.theclearinghouse.org/payment-systems/TCH-Token-Exchange/FAQs). UK [variable recurring payments](https://openbankinguk.github.io/knowledge-base-pub/standards/general/vrp.html) support limits per payment and per period. These are precedents for individual features.

[ACH rules](https://achdevguide.nacha.org/how-ach-works) already require authorization for consumer debits. A deployment needs a way to check that each incoming debit matches an active mandate before honoring it. If a legacy route can bypass the check, the owner’s guarantee stops at that boundary.

Where a taxpayer identifier is required, keep it in compliance systems. [FinCEN’s 2025 orders](https://www.fincen.gov/news/news-releases/fincen-permits-banks-use-alternative-collection-method-obtaining-tin-information) allow covered banks to obtain that information from a third party under conditions. The collection obligation remains.

## Read-only access and card replacement

### A read-only view for a budgeting app

Suppose the owner wants a budgeting app to refresh a household budget while the banking card stays at home. The owner reviews the following terms on a trusted display, then signs once with the banking card. These limits are illustrative.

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

**Background access.** The recipient proves possession of its own key on each request. The service checks the active grant, version, account, expiry and rate limit. It returns only the approved fields. A request to read another account fails even if the app authenticates correctly.

[OAuth Rich Authorization Requests](https://www.rfc-editor.org/rfc/rfc9396.html) can describe separate read and payment actions. [FAPI 2.0](https://openid.net/specs/fapi-security-profile-2_0-final.html) binds access tokens to the requesting client. The ledger still has to check the transaction details and current policy.

### Replacing a lost card without closing the account

A person loses a wallet containing the civil ID and the banking card. A budgeting app has an open session, a joint owner is buying groceries, and payroll arrives tomorrow. The system should contain the loss while preserving the other owner’s access and incoming wages.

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

**Bind the new key.** A genuine replacement civil ID alone cannot authorize the change. After independent recovery, the replacement card generates a fresh key pair. The service updates the account’s key version, rejects the old key and records the recovery evidence. The owner reviews the app, scope and expiration before a new view becomes active.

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

Verify that the signed request binds the account, recipient, amount, currency and unique transfer ID. For a delegated payment, verify the owner’s grant and the actor’s signed request. Check the current keys, grant version and limits again at commit.

In one [serializable transaction](https://www.postgresql.org/docs/current/transaction-iso.html), check for duplicates, consume the allowance, update both balances and record the paired entries and receipt. A retry after a conflict must recheck the latest state. Corrections append compensating entries and preserve the original evidence.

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

If the banks operate separate ledgers, each must reserve its side and honor the same durable decision to commit or abort. A participant that loses contact keeps its reservation until it learns the outcome. A timeout alone cannot safely reverse an irrevocable transfer.

### The boundary of the guarantee

The pilot trusts the independent service to run the checks and order conflicting requests. To tolerate a compromised operator, independent validators would have to verify the evidence before finality and prevent conflicting decisions. An audit log alone can only expose an invalid entry after the fact.

Actual [interbank settlement](https://www.federalreserve.gov/paymentsystems/fednow-additional-questions-and-answers.htm) also moves value between institutions. A pilot using a single simulated asset leaves funding, finality across payment systems and the identity of the real asset issuer open.

## Optional lending and the difference between cash and a claim

What if customers could lend small amounts of idle cash to a bank under terms they sign in advance? The bank could pool many such loans. The ledger would track each customer’s exposure separately, even when the bank uses the funds together.

### Two different balance sheets

A conventional [bank deposit](https://www.bankofengland.co.uk/paper/2021/new-forms-of-digital-money) is already a claim on the bank. When a bank makes a new loan, it can record a loan asset and a matching [deposit liability](https://www.federalreserve.gov/econres/notes/feds-notes/understanding-bank-deposit-growth-during-the-covid-19-pandemic-20220603.html) for the borrower. It does not need to debit a particular saver. Requiring signatures for payments is compatible with that model.

The optional lending model starts with funds held separately for the owner and backed in full. The bank requests a loan from the owner. On acceptance, cash passes to the bank and the owner receives a claim for repayment. The ledger records that exchange. Real custody arrangements must establish who owns the underlying assets and keep them separate.

### An illustrative overnight loan

The owner signs a policy allowing one bank to borrow up to 70% of a $100,000 opening balance, provided $30,000 remains available immediately after the draw. The bank must pledge eligible collateral, pay at least 4.5% annual interest and repay within 24 hours. Assume no other activity.

| Account state | Spendable cash | Principal owed | Interest paid |
| --- | ---: | ---: | ---: |
| **Before the draw** | $100,000.00 | $0.00 | $0.00 |
| **Bank draws $70,000** | $30,000.00 | $70,000.00 | $0.00 |
| **After full repayment** | $100,008.63 | $0.00 | $8.63 |

Interest uses one day at 4.5% on a 365-day basis, rounded to cents. The last row includes the interest in spendable cash. The bank records a matching borrowing obligation when it receives the funds.

### What the owner can revoke

The owner can stop future draws and renewals. Already borrowed principal remains due under the agreement. Early access requires a funded redemption mechanism. A missed payment leaves a claim outstanding and triggers the agreed default process.

The [FDIC’s discussion of repo sweeps](https://www.fdic.gov/sites/default/files/2024-03/fil09009.pdf#page=3) offers a precedent for securing overnight funding. Before a real pilot, establish collateral valuation, custody, priority on default and loss allocation. A borrower can default. The example assumes no deposit insurance.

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
| **Race a $70,000 draw and a $40,000 withdrawal against $100,000.** | Only one can post in full. If the withdrawal wins, a fresh draw is limited to $30,000 to preserve the cash floor. |

### Decisions before real funds move

**Governance.** Decide who appoints validators, which failures the system can tolerate and how to contest conflicting records. Record compulsory orders under their own legal authority, separate from owner consent.

**Asset and access.** Identify the issuer, who can redeem each claim and who sees unencrypted data. Switching service providers can preserve a claim on the same issuer. Changing who owes the money requires a separate arrangement.

**Pilot exit criterion.** An independent reviewer can reconstruct each debit from its owner authorization, applicable policy, prior balance and final receipt. A bank’s assertion alone can never satisfy that test.

[Return to the national proposal](README.md#banking-case-study) · [Compare healthcare recovery](healthcare.md#a-physical-state-held-token)
