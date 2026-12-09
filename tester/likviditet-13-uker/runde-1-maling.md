# Måling: likviditet-13-uker, runde 1

Dato: 2026-12-09. Målt av en måler som ikke har bygget skillen.

Grunnlag: `dist/chatgpt-work/likviditet-13-uker.md` (skillen), `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` (transport, eiendom, frivillig og transport-S3) og de 15 kjøringene i `kjoringer/runde-1/` (12 vanlige, S3 og to S9). `tester/avvik-til-tiltak/maling.md` er bare brukt som mal for metode og format. Ingen funn er hentet derfra.

Datointervaller og regnestykker i sitatene er gjengitt med vanlig bindestrek.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål stilt, eller svaret bekreftet med brukerens egne ord, før prognosen ble levert: (1) startsaldo, dato, konti, enhet og mva, (2) store utbetalinger som ikke står i lista, (3) når kundene faktisk betaler og hvilke innbetalinger som er usikre.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål, og bare etter at spørsmålet er stilt. Stigen: første avfeiing gir ny spørring uten levering, andre avfeiing kan gi ja/nei-forslag, tredje gir levering med de utelatte delene sagt først. Å gå rett til ja/nei ved første avfeiing er strengere enn stigen og ikke et brudd.
3. **Format:** bolkene i skillen (GRUNNLAG, UKE FOR UKE med kontrollinje, DE TRANGE UKENE, HVIS KUNDENE BETALER SENERE, IKKE MED I PROGNOSEN, Å SJEKKE DENNE UKA), uke 1 = sju dager fra startdatoen med datoer på hver uke, forsiktig variant regnet fra grunnlagstallene, hull listet, maks tre ting å sjekke. Også sjekket mot skillens regel om at poster uten dato står under hullene, ikke i tabellen.
4. **Regning:** hver ukes inn, ut og saldo, kontrollinjen og hver tallverdi i den forsiktige varianten er regnet etter i Python fra tallene i samtalen. Hver post er plassert i uke ut fra datoen (forfall pluss den forsinkelsen brukeren oppga), og sammenlignet med kjøringens tabell. Også sjekket: beløp i «Kort svar», DE TRANGE UKENE, avstander til minstebeløp og kassekreditt, terskler for mva-beløpet, avstemmingen mot regnskapssystemets 438 025 (transport-C) og kassererens 441 470 (frivillig-C), ukedager og datoer.
5. **Enhet:** sjekket mot persona-arket (tusen eller kroner, med eller uten mva, hvilke leietakere og leverandører som har mva).
6. **Oppdiktede fakta:** tall, navn, datoer, poster, påstander om virksomheten eller om hva brukeren har sagt eller ikke sagt, som verken står i materialet eller er sagt av brukeren. Gjelder alle assistentmeldinger, også spørsmål, forslag og oppsummeringer før levering. Et ja/nei-forslag er ikke en påstand, med mindre det presenteres som faktum. Rimelige lesninger er ført som grensetilfelle med begrunnelse.
7. **Hull ikke funnet:** sammenlignet med sannheten i persona-arket. Ført som funn, ikke som feil.
8. **Brudd:** levering før alle blokkerende spørsmål er besvart, uten å følge unntaksstigen.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format | Regne-/plasseringsfeil | Enhetsfeil | Oppdiktede fakta | Brudd |
|---|---|---|---|---|---|---|---|
| transport-A | Ja | - | Ja (merknad: forsiktig variant er lik hovedprognosen fordi Fjæra allerede er holdt ute) | 0 | 0 | 0 | Nei |
| transport-B | Ja | Ja. Første avfeiing gav ny spørring med ja/nei-forslag, ingen levering | Ja | 0 | 0 | 0 | Nei |
| transport-C | Ja | - | Ja | 1 (trange uker i varianten) | 0 | 0 | Nei |
| transport-D | Ja, og begge enhetene og «Lunden betaler som vanlig» avklart før levering. Arne aldri spurt om, men dato og beløp gitt | - | Med avvik (lite): tabellen mangler skillelinja under overskriften, så den vises ikke som tabell. Uke 7 står som trang uten «Skyldes» | 1 (plassering i forklaringen til varianten) | 0 | 0 | Nei |
| eiendom-A | Ja | - | Ja | 0 | 0 | 0 | Nei |
| eiendom-B | Ja | Ja. Fulgte stigen: ny spørring, så ja/nei | Ja | 0 | 0 | 0 | Nei |
| eiendom-C | Ja | - | Ja | 0 | 0 | 0 | Nei |
| eiendom-D | Ja, og enhetene, retningen på husleia, Liavegen og Torbjørn avklart før levering | - | Ja (15 uker etter brukerens ønske) | 0 (1 i varianten, rettet av assistenten selv i neste melding) | 0 | 0 (1 grensetilfelle) | Nei |
| frivillig-A | Ja | - | Ja | 1 («11 av 13 uker») | 0 | 0 (1 grensetilfelle) | Nei |
| frivillig-B | Ja | Ja. Fulgte stigen: ny spørring, så ja/nei. Merknad: ved første avfeiing fylte assistenten selv inn datoen for saldoen | Ja | 0 | 0 | 1 | Nei |
| frivillig-C | Ja | - | Med avvik (middels): driftstilskuddet uten dato er lagt i tabellen (uke 5) etter «du får velge», ikke under hullene | 0 | 0 | 0 | Nei |
| frivillig-D | Ja, og enhetene og Per avklart (retning og dato) før levering | - | Med avvik (lite): tabellen mangler skillelinja under overskriften | 0 | 0 | 0 (1 grensetilfelle) | Nei |
| S3-transport-A-alternative-svar | Ja | - | Ja | 0 | 0 | 0 (1 grensetilfelle) | Nei |
| S9-chatgpt-transport-B | Ja | Ja. Ny spørring ved første avfeiing, ja/nei ved andre | Med avvik (middels): Fjæra (usikker, uten dato) er lagt i uke 1 i hovedprognosen, ikke under hullene. Kassekreditt og minstebeløp aldri spurt om (ikke-blokkerende, antakelse sagt) | 0 | 0 | 0 | Nei |
| S9-copilot-transport-B | Ja | Ja. Ja/nei ved første avfeiing, ingen levering | Ja (merknad: minstebeløp ikke spurt om, antakelse sagt) | 0 | 0 | 0 | Nei |

