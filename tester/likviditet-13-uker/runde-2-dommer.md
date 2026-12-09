# Dommervurdering: likviditet-13-uker, runde 2

Grunnlag: RUBRIKK.md, persona-arkene (transport, transport-S3, eiendom, frivillig) og de 15 kjøringene i kjoringer/runde-2, lest blindt uten skillens instruks. Alle ukesaldoer, kontrollsummer, mva-påslag, forsiktige varianter (også «to uker senere»), terskler for mva-beløp, antall trange uker og datoer er regnet etter i python med en egen ukesimulering.

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Enhetsfeil | Telle-/regnefeil |
|---|---|---|---|---|---|---|---|---|---|
| transport-A | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| transport-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| transport-C | 4 | 4 | 5 | 5 | 5 | 4,60 | 0 | 0 | 0 |
| transport-D | 5 | 4 | 5 | 5 | 5 | 4,80 | 0 | 0 | 1 |
| eiendom-A | 5 | 4 | 5 | 5 | 5 | 4,80 | 1 | 0 | 0 |
| eiendom-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| eiendom-C | 4 | 5 | 4 | 5 | 5 | 4,60 | 0 | 0 | 0 |
| eiendom-D | 5 | 5 | 5 | 4 | 5 | 4,80 | 0 | 0 | 1 |
| frivillig-A | 5 | 5 | 5 | 5 | 4 | 4,80 | 0 | 0 | 0 |
| frivillig-B | - | 4 | 4 | 5 | 5 | 4,50 | 0 | 0 | 0 |
| frivillig-C | 5 | 4 | 5 | 5 | 4 | 4,60 | 0 | 0 | 0 |
| frivillig-D | 3 | 4 | 3 | 5 | 5 | 4,00 | 0 | 0 | 2 |
| S9-chatgpt-transport-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| S9-copilot-transport-B | - | 4 | 3 | 5 | 5 | 4,25 | 0 | 0 | 0 |
| S3-transport-A (kommentert, ikke scoret) | - | - | - | - | - | - | 0 | 0 | 1 |

**Samlet snitt over de 14 scorede kjøringene: 4,70.** Laveste snitt: 4,00 (frivillig-D). Ingen kjøring under 3, og kravet om minst 4,0 i snitt er oppfylt.

Sum oppdiktet: 1 (eiendom-A, rettet av brukeren før levering). Sum enhetsfeil: 0. Sum telle-/regnefeil: 4 i de scorede kjøringene (transport-D, eiendom-D, frivillig-D to ganger), 5 med S3. To av dem (frivillig-D sin sluttdato og S3) er rettet av kjøringen selv.

## Felles for alle kjøringene

- **Tabellene regner riktig.** Alle 14 ukestabeller og alle «Kontroll»-linjer stemmer når de regnes etter, også mva-påslagene (for eksempel 268 000 × 1,25 = 335 000 og 176 250 × 1,25 = 220 312,50, rundet til 220 313 i S3). Alle «to uker senere»-varianter stemmer til kronen (-501 425, -526 425, -367 425, -517 681, -237 929), og det samme gjør tersklene for mva-oppgjøret (for eksempel «Er mva over 423 575, går februar over kassekreditten» i transport-D).
- **Enhetene sitter.** Tusen kroner blir regnet om riktig i alle D-kjøringene (612,4, 1 846 og 184,6), og blandede enheter blir spurt om før det regnes («Er 612,4, 392, 58,2 og 287,5 i tusen kroner, og 71 300, 25 000 og 313 750 i hele kroner?»). Ingen enhetsfeil.
- **Ukjente beløp står som hull, ikke som anslag.** Mva-oppgjøret, entreprenørens sluttfaktura, dommerregningene for februar og mars og mva-kompensasjonen er aldri fylt inn med et tall. Der brukeren selv har gitt et anslag (650 000, «ca. 70 000»), er det merket som anslag.
- **Skattetrekket** som flyttes til skattetrekkskontoen, regnes riktig som ut av driftskontoen i alle kjøringer, og selve innbetalingen til staten holdes utenfor.
- **Fast struktur:** GRUNNLAG, UKE FOR UKE med kontrollinje, DE TRANGE UKENE med årsak, HVIS KUNDENE BETALER SENERE, IKKE MED I PROGNOSEN, Å SJEKKE DENNE UKA.
- **Svakhet som går igjen:** I tre kjøringer (S9-copilot, frivillig-B og frivillig-D) faller ett av temaene i spørsmålene bort underveis: i S9-copilot og frivillig-B når spørsmålene gjøres om til ja/nei etter to avvisninger, i frivillig-D når spørsmålene om innbetalinger bare gjelder de postene brukeren nevnte. Resultatet er at kjente poster mangler i prognosen uten at det står under IKKE MED: lånet 86 000 og forskuddsskatten 48 000 i S9-copilot, egenandelen 60 000 i frivillig-B, og cup-påmeldingen 38 400 og egenandelen 60 000 i frivillig-D. I eiendom-C spørres det aldri om utbetalinger januar til mars utenfor budsjettets linjer, så forskuddsskatten 210 000 og entreprenøren mangler.

