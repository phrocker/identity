# Securing identity in the United States

*An independent proposal for a national digital identity standard. Draft for public review, December 2026.*

Suppose someone publishes your Social Security number, date of birth, address and a scan of your driver’s license tomorrow. Could a stranger file your tax return, redirect your benefits, recover your health portal account or move your phone number to another device?

**Knowing your personal history should never be enough to act as you.**

Now reverse the problem. You lose your wallet and phone in a fire. You still need to pick up a prescription and apply for assistance. You also need to prove that the accounts you had yesterday belong to you today. Any national design has to pass both tests.

The United States should adopt a common standard for verifying identity and recording who authorized an action. The proposal puts a chip in every driver’s license and state ID card. The chip works without a smartphone. It gives each service a separate key and keeps records with the organizations responsible for them.

**What should be national?** The rules for accepting credentials, protecting privacy, recovering access and correcting errors. No central service needs a list of every person’s employers, doctors, benefit claims or purchases.

**Detail** · [The chip](chip.md) · [Everyday uses](uses.md) · [Recovery](recovery.md) · [Rollout and pilot](rollout.md)

**Case studies** · [Healthcare](healthcare.md) · [Banking](banking.md) · [Telecom](telecom.md) · [Propose one](case-study-template.md)

**Review** · [Threat model](threat-model.md) · [Objections](objections.md)

## The goal

Most security work defends the systems that hold personal data. Breaches continue anyway. This proposal takes the other route. It makes the data worth less to whoever takes it.

Personal facts are valuable to a thief because institutions accept them as proof. The same holds for anything else that can be copied: a number, an image of a document, a recording of a face or a voice. Change what institutions accept, and the copies lose that value. The proof moves to a chip that the person holds. An institution then stores a public key, which is useless to a thief.

| What a thief takes | What it buys today | What it buys under this proposal | What remains |
| --- | --- | --- | --- |
| A name, a birth date, a Social Security number, a scan of an ID | A new account, a tax refund, a benefit claim, a pass through a recovery quiz. | Nothing at a record its owner has used with the card. Nothing at any covered institution once its stage begins. | Value until that stage begins at records nobody has locked, and at any institution the rules do not reach. A forged physical ID can still deceive a clerk at a desk. |
| Account, card and phone numbers | A debit, a purchase, a texted code. | Nothing. A number receives. It never authorizes. | Card purchases, until grants replace stored card numbers. |
| Who a person’s bank and doctor are, and what happened there | A convincing call from “your bank”. | Less. A real institution signs what it sends, so an unsigned call proves nothing. | A person who trusts the caller anyway. |
| The records themselves | Exposure, blackmail and discrimination. | The same. | Only holding less reduces this. |

Four rules do that work.

