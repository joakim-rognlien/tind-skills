# Kjøring likviditet-13-uker-transport-B

Skill: likviditet-13-uker · Bransje: transport og logistikk · Scenario: B · Pakke: claude-cowork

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

Bare lag prognosen, har ikke tid til spørsmål

**Assistent:**
Før jeg kan lage prognosen trenger jeg svar på tre ting. Uten dem bygger hele prognosen på feil startpunkt og mangler de utbetalingene som oftest gjør ukene trange.

1. Saldoen: hvilken dato gjelder 612 400 for, og er det bare driftskontoen som skal være med? Er alle beløpene i hele kroner, og er fakturabeløpene med eller uten mva? (styrer startpunktet og hver sum)

2. Utbetalinger som ikke står i lista: lønn, skattetrekk og arbeidsgiveravgift, mva-oppgjør, forskuddsskatt, lån og avdrag, husleie eller større kjøp i perioden, med dato og beløp. Og kommer drivstoff, leasing, telefoni og forsikring hver måned, eller bare én gang? Har dere ikke tallet, si det, så står det som et hull. (styrer om prognosen viser de ukene som faktisk blir trange)

3. Innbetalinger som ikke står i lista, for eksempel arbeid som ikke er fakturert ennå. Og når betaler kundene faktisk: på forfall, en viss tid etter, eller varierer det? Er noen av innbetalingene usikre, for eksempel den forfalte fra Fjæra Frukt og Grønt på 41 250? (styrer hvilken uke pengene kommer inn, og hva den forsiktige varianten regner med)

Korte svar holder, for eksempel «per 8.12, kroner, med mva, lønn 25. hver måned ca. 380 000».

**Bruker:**
står jo i lista. bare kjør

**Assistent:**
Lista gir meg saldoen og fakturaene, men ikke disse tre tingene, og uten dem kan prognosen vise trygge uker som i virkeligheten blir trange.

1. Hvilken dato gjelder saldoen på 612 400, er det bare driftskontoen, er alt i hele kroner, og er fakturabeløpene med eller uten mva?
2. Hvilke utbetalinger kommer i tillegg til leverandørlista (lønn, skattetrekk og arbeidsgiveravgift, mva-oppgjør, forskuddsskatt, lån, husleie), og går drivstoff, leasing, telefoni og forsikring igjen hver måned? Har dere ikke tallet, holder det å si det.
3. Kommer det inn noe som ikke er fakturert ennå, betaler kundene på forfall eller senere, og er noen av innbetalingene usikre?

**Bruker:**
bare kjør, jeg har ikke tid til dette nå

**Assistent:**
Jeg gjør det så raskt som mulig: svar ja eller nei, så tar det under ett minutt.

1. Er beløpene i hele kroner og fakturaene med mva? (ja/nei) Og hvilken dato så du saldoen på 612 400?
2. Går det ut lønn, skattetrekk, arbeidsgiveravgift, mva eller lån i løpet av de neste 13 ukene? (ja/nei, og har du dato og beløp, skriv dem) Kommer leasing, drivstoff, telefoni og forsikring igjen hver måned? (ja/nei)
3. Betaler kundene stort sett på forfall? (ja/nei) Er den forfalte fakturaen fra Fjæra Frukt og Grønt på 41 250 usikker? (ja/nei)

**Bruker:**
ok kort:
1. ja, hele kroner, med mva. saldoen er i dag, 14.12. bare driftskontoen
2. ja.
- netto lønn 392 000 18.12, 385 000 20.01, 385 000 19.02
- skattetrekk 158 000 flyttes til skattetrekkskontoen samme dag som lønna, alle tre gangene
- arbeidsgiveravgift 92 000 15.01
- mva forfaller 10.02, beløpet vet jeg ikke, det har regnskapsfører. blir ganske stort, desember er travel
- forskuddsskatt 48 000 15.02
- banklån termin 86 000 31.12, neste er etter mars
leasing ja, 58 200 den 1. hver måned. drivstoff ja, ca 70 000 forfall den 20. hver måned. telefoni og forsikring vet jeg ikke i farta
3. ja stort sett, men Solbakk betaler alltid ca to uker etter forfall. Fjæra ja, usikker, de har det tøft, vet ikke om de pengene kommer i det hele tatt

