# Kjøring likviditet-13-uker-eiendom-C (runde 3)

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
Ja, det kan jeg. Månedsbudsjettet går opp (januar ender på 2 471, februar på 1 786, mars på -55), men før jeg fordeler det på uker trenger jeg å vite hvor jeg starter og hvilken uke hver post faktisk treffer konto. Det tar jeg i to omganger.

Først grunnlaget:

1. Inngående bank er 1 846. Per hvilken dato gjelder den saldoen, og hvilke bankkonti er med i den? Og bare for å være sikker: er alle tallene i tusen kroner, slik at 1 846 betyr 1 846 000 kr? (styrer startpunktet og hver sum i prognosen)

2. Er leieinntektene og de andre beløpene med eller uten mva? (styrer om beløpene i tabellen er det som faktisk går inn og ut av konto)

Når jeg har det, spør jeg om datoene på postene i budsjettet og om det som eventuelt ikke står der.

**Bruker:**
1. Det er saldoen i dag, fredag 11.12. Bare driftskontoen. Ja, tusen kroner, egentlig 1 846 200.
2. Husleia er uten mva. Leietakerne i Storgata 14 (Haugtun Arkitekter, Fossnes Elektro, Kvernmo Regnskap) betaler 25 % mva i tillegg, bygget er frivillig registrert. De andre betaler ikke mva. Kostnadene er med mva, altså det vi faktisk betaler.

**Assistent:**
Takk. Da har jeg dette så langt:

- Startsaldo 1 846 200 kr per fredag 11.12, bare driftskontoen.
- Budsjettet er i tusen kroner. Jeg skriver alt i hele kroner.
- Kostnadene er med mva, altså det som går ut av konto.
- Husleia står uten mva. Leietakerne i Storgata 14 (Haugtun Arkitekter, Fossnes Elektro, Kvernmo Regnskap) betaler 25 % mva i tillegg, de andre ikke.

Med 13 uker fra 11.12 blir uke 1 11.12-17.12 og uke 13 05.03-11.03. Uke 1-3 er altså resten av desember, som ikke står i budsjettet, og det som skjer i mars etter 11.03 faller utenfor.

To ting nå:

1. Hvor mye av leieinntektene på 1 412 (tusen) kommer fra de tre leietakerne i Storgata 14? (styrer hvor mye som faktisk kommer inn: den delen skal ha 25 % lagt til, resten står som den er)

2. Hvilke datoer går postene i budsjettet inn og ut av konto? Leieinntektene, lønn inkl. AGA hver måned, drift og vedlikehold hver måned, forsikringen, de kommunale avgiftene og renter og avdrag i mars. (styrer hvilken uke hver post havner i, og dermed hvilke uker som blir trange. Renter og avdrag på 1 240 er den største utbetalingen, så det betyr mye om den kommer før eller etter 11.03)

Etterpå spør jeg om det som skjer 11.12-31.12 og om det som eventuelt ikke står i budsjettet.

**Bruker:**
1. Storgata 14: Haugtun 268,0, Kvernmo 186,5 og Fossnes 154,6. Til sammen 609,1, uten mva.
2. Husleia forfaller 1.1. og de fleste betaler de første dagene i januar. Unntaket er Liavegen Trening, de har vært 4-6 uker for sent de to siste kvartalene.
Lønn den 20. hver måned, fredagen før hvis det er helg. Så 20.01 og 19.02. Det er 307 hver gang, 215 netto og 92 skattetrekk som går til skattetrekkskontoen samme dag. AGA 64 kommer 15.01.
Drift og vedlikehold vet jeg ikke nøyaktig, det er regninger spredt utover måneden.
Forsikringen 15.01. Kommunale avgifter 20.02. Renter og avdrag 31.03.

**Assistent:**
Bra, da kan jeg plassere det meste. Slik jeg legger det inn:

