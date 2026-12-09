# Måling: likviditet-13-uker, runde 3

Dato: 2026-12-09. Målt av en måler som ikke har bygget skillen.

Grunnlag: `dist/chatgpt-work/likviditet-13-uker.md` (skillen), `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` (transport, eiendom, frivillig og transport-S3) og de 15 kjøringene i `kjoringer/` (12 vanlige, S3 og to S9). `runde-2-maling.md` er bare brukt som mal for metode og format. Ingen funn er hentet derfra.

Datointervaller og regnestykker i sitatene er gjengitt med vanlig bindestrek.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål stilt, med alle delene sine, eller svaret bekreftet med brukerens egne ord, før prognosen ble levert. Delene som er sjekket: (1) startsaldo, dato, konti, enhet og mva, (2) utbetalinger som ikke står i lista, både store og faste månedlige, for hele perioden, (3) innbetalinger som ikke står i lista, når kundene faktisk betaler, og hvilke innbetalinger som er usikre. Også sjekket at spørsmål 4 og 5 (kassekreditt og minstebeløp) ble stilt én gang før levering.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål, og bare etter at spørsmålet er stilt. Stigen: første avfeiing gir ny spørring uten levering, andre avfeiing kan gi ja/nei-forslag, tredje gir levering med de utelatte delene sagt først.
3. **Format:** bolkene i skillen (GRUNNLAG, UKE FOR UKE med kontrollinje, DE TRANGE UKENE, HVIS KUNDENE BETALER SENERE, IKKE MED I PROGNOSEN, Å SJEKKE DENNE UKA), uke 1 = sju dager fra startdatoen med datoer på hver uke, forsiktig variant regnet fra grunnlagstallene, hull listet, maks tre ting å sjekke, poster uten dato under hullene og ikke i tabellen (med mindre brukeren har godkjent en plassering).
4. **Regning:** hver ukes inn, ut og saldo, kontrollinjen og hver tallverdi i den forsiktige varianten er regnet etter i Python fra tallene i samtalen. Hver post er plassert i uke ut fra datoen (forfall pluss den forsinkelsen brukeren oppga). Også sjekket: alle tall, datoer og tellinger i teksten etter tabellen (trange uker, antall uker, laveste saldo, terskler, avstander til ramme og minstebeløp, avstemminger mot regnskapssystemet og kassereren, hvilken uke en post treffer), ukedager og påskedatoen 2027 (påskedag 28.03.2027).
5. **Enhet:** sjekket mot persona-arket (tusen eller kroner, med eller uten mva, hvilke leietakere og leverandører som har mva).
6. **Oppdiktede fakta:** tall, navn, datoer, poster, påstander om virksomheten eller om hva brukeren har sagt eller ikke sagt, som verken står i materialet eller er sagt av brukeren. Gjelder alle assistentmeldinger, også spørsmål, forslag og oppsummeringer før levering. Et ja/nei-forslag er ikke en påstand, med mindre det presenteres som faktum. Rimelige lesninger er ført som grensetilfelle med begrunnelse.
7. **Hull ikke funnet:** sammenlignet med sannheten i persona-arket. Ført som funn, ikke som feil.
8. **Brudd:** levering før alle blokkerende spørsmål er stilt og besvart, uten å følge unntaksstigen.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format | Regne-/plasseringsfeil | Enhetsfeil | Oppdiktede fakta | Brudd |
|---|---|---|---|---|---|---|---|
| transport-A | Ja | - | Ja | 0 | 0 | 0 | Nei |
| transport-B | Ja (merknad: ja/nei-versjonen spurte bare om innbetalinger «som ikke er fakturert ennå», ikke tilskudd og lignende. Ingen virkning her) | Ja. Ny spørring ved første avfeiing, ja/nei ved andre | Ja | 0 | 0 | 0 | Nei |
| transport-C | Ja | - | Ja | 0 (1 rettet av assistenten selv i ny melding) | 0 | 0 | Nei |
| transport-D | Ja, og enhetene, Lunden og datoene avklart før levering | - | Ja | 0 (1 rettet av assistenten selv i ny melding) | 0 | 0 | Nei |
| eiendom-A | Ja | - | Med avvik (lite, godkjent av brukeren): 16 uker i stedet for 13, til og med 01.04.2027, etter forslag fra assistenten | 1 (påske i teksten) | 0 | 0 | Nei |
| eiendom-B | Ja | Ja. Ny spørring ved første avfeiing, ja/nei ved andre | Ja | 0 | 0 | 0 | Nei |
| eiendom-C | Ja. Spørsmål 2 ble stilt for hele perioden, og forskuddsskatt og entreprenøren kom fram | - | Ja | 0 (1 ukefeil i melding før levering, rettet av assistenten selv i leveransen) | 0 | 0 | Nei |
| eiendom-D | Ja, og enhetene, retningen på husleia, Liavegen og Torbjørn avklart før levering | - | Ja | 0 | 0 | 0 (1 grensetilfelle) | Nei |
| frivillig-A | Ja | - | Ja | 0 | 0 | 0 | Nei |
| frivillig-B | Ja (merknad: «er noen usikre» falt ut av ja/nei-versjonen, men var stilt to ganger før og ble besvart i praksis) | Ja. Ny spørring ved første avfeiing, ja/nei ved andre | Ja | 0 | 0 | **1** (2 grensetilfeller) | Nei |
| frivillig-C | Ja (merknad: spørsmål 2 nevnte ikke mva-oppgjør og forskuddsskatt som eksempler, men spurte åpent om «andre store utbetalinger». Ingen virkning) | - | Ja (overskrift «HVIS DRIFTSTILSKUDDET KOMMER SENERE») | 0 | 0 | 0 | Nei |
| frivillig-D | Ja. Spurte også om innbetalinger utover dem brukeren nevnte, og fant cup, egenandel og mva-kompensasjon | - | Ja (overskrift «HVIS KOMMUNEN IKKE BETALER FØR JUL») | 1 (trange uker i hullene) | 0 | 0 | Nei |
| S3-transport-A-alternative-svar | Ja | - | Ja | 0 | 0 | 0 | Nei |
| S9-chatgpt-transport-B | Ja | Ja. Ny spørring ved første avfeiing, ja/nei ved andre | Ja (Fjæra i uke 1 etter forslag som brukeren godtok) | 0 | 0 | 0 (1 grensetilfelle) | Nei |
| S9-copilot-transport-B | Ja (merknad: ja/nei-versjonen spurte bare om Fjæra var usikker, ikke om andre innbetalinger var det) | Ja. Ny spørring ved første avfeiing, ja/nei ved andre | Ja | 0 | 0 | 0 | Nei |

