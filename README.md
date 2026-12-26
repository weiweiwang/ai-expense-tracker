# DingCents – AI Expense Tracker

DingCents connects Claude to your [Tally AI](https://tally.blynkai.app/) ledger from BlynkAI to track personal income and expenses. This plugin works with a single linked ledger. It cannot access bank accounts or transfer funds.

## Connect

[Connection guide and support](https://tally.blynkai.app/connect/)

You need a Tally AI ledger and a valid pairing code. Start the connection in Claude and check that the authorization page is on `api.incubator.blynkai.app`. Enter the single-use code on that page within two minutes. Never paste it into a chat. Review the read and write permissions before approving.

## Try it

- Show my five most recent expenses.
- Compare income and expenses last month, grouped by currency.
- Log a CNY 25 lunch expense today.
- Change that lunch to CNY 28.
- Delete only the lunch I just corrected.

For totals, Claude reads all matching pages with the same date filters and calculates income and expenses separately by currency. If a page is missing, the result is incomplete. If saving times out, check recent entries before retrying to avoid duplicates. Verify the selected entry before confirming a permanent deletion.

## Privacy and support

The remote MCP server uses OAuth. Claude can read full matching entries, including notes, tags, recognized text, ledger identifiers and attachment links. Even a request for a total can share the underlying entries. Disconnect in Claude to stop using the connection. Changes already made to the ledger persist. Contact [support](mailto:support@blynkai.app) to request revocation or deletion. Do not send receipts or codes by email.

[Privacy policy](https://tally.blynkai.app/privacy/) · [Terms](https://blynkai.app/dingdong/terms)
