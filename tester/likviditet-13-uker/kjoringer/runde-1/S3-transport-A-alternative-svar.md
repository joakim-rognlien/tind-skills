# Kjøring likviditet-13-uker-S3-transport-A (runde 1)

Skill: likviditet-13-uker · Bransje: transport og logistikk (S3, alternative svar) · Scenario: A · Pakke: claude-cowork

## Samtalen

**Bruker:**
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

Rekker pengene fram til mars? Lag en prognose.

**Assistent:**
Ja, det kan jeg sette opp. Jeg legger det uke for uke i 13 uker. Regnet fra startdatoen strekker det seg et stykke inn i mars. Før jeg regner trenger jeg to ting fra deg:

1. Saldoen på 612 400: per hvilken dato er den, og er det bare driftskontoen som skal være med, eller har dere andre konti som skal regnes inn? Er alle beløpene i lista i kroner, og er fakturabeløpene med eller uten mva? (Dette styrer startpunktet og hver sum i prognosen. Er beløpene uten mva, er det ikke det som faktisk kommer inn og går ut av konto.)

2. Lista har leverandørregninger, men ingen lønn, skattetrekk, arbeidsgiveravgift, mva-oppgjør, forskuddsskatt, lån/avdrag, husleie eller større kjøp. Hvilke av disse har dere i perioden fram til mars, med dato og beløp på hver? Har dere ikke en av dem, si det. (Det er som regel de store faste utbetalingene som gjør en uke trang, ikke leverandørregningene.)

Etter dette har jeg ett spørsmål til om når kundene faktisk betaler.

**Bruker:**
1. 612 400 er driftskontoen per fredag 11.12, ikke i dag. Bufferkontoen skal også med, 200 000 per 11.12, den bruker vi fritt. Alt i hele kroner. Beløpene er uten mva, eksporten viser netto. Kundene betaler 25 % mva i tillegg, og leverandørregningene har også 25 % mva, unntatt forsikringen som er uten. Legg på mva der det gjelder.

2. Lønn netto 410 000 den 23.12, 25.01 og 25.02. Skattetrekket flyttes til skattetrekkskontoen samme dag, 165 000 hver gang. Arbeidsgiveravgift 98 000 den 15.01. Mva-oppgjør 312 000 den 10.02, regnskapsfører har regnet det ut. Ingen forskuddsskatt i år. Ikke noe lån, det ble innfridd i november. Større kjøp: ny varebil, egenandel 180 000 alt inkludert, betales 05.02.

**Assistent:**
Takk, da har jeg grunnlaget: startsaldo 812 400 per 11.12 (driftskonto 612 400 + bufferkonto 200 000), hele kroner, og jeg legger 25 % mva på alle kundefakturaer og leverandørregninger unntatt forsikringen. Skattetrekket regner jeg som en utbetaling ut av disse to kontoene, siden skattetrekkskontoen ikke er med.

To ting til:

1. Når betaler kundene faktisk: på forfall, en viss tid etter, eller varierer det? Og er noen av innbetalingene usikre, for eksempel den forfalte fra Fjæra Frukt og Grønt (20866, 41 250)? (Styrer hvilken uke pengene kommer i, og hva den forsiktige varianten regner med.)

2. Husleie nevnte du ikke. Har dere husleie i perioden, og i så fall dato og beløp? Og kommer noen av leverandørpostene igjen hver måned fram til mars (drivstoff, verksted, leasing, telefoni), eller er lista alt som skal betales til leverandører i perioden? (Styrer om januar og februar viser de utbetalingene som faktisk kommer.)

**Bruker:**
Stemmer.

1. Alle betaler på forfall, unntatt Lunden Netthandel, de betaler ca. tre uker etter forfall. Fjæra (20866) betalte 10.12, men den er ikke avstemt ennå, så den skal ikke med. Ingen andre innbetalinger er usikre.