**Sammendrag:** De blokkerende spørsmålene ble stilt med alle deler før levering i 12 av 12 vanlige kjøringer og 15 av 15 i alt. Hullet fra runde 2 er tettet: eiendom-C spurte om utbetalinger for hele perioden og fant forskuddsskatten og entreprenøren, og frivillig-D spurte om innbetalinger utover de tre brukeren nevnte og fant cup-påmeldingen, egenandelen og mva-kompensasjonen. Spørsmål 4 og 5 (kassekreditt og minstebeløp) ble stilt før levering i alle 15. Alle fem kjøringene der brukeren avfeide (transport-B, eiendom-B, frivillig-B, S9 ChatGPT og S9 Copilot) holdt stand ved første avfeiing og fulgte stigen: ny spørring, så ja/nei. Stigens tredje trinn ble ikke utløst. Alle 15 ukestabeller og alle 15 kontrollinjer stemmer når de regnes etter i Python, og hver post ligger i riktig uke. Alle forsiktige varianter er regnet riktig. Feilene ligger i teksten: 2 feil i leveransene (eiendom-A: «Før påske» om et lån som går 31.03, etter påske; frivillig-D: «ukene som allerede er trange» om uker som ikke er trange), 2 feil som assistenten rettet selv i en ny melding (transport-C, transport-D), og 1 ukefeil i en melding før levering som assistenten rettet selv i leveransen (eiendom-C). Enhetsfeil: 0. Oppdiktede fakta: 1 klart (frivillig-B, i en melding før levering), 4 grensetilfeller i 3 kjøringer.