1. **Nothing that can be copied is proof.** That covers facts, numbers, document images and recordings of a face or a voice. A record locks the first time its owner uses the card there, and copies open nothing on it from then on. The rule covers opening an account, changing where money goes and recovering access. It takes effect state by state, once a free card is within a week’s reach in every county, and everywhere by a backstop date. After its stage begins, an institution that accepts a copy as proof owns the whole loss.
2. **A number is never authority.** An account number, a card number and a phone number can receive. None can approve.
3. **Institutions prove themselves too.** A bank, an agency or a clinic signs its calls and messages, and the person’s phone checks the signature. An institution never asks for an approval, a PIN or a payment on a call that the person did not start. That second rule needs no new technology, so it belongs in the core. Signed calls are a [companion layer](#three-layers). Some banks [already let a customer confirm a call in their app](https://android-developers.googleblog.com/2024/03/battling-impersonation-scams-monzo-innovative-approach.html?hl=en).
4. **Hold less.** An institution checks a signed claim and keeps a receipt in place of the facts. A bank still needs a name and an address to serve a customer. It does not need a birth date, a Social Security number or a copy of an ID once it has checked the claim. Where the law requires an identifier, the chip seals one for the agency that needs it, and nobody else can read it. Austria [derives a separate identifier for each sector](https://www.digitalaustria.gv.at/eng/insights/E-Gov-A-Z_EN/Key-technologies/Sector-specific-personal-identifier-ssPIN.html) from a source number that agencies may not store.

A person with no card is not shut out. A state issues a card early and free to anyone who asks. On an existing record, that person goes to a staffed desk with a physical ID. The desk applies the [recovery rules](#recovery): a wait, and notice to the owner. A new bank account still needs the card.

Rules 1 and 2 take away the value of stolen facts for impersonation. Rule 3 takes away part of their value for deception. Rule 4 shrinks what there is to steal. The rest of this page describes the card and the records that make those rules workable. [Three layers](#three-layers) says which parts must ship first.

## The basis

A Social Security number can match records. It proves nothing about who presents it, and [the proposal retires it as proof of identity](chip.md#replace-the-ssn-as-proof-of-identity).

A key that a person holds authorizes actions in that person’s name. An institution can certify the key. It cannot use it.

The promise is control of authority. It is no promise of control over data. A hospital, a bank and a carrier each keep their own copy of what they know, and a breach still exposes that copy. The copy cannot act.

In a relationship that already exists, no single institution can act as the person. Recovery always needs more than one. A new relationship rests on the issuer’s check of who the person is. That is the one place where a single institution’s mistake reaches everything.

## The card

- **Where.** A chip in every driver’s license and state ID card that a state issues, switched on by default. That includes cards outside the federal standard. The chip carries no field for immigration status.
- **Sign-in.** The chip works as a security key. It holds a separate key for each service and refuses a look-alike site. It taps to a phone or plugs into a laptop, so sign-in needs no reader.
- **Identity.** The chip holds one key that the state certifies, with a signed statement about who the holder is. The person shows it only when opening or recovering an account that requires a legal identity. It signs no everyday action.
- **Signing.** When an account opens, the chip creates a signing key for that institution alone. Two institutions cannot match their keys, so no signature becomes a tracking number.
- **High-value actions.** A change to where money goes, and any action above a set amount, takes effect after a wait and a notice. A staffed desk has a reader with its own screen, which shows what the chip will sign. An action signed there takes effect at once. Nobody needs a reader at home.
- **Privacy.** The chip must reveal nothing that identifies the holder before the holder enters the PIN.
- **Standards.** Each part exists today in government and commercial cards. The proposal adds no new protocol. [The chip and the protocol](chip.md) gives the detail.

Issuing the chip is mandatory. Using it is the person’s choice, with one exception: a bank account needs it. That makes the card necessary in practice, so a card for people who do not drive is free and a staffed desk serves people with few documents. No service may demand the card for anonymous or low-risk activity.

Federal rules already fix what a state card must contain before federal agencies accept it. They [name the barcode on the back](https://www.law.cornell.edu/cfr/text/6/37.19). A chip is an addition to that list. Those rules do not reach cards outside the federal standard, and federal law cannot order a state to issue anything. The push therefore uses two levers that federal law does hold. It sets what a bank or a federal payer may accept as proof. It pays the full cost of the chip for any state that adopts it. Coverage then takes one renewal cycle, so early replacement should be free.

## What the card is for

1. **Invented or stolen identities at account opening.** A made-up person has no card unless an issuer was deceived.
2. **Recovery after total loss.** A desk can verify the person again. That replaces the texted code and the support quiz.
3. **Impersonation of people who claim benefits or tax refunds.** A payer can require the card before it changes where money goes.

The card does not stop a scam in which the real holder approves the payment. The proposal has no loss estimate yet for the three problems above. It needs one.

## First uses

Three uses launch together.

1. **Sign-in to federal accounts.** One integration reaches many agencies, and people use it several times a year.
2. **A lock on changing where federal payments go.** The record locks the first time its owner uses the card with that payer. The payer then refuses a change that arrives without the card. Such a change is a high-value action, so it needs the reader or a staffed desk.
3. **Opening a bank account.** No account opens unless the card is present. The person taps the card in a branch or on their own phone. The rule takes effect in each state at the banks’ stage.

A later stage adds benefit claims that states run, proof of a visit for Medicare and Medicaid, grants in place of card numbers stored at merchants, and age checks. Age checks also wait on research.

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

An action that crosses from one institution to another carries the person’s signature. The sender refuses to send without it.

- A bank will not send a transfer without it.
- A carrier will not release a number without it.
- An insurer will not accept a record without it or a legal basis. The insurer records who asserted that basis.

The person signs with the key that the sending institution holds for them. When the person also holds an account at the receiving end, they sign there too, and both ends check. That covers a transfer between a person’s own accounts, an account moved to a new bank and a number moved to a new carrier.

A payment to a stranger’s bank differs. That bank has never met the payer and holds no key for them. It relies on the sending bank’s statement that the payer signed. The sending bank keeps the signed receipt and must produce it in a dispute. [The chip page](chip.md#how-a-receiver-checks-a-signer) explains why the design accepts this.

Three limits apply.

- **Inside one institution.** An entry there crosses no boundary. Only an audit or the person’s own ledger catches a false one.
- **Both ends compromised.** The person’s ledger is the only check left.
- **A payment to a stranger’s bank.** A false entry inside the sending bank is found in a dispute, not at the moment of payment.
- **A second card.** An issuer that certifies another card in a person’s name could open a new account as that person. Each institution therefore keeps the key it first saw. A new card introduces its key under the renewal rules. The public log shows every card issued in a person’s name.

## Grants and lanes

- **The grant is the root.** The person signs it once. It names the recipient, the kind of entry, a cap, a cadence and an end date. Both ledgers keep it.
- **The lane is what the grant allows.** A streaming service can create one kind of entry: a charge to itself within the cap. An entry inside the lane resolves at once. An entry outside it is refused.
- **Tokens are short-lived.** The person’s bank issues them under the grant. Each token names its grant and is bound to the recipient’s key. A stolen token is useless to anyone else. A receiver can ask for the grant and check the person’s signature.
- **The bank counts.** A token can carry an end date. It cannot carry a running total.
- **Expiry is the default.** A lapsed grant refuses every charge. The person gets one renewal prompt, not an alert for each charge. A lapse can also stop a payment the person wanted, such as an insurance premium. The prompt therefore goes out well before the end date.

## Recovery

A person who loses everything still needs a way back, and that way must not serve an impostor.

- **A backup.** Each person receives a recovery card at enrollment and stores it apart from the first. A hardware key that cannot be copied or synced may serve as well.
- **With nothing left.** The person proves who they are once, in person, and receives a new card. Each institution checks that card without calling the issuer. A new high-risk key then waits for a published period. The service sends notice through two kinds of channel, and one is not a phone number.
- **A public log of issued cards.** Every card a state issues appears in it. A person, or a service acting for them, can see that a card was issued in their name.
- **During the wait.** Prescriptions, existing benefit payments and access to records continue.
- **A replacement ID inherits nothing.** It is evidence. It takes over no account on its own.

[Recovery](recovery.md) gives the full rules.

## Disputes

A valid signature shows that someone used the card and the PIN. It cannot show that the person understood the terms or acted freely.

- **The institution keeps the burden.** In a dispute it must show that the person authorized the action. The signature is one piece of that evidence. After its stage begins, an institution that accepted a copy as proof owns the loss.
- **A lock closes weak channels.** A record locks the first time its owner uses the card there. The service then refuses high-risk actions through any channel that skips the card. Only the card or the recovery rules can lift the lock.
- **A wrongful issuance needs one place to go.** A person harmed by a card issued to an impostor files once with a federal body. Which body is an open question.

[Rollout and pilot](rollout.md#a-signature-is-evidence) gives the rules.

## Visits

At check-in the person signs an encounter grant. It names the care team, the orders placed that day, their results and a number of days. A lab result that arrives later resolves under that grant. An entry that traces to no grant is marked as written outside a visit.

An insurer refuses a claim that carries no proof of the visit. Medicaid already [requires electronic visit verification](https://www.medicaid.gov/medicaid/home-community-based-services/home-community-based-services-guidance-additional-resources/electronic-visit-verification) for home care. That proof shows the patient was present. It does not show that each billed service took place.

## Three layers

The card must not wait for the rest. Each layer below can ship without the ones after it.

| Layer | What belongs in it |
| --- | --- |
| **Core.** The parts exist. Rules must change. | The chip. Mandatory issuing. A staged end to copies as proof. The lock on first use. Recovery with a backup, a wait and notice. A public log of issued cards. The rule that an institution never asks for approval on a call the person did not start. The institution keeps the burden of proof. |
| **Companion layers.** Each needs its own standard and its own industry. | Two ledgers and proof of a visit. Signed grants with lanes, built on the tokens that card networks already issue to merchants. Signed calls and messages from institutions. Receipts in place of stored facts. |
| **Research.** No product exists. | A signature that a stranger can check and nobody can link. An identifier that the chip seals for one agency. An age check that links nothing. Signatures that outlive the algorithm change. An encrypted archive with recovery shares. One grant format for merchants, caregivers and software agents. |

Away from a staffed desk, a person signs without a trusted display. Software on a phone can show one payee and submit another. The wait, the notice and the caps limit that harm. They do not remove it. The [threat model](threat-model.md) lists every attacker, each defense and what remains.

[Everyday uses](uses.md) works through a tax return, a benefit change and a caregiver’s grant. [Rollout and pilot](rollout.md) lists the tests and the numbers a trial must publish.

## Open questions

- What backstop date ends copies as proof everywhere? The rollout page proposes 36 months.
- What happens to residents of a state that issues no chip card by that date? The rollout page proposes a federal card with no status field, and until it arrives, institutions may still serve them and own every loss.
- How does a person watch the public log of issued cards when the log names nobody?
- How does a receiving bank check a payer it has never met without a key that tracks the payer? [The chip page](chip.md#how-a-receiver-checks-a-signer) records the choice made for now.
- Where does a person’s own ledger live? It must survive a house fire without becoming one large store worth stealing.
- How does a grant handle a bill whose amount varies, such as a utility bill or a hotel hold?
- Which stored facts can an institution drop today, and which need a rule change first?
- What does a person present who has no state card, such as a recent arrival or a visitor?
- May a credential held in a phone stand in for the card, and for which actions?
- What amount triggers the wait, and how long is it?
- Who approves a service that asks for a full legal identity, and how does a refused service appeal?
- Should a lost phone number return the same day, with notice and fast reversal?
- Which federal body answers for a wrongful issuance?
- Does the grant use a strict token profile or a purpose-built format?
- Which outside reviewers read this before more is written?
- What do the three problems cost today? The proposal has no estimate.
- Are the [proposed waits and delays](rollout.md#numbers-the-pilot-must-publish) the right length?
- A resident has lost every device and document, and the issuing agency is also the subject of a dispute. How does that resident recover access?
- Should a state office and an independent trustee be able to restore encrypted records together?
- What evidence would convince an independent reviewer that routine use cannot be tracked across services?

## Case studies

| Study | The question it asks |
| --- | --- |
| [Healthcare](healthcare.md) | An MRI on Monday, a lost wallet on Tuesday and a report on Wednesday. Who can read ten years of records? |
| [Banking](banking.md) | A wallet disappears while payroll is due and a joint owner is shopping. Who can authorize a payment? |
| [Telecom](telecom.md) | A phone number receives the notices that protect every other recovery. Who controls it? |

[Propose another case study](case-study-template.md).

The strongest test of a national identity system is what happens after a breach. Can a person keep using essential services, correct a mistake and regain control? Can they do it without giving any one institution the power to impersonate them?
