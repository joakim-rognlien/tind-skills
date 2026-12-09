# Kjøring likviditet-13-uker-transport-A (runde 2)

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
Takk, dette er et godt utgangspunkt. Jeg lager en prognose uke for uke over 13 uker, men før jeg regner trenger jeg å vite to ting:

1. Saldoen på 612 400: hvilken dato gjelder den, og er det bare driftskontoen som er med, eller har dere andre konti som skal regnes inn? Er beløpene i lista i kroner (ikke tusen), og er kundefakturaene og leverandørregningene oppgitt med eller uten mva? (Dette styrer startpunktet og hver sum. Er beløpene uten mva, er det ikke det som faktisk går inn og ut av konto.)

2. Hvilke utbetalinger kommer fram til mars som ikke står i leverandørlista? Tenk både på de store (lønn, skattetrekk og arbeidsgiveravgift, mva-oppgjør, forskuddsskatt, lån og avdrag, husleie, større innkjøp) og de faste som kommer hver måned, men bare står med én måned her (for eksempel leasing, drivstoff, telefoni). Oppgi dato og beløp på hver, eller si at du ikke har tallet. (Dette styrer om prognosen viser de ukene som faktisk blir trange. Leverandørlista slutter i midten av januar, men utgiftene gjør ikke det.)

Etter dette har jeg ett spørsmål til om innbetalingene, så kan jeg regne.

**Bruker:**
1. Saldoen er per i dag, mandag 14.12.2026. Bare driftskontoen. Vi har en skattetrekkskonto også, men den skal ikke med. Hele kroner, og alt i lista er med mva, altså det som faktisk går inn og ut.

2. Det som mangler:
- Netto lønn: 392 000 18.12, 385 000 20.01, 385 000 19.02
- Skattetrekket flyttes fra driftskontoen til skattetrekkskontoen samme dag som lønna, 158 000 hver gang (18.12, 20.01, 19.02). Selve betalinga til staten går fra skattetrekkskontoen.
- Arbeidsgiveravgift 92 000 15.01
- Mva-oppgjør forfaller 10.02. Beløpet vet jeg ikke, det har regnskapsføreren. Blir ganske stort, desember er travel.
- Forskuddsskatt 48 000 15.02
- Banklån (lageret) termin 86 000 31.12. Neste termin er etter mars.
- Leasing 58 200 også 01.02 og 01.03
- Drivstoffkortet ca 70 000 hver måned, forfall den 20. Januar (20.01) og februar (20.02) mangler.

**Assistent:**
Takk, det er tydelig. Jeg har notert: start 612 400 per 14.12.2026, bare driftskontoen, hele kroner med mva. Lønn, overføring til skattetrekkskontoen, arbeidsgiveravgift, forskuddsskatt, lånetermin, leasing og drivstoff legger jeg inn på datoene du har gitt. Mva-oppgjøret 10.02 står som et hull med ukjent beløp, siden det er regnskapsføreren som har tallet.

Så til innbetalingene:

3. Kommer det penger inn fram til mars som ikke står i kundelista, for eksempel arbeid dere ikke har fakturert ennå? Og når betaler kundene faktisk: på forfall, en viss tid etter, eller varierer det? Er noen av innbetalingene usikre, for eksempel fakturaen til Fjæra Frukt og Grønt som står som forfalt? (Dette styrer hva som kommer inn, hvilken uke det havner i, og hva den forsiktige varianten regner med. Uten det ser februar og mars verre ut enn de kanskje er.)

En kort oppfølging på utbetalingene: telefoni/flåtestyring (9 850 05.01) og forsikring (42 800 15.01), kommer de igjen i februar og mars, eller er det engangsbeløp i perioden?

**Bruker:**
3. Ja, det vi kjører i desember og januar faktureres etterskudd. Regner med ca 650 000 inkl mva med forfall rundt 15.02.2027. Det er et anslag.
De fleste betaler på forfall. Solbakk Byggvare betaler alltid ca to uker etter forfall. Fjæra er usikker, de har det tøft, vet ikke om de pengene kommer i det hele tatt.

Telefoni og forsikring: nei, ikke mer av dem fram til mars, det er det som står i lista.

