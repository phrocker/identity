# Everyday uses

[Securing identity in the United States](README.md) · [The chip](chip.md) · Everyday uses · [Recovery](recovery.md) · [Rollout and pilot](rollout.md)

Worked examples of the [model](README.md) in ordinary situations.

## Filing a tax return

A tax preparer has enough information to complete a return. That access should never become a standing right to submit future returns or change where a refund goes.

The [IRS Identity Protection PIN](https://www.irs.gov/identity-theft-fraud-scams/get-an-identity-protection-pin) is an existing safeguard. In the proposed model, the taxpayer grants the preparer access to draft one return. Before filing, the taxpayer reviews:

- the tax year
- the filing status
- the amount owed or expected refund
- the destination

The card signs the complete return’s digital fingerprint and those terms. The preparer submits it under their own credential.

Changing one digit in the refund destination invalidates the approval; therefore, an amendment needs a new authorization. A refund sent to a destination the agency has not used before is a high-value action. It waits and sends notice unless the taxpayer signs it at a staffed desk. The taxpayer receives a receipt identifying the exact version accepted. Joint filings and legally authorized representatives follow their own approval rules.

## Redirecting public benefits

The [Social Security Administration](https://www.ssa.gov/manage-benefits/update-direct-deposit) describes several ways to update direct deposit, including through a bank. In a pilot, any participating channel could prepare the change. The beneficiary or recognized representative approves the exact new destination under the program’s rules. A change of destination is a high-value action. It waits and sends notice unless the person signs it at a staffed desk. The record locks the first time its owner uses the card with the payer, and the payer then refuses any change that arrives without the card.

If the request fails, preserve the existing destination unless separate fraud procedures require a hold. Give the person a case number and a way to contest the decision. A disputed change of address should never silently terminate eligibility.

## Getting medical care and acting for someone else

An insurer processing an MRI claim receives the required claim fields and supporting evidence. The patient or authorized provider prepares that disclosure before sending it. If the insurer receives an entire chart and hides most of it on screen, a breach can still expose the chart. The [healthcare case study](healthcare.md) follows a patient who loses their card between the scan and the report.

Consider an adult who asks a sibling to help schedule appointments. The sibling signs in with their own credential. The grant permits scheduling at one clinic for 60 days; however, it excludes clinical notes, treatment decisions, and further delegation. The clinic records who acted and for whom.

If the patient later loses capacity, a different rule may apply. [HHS guidance on personal representatives](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/personal-representatives/index.html) ties the scope of representation to authority under applicable law. The provider must verify that authority and its limits independently. It must also support applicable emergency procedures when a patient cannot present a card.

The same distinction matters for clinicians. A physician can retain an active state license after leaving a hospital. The hospital must revoke local access when employment or privileges end. Presenting a valid license again cannot restore access to charts.

## Changing a phone, starting a job and enrolling a child

| Situation | Minimum evidence or approval | What stays separate |
| --- | --- | --- |
| A carrier receives a SIM replacement or number transfer request | Proof from a previously enrolled key bound to the line and requested change, or independent recovery. | The newly activated number cannot vouch for the recovery that activated it. See the [telecom case study](telecom.md). |
| A new employee joins an organization | Verified qualifications and the evidence required for onboarding. | Payroll routing, benefits enrollment, and production access each need their own approval. |
| A parent designates a school pickup contact | A school-verified relationship plus a grant naming the child, contact, and dates. | Pickup authority gives no right to grades, health information, or custody changes. |
| A resident proves age, at a later stage | A signed yes-or-no answer for the required threshold, where accepted. | No birth date, home address, or persistent account is needed for that check. |
| An AI assistant compares insurance quotes | A time-limited grant to send approved fields to named recipients. | Buying a policy or canceling existing coverage requires fresh authority. |

## A common format for permission

People should be able to recognize the same basic choices in a school office, a clinic or a government portal. This example shows the scope a person reviews; it omits the cryptographic encoding.

```yaml
grant_id: scheduling-42
version: 1
grantor: patient-local-17
delegate: caregiver-key-8
audience: clinic-6
resource: appointments
actions: [list, schedule, reschedule]
valid_from: 2027-01-01T00:00:00Z
expires_at: 2027-03-02T00:00:00Z
allow_redelegation: false
on_grantor_card_loss: suspend
on_delegate_card_loss: suspend
```

The clinic denies unlisted operations. The clinic verifies:

- the grantor’s authority
- the delegate’s key
- the intended service
- the requested action
- the current grant status

Revocation blocks future use; however, it cannot erase information already disclosed.

Separate keys create an addressing problem. The patient cannot know which key the caregiver will use at the clinic before the caregiver has one. A grant therefore starts with an introduction.

1. The caregiver enrolls with the clinic or presents an invitation code from the patient.
2. The clinic shows the patient the caregiver's verified name.
3. The patient signs the grant to the caregiver's key at that clinic.

The grant states what happens when either person loses a card. In this example both events suspend it until the affected person recovers.

The person should be able to see **who can do what, when they last did it and how to stop it**. A personal dashboard can assemble receipts directly from services. Its operator should have no power to grant permissions or recover accounts. Synchronizing that history must be optional because a single list of a person’s relationships is itself sensitive.

[Return to the front page](README.md)
