# Securing identity in the United States

*An independent proposal for a national digital identity standard. Draft for public review, December 2026.*

Suppose someone publishes your Social Security number, date of birth, address and a scan of your driver’s license tomorrow. Could a stranger file your tax return, redirect your benefits, recover your health portal account or move your phone number to another device?

**Knowing your personal history should never be enough to act as you.**

Now reverse the problem. You lose your wallet and phone in a fire. You still need to pick up a prescription, apply for assistance and prove that the accounts you had yesterday belong to you today. Any national design has to pass both tests.

The United States should adopt a common standard for verifying identity and recording who authorized an action. The proposal starts with a physical card that works without a smartphone. It gives each service a separate public key and keeps records with the organizations responsible for them.

**What should be national?** The rules for accepting credentials, protecting privacy, recovering access and correcting errors. No central service needs a list of every person’s employers, doctors, benefit claims or purchases.

[The identity model](#the-identity-model), [Everyday uses](#everyday-uses), [Recovery](#recovery), [National rollout](#national-rollout), [Banking case study](#banking-case-study)

## The identity model

A state can attest to the name on a record it issued. A licensing board can attest to your professional standing. You can authorize another person to perform a task. Each statement has a different source of authority. A secure system keeps them separate.

| Decision | Who supplies the evidence | What the evidence establishes |
| --- | --- | --- |
| Which record belongs to this person? | An accredited issuer checks the applicant and independent records. | The evidence supports the initial identity binding at a stated level of confidence. |
| Who is here now? | A person unlocks a card and proves control of the key registered with this service. | The current session has the expected credential. |
| What fact does the service need? | The organization responsible for the fact signs a dated statement. | The specific claim, its source, scope and validity period. |
| Who authorized this action? | The person signs the terms or an authorized representative presents evidence of authority. | The named actor may request this particular action within stated limits. |
| May the action take effect? | The service checks current policy, eligibility, revocation and conflicts. | The request satisfies the rules that apply now. |

A valid login alone cannot change the destination of a benefit payment. A valid license cannot open a hospital chart. A replacement ID cannot take over an existing account. Those decisions require additional evidence.

### Replace the SSN as proof of identity

A Social Security number can help an authorized organization match records. A copied number tells a verifier nothing about who is presenting it. Replacing it with a permanent public key or card serial shared across industries would recreate a national tracking identifier.

The transition has three steps.

1. **Stop treating personal information as a secret.** Remove SSNs, the last four digits, credit history and biographical questions from login and account recovery. Test call centers, contractors and in-person desks as well as websites.
2. **Separate record matching from access.** Give each relationship its own identifier. Where an SSN or other taxpayer identifier remains necessary, confine it to the workflow that needs it. Remove it from support screens, routine logs and unrelated APIs.
3. **Reduce collection at the source.** Review each required use with the responsible agency. Replace unnecessary copies with a signed answer to a specific question. Change statutes or program rules where required before retiring an identifier.

The goal is to make a breach less useful for impersonation. Disclosed personal information can still expose people to stalking, discrimination and fraud. Collecting less remains essential.

### A physical card that works across jurisdictions

A state could issue a chip card in the form of a driver’s license or nondriver ID. A person who cannot drive, loses driving privileges or lacks a smartphone must have an independent way to establish identity. The proposal adds digital capabilities beyond what it assumes of any current REAL ID.

The card generates asymmetric key pairs and retains the private keys in its secure element. A PIN unlocks the card locally, with limits on failed attempts. A compatible reader or phone carries the exchange. For consequential actions, a trusted display must show the actual recipient and terms that the card will sign. A tap on an untrusted kiosk is inadequate.

Each service gets a different public key and, where continuity is needed, a different opaque identifier. An age check can return a one-time answer without creating an account. A hospital can recognize a returning patient without learning the key that patient uses with a tax agency.

[NIST’s digital identity guidance](https://pages.nist.gov/800-63-4/sp800-63/dirm/) separates proofing, authentication and federation decisions. Its guidance on [pairwise identifiers](https://pages.nist.gov/800-63-4/sp800-63c/Federation/) explains why different identifiers help, and why shared names, addresses or other data can still link people across services. Germany’s [electronic ID](https://www.ausweisapp.bund.de/fuer-diensteanbieter/leitfaden/technische-hinweise) provides a working example of card-specific and service-specific pseudonyms.

### What crosses the network

```mermaid
sequenceDiagram
    participant I as Issuer
    participant H as Holder and card
    participant S as Service
    participant D as Public trust directory
    I->>H: Issue a signed credential after proofing
    I->>D: Publish issuer keys and status information in batches
    D-->>S: Supply a signed, cacheable update
    S->>H: Identify the service and request a specific claim
    H->>H: Review the request and unlock the card
    H-->>S: Present the claim and proof bound to this request
    S->>S: Check issuer scope, freshness and local authority
    S-->>H: Return a decision and receipt
```

*Figure 1. The issuer can be offline during a routine presentation. The directory publishes which organizations may certify which facts. It has no role in approving an individual transaction.*

The service authenticates itself first. Its request names the purpose, minimum fields, intended recipient, expiration and a fresh challenge. The presentation binds the chosen claims to that recipient and challenge. A captured response must fail at a second service and on replay at the first one.

The service verifies the issuer’s signature and the holder’s proof separately. It must also check that the issuer was authorized to make that particular claim. A university can certify a degree. Its valid signature carries no authority to certify a change of legal name.

**Privacy is a protocol requirement.** A stable certificate serial, shared holder key or person-specific status URL can undo the protection of separate service keys. The pilot must test the entire presentation for correlation, including metadata. It must demonstrate how an issuer-signed claim binds to the holder without exposing the same identifying proof everywhere. Key separation alone does not establish that property.

[NIST’s subscriber-controlled wallet model](https://pages.nist.gov/800-63-4/sp800-63c/Wallets/) and the [W3C status list standard](https://www.w3.org/TR/vc-bitstring-status-list/) offer building blocks. The pilot must still select and test an interoperable credential format, card protocol and approach to selective disclosure.

## Everyday uses

### Filing a tax return

A tax preparer has enough information to complete a return. That access should never become a standing right to submit future returns or change where a refund goes.

The [IRS Identity Protection PIN](https://www.irs.gov/identity-theft-fraud-scams/get-an-identity-protection-pin) is an existing safeguard. In the proposed model, the taxpayer grants the preparer access to draft one return. Before filing, the taxpayer reviews the tax year, filing status, amount owed or expected refund and destination. The card signs the complete return’s digital fingerprint and those terms. The preparer submits it under their own credential.

Changing one digit in the refund destination invalidates the approval. An amendment needs a new authorization. The taxpayer receives a receipt identifying the exact version accepted. Joint filings and legally authorized representatives follow their own approval rules.

### Redirecting public benefits

The [Social Security Administration](https://www.ssa.gov/manage-benefits/update-direct-deposit) describes several ways to update direct deposit, including through a bank. In a pilot, any participating channel could prepare the change. The beneficiary or recognized representative approves the exact new destination under the program’s rules.

If the request fails, preserve the existing destination unless separate fraud procedures require a hold. Give the person a case number and a way to contest the decision. A disputed change of address should never silently terminate eligibility.

### Getting medical care and acting for someone else

Consider an adult who asks a sibling to help schedule appointments. The sibling signs in with their own credential. The grant permits scheduling at one clinic for 60 days. It excludes clinical notes, treatment decisions and further delegation. The clinic records who acted and for whom.

If the patient later loses capacity, a different rule may apply. [HHS guidance on personal representatives](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/personal-representatives/index.html) ties the scope of representation to authority under applicable law. The provider must verify that authority and its limits independently. It must also support applicable emergency procedures when a patient cannot present a card.

The same distinction matters for clinicians. A physician can retain an active state license after leaving a hospital. The hospital must revoke local access when employment or privileges end. Presenting a valid license again cannot restore access to charts.

### Changing a phone, starting a job and enrolling a child

| Situation | Minimum evidence or approval | What stays separate |
| --- | --- | --- |
| A carrier receives a SIM replacement or number transfer request | Proof from a previously enrolled key bound to the line and requested change, or independent recovery. | The newly activated number cannot vouch for the recovery that activated it. |
| A new employee joins an organization | Verified qualifications and the evidence required for onboarding. | Payroll routing, benefits enrollment and production access each need their own approval. |
| A parent designates a school pickup contact | A school-verified relationship plus a grant naming the child, contact and dates. | Pickup authority gives no right to grades, health information or custody changes. |
| A resident proves age | A signed yes-or-no answer for the required threshold, where accepted. | No birth date, home address or persistent account is needed for that check. |
| An AI assistant compares insurance quotes | A time-limited grant to send approved fields to named recipients. | Buying a policy or canceling existing coverage requires fresh authority. |

### A common format for permission

People should be able to recognize the same basic choices in a school office, a clinic or a government portal. This example shows the scope a person reviews. It omits the cryptographic encoding.

```yaml
grant_id: scheduling-42
version: 1
grantor: patient-local-17
delegate: caregiver-key-8
audience: clinic-6
resource: appointments
actions: [list, schedule, reschedule]
valid_from: 2027-01-01T00:00:00Z
expires_at: 2027-03-02T00:00:00Z
allow_redelegation: false
on_card_loss: suspend
```

Unlisted operations are denied. The clinic verifies the grantor’s authority, the delegate’s key, the intended service, the requested action and the current grant status. Revocation blocks future use. It cannot erase information already disclosed.

The person should be able to see **who can do what, when they last did it and how to stop it**. A personal dashboard can assemble receipts directly from services. Its operator should have no power to grant permissions or recover accounts. Synchronizing that history must be optional because a single list of a person’s relationships is itself sensitive.

## Recovery

### First enrollment is the highest-risk binding

A hardware card can faithfully authenticate an impostor if the first credential went to the wrong person. An issuer must validate evidence with authoritative sources, establish that the applicant is the subject of those records, check for conflicts and bind the new public keys in the applicant’s presence. Send an enrollment notice through a previously established channel when available.

People with changed names, inconsistent records, no stable address or few standard documents need a staffed exception process. [NIST’s identity proofing guidance](https://pages.nist.gov/800-63-4/sp800-63a.html) describes trained trusted referees. [Login.gov’s in-person option](https://www.login.gov/help/verify-your-identity/verify-your-identity-in-person/) is a precedent for using a physical service network. A broader program would also need accessible readers, interpreters, free enrollment and replacement options, and a route that works without email or a personal phone.

An apparent duplicate is a reason to investigate. It must never automatically merge two people’s records or lock both people out. The reviewer should record the evidence, give the affected person a safe way to challenge the match and correct downstream records when a decision changes.

### How authority changes over a lifetime

A child should never have to share a parent’s credential. A guardian acts under their own key, with evidence of the relationship and the scope the service recognizes. When guardianship changes, the service reviews that authority. As the young person gains independent rights, the service gives them control of the existing record and retires permissions that no longer apply.

On incapacity or death, a recognized representative acts as themselves. The service checks the evidence, permitted actions and effective dates. Nobody inherits the individual’s private key. A report of death that conflicts with other evidence triggers review and a correction route before irreversible action.

These distinctions apply to immigration and residency as well. Proof of identity alone answers neither a citizenship question nor a program eligibility question. A service must justify asking for either.

### Losing a wallet and phone together

1. **Contain the loss.** A staffed desk or previously enrolled backup can request suspension. A reporting channel cannot set a new PIN, install a key or change the notification address. Give the person a receipt and a safe route to contest a malicious freeze.
2. **Replace the credential.** Use a separately stored recovery key or repeat proofing under the issuer’s published recovery rules. A fresh card generates fresh keys. Notify established contacts, with safe alternatives for people facing abuse.
3. **Recover each relationship.** A service verifies its own prior binding and recovery policy. A replacement civil ID provides evidence. It cannot silently inherit a patient portal, a benefit claim, an employment role or a spending key.
4. **Reapprove sensitive grants.** Show what survived, what was suspended and what expired. A person with no remaining keys needs independent review, a decision deadline and an appeal. Essential services need a documented way to continue while a dispute is open.

There is a real tradeoff. Without a national registry of accounts, the issuer cannot instantly terminate every independent session. Use signed batch updates for credential status and direct revocation for local grants. Let users keep a private recovery list. Publish the worst-case delay for each operation. When status is too old, defer a high-risk change and offer assisted review. Never display “all accounts secured” without acknowledgments from the services concerned.

[NIST’s authenticator lifecycle guidance](https://pages.nist.gov/800-63-4/sp800-63b/events/) informs enrollment of backup authenticators, loss reporting and recovery. The policy for relinking a service remains a separate decision.

### Correcting a record without losing a life history

A resident moves from Maryland to another state and changes their last name. A new address or credential must not create a second benefits history, another medical chart or a new credit identity. The resident can link the old and new relationship keys while both work. After a loss, the service uses its recovery process instead.

The source agency corrects the disputed fact. It issues updated evidence and a correction receipt. The resident can present that evidence selectively to affected services. Each service must explain how it resolved the mismatch and offer a human appeal. Bulk propagation of sensitive changes could expose a protected address or former name.

## National rollout

### Who runs what?

The proposed federation would recognize qualified federal, state, territorial and Tribal issuers under negotiated rules. It would offer a federal enrollment option for people an existing issuer cannot serve. Participation in one program would not automatically enroll anyone in another.

| Responsibility | Proposed operator | Constraint |
| --- | --- | --- |
| Define common evidence, security and accessibility requirements | A public standards process with agencies, Tribal governments, technologists, disability advocates and civil liberties representatives | Publish the requirements, compatibility tests and process for appealing a decision. |
| Accredit and suspend issuers | A separately governed oversight body with independent audit | Limit accreditation to named types of facts. Require multiple approvals for changes to the trust directory. |
| Maintain source records and correct errors | The agency, school, employer, court or licensing body responsible for each fact | Provide evidence of corrections and a path to appeal. |
| Publish issuer keys and scope | Multiple independent operators distributing the same signed directory | Publish institutions and key status. Exclude resident identifiers and transaction histories. |
| Decide a request | The service responsible for the resource | Verify all required evidence, retain a minimal receipt and identify the decision maker. |
| Review abuse and denials | Independent reviewers with powers defined by the program | Investigate wrongful issuance, exclusion and misuse. Publish aggregate outcomes. |

[AAMVA’s Digital Trust Service](https://www.aamva.org/identity/mobile-driver-license-digital-trust-service) illustrates how verifiers can obtain public keys for recognized mobile license issuers. Its [State-to-State Verification Service](https://www.aamva.org/technology/systems/driver-licensing-systems/state-to-state-verification-service-%28s2s%29) illustrates a different job, checking for an existing credential. Keep enrollment checks separate from day-to-day use. A program that must prevent duplicate benefits needs its own lawful matching process and error review.

A compromised issuer could produce convincing false evidence. Publish signed suspension notices, restrict the affected issuer and credential types, and investigate the affected issuance period. Preserve independent relationships while they are reviewed. An issuer outage or dispute must never function as a nationwide switch that disables a person’s life.

### What to build first

Begin with a voluntary trial using synthetic records, two independent issuing jurisdictions and services operated by different organizations. Demonstrate an age check, a change to a benefit destination, a caregiver grant and recovery after a move. Then add a bank as a test of financial authorization. Keep existing service channels available during evaluation.

| Test | Required result |
| --- | --- |
| One service replays a presentation at another. | The recipient and challenge checks fail. |
| Two services compare age-check records. | No matching card serial, public key, status handle or presentation ID links the visits. |
| The issuer goes offline. | Routine verification works within the approved freshness window. Network logs show no per-person callback. Stale evidence cannot authorize a high-risk change. |
| A fraudster has a full identity dossier and a genuine replacement ID. | No existing service binds a new high-risk key on that evidence alone. |
| A preparer edits the refund destination after approval. | The altered return fails verification. The original approval cannot be reused. |
| A caregiver’s grant expires during an open session. | The clinic checks again before the next protected action and refuses it. |
| Two residents are matched incorrectly. | Neither history merges automatically. Both residents can seek review and correction. |
| A resident lacks a phone, fixed address or standard evidence. | A staffed path can reach a decision, explain a denial and accept an appeal without requiring a new online account. |

Measure false acceptance and wrongful rejection separately. Report recovery time, failed applications, appeal outcomes, revocation delay and the number of personal fields shared per operation. Compare assisted and digital channels. Set thresholds before expanding the trial and publish the results without individual activity records.

National adoption depends on decisions about funding, liability for fraudulent issuance, retention limits, lawful exceptions, access for minors and estates, and independent review. A standard cannot settle those questions on its own. Participation should never become a requirement for anonymous or low-risk activities that have no legitimate identity requirement.

## Banking case study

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

*Figure 2. The bank submits a request. The ledger checks the owner’s authorization before posting a debit.*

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

<details>
<summary><strong>Read-only access and card replacement</strong></summary>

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

*Figure 3. A fresh view restores approved access to the same account. The old credentials remain invalid.*

**Bind the new key.** A genuine replacement civil ID alone cannot authorize the change. After independent recovery, the replacement card generates a fresh key pair. The service updates the account’s key version, rejects the old key and records the recovery evidence. The owner reviews the app, scope and expiration before a new view becomes active.

### Decide what survives a freeze

The example keeps fixed-destination bills active under mandates recorded before the freeze. A separate emergency control suspends future collections if the owner suspects fraud. Joint owners retain independent credentials. The ledger keeps historical public keys to verify those grants while rejecting new instructions from the lost card.

</details>

<details>
<summary><strong>Account-level consistency, settlement and outages</strong></summary>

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

*Figure 4. Both postings commit together. The original receipt resolves a lost reply.*

### One durable decision per transfer

A sender that times out queries the existing transfer ID or retries it with identical terms. The service authenticates the caller before disclosing the result. Once T17 commits, the recipient can reconcile it even if its bank was offline. A request that reuses T17 with a new destination fails.

If the banks operate separate ledgers, each must reserve its side and honor the same durable decision to commit or abort. A participant that loses contact keeps its reservation until it learns the outcome. A timeout alone cannot safely reverse an irrevocable transfer.

### The boundary of the guarantee

The pilot trusts the independent service to run the checks and order conflicting requests. To tolerate a compromised operator, independent validators would have to verify the evidence before finality and prevent conflicting decisions. An audit log alone can only expose an invalid entry after the fact.

Actual [interbank settlement](https://www.federalreserve.gov/paymentsystems/fednow-additional-questions-and-answers.htm) also moves value between institutions. A pilot using a single simulated asset leaves funding, finality across payment systems and the identity of the real asset issuer open.

</details>

<details>
<summary><strong>Optional lending and the difference between cash and a claim</strong></summary>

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

</details>

<details>
<summary><strong>Financial acceptance tests and decisions before launch</strong></summary>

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

</details>

## Questions for public review

- How should a resident recover access after losing every device and document when the issuing agency is also the subject of a dispute?
- Which institutions should be allowed to request a full legal identity when a narrower claim would answer their question?
- What evidence would convince an independent reviewer that routine use cannot be tracked across services?

The strongest test of a national identity system is whether a person can keep using essential services, correct a mistake and regain control after a breach without giving any one institution the power to impersonate them.
