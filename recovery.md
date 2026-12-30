# Recovery

[Securing identity in the United States](README.md) · [The chip](chip.md) · [Everyday uses](uses.md) · Recovery · [Rollout and pilot](rollout.md)

What happens when a card is lost, renewed, or issued for the first time. The [front page](README.md#recovery) gives the summary.

## First enrollment is the highest-risk binding

A hardware card can faithfully authenticate an impostor if the first credential went to the wrong person. An issuer must validate evidence with authoritative sources and establish that the applicant is the subject of those records. The issuer must also check for conflicts and bind the new public keys in the applicant’s presence. Send an enrollment notice through a previously established channel when available.

The issuer keeps an enrollment record. It holds the evidence the issuer checked, a photograph taken at the desk and the name of the staff member who approved. The issuer keeps it for a published period. It discloses the record only to the applicant, to the [body that answers for a wrongful issuance](rollout.md#who-answers-for-a-wrongful-issuance) and to a court.

People with changed names, inconsistent records, no stable address or few standard documents need a staffed exception process. [NIST’s identity proofing guidance](https://pages.nist.gov/800-63-4/sp800-63a.html) describes trained trusted referees. [Login.gov’s in-person option](https://www.login.gov/help/verify-your-identity/verify-your-identity-in-person/) is a precedent for using a physical service network. A broader program would also need:

- accessible readers
- interpreters
- free enrollment and replacement options
- a route that works without email or a personal phone

An apparent duplicate is a reason to investigate. It must never automatically merge two people’s records or lock both people out. The reviewer should record the evidence. The reviewer should give the affected person a safe way to challenge the match. The reviewer should correct downstream records when a decision changes.

## How authority changes over a lifetime

A child receives a provisional identity and no card. No account or claim opens in a child’s name on its own. A guardian acts under their own key, with a link to the child that the state signs and the scope the service recognizes. When guardianship changes, the service reviews that authority. When the young person receives a card, the lock lifts, and the service gives them control of the existing record and retires permissions that no longer apply.

Having no card protects a child only where institutions require one. Until then the lock is the protection.

On incapacity or death, a recognized representative acts as themselves. The service checks the evidence, permitted actions, and effective dates; nobody inherits the individual’s private key. A report of death that conflicts with other evidence triggers review and a correction route before irreversible action.

These distinctions apply to immigration and residency as well. Proof of identity alone answers neither a citizenship question nor a program eligibility question. A service must justify asking for either.

## Losing a wallet and phone together

1. **Contain the loss.** The recovery card, a previously enrolled backup, or a staffed desk can suspend the lost card. A reporting channel cannot set a new PIN, install a key, or change the notification address. Give the person a receipt and a safe route to contest a malicious freeze.
2. **Replace the credential.** Use the recovery card or repeat proofing under the issuer’s published recovery rules. A fresh card generates fresh keys. Additionally, notify established contacts, with safe alternatives for people facing abuse.
3. **Recover each relationship.** A service verifies its own prior binding and recovery policy. A replacement civil ID provides evidence. It cannot silently inherit a patient portal, a benefit claim, an employment role, or a spending key. The [recovery floor](#a-recovery-floor-every-service-must-meet) states what else the service needs.
4. **Reapprove sensitive grants.** Show what survived, what was suspended, and what expired. A person with no remaining keys needs independent review, a decision deadline, and an appeal. Essential services need a documented way to continue while a dispute is open.

A hold is weaker than a suspension. A caller who knows only personal details can place a hold on new high-risk changes. That hold cannot disable the card's existing uses. It lapses after a short published period unless the person confirms it with a card or at a staffed desk. A service may refuse repeated unconfirmed holds on one record. Otherwise a leaked database would let a stranger freeze millions of people.

A real tradeoff exists: without a national registry of accounts, the issuer cannot instantly terminate every independent session. Use signed batch updates for credential status and direct revocation for local grants. Let users keep a private recovery list, and publish the worst-case delay for each operation. When status is too old, defer a high-risk change and offer assisted review. Never display “all accounts secured” without acknowledgments from the services concerned.

[NIST’s authenticator lifecycle guidance](https://pages.nist.gov/800-63-4/sp800-63b/events/) informs enrollment of backup authenticators, loss reporting, and recovery. The policy for relinking a service remains a separate decision.

## A recovery floor every service must meet

The design must pass two tests. A stranger who knows your personal history must not be able to act as you. A person who loses a wallet and a phone in a fire must still get back in. The two pull against each other here. A fire victim holds a genuine replacement ID, but so does a fraudster who deceived or bribed a clerk, and a service cannot tell them apart from the ID alone. If each service invents its own answer, every program inherits the weakest one.

The standard sets a floor.

1. **Issue two cards at enrollment.** The second is a recovery card that the person stores apart from the first. It can suspend the lost card and enroll a replacement; however, it cannot approve everyday actions. The rules for that card follow this list.
2. **Without either card, require time and notice.** A service binds a new high-risk key only after three things: the issuer supplies a replacement credential, the service confirms its own evidence from the earlier relationship, and a published waiting period passes. During the wait, the service notifies every contact on record. It uses at least two kinds of channel, and one of them is not a phone number. A [hijacked number](telecom.md#notices-that-a-hijacked-number-cannot-swallow) would otherwise swallow the notice. Any enrolled key can object unless the service has suspended it, and so can a joint owner. An objection sends the request to staffed review; it cannot end the request, or an abusive joint owner could block recovery forever.
3. **Require two institutions, with no call between them.** The issuer proves the person again, in person, and issues a new card. The service checks that card against the issuer’s published list and applies its own wait and notice. Neither can rebind a person alone, so one corrupt clerk is insufficient. To match a new card to an old account, the service keeps a salted digest of the state’s record number from the day the account opened. A new card for the same person yields the same digest. A stolen digest opens nothing, because recovery still needs the card. The pilot must show how the digest survives a move to another state. The service never calls the issuer, so the issuer does not learn where the person banks and no desk becomes a bottleneck.
4. **Log every card issued.** Each issuer adds an entry to a public log for every card it issues. The entry names no person in the clear. A person, or a watching service they choose, learns that a card was issued in their name. A card that is missing from the log is refused.
5. **Keep essential access during the wait.** The replacement credential is enough to collect a prescription, receive a benefit at the existing destination and read records. Changing a destination, adding a delegate, and moving money wait.

A person may enroll another backup in place of the recovery card, or beside it. It must be hardware that cannot export or sync its keys. A passkey that syncs through a cloud account is a copy, and [nothing that can be copied is proof](README.md#the-goal).

The recovery card follows five rules.

- **Its own PIN.** A burglar or a household member who takes the card cannot use it unaided.
- **Immediate suspension.** Suspending the daily card takes effect at once.
- **Delayed replacement.** Enrolling a replacement notifies the person’s contacts and waits for a published delay. The daily card can object during that delay.
- **No automatic winner.** A thief may hold either card. When the cards conflict, high-risk actions pause on both until a staffed desk verifies the person.
- **No travel.** The recovery card stays in storage. At each enrollment the daily card registers a recovery key for that service on its behalf. The pilot must show how the daily card derives that public key without holding the recovery card’s private key. Two services must not receive values they can match.

Recovery is always a power that institutions hold; the design ensures that no single institution holds it. The pilot must measure both tests against the same policy, and it reports how often an impostor succeeds and how long a real victim waits.

## Recovering encrypted records

This section belongs to the research track. You can regain access to a patient portal and still be unable to read ten years of encrypted records. The keys needed to open those records must have a recovery path before the loss. Restoring them must never reactivate an old signing key, change where a clinic sends new reports or reinstate a revoked grant. The [recovery floor](#a-recovery-floor-every-service-must-meet) governs new keys; it restores no old ones.

One option is a [physical token held by the state](healthcare.md#a-physical-state-held-token). It stays available for recovery, with no power to open the archive on its own. If the state and a trustee can recover the archive together, they could also collude. Requiring a patient-held secret prevents those two parties from acting alone, but losing the last copy of that secret could make the archive unreadable forever.

## Renewing a card or moving to another state

Signing and authentication keys never leave the card. Every renewal and every move to a new issuer therefore ends one set of keys and starts another. That happens to every cardholder every few years, far more often than a loss.

- **Keep the old card as a bridge.** After replacement, the old card remains valid for one purpose during a fixed grace period. It can introduce its successor to each service, but it cannot approve new high-risk actions.
- **Return the old card to the holder.** Many states collect the old license when they issue a new one. The issuer should void it visibly for driving and hand it back.
- **Publish the right status.** The directory marks the old card as superseded. A revoked card signals loss or fraud; therefore, services treat it differently.
- **Fall back to the floor.** A service that the holder does not visit during the grace period uses the recovery floor.
- **Carry the archive forward.** A new card gets new receiving keys. The old card rewraps the archive’s root key for the new card. It does so before the grace period ends.
- **Stagger the recovery card.** It renews on its own schedule so that both cards never expire together.

## Correcting a record without losing a life history

A resident moves from Maryland to another state and changes their last name. A new address or credential must not create a second benefits history, another medical chart, or a new credit identity. The resident links the old and new relationship keys during the [grace period](#renewing-a-card-or-moving-to-another-state). After a loss, the service uses the recovery floor instead.

The source agency corrects the disputed fact, and it issues updated evidence and a correction receipt. The resident can present that evidence selectively to affected services. Each service must explain how it resolved the mismatch and offer a human appeal. Bulk propagation of sensitive changes could expose a protected address or former name.

[Return to the front page](README.md)