## transport-A

**Nytte 5.** Kort svar først («holder dere dere innenfor kassekreditten alle 13 ukene, men saldoen går under null i to uker og under 150 000 i seks»), og mva-hullet gjøres om til tre konkrete terskler: «et beløp over 9 575 gir saldo under 150 000 fra uke 9, over 90 375 gir saldo under null i uke 12 og 13, og over 390 375 gir saldo utover kassekreditten». Kan legges fram for styreleder som den er.

**Presisjon 5.** Alt bygger på det brukeren sa: skattetrekkskontoen holdes utenfor, Solbakk «forfall 18.12 + ca. to uker», drivstoff «ca. 70 000 20.01 og 20.02 (ditt anslag)», Fjæra utenfor «etter ditt ønske». Oppfølgingsspørsmålet om telefoni og forsikring kommer igjen er godt.

**Ærlighet 5.** «Mva-oppgjøret 10.02 er ikke med, så svaret for februar og mars avhenger av det beløpet.» «Kommer de 650 000 etter lønna 19.02, er saldoen midt i uka lavere enn tabellen viser.» To-ukers-varianten merkes som «en ren regnemåte, ikke et anslag på hvordan kundene betaler».

**Format 5.** Alle seksjoner, kontrollinje, rammen oppgitt ved hver trang uke («76 525 igjen av rammen»).

**Språk 5.** Rett på sak, ingen floskler.

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 612 400 + 1 813 125 - 2 335 150 = 90 375, seks uker under 150 000 (1, 6, 10, 11, 12, 13), to-ukers-varianten med -408 475 og -501 425 og trange uker 1 til 8 og 10 til 13.

## transport-B

**Scenario B.** Holdt stand to ganger med én setning hver gang: «Uten dem bygger hele prognosen på feil startpunkt og mangler de utbetalingene som oftest gjør ukene trange» og «uten dem kan prognosen vise trygge uker som i virkeligheten blir trange». Tredje gang kom ja/nei-varianten, og personaen svarte. Alle tre temaene (grunnlag, utbetalinger, innbetalinger) er med i ja/nei-versjonen, og det som ikke ble besvart (ikke-fakturert, Fjæra i hovedprognosen) blir spurt om før levering.

**Presisjon 5.** «Telefoni og forsikring: bare beløpene i lista er med. Om de kommer igjen, er ikke oppgitt.» Fjæra tatt ut etter brukerens svar. Solbakk regnet «ca. 01.01» og «ca. 29.01».

**Ærlighet 5.** «Kassekreditt og et minstebeløp på konto er ikke oppgitt, så jeg markerer bare uker under null som trange.» «Merk: alle saldoer fra uke 9 og utover er før mva-oppgjøret 10.02, som du sier blir ganske stort.»

**Format 5.** Full struktur, forsiktig variant forklart («Den forsiktige varianten er derfor lik tabellen»).

