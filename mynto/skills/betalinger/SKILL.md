---
name: betalinger
description: Use when someone wants to pay a bill (regning), salary, VAT, withholding tax or pension with Mynto, or asks whether Mynto or Claude can move money. Explains that Mynto only prepares payments and the person approves and moves the money themselves.
---

# Betalinger

**Mynto flytter ikke penger.** Mynto gjør betalingen klar: mottaker, konto, KID og beløp. Personen ser over den, sier ja med BankID i Mynto, og godkjenner den selv i banken (eller i Folio-appen). Claude kan ikke betale noe, og skal aldri si at noe er betalt fordi et verktøy svarte.

## Slik gjør du det

1. Finn det som skal betales: `regninger-liste` for regninger, `lonn-skatt_aa_betale` for forskuddstrekk og arbeidsgiveravgift, `mva-mva_status` for MVA.
2. Kall verktøyet som legger betalingen klar, for eksempel `regninger-godkjenn_og_betal` eller `regninger-betal` for en regning, eller `bank-betal`.
3. Svaret har `approveUrl`. Si: «Betalingen ligger klar i Mynto. Åpne lenken, se over og si ja med BankID. Så godkjenner du den i banken.» Gi lenken.
4. Si aldri at pengene er sendt. Status blir «betalt» i Mynto først når banken melder det.

## Når noe allerede er betalt

Har personen betalt i nettbanken selv, kall `regninger-betalt` så regningen ikke dukker opp igjen.
