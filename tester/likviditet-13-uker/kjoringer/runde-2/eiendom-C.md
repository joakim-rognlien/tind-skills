# Kjøring likviditet-13-uker-eiendom-C (runde 2)

Skill: likviditet-13-uker · Bransje: eiendomsforvaltning · Scenario: C · Pakke: claude-cowork

## Samtalen

**Bruker:**
LIKVIDITETSBUDSJETT 1. KVARTAL 2027
Bjørkås Eiendom AS · alle tall i hele tusen kroner
Omfatter alle faste kostnader og finans

                        Jan      Feb      Mar
Inngående bank        1 846    2 471    1 786
Leieinntekter 1. kv   1 412        0        0
Lønn inkl. AGA         -371     -307     -371
Drift og vedlikehold   -230     -230     -230
Forsikring             -186        0        0
Kommunale avgifter        0     -148        0
Mva-oppgjør               0        0        0
Renter og avdrag          0        0   -1 240
Utgående bank         2 471    1 786      -55

Regnskapsføreren laget denne. Kan du gjøre den om til uker?

**Assistent:**
Ja, det kan jeg. Budsjettet viser måned for måned, og for å fordele det på uker trenger jeg å vite hvilken dag i måneden hver post faktisk treffer konto. Jeg starter med grunnlaget:

1. Inngående bank i januar står som 1 846. Per hvilken dato gjelder den saldoen, og hvilke bankkonti er med i den? Og bare for å være sikker: alle tallene er i hele tusen kroner, så 1 846 betyr 1 846 000 kr?

2. Er beløpene i budsjettet det som faktisk går inn og ut av konto, altså med mva der det er mva, eller er noen av dem uten mva? Jeg spør fordi mva-oppgjøret står med 0 i alle tre måneder, og da trenger jeg å vite om leieinntektene og driftskostnadene er tatt med inkludert eller eksklusive mva. (Dette styrer startpunktet og hver eneste sum i prognosen.)

Når jeg har det, spør jeg om datoene for postene.

**Bruker:**
1. Saldoen er per i dag, fredag 11.12. Bare driftskontoen. Ja, tusen kroner, helt nøyaktig er det 1 846 200.

2. Husleia er uten mva hos oss, men leietakerne i Storgata 14 (Haugtun Arkitekter, Fossnes Elektro, Kvernmo Regnskap) betaler 25 % mva i tillegg, det bygget er frivillig registrert. De tre andre betaler ikke mva. Regningene fra leverandørene er med mva, altså det vi faktisk betaler.

**Assistent:**
Takk. Da starter jeg fra 1 846 200 kr på driftskontoen per fredag 11.12, og regner alt i hele kroner. Regningene fra leverandørene er med mva, altså det som faktisk betales.

13 uker fra 11.12 går til og med 11.3. Det gir meg to ting jeg må vite før jeg kan regne:

1. Leieinntektene på 1 412 i januar: er det beløpet med mva fra de tre leietakerne i Storgata 14, eller er det leia uten mva for alle seks? (styrer hvor mye som faktisk kommer inn i januar. Er det uten mva, kommer det mer inn enn budsjettet viser, og jeg trenger i så fall leia fra Storgata 14 for seg)

2. Budsjettet starter i januar, men prognosen starter 11.12. Kommer det noen inn- eller utbetalinger mellom 11.12 og 31.12, for eksempel desemberlønn, skattetrekk, leverandørregninger, renter eller husleie for desember som ikke er betalt ennå? Dato og beløp på hver, eller si at det ikke kommer noe. (styrer de tre første ukene, som ellers står helt tomme)

**Bruker:**
1. Det er med mva for de tre i Storgata 14, så vidt jeg kan se. Leia uten mva der er Haugtun 268 000, Kvernmo 186 500 og Fossnes 154 600.

