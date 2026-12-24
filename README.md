# Securing identity in the United States

*An independent proposal for a national digital identity standard. Draft for public review, December 2026.*

Suppose someone publishes your Social Security number, date of birth, address and a scan of your driver’s license tomorrow. Could a stranger file your tax return, redirect your benefits, recover your health portal account or move your phone number to another device?

**Knowing your personal history should never be enough to act as you.**

Now reverse the problem. You lose your wallet and phone in a fire. You still need to pick up a prescription and apply for assistance. You also need to prove that the accounts you had yesterday belong to you today. Any national design has to pass both tests.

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

A state could issue a chip card in the form of a driver’s license or nondriver ID. Some people cannot drive, lose driving privileges or lack a smartphone. They must have an independent way to establish identity. The proposal adds digital capabilities beyond what it assumes of any current REAL ID.

The card generates asymmetric key pairs and retains the private keys in its secure element. A PIN unlocks the card locally, with limits on failed attempts. A compatible reader or phone carries the exchange. The card has no screen, so [another device must show what it signs](#where-the-person-sees-what-they-sign).

Each service gets a different public key. A service that needs continuity also gets a different opaque identifier. An age check can return a one-time answer without creating an account. A hospital can recognize a returning patient without learning the key that patient uses with a tax agency.

[NIST’s digital identity guidance](https://pages.nist.gov/800-63-4/sp800-63/dirm/) separates proofing, authentication and federation decisions. Its guidance on [pairwise identifiers](https://pages.nist.gov/800-63-4/sp800-63c/Federation/) explains why different identifiers help. It also explains why shared names, addresses or other data can still link people across services. Germany’s [electronic ID](https://www.ausweisapp.bund.de/fuer-diensteanbieter/leitfaden/technische-hinweise) provides a working example of card-specific and service-specific pseudonyms. That scheme authenticates a card without producing a signature that a third party can check. This matters for [the two card functions](#two-card-functions) below.

### Where the person sees what they sign

The card has no screen. Whatever shows the recipient and terms is part of the security boundary. A phone or kiosk that carries the exchange can show one payee and send the card another. A kiosk keypad also sees the PIN.

The standard defines three ways to approve a consequential action.

| Path | What shows the terms | Who it serves |
| --- | --- | --- |
| **Certified reader** | A reader with its own display and PIN pad, tested against the standard. It shows the exact terms it submits to the card. | People at home, in a library, clinic or agency office without a smartphone. |
| **Personal phone** | The holder's own phone running an accredited wallet app. | People who choose it. A phone runs other software, so the standard sets lower limits for this path. |
| **Staffed desk** | A trained employee using a certified reader that the person can see. | Anyone, including people who cannot use the other two paths. |

A plain tap on a kiosk or merchant terminal can prove presence or age. It cannot approve a new payment destination, a tax filing, a mandate or a delegation.

Libraries, post offices and benefit offices need certified readers before the program can claim to work without a smartphone. The pilot must report how many participants had a certified reader within reach.

### Two card functions

The card does two jobs with different privacy properties. The standard keeps them apart.

**Authentication.** The card proves to one service that the same genuine card has returned. It uses a pseudonym specific to that service. The proof convinces that service and nobody else. Germany's eID works this way. Germany's [federal security office contrasts it with signature-based schemes](https://www.bsi.bund.de/EN/Themen/Oeffentliche-Verwaltung/Elektronische-Identitaeten/Online-Ausweisfunktion/online-ausweisfunktion.html).

**Signing.** The card signs a tax return, a payment mandate or a grant. An independent reviewer must be able to verify that signature years later. A signature is linkable evidence by design. The card holds a separate signing key for each service and registers it when the person enrolls there. The signature identifies the person only to the parties that hold the record.

The two functions support different claims.

- **Unlinkability** covers exchanges in which the service learns no identifying attribute, such as an age check.
- **Breach resistance** covers every use. A tax agency, bank, clinic or benefit program learns a legal name and date of birth. Separate keys cannot hide that. They ensure that a key exposed at one service is useless at another. They also ensure that leaked personal data gives a verifier nothing to accept.

### Cards must outlive their algorithms

A state ID stays in service for years. NIST's [transition plan](https://csrc.nist.gov/pubs/ir/8547/final) deprecates current elliptic-curve and RSA signatures after 2030 and disallows them after 2035. A card issued late this decade crosses both dates.

- Every credential, request and directory entry names its algorithm. No format assumes one.
- A card whose validity extends past 2030 carries a post-quantum signature key from the day of issue.
- No standardized post-quantum scheme yet provides the unlinkable proof that authentication needs. The pilot must name the scheme it uses, the date that scheme stops being acceptable and the migration path.

One supplier's flaw can affect a whole fleet. In 2017 a defect in a chip maker's key generation library [affected about 800,000 Estonian ID cards](https://ria.ee/en/news/estonia-offers-recommendations-light-eid-vulnerability). Each issuer needs at least two independent chip suppliers. It needs a way to suspend an affected batch through the directory. It also needs a rehearsed procedure to rekey or replace cards without locking holders out.

### Cards and phones

Airport security checkpoints [already accept mobile driver's licenses](https://www.tsa.gov/travel/frequently-asked-questions/when-will-phased-digital-id-rollout-start-which-airportsstates) from participating states. Those licenses follow the ISO/IEC 18013-5 standard. The card complements them. An issuer should create both from one proofing event. Services should accept both under the same request rules. The card must never become the lesser credential.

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

### Registering the services that ask

A card answers only a service that holds a request certificate. The certificate names the organization, the claims it may request and the purpose. An accredited registrar issues it after checking that the purpose needs those claims. A shop that sells age-restricted goods can obtain a certificate for an age threshold. It cannot obtain one for a legal name and address.

The trust directory publishes registrars and revoked request certificates alongside issuers. Registration must be free and fast for small organizations. Otherwise only large institutions can pass the registrar.

The card has no clock. It cannot tell that a request certificate expired last month. The certified reader or wallet app supplies a signed date from the directory. The card remembers the latest date it has seen. Request certificates stay short-lived so that a stale date exposes little.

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

People with changed names, inconsistent records, no stable address or few standard documents need a staffed exception process. [NIST’s identity proofing guidance](https://pages.nist.gov/800-63-4/sp800-63a.html) describes trained trusted referees. [Login.gov’s in-person option](https://www.login.gov/help/verify-your-identity/verify-your-identity-in-person/) is a precedent for using a physical service network. A broader program would also need:

- accessible readers
- interpreters
- free enrollment and replacement options
- a route that works without email or a personal phone

An apparent duplicate is a reason to investigate. It must never automatically merge two people’s records or lock both people out. The reviewer should record the evidence. The reviewer should give the affected person a safe way to challenge the match. The reviewer should correct downstream records when a decision changes.

### How authority changes over a lifetime

A child should never have to share a parent’s credential. A guardian acts under their own key, with evidence of the relationship and the scope the service recognizes. When guardianship changes, the service reviews that authority. As the young person gains independent rights, the service gives them control of the existing record. The service also retires permissions that no longer apply.

On incapacity or death, a recognized representative acts as themselves. The service checks the evidence, permitted actions and effective dates. Nobody inherits the individual’s private key. A report of death that conflicts with other evidence triggers review and a correction route before irreversible action.

These distinctions apply to immigration and residency as well. Proof of identity alone answers neither a citizenship question nor a program eligibility question. A service must justify asking for either.

### Losing a wallet and phone together

1. **Contain the loss.** The recovery card, a previously enrolled backup or a staffed desk can suspend the lost card. A caller who knows only personal details can place a hold on new high-risk changes. That hold cannot disable the card's existing uses. Otherwise a leaked database would let a stranger freeze millions of people. A reporting channel cannot set a new PIN, install a key or change the notification address. Give the person a receipt and a safe route to contest a malicious freeze.
2. **Replace the credential.** Use the recovery card or repeat proofing under the issuer’s published recovery rules. A fresh card generates fresh keys. Notify established contacts, with safe alternatives for people facing abuse.
3. **Recover each relationship.** A service verifies its own prior binding and recovery policy. A replacement civil ID provides evidence. It cannot silently inherit a patient portal, a benefit claim, an employment role or a spending key. The [recovery floor](#a-recovery-floor-every-service-must-meet) states what else the service needs.
4. **Reapprove sensitive grants.** Show what survived, what was suspended and what expired. A person with no remaining keys needs independent review, a decision deadline and an appeal. Essential services need a documented way to continue while a dispute is open.

A real tradeoff exists. Without a national registry of accounts, the issuer cannot instantly terminate every independent session. Use signed batch updates for credential status and direct revocation for local grants. Let users keep a private recovery list. Publish the worst-case delay for each operation. When status is too old, defer a high-risk change and offer assisted review. Never display “all accounts secured” without acknowledgments from the services concerned.

[NIST’s authenticator lifecycle guidance](https://pages.nist.gov/800-63-4/sp800-63b/events/) informs enrollment of backup authenticators, loss reporting and recovery. The policy for relinking a service remains a separate decision.

### A recovery floor every service must meet

The two opening tests pull against each other here. A fire victim holds a genuine replacement ID. So does a fraudster who deceived or bribed a clerk. A service cannot tell them apart from the ID alone. If each service invents its own answer, every program inherits the weakest one.

The standard sets a floor.

1. **Issue two cards at enrollment.** The second is a recovery card that the person stores apart from the first. It can suspend the lost card and enroll a replacement. It cannot approve everyday actions, so a thief gains little from it.
2. **Without either card, require time and notice.** A service binds a new high-risk key only after three things. The issuer supplies a replacement credential. The service confirms its own evidence from the earlier relationship. A published waiting period passes. During the wait the service notifies every contact on record. Any enrolled key or joint owner can cancel the change.
3. **Require two institutions.** The issuer and the service each approve. Neither can rebind a person alone, so one corrupt clerk is insufficient.
4. **Keep essential access during the wait.** The replacement credential is enough to collect a prescription, receive a benefit at the existing destination and read records. Changing a destination, adding a delegate and moving money wait.

Recovery is always a power that institutions hold. The design ensures that no single institution holds it. The pilot must measure both opening tests against the same policy. It reports how often an impostor succeeds and how long a real victim waits.

### Renewing a card or moving to another state

Keys never leave the card. Every renewal and every move to a new issuer therefore ends one set of keys and starts another. That happens to every cardholder every few years, far more often than a loss.

- **Keep the old card as a bridge.** After replacement, the old card remains valid for one purpose during a fixed grace period. It can introduce its successor to each service. It cannot approve new high-risk actions.
- **Return the old card to the holder.** Many states collect the old license when they issue a new one. The issuer should void it visibly for driving and hand it back.
- **Publish the right status.** The directory marks the old card as superseded. A revoked card signals loss or fraud. Services treat it differently.
- **Fall back to the floor.** A service that the holder does not visit during the grace period uses the recovery floor.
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
| Register services and limit what each may request | Accredited registrars under the oversight body | Issue short-lived request certificates for a stated purpose. Publish refusals in aggregate and offer an appeal. |
| Supply cards, chips and certified readers | At least two independent suppliers for each issuer | Pass public conformance tests. Report defects to the oversight body. Support suspension and rekeying of an affected batch. |
| Decide a request | The service responsible for the resource | Verify all required evidence, retain a minimal receipt and identify the decision maker. |
| Review abuse and denials | Independent reviewers with powers defined by the program | Investigate wrongful issuance, exclusion and misuse. Publish aggregate outcomes. |

[AAMVA’s Digital Trust Service](https://www.aamva.org/identity/mobile-driver-license-digital-trust-service) illustrates how verifiers can obtain public keys for recognized mobile license issuers. Its [State-to-State Verification Service](https://www.aamva.org/technology/systems/driver-licensing-systems/state-to-state-verification-service-%28s2s%29) illustrates a different job, checking for an existing credential. Keep enrollment checks separate from day-to-day use. A program that must prevent duplicate benefits needs its own lawful matching process and error review.

A compromised issuer could produce convincing false evidence. Publish signed suspension notices, restrict the affected issuer and credential types, and investigate the affected issuance period. Preserve independent relationships during the review. An issuer outage or dispute must never function as a nationwide switch that disables a person’s life.

### Close the side doors

A card protects only the channels that require it. Suppose a tax agency still accepts a return that quotes last year's income. An impostor will file that way.

Existing channels stay open during the trial. Each participating service must also offer a lock. Once a person turns it on, the service refuses high-risk actions on that record through any channel that skips the card. The IRS Identity Protection PIN is a precedent. Phone support and in-person desks honor the same lock. A locked record depends on recovery, so the recovery floor applies.

### When the real cardholder is deceived

Stronger authentication moves fraud toward the real person. A caller poses as a bank's fraud team and coaches the victim to approve a transfer. The card signs faithfully.

- The display shows the recipient's verified legal name from its request certificate. A label that the sender chose is insufficient.
- A service may delay the first use of a new payment destination or delegate. It must tell the person about the delay in advance.
- Services keep their own fraud monitoring. A valid signature is no reason to switch it off.
- The acceptance tests include a coached victim.

### A signature is evidence

A valid signature shows that someone used the card and PIN. It cannot show that the person understood the terms, acted freely or saw an honest display.

In a dispute, the institution bears the burden of showing that the person authorized the action. The signature is one piece of that evidence. Existing consumer protections for unauthorized transfers continue to apply. Without this rule, the program would move fraud losses onto the people least able to prove what they did not do.

### What to build first

Begin with a voluntary trial using synthetic records, two independent issuing jurisdictions and services operated by different organizations. Demonstrate an age check, a change to a benefit destination, a caregiver grant and recovery after a move. Then add a bank as a test of financial authorization. Keep existing service channels available during evaluation.

Synthetic records test the protocol. They cannot test proofing, exceptions or recovery, where people decide. A second phase must use trained staff at real desks. Independent testers pose as applicants with forged, inconsistent and missing documents.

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
| A compromised phone shows one payee and submits another. | The certified reader shows the submitted terms. The phone path stays within its lower limits. |
| A service requests a legal name under an age-check certificate. | The card refuses the request. |
| A caller with a leaked dossier asks to suspend 10,000 cards. | No card stops working. Each record gets a hold on new high-risk changes, and each holder receives notice. |
| A person with no card and a genuine replacement ID asks a service to bind a new high-risk key. | The service applies the waiting period and notices. An enrolled key can cancel the request. |
| A superseded card introduces its successor, then tries to change a benefit destination. | The introduction succeeds. The change fails. |
| A caller coaches a real cardholder to approve a transfer to a new recipient. | The display shows the recipient's verified name. The service applies its published delay. |
| A chip supplier discloses a key generation flaw. | The issuer suspends the affected batch through the directory. Holders rekey or replace cards without losing any service relationship. |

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
| Grace period for a superseded card | 12 months |
| Ceilings for false acceptance and wrongful rejection at enrollment and at recovery | Set by the oversight body before the trial |
| Cost per card, recovery card and certified reader | Measured in the trial |
| Share of participants with a certified reader within reach | Measured in the trial |

National adoption depends on decisions about:

- funding
- liability for fraudulent issuance
- retention limits
- lawful exceptions
- access for minors and estates
- independent review

A standard cannot settle those questions on its own. Participation should never become a requirement for anonymous or low-risk activities that have no legitimate identity requirement.

Age checks carry a specific risk. Laws that require age verification for websites could turn a voluntary card into a condition of reading the internet. The standard permits an age proof only as an unlinkable answer that creates no account. A service may not retain it. No rule in the standard may make the card the only acceptable proof of age.

## Banking case study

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

*Figure 2. The bank submits a request. The ledger checks the owner’s authorization before posting a debit.*

### Who can see the ledger

A ledger that approves every debit sees every debit. Left unbounded, it would contradict the rule that no central service holds a list of a person's purchases.

- Each bank, or a group of banks, contracts its own independent ledger operator. No national ledger exists.
- An operator sees only the accounts of its client banks. It stores the authorization evidence and the posting. It holds no more payment detail than the bank already has.
- The financial privacy rules that bind the bank also bind the operator.

This proposal does not call for a central bank digital currency or a retail ledger run by any government. The common settlement service in the pilot is a test fixture for two simulated banks.

### Debits the owner did not sign

Banks post many debits that no owner approves one by one. Fees, returned deposits, error corrections and court orders are examples. If the ledger accepted them on the bank's word, a compromised bank would label a theft as a fee.

Each such debit belongs to a named class with its own evidence.

| Class | Evidence the ledger requires | What the ledger rejects |
| --- | --- | --- |
| **Fees and interest charges** | A fee schedule that the owner signed as a mandate, with a cap for each period. | A charge outside the schedule or above the cap. |
| **Reversal of a credit** | A reference to the original credit and the reason for return. | An amount above the original credit, or a second reversal. |
| **Error correction** | The original entry and a compensating entry that references it. | A correction with no original entry. |
| **Compulsory order** | The order's reference and issuing authority, recorded as a legal instruction. | An order recorded as owner consent. |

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

*Figure 3. A fresh view restores approved access to the same account. The old credentials remain invalid.*

**Bind the new key.** A genuine replacement civil ID alone cannot authorize the change. After independent recovery, the replacement card generates a fresh key pair. The service updates the account’s key version and rejects the old key. It records the recovery evidence. The owner reviews the app, scope and expiration before a new view becomes active.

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

*Figure 4. Both postings commit together. The original receipt resolves a lost reply.*

### One durable decision per transfer

A sender that times out queries the existing transfer ID or retries it with identical terms. The service authenticates the caller before disclosing the result. Once T17 commits, the recipient can reconcile it even if its bank was offline. A request that reuses T17 with a new destination fails.

If the banks operate separate ledgers, each must reserve its side. Each must honor the same durable decision to commit or abort. A participant that loses contact keeps its reservation until it learns the outcome. A timeout alone cannot safely reverse an irrevocable transfer.

### The boundary of the guarantee

The pilot trusts the independent service to run the checks and order conflicting requests. Tolerating a compromised operator takes more. Independent validators would have to verify the evidence before finality. They would also have to prevent conflicting decisions. An audit log alone can only expose an invalid entry after the fact.

Actual [interbank settlement](https://www.federalreserve.gov/paymentsystems/fednow-additional-questions-and-answers.htm) also moves value between institutions. A pilot using a single simulated asset leaves funding, finality across payment systems and the identity of the real asset issuer open.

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
| **Have the compromised bank post a $50,000 fee.** | The ledger rejects it because the signed fee schedule caps the charge. |
| **Have the bank reverse a $200 deposit twice.** | The first reversal posts. The second fails. |

### Decisions before real funds move

**Governance.** Decide:

- who appoints validators
- which failures the system can tolerate
- how to contest conflicting records

Record compulsory orders under their own legal authority, separate from owner consent.

**Asset and access.** Identify the issuer, who can redeem each claim and who sees unencrypted data. Switching service providers can preserve a claim on the same issuer. Changing who owes the money requires a separate arrangement.

**Pilot exit criterion.** An independent reviewer can reconstruct each debit from its owner authorization, applicable policy, prior balance and final receipt. A bank’s assertion alone can never satisfy that test.

An earlier draft described an optional model in which customers lend idle cash to a bank. It is a separate proposal and now lives in [docs/optional-lending.md](docs/optional-lending.md).

</details>

## Questions for public review

- A resident has lost every device and document, and the issuing agency is also the subject of a dispute. How should that resident recover access?
- Who should accredit the registrars that decide what a service may request? How does a refused service appeal?
- How long should a person with no card wait before a high-risk rebind, and who may shorten that wait?
- Which secure display can a person without a smartphone reach? Who pays for it?
- What evidence would convince an independent reviewer that routine use cannot be tracked across services?

The strongest test of a national identity system is what happens after a breach. Can a person keep using essential services, correct a mistake and regain control? Can they do it without giving any one institution the power to impersonate them?
