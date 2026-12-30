# Who controls your phone number?

[Securing identity in the United States](README.md) · [Healthcare case study](healthcare.md) · [Banking case study](banking.md) · Telecom case study

A phone number is the most common recovery channel in the country. A password reset, a bank alert, and a clinic reminder all go to whoever holds the number tonight. A store employee, a support agent, or a transfer request from another carrier can move it.

**Should holding a phone number ever prove who you are?**

The proposal answers no: a number is an address. This case study tests two things. Can a carrier protect a line as carefully as a bank protects an account? Does the rest of the proposal still work on the day that protection fails?

## One number, three jobs

| Job | What the number does | What it must never do |
| --- | --- | --- |
| Reach a person | Carries calls, texts, and notices. | Approve an action. |
| Identify a line | Tells the carrier which service to route and bill. | Identify the person to any other service. |
| Recover an account | Today it receives a code that opens the account. | Under the standard it does nothing. Recovery follows the [recovery floor](recovery.md#a-recovery-floor-every-service-must-meet). |

[NIST restricts](https://pages.nist.gov/800-63-4/sp800-63b.html#restricted) codes sent over the phone network. No other authenticator carries that label. A service that follows this proposal sends notices to a number; however, it accepts no proof from one. Caller ID is no proof either, because a caller can fake it.

## Protect the line at the carrier

A line is a relationship like any other. When a subscriber enrolls, the carrier stores a public key for that line. Every action that moves the line needs a signature from that key.

| Action | What the carrier requires | What stays separate |
| --- | --- | --- |
| Replace a SIM or move the line to a new phone | A signature from the line’s key that names the new SIM. | A new SIM cannot approve its own activation. |
| Transfer the number to another carrier | A signed authorization that names the number, the new carrier, and an expiry. | The new carrier cannot create that authorization. |
| Forward calls or reset the voicemail PIN | A signature from the line’s key. | A support agent cannot set either one from personal details. |
| Change the account holder | Signatures from the line’s key and the account holder’s key. | Paying the bill gives no power to move the number. |
| Suspend a stolen phone | Any enrolled key, the recovery card, or a staffed store. | Suspension stops service. It moves nothing. A suspended line must still reach emergency services. |

Call forwarding and voicemail belong in that table. Each one redirects what the number receives without touching the SIM.

[FCC rules](https://www.federalregister.gov/documents/2023/12/08/2023-26338/protecting-consumers-from-sim-swap-and-port-out-fraud) already require a carrier to authenticate a customer securely before a SIM change or a transfer. The carrier must also notify the customer at once, and carriers had to comply by December 17, 2026. The rules leave the method to each carrier; a card signature is a method that a store employee cannot override.

```mermaid
flowchart TD
    Req["Request to move a line"] --> Sig{"Signed by the line's key?"}
    Sig -->|Yes| Move["Move the line and notify the subscriber"]
    Sig -->|No| Rec{"Which recovery path?"}
    Rec -->|Recovery card| Short["Temporary line now, original number after the short delay"]
    Rec -->|Replacement ID at a staffed store| Long["Temporary line now, original number after the waiting period"]
    Rec -->|Personal details only| Refuse["Refuse and record the attempt"]
```

*Figure 1. A signed request moves the line at once. Every other path separates working service from control of the original number.*

A thief who holds the card and its PIN can sign a move. The carrier reverses that move when the owner reports the card lost.

## Losing the phone and the wallet together

Today a store can hand a replacement SIM to a person with a photo ID in minutes. That speed is the weakness. Under the standard the honest customer waits for the original number. A temporary line makes the wait tolerable.

1. **Suspend.** The owner suspends the line with the recovery card or at a staffed store. A stolen phone stops receiving calls and texts.
2. **Restore service the same day.** The store checks the replacement credential and opens a temporary line with a new number. The owner can place calls and reach emergency services. Calls to the original number go to voicemail, and the owner hears them after recovery.
3. **Return the original number.** With the recovery card, the number returns after the short published delay; with no card, the waiting period applies. The carrier sends notice by mail and email. The issuer supplies the new card, and the carrier checks it and applies its own wait.
4. **Mark the line.** For a published period the carrier records that the line changed recently.

A person without the original number misses calls from an employer, a school, or a clinic. The pilot must count those hours and report them.

## When the carrier fails anyway

A bribed employee or a breached provisioning system can still move a line. When you [transfer money between your own accounts at two banks](banking.md#who-checks-the-bank), each bank checks your signature for its account. A SIM change inside one carrier has no second institution to check it. The pilot cannot make a wrongful move impossible; however, it can make one loud, short, and nearly worthless.

- **Loud.** The provisioning system records the signed proof for every move. A move with no proof alerts an auditor outside the retail and support chain. The subscriber receives notice through a channel that is not the phone.
- **Short.** The carrier reverses a move with no proof within a published time. For a transfer, the number portability administrator keeps the signed authorization. A transfer without one goes back.
- **Nearly worthless.** The attacker reads texts and answers calls until the reversal. That is a privacy harm. It also helps the attacker deceive the victim’s family and colleagues. It opens no account at a service that follows the standard.

A text can also be read inside the signaling network without any move. The same rule covers that case: a number proves nothing.

Services that still send codes stay exposed. Such a service can ask the carrier whether a line changed recently before it trusts a code; however, that question tells the carrier which services a person uses. The lasting fix is to stop sending codes.

## Notices that a hijacked number cannot swallow

The recovery floor depends on notice. A notice sent only to a phone number reaches the attacker during the one week that matters.

- **Use two kinds of channel.** One of them is not a phone number. Postal mail and an inbox that the person reads with the card qualify. Email is a weak second channel, because many mailboxes can be recovered through the same phone number. A high-risk change uses mail or the card inbox. A waiting period starts only when both notices have gone out.
- **Mail the old address.** A postal notice goes to the address on record before any recent change.
- **Say little.** A text names the service and asks the person to read the notice with the card. It carries no account detail.
- **Inform only.** A reply from a phone can place a hold, as a caller with personal details can. It cannot approve a change or end a recovery request.
- **Check for a new holder.** Carriers reassign disconnected numbers. The FCC’s [Reassigned Numbers Database](https://www.fcc.gov/reassigned-numbers-database) lets a sender check for that. A service checks it before sending, and the person confirms the number with the card on a schedule.

## The person who pays and the person who calls

One account often covers several people. A parent, a partner, or an employer may pay the bill.

- **Personal lines on a shared plan.** The line’s key belongs to the adult who uses the line, whereas the account holder’s key controls billing. The account holder can stop paying after notice, but cannot move the number, forward its calls, or read its records. The bill shows totals for that line and no call details.
- **Leaving a plan.** An adult can take a number to a new account without the account holder’s consent. A person leaving an abusive partner depends on that. Money owed on the old account stays with the old account.
- **Children.** A parent or guardian holds the key for a child’s line. The handover follows the rules for [authority over a lifetime](recovery.md#how-authority-changes-over-a-lifetime).
- **Employer lines.** The number belongs to the employer and stays when the employee leaves. An employee should never register it as a personal contact.

## Lines without a name

A prepaid line needs no identity; however, the subscriber can still bind a card key to it. The carrier learns that the same card returned, but it learns no name.

Recovery differs, because an anonymous line has no identity for a store to check. The recovery card can restore it; with no card, the number is gone, and the carrier says so at purchase.

## What the carrier learns

Carriers already hold location and call records, and enrollment under the standard must not add to that.

- A line’s key reveals no other service that the person uses.
- The carrier’s request certificate limits the claims it may ask for. A prepaid sale justifies none.
- A subscriber can ask the carrier for a signed statement that a line has had no SIM change or transfer since a stated date. The subscriber presents it when adding the number as a contact somewhere. The carrier does not learn where.

## Tests before a pilot

- **Store override.** Present a full identity dossier and a photo ID with no key. The store refuses to move the line and offers a temporary one.
- **Bribed insider.** Move a line in the provisioning system with no signed proof. The outside auditor receives an alert within the published time, and the carrier reverses the move. No test service that follows the standard opens an account.
- **Forged transfer.** Have a second carrier request a transfer with no signed authorization. The first carrier refuses.
- **Side doors.** Ask phone support to forward calls and reset the voicemail PIN using personal details. Both requests fail.
- **Swallowed notice.** Move a number wrongly, and then start a recovery at another service. The owner still receives notice through the second channel.
- **Fire victim.** Start with no phone and no card. Confirm a temporary line the same day, and confirm that the original number returns after the waiting period. Report the hours without inbound calls.
- **Shared plan.** Have the account holder try to move an adult’s line and read its records. Both attempts fail, and the adult then moves the line to a new account.
- **Reassigned number.** Disconnect a line and assign the number to a new subscriber. The test service detects the change and sends nothing to the new holder.
- **Anonymous line.** Bind a key to a prepaid line and destroy the card. A request to recover the number with a photo ID fails.
- **Legacy codes.** List the test services that still accept a texted code after a line change. Publish the list.

## The five questions

| Question | Answer in this study |
| --- | --- |
| Who holds which key? | The line’s user holds the line key. The account holder holds a billing key. The carrier holds neither. |
| What survives a lost card? | Service, through a temporary line. The original number returns after the delay or the waiting period. |
| What can a compromised institution do? | Move a line until the audit catches it. It cannot open an account at a service that follows the standard. |
| What does a breach reveal? | What carriers hold today. A line key adds no link to other services. |
| What does the person without a phone do? | Nothing changes. The card works without one, and no service may require a number. Notices arrive by mail and in the card inbox. |

[Return to the national proposal](README.md#case-studies) · [Propose another case study](case-study-template.md)
