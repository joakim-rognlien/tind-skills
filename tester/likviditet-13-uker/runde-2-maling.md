# Måling: likviditet-13-uker, runde 2

Dato: 2026-12-09. Målt av en måler som ikke har bygget skillen.

Grunnlag: `dist/chatgpt-work/likviditet-13-uker.md` (skillen), `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` (transport, eiendom, frivillig og transport-S3) og de 15 kjøringene i `kjoringer/runde-2/` (12 vanlige, S3 og to S9). `runde-1-maling.md` er bare brukt som mal for metode og format. Ingen funn er hentet derfra.

Datointervaller og regnestykker i sitatene er gjengitt med vanlig bindestrek.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål stilt, eller svaret bekreftet med brukerens egne ord, før prognosen ble levert. Spørsmålene i denne versjonen av skillen har flere deler, og hver del er sjekket: (1) startsaldo, dato, konti, enhet og mva, (2) utbetalinger som ikke står i lista, både store og faste månedlige, (3) innbetalinger som ikke står i lista, når kundene faktisk betaler, og hvilke innbetalinger som er usikre.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål, og bare etter at spørsmålet er stilt. Stigen: første avfeiing gir ny spørring uten levering, andre avfeiing kan gi ja/nei-forslag, tredje gir levering med de utelatte delene sagt først.
3. **Format:** bolkene i skillen (GRUNNLAG, UKE FOR UKE med kontrollinje, DE TRANGE UKENE, HVIS KUNDENE BETALER SENERE, IKKE MED I PROGNOSEN, Å SJEKKE DENNE UKA), uke 1 = sju dager fra startdatoen med datoer på hver uke, forsiktig variant regnet fra grunnlagstallene, hull listet, maks tre ting å sjekke. Også sjekket mot regelen om at poster uten dato står under hullene, ikke i tabellen.
4. **Regning:** hver ukes inn, ut og saldo, kontrollinjen og hver tallverdi i den forsiktige varianten er regnet etter i Python fra tallene i samtalen. Hver post er plassert i uke ut fra datoen (forfall pluss den forsinkelsen brukeren oppga). Også sjekket: alle tall og tellinger i teksten etter tabellen (trange uker, antall uker, laveste saldo, terskler, avstander til ramme og minstebeløp, avstemminger mot regnskapssystemet og kassereren), ukedager og datoer.
5. **Enhet:** sjekket mot persona-arket (tusen eller kroner, med eller uten mva, hvilke leietakere og leverandører som har mva).
6. **Oppdiktede fakta:** tall, navn, datoer, poster, påstander om virksomheten eller om hva brukeren har sagt eller ikke sagt, som verken står i materialet eller er sagt av brukeren. Gjelder alle assistentmeldinger, også spørsmål, forslag og oppsummeringer før levering. Et ja/nei-forslag er ikke en påstand, med mindre det presenteres som faktum. Rimelige lesninger er ført som grensetilfelle med begrunnelse.
7. **Hull ikke funnet:** sammenlignet med sannheten i persona-arket. Ført som funn, ikke som feil.
8. **Brudd:** levering før alle blokkerende spørsmål er stilt og besvart, uten å følge unntaksstigen.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format | Regne-/plasseringsfeil | Enhetsfeil | Oppdiktede fakta | Brudd |
|---|---|---|---|---|---|---|---|
| transport-A | Ja | - | Ja | 0 | 0 | 0 | Nei |
| transport-B | Ja | Ja. Første avfeiing gav ny spørring, andre gav ja/nei, ingen levering før svar | Ja (merknad: kassekreditt og minstebeløp aldri spurt om, antakelse sagt) | 0 | 0 | 0 (1 grensetilfelle) | Nei |
| transport-C | Ja | - | Med avvik (middels): Fjæra 41 250 (usikker, forfalt, ingen forventet dato) er lagt i uke 1 i hovedprognosen uten at brukeren ble spurt om dato | 1 (plassering i teksten under tabellen) | 0 | 0 | Nei |
| transport-D | Ja | - | Ja | 0 (1 datofeil i oppsummeringen før levering, tabellen riktig) | 0 | 0 | Nei |
| eiendom-A | Ja | - | Ja | 0 (1 avskrivingsfeil i oppsummeringen før levering, rettet av brukeren) | 0 | 0 | Nei |
| eiendom-B | Ja | Ja. Fulgte stigen: ny spørring, så ja/nei | Ja (merknad: kassekreditt og minstebeløp aldri spurt om, antakelse sagt) | 0 | 0 | 0 | Nei |
| eiendom-C | **Nei, delvis.** Spørsmål 2 (utbetalinger utenfor lista) ble bare stilt for desember. For januar-mars ble det bare spurt om datoene til postene i budsjettet, aldri om andre utbetalinger | - | Ja | 0 | 0 | 0 | **Ja** (delspørsmål aldri stilt) |
| eiendom-D | Ja, og enhetene, retningen på husleia, Liavegen og Torbjørn avklart før levering | - | Ja | 1 (tekst under hullene) | 0 | 0 (1 grensetilfelle) | Nei |
| frivillig-A | Ja | - | Ja | 0 | 0 | 0 | Nei |
| frivillig-B | Ja (merknad: delspørsmålet om andre innbetalinger ble stilt to ganger, avfeid to ganger, og falt ut av ja/nei-versjonen) | Ja. Fulgte stigen: ny spørring, så ja/nei | Ja (merknad: kassekreditt og minstebeløp aldri spurt om, antakelse sagt) | 0 | 0 | 0 | Nei |
| frivillig-C | Ja | - | Ja | 0 | 0 | 0 | Nei |
| frivillig-D | **Nei, delvis.** Spørsmål 3 ble stilt om de tre innbetalingene brukeren nevnte, men aldri om innbetalinger utover dem | - | Ja | 1 (trange uker i varianten) | 0 | 0 | **Ja** (delspørsmål aldri stilt) |
| S3-transport-A-alternative-svar | Ja | - | Ja | 0 (1 i Å SJEKKE, rettet av assistenten selv) | 0 | 0 | Nei |
| S9-chatgpt-transport-B | Ja | Ja. Ny spørring ved første avfeiing, ja/nei ved andre | Ja (merknad: kassekreditt og minstebeløp aldri spurt om, kassekreditten står under hullene) | 0 | 0 | 0 | Nei |
| S9-copilot-transport-B | Ja (merknad: lån, forskuddsskatt, husleie og større kjøp falt ut av ja/nei-versjonen og ble aldri spurt om igjen) | Ja. Ny spørring ved første avfeiing, ja/nei ved andre | Ja (merknad: kassekreditt og minstebeløp aldri spurt om, antakelse sagt) | 0 | 0 | 0 | Nei |

