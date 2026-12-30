# Threat model

[Securing identity in the United States](README.md) · Threat model · [Objections](objections.md)

This page assumes that cards will be stolen, that some will be copied and that an issuer will sometimes give one to the wrong person. It states what each attacker can do, what stops them, and what remains. A claim that nothing remains is a claim nobody can defend.

## What is protected

| Asset | Why it matters |
| --- | --- |
| Authority to act as a person | Opening an account, moving money, redirecting a payment, and disclosing a record all depend on it. |
| The keys in the chip | They carry that authority. |
| The recovery path | It can replace the keys, so it is worth as much as they are. |
| The issuer’s signing key | It certifies who holds which key. |
| The person’s own ledger | It is the check on every institution. |
| Access to essential services | A person locked out of banking, benefits, or care is harmed as surely as one who is impersonated. |

Copies of personal data that institutions already hold are outside this list. The model does not stop a thief from reading them; rather, it lowers what they are worth afterward.

## Who attacks

| Attacker | What they start with |
| --- | --- |
| Remote fraudster | A full dossier from a breach: name, birth date, Social Security number, address. |
| Phishing operator | A look-alike site and the victim’s attention. |
| Thief | The card, with or without the PIN. |
| Lab attacker | The card, costly equipment, and time. |
| Household member | Access to the card, the recovery card, and the victim’s habits. |
| Scammer | A phone line to the real cardholder. |
| Malware author | Control of the person’s phone or laptop. |
| Corrupt clerk | A desk at an issuer or a recovery office. |
| Compromised institution | The systems of a bank, a carrier, a hospital, or an issuer. |
| Chip supplier | A flaw, or a deliberate weakness, in every chip of a batch. |
| Willing account opener | A genuine card of their own, used for someone else’s crime. |
| Overreaching authority | Legal power over an issuer, a registrar, or the rules themselves. |
| Future attacker | A machine that breaks today’s signature algorithms. |

## What the design assumes

- Personal facts are public; knowing them proves nothing.
- The network is hostile.
- The person’s phone or laptop may be hostile.
- A certified chip keeps its key from anyone without a laboratory.
- The PIN lock on the chip works.
- Of the issuer and the service in a recovery, one is honest.
- Desk staff are mostly honest and always audited.

If an assumption fails, the rows that depend on it fail too. The last section names the ones that matter most.

## What a breach is worth

The goal is to make stolen information worth less. Each row asks what a thief can do with a kind of record after taking it.

| What is taken | Defense | What remains | Test |
| --- | --- | --- | --- |
| Names, birth dates, and Social Security numbers | Nothing that can be copied is proof. A record locks on first use of the card. Once its stage begins, an institution that accepts a copy owns the loss. | **Value until then at records nobody has locked, at institutions the statute does not name, and in a state that issues no chip card.** | Run the dossier test. No attempt succeeds at a service that follows the standard. |
| A scan of an ID, or a recording of a face or a voice | The same rule. A copy is never proof. A desk that serves a person with no card applies the waiting period and sends notice. | A forged physical ID deceives a clerk, and the owner misses the notice. A remote check outside the standard still accepts a recording. | Submit a recorded face to a remote check. A service that follows the standard refuses it. |
| Account and card numbers | A number alone confers no authority. The paying bank checks the signed payment or grant. | Direct debits and card purchases on channels that have yet to adopt these checks. | Try a debit with just an account number on every supported channel. The paying bank refuses each attempt. |
| A table of public keys | A public key cannot sign. | Nothing. | Take a copy of the keys. No service accepts a signature made without the chip. |
| Who a person banks with and what they did there | Institutions sign their calls and messages. They never ask for an approval on a call the person did not start. | **A person who trusts an unsigned call.** | Pose as the subject’s bank with accurate details. The phone shows no signature. |
| The records themselves | Receipts in place of stored facts. Retention limits. | **Whatever an institution still holds can expose, embarrass, or endanger a person.** | Read a participating service’s tables. Count the personal fields per customer. |
| Enrollment records at an issuer | A published retention limit and narrow disclosure. | Photographs and document copies inside that period. This store is one the proposal creates. | Request a record with no authority. The issuer refuses and logs the attempt. |

## Copying the card

