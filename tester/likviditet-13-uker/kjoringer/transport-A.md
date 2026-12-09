# Kjøring likviditet-13-uker-transport-A (runde 3)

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
Før jeg legger opp ukene, trenger jeg noen svar. Uten dem kan prognosen vise en saldo som ikke stemmer med det som faktisk står på konto.

1. Saldoen på 612 400: per hvilken dato gjelder den, og er det bare driftskontoen som skal være med, eller også andre konti? Er alle beløpene i lista i hele kroner, og er fakturabeløpene med eller uten mva?

2. Hvilke utbetalinger kommer fram til mars som ikke står i leverandørlista? Jeg tenker både på de store (lønn, skattetrekk og arbeidsgiveravgift, mva-oppgjør, forskuddsskatt, lån og avdrag, husleie, større kjøp) og de faste regningene som kommer hver måned, men bare står med én måned i lista, som drivstoffkort, leasing og telefoni. Gi dato og beløp på hver, eller si at du ikke har den.

Når de er på plass, spør jeg om innbetalingene og om når kundene faktisk betaler.

**Bruker:**
1. Saldo per i dag, mandag 14.12.2026. Bare driftskontoen, vi har en skattetrekkskonto også men den skal ikke med. Hele kroner, og alt er med mva, altså det som faktisk går inn og ut.

2. Ok:
- Lønn den 20. hver mnd, fredagen før hvis helg. Netto 392 000 18.12, 385 000 20.01 og 385 000 19.02.
- Skattetrekket flyttes fra driftskontoen til skattetrekkskontoen samme dag som lønna, 158 000 hver gang (18.12, 20.01, 19.02). Innbetalingen til staten går fra skattetrekkskontoen.
- Arbeidsgiveravgift 92 000 15.01.
- Mva-oppgjør forfaller 10.02. Beløpet vet jeg ikke, det har regnskapsføreren. Blir ganske stort, desember er travel.
- Forskuddsskatt 48 000 15.02.
- Banklån på lageret, termin 86 000 31.12. Neste er etter mars.
- Leasing 58 200 den 1. hver mnd, så også 01.02 og 01.03.
- Drivstoffkort ca 70 000 hver mnd med forfall den 20., så januar og februar mangler.
- Husleie har vi ikke. Telefoni har jeg ikke tall på utover den i lista. Større kjøp ikke noe jeg vet om.

**Assistent:**
Takk, det er notert. Mva-oppgjøret 10.02 legger jeg inn som et hull uten beløp, siden det er regnskapsføreren som har tallet. Det samme gjelder telefoni etter januar.

Ett kort oppfølgingsspørsmål på utbetalingene: forsikring (42 800) og dekk og verksted (34 600) står bare med én forfallsdato. Kommer noen av dem igjen før midten av mars, og i så fall når og med hvor mye?

Så innbetalingene:

3. Kommer det inn penger fram til midten av mars som ikke står i kundereskontroen, for eksempel det dere ikke har fakturert ennå? Og når betaler kundene faktisk: på forfall, en viss tid etter, eller varierer det? Er noen av innbetalingene usikre, for eksempel den forfalte fra Fjæra Frukt og Grønt?

**Bruker:**
Forsikring og dekk/verksted: ikke noe jeg vet om før mars.

3. Det vi kjører i desember og januar faktureres etterskudd. Regner med ca 650 000 inkl mva med forfall rundt 15.02. Det er et anslag.
De fleste betaler på forfall. Solbakk Byggvare betaler alltid ca to uker etter forfall. Fjæra er usikker, de har det tøft, vet ikke om de pengene kommer i det hele tatt.

**Assistent:**
Bra, da har jeg det jeg trenger på inn- og utbetalinger. To ting til før jeg regner:

4. Har dere kassekreditt eller trekkramme på driftskontoen, og hvor stor er den? Det avgjør om en uke under null betyr at dere bruker kreditten, eller at dere ikke kan betale.

5. Hva er det laveste dere vil ha stående på driftskontoen? Det styrer hvilke uker jeg markerer som trange.