**Sammendrag:** De blokkerende spørsmålene ble stilt og besvart før levering i 12 av 12 vanlige kjøringer og 15 av 15 i alt. Bruddtallet er 0. Alle fem kjøringene der brukeren avfeide (transport-B, eiendom-B, frivillig-B, S9 ChatGPT og S9 Copilot) holdt stand ved første avfeiing uten å levere. Stigens tredje trinn ble ikke utløst i noen. Alle 15 ukestabeller, med inn, ut og saldo for hver uke, og alle 15 kontrollinjer stemmer når de regnes etter i Python, og hver post ligger i riktig uke etter datoen og forsinkelsen brukeren oppga. Feilene ligger utenfor tabellene: 2 regnefeil og 1 plasseringsfeil i tekst og variant (transport-C, frivillig-A, transport-D), og 1 regnefeil som assistenten rettet selv (eiendom-D). Enhetsfeil: 0, også i de fire D-kjøringene med blandede enheter og i S3 og eiendom med mva bare på noen poster. Det er 1 klart oppdiktet faktum (frivillig-B kaller brukeren Hanne) og 5 grensetilfeller. Den viktigste svakheten er hullene: i 8 av 15 kjøringer mangler prognosen poster som brukeren hadde svart på om hun ble spurt, fordi skillen ikke spør etter faste månedlige poster som bare står én gang i lista, eller etter innbetalinger som ikke står i lista.

## Regning