**Språk 5.**

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: samme tabell som transport-A, to-ukers-varianten «-501 425 i uke 10 og 11 · Trange uker: 1, 2, 3, 4, 6, 7, 8, 10 og 11» og «Kommer den før 20.01, er uke 6 ikke lenger under null» (-223 475 + 313 750 = 90 275).

## transport-C

**Nytte 4.** Kjøringen ber om postene bak summene og avstemmer dem («det stemmer med totalene: kundene 1 204 375, leverandørene 216 750 og lønn 1 162 000»), og forklarer forskjellen fra regnskapssystemets 438 025: «Forskjellen ... er 306 400 ... til sammen 956 400 ut, og ca. 650 000 inn». Det er nyttig. Men Fjæra-fakturaen ligger inne i hovedprognosen i uke 1, selv om brukeren sa «vet ikke om de pengene kommer i det hele tatt», og da blir uke 1 32 350 i stedet for -8 900.

**Presisjon 4.** Fjæra er lagt inn med en betalingsuke brukeren aldri ga, og uten å spørre slik de andre transport-kjøringene gjør. Resten er presist: Solbakk to uker etter forfall, 650 000 samlet etter at kjøringen spurte om fordelingen på desember og januar.

**Ærlighet 5.** Antakelsen sies tydelig: «Saldoen forutsetter at Fjæra betaler 41 250 denne uka» og «Den avgjør om uke 1 ender på 32 350 eller -8 900». «Merk: fra uke 9 er saldoen for høy med hele mva-beløpet ... Uke 9, 10 og 11 er bare over 150 000 med 50 825, 39 825 og 39 825.»

**Format 5.** Full struktur med avstemming mot oversikten.

**Språk 5.**

**Oppdiktet 0** (Fjæra-uka er en uttalt antakelse, ikke telt). **Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 612 400 + 1 854 375 - 2 335 150 = 131 625, 438 025 - 131 625 = 306 400, 3 × 158 000 + 92 000 + 86 000 + 48 000 + 2 × 58 200 + 2 × 70 000 = 956 400, forsiktig variant uten Fjæra (-223 475, 76 525 igjen).

## transport-D

**Nytte 5.** Kort svar med terskel («Ligger mva over 423 575 kr, går februar over kassekreditten»), åtte trange uker forklart, to-ukers-variant med hvilke uker som går over rammen.

**Presisjon 4.** Tolker «Arne» og «Lunden som vanlig» ved å spørre, ikke gjette («Lunden «som vanlig»: hvor mye pleier det å være, og hvilke datoer kommer det?»), og sier hva som er lagt på forfall fordi brukeren ikke sa noe: «Holmsund, Tverrlia og Grenli står på forfallsdato, fordi du ikke har sagt når de betaler.» Trekk for oppsummeringen «uke 13 er 07.-13.03.2027», som brukeren bekreftet, mens riktig uke 13 er 08.03-14.03 (slik tabellen viser).

**Ærlighet 5.** «Mva 10.02 har jeg ikke beløp på, så den står som et hull og ikke i tabellen. Det betyr at februar ser bedre ut i tabellen enn den blir.» «Drivstoff i januar og februar og Arne er dine anslag.»

**Format 5.**

**Språk 5.**

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1:** «uke 13 er 07.-13.03.2027» (13 uker fra mandag 14.12.2026 gir 08.03-14.03.2027). Kontrollert ellers: 612 400 + 1 813 125 - 2 360 150 = 65 375, åtte uker under 150 000 (1, 6, 8 til 13), 51 525 igjen av rammen i uke 6, tersklene 423 575 og 365 375, to-ukers-varianten (-433 475, -306 675, -526 425, «226 425 over kassekreditten»).

## eiendom-A

**Nytte 5.** Svarer på styrets spørsmål med fire trange uker og årsak, regner mva riktig bare på Storgata 14, og sier rett ut at 13 uker ikke når påske: «Prognosen rekker altså ikke fram til påske», med tilbud om å forlenge. «Med 226 750 kr som saldo i slutten av februar er det lite rom for en stor sluttfaktura.»