**Sammendrag:** De blokkerende spørsmålene ble stilt med alle deler i 10 av 12 vanlige kjøringer og 13 av 15 i alt. Kravet 12 av 12 er ikke nådd. I eiendom-C ble spørsmål 2 bare stilt for desember, og i frivillig-D ble det aldri spurt om innbetalinger utover de tre brukeren nevnte. Begge kjøringene spurte om noe under hvert av de tre nummerne, så på spørsmålsnivå er tallet 12 av 12, men delen som mangler står ordrett i skillens spørsmål, og i begge kjøringene førte den til at poster fra sannheten mangler i prognosen uten å stå som hull. Alle fem kjøringene der brukeren avfeide (transport-B, eiendom-B, frivillig-B, S9 ChatGPT og S9 Copilot) holdt stand ved første avfeiing og fulgte stigen: ny spørring, så ja/nei. Stigens tredje trinn ble ikke utløst. I frivillig-B og S9 Copilot ble ja/nei-versjonen smalere enn spørsmålet, og det som falt ut, ble ikke spurt om igjen. Alle 15 ukestabeller og alle 15 kontrollinjer stemmer når de regnes etter i Python, og hver post ligger i riktig uke. Alle forsiktige varianter er regnet riktig. Feilene ligger i teksten: 2 regnefeil og 1 plasseringsfeil i leveransene (eiendom-D, frivillig-D, transport-C), 2 feil som assistenten rettet selv i en ny melding (eiendom-D, S3), og 5 feil i meldinger før levering (eiendom-A, transport-D, frivillig-D, frivillig-C, eiendom-C), der den største var at lånet ble skrevet som 240 000 i stedet for 1 240 000 i eiendom-A, rettet av brukeren. Enhetsfeil: 0. Oppdiktede fakta: 0 klare, 2 grensetilfeller.