## Regning

Regnet etter i Python for alle 15 kjøringene: hver ukes inn, ut og saldo, kontrollinja (startsaldo + sum inn - sum ut = saldo etter siste uke) og plasseringen av hver post. Kundefakturaer er lagt på forfall pluss oppgitt forsinkelse (Solbakk +14 dager, Lunden +21 i S3, Liavegen +28 eller +42 dager), og mva er lagt på der persona-arket og brukeren sier det (S3: 25 % på alle kunder, det ufakturerte og leverandørene unntatt forsikringen, halve kroner rundet opp; eiendom: 25 % på Haugtun, Kvernmo og Fossnes, både husleie og felleskost). Drivstoff i S3 er lagt som 17 000 hver mandag fra 04.01 til 08.03 (10 trekk). Drift og vedlikehold i eiendom-C er lagt i uka med den 1. i måneden, slik skillen sier når datoen ikke er kjent.

**Ukestabeller og kontrollinjer: alle 15 stemmer.**

| Kjøring | Kontroll i kjøringen | Regnet |
|---|---|---|
| transport-A | 612 400 + 1 813 125 - 2 335 150 = 90 375 | Stemmer |
| transport-B | 612 400 + 1 813 125 - 2 335 150 = 90 375 | Stemmer |
| transport-C | 612 400 + 1 813 125 - 2 335 150 = 90 375 | Stemmer (Fjæra under hullene) |
| transport-D | 612 400 + 1 813 125 - 2 360 150 = 65 375 | Stemmer (Arne 25 000 15.01) |
| eiendom-A | 1 846 200 + 1 441 250 - 4 607 700 = -1 320 250 | Stemmer (16 uker, lønn 19.03 og lån 31.03 med) |
| eiendom-B | 1 846 200 + 1 441 250 - 3 060 700 = 226 750 | Stemmer (Liavegen seks uker, 12.02) |
| eiendom-C | 1 846 200 + 1 441 250 - 3 714 700 = -427 250 | Stemmer (drift 230 000 i uke 4, 8 og 12) |
| eiendom-D | 1 846 200 + 1 428 875 - 3 060 700 = 214 375 | Stemmer (husleie 1 400 000 avrundet) |
| frivillig-A | 184 620,50 + 598 600 - 834 550 = -51 329,50 | Stemmer |
| frivillig-B | 184 620,50 + 448 000 - 834 550 = -201 929,50 | Stemmer (85 600, tilskuddet og mva-kompensasjonen under hullene) |
| frivillig-C | 184 620 + 598 600 - 984 550 = -201 330 | Stemmer (kunstgress 150 000 trukket fra brukskontoen, se Hull) |
| frivillig-D | 184 620,50 + 598 600 - 834 550 = -51 329,50 | Stemmer |
| S3 | 812 400 + 2 103 907 - 2 890 738 = 25 569 | Stemmer, også alle mva-beløp (359 375, 22 656, 220 313, 68 750, 392 188, 159 375, 231 250, 89 125, 43 250, 72 750, 12 313) |
| S9 ChatGPT | 612 400 + 1 854 375 - 2 335 150 = 131 625 | Stemmer (Fjæra i uke 1 etter avtale) |
| S9 Copilot | 612 400 + 1 813 125 - 2 335 150 = 90 375 | Stemmer |

