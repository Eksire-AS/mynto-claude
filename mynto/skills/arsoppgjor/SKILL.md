---
name: arsoppgjor
description: Use for year-end (årsoppgjør) with Mynto: annual accounts (årsregnskap), tax (skattemelding for AS, næringsoppgave for ENK), what is missing before signing, board signing, dividends (utbytte) and filing to Regnskapsregisteret.
---

# Årsoppgjøret

## Hvor står året?

Kall `arsoppgjor-status` for året. Den viser resultatet, skatten, det som må rettes, fristene og signeringen, og hva som mangler. Svar med det som mangler først, så fristene:

- Skattemeldingen for AS og ENK: 31. mai.
- Årsregnskapet for AS til Regnskapsregisteret: 31. juli.

## Skatten

`arsoppgjor-beregn_skatt` regner skatten for et AS fra regnskapet (22 %), og hvor mye som må settes av. For et ENK gir den overskuddet og et anslag for skatt og trygdeavgift.

Før du lagrer noe med `arsoppgjor-lagre_skatteposisjoner`, les det som står med `arsoppgjor-skatteposisjoner`. Lagring erstatter hele settet for året, så det som ikke sendes med, slettes.

## Årsregnskapet

1. `arsoppgjor-arsregnskap` viser resultat, balanse og noter slik styret signerer. `trenger` sier hva som må oppgis før signering.
2. `arsoppgjor-send_til_signering` lager PDF-en og sender den til styret og daglig leder. Den går bare når kontrollene ikke stopper.
3. Når styret har signert og generalforsamlingen har fastsatt regnskapet, ber `arsoppgjor-send_arsregnskap` om ja i Mynto. Personen logger inn med BankID, og det er signaturen.

## Utbytte

Bruk `sok_regelverk` om reglene (aksjeloven § 8-1, fri egenkapital). Presenter aldri ett tall som «verdien av selskapet».