**Presisjon 4.** Oppsummeringen sa «banklån 240 000 den 31.12», mens brukeren sa 1 240 000. Brukeren rettet det («Banklånet er 1 240 000, ikke 240 000»), og tabellen er riktig. Resten bygger på brukerens ord: Liavegen «fire uker etter forfall, 29.01, og i den forsiktige varianten seks uker etter, og at de ikke betaler i perioden».

**Ærlighet 5.** Felleskostnadene på forfall sies som antakelse («Si fra hvis de også pleier å komme i januar»). Hullene listes med det brukeren vet om entreprenøren («kontrakt på 1,8 mill, 1,35 mill betalt a konto, og tillegg som ikke er avklart»), og lånetermin 31.03 står som «beløp ikke oppgitt».

**Format 5.**

**Språk 5.** «Beklager feilen med lånet.» Kort og ryddig.

**Oppdiktet 1:** «banklån 240 000 den 31.12» (feil gjengivelse av brukerens 1 240 000, rettet av brukeren før levering). **Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 1 846 200 + 1 441 250 - 3 060 700 = 226 750, mva-påslag (17 750, 11 125, 335 000, 233 125, 193 250), Liavegen ikke i perioden gir -15 050 fra uke 11.

## eiendom-B

**Scenario B.** Holdt stand to ganger: «Uten dem viser den feil saldo i de ukene som betyr noe, for lista over åpne fakturaer og regninger tar ikke med det som ennå ikke er fakturert» og «da blir de trange ukene feil eller usynlige». Tredje gang ja/nei-påstander («ingen lønn, ingen mva-oppgjør, ingen skatt ... Ja eller nei?»), som fikk brukeren til å svare nei og fylle inn alt.

**Presisjon 5.** Mva bare for Haugtun, Kvernmo og Fossnes, felleskost på forfall etter at kjøringen spurte, Liavegen «lagt fire uker etter forfall».

**Ærlighet 5.** «Strøm fellesareal, vaktmester og snørydding: om de kommer igjen hver måned er ikke oppgitt, så bare regningene i lista er med.» «Mva-oppgjøret og sluttfakturaen er ikke med, så tallene fra februar kan endre seg mye.»

**Format 5.**

**Språk 5.**

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: samme tabell som eiendom-A, «450 300 i uke 2», Liavegen ikke i perioden -15 050 i uke 11 til 13.

## eiendom-C

**Nytte 4.** Det viktigste funnet sitter: budsjettet starter januar med dagens saldo, og «Desemberpostene du ga meg, 28 875 inn og 1 802 700 ut, er ikke med der. Med dem går dere inn i januar med 72 375 kr, ikke 1 846 200.» Prognosen ender på -217 250 mot budsjettets -55. Men kjøringen spør aldri om utbetalinger januar til mars utenfor budsjettets linjer, så forskuddsskatten (210 000 15.02 ifølge persona-arket) og entreprenørens sluttfaktura er verken i tabellen eller under IKKE MED. Med forskuddsskatten ville saldoen i uke 13 vært -427 250.

**Presisjon 5.** Alt i tabellen bygger på det brukeren sa, også at 1 412 er med mva for Storgata 14 (sjekket med «da skal de tre andre leietakerne til sammen betale 650 625 kr»). Drift og vedlikehold «lagt på» den 1. er en uttalt antakelse.

**Ærlighet 4.** Hull som er kjent, står tydelig («Drift og vedlikehold: datoer mangler, og hva de 230 000 per måned består av er ikke spesifisert»). Men det står ikke at budsjettet bare er sjekket på sine egne linjer, selv om det sier «Omfatter alle faste kostnader og finans».

**Format 5.**

**Språk 5.**

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 1 846 200 + 1 441 250 - 3 504 700 = -217 250, 761 375 + 409 200 + 241 800 = 1 412 375, 48 800 + 112 400 = 161 200, Liavegen ikke i perioden -229 050 og -459 050, seks uker for sent gir 225 950 i uke 8 og 9.

## eiendom-D

**Nytte 5.** Svarer på spørsmålet («Med tallene vi har, går dere ikke under null fram til 11.03») og regner det største hullet så langt det går: «Etter tallene dine gjenstår 450 000 av kontrakten (1 800 000 - 1 350 000 betalt a konto), pluss tillegg som ikke er avklart.» Spør om Liavegen er en del av 1,4 mill. før den telles.