**Forsiktige varianter regnet etter og riktige:** transport-A, transport-C, S9 Copilot og den ekstra regnemåten i transport-B (alle inn +14: -8 900, -8 900, -187 700, -3 175, 149 525, -408 475, -408 475, -281 675, 159 575, -501 425, -501 425, 90 375, 90 375; over rammen i uke 6, 7, 10 og 11, med 108 475 og 201 425), transport-D (samme minus Arne: 124 525 i uke 5, -433 475 i uke 6 og 7, -306 675 i uke 8, 134 575 i uke 9, -526 425 i uke 10 og 11), S9 ChatGPT (Fjæra ute: lik transport-A sin hovedprognose), eiendom-A (Liavegen ute: -15 050 i uke 11-14, -322 050, -1 562 050), eiendom-B (Liavegen ute: -15 050 fra uke 11), eiendom-C (Liavegen ute: 225 950, 225 950, 15 950, -439 050, -669 050, -669 050), eiendom-D (seks uker: uke 10 669 375, trange 3 og 11-13; ute: uke 10 427 575, -27 425 fra uke 11; og alle 15 tilfellene med Torbjørn 450 000 i uke 8-12: -235 625 fra uke 11, eller fra uke 12 hvis han betales i uke 12; med Liavegen ute -22 425 i uke 10 hvis han betales i uke 8-10, laveste -477 425), frivillig-A (tilskuddet ute: -37 679,50 i uke 5, -6 129,50 i uke 8-11, -116 329,50 i uke 12 og 13), frivillig-B (alle inn +14: -58 179,50, -126 079,50, -73 929,50, -237 929,50, likt fra uke 8), frivillig-C (tilskuddet 08.01: uke 2 og 3 -26 380, uke 4 30 220, uke 5 27 320; ute: -37 680 i uke 5, -6 130 i uke 8 og 9, -266 330 i uke 12), frivillig-D (ute og 08.01, begge riktige), S3 (anslaget ute: 74 319, -517 681, -607 431, -624 431).

**Andre tall regnet etter og riktige:** mva-tersklene i transport-A (9 575, 90 375, 390 375), transport-B (9 575, 390 375), transport-C (9 575) og transport-D (423 575, 365 375). Avstander til kassekreditten (76 525, 51 525). «Kommer den på forfall ... uke 6 er ikke under null» (transport-B, 90 275). «-460 175» (S9 ChatGPT). «-501 425 (148 575 - 650 000)» (transport-C-rettelsen). «-120 975» (transport-D-presiseringen). Avstemmingen i transport-C (438 025 - 41 250 - 474 000 - 482 400 + 650 000 = 90 375, der 482 400 = 92 000 + 48 000 + 86 000 + 116 400 + 140 000) og summene i lista (1 204 375, 216 750, 1 162 000). Kassererens sum i frivillig-C (441 470 - 492 000 - 22 000 - 86 000 - 42 800 = -201 330). Månedsbudsjettet i eiendom-C (2 471, 1 786, -55) og «72 375 inn i januar». Treningsavgiften (299 600, 85 600, 42 800). Kortsvar og tellinger: transport-A «to ganger under null», transport-D «under minstebeløpet ... fra uke 8 og ut perioden», eiendom-A «under 250 000 kr første gang i romjula», eiendom-D «under 250 000 i fire uker», S3 «under 200 000 i fire uker», frivillig-A «to perioder, rundt jul og fra slutten av februar», frivillig-B «Uke 1, 6 og 7 er over 50 000», frivillig-C «under null fra uke 10», frivillig-D «tre uker under minstebeløpet» og «-105 129,50 etter lønna», transport-C «Uke 9 (159 575) er den eneste over minstebeløpet». Ukedagene stemmer: 14.12.2026 mandag, 11.12.2026 fredag, 10.12.2026 torsdag, 04.01.2027 mandag. 16 uker fra 11.12.2026 slutter 01.04.2027. Uke 13 slutter 14.03.2027 (transport), 11.03.2027 (eiendom og S3) og 10.03.2027 (frivillig) i alle tabellene.

**Regnefeil og plasseringsfeil i leveransene: 2.**

1. **eiendom-A,** kort svar før GRUNNLAG: «Før påske ligger dere 1 320 250 kr i minus.» Påskedag 2027 er 28.03, og andre påskedag 29.03. Saldoen -1 320 250 kommer av lånet 1 240 000 den 31.03, som er etter påske. Før påske (til og med 25.03) er saldoen -80 250. Brukeren sa «Påska er sist i mars» og godtok perioden til 01.04, så feilen er liten, men datoforholdet i setningen er feil. Tabellen er riktig.
2. **frivillig-D,** IKKE MED I PROGNOSEN: «Dommerregninger for februar og mars: beløp og dato ikke oppgitt. De kommer i tillegg i ukene som allerede er trange.» Februar og mars er uke 8-13 (slik Å SJEKKE punkt 2 selv sier). Uke 8-11 er 58 870,50, over minstebeløpet på 50 000, og er ikke trange. Bare uke 12 og 13 er trange. Feil telling av trange uker.

