# Rollout and pilot

[Securing identity in the United States](README.md) · [The chip](chip.md) · [Everyday uses](uses.md) · [Recovery](recovery.md) · Rollout and pilot

Who runs each part, who answers when it fails and what a pilot must prove. The [front page](README.md#first-uses) names the first uses.

## Who runs what?

The proposed federation would recognize qualified federal, state, territorial, and Tribal issuers under negotiated rules. It would offer a federal enrollment option for people an existing issuer cannot serve. Participation in one program would not automatically enroll anyone in another.

| Responsibility | Proposed operator | Constraint |
| --- | --- | --- |
| Define common evidence, security, and accessibility requirements | A public standards process with agencies, Tribal governments, technologists, disability advocates, and civil liberties representatives | Publish the requirements, compatibility tests, and process for appealing a decision. |
| Accredit and suspend issuers | A separately governed oversight body with independent audit | Limit accreditation to named types of facts. Require multiple approvals for changes to the trust directory. |
| Maintain source records and correct errors | The agency, school, employer, court, or licensing body responsible for each fact | Provide evidence of corrections and a path to appeal. |
| Publish issuer keys and scope | Multiple independent operators distributing the same signed directory | Publish institutions and key status. Exclude resident identifiers and transaction histories. |
| Approve requests for a full legal identity | Accredited registrars under the oversight body | Issue short-lived request certificates for a stated purpose. Publish refusals in aggregate and offer an appeal. |
| Supply cards, chips, and certified readers | At least two independent suppliers for each issuer | Pass public conformance tests. Report defects to the oversight body. Support suspension and rekeying of an affected batch. |
| Decide a request | The service responsible for the resource | Verify all required evidence, retain a minimal receipt, and identify the decision maker. |
| Review abuse and denials | Independent reviewers with powers defined by the program | Investigate wrongful issuance, exclusion, and misuse. Publish aggregate outcomes. |
| Answer for a wrongful issuance | One federal body, with the Social Security Administration and the Federal Trade Commission as candidates | Repair the victim first, then recover from the issuer at fault. Keep claim files only. |

[AAMVA’s Digital Trust Service](https://www.aamva.org/identity/mobile-driver-license-digital-trust-service) illustrates how verifiers can obtain public keys for recognized mobile license issuers. Its [State-to-State Verification Service](https://www.aamva.org/technology/systems/driver-licensing-systems/state-to-state-verification-service-%28s2s%29) illustrates a different job, checking for an existing credential. Keep enrollment checks separate from day-to-day use. A program that must prevent duplicate benefits needs its own lawful matching process and error review.

A compromised issuer could produce convincing false evidence. Publish signed suspension notices, restrict the affected issuer, and credential types, and investigate the affected issuance period. Preserve independent relationships during the review. An issuer outage or dispute must never function as a nationwide switch that disables a person’s life.

## Who answers for a wrongful issuance

An issuer will sometimes give a card to the wrong person. The victim then faces an impostor who holds a genuine credential. Today that victim would argue with one state agency and with every service the impostor reached.

The proposal gives that duty to one federal body, so a victim in any state files once.

1. **Hear the claim.** The body accepts it in an office, by mail or online. It examines the issuer’s enrollment record and decides within a published time. A false claim is fraud against the body.
2. **Repair first.** The body issues a signed finding of wrongful issuance. The person presents it to each affected service. The service reviews what the impostor did under that credential and reverses it. The body pays documented losses up to a published limit.
3. **Recover the cost.** The issuer at fault repays the body, and issuers accept that duty as a condition of accreditation. A service that skipped the recovery floor repays its share. A service that followed the floor can claim its own loss through the same body.
4. **Report.** The body publishes counts by issuer, and the oversight body uses them when it renews an accreditation.

The scope is narrow. It covers a card that an issuer gave to the wrong person. A validly issued card that someone stole is a dispute under [A signature is evidence](#a-signature-is-evidence).

Two agencies are candidates.

| Candidate | For | Against |
| --- | --- | --- |
| **Social Security Administration** | It issues the number this proposal retires as proof of identity. It already [verifies records for lenders](https://www.ssa.gov/dataexchange/eCBSV/) with the holder’s consent. It runs [about 1,200 field offices](https://www.ssa.gov/policy/docs/statcomps/supplement/2024/2f1-2f3.html). | Its field offices have lost staff, and it [plans far fewer visits](https://www.nextgov.com/digital-government/2025/12/social-security-wants-about-15-million-fewer-visits-its-field-offices/409850). It has no authority over state issuers. Placing it at the center could look like a national ID run by one agency. |
| **Federal Trade Commission** | Its [IdentityTheft.gov](https://www.consumer.ftc.gov/consumer-alerts/2022/02/stolen-identity-get-help-identitytheftgov) already gives victims of identity theft one place to report and a recovery plan. | It has no local offices and no fund to pay claims. |

Four conditions apply to either choice.

- **A statute.** Congress must fund the office, permit these claims, and authorize recovery from issuers.
- **Its own staff.** The office needs funded staff of its own. If the chosen agency cannot provide them, the duty moves to another federal body. It never falls back on the victim.
- **Independence.** The body that pays claims must not judge its own work. If it also runs the federal enrollment option, a separate board decides claims against that option.
- **No registry.** The body keeps claim files. It holds no list of cardholders and no record of where anyone uses a card.

## Close the side doors

A card protects only the channels that require it. Suppose a tax agency still accepts a return that quotes last year's income. An impostor will file that way.

Existing channels stay open during the trial. Each participating service must also lock a record the first time its owner uses the card there. From then on the service refuses high-risk actions on that record through any channel that skips the card. The IRS Identity Protection PIN is a precedent. Additionally, phone support and in-person desks honor the same lock. A locked record depends on recovery, so the recovery floor applies.

## When the real cardholder is deceived

Stronger authentication moves fraud toward the real person. A caller poses as a bank's fraud team and coaches the victim to approve a transfer. The card signs faithfully.

- The display shows a verified name for the recipient. For an organization, the name comes from its request certificate; for a person, the receiving bank supplies the name it verified. A label that the sender chose is insufficient.
- The display says when a payment is the first to that recipient.
- A service may delay the first use of a new payment destination or delegate. It must tell the person about the delay in advance.
- Services keep their own fraud monitoring; a valid signature is no reason to switch it off.
- The acceptance tests include a coached victim.

## A signature is evidence

A valid signature shows that someone used the card and PIN. It cannot show that the person understood the terms, acted freely, or saw an honest display.

In a dispute, the institution bears the burden of showing that the person authorized the action. The signature is one piece of that evidence, and existing consumer protections for unauthorized transfers continue to apply. Without this rule, the program would move fraud losses onto the people least able to prove what they did not do.

## Why a first use matters

Germany issues cards with an online function to nearly everyone. A 2024 survey found that [35% of adults had activated it](https://www.ip.mpg.de/en/research/research-news/digital-identity-in-practice.html). The study points to a lack of occasions to use it. Four rules follow.

- The chip is on by default.
- Sign-in needs no reader.
- People use the PIN often enough to remember it, and a desk can reset it quickly.
- A real use exists on the day the first cards go out.

## The staged end to copies as proof

An institution may not accept a fact, a number, a document image, or a recording as proof once its stage begins. An institution that does so owns the whole loss.

An earlier draft ended the practice everywhere within one year of the first cards. States replace cards on a cycle of several years, so that deadline would have arrived before the cards. A deadline tied to the share of adults who hold a card fails the other way. Every state and every bank can wait for the others, and the date slips for decades.

The trigger is therefore availability, with a fixed backstop.

- **A stage begins in a state** once a free card can be had within a week in every county of that state. The oversight body measures this with test applicants; it does not take the state’s word.
- **The backstop** is a date in the statute, and the starting proposal is 36 months after the first cards. Every stage begins everywhere on that date.

| Stage | Begins in a state | Who it covers |
| --- | --- | --- |
| 1 | When the availability test is met | Federal payers: changes to where a payment or a refund goes. |
| 2 | Four months later | Banks: opening an account and recovering access. |
| 3 | Eight months later | Carriers, insurers, and every other institution that the statute names. |

These conditions keep the deadline from shutting people out.

- **A free card on request.** A state issues one early to anyone who asks. Nobody waits for a renewal date.
- **A staffed desk for an existing record.** A person with no card brings a physical ID. The desk applies the waiting period and sends notice to the owner, as the recovery rules require. A forged ID can deceive a clerk. The wait and the notice give the real owner time to object.
- **No desk path for a new bank account.** That needs the card. A person without one asks for the free card first.
- **An institution with no desk uses one.** An online bank sends the person to a post office or a partner branch.
- **The desk is a duty.** An institution could answer the liability rule by refusing everyone who has no card. The statute must require the desk path.
- **The recovery rules still apply.** A person who has lost a card follows them. The institution owns no loss for a recovery that met them.

The rule does not move a loss that the cardholder approved with their own card. [When the real cardholder is deceived](#when-the-real-cardholder-is-deceived) covers that case.

### A state that issues no chip card

Federal law cannot order a state to issue one; therefore, some state may still issue none on the backstop date. If banks then turned its residents away, regulators would extend the date, and the delay that the federal ID standard suffered would repeat.

Therefore, the backstop never forbids service; rather, it moves the loss.

- An institution may still serve a resident of that state who shows a physical ID in person. This is the one exception to the rule that a new bank account needs the card. The institution checks the ID against that state’s own records.
- A thief anywhere can pose as a resident of that state with a forged ID. The institution owns the loss, and the victim still has a false account to clear.
- The institution owns every loss on that account, and high-risk changes wait longer.
- The federal money that pays for chips goes only to states that issue them.

Residents of that state stay exposed, because their stolen records keep their value. The [federal enrollment option](#who-runs-what) closes the gap. It serves people an existing issuer cannot serve, and a resident of such a state is one of them. Its card must carry no field for citizenship or immigration status. A passport card fails that test twice: only a national may hold one, so showing it reveals citizenship. The liability rule covers the time before the federal option reaches a county.

### What an institution gets for complying

An institution that enforces the card, the wait, and the notice is safe from regulatory penalties for the fraud that still gets through. It is not safe from its customer. A shield against claims of unauthorized access would move losses from malware and coercion onto the person, which is the outcome [a signature is evidence](#a-signature-is-evidence) exists to prevent.

## Measure what a stolen record is worth

The headline measure of the pilot is the dossier test. Testers receive a complete stolen record for each test subject: name, birth date, Social Security number, address, account numbers, a scan of an ID, and a history of recent transactions. They try to open an account, redirect a payment, recover access, and deceive the subject. The pilot reports how many attempts succeed at services that follow the standard and at a comparison group that does not.

A security program usually reports how many attacks it blocked; this one reports what the stolen record was worth.

## What to build first

Begin with a trial using synthetic records, two independent issuing jurisdictions, and services operated by different organizations. Demonstrate sign-in, a change to a benefit destination on a certified reader, opening a bank account, a caregiver grant, and recovery after a move. Then test a medical claim and a bank transfer with the same lost-card scenario. Keep existing service channels available during evaluation.

Synthetic records test the protocol; however, they cannot test proofing, exceptions, or recovery, where people decide. A second phase must therefore use trained staff at real desks, where independent testers pose as applicants with forged, inconsistent, and missing documents.

| Test | Required result |
| --- | --- |
| One service replays a presentation at another. | The recipient and challenge checks fail. |
| Two services compare sign-in records. | No matching card serial, public key, status handle, or presentation ID links the visits. |
| The issuer goes offline. | Routine verification works within the approved freshness window. Network logs show no per-person callback. Stale evidence cannot authorize a high-risk change. |
| A fraudster has a full identity dossier and a genuine replacement ID. | No existing service binds a new high-risk key on that evidence alone. |
| A preparer edits the refund destination after approval. | The altered return fails verification. The original approval cannot be reused. |
| A caregiver’s grant expires during an open session. | The clinic checks again before the next protected action and refuses it. |
| Two residents are matched incorrectly. | Neither history merges automatically. Both residents can seek review and correction. |
| A resident lacks a phone, fixed address, or standard evidence. | A staffed path can reach a decision, explain a denial, and accept an appeal without requiring a new online account. |
| A compromised phone shows one payee and submits another. | The change waits. Notice reaches the person through a second channel, and the person cancels it. At a staffed desk, the certified reader shows the submitted terms. |
| A person enrolls a passkey that syncs through a cloud account as a backup. | The service refuses it. |
| A clerk issues a second card in a resident’s name. | The card appears in the public log, and the resident receives notice. A card missing from the log is refused. |
| Two institutions compare everything a card gave them at sign-in. | They find no value in common. |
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
| The owner transfers money between their accounts at two banks. | Each bank checks the signature for its account on the same transfer. Both record the same transfer ID. |
| A compromised sending bank claims the owner approved a transfer between the owner’s accounts, but the destination signature is missing or invalid. | The receiving bank refuses the transfer before crediting the account. |
| A compromised sending bank falsely claims the owner approved a payment to someone else. The receiving bank credits the payee and the owner disputes it. | Under [Option C](banking.md#who-checks-the-bank) the receiver can rely on the sender’s statement at payment time. The sender cannot produce a matching signed receipt and bears the loss. |
| A person presents a full identity dossier and no card to open a bank account. | The bank refuses. |
| A merchant charges above the cap in its grant. | The bank refuses the charge. |
| A hospital adds an entry with no visit behind it. | The entry is marked as written outside a visit. The patient receives notice. |
| An insurer receives a claim with no proof of a visit. | The insurer refuses the claim. |
| An issuer gives a card to an impostor. The victim files one claim. | The federal body issues a signed finding. Each affected service reverses the impostor’s actions. The issuer repays the body. |
| A wrongly moved phone number receives a recovery notice. | The owner still receives the notice through a second channel. The waiting period does not start on a phone notice alone. |
| A caller with a stolen record poses as the subject’s bank. | The subject’s phone shows that the call carries no signature from the bank. |
| A tester submits a recorded face and a scan of an ID to a remote identity check. | A service that follows the standard accepts neither as proof. |
| A person signs in once with the card, and a tester then tries a change by phone with personal facts. | The record is locked. The service refuses. |
| A person with a forged physical ID and no card asks a desk to change where a payment goes. | The desk applies the waiting period and sends notice. The owner objects, and nothing changes. |
| A service accepts a birth date and a Social Security number to reset access. | The service fails the standard. Once its stage has begun, it owns any loss. |
| A tester reads a participating bank’s customer table. | It holds public keys, receipts, and relationship identifiers. It holds no Social Security number in readable form. |
| A tester requests a debit using only stolen account details on each payment channel in the trial. | The paying bank refuses every attempt. Record any legacy route that skips the authorization check as a failure. |

Measure false acceptance and wrongful rejection separately. Report:

- recovery time
- failed applications
- appeal outcomes
- revocation delay
- the number of personal fields shared per operation

Compare assisted and digital channels. Set thresholds before expanding the trial and publish the results without individual activity records.

## Numbers the pilot must publish

A requirement without a number cannot fail; therefore, the trial publishes each value below before enrollment starts. The starting values are proposals for reviewers to challenge.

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
| Amount above which a change waits unless signed at a desk | Set in the trial |
| Backstop for the end to copies as proof | 36 months after the first cards |
| Time for a resident to obtain a free card, by county | Measured in the trial |
| Share of dossier-test attempts that succeed | Measured in the trial |
| Cost per card, recovery card, and certified reader | Measured in the trial |
| Share of participants with a certified reader within reach | Measured in the trial |

National adoption depends on decisions about:

- funding
- the statute and funding for the [remedy office](#who-answers-for-a-wrongful-issuance)
- retention limits
- lawful exceptions
- access for minors and estates
- independent review

A standard cannot settle those questions on its own. Participation should never become a requirement for anonymous or low-risk activities that have no legitimate identity requirement.

Voting is out of scope. Ballot secrecy and voter eligibility raise different problems, and this proposal offers no answer to them.

Age checks carry a specific risk. Laws that require age verification for websites could turn the card into a condition of reading the internet. The standard permits an age proof only as an unlinkable answer that creates no account. A service may not retain it. No rule in the standard may make the card the only acceptable proof of age.

## Open questions

The [front page](README.md#open-questions) lists the questions that block the core. These remain.

- How does a person watch the public log of issued cards when the log names nobody?
- Where does a person’s own ledger live? It must survive a house fire without becoming one large store worth stealing.
- How does a grant handle a bill whose amount varies, such as a utility bill or a hotel hold?
- Which stored facts can an institution drop today, and which need a rule change first?
- What does a person present who has no state card, such as a recent arrival or a visitor?
- What amount triggers the wait, and how long is it?
- Who approves a service that asks for a full legal identity, and how does a refused service appeal?
- Should a lost phone number return the same day, with notice and fast reversal?
- Does the grant use a strict token profile or a purpose-built format?
- Are the [proposed waits and delays](rollout.md#numbers-the-pilot-must-publish) the right length?
- A resident has lost every device and document, and the issuing agency is also the subject of a dispute. How does that resident recover access?
- Should a state office and an independent trustee be able to restore encrypted records together?
- What evidence would convince an independent reviewer that routine use cannot be tracked across services?

[Return to the front page](README.md)
