# The current model

[Securing identity in the United States](README.md) · The current model · [Threat model](threat-model.md) · [Objections](objections.md)

This page records the current position. Where an older section of another page disagrees, this page is newer. The last table lists those sections.

## The basis

A key that a person holds authorizes actions in that person’s name. An institution can certify the key. It cannot use it.

The promise is control of authority. It is no promise of control over data. A hospital, a bank and a carrier each keep their own copy of what they know, and a breach still exposes that copy. The copy cannot act.

In a relationship that already exists, no single institution can act as the person. Recovery always needs more than one. A new relationship rests on the issuer’s check of who the person is. That is the one place where a single institution’s mistake reaches everything.

## The card

- **Where.** A chip in every driver’s license and state ID card that a state issues, switched on by default. That includes cards outside the federal standard. The chip carries no field for immigration status.
- **Sign-in.** The chip works as a security key. It holds a separate key for each service and refuses a look-alike site. It taps to a phone or plugs into a laptop, so sign-in needs no reader.
- **Signing.** The chip also holds one signing key that the state certifies. Any receiver can check a signature made with it.
- **Claims.** The chip carries a statement that the state signed about who the holder is.
- **High-value actions.** A change to where money goes, and any action above a set amount, needs a reader with its own screen. The reader shows what the chip will sign. A person owns one or uses one at a staffed desk. This rule is provisional and may change after a pilot.
- **Privacy.** The chip must reveal nothing that identifies the holder before the holder enters the PIN.
- **Standards.** Each part exists today in government and commercial cards. The proposal adds no new protocol.

Issuing the chip is mandatory. Using it is the person’s choice, with one exception: a bank account needs it. That makes the card necessary in practice, so a card for people who do not drive is free and a staffed desk serves people with few documents. No service may demand the card for anonymous or low-risk activity.