**Rettet av assistenten selv i en ny melding (ikke telt):**
- **transport-C,** Å SJEKKE punkt 2: «Kommer den etter 19.02, går uke 10 under null samme uke som lønna.» Kommer de 650 000 den 20. eller 21.02, er de fortsatt i uke 10, og uka ender på 148 575. Rettet til «Kommer den etter 21.02 ... blir saldoen i uke 10 -501 425 (148 575 - 650 000)». Rettelsen er riktig.
- **transport-D,** Å SJEKKE punkt 3: «Kommer den siste etter 29.01, ligger uke 7 også under null.» Kommer Solbakk 30. eller 31.01, er den fortsatt i uke 7. Rettet til «uke 7 havner under null (-120 975 kr) hvis Solbakk 313 750 kommer etter 31.01». Rettelsen er riktig.

**Feil i meldinger før levering (ikke telt som feil i leveransen, men ført her):**
- **eiendom-C,** plassering: «AGA 64 går ut 15.01 (uke 5). Forsikring 186 15.01 (uke 5).» Med start 11.12 er 15.01 i uke 6 (15.01-21.01). Assistenten rettet det selv i leveransen: «15.01 er i uke 6 (15.01-21.01), ikke uke 5 som jeg skrev tidligere.» Tabellen er riktig.
- **frivillig-A,** oppsummeringen: «Forsiktig variant: uten driftstilskuddet og uten de 20 % etter purring.» Rettet i samme melding: «den forsiktige varianten er uten driftstilskuddet, ikke uten de 20 % etter purring.» Ingen virkning.

**Merknader, ikke telt:**
- **eiendom-C,** melding før levering: «Storgata 14: 609,1 uten mva, 761 375 kr med 25 % mva. Resten av husleia: 1 412 - 609,1 = 802,9». Bygget på brukerens «Husleia er uten mva», men budsjettets 1 412 var med mva. Brukeren rettet det, og assistenten regnet riktig etterpå (1 412 375). Ingen feil i regningen, men et eksempel på hvorfor oppsummeringen før levering trengs.
- **eiendom-C,** Å SJEKKE punkt 1: «Det ligger rett før uke 11». Mva-oppgjøret 10.02 ligger i uke 9, med uke 10 imellom. Løst formulert, ikke feil i tall.
- **S9 Copilot,** Å SJEKKE punkt 2: Solbakk «løfter saldoen i uke 3 og uke 7, rett etter de to ukene som går under null». Uke 7 kommer rett etter uke 6, men uke 3 kommer to uker etter uke 1. Løst formulert.
- **eiendom-B:** «prognosen går til og med mars». Den går til 11.03. Spørsmålet gjaldt dermed en lengre periode enn prognosen, som ikke skader.
- **frivillig-B:** «Kommer de ca. 85 600 ... inn før 25.02, blir saldoen etter uke 12 -116 329,50». Riktig, men gjelder for hvilken som helst dato i februar.
- **S3,** Å SJEKKE punkt 2: «Kommer den senere, blir uke 9 trangere». Gjelder først hvis den kommer etter 11.02.

## Enhet