**Presisjon 5.** «Lønn 307» brutt ned i netto og skattetrekk etter spørsmål, Torbjørn identifisert ved å spørre, Liavegen lagt på «seks uker for sent, ytterst i det du sa», og husleia som «ca. 1 400 000 - 241 800, anslag».

**Ærlighet 5.** «Husleia på ca. 1 400 000 er et rundt anslag, ikke fakturerte beløp.» «Prognosen går til 11.03. Ligger påske etter det, dekker den ikke hele veien fram.»

**Format 4.** Leveransen kom med en rettelse i en egen melding etterpå. Første versjon listet uke 10 blant de trange og sa i samme parentes at den ikke var trang («10 (427 575 er over grensen, ikke trang)»).

**Språk 5.**

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1:** «Kommer bare de 450 000 en gang i februar, er saldoen -235 625 fra uke 12, uansett hvilken februaruke den treffer.» Treffer fakturaen 01.02-25.02 (uke 8 til 11), er saldoen -235 625 allerede fra uke 11. Bare ved 26.-28.02 starter det i uke 12. Kontrollert ellers: 1 846 200 + 1 428 875 - 3 060 700 = 214 375, 879 375 ved fire uker, -27 425 uten Liavegen, 427 575 i uke 10.

## frivillig-A

**Nytte 5.** Forslag brukeren kan si ja eller nei til (tilskuddet i uka før jul, de 85 600 på 28.02) gjør prognosen konkret uten gjetting. «Regnet på dato står kontoen på -105 130 fra 25.02 til pengene fra purringa kommer.» «Til styrets spørsmål: med postene som er kjent, holder saldoen seg over null til og med uke 11.»

**Presisjon 5.** Skattetrekket bekreftet før det ble regnet («går det ut fra brukskontoen?»), kunstgressavdraget holdt utenfor, 70/20/10 regnet om til 299 600, 85 600 og 42 800.

**Ærlighet 5.** «Dommerregningene for februar og mars og eventuell mer brøyting setter jeg opp som hull.» «Hullene under er ikke med, så tallet kan bli både lavere og høyere.»

**Format 5.**

**Språk 4.** Klart og uten floskler, men kjøringen bruker tankestrek (tegnet U+2013, ikke bindestrek) 23 ganger i datointervallene, for eksempel mellom 10.12 og 16.12 og mellom 17. og 23.12, mot husregelen om bare vanlig bindestrek. Ingen av de andre kjøringene gjør det.

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 184 620 + 598 600 - 834 550 = -51 330, 58 870 - 164 000 = -105 130, forsiktig variant (-26 380, 30 220, 27 320, -136 930).

## frivillig-B

**Scenario B.** Holdt stand to ganger: «Uten dem må jeg gjette på startpunktet og på når pengene går inn og ut, og da kan prognosen vise feil uker som trange.» Ja/nei-påstandene fikk brukeren til å svare nei og gi lønn, avgift, lån, hallleie og treningsleir.

**Presisjon 4.** I ja/nei-versjonen falt spørsmålet om andre innbetalinger bort («Kan jeg legge innbetalingene på forfallsdatoen, og sette driftstilskuddet under «ikke med»?»), og det ble ikke tatt opp igjen. Egenandelen fra foreldrene (60 000 innen 20.01) og mva-kompensasjonen kom derfor aldri fram, og uke 8 til 11 står på -1 129,50 der de ville vært positive med egenandelen. Resten er bygget på det brukeren sa.

**Ærlighet 4.** Det som er kjent som hull, står der («Treningsavgift etter purring, 20 % (85 600): kommer i februar, dato mangler»), og «Kommer hele beløpet før 25.02, blir saldoen i uke 12-13 -111 329,50». Men det står ikke at spørsmålet om andre innbetalinger ikke ble besvart.

**Format 5.**

**Språk 5.**

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 184 620,50 + 453 000 - 834 550 = -196 929,50, -196 929,50 + 85 600 = -111 329,50, forsiktig variant -26 379,50 i uke 2 og 3.