**Assistent:**
Da har jeg det jeg trenger. Kort oppsummert før jeg regner:

- Start 612 400 per 14.12.2026, bare driftskontoen, hele kroner med mva. 13 uker gir prognose til og med 14.03.2027.
- Utbetalinger: leverandørlista, netto lønn og 158 000 til skattetrekkskontoen 18.12, 20.01 og 19.02, arbeidsgiveravgift 15.01, lånetermin 31.12, forskuddsskatt 15.02, leasing 01.02 og 01.03, drivstoff ca. 70 000 20.01 og 20.02 (ditt anslag). Mva-oppgjøret 10.02 står som hull med ukjent beløp.
- Innbetalinger: kundene på forfall, unntatt Solbakk Byggvare ca. to uker etter. I tillegg ca. 650 000 med forfall rundt 15.02.2027 (ditt anslag for desember og januar).
- Usikkert: Fjæra Frukt og Grønt (41 250). I den forsiktige varianten tar jeg den ut, og jeg flytter Solbakk og anslaget på 650 000 i henhold til det du har sagt.

Stemmer dette? Og tre korte ting som ikke er påkrevd, men nyttige:
- Fjæra: skal den ligge inne i hovedprognosen, og i så fall hvilken uke? Ellers holder jeg den utenfor tabellen og viser den bare som mulig innbetaling.
- Har dere kassekreditt, og hvor stor? (Styrer om en uke under null betyr at dere bruker kreditten eller ikke kan betale.)
- Hva er det laveste dere vil ha på konto? (Uten et minstebeløp markerer jeg bare uker under null.)

**Bruker:**
Stemmer.
- Fjæra: hold den utenfor, vis den bare som mulig.
- Kassekreditt: ja, ramme 300 000, ubrukt nå.
- Laveste: 150 000 på konto.

**Assistent:**
Her er prognosen. Kort svar først: med tallene du har gitt holder dere dere innenfor kassekreditten alle 13 ukene, men saldoen går under null i to uker og under 150 000 i seks. Og mva-oppgjøret 10.02 er ikke med, så svaret for februar og mars avhenger av det beløpet (se under tabellen).

GRUNNLAG
Startsaldo: 612 400 kr per 14.12.2026 · Konti: bare driftskontoen (skattetrekkskontoen holdes utenfor) / Enhet: hele kroner / Mva: alle beløp med mva / Kassekreditt: ramme 300 000, ubrukt nå / Minstebeløp: 150 000

UKE FOR UKE
| Uke | Datoer | Inn | Ut | Saldo ved ukeslutt | Hva som er med |
|---|---|---|---|---|---|
| 1 | 14.12-20.12 | 0 | 621 300 | -8 900 | Ut: netto lønn 392 000 (18.12), til skattetrekkskonto 158 000 (18.12), drivstoffkort 71 300 (20.12) |
| 2 | 21.12-27.12 | 194 375 | 0 | 185 475 | Inn: Lunden 20874 176 250 (21.12), Tverrlia 20880 18 125 (22.12) |
| 3 | 28.12-03.01 | 287 500 | 178 800 | 294 175 | Inn: Solbakk 20871 287 500 (forfall 18.12 + ca. to uker). Ut: dekk og verksted 34 600 (28.12), lånetermin 86 000 (31.12), leasing 58 200 (01.01) |
| 4 | 04.01-10.01 | 55 000 | 9 850 | 339 325 | Inn: Holmsund 20893 55 000 (10.01). Ut: telefoni/flåtestyring 9 850 (05.01) |
| 5 | 11.01-17.01 | 0 | 134 800 | 204 525 | Ut: forsikring 42 800 (15.01), arbeidsgiveravgift 92 000 (15.01) |
| 6 | 18.01-24.01 | 185 000 | 613 000 | -223 475 | Inn: Lunden 20895 185 000 (20.01). Ut: netto lønn 385 000, til skattetrekkskonto 158 000, drivstoff ca. 70 000 (alle 20.01) |
| 7 | 25.01-31.01 | 441 250 | 0 | 217 775 | Inn: Solbakk 20890 313 750 (forfall 15.01 + ca. to uker), Grenli 20898 127 500 (29.01) |
| 8 | 01.02-07.02 | 0 | 58 200 | 159 575 | Ut: leasing 58 200 (01.02) |
| 9 | 08.02-14.02 | 0 | 0 | 159 575 | Mva-oppgjør 10.02: beløp ikke oppgitt, ikke med |
| 10 | 15.02-21.02 | 650 000 | 661 000 | 148 575 | Inn: fakturering desember/januar ca. 650 000 (ditt anslag, forfall rundt 15.02). Ut: forskuddsskatt 48 000 (15.02), netto lønn 385 000 og til skattetrekkskonto 158 000 (19.02), drivstoff ca. 70 000 (20.02) |
| 11 | 22.02-28.02 | 0 | 0 | 148 575 | Ingen oppgitte poster |
| 12 | 01.03-07.03 | 0 | 58 200 | 90 375 | Ut: leasing 58 200 (01.03) |
| 13 | 08.03-14.03 | 0 | 0 | 90 375 | Ingen oppgitte poster |

