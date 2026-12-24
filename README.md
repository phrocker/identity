# Securing identity in the United States

*An independent proposal for a national digital identity standard. Draft for public review, December 2026.*

Suppose someone publishes your Social Security number, date of birth, address and a scan of your driver’s license tomorrow. Could a stranger file your tax return, redirect your benefits, recover your health portal account or move your phone number to another device?

**Knowing your personal history should never be enough to act as you.**

Now reverse the problem. You lose your wallet and phone in a fire. You still need to pick up a prescription, apply for assistance and prove that the accounts you had yesterday belong to you today. Any national design has to pass both tests.

The United States should adopt a common standard for verifying identity and recording who authorized an action. The proposal starts with a physical card that works without a smartphone. It gives each service a separate public key and keeps records with the organizations responsible for them.

**What should be national?** The rules for accepting credentials, protecting privacy, recovering access and correcting errors. No central service needs a list of every person’s employers, doctors, benefit claims or purchases.

[Identity model](#the-identity-model) · [Everyday uses](#everyday-uses) · [Recovery](#recovery) · [National rollout](#national-rollout) · [Questions for review](#questions-for-public-review)

**Case studies** · [Healthcare](healthcare.md) · [Banking](banking.md)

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

### Who can look up a public key?

A radiology practice needs a public key to send you a report while your card is in your wallet. A bank needs a public key to verify a payment you approved. Neither needs a way to discover your relationship with the other.

**Publish issuer keys.** Anyone can check which institutions may certify which facts and whether their keys are current. Keep residents, their service relationships and their activity out of that directory.

**Exchange personal keys directly.** When you enroll, each service verifies and stores the public keys you give it for specific purposes. A key for receiving reports cannot approve a payment. To replace a key, you must sign the change with an authorized key or complete that service’s recovery process. A directory update alone must never redirect a report or transfer control of an account.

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

An insurer processing an MRI claim receives the required claim fields and supporting evidence. The patient or authorized provider prepares that disclosure before sending it. If the insurer receives an entire chart and hides most of it on screen, a breach can still expose the chart. The [healthcare case study](healthcare.md) follows a patient who loses their card between the scan and the report.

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

### Recovering encrypted records

You can regain access to a patient portal and still be unable to read ten years of encrypted records. The keys needed to open those records must have a recovery path before the loss. Restoring them must never reactivate an old signing key, change where a clinic sends new reports or reinstate a revoked grant.

One option is a [physical token held by the state](healthcare.md#a-physical-state-held-token). It stays available for recovery, with no power to open the archive on its own. If the state and a trustee can recover the archive together, they could also collude. Requiring a patient-held secret prevents those two parties from acting alone, but losing the last copy of that secret could make the archive unreadable forever.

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

Begin with a voluntary trial using synthetic records, two independent issuing jurisdictions and services operated by different organizations. Demonstrate an age check, a change to a benefit destination, a caregiver grant and recovery after a move. Then test a medical claim and a bank payment with the same lost-card scenario. Keep existing service channels available during evaluation.

| Test | Required result |
| --- | --- |
| One service replays a presentation at another. | The recipient and challenge checks fail. |
| Two services compare age-check records. | No matching card serial, public key, status handle or presentation ID links the visits. |
| The issuer goes offline. | Routine verification works within the approved freshness window. Network logs show no per-person callback. Stale evidence cannot authorize a high-risk change. |
| A fraudster has a full identity dossier and a genuine replacement ID. | No existing service binds a new high-risk key on that evidence alone. |
| A preparer edits the refund destination after approval. | The altered return fails verification. The original approval cannot be reused. |
| A caregiver’s grant expires during an open session. | The clinic checks again before the next protected action and refuses it. |
| A directory supplies a different key for a pending report. | The practice holds delivery until it verifies the recipient key through its existing relationship or recovery process. |
| An insurer exposes its entire claim system. | For the test patient, the breach reveals only the authorized claim material. The insurer’s keys cannot open the patient’s archive. |
| A bank submits a debit using a budgeting app’s read permission. | The ledger refuses the debit and leaves the balance unchanged. |
| Two residents are matched incorrectly. | Neither history merges automatically. Both residents can seek review and correction. |
| A resident lacks a phone, fixed address or standard evidence. | A staffed path can reach a decision, explain a denial and accept an appeal without requiring a new online account. |

Measure false acceptance and wrongful rejection separately. Report recovery time, failed applications, appeal outcomes, revocation delay and the number of personal fields shared per operation. Compare assisted and digital channels. Set thresholds before expanding the trial and publish the results without individual activity records.

National adoption depends on decisions about funding, liability for fraudulent issuance, retention limits, lawful exceptions, access for minors and estates, and independent review. A standard cannot settle those questions on its own. Participation should never become a requirement for anonymous or low-risk activities that have no legitimate identity requirement.

## Healthcare case study

An MRI on Monday, a lost wallet on Tuesday and a report on Wednesday. The patient needs the report and years of prior records. The insurer needs evidence for one claim. A state office can replace the card. Which keys should each of them hold?

[Who can unlock a lifetime of health records?](healthcare.md)

## Banking case study

A wallet disappears while a budgeting app is connected, a joint owner is buying groceries and payroll is due. The owner needs to lock one card and replace one view while the account keeps working. **Custody alone conveys no spending authority.** The ledger must reject a voluntary debit unless it can verify the owner’s signature on that payment or a valid delegation that covers it.

[Who can authorize a payment?](banking.md)

## Questions for public review

- How should a resident recover access after losing every device and document when the issuing agency is also the subject of a dispute?
- Should a state office and an independent trustee be able to restore encrypted records together if the owner has lost every recovery secret?
- Which institutions should be allowed to request a full legal identity when a narrower claim would answer their question?
- What evidence would convince an independent reviewer that routine use cannot be tracked across services?

The strongest test of a national identity system is whether a person can keep using essential services, correct a mistake and regain control after a breach without giving any one institution the power to impersonate them.