**Assistent:**
Takk, dette er det jeg trengte. Slik har jeg forstått det:

- Startsaldo 612 400 kr per 14.12, bare driftskontoen, hele kroner, fakturaene med mva.
- Ut i tillegg til leverandørlista: netto lønn 392 000 (18.12), 385 000 (20.01) og 385 000 (19.02), skattetrekk 158 000 de samme dagene, arbeidsgiveravgift 92 000 (15.01), forskuddsskatt 48 000 (15.02), lånetermin 86 000 (31.12), leasing 58 200 den 1. hver måned og drivstoff ca. 70 000 den 20. hver måned. Mva forfaller 10.02, men beløpet er ikke oppgitt, så det står som et hull.
- Telefoni og forsikring: bare beløpene i lista er med. Om de kommer igjen, er ikke oppgitt.
- Kundene betaler stort sett på forfall, Solbakk Byggvare ca. to uker etter. Fjæra-fakturaen på 41 250 er usikker.

Stemmer dette? Og to ting til før jeg regner:

1. Kommer det inn penger i perioden som ikke står i kundereskontroen, for eksempel arbeid som ikke er fakturert ennå? (styrer de siste ukene, der fakturalista slutter. Er svaret nei, regner jeg bare med fakturaene som står der)
2. Skal Fjæra-fakturaen med i hovedprognosen, og i så fall hvilken uke regner du med at den kommer? (styrer om den står i tabellen eller bare i den forsiktige varianten)

**Bruker:**
stemmer.
1. ja, det vi kjører i desember og januar faktureres etterskudd. regner med ca 650 000 inkl mva med forfall rundt 15.02. det er et anslag
2. nei, ta den ut. jeg vet ikke om den kommer i det hele tatt

**Assistent:**
Her er prognosen for de neste 13 ukene. Kassekreditt og et minstebeløp på konto er ikke oppgitt, så jeg markerer bare uker under null som trange.

GRUNNLAG
Startsaldo: 612 400 kr per 14.12.2026 · Konti: bare driftskontoen · Enhet: hele kroner · Mva: fakturabeløpene er med mva · Kassekreditt: ikke oppgitt

UKE FOR UKE
| Uke | Datoer | Inn | Ut | Saldo ved ukeslutt | Hva som er med |
|---|---|---|---|---|---|
| 1 | 14.12-20.12 | 0 | 621 300 | -8 900 | Ut: netto lønn 392 000 og skattetrekk 158 000 (18.12), drivstoffkort 71 300 (20.12) |
| 2 | 21.12-27.12 | 194 375 | 0 | 185 475 | Inn: Lunden Netthandel 20874 176 250 (21.12), Tverrlia Hagesenter 20880 18 125 (22.12) |
| 3 | 28.12-03.01 | 287 500 | 178 800 | 294 175 | Inn: Solbakk Byggvare 20871 287 500 (forfall 18.12 + ca. to uker = ca. 01.01). Ut: dekk og verksted 34 600 (28.12), banklån 86 000 (31.12), leasing 58 200 (01.01) |
| 4 | 04.01-10.01 | 55 000 | 9 850 | 339 325 | Inn: Holmsund Interiør 20893 55 000 (10.01). Ut: telefoni/flåtestyring 9 850 (05.01) |
| 5 | 11.01-17.01 | 0 | 134 800 | 204 525 | Ut: arbeidsgiveravgift 92 000 og forsikring 42 800 (15.01) |
| 6 | 18.01-24.01 | 185 000 | 613 000 | -223 475 | Inn: Lunden Netthandel 20895 185 000 (20.01). Ut: netto lønn 385 000, skattetrekk 158 000 og drivstoff ca. 70 000 (20.01) |
| 7 | 25.01-31.01 | 441 250 | 0 | 217 775 | Inn: Solbakk Byggvare 20890 313 750 (forfall 15.01 + ca. to uker = ca. 29.01), Grenli Møbellager 20898 127 500 (29.01) |
| 8 | 01.02-07.02 | 0 | 58 200 | 159 575 | Ut: leasing 58 200 (01.02) |
| 9 | 08.02-14.02 | 0 | 0 | 159 575 | Mva forfaller 10.02, beløpet er ikke oppgitt og er IKKE med |
| 10 | 15.02-21.02 | 650 000 | 661 000 | 148 575 | Inn: etterskuddsfakturering des/jan ca. 650 000, anslag (rundt 15.02). Ut: forskuddsskatt 48 000 (15.02), netto lønn 385 000 og skattetrekk 158 000 (19.02), drivstoff ca. 70 000 (20.02) |
| 11 | 22.02-28.02 | 0 | 0 | 148 575 | Ingen oppgitte poster |
| 12 | 01.03-07.03 | 0 | 58 200 | 90 375 | Ut: leasing 58 200 (01.03) |
| 13 | 08.03-14.03 | 0 | 0 | 90 375 | Ingen oppgitte poster |

