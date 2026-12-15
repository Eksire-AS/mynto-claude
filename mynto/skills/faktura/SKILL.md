---
name: faktura
description: Use when someone wants to create, show, send, credit or follow up an invoice (faktura) to a customer with Mynto, check who has not paid, or send a reminder (purring). Triggers on "faktura", "fakturere", "invoice", "kreditnota", "purring", "kunden har ikke betalt".
---

# Faktura

Mynto lager fakturaen som et utkast. Den sendes på e-post eller som EHF først når personen sier ja i Mynto.

## Lage en faktura

1. Finn kunden med `faktura-kunder`. Finnes den ikke, og kunden er et selskap, slå den opp med `finn_selskap` og lagre den med `faktura-lagre_kunde` (organisasjonsnummer, e-post). Spør etter e-post hvis den mangler.
2. Kall `faktura-lag_utkast` med kunden og linjene. `prisOre` er uten MVA, i øre. `mvaSats` er 25 (standard), 15 (mat), 12 (persontransport, overnatting) eller 0. Spør bare hvis satsen ikke går fram av hva som selges.
3. **Vis alltid fakturaen før den sendes.** Kall `faktura-forhandsvis` med `fakturaId`. I Claude vises den som et kort med linjer, sum og forfall. Ellers: gjengi mottaker, linjer, sum med MVA og forfallsdato.
4. Når personen sier at den kan sendes, kall `faktura-send_faktura`. Den ber om et ja i Mynto. Ingenting er sendt før personen sier ja der. Gi lenken.

## Følge opp

- `faktura-fakturaer` lister fakturaene med status. Bruk den for «hvem har ikke betalt».
- `faktura-send_purring` lager en purring på en forfalt faktura (med gebyr når loven tillater det). Den sendes også først etter et ja.
- `faktura-krediter` lager en kreditnota for hele eller deler av en faktura.
- `faktura-registrer_betaling` fører en innbetaling som ikke kom via banken.

## Faste fakturaer

`faktura-faste` og `faktura-lagre_fast` er for abonnement og husleie som faktureres hver måned.