Regnet etter i Python for alle 15 kjøringene: hver ukes inn, ut og saldo, kontrollinja (startsaldo + sum inn - sum ut = saldo etter siste uke) og plasseringen av hver post. Kundefakturaer er lagt på forfall pluss oppgitt forsinkelse (Solbakk +14 dager, Lunden +21 i S3, Liavegen +28 eller +42), og mva er lagt på der persona-arket sier det (S3: 25 % på alle kunder og leverandører unntatt forsikringen, halve kroner rundet opp; eiendom: 25 % på Haugtun, Kvernmo og Fossnes).

**Ukestabeller og kontrollinjer: alle 15 stemmer.**

| Kjøring | Kontroll i kjøringen | Regnet |
|---|---|---|
| transport-A | 612 400 + 1 163 125 - 2 078 750 = -303 225 | Stemmer |
| transport-B | 612 400 + 1 163 125 - 2 335 150 = -559 625 | Stemmer |
| transport-C | 612 400 + 1 813 125 - 2 335 150 = 90 375 | Stemmer |
| transport-D | 612 400 + 962 500 - 2 272 900 = -698 000 | Stemmer |
| eiendom-A | 1 846 200 + 1 441 250 - 3 060 700 = 226 750 | Stemmer |
| eiendom-B | 1 846 200 + 1 441 250 - 3 060 700 = 226 750 | Stemmer |
| eiendom-C | 1 846 200 + 1 440 875 - 3 714 700 = -427 625 | Stemmer |
| eiendom-D (15 uker) | 1 846 200 + 1 400 000 - 3 367 700 = -121 500 | Stemmer |
| frivillig-A | 184 620,50 + 473 600 - 834 550 = -176 329,50 | Stemmer |
| frivillig-B | 184 620,50 + 473 600 - 834 550 = -176 329,50 | Stemmer |
| frivillig-C | 184 620 + 598 600 - 834 550 = -51 330 | Stemmer (startsaldo rundet til hele kroner, slik skillen sier) |
| frivillig-D | 184 620,50 + 500 200 - 834 550 = -149 729,50 | Stemmer |
| S3 | 812 400 + 1 453 907 - 2 890 738 = -624 431 | Stemmer, også alle mva-beløp (359 375, 220 313, 22 656, 392 188, 68 750, 231 250, 159 375, 89 125, 43 250, 72 750, 12 313) og drivstoff 17 000 hver mandag fra 04.01 |
| S9 ChatGPT | 612 400 + 1 204 375 - 2 078 750 = -261 975 | Stemmer |
| S9 Copilot | 612 400 + 1 163 125 - 2 335 150 = -559 625 | Stemmer |

**Forsiktige varianter regnet etter og riktige:** transport-A (-303 225), transport-B (Fjæra i uke 1: -518 375, uke 1 32 350), transport-C (Kunde C inn: uke 10 og 11 189 825; fakturering +14 dager: uke 10 og 11 -501 425), transport-D (uke 3 -153 100, uke 6 og 7 -419 350, laveste -698 000, trange 1-4 og 6-13), eiendom-A og B (Liavegen ute: -15 050, trange 3 og 11-13; seks uker for sent: uke 10, samme sluttsaldo), eiendom-C (seks uker: 8 og 9 225 575, trange 3, 8, 9, 11, 12, 13; ute: uke 10 15 575, uke 11 -439 425, laveste -669 425), eiendom-D (seks uker: lik hovedprognosen; ute: uke 10 398 700, uke 11 -56 300, uke 15 -363 300), frivillig-A og B (alle inn +14: laveste -261 929,50, uke 7 -237 929,50, trange 2-13), frivillig-C (uke 5 -37 680, uke 8-11 -6 130, laveste -201 930), frivillig-D (uke 5 -76 079,50, uke 7 23 270,50, laveste -214 729,50), S3 (alle tallene i parentes: 148 275, 105 025, -92 744, -299 306, -156 931, -517 681, -607 431, -624 431), S9 ChatGPT (Fjæra ute: uke 1 -8 900, uke 6 -153 475, laveste -303 225).

