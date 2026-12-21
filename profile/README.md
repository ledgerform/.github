# Ledgerform

Ledgerform turns Solana wallet activity into records a UK bookkeeper can use.
It reads a client's wallets, values each movement in pounds, applies HMRC's
same-day, 30-day and Section 104 matching, and writes one draft journal per
event to Xero for review.

- Read-only. It uses public wallet addresses. No keys, no signing.
- Decodes Jupiter swaps, perps and recurring (DCA) orders by instruction,
  so funds parked in escrow or as collateral are not counted as disposals.
- Every run fails unless its ledger matches on-chain balances.
- Drafts only. The bookkeeper posts, not the software.

A free beta for a small number of UK practices starts in February 2027:
https://ledgerform.co.uk

Ledgerform is a trading name of JonAdamLabs Ltd, registered in England and
Wales, company number 17643901. Records for review, not tax advice.