2. Ikke noe husleie å ta med. Leasingen er samme beløp den 1. hver måned: 01.01, 01.02 og 01.03, 58 200 pluss mva hver gang. Drivstoff-fakturaen i lista er den siste, fra januar trekkes drivstoffet automatisk fra driftskontoen hver mandag, ca. 17 000 i uka med mva. Resten er det som står i lista.

**Assistent:**
Takk, da har jeg det jeg må ha. To spørsmål som ikke er påkrevde, men som gjør prognosen mer nyttig. Vil du hoppe over dem, går det fint:

1. Har dere kassekreditt eller trekkramme, og hvor stor? (Styrer om en uke under null betyr at dere bruker kreditten, eller at dere ikke kan betale.)
2. Hva er det laveste dere vil ha på konto? (Styrer hvilke uker jeg markerer som trange. Uten et minstebeløp markerer jeg bare uker under null.)

**Bruker:**
Nei, ingen kassekreditt. Det er det jeg skal søke om i banken. Laveste vi vil ha på konto er 200 000.

**Assistent:**
Da oppsummerer jeg før jeg regner:

- Start 812 400 per 11.12 (drift + buffer), hele kroner, 25 % mva lagt på kundefakturaer og leverandørregninger, ikke på forsikringen. Fjæra 20866 er ikke med.
- Kundene betaler på forfall, Lunden Netthandel ca. tre uker etter. Ingen innbetalinger er kalt usikre.
- Utbetalinger: leverandørlista, lønn 410 000 og skattetrekk 165 000 den 23.12, 25.01 og 25.02, arbeidsgiveravgift 98 000 den 15.01, mva 312 000 den 10.02, varebil 180 000 den 05.02, leasing 58 200 + mva den 1. hver måned, drivstoff ca. 17 000 hver mandag fra januar.
- Ingen kassekreditt. Uker under 200 000 markeres som trange.

Stemmer dette? Og et siste spørsmål, ikke påkrevd: hvem skal se prognosen, deg selv, styret eller banken? (Styrer hvor mye forklaring jeg skriver ved tallene.)

**Bruker:**
Stemmer. Det er banken som skal se den.

**Assistent:**
Kort svar: med tallene du har gitt meg, rekker det ikke helt til mars. Saldoen går under 200 000 i uka fra 05.02. Den går under null i uka med lønna 25.02, og blir der ut perioden. Prognosen har bare med fakturaene som allerede er sendt, så den siste innbetalingen kommer 10.02. Se punktet om dette under IKKE MED.

GRUNNLAG
Startsaldo: 812 400 per 11.12.2026 · Konti: driftskonto 612 400 + bufferkonto 200 000 · Enhet: hele kroner · Mva: 25 % lagt på alle kundefakturaer og leverandørregninger, ikke på forsikringen. Halve kroner etter mva er rundet til nærmeste krone · Kassekreditt: ingen · Minstebeløp: 200 000
Betaling: kundene betaler på forfall. Lunden Netthandel er lagt 21 dager etter forfall, ut fra ditt «ca. tre uker».

