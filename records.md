# Records, grants and checks

[Return to the front page](README.md)

These are the companion layers, and the card ships without them. Each needs its own standard and its own industry, and each builds on the keys the card provides. The [front page](README.md#three-layers) explains the split.

## Two ledgers

Each relationship has two signed records.

- **The institution’s record** belongs to the institution. A hospital’s notes, coding, and insurance disposition live there, and the person cannot block or erase them.
- **The person’s record** belongs to the person. An entry from the institution enters it only when the entry resolves.

Each entry is signed by its author; nobody writes as someone else. Anything that spends the person’s authority needs the person’s key. Moving money out, disclosing a record, changing a destination, and adding a delegate all qualify.

## Resolution

An entry from the other side resolves in one of four ways.

1. **A session.** The entry matches a visit or a transaction that the person opened.
2. **A grant.** The entry matches a standing grant that the person signed.
3. **Acceptance.** The person accepts the entry afterward.
4. **A named exception.** Emergency care, a court order, and an error correction are examples. The entry is flagged, the person receives notice, and the person can contest it.

An unresolved entry sits beside the person’s record, marked as pending. It never vanishes, and it never becomes true by waiting.

| Kind of entry | If nobody resolves it |
| --- | --- |
| Money leaving the person | Refused. The charge does not post. |
| Clinical information | It stays visible as pending to the next clinician. |
| A disclosure about the person to a third party | Refused without the person’s signature or a recorded legal basis. |

## Both ends check

The sending institution checks the person’s authorization before acting. What the other institution can verify depends on the keys it holds.

- For voluntary spending, a bank requires a signed payment or a signed grant covering the delegate’s request.
- A carrier requires the person’s signature before it releases a number.
- An insurer requires the person’s signature or a legal basis to accept a record. The insurer records who asserted that basis.

When a person moves money between their own accounts at two banks, they sign the same transfer twice. Each bank verifies the person’s signature with the public key it holds for that account. The person also signs at both ends when moving an account to a new bank or a number to a new carrier.

Under [Option C](chip.md#how-a-receiver-checks-a-signer), a payment to someone else works differently: the receiving bank relies on the sending bank’s statement. In a dispute, the sending bank must produce a matching signed receipt or bear the loss.

Four limits apply.

- **Inside one institution.** An entry there crosses no boundary. Only an audit or the person’s own ledger catches a false one.
- **Both ends compromised.** The person’s ledger is the only check left.
- **A payment to someone else.** The payment can go through on a false statement. A dispute can expose it afterward.
- **A second card.** An issuer that certifies another card in a person’s name could open a new account as that person. Therefore, each institution keeps the key it first saw, and a new card introduces its key under the renewal rules. The public log shows every card issued in a person’s name.

## Grants and lanes

- **The grant is the root.** The person signs it once. It names the recipient, the kind of entry, a cap, a cadence, and an end date. Both ledgers keep it.
- **The lane is what the grant allows.** A streaming service can create one kind of entry: a charge to itself within the cap. An entry inside the lane resolves at once, whereas an entry outside it is refused.
- **Tokens are short-lived.** The person’s bank issues them under the grant. Each token names its grant and is bound to the recipient’s key. The bank checks the active grant and the recipient’s signed request. A copied token alone cannot authorize a payment.
- **The bank counts.** A token can carry an end date. It cannot carry a running total.
- **Expiry is the default.** A lapsed grant refuses every charge. The person gets one renewal prompt, not an alert for each charge. A lapse can also stop a payment the person wanted, such as an insurance premium. The prompt therefore goes out well before the end date.

## Visits

At check-in the person signs an encounter grant. It names the care team, the orders placed that day, their results, and a number of days. A lab result that arrives later resolves under that grant. An entry that traces to no grant is marked as written outside a visit.

An insurer refuses a claim that carries no proof of the visit. Medicaid already [requires electronic visit verification](https://www.medicaid.gov/medicaid/home-community-based-services/home-community-based-services-guidance-additional-resources/electronic-visit-verification) for home care. That proof shows the patient was present; however, it does not show that each billed service took place.

[Return to the front page](README.md)