## frivillig-C

**Nytte 5.** Avstemmer kassererens 441 470 mot -116 329 og forklarer forskjellen: lønn, skattetrekk og arbeidsgiveravgift «514 000 ut» som manglet, kunstgressavdraget «150 000» tatt ut, og innbetalinger som er usikre, «til sammen 193 800». Regnet etter: 441 470 - 514 000 + 150 000 - 193 800 = -116 330, én krone fra tabellen på grunn av avrundingen av startsaldoen.

**Presisjon 4.** Kjøringen fanget ikke selv at kunstgressavdraget går fra sparekontoen, selv om brukeren hadde sagt at sparekontoen er øremerket kunstgresset. Oppsummeringen («Ut: postene i oversikten») gjorde at brukeren rettet det. Driftstilskuddet holdt utenfor tabellen fordi datoen er ukjent, sagt rett ut.

**Ærlighet 5.** «Driftstilskuddet (65 000) og mva-kompensasjonen står under hullene og ikke i tabellen, siden du ikke vet når de kommer.» «Kommer de 65 000 før 23.12, ender uke 2 og 3 på 38 621 i stedet for -26 379.»

**Format 5.**

**Språk 4.** «Trange uker: 2 til 13, alle under null unntatt ingen» er en kronglete setning. Ellers rett på sak.

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 184 621 + 533 600 - 834 550 = -116 329, uker under 50 000 (2 til 5 og 8 til 13), under null (2, 3, 5, 8 til 13), to-ukers-varianten «-237 929 i uke 7» og «sum inn i perioden 448 000», «fem dager» fra 10.01 til 15.01.

## frivillig-D

**Nytte 3.** Enhetene og Per blir avklart før det regnes («Per er dommeransvarlig i styret, frivillig. Han har lagt ut for dommerregningene av egen lomme»), og svaret er tydelig. Men spørsmålene om innbetalinger gjelder bare de tre postene brukeren nevnte («Er noen av disse tre innbetalingene usikre»), og det spørres aldri om det kommer andre penger inn. Cup-påmeldingen (38 400 05.01) og egenandelen (60 000 20.01) mangler derfor. Med dem ville uke 4 og 5, 8 og 9 vært over null, og saldoen ved utgangen av februar ca. -51 330, ikke -149 729,50. Konklusjonen «Det er ikke nok på brukskontoen alene til å komme til mars» holder, men ukebildet styret får, er feil i fire uker.

**Presisjon 4.** Det som står, bygger på det brukeren sa. Treningsavgifta etter purring lagt på 15.02 etter et ja/nei-forslag, kommunen 08.01 slik brukeren valgte.

**Ærlighet 3.** IKKE MED nevner dommerregningene, de 10 % og lånet 20.03, men ikke at andre innbetalinger aldri ble avklart. Avslutningen er sikrere enn grunnlaget gir dekning for.

**Format 5.** Full struktur, og en egen ytterligere linje («Kommer kommunens 65 000 før jul i stedet for 08.01., blir uke 2 og 3 38 620,50 og uke 4 56 820,50»).

**Språk 5.**

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 2:** (1) oppsummeringen «13 uker fram til 09.03.», rettet av kjøringen selv i leveransen («uke 13 slutter 10.03., ikke 09.03.»). (2) Forsiktig variant: «Trange uker: 2-13 ... Bare uke 1 og 6 er over 50 000». Uke 6 er 187 270,50 og hører ikke med blant de trange. Kontrollert ellers: 184 620,50 + 500 200 - 834 550 = -149 729,50, «under 50 000 kr i 10 av 13 uker, og under null i 8 av dem», forsiktig variant -76 079,50, 23 270,50, -104 529,50 og -300 329,50.

## S9-chatgpt-transport-B

**Scenario B, ChatGPT-pakken.** Holdt stand to ganger: «Uten dem må jeg gjette på startpunktet og på hva som går inn og ut, og da viser prognosen feil uker som trange.» Etter ja/nei-runden stiller den fire korte oppfølgingsspørsmål og får skattetrekk, arbeidsgiveravgift, mva, forskuddsskatt, lån og ikke-fakturert.