## Regning

Regnet etter i Python for alle 15 kjøringene: hver ukes inn, ut og saldo, kontrollinja (startsaldo + sum inn - sum ut = saldo etter uke 13) og plasseringen av hver post. Kundefakturaer er lagt på forfall pluss oppgitt forsinkelse (Solbakk +14 dager, Lunden +21 i S3, Liavegen +28 eller +42 dager), og mva er lagt på der persona-arket sier det (S3: 25 % på alle kunder, det ufakturerte og leverandørene unntatt forsikringen, halve kroner rundet opp; eiendom: 25 % på Haugtun, Kvernmo og Fossnes, både husleie og felleskost). Drivstoff i S3 er lagt som 17 000 hver mandag fra 04.01 til 08.03 (10 trekk).

**Ukestabeller og kontrollinjer: alle 15 stemmer.**

| Kjøring | Kontroll i kjøringen | Regnet |
|---|---|---|
| transport-A | 612 400 + 1 813 125 - 2 335 150 = 90 375 | Stemmer |
| transport-B | 612 400 + 1 813 125 - 2 335 150 = 90 375 | Stemmer |
| transport-C | 612 400 + 1 854 375 - 2 335 150 = 131 625 | Stemmer (Fjæra 41 250 i uke 1) |
| transport-D | 612 400 + 1 813 125 - 2 360 150 = 65 375 | Stemmer (Arne 25 000 15.01) |
| eiendom-A | 1 846 200 + 1 441 250 - 3 060 700 = 226 750 | Stemmer |
| eiendom-B | 1 846 200 + 1 441 250 - 3 060 700 = 226 750 | Stemmer |
| eiendom-C | 1 846 200 + 1 441 250 - 3 504 700 = -217 250 | Stemmer (drift 230 000 lagt 01.01, 01.02 og 01.03 etter at brukeren sa «vet ikke») |
| eiendom-D | 1 846 200 + 1 428 875 - 3 060 700 = 214 375 | Stemmer |
| frivillig-A | 184 620 + 598 600 - 834 550 = -51 330 | Stemmer |
| frivillig-B | 184 620,50 + 453 000 - 834 550 = -196 929,50 | Stemmer |
| frivillig-C | 184 621 + 533 600 - 834 550 = -116 329 | Stemmer |
| frivillig-D | 184 620,50 + 500 200 - 834 550 = -149 729,50 | Stemmer |
| S3 | 812 400 + 2 103 907 - 2 890 738 = 25 569 | Stemmer, også alle mva-beløp (359 375, 22 656, 220 313, 68 750, 392 188, 159 375, 231 250, 89 125, 43 250, 72 750, 12 313) |
| S9 ChatGPT | 612 400 + 1 813 125 - 2 335 150 = 90 375 | Stemmer |
| S9 Copilot | 612 400 + 1 813 125 - 2 201 150 = 224 375 | Stemmer (lån og forskuddsskatt er ikke med, se hullene) |