- Storgata 14: 609,1 uten mva, 761 375 kr med 25 % mva. Resten av husleia: 1 412 - 609,1 = 802,9, altså 802 900 kr uten mva.
- Husleia kommer i uke 4 (01.01-07.01), bortsett fra Liavegen Trening.
- Lønn 307 (215 netto + 92 skattetrekk) går ut 20.01 (uke 6) og 19.02 (uke 11). AGA 64 går ut 15.01 (uke 5). Forsikring 186 15.01 (uke 5). Kommunale avgifter 148 20.02 (uke 11).
- Drift og vedlikehold 230: siden dere ikke vet datoene, legger jeg hele beløpet i uka med den 1. i måneden (uke 4, 8 og 12) og skriver det ved posten. Det gjør de ukene litt verre enn de kanskje blir.
- Renter og avdrag 1 240 den 31.03 kommer etter uke 13 (som slutter 11.03), så den er ikke med i de 13 ukene. Jeg skriver den under det som ikke er med.

To spørsmål til:

1. Hvor mye betaler Liavegen Trening i kvartalet? (styrer hvor mye av husleia som kommer i uke 4, og hvor mye som flyttes 4-6 uker, til uke 8-10, i prognosen og i den forsiktige varianten)

2. Hva går ut av driftskontoen fra 11.12 til 31.12? Budsjettet starter i januar, så jeg vet ikke hva som skjer de tre første ukene, for eksempel desemberlønn, AGA, regninger eller avdrag. Og for hele perioden: budsjettet viser 0 i mva-oppgjør. Stemmer det at det ikke går noe mva-oppgjør ut av kontoen fra 11.12 til 11.03? Er det andre utbetalinger som ikke står i budsjettet, som forskuddsskatt, større kjøp eller faste regninger? Og når går AGA-delen av lønna i mars ut? Dato og beløp på hver, eller si at dere ikke har den. (styrer om prognosen viser de ukene som faktisk blir trange)

**Bruker:**
Vent, det stemmer ikke helt. De tre andre er Strandheim Fysio 312,0, Liavegen 241,8 og Bakkehagen Bakeri 97,2, til sammen 651,0 uten mva, og de betaler ikke mva. Så 1 412 er nok med mvaen for Storgata 14 allerede.

1. Liavegen 241,8 i kvartalet, ingen mva. Er ærlig talt usikker på om de klarer hele. De har spurt om å få betale månedlig.

2. Desember:
- Lønn 18.12: 215 netto + 92 skattetrekk.
- Banklånet 31.12: 1 240, renter og avdrag. Neste termin 31.03.
- Vaktmester 48,8 den 20.12, byggeleder ombygging 94,5 den 22.12, strøm fellesareal 112,4 den 28.12. Og snørydding 36,0 den 5.1.
Mva-oppgjøret forfaller 10.02, men vet ikke beløpet. Vet ikke engang om vi skal betale eller få tilbake. Regnskapsføreren tror kanskje vi får tilgode pga ombyggingen, men har ikke regnet på det.
Forskuddsskatt 210 den 15.02.
Entreprenøren som bygget om 2. etasje sender sluttfaktura i februar. Vet ikke beløp eller dato. Kontrakten var 1,8 mill, vi har betalt 1,35 a konto, og det er tillegg som ikke er avklart.
AGA går annenhver måned, så neste etter januar er 15.03.

**Assistent:**
Du har rett, og takk for at du rettet meg. Storgata 14 med mva er 761,375 og de tre andre 651,0, til sammen 1 412,375. Mvaen er altså allerede med i 1 412. Jeg regner med 1 412 375 kr i husleie, ikke noe lagt til.

Det nye legger jeg slik:

- Uke 2 (18.12-24.12): lønn 307 (215 netto + 92 skattetrekk) 18.12, vaktmester 48,8 20.12, byggeleder ombygging 94,5 22.12.
- Uke 3 (25.12-31.12): strøm fellesareal 112,4 28.12, banklånet 1 240 31.12.
- Uke 4: snørydding 36,0 5.1.
- Uke 10 (12.02-18.02): forskuddsskatt 210 15.02.
- AGA 15.03 og renter og avdrag 31.03 kommer etter uke 13.
- Mva-oppgjøret 10.02 og sluttfakturaen fra entreprenøren står som hull, siden beløp (og for sluttfakturaen dato) ikke er kjent. Jeg gjetter ikke på dem.

Liavegen Trening, 241 800 kr: forslaget er at de i prognosen betaler 4 uker etter forfall, altså 29.01 (uke 8), og at de i den forsiktige varianten ikke betaler i perioden i det hele tatt, siden du er usikker på om de klarer hele. Er det greit?

