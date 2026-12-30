# Who can unlock a lifetime of health records?

[Securing identity in the United States](README.md) · Healthcare case study · [Banking case study](banking.md) · [Telecom case study](telecom.md)

A patient has an MRI on Monday, loses a wallet on Tuesday, and receives the radiologist’s report on Wednesday. The insurer needs enough information to process the claim, and the patient needs the new report and ten years of prior records. Meanwhile, a thief has the original card, and a state office can issue a replacement.

**Which of those people should be able to read the ten years of records?**

The starting point is a patient-controlled longitudinal record. People should be able to gather signed records from multiple providers and hold them in encrypted storage. They should choose which portions to share. A patient should be able to change insurers without giving the new insurer a permanent key to that history.

The [model](README.md) splits this study in two: the two records and the visit grant are short-term, whereas the encrypted archive and its recovery shares are research.

## Two records and the visit

A hospital keeps its own record. Its notes, coding, and insurance disposition live there, signed by the hospital. The patient cannot block or erase them. The patient keeps a separate record, and nothing enters it unless the patient was there or agreed.

- **Check-in opens a window.** The patient signs a visit grant with the card. It names the care team, the orders placed that day, their results, and a number of days. A lab result that arrives three days later is covered.
- **An entry outside any visit stands out.** It is marked as written outside a visit, and the patient receives notice. It stays visible as pending to the next clinician. The patient can dispute it; however, the dispute attaches to the record and erases nothing.
- **The insurer checks.** It refuses a claim that carries no proof of the visit. That stops a bill for a patient who was never there. It does not show that each billed service took place. A laboratory that never meets the patient bills under the order that the grant names.
- **Emergencies are a named exception.** A clinician can treat a patient who has no card. The entry is flagged, and the patient receives notice afterward.

## A separate disclosure for each purpose

| Recipient | What the recipient gets | What stays outside that permission |
| --- | --- | --- |
| Patient | A private archive of signed reports, images, and corrections | Authority to alter a clinician’s original signed observation |
| Insurer processing the MRI | A claim containing required fields and relevant supporting evidence | A standing search across unrelated encounters or future records |
| Consulting physician | A time-limited view of the selected study, report, and relevant history | Access to other providers’ records beyond the approved scope |
| Emergency team | An optional, separately protected summary with a source and last-updated time | The patient’s archive key and the ability to recover the patient’s identity |
| Government recovery office | Evidence needed to participate in recovery and a receipt for that event | A list of treating providers, the clinical record, or the power to sign as the patient |

If a payer needs more evidence, it should identify the claim, requested fields, and reason. The authorized source can release a narrow supplement. Where a verified answer of yes or no suffices, the underlying history stays with the source.

The decisive question is **which system creates the view**. If the insurer receives the full chart and its software hides most of the columns, a compromise can expose the chart. Instead, the patient’s device or the authorized provider creates a separate, minimal disclosure before transmission. The insurer can decrypt only that disclosure; however, it can still retain, misuse, or lose what it receives.

```mermaid
flowchart TD
    Study["MRI and signed report"] --> Report["Prepare the patient copy"]
    Study --> Claim["Select the required claim evidence"]
    Report --> Check{"Patient delivery key verified?"}
    Check -->|Yes| Patient["Encrypt for the patient"]
    Check -->|No| Hold["Hold the report for verification"]
    Claim --> Payer["Encrypt the claim for the insurer"]
```

*Figure 1. The practice can prepare a claim while delivery of the patient’s copy is on hold. Each release requires its own authorization.*

### The privacy boundary

The patient archive, the provider’s clinical record, and the insurer’s claim file are distinct. A clinician may need to keep the original record. The law may permit a payer to obtain information without a fresh patient signature. The design must record the actual basis for each disclosure. A legal obligation is one basis, and an independently authorized representative is another.

The archive’s encryption protects the patient’s copy, but it does nothing for the copies that providers, health information exchanges, and claims processors keep. A breach of those systems exposes what they hold, whatever keys the patient controls. The design narrows what each new recipient gets; it cannot recall what the health system already stores.

An insurer also accumulates claims, and each claim names a diagnosis and a procedure. Years of claims therefore describe a medical history without any chart. A minimal disclosure limits each claim, but only a retention limit shortens the history.

