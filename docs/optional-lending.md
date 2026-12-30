# Optional lending and the difference between cash and a claim

*This page moved out of the [banking case study](../banking.md). It describes a separate idea, and the identity standard does not depend on it.*

What if customers could lend small amounts of idle cash to a bank under terms they sign in advance? The bank could pool many such loans. The ledger would track each customer’s exposure separately, even when the bank uses the funds together.

## Two different balance sheets

A conventional [bank deposit](https://www.bankofengland.co.uk/paper/2021/new-forms-of-digital-money) is already a claim on the bank. When a bank makes a new loan, it can record a loan asset and a matching [deposit liability](https://www.federalreserve.gov/econres/notes/feds-notes/understanding-bank-deposit-growth-during-the-covid-19-pandemic-20220603.html) for the borrower. It does not need to debit a particular saver; therefore, requiring signatures for payments is compatible with that model.

The optional lending model starts with funds held separately for the owner and backed in full. The bank requests a loan from the owner. On acceptance, cash passes to the bank and the owner receives a claim for repayment. The ledger records that exchange. Real custody arrangements must establish who owns the underlying assets and keep them separate.

## An illustrative overnight loan

The owner signs a policy allowing one bank to borrow up to 70% of a $100,000 opening balance, provided $30,000 remains available immediately after the draw. The bank must pledge eligible collateral, pay at least 4.5% annual interest and repay within 24 hours. Assume no other activity.

| Account state | Spendable cash | Principal owed | Interest paid |
| --- | ---: | ---: | ---: |
| **Before the draw** | $100,000.00 | $0.00 | $0.00 |
| **Bank draws $70,000** | $30,000.00 | $70,000.00 | $0.00 |
| **After full repayment** | $100,008.63 | $0.00 | $8.63 |

Interest uses one day at 4.5% on a 365-day basis, rounded to cents. The last row includes the interest in spendable cash. The bank records a matching borrowing obligation when it receives the funds.

## What the owner can revoke

The owner can stop future draws and renewals; however, principal that is already borrowed remains due under the agreement. Early access requires a funded redemption mechanism. A missed payment leaves a claim outstanding and triggers the agreed default process.

The [FDIC’s discussion of repo sweeps](https://www.fdic.gov/sites/default/files/2024-03/fil09009.pdf#page=3) offers a precedent for securing overnight funding. Before a real pilot, establish collateral valuation, custody, priority on default, and loss allocation. A borrower can default, and the example assumes no deposit insurance.