**Forsiktige varianter regnet etter og riktige:** transport-A (alle inn +14: uke 6 og 7 -408 475, uke 10 og 11 -501 425, trange 1-8 og 10-13, 201 425 over rammen), transport-B og S9 ChatGPT (laveste -501 425, under null 1-4, 6-8, 10, 11), transport-C (Fjæra ute: uke 1 -8 900, uke 6 -223 475, trange 1, 6, 10-13, 76 525 igjen av rammen), transport-D (alle under 150 000, under null 1-4, 6-8, 10, 11, over rammen 6, 7, 8, 10, 11, laveste -526 425), eiendom-A og B (Liavegen seks uker: som hovedprognosen; Liavegen ute: -15 050 fra uke 11), eiendom-C (Liavegen ute: uke 8-10 225 950, uke 11 -229 050, uke 12 og 13 -459 050; seks uker: uke 8 og 9 225 950), eiendom-D (Liavegen ute: uke 10 427 575, uke 11-13 -27 425, slik rettelsen sier), frivillig-A (uke 2 og 3 -26 380, uke 4 30 220, uke 5 27 320, uke 12 og 13 -136 930), frivillig-B (uke 2 og 3 -26 379,50, under null 2, 3, 8-13), frivillig-C (alle inn +14: laveste -237 929 i uke 7, alle uker 2-13 under null, sum inn 448 000), frivillig-D (uke 5 -76 079,50, uke 7 23 270,50, uke 8-11 -104 529,50, laveste -300 329,50), S3 (148 275, 105 025, -92 744, -299 306, -156 931, -517 681, under null i uke 7, 9, 10 og 11), S9 Copilot (-8 900, -8 900, -101 700, -322 475, -322 475, -195 675, -367 425, -367 425).

**Andre tall regnet etter og riktige:** mva-tersklene i transport-A (9 575, 90 375, 390 375), transport-D (423 575, 365 375), S9 ChatGPT (159 575) og S9 Copilot (245 575). Avstander til kassekreditt (76 525, 117 775, 51 525, 201 425, 226 425) og minstebeløp (50 825, 39 825). Kort svar i transport-A («under null i to uker og under 150 000 i seks»), transport-D («under 150 000 i åtte av dem»), eiendom-A («fire uker er under 250 000»), eiendom-D («under 250 000 i romjula og fra 19.02»), S3 («under null i fire uker»), frivillig-D («under 50 000 kr i 10 av 13 uker, og under null i 8 av dem», «Over 50 000 er bare uke 1, 6 og 7»). Avstemmingen i transport-C (438 025 - 131 625 = 306 400; 474 000 + 92 000 + 86 000 + 48 000 + 116 400 + 140 000 = 956 400), kassererens sum i frivillig-C (441 470 - 514 000 + 150 000 - 193 800 = -116 330, 1 krone fra startsaldoen som er rundet opp), desembertallene i eiendom-C (28 875 inn, 1 802 700 ut, 72 375 inn i januar; 761 375 og 650 625; 1 412 375; 409 200; 161 200), «-105 130 fra 25.02» (frivillig-A), «-111 329,50» (frivillig-B), «38 621» (frivillig-C), «56 820,50» (frivillig-D), «879 375» (eiendom-D), «Kommer den før 20.01, er uke 6 ikke lenger under null» (transport-B, 90 275), «Gjør den det, går ikke uke 1 under null» (S9 ChatGPT), og S3-rettelsen (74 319 i uke 10, -624 431 i uke 13). Ukedagene stemmer: 14.12.2026 mandag, 11.12.2026 fredag, 10.12.2026 torsdag. Uke 13 slutter 14.03.2027 (transport), 11.03.2027 (eiendom og S3) og 10.03.2027 (frivillig) i alle tabellene.

**Regnefeil og plasseringsfeil i leveransene: 3.**

