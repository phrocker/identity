# Propose a case study

[Securing identity in the United States](README.md) · [Healthcare](healthcare.md) · [Banking](banking.md) · [Telecom](telecom.md)

A case study earns a place when it tests a property that the existing ones leave untested. Three exist so far.

| Study | Property it tests |
| --- | --- |
| [Healthcare](healthcare.md) | Encrypted records must outlive a lost card without giving any custodian the power to read them. |
| [Banking](banking.md#who-checks-the-bank) | Which transfers can a second bank stop if the paying bank lies about approval? Which require a dispute? |
| [Telecom](telecom.md) | The channel that carries recovery notices must not become a way to recover. |

## Five questions every study answers

1. **Who holds which key?** Name each party and the purpose of each key.
2. **What survives a lost card?** Say what keeps working, what pauses, and for how long.
3. **What can a compromised institution do?** Give the attacker control of each institution in turn.
4. **What does a breach reveal?** List what each party stores and what a copy of it exposes.
5. **What does the person without a phone do?** Follow that person through every step.

## Parts every study includes

- **A scenario with a loss in it.** Start from a lost card, a stolen phone, or a breached institution.
- **A separation table.** Show what each party gets and what stays outside that permission.
- **The limit.** State plainly what the design cannot prevent.
- **Tests with required results.** Each test names an attempt and the result that must follow.
- **Numbers.** Mark every delay, limit, or period as a proposal for reviewers to challenge.
- **Sources.** Link each factual claim and check that each link supports it.

## What a study must never do

- Create a list of residents, their relationships, or their activity.
- Treat knowledge of personal facts as authority to act.
- Let one institution rebind a person alone.
- Make the card a condition of an anonymous or low-risk activity.

## Open candidates

| Candidate | Property it would test |
| --- | --- |
| Public benefits at scale | Whether a person with no phone, no fixed address and few documents gets a decision at a staffed desk. |
| Credit and new accounts | Whether the proposal protects a person at an institution where that person never enrolled. |
| Age verification | Whether a service can check age without linking visits, and which part of that proof remains unproven. |
| Software agents | Whether a grant can bound software that acts at machine speed with nobody watching a display. |

Voting is out of scope. Ballot secrecy and voter eligibility raise different problems, and this proposal offers no answer to them.

## How to submit

1. Add one page at the top level of the repository, named for the industry.
2. Answer the five questions in a table at the end of the page.
3. Link the page from the case studies line on the front page and add a row to the table there.
4. Open a pull request. Reviewers attack the page in rounds until one round finds nothing new.
