# Securing identity in the United States

*An independent proposal for a national digital identity standard. Draft for public review, December 2026.*

Suppose someone publishes your Social Security number, date of birth, address and a scan of your driver’s license tomorrow. Could a stranger file your tax return, redirect your benefits, recover your health portal account or move your phone number to another device?

**Knowing your personal history should never be enough to act as you.**

Now reverse the problem. You lose your wallet and phone in a fire. You still need to pick up a prescription and apply for assistance. You also need to prove that the accounts you had yesterday belong to you today. Any national design has to pass both tests.

The United States should adopt a common standard for verifying identity and recording who authorized an action. The proposal puts a chip in every driver’s license and state ID card. The chip works without a smartphone. It gives each service a separate key and keeps records with the organizations responsible for them.

**What should be national?** The rules for accepting credentials, protecting privacy, recovering access and correcting errors. No central service needs a list of every person’s employers, doctors, benefit claims or purchases.

[Identity model](#the-identity-model) · [Everyday uses](#everyday-uses) · [Recovery](#recovery) · [National rollout](#national-rollout) · [Questions for review](#questions-for-public-review)

**Case studies** · [Healthcare](healthcare.md) · [Banking](banking.md) · [Telecom](telecom.md) · [Propose one](case-study-template.md)

**Model** · [The current model](model.md) · [Threat model](threat-model.md)

**Objections** · [The case against this proposal](objections.md)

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

### A chip in every state card

Every state would put a chip in each driver’s license and nondriver ID card it issues, switched on by default. That includes cards outside the federal standard. The chip carries no field for immigration status.

Issuing the chip is mandatory. Using it is the person’s choice, with one exception: [a bank account needs it](#first-uses). That makes the card necessary in practice. A card for people who do not drive is therefore free, and a staffed desk serves people with few documents. Some people cannot drive, lose driving privileges or lack a smartphone. They must have an independent way to establish identity.

The chip uses standards that exist today. It generates key pairs and retains the private keys in its secure element. A PIN unlocks it, with limits on failed attempts. It taps to a phone or plugs into a laptop, so sign-in needs no reader. It must reveal nothing that identifies the holder before the PIN is entered. The card has no screen, so [a high-value action needs a reader that shows what the chip will sign](#where-the-person-sees-what-they-sign).

Each service gets a different sign-in key. A hospital can recognize a returning patient without learning the key that patient uses with a tax agency.

[NIST’s digital identity guidance](https://pages.nist.gov/800-63-4/sp800-63/dirm/) separates proofing, authentication and federation decisions. Its guidance on [pairwise identifiers](https://pages.nist.gov/800-63-4/sp800-63c/Federation/) explains why different identifiers help. It also explains why shared names, addresses or other data can still link people across services. Germany’s [electronic ID](https://www.ausweisapp.bund.de/fuer-diensteanbieter/leitfaden/technische-hinweise) provides a working example of card-specific and service-specific pseudonyms. Germany’s [federal security office contrasts that scheme with signature-based ones](https://www.bsi.bund.de/EN/Themen/Oeffentliche-Verwaltung/Elektronische-Identitaeten/Online-Ausweisfunktion/online-ausweisfunktion.html). The chip needs both kinds of key, as [the next section but one](#what-the-chip-holds) explains.

### Where the person sees what they sign

The card has no screen. Whatever shows the recipient and terms is part of the security boundary. Software on a phone can show one payee and submit another. The standard therefore sets two levels.

| Level | Actions | What shows the terms |
| --- | --- | --- |
| **Everyday** | Sign-in. A grant within a cap. A payment below a set amount. | The person’s own phone or laptop. Caps bound what a false display can cost. |
| **High-value** | A change to where money goes. Any action above the set amount. | A certified reader with its own display and PIN pad. The person owns one or uses one at a staffed desk. |

The high-value rule is provisional. A pilot will show how many people can reach a reader.

A person enters the PIN on their own device or on a certified reader. A kiosk or a merchant terminal must never ask for it.

Libraries, post offices, bank branches and benefit offices need certified readers before the first cards go out. The pilot must report how many participants had one within reach.

### What the chip holds

The chip holds three things with different privacy properties. The standard keeps them apart.

**Sign-in keys.** The chip proves to one service that the same genuine card has returned. It uses a key specific to that service. The proof convinces that service and nobody else.

**One certified signing key.** The state certifies this key, so any receiver can check a signature made with it. The person uses it only for actions between parties that already know who they are. A transfer between banks, a number moved between carriers and a signed grant are examples. A signature is linkable evidence by design. This key never has a copy, because a copy could sign as the person.

**Signed claims.** The chip carries a statement that the state signed about who the holder is. A service that may ask for it can check it without calling the state.

Two claims follow.

- **Breach resistance** covers every use. A tax agency, bank, clinic or benefit program learns a legal name and date of birth. Separate keys cannot hide that. They ensure that a key exposed at one service is useless at another. They also ensure that leaked personal data gives a verifier nothing to accept.
- **Unlinkability** covers sign-in, where the service learns no identifying attribute. An age check that links nothing is still research.

A key that opens stored records is a fourth kind, and it belongs to the research track. It needs a recovery path, because losing it loses the records. The [healthcare case study](healthcare.md#signing-delivery-and-recovery) works through that difference.

### Cards must outlive their algorithms

A state ID stays in service for years. NIST's [transition plan](https://csrc.nist.gov/pubs/ir/8547/final) deprecates current elliptic-curve and RSA signatures after 2030 and disallows them after 2035. A card issued late this decade crosses both dates.

- Every credential, request and directory entry names its algorithm. No format assumes one.
- Post-quantum keys on a chip are still research. Until they arrive, each card relies on algorithms with a known end date. A card must expire, or be replaced free of charge, before that date.
- Encrypted records face an earlier deadline. An attacker can copy ciphertext today and decrypt it when the algorithm fails. Report delivery and record storage use hybrid encryption from the first day. A hybrid pairs a post-quantum algorithm with a current one.
- No standardized post-quantum scheme yet provides the unlinkable proof that authentication needs. The pilot must name the scheme it uses, the date that scheme stops being acceptable and the migration path.

One supplier's flaw can affect a whole fleet. In 2017 a defect in a chip maker's key generation library [affected about 800,000 Estonian ID cards](https://ria.ee/en/news/estonia-offers-recommendations-light-eid-vulnerability). Each issuer needs at least two independent chip suppliers. It needs a way to suspend an affected batch through the directory. It also needs a rehearsed procedure to rekey or replace cards without locking holders out.

### Cards and phones

Airport security checkpoints [already accept mobile driver's licenses](https://www.tsa.gov/travel/frequently-asked-questions/when-will-phased-digital-id-rollout-start-which-airportsstates) from participating states. Those licenses follow the ISO/IEC 18013-5 standard. The card complements them. An issuer should create both from one proofing event. Services should accept both under the same request rules. The card must never become the lesser credential.

### Who can look up a public key?

A radiology practice needs a public key to send you a report while your card is in your wallet. A bank needs a public key to verify a payment you approved. Neither needs a way to discover your relationship with the other.

**Publish issuer keys.** Anyone can check which institutions may certify which facts and whether their keys are current. Keep residents, their service relationships and their activity out of that directory.

**Exchange personal keys directly.** When you enroll, each service verifies and stores the public keys you give it for specific purposes. A key for receiving reports cannot approve a payment. To replace a key, you must sign the change with an authorized key or complete that service’s recovery process. A directory update alone must never redirect a report or transfer control of an account.

**Treat a key change as high-risk.** A thief may hold a card and its PIN. A change that one card signs therefore waits. The service notifies your contacts and delays the change. If you report the signing card lost during the delay, the service cancels the change.

### Who may write what

Each relationship has two signed records. The institution keeps one and the person keeps the other.

- **Each entry is signed by its author.** Nobody writes as someone else.
- **The institution’s record is its own.** A hospital’s notes and a bank’s postings live there. The person cannot block or erase them.
- **The person’s record is the person’s.** An entry from the institution enters it only when it resolves. It resolves when it matches a session the person opened or a grant the person signed, when the person accepts it, or when it falls in a named exception such as a court order.
- **Spending the person’s authority needs the person’s key.** Moving money out, disclosing a record, changing a destination and adding a delegate all qualify.
- **Both ends check.** An action that crosses from one institution to another carries the person’s signature. The sender refuses to send without it, and the receiver refuses to accept without it.

An unresolved entry stays visible as pending. A charge with no matching grant does not post. The [current model](model.md) sets out resolution, grants and lanes in full, and the [threat model](threat-model.md) says what remains when a check fails.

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

The service authenticates itself first. Its request names:

- the purpose
- the minimum fields
- the intended recipient
- the expiration
- a fresh challenge

The presentation binds the chosen claims to that recipient and challenge. A captured response must fail at a second service and on replay at the first one.

The service verifies the issuer’s signature and the holder’s proof separately. It must also check that the issuer had authority to make that particular claim. A university can certify a degree. Its valid signature carries no authority to certify a change of legal name.

### Services that ask for a legal identity

Sign-in needs no approval. Neither does a yes-or-no answer. A rule that made every service apply before it could accept the card would keep small services out.

A service needs approval only before it may ask for a full legal identity. That means any claim that identifies the person, such as a legal name, a birth date or an address. A service cannot avoid the rule by asking for those one at a time. An accredited registrar checks that the stated purpose needs it and issues a request certificate. The certificate names the organization and the purpose. The trust directory publishes registrars and revoked certificates alongside issuers. Approval must be free and fast for small organizations.

The chip has no clock. It cannot tell that a request certificate expired last month. The phone or reader supplies a signed date from the directory. The chip remembers the latest date it has seen. Request certificates stay short-lived so that a stale date exposes little.

**Privacy is a protocol requirement.** A stable certificate serial, shared holder key or person-specific status URL can undo the protection of separate service keys. The pilot must test the entire presentation for correlation, including metadata. It must demonstrate how an issuer-signed claim binds to the holder without exposing the same identifying proof everywhere. Key separation alone does not establish that property.

[NIST’s subscriber-controlled wallet model](https://pages.nist.gov/800-63-4/sp800-63c/Wallets/) and the [W3C status list standard](https://www.w3.org/TR/vc-bitstring-status-list/) offer building blocks. The pilot must still select and test an interoperable credential format, card protocol and approach to selective disclosure.

## Everyday uses

### Filing a tax return

A tax preparer has enough information to complete a return. That access should never become a standing right to submit future returns or change where a refund goes.

The [IRS Identity Protection PIN](https://www.irs.gov/identity-theft-fraud-scams/get-an-identity-protection-pin) is an existing safeguard. In the proposed model, the taxpayer grants the preparer access to draft one return. Before filing, the taxpayer reviews:

- the tax year
- the filing status
- the amount owed or expected refund
- the destination

The card signs the complete return’s digital fingerprint and those terms. The preparer submits it under their own credential.

Changing one digit in the refund destination invalidates the approval. An amendment needs a new authorization. A refund sent to a destination the agency has not used before is a high-value action, so it needs a certified reader or a staffed desk. The taxpayer receives a receipt identifying the exact version accepted. Joint filings and legally authorized representatives follow their own approval rules.

### Redirecting public benefits

The [Social Security Administration](https://www.ssa.gov/manage-benefits/update-direct-deposit) describes several ways to update direct deposit, including through a bank. In a pilot, any participating channel could prepare the change. The beneficiary or recognized representative approves the exact new destination under the program’s rules. A change of destination is a high-value action, so the approval happens on a certified reader or at a staffed desk. A person can also lock the record, and the payer then refuses any change that arrives without the card.

If the request fails, preserve the existing destination unless separate fraud procedures require a hold. Give the person a case number and a way to contest the decision. A disputed change of address should never silently terminate eligibility.

### Getting medical care and acting for someone else

An insurer processing an MRI claim receives the required claim fields and supporting evidence. The patient or authorized provider prepares that disclosure before sending it. If the insurer receives an entire chart and hides most of it on screen, a breach can still expose the chart. The [healthcare case study](healthcare.md) follows a patient who loses their card between the scan and the report.

Consider an adult who asks a sibling to help schedule appointments. The sibling signs in with their own credential. The grant permits scheduling at one clinic for 60 days. It excludes clinical notes, treatment decisions and further delegation. The clinic records who acted and for whom.

If the patient later loses capacity, a different rule may apply. [HHS guidance on personal representatives](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/personal-representatives/index.html) ties the scope of representation to authority under applicable law. The provider must verify that authority and its limits independently. It must also support applicable emergency procedures when a patient cannot present a card.

The same distinction matters for clinicians. A physician can retain an active state license after leaving a hospital. The hospital must revoke local access when employment or privileges end. Presenting a valid license again cannot restore access to charts.

### Changing a phone, starting a job and enrolling a child

| Situation | Minimum evidence or approval | What stays separate |
| --- | --- | --- |
| A carrier receives a SIM replacement or number transfer request | Proof from a previously enrolled key bound to the line and requested change, or independent recovery. | The newly activated number cannot vouch for the recovery that activated it. See the [telecom case study](telecom.md). |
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
on_grantor_card_loss: suspend
on_delegate_card_loss: suspend
```

The clinic denies unlisted operations. The clinic verifies:

- the grantor’s authority
- the delegate’s key
- the intended service
- the requested action
- the current grant status

Revocation blocks future use. It cannot erase information already disclosed.

Separate keys create an addressing problem. The patient cannot know which key the caregiver will use at the clinic before the caregiver has one. A grant therefore starts with an introduction.

1. The caregiver enrolls with the clinic or presents an invitation code from the patient.
2. The clinic shows the patient the caregiver's verified name.
3. The patient signs the grant to the caregiver's key at that clinic.

The grant states what happens when either person loses a card. In this example both events suspend it until the affected person recovers.

The person should be able to see **who can do what, when they last did it and how to stop it**. A personal dashboard can assemble receipts directly from services. Its operator should have no power to grant permissions or recover accounts. Synchronizing that history must be optional because a single list of a person’s relationships is itself sensitive.

## Recovery

### First enrollment is the highest-risk binding

A hardware card can faithfully authenticate an impostor if the first credential went to the wrong person. An issuer must validate evidence with authoritative sources and establish that the applicant is the subject of those records. The issuer must also check for conflicts and bind the new public keys in the applicant’s presence. Send an enrollment notice through a previously established channel when available.

The issuer keeps an enrollment record. It holds the evidence the issuer checked, a photograph taken at the desk and the name of the staff member who approved. The issuer keeps it for a published period. It discloses the record only to the applicant, to the [body that answers for a wrongful issuance](#who-answers-for-a-wrongful-issuance) and to a court.

People with changed names, inconsistent records, no stable address or few standard documents need a staffed exception process. [NIST’s identity proofing guidance](https://pages.nist.gov/800-63-4/sp800-63a.html) describes trained trusted referees. [Login.gov’s in-person option](https://www.login.gov/help/verify-your-identity/verify-your-identity-in-person/) is a precedent for using a physical service network. A broader program would also need:

- accessible readers
- interpreters
- free enrollment and replacement options
- a route that works without email or a personal phone

An apparent duplicate is a reason to investigate. It must never automatically merge two people’s records or lock both people out. The reviewer should record the evidence. The reviewer should give the affected person a safe way to challenge the match. The reviewer should correct downstream records when a decision changes.

### How authority changes over a lifetime

A child receives a provisional identity and no card. No account or claim opens in a child’s name on its own. A guardian acts under their own key, with a link to the child that the state signs and the scope the service recognizes. When guardianship changes, the service reviews that authority. When the young person receives a card, the lock lifts. The service gives them control of the existing record and retires permissions that no longer apply.

Having no card protects a child only where institutions require one. Until then the lock is the protection.

On incapacity or death, a recognized representative acts as themselves. The service checks the evidence, permitted actions and effective dates. Nobody inherits the individual’s private key. A report of death that conflicts with other evidence triggers review and a correction route before irreversible action.

These distinctions apply to immigration and residency as well. Proof of identity alone answers neither a citizenship question nor a program eligibility question. A service must justify asking for either.

### Losing a wallet and phone together

1. **Contain the loss.** The recovery card, a previously enrolled backup or a staffed desk can suspend the lost card. A reporting channel cannot set a new PIN, install a key or change the notification address. Give the person a receipt and a safe route to contest a malicious freeze.
2. **Replace the credential.** Use the recovery card or repeat proofing under the issuer’s published recovery rules. A fresh card generates fresh keys. Notify established contacts, with safe alternatives for people facing abuse.
3. **Recover each relationship.** A service verifies its own prior binding and recovery policy. A replacement civil ID provides evidence. It cannot silently inherit a patient portal, a benefit claim, an employment role or a spending key. The [recovery floor](#a-recovery-floor-every-service-must-meet) states what else the service needs.
4. **Reapprove sensitive grants.** Show what survived, what was suspended and what expired. A person with no remaining keys needs independent review, a decision deadline and an appeal. Essential services need a documented way to continue while a dispute is open.

A hold is weaker than a suspension. A caller who knows only personal details can place a hold on new high-risk changes. That hold cannot disable the card's existing uses. It lapses after a short published period unless the person confirms it with a card or at a staffed desk. A service may refuse repeated unconfirmed holds on one record. Otherwise a leaked database would let a stranger freeze millions of people.

A real tradeoff exists. Without a national registry of accounts, the issuer cannot instantly terminate every independent session. Use signed batch updates for credential status and direct revocation for local grants. Let users keep a private recovery list. Publish the worst-case delay for each operation. When status is too old, defer a high-risk change and offer assisted review. Never display “all accounts secured” without acknowledgments from the services concerned.

[NIST’s authenticator lifecycle guidance](https://pages.nist.gov/800-63-4/sp800-63b/events/) informs enrollment of backup authenticators, loss reporting and recovery. The policy for relinking a service remains a separate decision.

### A recovery floor every service must meet

The two opening tests pull against each other here. A fire victim holds a genuine replacement ID. So does a fraudster who deceived or bribed a clerk. A service cannot tell them apart from the ID alone. If each service invents its own answer, every program inherits the weakest one.

The standard sets a floor.

1. **Issue two cards at enrollment.** The second is a recovery card that the person stores apart from the first. It can suspend the lost card and enroll a replacement. It cannot approve everyday actions. The rules for that card follow this list.
2. **Without either card, require time and notice.** A service binds a new high-risk key only after three things. The issuer supplies a replacement credential. The service confirms its own evidence from the earlier relationship. A published waiting period passes. During the wait the service notifies every contact on record. It uses at least two kinds of channel, and one of them is not a phone number. A [hijacked number](telecom.md#notices-that-a-hijacked-number-cannot-swallow) would otherwise swallow the notice. Any enrolled key can object unless the service has suspended it. So can a joint owner. An objection sends the request to staffed review. It cannot end the request, or an abusive joint owner could block recovery forever.
3. **Require two institutions.** The issuer and the service each approve. Neither can rebind a person alone, so one corrupt clerk is insufficient.
4. **Keep essential access during the wait.** The replacement credential is enough to collect a prescription, receive a benefit at the existing destination and read records. Changing a destination, adding a delegate and moving money wait.

The recovery card follows five rules.

- **Its own PIN.** A burglar or a household member who takes the card cannot use it unaided.
- **Immediate suspension.** Suspending the daily card takes effect at once.
- **Delayed replacement.** Enrolling a replacement notifies the person’s contacts and waits for a published delay. The daily card can object during that delay.
- **No automatic winner.** A thief may hold either card. When the cards conflict, high-risk actions pause on both until a staffed desk verifies the person.
- **No travel.** The recovery card stays in storage. At each enrollment the daily card registers a recovery key for that service on its behalf. The pilot must show how the daily card derives that public key without holding the recovery card’s private key. Two services must not receive values they can match.

Recovery is always a power that institutions hold. The design ensures that no single institution holds it. The pilot must measure both opening tests against the same policy. It reports how often an impostor succeeds and how long a real victim waits.

### Recovering encrypted records

This section belongs to the research track. You can regain access to a patient portal and still be unable to read ten years of encrypted records. The keys needed to open those records must have a recovery path before the loss. Restoring them must never reactivate an old signing key, change where a clinic sends new reports or reinstate a revoked grant. The [recovery floor](#a-recovery-floor-every-service-must-meet) governs new keys. It restores no old ones.

One option is a [physical token held by the state](healthcare.md#a-physical-state-held-token). It stays available for recovery, with no power to open the archive on its own. If the state and a trustee can recover the archive together, they could also collude. Requiring a patient-held secret prevents those two parties from acting alone, but losing the last copy of that secret could make the archive unreadable forever.

### Renewing a card or moving to another state

Signing and authentication keys never leave the card. Every renewal and every move to a new issuer therefore ends one set of keys and starts another. That happens to every cardholder every few years, far more often than a loss.

- **Keep the old card as a bridge.** After replacement, the old card remains valid for one purpose during a fixed grace period. It can introduce its successor to each service. It cannot approve new high-risk actions.
- **Return the old card to the holder.** Many states collect the old license when they issue a new one. The issuer should void it visibly for driving and hand it back.
- **Publish the right status.** The directory marks the old card as superseded. A revoked card signals loss or fraud. Services treat it differently.
- **Fall back to the floor.** A service that the holder does not visit during the grace period uses the recovery floor.
- **Carry the archive forward.** A new card gets new receiving keys. The old card rewraps the archive’s root key for the new card. It does so before the grace period ends.
- **Stagger the recovery card.** It renews on its own schedule so that both cards never expire together.

### Correcting a record without losing a life history

A resident moves from Maryland to another state and changes their last name. A new address or credential must not create a second benefits history, another medical chart or a new credit identity. The resident links the old and new relationship keys during the [grace period](#renewing-a-card-or-moving-to-another-state). After a loss, the service uses the recovery floor instead.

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
| Approve requests for a full legal identity | Accredited registrars under the oversight body | Issue short-lived request certificates for a stated purpose. Publish refusals in aggregate and offer an appeal. |
| Supply cards, chips and certified readers | At least two independent suppliers for each issuer | Pass public conformance tests. Report defects to the oversight body. Support suspension and rekeying of an affected batch. |
| Decide a request | The service responsible for the resource | Verify all required evidence, retain a minimal receipt and identify the decision maker. |
| Review abuse and denials | Independent reviewers with powers defined by the program | Investigate wrongful issuance, exclusion and misuse. Publish aggregate outcomes. |
| Answer for a wrongful issuance | One federal body, with the Social Security Administration and the Federal Trade Commission as candidates | Repair the victim first, then recover from the issuer at fault. Keep claim files only. |

[AAMVA’s Digital Trust Service](https://www.aamva.org/identity/mobile-driver-license-digital-trust-service) illustrates how verifiers can obtain public keys for recognized mobile license issuers. Its [State-to-State Verification Service](https://www.aamva.org/technology/systems/driver-licensing-systems/state-to-state-verification-service-%28s2s%29) illustrates a different job, checking for an existing credential. Keep enrollment checks separate from day-to-day use. A program that must prevent duplicate benefits needs its own lawful matching process and error review.

A compromised issuer could produce convincing false evidence. Publish signed suspension notices, restrict the affected issuer and credential types, and investigate the affected issuance period. Preserve independent relationships during the review. An issuer outage or dispute must never function as a nationwide switch that disables a person’s life.

### Who answers for a wrongful issuance

An issuer will sometimes give a card to the wrong person. The victim then faces an impostor who holds a genuine credential. Today that victim would argue with one state agency and with every service the impostor reached.

The proposal gives that duty to one federal body. A victim in any state files once.

1. **Hear the claim.** The body accepts it in an office, by mail or online. It examines the issuer’s enrollment record and decides within a published time. A false claim is fraud against the body.
2. **Repair first.** The body issues a signed finding of wrongful issuance. The person presents it to each affected service. The service reviews what the impostor did under that credential and reverses it. The body pays documented losses up to a published limit.
3. **Recover the cost.** The issuer at fault repays the body. Issuers accept that duty as a condition of accreditation. A service that skipped the recovery floor repays its share. A service that followed the floor can claim its own loss through the same body.
4. **Report.** The body publishes counts by issuer. The oversight body uses them when it renews an accreditation.

The scope is narrow. It covers a card that an issuer gave to the wrong person. A validly issued card that someone stole is a dispute under [A signature is evidence](#a-signature-is-evidence).

Two agencies are candidates.

| Candidate | For | Against |
| --- | --- | --- |
| **Social Security Administration** | It issues the number this proposal retires as proof of identity. It already [verifies records for lenders](https://www.ssa.gov/dataexchange/eCBSV/) with the holder’s consent. It runs [about 1,200 field offices](https://www.ssa.gov/policy/docs/statcomps/supplement/2024/2f1-2f3.html). | Its field offices have lost staff, and it [plans far fewer visits](https://www.nextgov.com/digital-government/2025/12/social-security-wants-about-15-million-fewer-visits-its-field-offices/409850). It has no authority over state issuers. Placing it at the center could look like a national ID run by one agency. |
| **Federal Trade Commission** | Its [IdentityTheft.gov](https://www.consumer.ftc.gov/consumer-alerts/2022/02/stolen-identity-get-help-identitytheftgov) already gives victims of identity theft one place to report and a recovery plan. | It has no local offices and no fund to pay claims. |

Four conditions apply to either choice.

- **A statute.** Congress must fund the office, permit these claims and authorize recovery from issuers.
- **Its own staff.** The office needs funded staff of its own. If the chosen agency cannot provide them, the duty moves to another federal body. It never falls back on the victim.
- **Independence.** The body that pays claims must not judge its own work. If it also runs the federal enrollment option, a separate board decides claims against that option.
- **No registry.** The body keeps claim files. It holds no list of cardholders and no record of where anyone uses a card.

### Close the side doors

A card protects only the channels that require it. Suppose a tax agency still accepts a return that quotes last year's income. An impostor will file that way.

Existing channels stay open during the trial. Each participating service must also offer a lock. Once a person turns it on, the service refuses high-risk actions on that record through any channel that skips the card. The IRS Identity Protection PIN is a precedent. Phone support and in-person desks honor the same lock. A locked record depends on recovery, so the recovery floor applies.

### When the real cardholder is deceived

Stronger authentication moves fraud toward the real person. A caller poses as a bank's fraud team and coaches the victim to approve a transfer. The card signs faithfully.

- The display shows a verified name for the recipient. For an organization, the name comes from its request certificate. For a person, the receiving bank supplies the name it verified. A label that the sender chose is insufficient.
- The display says when a payment is the first to that recipient.
- A service may delay the first use of a new payment destination or delegate. It must tell the person about the delay in advance.
- Services keep their own fraud monitoring. A valid signature is no reason to switch it off.
- The acceptance tests include a coached victim.

### A signature is evidence

A valid signature shows that someone used the card and PIN. It cannot show that the person understood the terms, acted freely or saw an honest display.

In a dispute, the institution bears the burden of showing that the person authorized the action. The signature is one piece of that evidence. Existing consumer protections for unauthorized transfers continue to apply. Without this rule, the program would move fraud losses onto the people least able to prove what they did not do.

### First uses

Three uses launch together.

1. **Sign-in to federal accounts.** One integration reaches many agencies, and people use it several times a year.
2. **A lock on changing where federal payments go.** A person turns it on. The payer then refuses a change that arrives without the card.
3. **Opening a bank account.** No account opens unless the card is present. The person taps the card in a branch or on their own phone. The rule takes effect once free cards have reached nearly every adult.

A later stage adds benefit claims that states run, proof of a visit for Medicare and Medicaid, and age checks. Age checks also wait on research.

A card that nobody has a reason to use stays in the wallet. Germany issues cards with an online function to nearly everyone, and a 2024 survey found that [35% of adults had activated it](https://www.ip.mpg.de/en/research/research-news/digital-identity-in-practice.html). The chip is therefore on by default, sign-in needs no reader, and a real use exists on the day the first cards go out.

### What to build first

Begin with a trial using synthetic records, two independent issuing jurisdictions and services operated by different organizations. Demonstrate sign-in, a change to a benefit destination on a certified reader, opening a bank account, a caregiver grant and recovery after a move. Then test a medical claim and a bank transfer with the same lost-card scenario. Keep existing service channels available during evaluation.

Synthetic records test the protocol. They cannot test proofing, exceptions or recovery, where people decide. A second phase must use trained staff at real desks. Independent testers pose as applicants with forged, inconsistent and missing documents.

| Test | Required result |
| --- | --- |
| One service replays a presentation at another. | The recipient and challenge checks fail. |
| Two services compare sign-in records. | No matching card serial, public key, status handle or presentation ID links the visits. |
| The issuer goes offline. | Routine verification works within the approved freshness window. Network logs show no per-person callback. Stale evidence cannot authorize a high-risk change. |
| A fraudster has a full identity dossier and a genuine replacement ID. | No existing service binds a new high-risk key on that evidence alone. |
| A preparer edits the refund destination after approval. | The altered return fails verification. The original approval cannot be reused. |
| A caregiver’s grant expires during an open session. | The clinic checks again before the next protected action and refuses it. |
| Two residents are matched incorrectly. | Neither history merges automatically. Both residents can seek review and correction. |
| A resident lacks a phone, fixed address or standard evidence. | A staffed path can reach a decision, explain a denial and accept an appeal without requiring a new online account. |
| A compromised phone shows one payee and submits another. | The certified reader shows the submitted terms. The phone path stays within its lower limits. |
| A service requests a legal name with no request certificate. | The chip refuses the request. |
| A caller with a leaked dossier asks to suspend 10,000 cards. | No card stops working. Each record gets a hold on new high-risk changes, and each holder receives notice. |
| A person with no card and a genuine replacement ID asks a service to bind a new high-risk key. | The service applies the waiting period and notices. An enrolled key can object, which sends the request to staffed review. |
| A superseded card introduces its successor, then tries to change a benefit destination. | The introduction succeeds after the published delay. The change fails. |
| A thief with a stolen card and its PIN signs a key change. The owner reports the loss the next day. | The service cancels the change. The thief’s key never becomes active. |
| A household member uses the recovery card while the owner still holds the daily card. | The owner receives notice and objects with the daily card. High-risk actions pause until a staffed desk verifies the owner. |
| A thief with the daily card and its PIN objects when the owner uses the recovery card. | The same pause applies. The staffed desk verifies the owner, and the thief’s card stays suspended. |
| A caller coaches a real cardholder to approve a transfer to a new recipient. | The display shows the recipient's verified name. The service applies its published delay. |
| A chip supplier discloses a key generation flaw. | The issuer suspends the affected batch through the directory. Holders rekey or replace cards without losing any service relationship. |
| A directory supplies a different key for a pending report. | The practice holds delivery until it verifies the recipient key through its existing relationship or recovery process. |
| An insurer exposes its entire claim system. | For the test patient, the breach reveals only the authorized claim material. That material still names the diagnosis and procedure on each claim. The insurer’s keys cannot open the patient’s archive. |
| A bank sends a transfer that carries no owner signature. | The receiving bank refuses it. |
| A person presents a full identity dossier and no card to open a bank account. | The bank refuses. |
| A merchant charges above the cap in its grant. | The bank refuses the charge. |
| A hospital adds an entry with no visit behind it. | The entry is marked as written outside a visit. The patient receives notice. |
| An insurer receives a claim with no proof of a visit. | The insurer refuses the claim. |
| An issuer gives a card to an impostor. The victim files one claim. | The federal body issues a signed finding. Each affected service reverses the impostor’s actions. The issuer repays the body. |
| A wrongly moved phone number receives a recovery notice. | The owner still receives the notice through a second channel. The waiting period does not start on a phone notice alone. |

Measure false acceptance and wrongful rejection separately. Report:

- recovery time
- failed applications
- appeal outcomes
- revocation delay
- the number of personal fields shared per operation

Compare assisted and digital channels. Set thresholds before expanding the trial and publish the results without individual activity records.

### Numbers the pilot must publish

A requirement without a number cannot fail. The trial publishes each value below before enrollment starts. The starting values are proposals for reviewers to challenge.

| Quantity | Starting proposal |
| --- | --- |
| Oldest credential status that a service may accept for a high-risk change | 24 hours |
| Oldest credential status that a service may accept for a routine check | 7 days |
| Waiting period before a high-risk rebind without any card | 7 days |
| Delay before a key change signed by one card takes effect | 72 hours |
| Delay before a recovery card can enroll a replacement | 72 hours |
| Life of an unconfirmed hold | 72 hours |
| Grace period for a superseded card | 12 months |
| Time for a carrier to reverse a line move that has no signed proof | 24 hours |
| Period a carrier marks a line as recently changed | 30 days |
| Ceilings for false acceptance and wrongful rejection at enrollment and at recovery | Set by the oversight body before the trial |
| Amount above which a certified reader is required | Set in the trial |
| Cost per card, recovery card and certified reader | Measured in the trial |
| Share of participants with a certified reader within reach | Measured in the trial |

National adoption depends on decisions about:

- funding
- the statute and funding for the [remedy office](#who-answers-for-a-wrongful-issuance)
- retention limits
- lawful exceptions
- access for minors and estates
- independent review

A standard cannot settle those questions on its own. Participation should never become a requirement for anonymous or low-risk activities that have no legitimate identity requirement.

Voting is out of scope. Ballot secrecy and voter eligibility raise different problems. This proposal offers no answer to them.

Age checks carry a specific risk. Laws that require age verification for websites could turn the card into a condition of reading the internet. The standard permits an age proof only as an unlinkable answer that creates no account. A service may not retain it. No rule in the standard may make the card the only acceptable proof of age.

## Healthcare case study

An MRI on Monday, a lost wallet on Tuesday and a report on Wednesday. The patient needs the report and years of prior records. The insurer needs evidence for one claim. A state office can replace the card. Which keys should each of them hold?

[Who can unlock a lifetime of health records?](healthcare.md)

## Banking case study

A wallet disappears while a budgeting app is connected, a joint owner is buying groceries and payroll is due. The owner needs to lock one card and replace one view while the account keeps working. **Custody alone conveys no spending authority.** No account opens unless the card is present. A bank at either end of a transfer refuses it unless it carries the owner’s signature or a grant that covers it.

[Who can authorize a payment?](banking.md)

## Telecom case study

A phone number receives the notices that protect every other recovery. A store employee or a transfer request can move it. The carrier needs to protect the line, and every other service needs to stop treating a number as proof.

[Who controls your phone number?](telecom.md)

## Questions for public review

- A resident has lost every device and document, and the issuing agency is also the subject of a dispute. How should that resident recover access?
- Who approves a service that asks for a full legal identity? How does a refused service appeal?
- How long should a person with no card wait before a high-risk rebind, and who may shorten that wait?
- What amount should trigger the certified reader? Who pays for readers at desks?
- What does a person present who has no state card, such as a recent arrival or a visitor?
- Should a state office and an independent trustee be able to restore encrypted records together if the owner has lost every recovery secret?
- Which federal body should answer for a wrongful issuance, and can it staff that duty?
- What evidence would convince an independent reviewer that routine use cannot be tracked across services?

The strongest test of a national identity system is what happens after a breach. Can a person keep using essential services, correct a mistake and regain control? Can they do it without giving any one institution the power to impersonate them?