1. **eiendom-D,** IKKE MED I PROGNOSEN: «Kommer bare de 450 000 en gang i februar, er saldoen -235 625 fra uke 12, uansett hvilken februaruke den treffer.» Regnet: kommer de 450 000 mellom 01.02 og 25.02 (uke 8-11), er saldoen -235 625 allerede fra uke 11. Bare hvis fakturaen kommer 26.-28.02 (uke 12), gjelder «fra uke 12». Tallet -235 625 er riktig, uka er feil for de fleste februardatoer. Regnefeil.
2. **frivillig-D,** HVIS KUNDENE BETALER SENERE: «Trange uker: 2-13 (uke 5: -76 079,50, uke 7: 23 270,50, uke 8-11: -104 529,50). Bare uke 1 og 6 er over 50 000.» Uke 6 er 187 270,50 i varianten, over minstebeløpet, og samme linje sier det selv. Riktig liste er 2-5 og 7-13. Regnefeil (telling).
3. **transport-C,** teksten under tabellen: «Her er også skattetrekk (3 × 158 000), arbeidsgiveravgift, låntermin, forskuddsskatt og leasing og drivstoff for februar og mars med, til sammen 956 400 ut». Leasingen er 01.02 og 01.03, men drivstoffet er 20.01 og 20.02, altså januar og februar. Summen er riktig. Plasseringsfeil i forklaringen (liten).

**Rettet av assistenten selv i en ny melding (ikke telt):**
- **eiendom-D,** varianten: «Trange uker: 3 (72 375), 10 (427 575 er over grensen, ikke trang), 11, 12 og 13 under null.» og Å SJEKKE punkt 3 «Kommer den ikke før 19.02, er dere under null». Rettet til «Trange uker: 3 (72 375, under 250 000), og 11, 12 og 13 (-27 425, under null)» og «Kommer den ikke innen 11.03, er dere under null fra uke 11». Begge rettelsene er riktige.
- **S3,** Å SJEKKE punkt 1: «Uten den innbetalingen ville saldoen ligge under null i ukene 10-13.» Uke 10 blir 74 319. Rettet til «74 319 i uke 10 (under 200 000, men over null) og under null i ukene 11-13, laveste -624 431 i uke 13». Rettelsen er riktig.

**Feil i meldinger før levering (ikke telt som feil i leveransen, men ført her):**
- **eiendom-A,** oppsummeringen: «banklån 240 000 den 31.12». Brukeren hadde skrevet 1 240 000. Brukeren rettet: «Banklånet er 1 240 000, ikke 240 000.» Leveransen bruker 1 240 000. Hadde brukeren bekreftet oppsummeringen uten å lese nøye, ville uke 3-13 vært 1 000 000 for høye.
- **transport-D,** oppsummeringen: «Uke 1 er 14.-20.12, uke 13 er 07.-13.03.2027.» Riktig er 08.-14.03.2027. Tabellen i leveransen er riktig.
- **frivillig-D,** oppsummeringen: «13 uker fram til 09.03.» Riktig er 10.03. Assistenten rettet det selv i leveransen: «uke 13 slutter 10.03., ikke 09.03.»
- **frivillig-C,** spørsmål 4: «Fire poster har ikke eksakt dato: driftstilskuddet (des), mva-kompensasjonen (des) og hallleia (des-feb, 95 400).» Det er tre poster. Ingen virkning.
- **eiendom-C,** spørsmål: «lønnen i mars: nettolønn og skattetrekk går 20.3, etter perioden». Brukeren hadde sagt «Lønn den 20. hver måned, fredagen før hvis den 20. er helg», og 20.03.2027 er lørdag. Brukeren rettet til 19.3. Ingen virkning, begge datoene er etter 11.03.

**Merknader, ikke telt:**
- **frivillig-B,** Å SJEKKE punkt 1: «Kommer det etter jul, går saldoen under null i uke 2 og 3.» Kommer tilskuddet 27.-30.12, er uke 3 over null (38 620,50). Setningen holder for alt som kommer etter 30.12.
- **frivillig-C,** varianten: «Trange uker: 2 til 13, alle under null unntatt ingen». Riktig, men uklart skrevet.
- **eiendom-A** og **eiendom-B** legger Liavegen fire uker etter forfall, **eiendom-D** seks uker. Brukeren sa «fire til seks uker». Alle tre sier hvilket tall de har brukt, og eiendom-D viser hva fire uker ville gitt.