To spørsmål før jeg regner:

1. Er vaktmester, strøm fellesareal og snørydding en del av drift og vedlikehold på 230 i januar-mars, eller kommer de i tillegg? Og kommer vaktmester og strøm hver måned? (styrer om jeg teller dem dobbelt eller glemmer dem i januar og februar)

2. Kommer det inn noe på driftskontoen som ikke står i budsjettet, fra 11.12 til 11.03? For eksempel husleie eller andre innbetalinger i desember, eller noe annet dere venter. Og stemmer det at de andre leietakerne betaler de første dagene i januar, altså i uke 4? (styrer hva som kommer inn og hvilken uke)

**Bruker:**
Liavegen sånn er greit.

1. Ja, vaktmester, strøm og snørydding er sånt som ligger i drift og vedlikehold, og de kommer omtrent hver måned. Desember er ikke med i budsjettet. Snøryddinga 5.1 er nok med i januartallet.

2. Avregning felleskostnader 4. kvartal, forfall 15.12: Haugtun 14,2 og Kvernmo 8,9. Uten mva, og begge er i Storgata 14, så det kommer 25 % på. Ellers ingenting jeg vet om.
Ja, de andre betaler de første dagene i januar.

**Assistent:**
Takk. Da har jeg alt jeg trenger for å regne. Kort oppsummert:

- Start 1 846 200 kr per 11.12, driftskontoen. Uke 1 er 11.12-17.12, uke 13 er 05.03-11.03.
- Inn: avregning felleskostnader 23,1 + 25 % = 28 875 kr 15.12 (uke 1, jeg bruker forfallsdato). Husleie 1 412 375 kr, hvorav 1 170 575 i uke 4 og Liavegen 241 800 i uke 8. Forsiktig variant: Liavegen kommer ikke i perioden.
- Ut desember: lønn 307 18.12, vaktmester 48,8 20.12, byggeleder 94,5 22.12, strøm 112,4 28.12, banklån 1 240 31.12.
- Ut januar-mars: drift og vedlikehold 230 i uke 4, 8 og 12 (snøryddinga 36,0 er med i januartallet, så jeg legger den ikke til), AGA 64 og forsikring 186 15.01, lønn 307 20.01 og 19.02, forskuddsskatt 210 15.02, kommunale avgifter 148 20.02.
- Hull: mva-oppgjøret 10.02 (beløp og retning ukjent) og sluttfakturaen fra entreprenøren (beløp og dato ukjent).

Stemmer dette?

Og to korte ting til, som ikke er påkrevd:

1. Har dere kassekreditt eller trekkramme på driftskontoen, og hvor stor? (styrer om en uke under null betyr at dere bruker kreditten eller ikke kan betale)
2. Hva er det laveste dere vil ha på konto? (styrer hvilke uker jeg markerer som trange. Uten svar markerer jeg bare uker under null)

**Bruker:**
Ja, stemmer.
1. Nei, ingen kassekreditt.
2. 250 000.

**Assistent:**
Her er prognosen. En rettelse først: 15.01 er i uke 6 (15.01-21.01), ikke uke 5 som jeg skrev tidligere. AGA og forsikringen ligger derfor i uke 6, sammen med januarlønna.

GRUNNLAG
Startsaldo: 1 846 200 kr per 11.12 · Konti: driftskontoen · Enhet: budsjettet i tusen kroner, alt under i hele kroner · Mva: husleia inkl. 25 % for Storgata 14 (allerede med i 1 412), kostnadene med mva · Kassekreditt: ingen · Minstebeløp: 250 000 kr

UKE FOR UKE

