# Who can unlock a lifetime of health records?

[Securing identity in the United States](README.md) · Healthcare case study · [Banking case study](banking.md)

A patient has an MRI on Monday, loses a wallet on Tuesday and receives the radiologist’s report on Wednesday. The insurer needs enough information to process the claim. The patient needs the new report and ten years of prior records. A thief has the original card. A state office can issue a replacement.

**Which of those people should be able to read the ten years of records?**

The starting point is a patient-controlled longitudinal record. People should be able to gather signed records from multiple providers, hold them in encrypted storage and decide which portions to share. A patient should be able to change insurers without giving the new insurer a permanent key to that history.

## A separate disclosure for each purpose

| Recipient | What the recipient gets | What stays outside that permission |
| --- | --- | --- |
| Patient | A private archive of signed reports, images and corrections | Authority to alter a clinician’s original signed observation |
| Insurer processing the MRI | A claim containing required fields and relevant supporting evidence | A standing search across unrelated encounters or future records |
| Consulting physician | A time-limited view of the selected study, report and relevant history | Access to other providers’ records beyond the approved scope |
| Emergency team | An optional, separately protected summary with a source and last-updated time | The patient’s archive key and the ability to recover the patient’s identity |
| Government recovery office | Evidence needed to participate in recovery and a receipt for that event | A list of treating providers, the clinical record or the power to sign as the patient |

If a payer needs more evidence, it should identify the claim, requested fields and reason. The authorized source can release a narrow supplement. Where a verified yes-or-no statement suffices, the underlying history stays with the source.

The decisive question is **where the view is created**. If the insurer receives the full chart and its software hides most of the columns, a compromise can expose the chart. Instead, the patient’s device or the authorized provider creates a separate, minimal disclosure before transmission. The insurer can decrypt only that disclosure. It can still retain, misuse or lose what it receives.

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

The patient archive, the provider’s clinical record and the insurer’s claim file are distinct. A clinician may need to keep the original record. A payer may be permitted to obtain information without a fresh patient signature. The design must record the actual basis for each disclosure, including legal obligations and independently authorized representation.

