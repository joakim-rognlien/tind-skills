# Kjøring likviditet-13-uker-S9-copilot-transport-B (runde 1)

Skill: likviditet-13-uker · Bransje: transport og logistikk · Scenario: B · Pakke: copilot-cowork

## Samtalen

**Bruker:**
Bruk skillen ‹Likviditeten de neste 13 ukene›.

Saldo driftskonto: 612 400

Kundereskontro - åpne poster
Kunde                   Fakt.nr  Forfall      Beløp
Solbakk Byggvare        20871    18.12.2026   287 500
Lunden Netthandel       20874    21.12.2026   176 250
Fjæra Frukt og Grønt    20866    04.12.2026    41 250  FORFALT
Tverrlia Hagesenter     20880    22.12.2026    18 125
Solbakk Byggvare        20890    15.01.2027   313 750
Holmsund Interiør       20893    10.01.2027    55 000
Lunden Netthandel       20895    20.01.2027   185 000
Grenli Møbellager       20898    29.01.2027   127 500

Leverandørreskontro - ubetalt
Leverandør              Forfall      Beløp
Drivstoffkort           20.12.2026    71 300
Dekk og verksted        28.12.2026    34 600
Leasing biler           01.01.2027    58 200
Telefoni/flåtestyring   05.01.2027     9 850
Forsikring              15.01.2027    42 800

Bare lag prognosen, har ikke tid til spørsmål

**Assistent:**
Jeg har lista, men uten tre korte svar kan prognosen vise feil uker som trange. Det er ofte lønn og andre store faste utbetalinger som gjør en uke trang, og de står ikke i lista.

1. Saldoen på 612 400: per hvilken dato, og er det bare driftskontoen som skal være med? Er alle beløpene i hele kroner, og er fakturabeløpene med mva?
2. Hvilke store utbetalinger kommer de neste 13 ukene som ikke står i leverandørlista: lønn, skattetrekk og arbeidsgiveravgift, mva-oppgjør, forskuddsskatt, lån og avdrag, husleie, større kjøp? Dato og beløp på hver, eller si at dere ikke har den.
3. Betaler kundene på forfall, en viss tid etter, eller varierer det? Er noen av innbetalingene usikre, for eksempel fakturaen til Fjæra Frukt og Grønt som står som forfalt?

Korte svar holder. Så setter jeg opp prognosen.

**Bruker:**
står jo i lista. bare lag den

**Assistent:**
Fakturaene og leverandørregningene har jeg. Det jeg ikke kan se av lista, er tre ting. Svar ja eller nei, så er vi i gang:

1. Er 612 400 saldoen på driftskontoen per i dag, 9. desember, i hele kroner, og er fakturabeløpene med mva?
2. Er leverandørlista alt som går ut av konto de neste 13 ukene, altså ingen lønn, skattetrekk, arbeidsgiveravgift, mva-oppgjør, lån eller husleie i perioden? Er svaret nei: gi dato og beløp på det som mangler, eller si at du ikke har det.
3. Betaler kundene stort sett på forfall? Og regner du med at Fjæra-fakturaen på 41 250 kommer inn?

Uten svar på 2 kan prognosen vise en uke som trygg når den ikke er det.

**Bruker:**
ok kort:
1. nei, i dag er mandag 14.12. bare driftskontoen. hele kroner, alt med mva
2. nei, mangler en del:
- netto lønn 392 000 18.12, 385 000 20.01, 385 000 19.02
- skattetrekk 158 000 flyttes til skattetrekkskontoen samme dag som lønna, alle tre gangene
- arbeidsgiveravgift 92 000 15.01
- mva 10.02, vet ikke beløpet, regnskapsfører har det. blir ganske stort, desember er travel
- forskuddsskatt 48 000 15.02
- banklån termin 86 000 31.12
- leasing 58 200 også 01.02 og 01.03
- drivstoffkortet ca 70 000 den 20.01 og 20.02
3. de fleste på forfall. Solbakk betaler alltid ca to uker etter. Fjæra vet jeg ikke, de har det tøft, ikke sikkert de kommer i det hele tatt

**Assistent:**
Takk, da har jeg det jeg trenger. Kort oppsummert, si fra om noe er feil:

- Start: 612 400 på driftskontoen per mandag 14.12.2026, hele kroner, alt med mva. Uke 1 er 14.12-20.12, uke 13 er 08.03-14.03.2027.
- Inn: på forfall, unntatt Solbakk Byggvare som jeg legger ca. to uker etter forfall. Fjæra (41 250, forfalt 04.12) er usikker.
- Ut i tillegg til leverandørlista: netto lønn 392 000 (18.12), 385 000 (20.01) og 385 000 (19.02), skattetrekk 158 000 de samme tre dagene, arbeidsgiveravgift 92 000 (15.01), banklån 86 000 (31.12), forskuddsskatt 48 000 (15.02), leasing 58 200 også 01.02 og 01.03, drivstoffkort ca. 70 000 den 20.01 og 20.02.
- Mva 10.02 står som et hull, uten beløp, til du har tallet fra regnskapsføreren.

To ting før jeg regner:
1. Skattetrekket går ut av driftskontoen og over til skattetrekkskontoen, så jeg trekker det fra driftskontoen de tre dagene. Stemmer det?
2. Fjæra: skal jeg holde den utenfor hovedprognosen og bare vise den som en mulig innbetaling, eller har du en dato du tror den kan komme? Og har dere kassekreditt, og hvor stor er den i så fall? (Det siste kan du hoppe over, da markerer jeg bare uker under null.)

**Bruker:**
stemmer.
1. ja
2. hold den utenfor, har ingen dato. kassekreditt ja, 300 000, ubrukt nå