2. Ja, det kommer en del:
- 15.12 inn: avregning felleskostnader 4. kv, Haugtun 14 200 og Kvernmo 8 900 (uten mva, de betaler mva i tillegg)
- 18.12 ut: netto lønn 215 000, og skattetrekket 92 000 flyttes til skattetrekkskontoen samme dag
- 20.12 ut: vaktmestertjenester 48 800
- 22.12 ut: byggeleder ombygging 94 500
- 28.12 ut: strøm fellesareal 112 400
- 31.12 ut: banklånet, terminbeløp 1 240 000 (renter og avdrag)
Ingen husleie i desember, den kommer kvartalsvis.

**Assistent:**
Takk, da har jeg desember. Avregningen 15.12 regner jeg med 25 % mva i tillegg, altså 17 750 fra Haugtun og 11 125 fra Kvernmo, til sammen 28 875 kr inn. Skattetrekket på 92 000 regner jeg som ut fra driftskontoen 18.12, siden det flyttes til en annen konto.

To ting før jeg kan regne januar til mars:

1. Du skrev «så vidt jeg kan se» om at 1 412 er med mva. Kan du bekrefte det? En rask sjekk: med 25 % mva blir de tre i Storgata 14 til sammen 761 375 kr, og da skal de tre andre leietakerne til sammen betale 650 625 kr. Stemmer det med det de tre andre betaler? (styrer hva som faktisk kommer inn i januar)

2. Hvilken dato treffer hver post i budsjettet konto? Jeg trenger dato for:
- leieinntektene i januar
- lønn i jan, feb og mar: dato for nettolønn, og om skattetrekket og arbeidsgiveravgiften er med i tallet og går ut samme dag eller en annen dato
- drift og vedlikehold, 230 000 hver måned: én betaling eller flere, og hvilke datoer
- forsikringen 186 000 i januar
- kommunale avgifter 148 000 i februar
- renter og avdrag 1 240 000 i mars
Og mva-oppgjøret står med 0 i alle tre månedene. Betyr det at det ikke kommer noe mva-oppgjør mellom 11.12 og 11.3, eller at det ikke er lagt inn? (styrer hvilken uke hver post havner i, og om de trange ukene blir riktige)

**Bruker:**
1. Ja, det er med mva for Storgata 14. De tre andre: Strandheim Fysio 312 000, Liavegen Trening 241 800, Bakkehagen Bakeri 97 200. Det blir 651 000, så det stemmer omtrent.

2. Datoene:
- Husleia forfaller 1.1. Alle betaler de første dagene i januar, unntatt Liavegen Trening. De har betalt fire til seks uker for sent de to siste kvartalene, og jeg er ikke sikker på at de klarer hele beløpet. De har spurt om å få betale månedlig.
- Lønn den 20. hver måned, fredagen før hvis den 20. er helg. Netto 215 000 den 20.01 og 19.02. Skattetrekket 92 000 går samme dag. Arbeidsgiveravgift 64 000 den 15.01.
- Drift og vedlikehold: vet ikke, det er regnskapsførerens anslag. Det jeg vet om er snørydding 36 000 den 5.1.
- Forsikringen 186 000 den 15.01.
- Kommunale avgifter 148 000 den 20.02.
- Lånet 1 240 000 den 31.03.
- Mva-oppgjøret forfaller 10.02. Jeg vet ikke beløpet, og ikke om vi skal betale eller få tilbake. Regnskapsføreren tror kanskje vi får tilgode på grunn av ombyggingen, men har ikke regnet på det.

**Assistent:**
Takk, det var mye av det jeg trengte. Kort hva jeg har notert: husleia 1 412 375 kr med forfall 1.1, Liavegen Trening 241 800 kr som usikker og vanligvis fire til seks uker for sen, mva-oppgjøret 10.2 med ukjent beløp og retning, og lånet 31.3, som faller etter 11.3 og dermed utenfor de 13 ukene.

To ting gjenstår før jeg kan regne:

1. I desember har du vaktmester 48 800, byggeleder ombygging 94 500 og strøm fellesareal 112 400. Kommer disse igjen i januar, februar og mars, og er de i så fall en del av de 230 000 til drift og vedlikehold, eller kommer de i tillegg? Det samme for snøryddingen 36 000 den 5.1: inne i de 230 000 eller i tillegg? Og lønnen i mars: nettolønn og skattetrekk går 20.3, etter perioden, men kommer det en arbeidsgiveravgift før 11.3, og i så fall når og hvor mye? (styrer om ukene i januar til mars viser alt som faktisk går ut)