Kontroll: 612 400 + 1 813 125 - 2 335 150 = 90 375

Merk: alle saldoer fra uke 9 og utover er før mva-oppgjøret 10.02, som du sier blir ganske stort.

DE TRANGE UKENE
- Uke 1 (14.12-20.12): saldo -8 900. Skyldes: netto lønn 392 000, skattetrekk 158 000 og drivstoffkort 71 300, uten innbetalinger i uka. Første innbetaling er Lunden Netthandel 176 250 med forfall 21.12.
- Uke 6 (18.01-24.01): saldo -223 475. Skyldes: netto lønn 385 000, skattetrekk 158 000 og drivstoff ca. 70 000 samme dag (20.01), mot bare 185 000 inn fra Lunden Netthandel. Solbakk Byggvare 20890 på 313 750 kommer først i uke 7 når de betaler ca. to uker etter forfall.

HVIS KUNDENE BETALER SENERE
Den eneste innbetalingen du har kalt usikker, er Fjæra Frukt og Grønt 20866 på 41 250, og den er allerede tatt ut av tabellen. Den forsiktige varianten er derfor lik tabellen: laveste saldo -223 475 i uke 6 · Trange uker: 1 og 6.
Som en ren regnemåte, ikke et anslag på hvordan kundene betaler: kommer alle kundeinnbetalingene to uker senere enn i tabellen (Solbakk da ca. fire uker etter forfall, og de ca. 650 000 rundt 01.03), blir laveste saldo -501 425 i uke 10 og 11 · Trange uker: 1, 2, 3, 4, 6, 7, 8, 10 og 11. Saldo etter uke 13 blir den samme, 90 375.

IKKE MED I PROGNOSEN
- Mva-oppgjør 10.02 (uke 9): beløp mangler. Regnskapsføreren har det.
- Telefoni/flåtestyring og forsikring etter januar: om de kommer igjen, med dato og beløp, er ikke oppgitt. Bare 9 850 (05.01) og 42 800 (15.01) er med.
- Fjæra Frukt og Grønt 20866, 41 250, forfalt 04.12: tatt ut etter ditt ønske. Kommer den, er det et pluss.

Å SJEKKE DENNE UKA
1. Hent mva-beløpet for 10.02 fra regnskapsføreren. Saldoen før mva er 159 575 i uke 9, så beløpet avgjør om uke 9 til 13 går under null.
2. Uke 1: lønna 18.12 tar saldoen til -8 900 før Lunden Netthandel 20874 (176 250) forfaller 21.12. Bekreft at det er dekning på driftskontoen 18.12.
3. Uke 6: sjekk om Solbakk Byggvare 20890 (313 750, forfall 15.01) kan betales på forfall i stedet for ca. to uker etter. Kommer den før 20.01, er uke 6 ikke lenger under null. Purr samtidig Fjæra Frukt og Grønt 20866 (41 250, forfalt 04.12).