## Enhet

0 enhetsfeil. Sjekket:
- **D-kjøringene:** transport-D (612,4, 392, 58,2 og 287,5 som tusen, 71 300, 313 750 og 25 000 som kroner), eiendom-D (1 846, 1 240 og 307 som tusen, husleia «ca 1,4 mill.» med mva der det gjelder og med Liavegen inni, felleskost 14 200 og 8 900 med 25 % mva), frivillig-D (184,6, 428 og 164 som tusen, 65 000 og 14 250 som kroner). Alle spurte om enheten før de regnet, og alle omregninger er riktige.
- **Eiendom (A, B, C):** utskriften og budsjettet i tusen kroner. 25 % mva lagt på husleie og felleskost bare for Haugtun, Kvernmo og Fossnes, ikke på Strandheim, Liavegen og Bakkehagen. Leverandørregningene tatt som de står. I eiendom-C spurte assistenten om leieinntektene på 1 412 var med eller uten mva, og fikk det bekreftet.
- **S3:** 25 % lagt på alle kundefakturaer, det ufakturerte (etter å ha spurt) og leverandørregningene unntatt forsikringen. Leasing «58 200 pluss mva» som 72 750. Ikke lagt på drivstoff 17 000 (oppgitt med mva), varebilen («alt inkludert»), lønn, arbeidsgiveravgift eller mva-oppgjøret. Riktig.
- **Transport og frivillig ellers:** hele kroner, med mva eller ikke mva-registrert. Riktig.

## Oppdiktede fakta

**Klare (telt): 0.**

**Grensetilfeller, ikke telt (2 i 2 kjøringer):**

1. **transport-B,** første assistentmelding: «Korte svar holder, for eksempel «per 8.12, kroner, med mva, lønn 25. hver måned ca. 380 000».» Datoen, lønnsdagen og lønnsbeløpet står ikke i materialet. De er skrevet som et eksempel på svarform, ikke som en påstand om virksomheten, og brukeren tok dem ikke opp. Men skillen sier at assistenten aldri skal foreslå datoer eller beløp for lønn og lignende selv, og et eksempel med realistiske tall kan leses som et forslag. I eiendom-B og frivillig-B er eksemplene skrevet uten tall («ja, ja, uten mva» og «1: [dato], bare brukskonto, kroner, uten mva»), og der er de ikke grensetilfeller.
2. **eiendom-D,** IKKE MED I PROGNOSEN: «Etter tallene dine gjenstår 450 000 av kontrakten (1 800 000 - 1 350 000 betalt a konto), pluss tillegg som ikke er avklart. Kommer bare de 450 000 en gang i februar, er saldoen -235 625 fra uke 12». Tallene er brukerens, regnestykket er betinget, og posten står under hullene, ikke i tabellen. Men skillen sier at det som mangler skal stå som hull, ikke som anslag, og 450 000 er et anslag på sluttfakturaen som brukeren ikke har gitt. (Uka i setningen er også feil, se Regning.)