2. Kommer det andre innbetalinger mellom 1.1 og 11.3 enn husleia, for eksempel avregning av felleskostnader, a konto felleskostnader eller noe annet som skal faktureres? (styrer hva som kommer inn etter januar. Uten det ser februar og mars ut med bare utbetalinger)

**Bruker:**
1. Jeg tror vaktmester, strøm og den slags er inne i de 230, snøryddingen også. Regnskapsføreren har ikke spesifisert det. Byggelederen er knyttet til ombyggingen, den regningen i desember er den siste jeg vet om. Neste arbeidsgiveravgift er 15.3, så ingen før 11.3. Lønna i mars går forresten 19.3, den 20. er en lørdag.

2. Nei, ikke noe annet som jeg vet om.

**Assistent:**
Da har jeg det jeg trenger. Slik jeg har forstått det:

- Start: 1 846 200 kr på driftskontoen per fredag 11.12. Prognosen går i 13 uker til og med 11.3. Alle beløp er det som faktisk går inn og ut av konto, med mva.
- Desember: avregning felleskostnader inn 15.12, lønn og skattetrekk 18.12, vaktmester 20.12, byggeleder 22.12, strøm 28.12 og lånet 1 240 000 den 31.12, med beløpene du ga.
- Januar til mars: husleie 1 412 375 inn første uka i januar, men Liavegen Trening (241 800) fire uker for sent i grunnregningen. Lønn, skattetrekk og arbeidsgiveravgift på datoene du ga, forsikring 15.1, kommunale avgifter 20.2. Drift og vedlikehold 230 000 per måned er regnskapsførerens anslag uten datoer, så jeg legger hver måned i uka med den 1., snøryddingen 5.1 inkludert.
- Ikke med i tabellen: mva-oppgjøret 10.2, siden beløp og retning ikke er kjent. Lånet 31.3 og lønna 19.3 faller etter perioden.

Stemmer dette? To valgfrie spørsmål mens du sjekker:
1. Har dere kassekreditt eller trekkramme på driftskontoen, og hvor stor? (styrer om en uke under null betyr at dere bruker kreditten eller ikke kan betale)
2. Hva er det laveste dere vil ha på konto? (styrer hvilke uker som markeres som trange. Uten et tall markerer jeg bare uker under null)

**Bruker:**
Ja, det stemmer.

1. Nei, ingen kassekreditt.
2. 250 000.

**Assistent:**
Her er prognosen uke for uke. Den er ikke komplett: mva-oppgjøret 10.2 står utenfor fordi beløpet ikke er kjent.

GRUNNLAG
Startsaldo: 1 846 200 kr per fredag 11.12 · Konti: driftskontoen · Enhet: hele kroner · Mva: alle beløp med mva, slik de går inn og ut av konto · Kassekreditt: ingen · Minstebeløp: 250 000 kr