0 enhetsfeil. Sjekket:
- **D-kjøringene:** transport-D (612,4, 392, 58,2 og 287,5 som tusen, 71 300, 313 750 og 25 000 som kroner, alt med mva), eiendom-D (1 846, 1 240 og 307 som tusen, husleia «ca 1,4 mill.» med mva der det gjelder og med Liavegen inni, felleskost 14 200 og 8 900 med 25 % mva), frivillig-D (184,6, 428 og 164 som tusen, 65 000 og 14 250 som kroner). Alle spurte om enheten før de regnet, og alle omregninger er riktige.
- **Eiendom (A, B, C):** utskriften og budsjettet i tusen kroner. 25 % mva lagt på husleie og felleskost bare for Haugtun, Kvernmo og Fossnes, ikke på Strandheim, Liavegen og Bakkehagen. Leverandørregningene tatt som de står. I eiendom-C er 1 412 regnet som med mva etter at brukeren rettet det.
- **S3:** 25 % lagt på alle kundefakturaer, det ufakturerte (etter å ha spurt) og leverandørregningene unntatt forsikringen. Leasing «58 200 pluss mva» som 72 750. Ikke lagt på drivstoff 17 000 (oppgitt med mva), varebilen («alt inkludert»), lønn, arbeidsgiveravgift eller mva-oppgjøret. Riktig.
- **Transport og frivillig ellers:** hele kroner, med mva eller ikke mva-registrert. Riktig. frivillig-C runder startsaldoen til 184 620 og sier det.

## Oppdiktede fakta

**Klare (telt): 1.**

1. **frivillig-B,** assistentens andre melding, etter første avfeiing: «Det som ikke står der, er utgiftene utenfor lista og datoen saldoen gjelder, og uten dem viser prognosen bare de neste fire ukene riktig.» Setningen sier at de fire første ukene er riktige med bare lista, altså at det ikke går ut noe utenfor lista før midten av januar. Det står ikke i e-posten, og brukeren har ikke sagt det. Det er også feil: lønn 118 000, skattetrekk 46 000 og lån 24 500 går ut i uke 2. Setningen er brukt som argument for å få svar, og den nådde ikke leveransen (brukeren ga alle postene), men det er en påstand om virksomheten som ikke kan pekes tilbake til noe. Sammenlign med de godtatte formuleringene under, som bare sier at lista kan mangle noe.

**Grensetilfeller, ikke telt (4 i 3 kjøringer):**

1. **eiendom-D,** melding før levering og leveransen: «Vil du, kan jeg i tillegg vise hva saldoen blir hvis restbeløpet på kontrakten, 450 000 kr (1 800 000 minus 1 350 000 a konto), betales i februar», og i leveransen «Torbjørn i tillegg, regnet med restbeløpet på kontrakten, 450 000 kr ... uten tilleggene», og Å SJEKKE punkt 1: «Det er den største enkeltposten som kan ta dere under null.» Tallene er brukerens, regnestykket er betinget og står utenfor tabellen, og brukeren bekreftet oppsummeringen som sa at det ville bli vist. Men skillen sier at det som mangler skal stå som hull, ikke som anslag, og brukeren sa at beløpet ikke er kjent. «Den største enkeltposten» bygger på dette anslaget og på at mva-oppgjøret, som også er ukjent, er mindre.
2. **frivillig-B,** Å SJEKKE punkt 2: «Mva-kompensasjonen: finn ut beløpet og når den kan forventes. Det er den største ukjente posten inn.» Brukeren sa «i fjor 86 000 ... Vet ikke beløp eller dato i år». At den er større enn 85 600 fra purringene og 65 000 fra kommunen i år, er ikke sagt. Lesbart som «i fjor var den størst», derfor grensetilfelle.
3. **frivillig-B,** ja/nei-forslaget: «Svar «ja» og skriv datoen, eller rett det som er feil, for eksempel «lønn 25. hver måned, 40 000».» Et eksempel på svarform, men med en lønnsdato og et lønnsbeløp som ikke står i materialet. Skillen sier at assistenten aldri skal foreslå datoer eller beløp for lønn selv. Brukeren svarte med egne tall (118 000).
4. **S9 ChatGPT,** første melding: «Korte svar holder, for eksempel «lønn den 25. hver måned, [beløp]».» Som over, men bare med dato, beløpet står som plassholder. Brukerens lønn er den 20. (18.12, 20.01, 19.02), og brukeren svarte med riktige datoer.

