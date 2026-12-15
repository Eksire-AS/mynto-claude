---
name: a-melding
description: Use for the Norwegian a-melding (payroll report to a-ordningen) with Mynto: whether a month is filed, deadlines, errors (avvik) from Skatteetaten, replacement reports (erstatningsmelding), and withholding tax and employer's contribution (forskuddstrekk, arbeidsgiveravgift) to pay.
---

# A-meldingen

A-meldingen rapporterer lønn, forskuddstrekk og arbeidsgiveravgift for hver kalendermåned. Fristen er den 5. i måneden etter. Mynto lager meldingen av lønnen som er ført og utbetalt, og legger den klar i Mynto. Den sendes først når personen sier ja i Mynto.

## Start alltid her

Kall `lonn-ameldingsmaaneder`. Den gir hver lønnsmåned det siste året: hvor den står, neste handling og avvikene fra Skatteetaten. Svar med neste handling for den måneden personen spør om.

Status betyr:

- **ukjent**: Mynto vet ikke om måneden er levert, for eksempel fordi den ble levert før Mynto. Si aldri at den ikke er levert eller at fristen er brutt. Si at Mynto ikke vet, og at personen kan svare «Levert» på kortet i Mynto (`approveUrl`).
- **mangler** og **avvist**: ikke levert. En avvist melding er ikke levert: lag en ny.
- **godtatt med avvik**: levert, men noe må rettes med en erstatningsmelding.

## Avvik

1. Kall `lonn-forklar_avvik` for måneden. Den sier hva avviket betyr, hvilket felt som retter det, og om måneden sendes som ny melding eller som erstatning.
2. Rett feltet først (for eksempel stillingsprosent, yrkeskode eller arbeidstid på den ansatte). En erstatning uten rettet felt får samme avvik igjen.
3. Kall `lonn-forbered_erstatning`. Erstatningen gjelder samme kalendermåned som meldingen den retter, aldri inneværende måned.
4. Gi `approveUrl`, der personen ser over og sier ja.

Er en måned levert fra et annet system, registrer meldingsId-en med `lonn-registrer_ekstern_amelding` før den erstattes.

## Ny melding

`lonn-forbered_amelding` lager meldingen for en måned og legger den i innboksen. Den lager ingenting for en måned med status ukjent.

## Forskuddstrekk og arbeidsgiveravgift

`lonn-skatt_aa_betale` gir beløp, frist, konto og KID. Konto og KID kommer i svaret på a-meldingen, så før det finnes de ikke. Forskuddstrekk og arbeidsgiveravgift forfaller den 15. annenhver måned. Mynto legger betalingen klar, men flytter ikke penger. Se skillen `betalinger`.