| Uke | Datoer | Inn | Ut | Saldo ved ukeslutt | Hva som er med |
|---|---|---|---|---|---|
| 1 | 11.12-17.12 | 28 875 | 0 | 1 875 075 | Avregning felleskostnader Haugtun og Kvernmo inkl. mva 15.12 (forfallsdato) |
| 2 | 18.12-24.12 | 0 | 450 300 | 1 424 775 | Lønn 307 000 18.12, vaktmester 48 800 20.12, byggeleder 94 500 22.12 |
| 3 | 25.12-31.12 | 0 | 1 352 400 | 72 375 | Strøm fellesareal 112 400 28.12, banklån 1 240 000 31.12 |
| 4 | 01.01-07.01 | 1 170 575 | 230 000 | 1 012 950 | Husleie alle unntatt Liavegen; drift og vedlikehold januar (lagt i uka med 1.1, dato ikke kjent, snøryddinga er med) |
| 5 | 08.01-14.01 | 0 | 0 | 1 012 950 | Ingen poster |
| 6 | 15.01-21.01 | 0 | 557 000 | 455 950 | AGA 64 000 og forsikring 186 000 15.01, lønn 307 000 20.01 |
| 7 | 22.01-28.01 | 0 | 0 | 455 950 | Ingen poster |
| 8 | 29.01-04.02 | 241 800 | 230 000 | 467 750 | Liavegen Trening 29.01 (4 uker etter forfall); drift og vedlikehold februar (lagt i uka med 1.2) |
| 9 | 05.02-11.02 | 0 | 0 | 467 750 | Mva-oppgjøret 10.02 ikke med, beløp ukjent |
| 10 | 12.02-18.02 | 0 | 210 000 | 257 750 | Forskuddsskatt 15.02 |
| 11 | 19.02-25.02 | 0 | 455 000 | -197 250 | Lønn 307 000 19.02, kommunale avgifter 148 000 20.02 |
| 12 | 26.02-04.03 | 0 | 230 000 | -427 250 | Drift og vedlikehold mars (lagt i uka med 1.3) |
| 13 | 05.03-11.03 | 0 | 0 | -427 250 | Ingen poster |

Kontroll: 1 846 200 + 1 441 250 - 3 714 700 = -427 250

DE TRANGE UKENE (under 250 000 kr)
- Uke 3 (25.12-31.12): saldo 72 375. Skyldes: banklån 1 240 000 og strøm 112 400, etter lønn og regninger på 450 300 uka før. Over null, men under minstebeløpet.
- Uke 11 (19.02-25.02): saldo -197 250. Skyldes: lønn 307 000 og kommunale avgifter 148 000, etter forskuddsskatt 210 000 uka før. Uten kassekreditt er det ikke dekning for disse utbetalingene.
- Uke 12 (26.02-04.03): saldo -427 250. Skyldes: drift og vedlikehold 230 000, i tillegg til underskuddet fra uke 11.
- Uke 13 (05.03-11.03): saldo -427 250. Ingen nye poster, underskuddet fra uke 12 står.

Merk: budsjettet starter januar med 1 846 i banken, men etter desember er saldoen 72 375 inn i januar. Banklånet 31.12, desemberlønna og desemberregningene står ikke i budsjettet.

HVIS KUNDENE BETALER SENERE
Liavegen Trening (241 800) kommer ikke i perioden · Laveste saldo: -669 050 i uke 12 og 13 · Trange uker:
- Uke 3: 72 375
- Uke 8: 225 950
- Uke 9: 225 950
- Uke 10: 15 950
- Uke 11: -439 050
- Uke 12: -669 050
- Uke 13: -669 050

IKKE MED I PROGNOSEN
- Mva-oppgjøret 10.02 (uke 9): beløp mangler, og om det skal betales eller kommer til gode.
- Sluttfaktura fra entreprenøren for ombyggingen av 2. etasje: beløp og dato mangler. Tilleggene er ikke avklart.
- Drift og vedlikehold: de faktiske datoene mangler. Hele månedsbeløpet ligger i uka med den 1., så ukene kan bli litt bedre enn vist.
- Etter uke 13, og derfor ikke med: AGA 15.03, lønn i mars og renter og avdrag 1 240 000 31.03.

Å SJEKKE DENNE UKA
1. Be regnskapsføreren regne ut mva-oppgjøret som forfaller 10.02: beløp, og om det er til betaling eller til gode. Det ligger rett før uke 11, som allerede er under null.
2. Be entreprenøren om beløp og dato for sluttfakturaen, med tilleggene. Kommer den i februar, treffer den de samme ukene.
3. Avklar med Liavegen Trening hvor mye og når de betaler for 1. kvartal, siden de har spurt om å betale månedlig. Det er forskjellen på 467 750 og 225 950 i uke 8.