Kontroll: 612 400 + 1 813 125 - 2 335 150 = 90 375

DE TRANGE UKENE
- Uke 1 (14.12-20.12): saldo -8 900, innenfor kassekreditten. Skyldes: netto lønn 392 000, skattetrekk 158 000 og drivstoff 71 300 før første kundeinnbetaling 21.12.
- Uke 6 (18.01-24.01): saldo -223 475, innenfor kassekreditten (76 525 igjen av rammen). Skyldes: netto lønn 385 000, skattetrekk 158 000 og drivstoff ca. 70 000 samme dag, mot bare Lunden 185 000 inn. Solbakk 313 750 og Grenli 127 500 kommer først uka etter.
- Uke 10 og 11 (15.02-28.02): saldo 148 575, rett under minstebeløpet. Skyldes: lønn 385 000, skattetrekk 158 000, drivstoff ca. 70 000 og forskuddsskatt 48 000, mot anslaget på 650 000. Kommer de 650 000 etter lønna 19.02, er saldoen midt i uka lavere enn tabellen viser.
- Uke 12 og 13 (01.03-14.03): saldo 90 375, under minstebeløpet. Skyldes: leasing 58 200 og ingen oppgitte innbetalinger i mars.

Mva-oppgjøret 10.02 kommer i tillegg, fra uke 9 og ut. Regnet på tallene over: et beløp over 9 575 gir saldo under 150 000 fra uke 9, over 90 375 gir saldo under null i uke 12 og 13, og over 390 375 gir saldo utover kassekreditten i uke 12 og 13.

HVIS KUNDENE BETALER SENERE
Den eneste innbetalingen du har kalt usikker, Fjæra 41 250, er allerede holdt utenfor, så hovedprognosen er også den forsiktige på det punktet. Som en ren regnemåte, ikke et anslag på hvordan kundene betaler, har jeg i tillegg flyttet alle kundeinnbetalinger, også anslaget på 650 000, to uker senere:
Laveste saldo: -501 425 i uke 10 og 11 (201 425 over kassekreditten) · Trange uker: 1, 2, 3, 4, 5, 6, 7, 8, 10, 11, 12, 13 · Over kassekreditten: uke 6 og 7 (-408 475) og uke 10 og 11 (-501 425). Mva-oppgjøret kommer i tillegg også her.
Kommer Fjæra likevel, er det 41 250 mer i den uka pengene kommer.

IKKE MED I PROGNOSEN
- Mva-oppgjør 10.02: beløp ikke oppgitt (ligger hos regnskapsføreren)
- Fjæra Frukt og Grønt 20866, 41 250: holdt utenfor etter ditt ønske, dato ukjent
- Ingen andre innbetalinger enn kundelista og anslaget på 650 000 er oppgitt for perioden. Drivstoff, lønn og andre poster etter 14.03 er utenfor de 13 ukene.

Å SJEKKE DENNE UKA
1. Få beløpet på mva-oppgjøret 10.02 fra regnskapsføreren. Det er den største ukjente i prognosen og avgjør om februar og mars holder.
2. Bekreft når de 650 000 faktisk forfaller i forhold til lønna 19.02, og om noe av det kan faktureres tidligere.
3. Purr Fjæra 20866 (41 250, forfalt 04.12) og få en dato du kan regne med.