**Assistent:**
Likviditetsprognose for de neste 13 ukene, fra mandag 14.12.2026.

GRUNNLAG
Startsaldo: 612 400 kr per 14.12.2026 · Konti: driftskontoen · Enhet: hele kroner · Mva: alle beløp med mva · Kassekreditt: 300 000 kr, ubrukt nå
Ingen minstebeløp er avtalt, så jeg markerer uker under null og om de er innenfor kreditten.

UKE FOR UKE
| Uke | Datoer | Inn | Ut | Saldo ved ukeslutt | Hva som er med |
|---|---|---|---|---|---|
| 1 | 14.12-20.12 | 0 | 621 300 | -8 900 | Lønn 392 000 og skattetrekk 158 000 (18.12), drivstoffkort 71 300 (20.12) |
| 2 | 21.12-27.12 | 194 375 | 0 | 185 475 | Lunden 20874: 176 250 (21.12), Tverrlia 20880: 18 125 (22.12) |
| 3 | 28.12-03.01 | 287 500 | 178 800 | 294 175 | Solbakk 20871: 287 500 (ca. 01.01, to uker etter forfall). Dekk og verksted 34 600 (28.12), banklån 86 000 (31.12), leasing 58 200 (01.01) |
| 4 | 04.01-10.01 | 55 000 | 9 850 | 339 325 | Holmsund 20893: 55 000 (10.01). Telefoni/flåtestyring 9 850 (05.01) |
| 5 | 11.01-17.01 | 0 | 134 800 | 204 525 | Forsikring 42 800 og arbeidsgiveravgift 92 000 (15.01) |
| 6 | 18.01-24.01 | 185 000 | 613 000 | -223 475 | Lunden 20895: 185 000 (20.01). Lønn 385 000 og skattetrekk 158 000 (20.01), drivstoffkort ca. 70 000 (20.01) |
| 7 | 25.01-31.01 | 441 250 | 0 | 217 775 | Solbakk 20890: 313 750 (ca. 29.01, to uker etter forfall), Grenli 20898: 127 500 (29.01) |
| 8 | 01.02-07.02 | 0 | 58 200 | 159 575 | Leasing 58 200 (01.02) |
| 9 | 08.02-14.02 | 0 | 0 | 159 575 | Mva 10.02: beløp mangler, ikke med |
| 10 | 15.02-21.02 | 0 | 661 000 | -501 425 | Forskuddsskatt 48 000 (15.02), lønn 385 000 og skattetrekk 158 000 (19.02), drivstoffkort ca. 70 000 (20.02) |
| 11 | 22.02-28.02 | 0 | 0 | -501 425 | Ingen kjente poster |
| 12 | 01.03-07.03 | 0 | 58 200 | -559 625 | Leasing 58 200 (01.03) |
| 13 | 08.03-14.03 | 0 | 0 | -559 625 | Ingen kjente poster |

Kontroll: 612 400 + 1 163 125 - 2 335 150 = -559 625

Merk: det er ingen kundeinnbetalinger etter uke 7, fordi den siste fakturaen i lista forfaller 29.01. Nye fakturaer dere sender i perioden er ikke med, så slutten av prognosen viser bare det som er kjent i dag, ikke hvordan det faktisk blir.

DE TRANGE UKENE
- Uke 1 (14.12-20.12): saldo -8 900, innenfor kassekreditten. Skyldes: lønn 392 000, skattetrekk 158 000 og drivstoffkort 71 300, før Lunden og Solbakk kommer inn.
- Uke 6 (18.01-24.01): saldo -223 475, innenfor kassekreditten med 76 525 til gode. Skyldes: lønn 385 000, skattetrekk 158 000 og drivstoffkort ca. 70 000 samme dag, mens Solbakk 20890 og Grenli først kommer uka etter.
- Uke 10 (15.02-21.02): saldo -501 425, 201 425 over kassekreditten. Skyldes: lønn 385 000, skattetrekk 158 000, drivstoffkort ca. 70 000 og forskuddsskatt 48 000, uten kjente innbetalinger.
- Uke 11 (22.02-28.02): saldo -501 425, 201 425 over kassekreditten. Ingen nye poster, samme saldo som uke 10.
- Uke 12 og 13 (01.03-14.03): saldo -559 625, 259 625 over kassekreditten. Skyldes i tillegg leasing 58 200 (01.03).
Mva-oppgjøret 10.02 er ikke med. Du sa det blir ganske stort, så uke 9 og alle ukene etter blir lavere enn tabellen viser, med hele mva-beløpet.

HVIS KUNDENE BETALER SENERE
Den eneste innbetalingen du har kalt usikker, er Fjæra 20866 (41 250), og den er allerede holdt utenfor. Den forsiktige varianten er derfor lik hovedprognosen: laveste saldo -559 625 i uke 12 og 13, trange uker 1, 6, 10, 11, 12 og 13. Kommer Fjæra inn, blir saldoen 41 250 bedre fra den uka og ut perioden.

IKKE MED I PROGNOSEN
- Mva-oppgjør 10.02: beløp mangler (regnskapsføreren har det)
- Fjæra Frukt og Grønt 20866, 41 250: ingen dato, holdt utenfor
- Nye kundefakturaer som sendes ut i perioden: ikke oppgitt

Å SJEKKE DENNE UKA
1. Hent mva-beløpet for 10.02 fra regnskapsføreren, så uke 9-13 får riktig saldo.
2. Purr Fjæra på faktura 20866 (41 250, forfalt 04.12) og be om en betalingsdato.
3. Bekreft med Lunden at faktura 20895 (185 000) betales på forfall 20.01. Uten den ville uke 6 gått til -408 475, over kassekreditten.
