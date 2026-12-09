# Kjøring likviditet-13-uker-transport-A (runde 1)

Skill: likviditet-13-uker · Bransje: transport og logistikk · Scenario: A · Pakke: claude-cowork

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
Jeg lager prognosen uke for uke, men trenger noen svar først. Jeg begynner med to:

1. Saldoen på 612 400: per hvilken dato er den, og er det bare driftskontoen som skal med, eller har dere andre konti som skal regnes inn? Er alle beløpene i hele kroner, og er fakturabeløpene i reskontroene med eller uten mva? (Dette styrer startpunktet og hver sum. Er beløpene uten mva, er det ikke de beløpene som faktisk går inn og ut av konto.)

2. Hvilke store utbetalinger kommer fram til mars som ikke står i leverandørlista? For eksempel lønn, skattetrekk og arbeidsgiveravgift, mva-oppgjør, forskuddsskatt, lån og avdrag, husleie eller større kjøp. Gi dato og beløp på hver, eller si at dere ikke har den. (Det er sjelden leverandørregningene som gjør en uke trang, det er de store faste utbetalingene.)

Etter dette har jeg ett spørsmål til om når kundene faktisk betaler.

**Bruker:**
1. Saldoen er per i dag, mandag 14.12. Bare driftskontoen. Vi har en skattetrekkskonto også, men den skal ikke med. Hele kroner, og alt er med mva, altså det som faktisk går inn og ut.

2. 
- Lønn: den 20. hver mnd, fredagen før hvis det er helg. Netto 392 000 den 18.12, 385 000 den 20.01 og 385 000 den 19.02.
- Skattetrekket flyttes fra driftskontoen til skattetrekkskontoen samme dag som lønna, 158 000 hver gang. Selve betalingen til staten går fra skattetrekkskontoen.
- Arbeidsgiveravgift 92 000 den 15.01.
- Mva-oppgjør forfaller 10.02. Beløpet vet jeg ikke, det har regnskapsføreren. Blir ganske stort, desember er travel.
- Forskuddsskatt 48 000 den 15.02.
- Banklån på lageret, termin 86 000 den 31.12. Neste termin er etter mars.

**Assistent:**
Takk, det er tydelig. Mva-oppgjøret 10.02 legger jeg inn som et hull uten beløp, siden det er regnskapsføreren som har tallet.

To spørsmål til:

3. Når betaler kundene faktisk: på forfall, en viss tid etter, eller varierer det? Er noen av innbetalingene usikre, for eksempel fakturaen til Fjæra Frukt og Grønt på 41 250 som forfalt 04.12? (Styrer hvilken uke pengene kommer i, og hva den forsiktige varianten regner med.)

4. Har dere kassekreditt eller trekkramme på driftskontoen, og i så fall hvor stor? (Styrer om en uke under null betyr at dere bruker kreditten eller at dere ikke kan betale. Dette kan du hoppe over.)

**Bruker:**
3. De fleste betaler på forfall. Solbakk Byggvare betaler alltid ca. to uker etter forfall. Fjæra er usikker, de har det tøft, vet ikke om de pengene kommer i det hele tatt.

4. Ja, kassekreditt med ramme 300 000, ubrukt nå.

**Assistent:**
Da har jeg det jeg trenger. Slik har jeg forstått det:

- Start: 612 400 på driftskontoen per mandag 14.12.2026, hele kroner, alle beløp med mva. Skattetrekkskontoen er ikke med. Kassekreditt 300 000, ubrukt.
- Ut i tillegg til leverandørlista: lønn 392 000 (18.12), 385 000 (20.01), 385 000 (19.02), overføring skattetrekk 158 000 samme dager, arbeidsgiveravgift 92 000 (15.01), forskuddsskatt 48 000 (15.02), lånetermin 86 000 (31.12). Mva-oppgjøret 10.02 står som hull uten beløp.
- Inn: kundene betaler på forfall, unntatt Solbakk Byggvare, som jeg legger ca. to uker etter forfall.
- Fjæra Frukt og Grønt (41 250, forfalt 04.12) regnes som usikker.

Stemmer dette?

Ett spørsmål om Fjæra: skal den med i hovedprognosen, og i så fall hvilken uke, eller vil du at jeg holder den utenfor og bare viser den i den forsiktige varianten?

Og om du vil: hva er det laveste dere vil ha på konto? Uten et minstebeløp markerer jeg bare uker under null.

**Bruker:**
Stemmer.

Fjæra: hold den utenfor, jeg regner ikke med de pengene.

Laveste jeg vil ha på konto er 150 000.

**Assistent:**
Kort svar: med tallene du har gitt meg, rekker det ikke helt. I uke 10 (15.02-21.02) går driftskontoen til -303 225, altså 3 225 over kassekreditten på 300 000. Da er mva-oppgjøret 10.02 ennå ikke med, og det kommer i tillegg. Det som kan endre bildet, er nye kundefakturaer som ikke står i reskontroen, se under.