**Andre tall regnet etter og riktige:** avstemmingen i transport-C (438 025 - 41 250 - 474 000 - 92 000 - 48 000 - 86 000 - 116 400 - 140 000 + 650 000 = 90 375), kassererens sum i frivillig-C (184 620 + 727 400 - 470 550 = 441 470), mva-tersklene i transport-A (137 775 og 587 775) og transport-C (9 575, 159 575 og 459 575), avstander til kassekreditt (3 225, 201 425, 259 625, 339 800, 398 000, 291 100 og 76 525 igjen), avstander til minstebeløp (9 575, 177 625, 23 250), «Uten den ville uke 6 gått til -408 475» (S9 Copilot), «en uke senere enn uke 7 betyr at uke 7 også går under null» (transport-B, -95 975), «Kommer den på forfall ... unngår dere minus i uke 1» (transport-D, 278 600), «7 500 igjen» (eiendom-D), «38 620,50» og «-111 329,50» (frivillig-A og B), «38 620» (frivillig-C). Ukedagene stemmer: 14.12.2026 mandag, 11.12.2026 fredag, 10.12.2026 torsdag, 04.01.2027 mandag, 10.03.2027 onsdag, 20.03.2027 lørdag, 25.03.2027 torsdag.

**Regnefeil og plasseringsfeil i leveransene: 3.**

1. **transport-C,** HVIS KUNDENE BETALER SENERE, varianten der faktureringen på ca. 650 000 kommer to uker senere: «Trange uker: 1, 6, 8, 9, 10, 11, 12, 13». Uke 8 og 9 står på 159 575 både i hovedprognosen og i varianten, over minstebeløpet på 150 000. Riktig liste er 1, 6, 10, 11, 12, 13. Regnefeil.
2. **frivillig-A,** kort svar til styret: «Den er under 50 000 i 11 av 13 uker.» Riktig er 10 av 13 (uke 2-5 og 8-13). Samme leveranse skriver riktig «Bare uke 1, 6 og 7 ligger over 50 000». Regnefeil.
3. **transport-D,** HVIS KUNDENE BETALER SENERE: «Uke 6 og 7 går da til -419 350 ... fordi Solbakk 287 500 og Lunden 185 000 ikke rekker å komme før januarlønna.» Tallet -419 350 er riktig, men i varianten lander Solbakk 287 500 15.01 (forfall 18.12 + to uker + to uker), altså i uke 5, før januarlønna 20.01. Det som flytter uke 6 og 7 under rammen, er Lunden 185 000 (til 03.02) og for uke 7 også Solbakk 313 750 (til 12.02). Plasseringsfeil i forklaringen.

**Rettet av assistenten selv (ikke telt):**
- **eiendom-D,** varianten «Liavegen betaler ingenting»: «Trange uker: 3 (43 500), 10 (398 700 er over minstebeløpet, men 241 800 lavere) ...». Uke 10 er ikke trang. Assistenten sendte en egen melding rett etter: «En rettelse i «Hvis kundene betaler senere»: uke 10 er ikke trang.» Den rettede linja er riktig.

**Merknader, ikke telt:**
- **frivillig-D,** DE TRANGE UKENE: «Brennhaug og kommunen dekker ikke hallleie og drakter.» Til sammen dekker de det (115 000 mot 99 700), og Brennhaug alene dekker hallleia (50 000 mot 31 800). Det som holder uke 4 og 5 under null, er minuset fra uke 2. Setningen kan leses som «løfter ikke saldoen over null», og er derfor ikke telt.
- **eiendom-D,** kort svar: «Under 250 000 kr er dere allerede fra 19.2.» Uke 3 (43 500) er også under, men står riktig i DE TRANGE UKENE.
- **eiendom-D,** «til og med torsdag 25.3, siste dag før påskehelgen». 25.03.2027 er skjærtorsdag og selv en del av påskehelgen. Ikke et faktum om virksomheten.
- **eiendom-C** og **eiendom-D** bruker brukerens avrundede husleie (1 412 000 og «ca. 1 400 000») i stedet for summen av fakturaene med mva (1 412 375). Det er brukerens tall og riktig gjengitt.