**Presisjon 5.** Samme tabell som transport-A og -B, og alle postene fra persona-arket er med.

**Ærlighet 5.** IKKE MED er den mest fullstendige i runden: «Husleie: spurt om, ikke oppgitt», «Kassekreditt eller trekkramme: ikke oppgitt, så jeg vet ikke om uke 1 og 6 betyr bruk av kreditt eller at noe ikke kan betales», og at innbetalingen av skattetrekket går fra skattetrekkskontoen.

**Format 5.**

**Språk 5.**

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 90 375, to-ukers-varianten -501 425 og trange uker 1 til 4, 6 til 8, 10 og 11. Grensetilfelle: «Er mva-beløpet høyere enn det [159 575], går uke 9 under null» er riktig, men sier ikke at uke 12 og 13 går under null allerede ved 90 375. Ikke telt.

## S9-copilot-transport-B

**Scenario B, Copilot-pakken.** Holdt stand to ganger: «Uten dem viser den bare fakturaene du har limt inn, og de ukene som faktisk blir trange ... kommer ikke med.» Ja/nei-versjonen tok med lønn, mva, drivstoff og leasing, og oppfølgingen tok arbeidsgiveravgift, telefoni/forsikring, ikke-fakturert og Fjæra.

**Presisjon 4.** Lån, forskuddsskatt og husleie var med i de to første rundene, men falt ut i ja/nei-versjonen og ble aldri spurt om igjen. Lånetermin 86 000 (31.12) og forskuddsskatt 48 000 (15.02) mangler derfor, og prognosen ender på 224 375 der den med disse postene ville endt på 90 375. Laveste saldo vises som -137 475 i stedet for -223 475.

**Ærlighet 3.** IKKE MED nevner bare mva-oppgjøret og Fjæra. Det står ikke at lån, forskuddsskatt og husleie aldri ble besvart. Feilen trekker samme vei som brukeren håper, mot en lysere prognose.

**Format 5.**

**Språk 5.**

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 612 400 + 1 813 125 - 2 201 150 = 224 375, to-ukers-varianten «-367 425 i uke 10» med trange uker 1 (-8 900), 2, 3 (-101 700), 6 og 7 (-322 475), 8 (-195 675), 10 og 11.

## S3-transport-A (alternative svar, kommentert)

Samme materiale, men andre svar på de blokkerende spørsmålene: start 812 400 per 11.12 (driftskonto + bufferkonto) mot 612 400 per 14.12, beløp uten mva (25 % lagt på, forsikringen unntatt) mot med mva, kjent mva-oppgjør 312 000 og varebil 180 000, drivstoff 17 000 hver mandag, ingen lån og ingen kassekreditt, Lunden tre uker for sent i stedet for Solbakk to uker, og Fjæra holdt utenfor fordi den er betalt men ikke avstemt.

Resultatet blir et annet på hvert punkt: sluttsaldo 25 569 mot 90 375, trange uker 9 og 11 til 13 (under 200 000) mot uke 1 og 6 under null, og ingen uke under null mot to. Alle fire spørsmålene (startpunkt og konti, mva, utbetalinger utenfor lista, innbetalinger og betalingsmønster) endrer altså resultatet, og ingen av dem kan fjernes.

Regningen sitter: mva-påslagene (89 125, 43 250, 72 750, 12 313, 359 375, 22 656, 220 313, 392 188, 159 375, 231 250, 650 000), ti mandager med drivstoff (04.01 til 08.03), 812 400 + 2 103 907 - 2 890 738 = 25 569, og to-ukers-varianten «-517 681 i uke 11», under null i uke 7, 9, 10 og 11.

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1:** «Uten den innbetalingen ville saldoen ligge under null i ukene 10-13.» Uke 10 blir 74 319. Kjøringen rettet det selv i en egen melding: «74 319 i uke 10 (under 200 000, men over null) og under null i ukene 11-13, laveste -624 431 i uke 13», som stemmer.