Federal rules already fix what a state card must contain before federal agencies accept it. They [name the barcode on the back](https://www.law.cornell.edu/cfr/text/6/37.19). A chip is an addition to that list. Those rules do not reach cards outside the federal standard, so the push must cover them by another route. Coverage then takes one renewal cycle, so early replacement should be free.

## What the card is for

1. **Invented or stolen identities at account opening.** A made-up person has no card unless an issuer was deceived.
2. **Recovery after total loss.** A desk can verify the person again. That replaces the texted code and the support quiz.
3. **Impersonation of people who claim benefits or tax refunds.** A payer can require the card before it changes where money goes.

The card does not stop a scam in which the real holder approves the payment. The proposal has no loss estimate yet for the three problems above. It needs one.

## First uses

Three uses launch together.

1. **Sign-in to federal accounts.** One integration reaches many agencies, and people use it several times a year.
2. **A lock on changing where federal payments go.** A person turns it on. The payer then refuses a change that arrives without the card. Such a change is a high-value action, so it needs the reader or a staffed desk.
3. **Opening a bank account.** No account opens unless the card is present. The person taps the card in a branch or on their own phone. The rule takes effect once free cards have reached nearly every adult.

A later stage adds benefit claims that states run, proof of a visit for Medicare and Medicaid, and age checks. Age checks also wait on research.

## Children

A child receives a provisional identity and no card.

- **Locked by default.** No account or claim opens in a child’s name on its own.
- **A guardian acts.** A parent or guardian uses their own card under a grant that names the child. The state signs the link between them.
- **The lock lifts** when the young person receives a card.

Having no card protects a child only where institutions require one. Until then the lock is the protection.

## Two ledgers

Each relationship has two signed records.

- **The institution’s record** belongs to the institution. A hospital’s notes, coding and insurance disposition live there. The person cannot block or erase them.
- **The person’s record** belongs to the person. An entry from the institution enters it only when the entry resolves.

Each entry is signed by its author. Nobody writes as someone else. Anything that spends the person’s authority needs the person’s key. Moving money out, disclosing a record, changing a destination and adding a delegate all qualify.

## Resolution

An entry from the other side resolves in one of four ways.

1. **A session.** The entry matches a visit or a transaction that the person opened.
2. **A grant.** The entry matches a standing grant that the person signed.
3. **Acceptance.** The person accepts the entry afterward.
4. **A named exception.** Emergency care, a court order and an error correction are examples. The entry is flagged, the person receives notice, and the person can contest it.

An unresolved entry sits beside the person’s record, marked as pending. It never vanishes, and it never becomes true by waiting.

| Kind of entry | If nobody resolves it |
| --- | --- |
| Money leaving the person | Refused. The charge does not post. |
| Clinical information | It stays visible as pending to the next clinician. |
| A disclosure about the person to a third party | Refused without the person’s signature or a recorded legal basis. |

## Both ends check

An action that crosses from one institution to another carries the person’s signature, made with the certified signing key. The sender refuses to send without it. The receiver refuses to accept without it.

- A bank will not send or accept a transfer without it.
- A carrier will not release or take a number without it.
- An insurer will not accept a record without it or a legal basis. The insurer records who asserted that basis.

The receiver in each case already knows who the person is, so the certified key reveals nothing new.

Three limits apply.

- **Inside one institution.** An entry there crosses no boundary. Only an audit or the person’s own ledger catches a false one.
- **Both ends compromised.** The person’s ledger is the only check left.
- **A second certificate.** An issuer that certifies another key in a person’s name could impersonate that person to a new receiver. Each institution therefore keeps the key it first saw. A new card introduces its key under the renewal rules. The person receives notice of every certificate issued in their name.

## Grants and lanes

- **The grant is the root.** The person signs it once. It names the recipient, the kind of entry, a cap, a cadence and an end date. Both ledgers keep it.
- **The lane is what the grant allows.** A streaming service can create one kind of entry: a charge to itself within the cap. An entry inside the lane resolves at once. An entry outside it is refused.
- **Tokens are short-lived.** The person’s bank issues them under the grant. Each token names its grant and is bound to the recipient’s key. A stolen token is useless to anyone else. A receiver can ask for the grant and check the person’s signature.
- **The bank counts.** A token can carry an end date. It cannot carry a running total.
- **Expiry is the default.** A lapsed grant refuses every charge. The person gets one renewal prompt, not an alert for each charge. A lapse can also stop a payment the person wanted, such as an insurance premium. The prompt therefore goes out well before the end date.

## Visits

At check-in the person signs an encounter grant. It names the care team, the orders placed that day, their results and a number of days. A lab result that arrives later resolves under that grant. An entry that traces to no grant is marked as written outside a visit.

An insurer refuses a claim that carries no proof of the visit. Medicaid already [requires electronic visit verification](https://www.medicaid.gov/medicaid/home-community-based-services/home-community-based-services-guidance-additional-resources/electronic-visit-verification) for home care. That proof shows the patient was present. It does not show that each billed service took place.

## Adoption

Germany issues cards with an online function to nearly everyone. A 2024 survey found that [35% of adults had activated it](https://www.ip.mpg.de/en/research/research-news/digital-identity-in-practice.html). The study points to a lack of occasions to use it. Four rules follow.

- The chip is on by default.
- It needs no reader.
- People use the PIN often enough to remember it, and a desk can reset it quickly.
- A real use exists on the day the first cards go out.

## Two tracks

| Track | What belongs in it |
| --- | --- |
| **Short term.** The parts exist. Rules must change. | The chip. Mandatory issuing. A lock on weak channels. Recovery with a second card, a wait, notice and two institutions. A reader with its own screen for high-value actions, which needs engineering. Signed grants with lanes. The check at both ends. The institution keeps the burden of proof. |
| **Research.** No product exists. | An age check that links nothing. Signatures that outlive the algorithm change. An encrypted archive with recovery shares. One grant format for merchants, caregivers and software agents. |

Below the set amount, a person signs without a trusted display. Software on a phone can show one grant and submit another. Caps, lanes and the person’s own ledger limit that harm. They do not remove it. The [threat model](threat-model.md) lists every attacker, each defense and what remains.

## Open questions

- What does a person present who has no state card, such as a recent arrival or a visitor?
- May a credential held in a phone stand in for the card, and for which actions?
- What amount triggers the reader, and who pays for it?
- Should a lost phone number return the same day, with notice and fast reversal?
- Which federal body answers for a wrongful issuance?
- Does the grant use a strict token profile or a purpose-built format?
- Which outside reviewers read this before more is written?
- What do the three problems cost today? The proposal has no estimate.
- Are the proposed waits and delays in the README the right length?

## Older sections this page replaces

| Page and section | What changes | Status |
| --- | --- | --- |
| README, voluntary participation | Issuing is mandatory. Using stays optional. | Settled |
| README, readers and card functions | Existing security-key and signing standards. A certified reader is required only for high-value actions. | Provisional |
| Banking, independent ledger operator | The check at both ends, signed grants and the person’s own ledger. | Settled |
| Healthcare, patient archive | Add the two records and the encounter grant. | Settled |
| README, registering services | Approval only for requests for full legal identity. | Settled |
| Telecom, waiting for the original number | Same-day return with notice and fast reversal. | Open |
| README, lifetime authority | Children hold a provisional identity, locked by default, and no card. | Settled |
| README, remedy body | One paragraph and an open question. | Open |

[Return to the national proposal](README.md)