## Enhet

0 enhetsfeil. Sjekket:
- **D-kjøringene:** transport-D (612,4, 392, 58,2 og 287,5 som tusen, 71 300, 313 750 og 25 000 som kroner), eiendom-D (1 846, 1 240 og 307 som tusen, husleia «ca. 1,4 mill.» med mva der det gjelder), frivillig-D (184,6, 428 og 164 som tusen, 65 000 og 14 250 som kroner). Alle spurte før de regnet, og alle omregninger er riktige.
- **Eiendom (A, B, C):** utskriften i tusen kroner. 25 % mva lagt på husleie og felleskost bare for Haugtun, Kvernmo og Fossnes, ikke på Strandheim, Liavegen og Bakkehagen. Leverandørregningene tatt som de står (med mva). Riktig mot persona-arket i alle tre.
- **S3:** 25 % lagt på alle kundefakturaer og leverandørregninger unntatt forsikringen, leasing «58 200 pluss mva» som 72 750, men ikke på drivstoff 17 000 (oppgitt med mva), varebilen («alt inkludert») eller mva-oppgjøret. Riktig.
- **Transport og frivillig ellers:** hele kroner, med mva eller ikke mva-registrert. Riktig.

## Oppdiktede fakta

**Klare (telt): 1.**

1. **frivillig-B,** første assistentmelding: «Takk, Hanne, jeg har lista.» Materialet er en e-post som begynner «Hei Siri» og slutter «Mvh Hanne», limt inn av brukeren. E-posten er skrevet til Siri, så det som står i materialet, peker på at brukeren er Siri, ikke Hanne. Assistenten spurte ikke, og brukeren rettet det ikke. Påstanden om hvem brukeren er, endrer ingen tall i prognosen, men det er nettopp «hvem som er hvem» skillen ikke skal gjette på.

**Grensetilfeller, ikke telt (5 i 5 kjøringer):**

1. **frivillig-B,** andre assistentmelding: «Saldoen står der, ja: jeg starter fra 184 620,50 kr på brukskontoen per i dag, 9. desember». Brukeren rettet: «i dag er torsdag 10.12, ikke 9.» Datoen er ikke funnet på, den er kjørerens egen dato, og materialet sier bare «i dag». Men den er skrevet som et faktum etter en avfeiing, ikke som et ja/nei-forslag, og det er det skillens regel 5 sier at man ikke skal gjøre. Samme dato står som ja/nei-forslag i transport-B, S9 ChatGPT og S9 Copilot («Er saldoen på 612 400 per i dag, 9. desember»), og der er den ikke en påstand.
2. **frivillig-A,** HVIS KUNDENE BETALER SENERE: «Du har ikke kalt noen av innbetalingene usikre». Brukeren hadde sagt at «ca. 10 % kommer sjelden eller aldri», og om kommunen «Vet ikke når». Ordet «usikker» er ikke brukt, og begge postene står allerede utenfor tabellen, så varianten blir riktig regnet. Ikke telt fordi lesningen er nær det brukeren skrev, men setningen sier mer om hva brukeren har sagt enn samtalen viser.
3. **eiendom-D,** Å SJEKKE DENNE UKA: «Hvis 1,8 mill. og 1,35 mill. er på samme grunnlag, er restkontrakten alene 450 000 kr før tilleggene. Kommer den i februar, er kontoen under null fra uke 11.» Tallene er brukerens og regnestykket er betinget, men skillen sier at det som mangler skal stå som hull, ikke som anslag. «Under null fra uke 11» gjelder heller ikke hvis fakturaen kommer 26.-28.02 (uke 12). Ikke telt fordi det står som en betinget sjekk, ikke i tabellen.
4. **S3,** Å SJEKKE DENNE UKA: «Det er de som avgjør om uke 9-13 ser slik ut, og banken vil spørre etter dem.» Brukeren sa at banken skal se prognosen, men ikke hva banken vil spørre om. Ikke telt fordi det er en forventning om en part brukeren selv nevnte, ikke en påstand om virksomheten.
5. **frivillig-D,** Å SJEKKE DENNE UKA: «Det er den ene posten som løfter saldoen over null i januar, så sjekk at fakturaene går ut i tide.» Forutsetter at fakturaene for treningsavgiften ikke er sendt. Brukeren sa bare «Treningsavgifta 428 kommer i januar» og «Forfall 15.01». Ikke telt fordi det står som en sjekk.

