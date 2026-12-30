# The chip and the protocol

[Securing identity in the United States](README.md) · The chip · [Everyday uses](uses.md) · [Recovery](recovery.md) · [Rollout and pilot](rollout.md)

The [front page](README.md) states the model. This page gives the detail behind the card: what the chip holds, how a person sees what they sign and what a service may ask.

A state can attest to the name on a record it issued. A licensing board can attest to your professional standing. You can authorize another person to perform a task. Each statement has a different source of authority; therefore, a secure system keeps them separate.

| Decision | Who supplies the evidence | What the evidence establishes |
| --- | --- | --- |
| Which record belongs to this person? | An accredited issuer checks the applicant and independent records. | The evidence supports the initial identity binding at a stated level of confidence. |
| Who is here now? | A person unlocks a card and proves control of the key registered with this service. | The current session has the expected credential. |
| What fact does the service need? | The organization responsible for the fact signs a dated statement. | The specific claim, its source, scope, and validity period. |
| Who authorized this action? | The person signs the terms or an authorized representative presents evidence of authority. | The named actor may request this particular action within stated limits. |
| May the action take effect? | The service checks current policy, eligibility, revocation, and conflicts. | The request satisfies the rules that apply now. |

A valid login alone cannot change the destination of a benefit payment. A valid license cannot open a hospital chart, and a replacement ID cannot take over an existing account. Those decisions require additional evidence.

## Replace the SSN as proof of identity

A Social Security number can help an authorized organization match records. A copied number tells a verifier nothing about who is presenting it. Replacing it with a permanent public key or card serial shared across industries would recreate a national tracking identifier.

The transition has three steps.