[HHS guidance on treatment and payment](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/disclosures-treatment-payment-health-care-operations/index.html) explains the minimum necessary rule for payment and the treatment exception. [Required transaction fields](https://www.hhs.gov/hipaa/for-professionals/faq/does-minimum-necessary-standard-conflict-with-hipaa-transaction-standards/index.html) have separate rules. [Maryland’s record retention statute](https://mgaleg.maryland.gov/2026RS/Statute_Web/ghg/4-403.pdf) illustrates why a patient’s decision to stop sharing cannot erase every provider copy.

## Signing, delivery and recovery

1. **Sign actions.** A service-specific signing key approves an instruction. Retire a lost card’s signing keys and enroll new ones. Keep historical public keys to verify earlier signatures.
2. **Receive records.** Give the radiology practice an authenticated, relationship-specific public encryption key. It can deliver an encrypted report while the patient is offline. The practice signs the report separately so the patient can verify the source.
3. **Recover the archive.** Encrypt records with individual data keys. Protect those keys under a patient-controlled key hierarchy. At enrollment, establish a separate recovery path for the material needed to open existing records, including incoming records still encrypted to an older key. Test restoration of the encrypted index as well as the records themselves.

This follows the principle of [envelope encryption](https://docs.cloud.google.com/kms/docs/envelope-encryption). Replacing a signing credential alone recovers no encrypted history. An encrypted backup is useful only if the recovery process can restore the keys that unlock it.

## A physical state-held token

The state could hold a person-specific physical token offline, in secure custody, ready to participate whenever recovery is needed. Its only function would be to contribute to the recovery of the archive’s keys. It would have no ordinary login, signing, record lookup or independent decryption capability.

An illustrative policy uses [split knowledge](https://csrc.nist.gov/glossary/term/split_knowledge). Any two of three independent shares can authorize recovery of the protected key material. The daily card is separate from those shares. The recovery process can restore access to old records. It cannot restore signing keys, authorize a new disclosure or tell a clinic where to send the next report.

| Available shares | Result |
| --- | --- |
| Patient’s separately stored backup and a chosen trustee | Recover without government involvement. |
| Patient’s backup and the state token | Recover if the trustee is unavailable. |
| Trustee and state token | Recover after the patient loses every device and backup. These two parties could also collude. |
| State token alone | No decryption, substitution of a recipient key or impersonation. |

**The hardest decision is the third row.** If a patient must be cryptographically indispensable, require the patient’s backup plus either custodian. Losing that last patient-held secret can then make the private archive unrecoverable. Identity proofing cannot recreate a missing encryption key. A provider may be able to furnish another copy of a record it still holds.

The token has to remain serviceable over decades. Require periodic recovery drills using test data, replacement before hardware failure, independent inventory checks, revocation and renewal. A permanent, irrevocable token would eventually make a theft permanent too.

## Tuesday’s loss and Wednesday’s report

1. The patient reports the loss to the issuer and alerts the radiology practice through its staffed loss channel. The practice suspends the affected keys and sessions, holds delivery and sends a receipt. Until the practice acknowledges the hold, a report could still go to the old key.
2. The replacement card generates fresh keys. The recovery process binds the approved operation to that device. State-assisted recovery requires independent proofing, notice to established contacts and a challenge period. A recovery officer cannot redirect the output to another device alone.
3. The patient restores access to the archive, verifies the inventory and rotates compromised key material. If a thief could already read old ciphertext with stolen keys, changing a directory entry cannot reverse that exposure.
4. The practice independently verifies the new delivery key under its own recovery rules. It encrypts the signed report for that key and issues the claim disclosure separately. If it already sent the report to the old key, it can reissue the report from its retained copy.

Emergency care must not wait for that procedure. A patient could prepare a separate, limited emergency summary in advance, with auditable access by authorized clinicians. It may be stale or absent. Providers still need [emergency access procedures](https://www.law.cornell.edu/cfr/text/45/164.312) for the information they maintain.

## The public-key register

A public key can be shared safely for its intended function. A searchable directory that connects a person to every clinic could disclose the very information the system is trying to protect. A directory that can silently substitute keys could cause tomorrow’s report to go to an attacker.

**Publish institutional trust information.** A public directory can list recognized issuers, their public keys, the claims they may certify and signed status updates.

**Exchange patient keys privately.** During enrollment, the practice verifies the patient’s credential and binds a new delivery key to its local record. It stores the verified binding. Different practices receive different keys. For referrals, the patient can supply an authenticated introduction scoped to the recipient. A public lookup by name, SSN or phone number is unnecessary.

**Require evidence to change a binding.** The practice accepts a replacement only with proof from an existing authorized key or after the practice completes its own recovery process. A new state ID or a successful archive restoration alone is insufficient. Check freshness, reject a return to an obsolete version and alert the patient over a previously established channel. When the evidence conflicts, hold delivery and investigate.

**Detect conflicting histories.** Independent monitors can compare signed checkpoints without publishing a readable patient roster. The [IETF’s key transparency draft](https://datatracker.ietf.org/doc/html/draft-ietf-keytrans-architecture/) describes approaches to detecting inconsistent key histories. Detection complements checks before release. An alert tomorrow cannot recall a report delivered today.

## Tests before a pilot

- **Storage breach.** Copy the archive, backups and infrastructure logs. Confirm that the copies reveal no usable private key, plaintext report, readable patient index or diagnosis. Document what timing and size metadata remain visible.
- **Insurer breach.** Inspect the insurer’s stored data and keys. They must reveal only the claim disclosure and authorized supplements, even if every insurer-side display restriction is removed.
- **Directory compromise.** Substitute a recipient key and replay a previously valid binding. Neither attempt may redirect a new report.
- **Loss and restoration.** Destroy a test card, disconnect one recovery participant and restore ten years of sample records using an allowed combination of shares. Verify that restoration alone leaves the clinic’s delivery key unchanged. Verify historical signatures and test a report addressed to the retired key.
- **Emergency access.** With the card and recovery office unavailable, verify what a clinician can retrieve, what is logged and what remains inaccessible.
- **Custodian compromise.** Confirm that the state token by itself can neither read the archive nor register a new key. Explicitly test and document what the selected recovery quorum can do without the patient.

[Return to the national proposal](README.md#healthcare-case-study) · [Compare banking recovery](banking.md#replacing-a-lost-card-without-closing-the-account)