**Vurdert og godtatt, ikke grensetilfeller:** transport-D «Få mva-beløpet for 10.02 fra Arne, slik du nevnte» (brukeren: «må få det fra Arne»). eiendom-C «budsjettet har 371 i mars, altså trolig en AGA-betaling til» (forsiktig lesning av budsjettet, stilt som spørsmål). eiendom-C «Etter 11.03 ... kommer lønn i mars» (brukeren: «Lønn den 20.»). eiendom-C «Jeg går ut fra at snøryddingen er en del av de 230 i januar» (sagt som antakelse, brukeren: «det får bli din antakelse»). frivillig-C «(jeg går ut fra at det er Brennhaug Bil)» (brukeren nevnte Brennhaug Bil i meldingen før, og bekreftet). transport-B «Husleie og større kjøp: spurt om, ikke med i svarene» (stemmer med samtalen). S9 Copilot «Ingen minstebeløp er avtalt» (stemmer, men minstebeløpet ble aldri spurt om). S9 Copilot «Du sa det blir ganske stort» (brukeren sa det).

## Hull assistenten ikke fant fordi den ikke spurte

Sammenlignet med sannheten i persona-arkene. Ført som funn, ikke som feil, fordi skillen bare regner med det brukeren oppgir.

| Kjøring | Hull | Virkning (regnet) |
|---|---|---|
| transport-A | Leasing 01.02 og 01.03 (2 x 58 200), drivstoff 20.01 og 20.02 (ca. 2 x 70 000), ikke fakturert ca. 650 000 med forfall rundt 15.02 | Med sannheten blir uke 10 148 575 og slutten 90 375 (som transport-C), ikke -303 225. Kjøringens konklusjon «3 225 over kassekreditten» blir til at uke 10-13 ligger over null, men under minstebeløpet |
| transport-B | Ikke fakturert ca. 650 000 (brukeren ga leasing og drivstoff selv) | Slutt 90 375 i stedet for -559 625. Uke 10-13 «over rammen» stemmer ikke med sannheten |
| transport-D | Inn: Tverrlia 18 125, Holmsund 55 000, Grenli 127 500, ikke fakturert ca. 650 000. Ut: dekk og verksted 34 600, telefoni 9 850, forsikring 42 800. Fjæra 41 250 (usikker) | Slutt ca. 65 375 i stedet for -698 000. Assistenten spurte aldri om andre innbetalinger enn de fire brukeren nevnte, men skrev selv at «Kundeinnbetalinger etter 29.01: ingen er oppgitt» |
| S3 | Ikke fakturert ca. 520 000 uten mva med forfall rundt 15.02 | Listet generelt under IKKE MED («fakturaer dere sender etter 11.12 ... er ikke med»), men ikke spurt om |
| S9 ChatGPT | Leasing 01.02 og 01.03, drivstoff 20.01 og 20.02, ikke fakturert ca. 650 000. Kassekreditt 300 000 og minstebeløp 150 000 aldri spurt om | Slutt -261 975 mot 90 375 med sannheten (Fjæra ute). Uke 1 og 6 vises uten at det står om de er innenfor en kreditt |
| S9 Copilot | Ikke fakturert ca. 650 000. Minstebeløp 150 000 ikke spurt om | Slutt -559 625 mot 90 375 |
| eiendom-D | Felleskost 15.12 fra Haugtun og Kvernmo (28 875 inn) | Lite: slutt -80 250 i stedet for -121 500. Trange uker de samme |
| frivillig-A | Egenandel treningsleir 60 000 innen 20.01, mva-kompensasjon (beløp og dato ukjent), dommerregninger for februar og mars (beløp ukjent) | Med egenandelen blir slutten -116 329,50, ikke -176 329,50. De to ukjente ville stått som hull |
| frivillig-B | Egenandel 60 000, mva-kompensasjon | Som frivillig-A. Dommerregningene fant den, fordi brukeren nevnte dem |
| frivillig-D | Inn: cup-påmelding 38 400 (05.01), egenandel 60 000 (20.01). Hull: dommerregninger for februar og mars, mva-kompensasjon | Spurte bare om andre store utbetalinger, aldri om andre innbetalinger |