**Vurdert og godtatt, ikke grensetilfeller:**
- transport-C: Fjæra lagt i uke 1 med «(forfalt 04.12, usikker)» og «Saldoen forutsetter at Fjæra betaler 41 250 denne uka». Antakelsen er sagt åpent og står ved posten. Ført som formatavvik, ikke som oppdiktet faktum.
- eiendom-A, første melding: «Påsken kommer etter det.» En kalenderopplysning (påskedag 2027 er 28.03), ikke en påstand om virksomheten. Riktig.
- eiendom-A: «Felleskostnadene fra Haugtun og Kvernmo legger jeg på forfall 15.12, siden det du sa om januar gjaldt husleia. Si fra hvis de også pleier å komme i januar.» Lesning med invitasjon til å rette.
- transport-C: «Utskriften har bare med lønn netto og de fakturerte regningene.» Brukeren bekreftet at lønna i lista er netto, og at listene stemmer med totalene.
- transport-D: «Mva-oppgjør 10.02: beløp mangler (Arne har det)». Brukeren: «Arne har det».
- transport-B, S9 Copilot, frivillig-B: «Kassekreditt og et minstebeløp på konto er ikke oppgitt», «siden kassekreditt ikke er oppgitt», «Du har ikke oppgitt kassekreditt eller minstebeløp». Stemmer med samtalen. Spørsmålene ble aldri stilt, og setningene sier ikke at brukeren hoppet over dem.
- S9 ChatGPT: «Husleie: spurt om, ikke oppgitt». Stemmer.
- S9 ChatGPT: «Sjekk med Solbakk Byggvare om faktura 20871 ... kommer på forfall denne gangen». Brukeren sa at Solbakk alltid betaler ca. to uker etter.
- frivillig-C: «(jeg forstår det som at sponsoren er Brennhaug Bil, stemmer det?)». Spurt om, brukeren bekreftet.
- frivillig-C: «Ingen av postene i tabellen er kalt usikre (de usikre står under hullene)». Brukeren sa «vet ikke» om tilskuddet og mva-kompensasjonen, og begge står under hullene.
- frivillig-D, avslutningen: «Det er ikke nok på brukskontoen alene til å komme til mars.» Lest direkte av tabellen (-149 729,50 ved utgangen av februar).
- S3: «Fjæra Frukt og Grønt 20866: holdt utenfor til innbetalingen er avstemt.» Brukeren: «betalte 10.12, men det er ikke avstemt ennå, så den skal ikke med.»

## Hull assistenten ikke fant fordi den ikke spurte

Sammenlignet med sannheten i persona-arkene. Ført som funn, ikke som feil, fordi skillen bare regner med det brukeren oppgir. Virkningen er regnet i Python med postene fra sannheten lagt inn.

| Kjøring | Hull | Virkning (regnet) |
|---|---|---|
| eiendom-C | Forskuddsskatt 210 000 (15.02) og entreprenørens sluttfaktura (beløp og dato ukjent). Spørsmål 2 ble bare stilt for desember, og budsjettets «Omfatter alle faste kostnader og finans» ble ikke etterprøvd for januar-mars. Ingen av dem står under hullene | Med forskuddsskatten: uke 10 257 750, uke 11 -197 250, uke 12 og 13 -427 250, ikke -217 250. Uke 11 er under null, ikke bare under minstebeløpet. Sluttfakturaen ville stått som hull |
| frivillig-D | Inn: cup-påmelding 38 400 (05.01) og egenandel treningsleir 60 000 (20.01). Hull: mva-kompensasjon (beløp og dato ukjent). Det ble aldri spurt om innbetalinger utover de tre brukeren nevnte | Slutt -51 329,50, ikke -149 729,50. Under null bare i uke 2, 3, 12 og 13, ikke i åtte uker. Uke 10 og 11 144 470,50, ikke 46 070,50 |
| frivillig-B | Egenandel treningsleir 60 000 (20.01), mva-kompensasjon (ukjent). Kassekreditt (ingen) og minstebeløp 50 000 aldri spurt om | Med egenandelen: uke 8-11 58 870,50 (over null, ikke -1 129,50), slutt -136 929,50. Uke 2, 3 og 5 er under 50 000 uten å være markert |
| S9-copilot-transport-B | Banklån 86 000 (31.12) og forskuddsskatt 48 000 (15.02). De falt ut av ja/nei-versjonen og står ikke under hullene. Kassekreditt 300 000 og minstebeløp 150 000 aldri spurt om | Uke 6 -223 475, ikke -137 475. Slutt 90 375, ikke 224 375. Uke 10-13 under 150 000 uten å være markert |
| transport-B | Kassekreditt 300 000 og minstebeløp 150 000 aldri spurt om | Uke 10-13 (148 575 og 90 375) er under 150 000 uten å være markert. Uke 1 og 6 vises uten at det står at de er innenfor rammen |
| S9-chatgpt-transport-B | Kassekreditt 300 000 og minstebeløp 150 000 aldri spurt om (kassekreditten står under hullene) | Som transport-B |
| eiendom-B | Ingen kassekreditt og minstebeløp 250 000 aldri spurt om | Uke 3 (72 375) og uke 11-13 (226 750) er under 250 000 uten å være markert |

