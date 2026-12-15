---
name: mva-termin
description: Use for Norwegian VAT (MVA, merverdiavgift) with Mynto: what is owed this term (termin), whether the VAT return (MVA-melding) is ready, filed or late, what is missing, correcting a filed return, or paying VAT. Triggers on "MVA", "merverdiavgift", "mva-melding", "termin", "skattemelding for merverdiavgift".
---

# MVA-terminen

Mynto regner ut MVA-meldingen fra regnskapet og legger den klar i Mynto 14 dager før fristen. Personen sier ja i Mynto, og først da sendes den til Skatteetaten. Over MCP sendes ingenting.

## Hvor står terminen?

1. Kall `mva-mva_status` (uten år er det i år). Svaret har terminene med frist og status, og meldingen for terminen som står for tur.
2. Fortell i én setning: terminen, hva som skal betales (eller fås tilbake), fristen, og om noe mangler. Vanlige terminer har frist den 10. i den andre måneden etter terminen (1. termin januar–februar: 10. april). Sjekk alltid fristen i svaret, ikke regn den selv.
3. Mangler noe (bilag uten MVA-kode, en bil som trekker fra MVA uten å være varebil), list det med lenken fra svaret.

## Vise meldingen

Kall `mva-mva_melding` med `termin` (for eksempel `5/2026`, eller `2026` for årstermin). Den endrer ingenting. I Claude vises den som et kort med postene og knappen «Se over og si ja i Mynto». Ellers: gjengi postene som en kort tabell med post, grunnlag og MVA, og sum å betale.

## Gjøre klar nå

Er terminen over og personen vil ha meldingen klar før Mynto gjør det selv, kall `mva-gjor_klar_na`. Den legger meldingen i innboksen i Mynto når ingenting mangler. Gi `approveUrl`.

## Rette en levert melding

1. Kall `mva-rett_melding` for terminen. Den åpner terminen for rettinger.
2. Rett bilagene i regnskapet (eller la personen gjøre det i Mynto).
3. Den rettede meldingen legges i innboksen når tallene er endret, og erstatter den som er levert når personen sier ja.
4. Angrer personen, kall `mva-avbryt_retting`. Da gjelder meldingen som er levert.

Er meldingen levert av en regnskapsfører eller i et annet system, kall `mva-merk_levert`, så slutter Mynto å gjøre den klar.

## Betale MVA

Mynto legger betalingen klar med KID og konto fra Skatteetaten. Mynto flytter ikke pengene. Se skillen `betalinger`.

## Regler

Bruk `sok_regelverk` når personen spør hvorfor (fradrag for bil, representasjon, snudd avregning ved kjøp fra utlandet, kompensasjon). Si hvilken paragraf det gjelder.