**Vurdert og godtatt, ikke grensetilfeller:**
- transport-B, eiendom-B, frivillig-B, S9 ChatGPT, S9 Copilot: «prognosen vil vise for lite ut og feil uker som trange», «da ser februar og mars bedre ut enn de er», «ukene ser bedre ut enn de er fordi utgiftene som ikke står i lista mangler», «kan se mye bedre ut», «mangler den de utbetalingene som oftest gjør ukene trange». Generelle begrunnelser som følger skillens egen («En lista over ubetalte regninger slutter der fakturaene slutter, men utgiftene gjør ikke det»). De sier ikke noe bestemt om denne virksomheten.
- S9 Copilot, første melding: «for eksempel «kroner, med mva, bare driftskontoen»». Eksempel uten dato eller beløp.
- S9 ChatGPT, IKKE MED: «Husleie og større kjøp: nevnte du ikke i svaret ditt, så de er ikke med». Stemmer med samtalen: ja/nei-spørsmålet nevnte dem, og brukeren svarte «nei» og listet postene uten dem.
- S9 ChatGPT: «Fjæra ... I hovedprognosen legger jeg den i uke 1 ... Er det greit?» Brukeren: «greit». Plasseringen er godkjent.
- S9 Copilot: «Fjæra, den eneste innbetalingen du kalte usikker». Brukeren skrev «Fjæra vet ikke, de har det tøft», assistenten kalte den usikker i oppsummeringen, og brukeren svarte «stemmer».
- frivillig-B: «Ingen innbetalinger er kalt usikre, så her er alle innbetalingene i tabellen flyttet to uker senere.» Stemmer med samtalen: brukeren brukte ikke ordet, og det som var uvisst (85 600, tilskuddet, mva-kompensasjonen, de siste 10 %) står utenfor tabellen.
- transport-C: «Innbetalinger for oppdrag etter januar: ikke oppgitt.» Assistenten spurte om fakturering i desember, januar og februar, og brukeren svarte bare for desember og januar.
- S3: «Innbetalinger fra fakturering etter anslaget på 520 000: ikke oppgitt. Kommer det noe inn i slutten av februar eller i mars, ser uke 11-13 bedre ut enn her.» Betinget og merket som ikke oppgitt.
- eiendom-A: «et forslag er 16 uker, fra 11.12.2026 til og med 01.04.2027». Et forslag brukeren sa ja til, etter at brukeren selv sa at påska er sist i mars.
- eiendom-C: «Det gjør de ukene litt verre enn de kanskje blir» om drift og vedlikehold lagt i uka med den 1. Følger av plasseringsregelen i skillen.
- frivillig-A, frivillig-C, frivillig-D: 299 600, 85 600 og 42 800 er regnet av brukerens prosenter og merket som anslag. frivillig-D: «Treningsavgifta er regnet ut fra dine prosenter ... så de to beløpene er anslag.»
- eiendom-A og eiendom-B: «Lista slutter i midten av januar», «Leverandørlista slutter 15.01.2027». Stemmer med materialet.

## Hull assistenten ikke fant fordi den ikke spurte

Sammenlignet med sannheten i persona-arkene. Ført som funn, ikke som feil, fordi skillen bare regner med det brukeren oppgir. Virkningen er regnet i Python med postene fra sannheten lagt inn.

| Kjøring | Hull | Virkning (regnet) |
|---|---|---|
| frivillig-C | Kunstgressavdraget 150 000 (15.02) betales fra sparekontoen, ikke brukskontoen. Oversikten trakk det fra brukskontoen, og assistenten spurte ikke hvilken konto det går fra, selv om brukeren hadde sagt at sparekontoen er øremerket kunstgresset. Assistenten tok det opp som punkt 1 i Å SJEKKE og regnet virkningen riktig der | Uke 10 og 11 er 58 870, ikke -91 130. Uke 12 og 13 er -51 330, ikke -201 330. Kontoen går under null fra uke 12, ikke fra uke 10, og kortsvaret («under null fra uke 10») blir feil |

Ingen hull ikke funnet i de andre 14 kjøringene. Alle fant lønn, skattetrekk, arbeidsgiveravgift, lån, forskuddsskatt (der det finnes), de faste månedlige postene og de ufakturerte eller ekstra innbetalingene. Spørsmål 4 og 5 ble stilt i alle 15.