GRUNNLAG
Startsaldo: 612 400 per 14.12.2026 · Konti: bare driftskontoen (skattetrekkskontoen er ikke med) · Enhet: hele kroner · Mva: alle beløp med mva · Kassekreditt: 300 000, ubrukt · Minstebeløp: 150 000

UKE FOR UKE
| Uke | Datoer | Inn | Ut | Saldo ved ukeslutt | Hva som er med |
|---|---|---|---|---|---|
| 1 | 14.12-20.12 | 0 | 621 300 | -8 900 | Ut: lønn 392 000 og skattetrekk 158 000 (18.12), drivstoffkort 71 300 (20.12) |
| 2 | 21.12-27.12 | 194 375 | 0 | 185 475 | Inn: Lunden Netthandel 176 250 (21.12), Tverrlia Hagesenter 18 125 (22.12) |
| 3 | 28.12-03.01 | 287 500 | 178 800 | 294 175 | Inn: Solbakk Byggvare 287 500 (forfall 18.12 + ca. to uker). Ut: dekk og verksted 34 600 (28.12), lånetermin 86 000 (31.12), leasing biler 58 200 (01.01) |
| 4 | 04.01-10.01 | 55 000 | 9 850 | 339 325 | Inn: Holmsund Interiør 55 000 (10.01). Ut: telefoni/flåtestyring 9 850 (05.01) |
| 5 | 11.01-17.01 | 0 | 134 800 | 204 525 | Ut: arbeidsgiveravgift 92 000 og forsikring 42 800 (15.01) |
| 6 | 18.01-24.01 | 185 000 | 543 000 | -153 475 | Inn: Lunden Netthandel 185 000 (20.01). Ut: lønn 385 000 og skattetrekk 158 000 (20.01) |
| 7 | 25.01-31.01 | 441 250 | 0 | 287 775 | Inn: Solbakk Byggvare 313 750 (forfall 15.01 + ca. to uker), Grenli Møbellager 127 500 (29.01) |
| 8 | 01.02-07.02 | 0 | 0 | 287 775 | Ingen poster |
| 9 | 08.02-14.02 | 0 | 0 | 287 775 | Mva-oppgjør 10.02, beløp mangler (ikke med i tallet) |
| 10 | 15.02-21.02 | 0 | 591 000 | -303 225 | Ut: forskuddsskatt 48 000 (15.02), lønn 385 000 og skattetrekk 158 000 (19.02) |
| 11 | 22.02-28.02 | 0 | 0 | -303 225 | Ingen poster |
| 12 | 01.03-07.03 | 0 | 0 | -303 225 | Ingen poster |
| 13 | 08.03-14.03 | 0 | 0 | -303 225 | Ingen poster |

Kontroll: 612 400 + 1 163 125 - 2 078 750 = -303 225

DE TRANGE UKENE
- Uke 1 (14.12-20.12): saldo -8 900, innenfor kassekreditten. Skyldes: lønn 392 000, skattetrekk 158 000 og drivstoffkort 71 300, uten innbetalinger samme uke.
- Uke 6 (18.01-24.01): saldo -153 475, innenfor kassekreditten. Skyldes: lønn 385 000 og skattetrekk 158 000, mot 185 000 inn fra Lunden Netthandel. Uka før trakk arbeidsgiveravgift 92 000 og forsikring 42 800 saldoen ned til 204 525.
- Uke 9 (08.02-14.02): saldo 287 775 før mva-oppgjøret. Blir mva-beløpet over 137 775, går saldoen under 150 000. Blir det over 587 775, går dere over kassekreditten allerede her.
- Uke 10-13 (15.02-14.03): saldo -303 225, 3 225 over kassekreditten, før mva. Skyldes: forskuddsskatt 48 000, lønn 385 000 og skattetrekk 158 000, og at det ikke ligger noen innbetalinger i reskontroen etter 29.01.

HVIS KUNDENE BETALER SENERE
Det eneste du har kalt usikkert, er Fjæra Frukt og Grønt (41 250), og den er allerede holdt utenfor hovedprognosen etter ditt ønske. Den forsiktige varianten blir derfor den samme: laveste saldo -303 225 i uke 10-13 · Trange uker: 1, 6, 9 (avhenger av mva) og 10-13.

IKKE MED I PROGNOSEN
- Mva-oppgjør 10.02: beløp mangler.
- Fjæra Frukt og Grønt, faktura 20866, 41 250: holdt utenfor, dato mangler.
- Kundefakturaer som ikke står i reskontroen: ikke med. Reskontroen har ingen forfall etter 29.01.
- Leverandørregninger som ikke står i lista: ikke med. Lista har ingen forfall etter 15.01.

Å SJEKKE DENNE UKA
1. Hent mva-beløpet for 10.02 fra regnskapsføreren. Det avgjør om uke 9 allerede blir for trang.
2. Sett opp hvilke kundefakturaer som forfaller før 15.02 og ikke står i reskontroen. Det er de som avgjør om uke 10 holder.
3. Purr Fjæra Frukt og Grønt på faktura 20866 (41 250, forfalt 04.12).