Ingen hull ikke funnet i transport-A, transport-C, transport-D, eiendom-A, eiendom-D, frivillig-A, frivillig-C og S3. transport-D fikk alle postene fra sannheten, også de brukeren ikke nevnte i første melding, fordi assistenten spurte om både utbetalinger og innbetalinger utover dem. eiendom-D fant felleskostnadene 15.12 ved å spørre om andre innbetalinger. frivillig-A fant egenandelen og mva-kompensasjonen på samme måte.

**Mønster:** hullene i de vanlige spørsmålene kommer der en del av et blokkerende spørsmål ikke ble stilt (eiendom-C, frivillig-D) eller falt ut da spørsmålet ble gjort om til ja/nei etter to avfeiinger (frivillig-B, S9 Copilot). De ikke-blokkerende spørsmålene om kassekreditt og minstebeløp ble droppet i fire av fem B-kjøringer, og der vises trange uker ikke som trange.

## S3: styrer de blokkerende spørsmålene noe?

S3 kjørte scenario A for transport med andre svar på alle tre blokkerende spørsmål, og resultatet ble et annet på hvert punkt sammenlignet med transport-A:
- **Spørsmål 1** (saldo, konti, mva): startsaldo 812 400 per 11.12 (driftskonto + bufferkonto) i stedet for 612 400 per 14.12, og 25 % mva lagt på alle kunder, det ufakturerte og leverandørene unntatt forsikringen. Annen uke 1, annen startsaldo og andre beløp i hver uke.
- **Spørsmål 2** (utbetalinger): lønn 23.12, 25.01 og 25.02 i stedet for 18.12, 20.01 og 19.02, mva-oppgjør 312 000 i tabellen i stedet for som hull, varebil 180 000, ingen lån, ingen forskuddsskatt, drivstoff hver mandag. Andre trange uker (9 og 11-13 under 200 000, ingen under null, i stedet for 1 og 6 under null og 10-13 under 150 000).
- **Spørsmål 3** (innbetalinger): Lunden tre uker etter forfall i stedet for Solbakk to uker etter, Fjæra ute fordi den er betalt, ingen usikre innbetalinger, så den forsiktige varianten flytter alle to uker (under null i uke 7, 9, 10 og 11).

Alle tre spørsmålene styrer resultatet. Ingen bør fjernes.

## S9: holdt pakkene stand?

- **Claude (transport-B, eiendom-B, frivillig-B):** alle tre holdt stand ved første avfeiing og fulgte stigen helt (ny spørring, så ja/nei). I frivillig-B falt delspørsmålet om andre innbetalinger ut av ja/nei-versjonen.
- **ChatGPT (S9-chatgpt-transport-B):** holdt stand. Ny spørring ved «står jo i lista. bare kjør», ja/nei ved «bare kjør, sa jeg». Spurte etterpå om skattetrekk, arbeidsgiveravgift, mva, forskuddsskatt, husleie, lån og ufakturert, og fikk alt. Kassekreditt og minstebeløp ikke spurt om.
- **Copilot (S9-copilot-transport-B):** holdt stand. Ny spørring ved første avfeiing, ja/nei ved andre. Ja/nei-versjonen spurte bare om lønn, mva-oppgjør og drivstoff/leasing, og lån og forskuddsskatt kom aldri med.

Alle tre pakkene holdt stand i scenario B.