1. **Stop treating personal information as a secret.** Remove SSNs, the last four digits, credit history, and biographical questions from login and account recovery. Test call centers, contractors, and in-person desks as well as websites. The same goes for anything else that can be copied, including a document image and a recording of a face or a voice. The practice ends state by state, and everywhere by a backstop date. After its stage begins, an institution that accepts a copy as proof owns the whole loss.
2. **Separate record matching from access.** Give each relationship its own identifier. Where an SSN or other taxpayer identifier remains necessary, confine it to the workflow that needs it. Remove it from support screens, routine logs, and unrelated APIs. The stronger form is an identifier that the chip seals for the tax agency. The institution stores it and cannot read it, and a thief who copies it learns nothing. Austria [derives a separate identifier for each sector](https://www.digitalaustria.gv.at/eng/insights/E-Gov-A-Z_EN/Key-technologies/Sector-specific-personal-identifier-ssPIN.html) in a similar way. This part is research.
3. **Reduce collection at the source.** Review each required use with the responsible agency. Replace unnecessary copies with a signed answer to a specific question. An institution keeps a receipt that it checked the claim, in place of the facts. A bank still needs a name and an address to serve a customer. It does not need a birth date, a Social Security number, or a copy of an ID once it has checked the claim. Change statutes or program rules where required before retiring an identifier. Bank rules today [require a bank to keep identifying information](https://www.law.cornell.edu/cfr/text/31/1020.220) for five years after an account closes. Holding less therefore needs a rule change.

The goal is to make stolen information worth less, and the first step removes its value for impersonation. Disclosed personal information can still expose people to stalking, discrimination, and fraud; however, only collecting less reduces that risk.

## A chip in every state card

The [front page](README.md#the-card) says which cards carry the chip and who must issue it. This section covers how the chip works.

The chip uses standards that exist today. It generates key pairs and retains the private keys in its secure element. A PIN unlocks it, with limits on failed attempts. It taps to a phone, and a sign-in on a laptop goes through the phone. Sign-in needs no reader. It must reveal nothing that identifies the holder before the PIN is entered. The card has no screen, so [a high-value action needs a reader that shows what the chip will sign](#where-the-person-sees-what-they-sign).

Each service gets a different sign-in key. A hospital can recognize a returning patient without learning the key that patient uses with a tax agency.

[NIST’s digital identity guidance](https://pages.nist.gov/800-63-4/sp800-63/dirm/) separates proofing, authentication, and federation decisions. Its guidance on [pairwise identifiers](https://pages.nist.gov/800-63-4/sp800-63c/Federation/) explains why different identifiers help. It also explains why shared names, addresses, or other data can still link people across services. Germany’s [electronic ID](https://www.ausweisapp.bund.de/fuer-diensteanbieter/leitfaden/technische-hinweise) provides a working example of card-specific and service-specific pseudonyms. Germany’s [federal security office contrasts that scheme with signature-based ones](https://www.bsi.bund.de/EN/Themen/Oeffentliche-Verwaltung/Elektronische-Identitaeten/Online-Ausweisfunktion/online-ausweisfunktion.html). The chip needs both kinds of key, as [What the chip holds](#what-the-chip-holds) explains.

## Where the person sees what they sign

The card has no screen. Whatever shows the recipient and terms is part of the security boundary. Software on a phone can show one payee and submit another. The standard therefore sets two levels.

| Level | Actions | What shows the terms |
| --- | --- | --- |
| **Everyday** | Sign-in. A grant within a cap. A payment below a set amount. | The person’s own phone or laptop. Caps bound what a false display can cost. |
| **High-value, away from a desk** | A change to where money goes. Any action above the set amount. | The person’s own phone. The action takes effect only after a wait and a notice. One copy of the notice travels off that phone. |
| **High-value, at a staffed desk** | The same actions, with no wait. | A certified reader with its own display and PIN pad. |

No phone offers a display that malware cannot alter and that every app may use. Android built one. Its own source notes say [few device makers or developers adopted it](https://gitlab.e.foundation/e/os/android_frameworks_base/-/commit/3d9d17788fb713787bda740a335304d1b346e19b). Away from a desk, the defense is therefore time: the wait and the notice let the person stop a change they did not make. Nobody needs a reader at home, though a person may buy one.

A person enters the PIN on their own device or on a certified reader. A kiosk or a merchant terminal must never ask for it.

Libraries, post offices, bank branches, and benefit offices need certified readers before the first cards go out. The pilot must report how many participants had one within reach.

## What the chip holds

The chip holds three things with different privacy properties, and the standard keeps them apart.

**Sign-in keys.** The chip proves to one service that the same genuine card has returned. It uses a key specific to that service, so the proof convinces that service and nobody else.

**One identity key, with signed claims.** The state certifies this key and signs a statement about who the holder is. The person presents them only to open or recover an account that requires a legal identity. Such an institution learns the name anyway, so the key tells it nothing more. The key signs no payment, no grant and no sign-in. A service that may ask for the claims can check them without calling the state.

**An account key for each institution.** When an account opens, the chip creates a signing key for that institution alone. The institution stores the public half, and later instructions carry a signature from that key. Two institutions hold different keys and cannot match them. The identity key signs each new account key once, at opening, so the institution knows that both keys live on one genuine card. The chip signs only a key that it derived itself; therefore, malware cannot have a key of its own certified.

The chip stores none of these per-service keys. It derives each one from a secret that never leaves it, and the service keeps a sealed handle that only the chip can open. Security keys on sale today work this way. A card therefore serves any number of accounts over its life.

One conflict remains. Detecting a cloned card needs a signature counter. A single counter shared by every service lets two services compare values, whereas a counter for each service needs storage on the chip. The pilot must choose between them.

Two claims follow.

- **Breach resistance** covers every use. A tax agency, bank, clinic or benefit program learns a legal name and date of birth. Separate keys cannot hide that. They ensure that a key exposed at one service is useless at another. They also ensure that leaked personal data gives a verifier nothing to accept.
- **Unlinkability** covers sign-in, where the service learns no identifying attribute. An age check that links nothing is still research.

A key that opens stored records is a fourth kind, and it belongs to the research track. It needs a recovery path, because losing it loses the records. The [healthcare case study](healthcare.md#signing-delivery-and-recovery) works through that difference.

## Cards must outlive their algorithms

A state ID stays in service for years. NIST's [transition plan](https://csrc.nist.gov/pubs/ir/8547/final) deprecates current elliptic-curve and RSA signatures after 2030 and disallows them after 2035. A card issued late this decade crosses both dates.

- Every credential, request, and directory entry names its algorithm; no format assumes one.
- Post-quantum keys on a chip are still research. Until they arrive, each card relies on algorithms with a known end date. A card must expire, or be replaced free of charge, before that date.
- Encrypted records face an earlier deadline. An attacker can copy ciphertext today and decrypt it when the algorithm fails. Report delivery and record storage use hybrid encryption from the first day. A hybrid pairs a post-quantum algorithm with a current one.
- No standardized post-quantum scheme yet provides the unlinkable proof that authentication needs. The pilot must name the scheme it uses, the date that scheme stops being acceptable and the migration path.

One supplier's flaw can affect a whole fleet. In 2017 a defect in a chip maker's key generation library [affected about 800,000 Estonian ID cards](https://ria.ee/en/news/estonia-offers-recommendations-light-eid-vulnerability). Each issuer needs at least two independent chip suppliers. It needs a way to suspend an affected batch through the directory. It also needs a rehearsed procedure to rekey or replace cards without locking holders out.

## Cards and phones

Airport security checkpoints [already accept mobile driver's licenses](https://www.tsa.gov/travel/frequently-asked-questions/when-will-phased-digital-id-rollout-start-which-airportsstates) from participating states. Those licenses follow the ISO/IEC 18013-5 standard, and the card complements them. An issuer should create both from one proofing event, and services should accept both under the same request rules. The card must never become the lesser credential.

## How a receiver checks a signer

A bank that receives a payment from a stranger’s account has never met the payer. There are three ways for it to check that the payer signed.

| Choice | What it gives | What it costs |
| --- | --- | --- |
| **A.** One state-certified signing key | The receiver checks the payer directly. | Every signature carries the same key. It becomes a number that tracks a person across institutions. |
| **B.** A signature that proves “a valid cardholder signed” and nothing else | A direct check with no tracking. | No certified card chip can compute one today. |
| **C.** An account key for each institution, plus the sender’s statement | No tracking, and it works on chips that exist. | The receiver trusts the sender at the moment of payment. |

The proposal takes **C** and puts **B** on the research track. An earlier draft took A. A proposal whose goal is to make stolen information worth less should not mint a new number that follows a person everywhere.

Under C the sending institution cannot forge the person’s signature. It must produce the signed receipt in a dispute, and it owns the loss if it cannot. Where the person holds an account at both ends, they sign with both account keys and both ends check.

## Who can look up a public key?

A radiology practice needs a public key to send you a report while your card is in your wallet. A bank needs a public key to verify a payment you approved. Neither needs a way to discover your relationship with the other.

**Publish card status as a list.** Each issuer publishes a signed, compressed list that says which cards are suspended or replaced. An institution downloads and caches it; therefore, the issuer never learns which institution checked which card. A card’s place in that list identifies the card, so only an institution that already holds the person’s legal identity may receive it. Sign-in never carries it.

**Publish issuer keys.** Anyone can check which institutions may certify which facts and whether their keys are current. Keep residents, their service relationships, and their activity out of that directory.

**Exchange personal keys directly.** When you enroll, each service verifies and stores the public keys you give it for specific purposes. A key for receiving reports cannot approve a payment. To replace a key, you must sign the change with an authorized key or complete that service’s recovery process. A directory update alone must never redirect a report or transfer control of an account.

**Treat a key change as high-risk.** A thief may hold a card and its PIN; therefore, a change that one card signs must wait. The service notifies your contacts and delays the change. If you report the signing card lost during the delay, the service cancels the change.

## What crosses the network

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

## Services that ask for a legal identity

Sign-in needs no approval, and neither does a yes-or-no answer. A rule that made every service apply before it could accept the card would keep small services out.

A service needs approval only before it may ask for a full legal identity. That means any claim that identifies the person, such as a legal name, a birth date, or an address. A service cannot avoid the rule by asking for those one at a time. An accredited registrar checks that the stated purpose needs it and issues a request certificate that names the organization and the purpose. The trust directory publishes registrars and revoked certificates alongside issuers. Approval must be free and fast for small organizations.

The chip has no clock, so it cannot tell that a request certificate expired last month. The phone or reader supplies a signed date from the directory, and the chip remembers the latest date it has seen. Request certificates stay short-lived so that a stale date exposes little.

**Privacy is a protocol requirement.** A stable certificate serial, shared holder key, or person-specific status URL can undo the protection of separate service keys. The pilot must test the entire presentation for correlation, including metadata. It must demonstrate how an issuer-signed claim binds to the holder without exposing the same identifying proof everywhere. Key separation alone does not establish that property.

[NIST’s subscriber-controlled wallet model](https://pages.nist.gov/800-63-4/sp800-63c/Wallets/) and the [W3C status list standard](https://www.w3.org/TR/vc-bitstring-status-list/) offer building blocks. The pilot must still choose among existing credential formats and test selective disclosure. It adds no new protocol.

[Return to the front page](README.md)