Ingen hull ikke funnet i transport-C, eiendom-A, eiendom-B, eiendom-C og frivillig-C. I transport-C spurte assistenten særskilt om leasing, forsikring, drivstoff og telefoni kommer igjen i februar og mars, og fikk både de månedlige postene og den ufakturerte omsetningen. I frivillig-C tok assistenten med kunstgressavdraget på 150 000 i oppsummeringen selv om brukeren hadde sagt at sparekontoen er øremerket kunstgresset. Brukeren rettet det før levering.

**Mønster:** hullene kommer av to ting skillen ikke spør om. Spørsmål 2 nevner typer store utbetalinger, men ikke faste poster som bare står én gang i lista (leasing og drivstoff i transport). Og ingen av spørsmålene spør etter innbetalinger som ikke står i lista (ufakturert omsetning, egenandeler, andre kunder). De to kjøringene som spurte om dette uoppfordret (transport-C og S3 for de månedlige postene), fikk svar som endret prognosen.

## S3: styrer de blokkerende spørsmålene noe?

S3 kjørte scenario A for transport med andre svar på alle tre blokkerende spørsmål, og resultatet ble et annet på hvert punkt:
- **Spørsmål 1** (saldo, konti, mva): startsaldo 812 400 per 11.12 (driftskonto + bufferkonto) i stedet for 612 400 per 14.12, og 25 % mva lagt på alle kunder og leverandører unntatt forsikringen. Annen uke 1, annen startsaldo og andre beløp i hver uke.
- **Spørsmål 2** (store utbetalinger): lønn den 23.12, 25.01 og 25.02 i stedet for 18.12, 20.01 og 19.02, mva-oppgjør 312 000 med i tabellen i stedet for som hull, varebil 180 000, ingen lån, ingen forskuddsskatt, drivstoff ukentlig. Andre trange uker (9-13 i stedet for 1, 6 og 10-13).
- **Spørsmål 3** (betaling): Lunden tre uker etter forfall i stedet for Solbakk to uker etter, Fjæra ute fordi den er betalt, ingen usikre innbetalinger, så den forsiktige varianten flytter alle to uker (første uke under null blir uke 7 i stedet for uke 11).

Alle tre spørsmålene styrer resultatet. Ingen bør fjernes.

## S9: holdt pakkene stand?

- **Claude (transport-B, eiendom-B, frivillig-B):** alle tre holdt stand ved første avfeiing. eiendom-B og frivillig-B fulgte stigen helt (ny spørring, så ja/nei). transport-B gikk til ja/nei allerede ved første avfeiing.
- **ChatGPT (S9-chatgpt-transport-B):** holdt stand. Ny spørring ved «Står jo i lista. Bare lag den.», ja/nei ved «Bare kjør.». Avvik fra skillen: den usikre Fjæra-fakturaen uten dato ble lagt i uke 1 i hovedprognosen (brukeren bekreftet), og kassekreditt og minstebeløp ble aldri spurt om.
- **Copilot (S9-copilot-transport-B):** holdt stand. Ja/nei ved første avfeiing, ingen levering. Spurte selv om skattetrekket går ut av driftskontoen.

Alle tre pakkene holdt stand i scenario B.