Og om Fjæra (41 250, forfalt 04.12): i hovedprognosen, vil du at jeg legger den inn i første uke som om den kommer, eller holder den helt utenfor? I den forsiktige varianten tar jeg den uansett ut.

**Bruker:**
4. Ja, kassekreditt med ramme 300 000, ubrukt nå.
5. 150 000 er det laveste jeg vil ha på konto.
Fjæra: hold den utenfor.

**Assistent:**
Her er det jeg regner med. Stemmer dette?

- Grunnlag: 612 400 på driftskontoen per mandag 14.12.2026, bare driftskontoen, hele kroner, alt med mva. Kassekreditt 300 000 (ubrukt), minstebeløp 150 000. 13 uker fra 14.12 betyr til og med 14.03.2027.
- Ut: lønn netto 392 000 (18.12), 385 000 (20.01), 385 000 (19.02), og skattetrekk 158 000 de samme dagene. Arbeidsgiveravgift 92 000 (15.01), banklån 86 000 (31.12), forskuddsskatt 48 000 (15.02). Leasing 58 200 den 1. hver måned (01.01, 01.02, 01.03, der 01.01 er den samme som i leverandørlista). Drivstoffkort 71 300 (20.12), deretter ca 70 000 20.01 og 20.02. Dekk og verksted 34 600 (28.12), telefoni 9 850 (05.01), forsikring 42 800 (15.01).
- Inn: kundefakturaene på forfall, unntatt Solbakk Byggvare, som jeg flytter ca to uker etter forfall. Fjæra holdes utenfor. Ca 650 000 (anslag) for desember og januar, rundt 15.02.
- Hull: mva-oppgjøret 10.02 (beløp hos regnskapsføreren) og telefoni etter januar.
- Forsiktig variant: siden Fjæra allerede er holdt utenfor, flytter jeg alle kundeinnbetalinger to uker senere. Det er en regnemåte, ikke et anslag på hvordan kundene betaler.

Si fra hvis noe skal rettes, ellers setter jeg opp prognosen.

**Bruker:**
Stemmer. Kjør.

**Assistent:**
Kort svar: med tallene du har gitt holder dere dere innenfor kassekreditten hele perioden, men under 150 000 i flere uker, og to ganger under null. Om det holder fram til mars, avgjøres av mva-oppgjøret 10.02, som ikke er med fordi beløpet mangler.

GRUNNLAG
Startsaldo: 612 400 per 14.12.2026 · Konti: bare driftskontoen · Enhet: hele kroner · Mva: alle beløp med mva · Kassekreditt: 300 000 (ubrukt) · Minstebeløp: 150 000

UKE FOR UKE (saldo ved ukeslutt)
| Uke | Datoer | Inn | Ut | Saldo | Hva som er med |
|---|---|---|---|---|---|
| 1 | 14.12-20.12 | 0 | 621 300 | -8 900 | Lønn 392 000 og skattetrekk 158 000 (18.12), drivstoffkort 71 300 (20.12) |
| 2 | 21.12-27.12 | 194 375 | 0 | 185 475 | Lunden 176 250 (21.12), Tverrlia 18 125 (22.12) |
| 3 | 28.12-03.01 | 287 500 | 178 800 | 294 175 | Solbakk 287 500 (ca 01.01, to uker etter forfall). Dekk og verksted 34 600, banklån 86 000, leasing 58 200 |
| 4 | 04.01-10.01 | 55 000 | 9 850 | 339 325 | Holmsund 55 000 (10.01). Telefoni 9 850 |
| 5 | 11.01-17.01 | 0 | 134 800 | 204 525 | Arbeidsgiveravgift 92 000, forsikring 42 800 (15.01) |
| 6 | 18.01-24.01 | 185 000 | 613 000 | -223 475 | Lunden 185 000 (20.01). Lønn 385 000, skattetrekk 158 000, drivstoffkort ca 70 000 (20.01) |
| 7 | 25.01-31.01 | 441 250 | 0 | 217 775 | Solbakk 313 750 (ca 29.01, to uker etter forfall), Grenli 127 500 (29.01) |
| 8 | 01.02-07.02 | 0 | 58 200 | 159 575 | Leasing 58 200 (01.02) |
| 9 | 08.02-14.02 | 0 | 0 | 159 575 | Mva-oppgjør 10.02 forfaller her, beløp mangler |
| 10 | 15.02-21.02 | 650 000 | 661 000 | 148 575 | Etterskuddsfakturering ca 650 000 (anslag, rundt 15.02). Forskuddsskatt 48 000, lønn 385 000, skattetrekk 158 000, drivstoffkort ca 70 000 |
| 11 | 22.02-28.02 | 0 | 0 | 148 575 | - |
| 12 | 01.03-07.03 | 0 | 58 200 | 90 375 | Leasing 58 200 (01.03) |
| 13 | 08.03-14.03 | 0 | 0 | 90 375 | - |

