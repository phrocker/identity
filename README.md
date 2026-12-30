# Securing identity in the United States

*An independent proposal for a national digital identity standard. Draft for public review, December 2026.*

**Knowing your personal history should never be enough to act as you.**

Consider what happens when a bank suffers a data breach. A thief may obtain your name, address, Social Security number, routing number, and account number. Without ever signing in to your account or defeating your multifactor authentication, the thief could [falsely claim you authorized a withdrawal](https://www.justice.gov/usao-md/pr/maryland-man-pleads-guilty-his-role-bank-fraud-scheme-steal-more-15-million-victims).

Why should the information your employer needs to deposit your paycheck also put you at risk of an unauthorized withdrawal?

Information that identifies you or your account should never, by itself, give anyone authority to act on your behalf.

Withdrawing cash from an ATM typically requires something you know (a PIN) and something you have (a debit card). A company collecting an [ACH debit](https://achdevguide.nacha.org/how-ach-works) must obtain your authorization and be able to prove it. That process can take place without your card or PIN.

A driver’s license or passport provides physical evidence of identity, but presenting that document alone does little to establish whether its owner authorized a particular action.

Knowing who someone is and proving that they authorized an action are two different problems.

The United States should adopt a common standard for verifying identity and recording who authorized an action. This proposal extends the familiar two-factor authentication model to everyday identity verification and authorization through a cryptographic chip embedded in every driver’s license and state ID card.

The chip works without a smartphone, uses a separate cryptographic key for each service, and allows records to remain with the organizations responsible for them.

The card alone cannot stop fraudulent withdrawals. In a [later phase](banking.md#compatibility-with-existing-payment-systems), your bank would check each debit request against a payment or standing authorization you signed. That protection depends on every payment channel enforcing the check.

**What should be national?** The rules for accepting credentials, protecting privacy, recovering access, and correcting errors. No central service needs a list of every person’s employers, doctors, benefit claims, or purchases.

**Detail** · [The chip](chip.md) · [Everyday uses](uses.md) · [Recovery](recovery.md) · [Records and grants](records.md) · [Rollout and pilot](rollout.md)

**Case studies** · [Healthcare](healthcare.md) · [Banking](banking.md) · [Telecom](telecom.md) · [Propose one](case-study-template.md)

**Review** · [Threat model](threat-model.md) · [Objections](objections.md)

## The goal

The goal is to limit what a thief can do after a breach. In the [proposed pilot](rollout.md#measure-what-a-stolen-record-is-worth), testers receive a complete identity record for a fictional person. Can they open a bank account, redirect a payment, or take over an existing account?

Personal facts are valuable to a thief because institutions accept them as proof, and the same holds for anything else that can be copied: a number, an image of a document, or a recording of a face or a voice. If we change what institutions accept, the copies lose that value. The proof moves to a chip that the person holds; therefore, an institution stores only a public key, which is useless to a thief.

| What a thief takes | What it buys today | What it buys under this proposal | What remains |
| --- | --- | --- | --- |
| A name, a birth date, a Social Security number, a scan of an ID | A new account, a tax refund, a benefit claim, a pass through a recovery quiz. | Nothing at a record its owner has used with the card. Nothing at any covered institution once its stage begins. | Value until that stage begins at records nobody has locked, and at any institution the rules do not reach. A forged physical ID can still deceive a clerk at a desk. |
| Account, card, and phone numbers | A debit, a purchase, a texted code. | No new account, no change to where money goes and no texted code for a high-risk action. | Card purchases and direct debits, until the grants layer replaces stored numbers. |
| Who a person’s bank and doctor are, and what happened there | A convincing call from “your bank”. | Less. No real institution asks for an approval on a call the person did not start, so such a request marks a fraud. | A person who trusts the caller anyway. |
| The records themselves | Exposure, blackmail, and discrimination. | The same. | Only holding less reduces this. |

Four rules do that work.

1. **Nothing that can be copied is proof.** This covers facts, numbers, document images, and recordings of a face or a voice. A record locks the first time its owner uses the card there. The rule takes effect [state by state](rollout.md#the-staged-end-to-copies-as-proof) as free cards become available, and everywhere by a backstop date; after that date, an institution that accepts a copy as proof owns the whole loss.
2. **A number is never authority.** An account number, a card number, and a phone number can receive, but none of them can approve.
3. **An institution never asks on a call you did not start.** No institution asks for an approval, a PIN, or a payment on a call that the person did not start. Some banks [already let a customer confirm a call in their app](https://android-developers.googleblog.com/2024/03/battling-impersonation-scams-monzo-innovative-approach.html?hl=en).
4. **Hold less.** An institution checks a signed claim and keeps a receipt in place of the facts. A bank needs a name and an address; however, it does not need a birth date, a Social Security number, or a copy of an ID once it has checked the claim. Bank record rules must change before this rule can apply.

A person with no card is not shut out. A state issues one free to anyone who asks, and a staffed desk serves an existing record under the [recovery rules](#recovery).

Rules 1 and 2 take away the value of stolen facts for impersonation, and Rule 3 takes away part of their value for deception. Rule 4 shrinks what there is to steal. [Three layers](#three-layers) describes which parts ship first.

## The basis

A Social Security number can match records, but it proves nothing about who presents it. Therefore, [the proposal retires it as proof of identity](chip.md#replace-the-ssn-as-proof-of-identity).

A key that a person holds authorizes actions in that person’s name. An institution can certify the key, but it cannot use it.

The promise is control of authority rather than control over data. A hospital, a bank, and a carrier each keep their own copy of what they know, and a breach still exposes that copy; however, the copy cannot act.

No institution can sign as the person. An institution can still write a false entry in its own records, but a dispute exposes that entry because the institution cannot produce the signature. Recovery always needs more than one institution. A new relationship rests on the issuer’s check of who the person is, and that is the one place where a single institution’s mistake reaches everything.

## The card

- **Where.** A chip in every driver’s license and state ID card that a state issues, switched on by default. This includes cards outside the federal standard. The chip carries no field for immigration status.
- **Sign-in.** The chip works as a security key: it holds a separate key for each service and refuses a look-alike site. It taps to a phone, and a sign-in on a laptop goes through the phone, so sign-in needs no reader.
- **Identity.** The chip holds one key that the state certifies, along with a signed statement about who the holder is. The person shows it only when opening or recovering an account that requires a legal identity, and it signs no everyday action.
- **Signing.** When an account opens, the chip creates a signing key for that institution alone. Two institutions cannot match their keys, so no signature becomes a tracking number.
- **High-value actions.** A change to where money goes, and any action above a set amount, takes effect after a wait and a notice. A staffed desk has a reader with its own screen that shows what the chip will sign, and an action signed there takes effect at once. Nobody needs a reader at home.
- **Privacy.** The chip must reveal nothing that identifies the holder before the holder enters the PIN.
- **Standards.** Each part exists today in government and commercial cards. [The chip and the protocol](chip.md) gives the detail.

A state that takes part puts the chip in every card, and the holder cannot decline it. Using the chip is the person’s choice, with one exception: a bank account needs it. This makes the card necessary in practice; therefore, a card for people who do not drive is free, and a staffed desk serves people with few documents. No service may demand the card for anonymous or low-risk activity.

Federal law cannot order a state to issue anything. It can, however, set what a bank or a federal payer accepts as proof, and it can pay the full cost of the chip for a state that adopts it. Federal rules [already fix what a state card contains](https://www.law.cornell.edu/cfr/text/6/37.19) before federal agencies accept it.

## What the card is for

The card addresses three problems.

1. **Invented or stolen identities at account opening.** A made-up person has no card unless an issuer was deceived.
2. **Recovery after total loss.** A desk can verify the person again, which replaces the texted code and the support quiz.
3. **Impersonation of people who claim benefits or tax refunds.** A payer can require the card before it changes where money goes.

The card does not stop a scam in which the real holder approves the payment. Additionally, the proposal has no loss estimate yet for the three problems above, and it needs one.

## First uses

Three uses launch together.

1. **Sign-in to federal accounts.** One integration reaches many agencies, and people use it several times a year.
2. **A lock on changing where federal payments go.** The record locks the first time its owner uses the card with that payer, and the payer then refuses a change that arrives without the card. Such a change is a high-value action; it waits and sends notice unless the person signs it at a staffed desk.
3. **Opening a bank account.** No account opens unless the card is present. The person taps the card in a branch or on their own phone. The rule takes effect in each state at the banks’ stage.

A later stage adds benefit claims that states run, proof of a visit for Medicare and Medicaid, grants in place of card numbers stored at merchants, and age checks. Age checks also wait on research.

## Children

A child receives a provisional identity and no card.

- **Locked by default.** No account or claim opens in a child’s name on its own.
- **A guardian acts.** A parent or guardian uses their own card under a grant that names the child, and the state signs the link between them.
- **The lock lifts** when the young person receives a card.

Having no card protects a child only where institutions require one; until then, the lock is the protection.

## Recovery

A person who loses everything still needs a way back, and that way must not serve an impostor.

- **A backup.** Each person receives a recovery card at enrollment and stores it apart from the first. A hardware key that cannot be copied or synced may serve as well.
- **With nothing left.** The person proves who they are once, in person, and receives a new card. Each institution checks that card without calling the issuer. A new high-risk key then waits for a published period, during which the service sends notice through two kinds of channel, one of which is not a phone number.
- **A public log of issued cards.** Every card a state issues appears in it, so a person, or a service acting for them, can see that a card was issued in their name.
- **During the wait.** Prescriptions, existing benefit payments, and access to records continue.
- **A replacement ID inherits nothing.** It is evidence, and it takes over no account on its own.

[Recovery](recovery.md) gives the full rules.

## Disputes

A valid signature shows that someone used the card and the PIN. It cannot show that the person understood the terms or acted freely.

- **The institution keeps the burden.** In a dispute, the institution must show that the person authorized the action, and the signature is one piece of that evidence. After its stage begins, an institution that accepted a copy as proof owns the loss.
- **A lock closes weak channels.** A record locks the first time its owner uses the card there. The service then refuses high-risk actions through any channel that skips the card, and only the card or the recovery rules can lift the lock.
- **A wrongful issuance needs one place to go.** A person harmed by a card issued to an impostor files once with a federal body. Which body is an open question.

[Rollout and pilot](rollout.md#a-signature-is-evidence) gives the rules.

## Three layers

The card must not wait for the rest; rather, each layer below can ship without the ones after it.

| Layer | What belongs in it |
| --- | --- |
| **Core.** The parts exist. Rules must change. | The chip in every card. A staged end to copies as proof. The lock on first use. Recovery with a backup, a wait, and notice. A public log of issued cards. The rule that an institution never asks for approval on a call the person did not start. The institution keeps the burden of proof. |
| **Companion layers.** Each needs its own standard and its own industry. | Two ledgers and proof of a visit. Signed grants with lanes, built on the tokens that card networks already issue to merchants. Signed calls and messages from institutions. Receipts in place of stored facts. |
| **Research.** No product exists. | A signature that a stranger can check and nobody can link. An identifier that the chip seals for one agency. An age check that links nothing. Signatures that outlive the algorithm change. An encrypted archive with recovery shares. One grant format for merchants, caregivers, and software agents. |

Away from a staffed desk, a person signs without a trusted display. The wait, the notice, and the caps limit that harm. The [threat model](threat-model.md) lists every attacker, each defense, and what remains.

[Records, grants and checks](records.md) describes the companion layers. [Everyday uses](uses.md) works through a tax return, a benefit change, and a caregiver’s grant. [Rollout and pilot](rollout.md) lists the tests and the numbers a trial must publish.

## Open questions

- What backstop date ends copies as proof everywhere? The rollout page proposes 36 months.
- What happens to residents of a state that issues no chip card by that date? The rollout page proposes a federal card with no status field, and until it arrives, institutions may still serve them and own every loss.
- How does a receiving bank check a payer it has never met without a key that tracks the payer? [The chip page](chip.md#how-a-receiver-checks-a-signer) records the choice made for now.
- May a credential held in a phone stand in for the card, and for which actions?
- Which federal body answers for a wrongful issuance?
- Which outside reviewers read this before more is written?
- What do the three problems cost today? The proposal has no estimate.

[Rollout and pilot](rollout.md#open-questions) lists the rest.

## Case studies

| Study | The question it asks |
| --- | --- |
| [Healthcare](healthcare.md) | An MRI on Monday, a lost wallet on Tuesday, and a report on Wednesday. Who can read ten years of records? |
| [Banking](banking.md) | A wallet disappears while payroll is due and a joint owner is shopping. Who can authorize a payment? |
| [Telecom](telecom.md) | A phone number receives the notices that protect every other recovery. Who controls it? |

[Propose another case study](case-study-template.md).

The strongest test of a national identity system is what happens after a breach. Can a person keep using essential services, correct a mistake, and regain control? Can they do it without giving any one institution the power to impersonate them?