| Threat | Defense | What remains | Test |
| --- | --- | --- | --- |
| Copy the barcode, the printed data, or the state’s signed statement | The chip must sign a fresh challenge each time. Copied data cannot. | Nothing. | Present copied data with no chip. Every service refuses. |
| Present software that imitates a chip | Each chip carries a maker’s certificate for a certified model. | A stolen maker key would defeat this for one model. | Present an uncertified device. Enrollment fails. |
| Extract the key in a laboratory | The attack needs the physical card, equipment, and work on that one card. A [2024 attack on a common security key](https://eprint.iacr.org/2024/1380) needed all three. The standard requires the chip to count signatures for each key, so a clone falls out of step. | A patient attacker can copy one card. The copy works until the count or the owner exposes it. A count reveals a clone only at a service that both devices use. | Use two devices with one key. The service detects the mismatch and suspends the key. |
| A flaw or a planted weakness in every chip of a batch | Two independent suppliers. An independent laboratory evaluates each model. The directory can suspend a batch. Holders replace cards without losing relationships. | Cards in the batch are weak until replaced. A weakness that no laboratory finds stays. | Announce a flaw in a test batch. Suspend it and replace every card. |

## In the middle

| Threat | Defense | What remains | Test |
| --- | --- | --- | --- |
| A look-alike site relays between the person and the real service | The chip signs for the real site’s address. A signature captured elsewhere is useless there. | Nothing, where the service accepts no weaker sign-in. | Relay a sign-in through a proxy. The real service rejects it. |
| A hidden reader taps a card in a pocket and relays it | The chip signs nothing before the PIN. | Nothing. | Relay a tap with no PIN. The chip refuses. |
| A swapped key when an account opens | The bank checks the state’s certificate on the identity key, then binds an account key under it. | Depends on the issuer’s key. See “Institutions”. | Open an account with an uncertified key. The bank refuses. |
| A code on one screen ties the person’s phone to the attacker’s session | The phone and the other device must be physically near each other. | Nothing, if no flow skips that check. | Start a session from another city. It fails. |
| A push to a weaker channel: “I lost my card” | No fallback for opening an account. The recovery floor applies everywhere else. | The recovery rules become the target. | Ask support to proceed without the card. It refuses. |
| A replayed signature, token, or grant | Each one names its recipient, a fresh value, and an end date. | Nothing within those limits. | Replay a used token. The receiver refuses it. |

## A stolen or misused card

| Threat | Defense | What remains | Test |
| --- | --- | --- | --- |
| Stolen card, no PIN | The chip locks after a few wrong tries. | Nothing. | Guess the PIN. The chip locks. |
| Stolen card with the PIN | The owner suspends it. A key change waits and is cancelled on a loss report. Caps and lanes bound each grant. | The thief acts as the owner until the suspension reaches each service. | Sign a key change with a stolen card. Report the loss next day. The change is cancelled. |
| The PIN is captured by a camera or by malware | The PIN is useless without the card. | Capture plus theft equals the row above. | Use a captured PIN with no card. Nothing signs. |
| A household member uses the recovery card | It has its own PIN. Replacement waits and sends notice. A conflict between cards goes to a staffed desk. | A member who knows both PINs and intercepts every notice succeeds. | Use the recovery card while the owner holds the daily card. The owner objects and the change stops. |
| A delegate or merchant exceeds a grant | The lane names one kind of entry and a cap. The bank counts. | Harm up to the cap. | Charge above the cap. The charge is refused. |
| A guardian misuses a child’s identity | The state signs the link. Each action is recorded under the guardian’s own key. | A guardian acting in bad faith within the grant. | Act for a child with no signed link. The service refuses. |

## Issuance and recovery

| Threat | Defense | What remains | Test |
| --- | --- | --- | --- |
| Forged or stolen documents at the desk | Checks against the issuing sources. A photograph and the clerk’s name go into the enrollment record. | A good forgery passes. This is the root risk of the whole design. | Present high-quality forged documents to trained staff. Count how many pass. |
| A corrupt clerk issues a card | Two staff approve. The enrollment record names both. Audits sample issuances. This two-person rule is new in this page. | Two clerks who collude. | Have one clerk attempt an issuance alone. The system refuses. |
| A second certificate in the person’s name | Each institution keeps the key it first saw. The person receives notice of every certificate. | The impostor can open new relationships until the person sees the notice. | Certify a second key. Existing services ignore it. The person receives notice. |
| A false recovery with a genuine replacement ID | A wait, notice through two kinds of channel, a public log of issued cards, and an objection right. | An attacker who also controls the person’s mail and devices for the whole wait. | Attempt recovery with a replacement ID. An enrolled key objects and the request stops. |
| A hijacked phone number swallows the notice | One notice channel is never a phone number. | A person whose mail is also intercepted. | Move a number wrongly, then start a recovery. The owner still receives notice. |

## Institutions

| Threat | Defense | What remains | Test |
| --- | --- | --- | --- |
| A compromised bank claims the owner approved a transfer between their own accounts at two banks | Each bank verifies the owner’s signature for its own account. | A false posting inside one bank is visible only through an audit or comparison with the owner’s ledger. | Omit the destination signature or change the amount after signing. The receiving bank refuses both transfers. |
| A bank issues a token with no grant behind it | The paying bank must match a collection to an active grant. A token alone cannot authorize it. | A compromised paying bank can lie about having checked the grant. | Present a token with no grant to a bank enforcing the rule. It refuses the collection. |
| A hospital bills for a visit that never happened | The insurer refuses a claim with no proof of the visit. | Billing for more than was done during a real visit. | Submit a claim with no visit proof. The insurer refuses. |
| A carrier moves a line with no signed request | The other carrier refuses a transfer that lacks one. An outside auditor sees every move with no proof. | A move inside one carrier until the audit catches it. | Move a line with no proof. The auditor is alerted and the move is reversed. |
| An issuer’s signing key is stolen | The directory suspends the key. Institutions keep the keys they first saw. | New relationships opened before the suspension. | Suspend a test issuer key. Existing relationships continue. New ones stop. |
| The trust directory publishes a false issuer key | Several independent operators distribute the same signed directory. A change needs more than one approval. | Operators who collude. | Change a directory entry with one approval. Verifiers reject the update. |
| A sending bank falsely claims the payer approved a payment to someone else | Under [Option C](chip.md#how-a-receiver-checks-a-signer), the sender must produce a matching signed receipt in a dispute or bear the loss. | The receiver relies on the sender’s statement, so the payment can go through. | Dispute the posted payment. Verify that the sender’s statement alone fails and the sender bears the loss. |
| Both institutions in a transaction are compromised | The person’s own ledger shows the mismatch. | Harm until the person or their software compares the ledgers. | Post a false entry at both ends. The comparison flags it. |

## The person’s device and choices

| Threat | Defense | What remains | Test |
| --- | --- | --- | --- |
| Malware shows one grant and submits another | A change to where money goes, and any action above a set amount, waits and sends notice through a second channel. A staffed desk has a reader with its own screen. Elsewhere, caps bound the action. | **The defense away from a desk is time, not a trusted display. Malware on the phone can hide a notice sent to that phone, so one notice must travel off the device. A person who misses it loses what moves before they notice.** | Alter a grant in transit on a test phone. Confirm the cap holds and the ledger shows the altered terms. |
| A tampered reader shows false terms | Each certified reader carries a maker’s certificate. The chip checks it before a high-value signature. | A flaw in a certified model. | Present an uncertified reader for a high-value action. The chip refuses. |
| A scammer coaches the real cardholder | Institutions sign their calls, so an unsigned caller proves nothing. The display shows a verified payee name and marks a first payment. A service may delay a new destination. | **A person who is persuaded will sign.** No cryptography prevents that. | Coach a test subject through a transfer. Measure how often the warnings stop it. |
| The person’s own ledger is read or lost | It is encrypted, and recovery shares can restore it. | Malware on an unlocked device can read it. | Take a copy of the stored ledger. It cannot be read without the key. |
| A willing person opens an account for a criminal | The account is tied to a real, proofed person. | The account exists. It is attributable. | None. This is a matter for enforcement. |

## Denial

| Threat | Defense | What remains | Test |
| --- | --- | --- | --- |
| A stranger with a dossier freezes thousands of people | A caller with personal facts can place only a hold. A hold never disables existing uses, and it lapses. | Short delays to high-risk changes. | Request holds on 10,000 records. No card stops working. |
| A lost or broken card locks the owner out | The recovery card. Essential access continues during any wait. | No new bank account until recovery ends. | Destroy a test card. Confirm benefits and prescriptions still work. |
| A person cannot get a card | A free card for people who do not drive. A staffed desk for people with few documents. | **A person the desk still refuses has no bank account.** | Send applicants with thin documents to a desk. Count refusals and appeals. |
| An issuer revokes a card to punish its holder | Revoking a card closes no existing account, because each account is bound to a key. Revocation needs a stated cause, notice, and an appeal to independent reviewers. | **The person can open no new account while the card is revoked.** | Revoke a test card. Existing accounts keep working. The appeal reaches a reviewer outside the issuer. |
| A person cannot reach a reader | A staffed desk has one. A bank branch or a post office can serve. | A trip for each high-value action. | Count the participants who live within a set distance of a reader. |
| The desk network is closed or overloaded | Published service levels. | Recovery is slower. | Measure recovery time when half the desks are closed. |

## Privacy

| Threat | Defense | What remains | Test |
| --- | --- | --- | --- |
| Tracking a person by the chip | The chip reveals nothing that identifies the holder before the PIN. | Nothing, if the chip meets that rule. | Query a locked chip. No stable identifier comes back. |
| Two services compare sign-in keys | Each service gets a different key. | Shared names and addresses still link people. | Compare the keys two test services hold. None match. |
| A key links a person across institutions | Each institution holds its own account key. The identity key goes only to an institution that learns the legal name. | Institutions that hold the legal name can match on the name, as today. | Compare what two institutions received at sign-in. Nothing matches. |
| A card’s place in the status list links its uses | Only an institution that holds the legal identity receives it. | The same matching as the row above. | Sign in to a service that holds no legal identity. No status value is sent. |
| A signature counter links a card’s uses | The pilot chooses between one shared counter and one for each service. | A shared counter lets two services compare values. | Read the counter at two services and compare. |
| A service asks for more than it needs | A request for full legal identity needs approval. | A service that is approved and still over-collects. | Ask for a legal name with no approval. The chip refuses. |
| Enrollment records are stolen | A published retention limit. Disclosure only to the applicant, the remedy body, and a court. | Photographs and document copies inside the retention period. | Request a record with no authority. The issuer refuses and logs the attempt. |
| A later law makes the card a condition of ordinary activity | The rule against it belongs in statute and in the protocol. | A legislature can repeal a statute. | None. This is a political risk. |
| The issuer learns where a card is used | Services check signed statements and published status. They do not call the issuer. | An issuer that operates a service sees its own traffic. | Present a card with the issuer offline. It works. |

## Time

| Threat | Defense | What remains | Test |
| --- | --- | --- | --- |
| Today’s signature algorithms fail | Every format names its algorithm, so a key can be replaced. Post-quantum keys on a chip are still research. | Until they arrive, each card relies on algorithms with a known end date. | Retire one algorithm in a test fleet. Services move to the next. |
| A card outlives its own security | Cards expire. A batch can be suspended. | The gap between a flaw and a replacement. | Covered by the batch test above. |

## The gaps, stated plainly

1. **Wrongful issuance.** The whole design rests on the desk that first checks who a person is. A forged document or two colluding clerks defeat it. Notice and the remedy body limit the harm; they do not prevent it.
2. **Malware on the person’s device.** Away from a staffed desk it can change what the person signs. The wait, the notice, and the caps bound the harm; however, none of them is a trusted display.
3. **A persuaded cardholder.** The card proves who approved; it cannot prove that the approval was wise.
4. **The recovery path.** It is as strong as its rules and its desks, and attackers will go there once the card holds.
5. **Information keeps some value.** A stolen medical or financial record can still expose a person, and it can still help a scammer sound convincing. The rules shrink that value and do not end it.
6. **A state that issues no chip card.** Its residents’ stolen records keep their value, and the only pressure is the loss that institutions own.
7. **A payment to someone else.** The receiving bank relies on the sender’s statement at payment time. Each bank can verify the owner’s approval independently for [transfers between that owner’s accounts at two banks](banking.md#who-checks-the-bank).
8. **Exclusion.** A bank account now needs a card. A person the desk refuses, or whose card an issuer revokes, can open no new account.

## Out of scope

- The secrecy of data that institutions already hold. The model lowers its value and does not hide it.
- The legal sale of personal data by brokers.
- Force or threats against the cardholder.
- An attacker who controls a chip laboratory and an issuer together.

## Two decisions and their costs

**No reader at home.** An earlier draft required a reader with its own screen for every high-value action. People will not buy one, and no phone offers a display that malware cannot alter. High-value actions away from a desk now rest on a wait and a notice. The cost is gap 2.

**No key that every receiver can check.** An earlier draft gave each person one state-certified signing key. It let any bank check any payer; however, it gave every person a number that followed them. Each institution now holds its own key, and the cost is gap 7.

[Return to the front page](README.md)
