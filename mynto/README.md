# Mynto for Claude

Mynto is accounting for Norwegian limited companies (AS) and sole proprietorships (ENK). This plugin connects Claude to Mynto and teaches Claude how Norwegian bookkeeping deadlines work: the VAT return (MVA-melding), the monthly payroll report (a-melding), invoices and year-end.

## What it does

- **Connector:** adds Mynto's MCP server (`https://api.dashboard.mynto.no/mcp`). You sign in with your Mynto account. Two tools work before you sign in: company lookup in the Brønnøysund registry and search in Mynto's knowledge base of Norwegian tax and accounting rules.
- **Skills:** `kom-i-gang` (deadlines and company lookup), `mva-termin` (VAT term), `a-melding` (payroll report and errors from Skatteetaten), `faktura` (invoices), `arsoppgjor` (year-end) and `betalinger` (payments).
- **Commands:** `/mynto:frister`, `/mynto:mva` and `/mynto:faktura`.
- **Apps:** in Claude, deadlines, the VAT return and invoices show as interactive cards.

## Mynto never moves money

Mynto prepares payments and filings. You review them, approve with BankID in Mynto, and approve the payment yourself in your bank. Nothing is filed with Skatteetaten or Altinn, and no invoice is sent, until you say yes in Mynto.

## How to use it

Install the plugin from the Claude directory, or in Claude Code:

```
/plugin install mynto --marketplace Eksire-AS/mynto-claude
```

Connect Mynto when Claude asks, connect Mynto when Claude asks, and ask in Norwegian or English, for example «Hva skal jeg betale i MVA denne terminen?», «Er a-meldingen for oktober levert?» or "Invoice Acme AS 10 hours of consulting at 1 200 kr".

New companies get 30 days free. After that a Mynto subscription is needed for the connector.

## Data sent

The connector sends your questions' tool calls to Mynto (Eksire AS, Norway), which reads and writes your company's accounting data in Mynto. National identity numbers and bank account numbers are replaced with placeholders before they reach Claude. Privacy policy: https://dashboard.mynto.no/personvern. Support: support@mynto.no.