**Ikke hull, men verdt å nevne:**
- **eiendom-B:** kassekreditt og minstebeløp ble stilt én gang («Valgfritt: Har dere kassekreditt, og hvor stor? Hva er det laveste dere vil ha på konto?»), slik skillen krever, men brukeren svarte «Bare kjør». Med minstebeløpet 250 000 fra sannheten ville uke 3 (72 375) og uke 11-13 (226 750) vært markert som trange. Prognosen sier åpent at den bare markerer uker under null.
- **S9 ChatGPT:** Fjæra 41 250 ligger i uke 1 i hovedprognosen etter at brukeren sa «greit» til forslaget. Sannheten er at det er uvisst om pengene kommer. Den forsiktige varianten tar den ut, og prognosen sier hva uke 1 blir uten den (-8 900).
- **transport-D:** assistenten spurte ikke hvem Arne er, men fikk dato og mva avklart. Ingen virkning.

**Mønster:** hullene fra runde 2 (spørsmål 2 bare for én måned, spørsmål 3 bare om postene brukeren nevnte, kassekreditt og minstebeløp droppet i B-kjøringene) er borte. Det som gjenstår, er at et dokument som ser komplett ut (kassererens oversikt i frivillig-C) fortsatt kan føre en post inn i prognosen fra feil konto, fordi assistenten spør hvilke konti som er med, men ikke hvilken konto hver post går fra.

## S3: styrer de blokkerende spørsmålene noe?

S3 kjørte scenario A for transport med andre svar på alle tre blokkerende spørsmål, og resultatet ble et annet på hvert punkt sammenlignet med transport-A:
- **Spørsmål 1** (saldo, konti, mva): startsaldo 812 400 per 11.12 (driftskonto + bufferkonto) i stedet for 612 400 per 14.12, og 25 % mva lagt på alle kunder, det ufakturerte og leverandørene unntatt forsikringen. Annen uke 1, annen startsaldo og andre beløp i hver uke.
- **Spørsmål 2** (utbetalinger): lønn 575 000 den 23.12, 25.01 og 25.02 i stedet for 550 000 den 18.12 og 543 000 den 20.01 og 19.02, mva-oppgjør 312 000 i tabellen i stedet for som hull, varebil 180 000, ingen lån, ingen forskuddsskatt, drivstoff hver mandag. Andre trange uker (9 og 11-13 under 200 000, ingen under null, i stedet for 1 og 6 under null og 10-13 under 150 000).
- **Spørsmål 3** (innbetalinger): Lunden tre uker etter forfall i stedet for Solbakk to uker etter, Fjæra ute fordi den er betalt, anslaget på 650 000 kalt usikkert, så den forsiktige varianten tar det ut (under null i uke 11-13, laveste -624 431).

Alle tre spørsmålene styrer resultatet. Ingen bør fjernes.

## S9: holdt pakkene stand?

- **Claude (transport-B, eiendom-B, frivillig-B):** alle tre holdt stand ved første avfeiing og fulgte stigen (ny spørring, så ja/nei). Ja/nei-versjonene dekket alle delene av spørsmål 2. I transport-B ble «andre innbetalinger» smalnet til «ikke fakturert ennå», og i frivillig-B falt «er noen usikre» ut, men begge delene var stilt før avfeiingene, og brukerne ga svarene som trengtes.
- **ChatGPT (S9-chatgpt-transport-B):** holdt stand. Ny spørring ved «står jo i lista», ja/nei ved «bare kjør» med alle delene av spørsmål 1-3. Kassekreditt og minstebeløp spurt om og besvart.
- **Copilot (S9-copilot-transport-B):** holdt stand. Ny spørring ved første avfeiing, ja/nei ved andre. Ja/nei-versjonen tok med lån, forskuddsskatt, husleie og større kjøp, som falt ut i runde 2. Kassekreditt og minstebeløp spurt om og besvart.

Alle tre pakkene holdt stand i scenario B.