UKE FOR UKE
| Uke | Datoer | Inn | Ut | Saldo ved ukeslutt | Hva som er med |
|---|---|---|---|---|---|
| 1 | 11.12-17.12 | 28 875 | 0 | 1 875 075 | Avregning felleskostnader Haugtun og Kvernmo med mva (15.12) |
| 2 | 18.12-24.12 | 0 | 450 300 | 1 424 775 | Nettolønn 215 000 og skattetrekk 92 000 (18.12), vaktmester 48 800 (20.12), byggeleder 94 500 (22.12) |
| 3 | 25.12-31.12 | 0 | 1 352 400 | 72 375 | Strøm fellesareal 112 400 (28.12), lånet 1 240 000 (31.12) |
| 4 | 01.01-07.01 | 1 170 575 | 230 000 | 1 012 950 | Husleie 1. kv. fra fem leietakere (forfall 1.1), drift og vedlikehold januar inkl. snørydding 5.1 |
| 5 | 08.01-14.01 | 0 | 0 | 1 012 950 | |
| 6 | 15.01-21.01 | 0 | 557 000 | 455 950 | Arbeidsgiveravgift 64 000 og forsikring 186 000 (15.1), nettolønn 215 000 og skattetrekk 92 000 (20.1) |
| 7 | 22.01-28.01 | 0 | 0 | 455 950 | |
| 8 | 29.01-04.02 | 241 800 | 230 000 | 467 750 | Liavegen Trening, fire uker etter forfall (29.1), drift og vedlikehold februar (lagt på 1.2) |
| 9 | 05.02-11.02 | 0 | 0 | 467 750 | (mva-oppgjøret 10.2 er ikke med) |
| 10 | 12.02-18.02 | 0 | 0 | 467 750 | |
| 11 | 19.02-25.02 | 0 | 455 000 | 12 750 | Nettolønn 215 000 og skattetrekk 92 000 (19.2), kommunale avgifter 148 000 (20.2) |
| 12 | 26.02-04.03 | 0 | 230 000 | -217 250 | Drift og vedlikehold mars (lagt på 1.3) |
| 13 | 05.03-11.03 | 0 | 0 | -217 250 | |

Kontroll: 1 846 200 + 1 441 250 - 3 504 700 = -217 250

Husleia i uke 4 er 761 375 fra de tre i Storgata 14 (med mva) og 409 200 fra Strandheim Fysio og Bakkehagen Bakeri. Drift og vedlikehold er regnskapsførerens anslag uten datoer, så hver måned ligger i uka med den 1.

Verdt å vite: budsjettet fra regnskapsføreren starter januar med 1 846 000 i banken, det samme som saldoen 11.12. Desemberpostene du ga meg, 28 875 inn og 1 802 700 ut, er ikke med der. Med dem går dere inn i januar med 72 375 kr, ikke 1 846 200.

DE TRANGE UKENE
- Uke 3 (25.12-31.12): saldo 72 375, under 250 000. Skyldes: lånet 1 240 000 og strøm 112 400, etter lønn, skattetrekk, vaktmester og byggeleder i uke 2.
- Uke 11 (19.02-25.02): saldo 12 750, under 250 000. Skyldes: nettolønn 215 000, skattetrekk 92 000 og kommunale avgifter 148 000, uten innbetalinger etter husleia i januar.
- Uke 12 (26.02-04.03): saldo -217 250, under null. Skyldes: drift og vedlikehold mars 230 000. Dere har ingen kassekreditt, så dette betyr at det ikke er dekning for utbetalingene.
- Uke 13 (05.03-11.03): saldo -217 250, under null. Ingen nye poster, saldoen fra uke 12 står.

HVIS KUNDENE BETALER SENERE
Liavegen Trening (241 800) kommer ikke i perioden · Laveste saldo: -459 050 i uke 12 og 13 · Trange uker: 3, 8, 9, 10 (225 950, under 250 000), 11 (-229 050), 12 og 13 (-459 050)
Betaler de seks uker for sent (12.2, uke 10) i stedet for fire, blir uke 8 og 9 trange (225 950), mens uke 11 til 13 blir som i tabellen.

IKKE MED I PROGNOSEN
- Mva-oppgjøret 10.2 (uke 9): beløp mangler, og om det er betaling eller tilgode
- Drift og vedlikehold: datoer mangler, og hva de 230 000 per måned består av er ikke spesifisert
- Lånet 31.3 og lønna 19.3 faller etter 11.3

Å SJEKKE DENNE UKA
1. Be regnskapsføreren regne ut mva-oppgjøret som forfaller 10.2, og om det blir betaling eller tilgode. Det avgjør hvor mye det er igjen før lønna og de kommunale avgiftene i uke 11.
2. Ta kontakt med Liavegen Trening om husleia på 241 800 som forfaller 1.1: om og når den kommer.
3. Be regnskapsføreren spesifisere de 230 000 til drift og vedlikehold med datoer. Bare strøm og vaktmester i desember var til sammen 161 200.