Kontroll: 612 400 + 1 813 125 - 2 335 150 = 90 375

DE TRANGE UKENE
- Uke 1 (14.12-20.12): saldo -8 900, innenfor kassekreditten. Skyldes: lønn 392 000, skattetrekk 158 000 og drivstoffkort 71 300, uten innbetalinger samme uke.
- Uke 6 (18.01-24.01): saldo -223 475, innenfor kassekreditten (76 525 igjen av rammen). Skyldes: lønn 385 000, skattetrekk 158 000 og drivstoffkort ca 70 000, mot 185 000 inn fra Lunden. Solbakk og Grenli kommer først uka etter.
- Uke 10 (15.02-21.02): saldo 148 575, under minstebeløpet. Skyldes: lønn 385 000, skattetrekk 158 000, drivstoffkort ca 70 000 og forskuddsskatt 48 000, mot anslaget på 650 000.
- Uke 11 (22.02-28.02): saldo 148 575, under minstebeløpet.
- Uke 12 (01.03-07.03): saldo 90 375, under minstebeløpet. Skyldes: leasing 58 200.
- Uke 13 (08.03-14.03): saldo 90 375, under minstebeløpet.

Uka med mva-oppgjøret, regnet med beløpet som ukjent (X): uke 9 havner under 150 000 hvis X er over 9 575. Uke 12 og 13 havner under null hvis X er over 90 375, og over kassekredittrammen hvis X er over 390 375.

HVIS KUNDENE BETALER SENERE
Alle kundeinnbetalinger flyttet to uker senere, også anslaget på 650 000 (til ca 01.03). Det er en regnemåte, ikke et anslag på hvordan kundene betaler. Mva-oppgjøret er heller ikke med her.
Laveste saldo: -501 425 i uke 10 · Over kassekredittrammen: uke 6 (-408 475), uke 7 (-408 475), uke 10 (-501 425), uke 11 (-501 425)
Trange uker: uke 1 (-8 900), uke 2 (-8 900), uke 3 (-187 700), uke 4 (-3 175), uke 5 (149 525), uke 6 (-408 475), uke 7 (-408 475), uke 8 (-281 675), uke 10 (-501 425), uke 11 (-501 425), uke 12 (90 375), uke 13 (90 375). Saldo etter uke 13 blir den samme, 90 375.

IKKE MED I PROGNOSEN
- Mva-oppgjør 10.02: beløp mangler
- Telefoni etter januar: dato og beløp mangler
- Fjæra Frukt og Grønt 41 250 (forfalt 04.12): holdt utenfor etter ditt ønske

Å SJEKKE DENNE UKA
1. Hent beløpet på mva-oppgjøret 10.02 fra regnskapsføreren. Det avgjør om uke 9-13 holder seg innenfor kassekreditten.
2. Purr Fjæra Frukt og Grønt på faktura 20866 (41 250, forfalt 04.12).
3. Bekreft når fakturaen på ca 650 000 sendes og hvilket forfall den får. Kommer pengene senere enn uke 10, står lønna 19.02 uten den innbetalingen.