[HHS guidance on treatment and payment](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/disclosures-treatment-payment-health-care-operations/index.html) explains the minimum necessary rule for payment and the treatment exception. [Required transaction fields](https://www.hhs.gov/hipaa/for-professionals/faq/does-minimum-necessary-standard-conflict-with-hipaa-transaction-standards/index.html) have separate rules. [Maryland’s record retention statute](https://mgaleg.maryland.gov/2026RS/Statute_Web/ghg/4-403.pdf) illustrates why a patient’s decision to stop sharing cannot erase every provider copy.

## Signing, delivery and recovery

1. **Sign actions.** The account key that the card created for that provider approves an instruction. Retire a lost card’s key and bind a new one. Keep historical public keys, because they verify earlier signatures.
2. **Receive records.** Give the radiology practice an authenticated, relationship-specific public encryption key. It can deliver an encrypted report while the patient is offline. The practice signs the report separately so the patient can verify the source.
3. **Recover the archive.** Encrypt records with individual data keys, and protect those keys under a patient-controlled key hierarchy. At enrollment, establish a separate recovery path for the material that opens existing records. Include incoming records still encrypted to an older key. Test restoration of the encrypted index as well as the records themselves.

This follows the principle of [envelope encryption](https://docs.cloud.google.com/kms/docs/envelope-encryption). Replacing a signing credential alone recovers no encrypted history; rather, an encrypted backup is useful only if the recovery process can restore the keys that unlock it.

Three rules keep that structure sound over a lifetime.

- **Plan for algorithms to fail.** Health records stay sensitive for decades. An attacker can copy ciphertext today and wait. From the first day, use hybrid encryption for delivery keys and for the keys that wrap the archive. A hybrid pairs a post-quantum algorithm with a current one.
- **Rotate delivery keys.** A delivery key that never changes exposes every report sent to it. Replace it on a schedule. The practice deletes its delivery ciphertext once the patient’s archive confirms receipt.
- **Guard the ciphertext too.** The storage provider stops serving ciphertext to a card once it learns of the suspension. The patient reports a loss to the storage provider directly. A status update from the issuer may arrive a day later.

## A physical state-held token

The state could hold a person-specific physical token offline, in secure custody, ready to participate whenever the patient needs recovery. Its only function would be to contribute to the recovery of the archive’s keys. It would have no ordinary login, signing, record lookup, or independent decryption capability.

An illustrative policy uses [split knowledge](https://csrc.nist.gov/glossary/term/split_knowledge). Any two of three independent shares can authorize recovery of the protected key material. The daily card is separate from those shares, and the patient’s share can live on the [recovery card](recovery.md#a-recovery-floor-every-service-must-meet). The recovery process can restore access to old records. It cannot:

- restore signing keys
- authorize a new disclosure
- tell a clinic where to send the next report

| Available shares | Result |
| --- | --- |
| Patient’s separately stored backup and a chosen trustee | Recover without government involvement. |
| Patient’s backup and the state token | Recover if the trustee is unavailable. |
| Trustee and state token | Recover after the patient loses every device and backup. These two parties could also collude. |
| State token alone | No decryption, substitution of a recipient key, or impersonation. |

**The hardest decision is the third row.** If a patient must be cryptographically indispensable, require the patient’s backup plus either custodian. Losing that last patient-held secret can then make the private archive unrecoverable. Identity proofing cannot recreate a missing encryption key. A provider may be able to furnish another copy of a record it still holds.

The token has to remain serviceable over decades. Require:

- periodic recovery drills using test data
- replacement before hardware failure
- independent inventory checks
- revocation and renewal

A permanent, irrevocable token would eventually make a theft permanent too.

### Decisions the token forces

- **Where shares combine.** A share that anyone has seen stays useful until the root key changes. Combine shares only inside the patient’s new card or a certified reader, never on an office workstation. A threshold scheme is stronger. Each holder computes part of the result, and no share leaves its device.
- **When shares change.** Replace the root key and issue new shares after every recovery, every change of trustee and every move to another state. Otherwise a former trustee keeps a working share. After a move, the new state’s office takes over the state share. The old state destroys its token and records that it did.
- **Who may serve as trustee.** A relative may be an abuser. A company may close or suffer a breach. The patient needs a way to replace a trustee without that trustee’s consent.
- **What a court can order.** The trustee and the state token together form a legal path as well as a recovery path. State in advance which legal process suffices and whether the patient receives notice. Decide whether a patient may choose a trustee outside the state’s reach or decline the state share.
- **What the vault costs.** One token for each resident means millions of devices in each state. The inventory is also a list of residents who keep an archive. Compare that with shares wrapped under keys in a hardware security module. A module costs less; however, it also concentrates the risk, since one compromise touches every share it protects.

## Tuesday’s loss and Wednesday’s report

1. The patient reports the loss to the issuer and the archive’s storage provider. The patient also alerts the radiology practice through its staffed loss channel. The practice suspends the affected keys and sessions, holds delivery, and sends a receipt. Until the practice acknowledges the hold, a report could still go to the old key.
2. The replacement card generates fresh keys, and the recovery process binds the approved operation to that device. State-assisted recovery requires independent proofing, notice to established contacts, and a challenge period. A recovery officer cannot redirect the output to another device alone.
3. The patient restores access to the archive, verifies the inventory, and rotates compromised key material. If a thief could already read old ciphertext with stolen keys, changing a directory entry cannot reverse that exposure.
4. The practice independently verifies the new delivery key under its own recovery rules. It encrypts the signed report for that key and issues the claim disclosure separately. If it already sent the report to the old key, it can reissue the report from its retained copy.

A patient who kept the [recovery card](recovery.md#a-recovery-floor-every-service-must-meet) can bind a new delivery key after the short delay that the recovery card’s rules require. Without it, the longer waiting period applies. During the wait, the practice can show the report at a staffed desk or through the treating clinician. It sends nothing to a new key.

Emergency care must not wait for that procedure. A patient could prepare a separate, limited emergency summary in advance, with auditable access by authorized clinicians. It may be stale or absent. Providers still need [emergency access procedures](https://www.law.cornell.edu/cfr/text/45/164.312) for the information they maintain.

Decide who holds the key that opens the summary. A key that any licensed clinician can use is a key that any stolen clinician credential can use. Log each access and notify the patient.

## Children, incapacity and death

A child has a provisional identity and no card, so a parent or guardian opens each visit with their own. A parent or guardian also holds the patient’s share for a child’s archive. A custody order can change who holds it. When the young person gains independent rights, replace the root key and issue new shares to them. Name in advance who may recover an archive after the patient dies or loses capacity. Name the legal authority too. The state token must never serve as that authority by default.

## The public-key register

A person can share a public key safely for its intended function. A searchable directory would connect a person to every clinic. It could disclose the very information the system is trying to protect. A directory that can silently substitute keys could cause tomorrow’s report to go to an attacker.

**Publish institutional trust information.** A public directory can list recognized issuers, their public keys, the claims they may certify, and signed status updates.

**Exchange patient keys privately.** During enrollment, the practice verifies the patient’s credential and binds a new delivery key to its local record. It stores the verified binding, and different practices receive different keys. For referrals, the patient can supply an authenticated introduction scoped to the recipient. A public lookup by name, SSN, or phone number is unnecessary.

**Require evidence to change a binding.** The practice accepts a replacement only with proof from an existing authorized key or after the practice completes its own recovery process. A new state ID or a successful archive restoration alone is insufficient. Check freshness, reject a return to an obsolete version and alert the patient over a previously established channel. When the evidence conflicts, hold delivery and investigate.

**Detect conflicting histories.** Independent monitors can compare signed checkpoints without publishing a readable patient roster. The [IETF’s key transparency draft](https://datatracker.ietf.org/doc/html/draft-ietf-keytrans-architecture/) describes approaches to detecting inconsistent key histories. Detection complements checks before release; it does not replace them, since an alert tomorrow cannot recall a report delivered today.

The patient’s own device is the first monitor. The practice sends a signed receipt for every change to a binding. The device checks each receipt against the keys it holds.

## Tests before a pilot

- **Storage breach.** Copy the archive, backups, and infrastructure logs. Confirm that the copies reveal no usable private key, plaintext report, readable patient index, or diagnosis. Document what timing and size metadata remain visible.
- **Insurer breach.** Inspect the insurer’s stored data and keys. They must reveal only the claim disclosure and authorized supplements. That must hold after the tester removes every display restriction on the insurer’s side.
- **Directory compromise.** Substitute a recipient key and replay a previously valid binding. Neither attempt may redirect a new report.
- **Loss and restoration.** Destroy a test card and disconnect one recovery participant. Restore ten years of sample records using an allowed combination of shares. Verify that restoration alone leaves the clinic’s delivery key unchanged. Verify historical signatures and test a report addressed to the retired key.
- **Emergency access.** Make the card and recovery office unavailable. Verify what a clinician can retrieve, what the system logs, and what remains inaccessible.
- **Former trustee.** Replace a trustee, and then present the old trustee’s share with the state token. Recovery must fail.
- **Suspended card.** Suspend a test card, and then use it to request archive ciphertext. The storage provider must refuse.
- **Coming of age.** Transfer a child’s archive to the young person. Confirm that the parent’s shares no longer work.
- **Outside a visit.** Add an entry with no visit behind it. It must be marked as written outside a visit, and the patient must receive notice.
- **Phantom claim.** Submit a claim with no proof of a visit. The insurer must refuse it.
- **Custodian compromise.** Confirm that the state token by itself can neither read the archive nor register a new key. Explicitly test and document what the selected recovery quorum can do without the patient.

[Return to the national proposal](README.md#case-studies) · [Compare banking recovery](banking.md#replacing-a-lost-card-without-closing-the-account)