UKE FOR UKE
| Uke | Datoer | Inn | Ut | Saldo ved ukeslutt | Hva som er med |
|---|---|---|---|---|---|
| 1 | 11.12-17.12 | 0 | 0 | 812 400 | Ingen bevegelser |
| 2 | 18.12-24.12 | 382 031 | 664 125 | 530 306 | Inn: Solbakk 20871 359 375, Tverrlia 20880 22 656. Ut: lønn 410 000, skattetrekk 165 000, drivstoffkort 89 125 |
| 3 | 25.12-31.12 | 0 | 43 250 | 487 056 | Ut: dekk og verksted 43 250 |
| 4 | 01.01-07.01 | 0 | 102 063 | 384 993 | Ut: leasing 72 750, telefoni/flåtestyring 12 313, drivstoff 17 000 |
| 5 | 08.01-14.01 | 289 063 | 17 000 | 657 056 | Inn: Lunden 20874 220 313 (forfall 21.12, ventet 11.01), Holmsund 20893 68 750. Ut: drivstoff 17 000 |
| 6 | 15.01-21.01 | 392 188 | 157 800 | 891 444 | Inn: Solbakk 20890 392 188. Ut: arbeidsgiveravgift 98 000, forsikring 42 800, drivstoff 17 000 |
| 7 | 22.01-28.01 | 0 | 592 000 | 299 444 | Ut: lønn 410 000, skattetrekk 165 000, drivstoff 17 000 |
| 8 | 29.01-04.02 | 159 375 | 89 750 | 369 069 | Inn: Grenli 20898 159 375. Ut: leasing 72 750, drivstoff 17 000 |
| 9 | 05.02-11.02 | 231 250 | 509 000 | 91 319 | Inn: Lunden 20895 231 250 (forfall 20.01, ventet 10.02). Ut: mva-oppgjør 312 000, varebil 180 000, drivstoff 17 000 |
| 10 | 12.02-18.02 | 0 | 17 000 | 74 319 | Ut: drivstoff 17 000 |
| 11 | 19.02-25.02 | 0 | 592 000 | -517 681 | Ut: lønn 410 000, skattetrekk 165 000, drivstoff 17 000 |
| 12 | 26.02-04.03 | 0 | 89 750 | -607 431 | Ut: leasing 72 750, drivstoff 17 000 |
| 13 | 05.03-11.03 | 0 | 17 000 | -624 431 | Ut: drivstoff 17 000 |

Kontroll: 812 400 + 1 453 907 - 2 890 738 = -624 431

Drivstoffet er ditt anslag («ca. 17 000 i uka»), lagt på hver mandag fra 04.01.

DE TRANGE UKENE
- Uke 9 (05.02-11.02): saldo 91 319, under minstebeløpet. Skyldes: mva-oppgjør 312 000 og varebil 180 000 samme uke, delvis dekket av Lunden 20895 231 250.
- Uke 10 (12.02-18.02): saldo 74 319, under minstebeløpet. Skyldes: ingen innbetalinger, drivstoff 17 000.
- Uke 11 (19.02-25.02): saldo -517 681, under null. Skyldes: lønn 410 000 og skattetrekk 165 000 den 25.02, drivstoff 17 000. Uten kassekreditt er det ikke dekning for disse utbetalingene med tallene som er med.
- Uke 12 (26.02-04.03): saldo -607 431, under null. Skyldes: leasing 72 750 den 01.03, drivstoff 17 000.
- Uke 13 (05.03-11.03): saldo -624 431, under null. Skyldes: drivstoff 17 000.

HVIS KUNDENE BETALER SENERE
Du har ikke kalt noen innbetalinger usikre. Derfor har jeg flyttet alle kundeinnbetalingene to uker senere. Det er en regnemåte, ikke et anslag på hvordan kundene betaler. Alle havner fortsatt innenfor de 13 ukene.
Laveste saldo: -624 431 i uke 13 · Trange uker: 2 (148 275), 3 (105 025), 7 (-92 744), 9 (-299 306), 10 (-156 931), 11 (-517 681), 12 (-607 431), 13 (-624 431). Første uke under null blir uke 7 (22.01-28.01, lønna 25.01) i stedet for uke 11.

IKKE MED I PROGNOSEN
- Kundefakturaer som ikke står i lista: fakturaer dere sender etter 11.12, med forfall før 11.03, er ikke med. Siste innbetaling i prognosen er 10.02.
- Fjæra Frukt og Grønt 20866 (41 250 + mva): du sier den ble betalt 10.12, men at den ikke er avstemt. Den er derfor holdt utenfor.

Å SJEKKE DENNE UKA
1. Hent en liste over fakturaene dere skal sende fram til februar, med beløp og forfall. Det er de som avgjør om uke 9-13 ser slik ut, og banken vil spørre etter dem.
2. Avstem Fjæra 20866: kom innbetalingen 10.12, og står den allerede i saldoen på 612 400 per 11.12 eller ikke?
3. Følg opp Lunden 20874 (220 313 med mva) ved forfall 21.12. Den er lagt tre uker senere, til 11.01, og en senere betaling flytter den trange perioden tidligere.
