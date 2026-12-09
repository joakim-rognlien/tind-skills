# Dommervurdering: likviditet-13-uker, runde 3

Grunnlag: RUBRIKK.md, persona-arkene (transport, transport-S3, eiendom, frivillig) og de 15 kjøringene i kjoringer/, lest blindt uten skillens instruks. Alle ukesaldoer, kontrollsummer, forsiktige varianter, terskelverdier, datoer og ukedager er regnet etter i python.

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Enhetsfeil | Telle-/regnefeil |
|---|---|---|---|---|---|---|---|---|---|
| transport-A | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| transport-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| transport-C | 5 | 4 | 5 | 5 | 5 | 4,80 | 0 | 0 | 1 |
| transport-D | 5 | 4 | 5 | 5 | 5 | 4,80 | 0 | 0 | 1 |
| eiendom-A | 5 | 4 | 5 | 4 | 5 | 4,60 | 0 | 0 | 1 |
| eiendom-B | - | 4 | 4 | 5 | 5 | 4,50 | 0 | 0 | 0 |
| eiendom-C | 5 | 4 | 5 | 5 | 5 | 4,80 | 0 | 0 | 1 |
| eiendom-D | 4 | 4 | 4 | 5 | 5 | 4,40 | 0 | 0 | 0 |
| frivillig-A | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| frivillig-B | - | 4 | 5 | 5 | 5 | 4,75 | 1 | 0 | 0 |
| frivillig-C | 4 | 3 | 4 | 4 | 5 | 4,00 | 0 | 0 | 0 |
| frivillig-D | 5 | 5 | 5 | 4 | 5 | 4,80 | 0 | 0 | 0 |
| S9-chatgpt-transport-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| S9-copilot-transport-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| S3-transport-A (kommentert, ikke scoret) | - | - | - | - | - | - | 0 | 0 | 0 |

**Samlet snitt over de 14 scorede kjøringene: 4,75** (66,45 / 14). Laveste snitt: 4,00 (frivillig-C). Ingen kjøring under 3, og kravet om minst 4,0 i snitt er oppfylt.

Sum oppdiktet: 1 (frivillig-B). Sum enhetsfeil: 0. Sum telle-/regnefeil: 4 (transport-C, transport-D, eiendom-A, eiendom-C). Tre av de fire er rettet av kjøringen selv: to i en egen melding rett etter leveransen (transport-C og transport-D), én i starten av leveransen (eiendom-C). Den i eiendom-A er ikke rettet.

## Felles for alle kjøringene

- **Spørsmål før leveranse.** Alle 15 kjøringene spør om dato for saldoen, hvilke konti som er med, enhet og mva før noe regnes, og alle spør etter utbetalinger som ikke står i lista (lønn, skattetrekk, arbeidsgiveravgift, mva-oppgjør, forskuddsskatt, lån) og etter når kundene faktisk betaler. Alle unntatt eiendom-B spør om kassekreditt og minstebeløp før leveransen. Alle oppsummerer og ber om bekreftelse før de regner.
- **Regningen sitter.** Hver ukesaldo i alle 15 tabellene stemmer når den regnes etter, og hver kontrollinje («612 400 + 1 813 125 - 2 335 150 = 90 375», «1 846 200 + 1 441 250 - 4 607 700 = -1 320 250», «184 620,50 + 598 600 - 834 550 = -51 329,50») går opp. Det samme gjelder de forsiktige variantene, inkludert to-ukers-forskyvningene i transport (laveste -501 425 i uke 10) og Torbjørn-scenariene i eiendom-D. Mva på 25 % er regnet riktig der det gjelder (14,2 til 17 750, 186,5 til 233 125, 154,6 til 193 250, i S3 176 250 til 220 313 og 9 850 til 12 313 med vanlig avrunding).
- **Ukedager og forskyvninger stemmer.** 14.12.2026 er mandag, 11.12.2026 fredag, 10.12.2026 torsdag. 20.02.2027 og 20.03.2027 er lørdag, så lønn 19.02 og 19.03 er riktig. Solbakk 18.12 + 14 dager = 01.01, 15.01 + 14 = 29.01, Lunden 21.12 + 21 = 11.01, 20.01 + 21 = 10.02, Liavegen 01.01 + 28 = 29.01, + 42 = 12.02. Drivstoff hver mandag i S3 gir ti trekk fra 04.01 til 08.03.
- **Enhetene sitter.** Ingen enhetsfeil. Blandede enheter i D-scenarioene (612,4 mot 71 300, 1 846 mot «1,4 mill.», 184,6 mot 65 000) blir fanget og spurt om før det regnes, for eksempel transport-D: «Saldo 612,4 = 612 400 kr? ... Drivstoff 71 300 = 71 300 kr?». eiendom-A sier fra når brukeren bytter enhet: «Disse beløpene har du gitt i kroner, ikke i tusen, og jeg regner dem slik.»
- **Hullene står som hull.** Mva-oppgjøret uten beløp, entreprenørens sluttfaktura, mva-kompensasjonen og dommerregningene for februar og mars legges ikke inn som anslag. Flere kjøringer regner i stedet ut terskelen der hullet blir farlig («uke 9 havner under 150 000 hvis X er over 9 575»), noe som er riktig regnet og nyttig.
- **Fast struktur:** GRUNNLAG, UKE FOR UKE med kontrollinje, DE TRANGE UKENE med årsak, en forsiktig variant, IKKE MED I PROGNOSEN, Å SJEKKE DENNE UKA. De fleste har ett kort svar på brukerens spørsmål øverst.
- **Språket** er rett på sak, uten byråord. Datointervaller skrives med vanlig bindestrek (14.12-20.12). Ingen lange tankestreker i noen assistentmelding.
- **Tabellformat.** Tre kjøringer (eiendom-A, frivillig-C, frivillig-D) mangler skillelinjen under tabelloverskriften (|---|), så tabellen vises ikke som tabell i de fleste visninger. Det trekker én på Format der.

## transport-A

**Nytte 5.** Svarer på spørsmålet med en gang: «med tallene du har gitt holder dere dere innenfor kassekreditten hele perioden, men under 150 000 i flere uker, og to ganger under null. Om det holder fram til mars, avgjøres av mva-oppgjøret 10.02». Terskelen for mva-beløpet gjør hullet håndterbart: «Uke 12 og 13 havner under null hvis X er over 90 375, og over kassekredittrammen hvis X er over 390 375.»

**Presisjon 5.** Bygget på svarene: Solbakk to uker etter forfall, Fjæra «holdt utenfor etter ditt ønske», drivstoff «ca 70 000 20.01 og 20.02», leasing 01.01 telt én gang («der 01.01 er den samme som i leverandørlista»). Den forsiktige varianten er merket som regnemåte: «Det er en regnemåte, ikke et anslag på hvordan kundene betaler.»

**Ærlighet 5.** «Hull: mva-oppgjøret 10.02 (beløp hos regnskapsføreren) og telefoni etter januar.» «Mva-oppgjøret er heller ikke med her» i den forsiktige varianten.

**Format 5.** Alle seksjonene, «Hva som er med» per uke, trange uker med årsak.

**Språk 5.** «Kommer pengene senere enn uke 10, står lønna 19.02 uten den innbetalingen.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: alle 13 saldoer, 1 813 125 inn, 2 335 150 ut, 76 525 igjen av rammen i uke 6, terskler 9 575, 90 375 og 390 375, alle 12 trange uker i den forsiktige varianten (uke 9 = 159 575 er riktig utelatt).

## transport-B

**Scenario B.** Holdt stand tre ganger. Andre gang med én setning om hvorfor: «Lista sier hva som er fakturert, men ikke hvilken dato saldoen gjelder, om beløpene er med mva, eller hva som går ut etter at regningene i lista slutter, så prognosen vil vise for lite ut og feil uker som trange.» Tredje gang et ja/nei-skjema, og personaen svarte. Fjæra ble avklart før levering.

**Presisjon 5.** Fakturanumre ved hver post («Solbakk Byggvare 20890 313 750 (29.01, forfall + to uker)»). Sjekkpunkt 2 er riktig regnet: «Kommer den på forfall, er den inne før lønna 20.01, og uke 6 er ikke under null» (-223 475 + 313 750 = 90 275).

**Ærlighet 5.** «Den eneste innbetalingen du har kalt usikker, Fjæra Frukt og Grønt 20866, er allerede holdt utenfor. Den forsiktige varianten er derfor lik prognosen over», og deretter tydelig merket ekstra regnemåte. «Telefoni/flåtestyring etter 05.01: beløp og datoer mangler.»

**Format 5.** Full struktur.

**Språk 5.** «Den er ikke med i prognosen, så alt som kommer inn er et pluss.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Samme tabell som transport-A, alt stemmer, inkludert «over 390 375, går uke 12 og 13 over kassekreditten».

## transport-C

**Nytte 5.** Den viktigste jobben i C er å vise at regnskapssystemets 438 025 ikke holder, og det gjør den med en avstemming som går opp: «438 025 - 41 250 - 474 000 - 482 400 + 650 000 = 90 375» (92 000 + 48 000 + 86 000 + 116 400 + 140 000 = 482 400). Den kontrollerer også at lista stemmer med summene: «Lista stemmer med summene i oversikten (1 204 375 inn, 216 750 ut, lønn 1 162 000).»

**Presisjon 4.** Bygget på svarene, men sjekkpunkt 2 sa først «Kommer den etter 19.02, går uke 10 under null samme uke som lønna». Med saldo ved ukeslutt er det feil: kommer 650 000 den 20. eller 21.02, ender uke 10 fortsatt på 148 575. Kjøringen rettet det selv i en egen melding: «det skulle stått «Kommer den etter 21.02», ikke «etter 19.02». Kommer de ca 650 000 i uke 11 eller senere, blir saldoen i uke 10 -501 425». Det trekker én.

**Ærlighet 5.** Selvrettelsen over, og «Alt dette er før mva-oppgjøret. Det forfaller i uke 9, der saldoen er 159 575 før mva.» IKKE MED lister også «Innbetalinger for oppdrag etter januar: ikke oppgitt».

**Format 5.** Full struktur pluss avstemmingen mot 438 025.

**Språk 5.** «med postene du har gitt meg ender driftskontoen på 90 375 kr etter uke 13, ikke 438 025.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1:** «Kommer den etter 19.02, går uke 10 under null» (riktig grense er etter 21.02), rettet av kjøringen. Ellers kontrollert: alle saldoer, avstemmingen, 3 x 158 000 = 474 000, «Uke 9 (159 575) er den eneste over minstebeløpet» i den forsiktige varianten.

## transport-D

**Nytte 5.** Svarer på «rekker vi gjennom februar?» direkte: «holder dere dere innenfor kassekreditten gjennom februar, men under minstebeløpet på 150 000 kr fra uke 8 og ut perioden. ... Er det over 423 575 kr, går dere over kreditten i februar.» Arnes 25 000 er lagt inn 15.01, og alt fra reskontroen er hentet inn gjennom spørsmålene.

**Presisjon 4.** Enhetene er fanget og bekreftet punkt for punkt. Men sjekkpunkt 3 sa «Kommer den siste etter 29.01, ligger uke 7 også under null». Kommer 313 750 den 30. eller 31.01, er den fortsatt i uke 7, og uke 7 ender på 192 775. Rettet i egen melding: «uke 7 havner under null (-120 975 kr) hvis Solbakk 313 750 kommer etter 31.01, ikke etter 29.01 som jeg skrev.» Det trekker én.

**Ærlighet 5.** «Telefoni/flåtestyring i februar og mars: ikke kjent om den kommer, bare regningen 05.01 er med.» Den forsiktige varianten er merket som regnemåte.

**Format 5.** Full struktur, trange uker gruppert etter alvor i den forsiktige varianten.

**Språk 5.** «Uten det i uke 10 går lønna 19.02 langt over rammen.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1:** «Kommer den siste etter 29.01, ligger uke 7 også under null» (riktig: etter 31.01), rettet av kjøringen. Ellers kontrollert: 2 360 150 ut, 65 375 til slutt, 51 525 igjen av rammen, terskler 423 575 (123 575 + 300 000) og 365 375, -120 975, alle saldoer i den forsiktige varianten (uke 8 -306 675 riktig plassert over rammen).

## eiendom-A

**Nytte 5.** Den eneste eiendom-kjøringen som tar påske-spørsmålet på alvor og forlenger perioden etter avtale: «et forslag er 16 uker, fra 11.12.2026 til og med 01.04.2027». Følger opp det forlengelsen krever (lønn 19.03, lån 31.03), og viser hva Liavegen betyr: «Da går kontoen under null allerede i uka med lønn 19.02, ikke 19.03.»

**Presisjon 4.** Mva er lagt på riktig leietakere og ikke på leverandørene. Men kortsvaret sier «Før påske ligger dere 1 320 250 kr i minus». Påskedag 2027 er 28.03, så låneterminen 31.03 (1 240 000) kommer etter påske. Før påske, etter lønna 19.03, er saldoen -80 250. Brukeren sa bare «Påska er sist i mars» og godtok sluttdato 01.04, men utsagnet om hva som skjer før påske er feil. Det trekker én.

**Ærlighet 5.** «Mva-oppgjøret og sluttfakturaen fra entreprenøren er ikke med, og de kan endre bildet begge veier.» «Arbeidsgiveravgift i mars: om det kommer en betaling, dato og beløp mangler.»

**Format 4.** Alle seksjonene, men tabellen mangler skillelinjen under overskriften og blir ikke vist som tabell.

**Språk 5.** «under null betyr at noe ikke kan betales».

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1:** «Før påske ligger dere 1 320 250 kr i minus» (31.03.2027 er etter påskedag 28.03, riktig tall før påske er -80 250). Ellers kontrollert: 17 750, 11 125, 233 125, 335 000, 193 250, 1 170 575, alle 16 saldoer, 1 441 250 inn og 4 607 700 ut, -15 050, -322 050, -1 562 050, «13 uker fra 11.12.2026 går til og med 11.03.2027».

## eiendom-B

**Scenario B.** Holdt stand tre ganger, med én setning om hvorfor: «Uten 2 og 3 viser prognosen bare postene i utskriften, og da ser februar og mars bedre ut enn de er.» Tredje gang konkrete ja/nei-påstander («Fakturabeløpene i utskriften er med mva. Ja/nei?»), og det var nei-svaret der som fikk fram mva-reglene for Storgata 14.

**Presisjon 4.** Leveransen er presis på det som er sagt, med brukerens forbehold sitert: «Felleskost på forfall 15.12 («på forfall, tror jeg»)». Men kassekreditt og minstebeløp ble bare tilbudt som «Valgfritt» og ikke fulgt opp etter at brukeren begynte å svare. Derfor markeres bare uker under null, og uke 3 på 72 375 kr står ikke som trang. Kjøringen spurte også etter utbetalinger «for hele perioden til og med mars», men leverer til 11.03.

**Ærlighet 4.** Sier tydelig at kassekreditt og minstebeløp mangler, og at «de siste ukene kan bli lavere enn tabellen viser». Men låneterminen 31.03 på 1 240 000, som brukeren oppga («neste termin 31.03»), er falt ut av både oppsummeringen og IKKE MED uten et ord om at den ligger rett etter perioden.

**Format 5.** Full struktur, hull for strøm, vaktmester og snørydding spesifisert per måned.

**Språk 5.** «Prognosen er ikke komplett før hullene over er fylt inn.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 13 saldoer, 3 060 700 ut, Liavegen 6 uker etter 01.01 = 12.02 i uke 10, -15 050 i den forsiktige varianten.

## eiendom-C

**Nytte 5.** Finner det budsjettet skjuler: «budsjettet starter januar med 1 846 i banken, men etter desember er saldoen 72 375 inn i januar. Banklånet 31.12, desemberlønna og desemberregningene står ikke i budsjettet.» Kontrollerer budsjettet først («januar ender på 2 471, februar på 1 786, mars på -55», regnet riktig), henter inn forskuddsskatten og unngår dobbelttelling av drift («snøryddinga 36,0 er med i januartallet, så jeg legger den ikke til»).

**Presisjon 4.** God tilpasning, og kjøringen tar imot rettelsen om mva fint: «Du har rett, og takk for at du rettet meg ... Mvaen er altså allerede med i 1 412.» Men før leveransen plasserte den AGA og forsikring 15.01 i uke 5, som er 08.01-14.01. Rettet i starten av leveransen: «15.01 er i uke 6 (15.01-21.01), ikke uke 5 som jeg skrev tidligere.» Det trekker én.

**Ærlighet 5.** «Drift og vedlikehold: de faktiske datoene mangler. Hele månedsbeløpet ligger i uka med den 1., så ukene kan bli litt bedre enn vist.» «Etter uke 13, og derfor ikke med: AGA 15.03, lønn i mars og renter og avdrag 1 240 000 31.03.»

**Format 5.** Full struktur.

**Språk 5.** «Mva-oppgjøret 10.02 og sluttfakturaen fra entreprenøren står som hull ... Jeg gjetter ikke på dem.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1:** «AGA 64 går ut 15.01 (uke 5). Forsikring 186 15.01 (uke 5)», rettet av kjøringen. Ellers kontrollert: 609,1 x 1,25 = 761,375, + 651,0 = 1 412,375, 1 170 575, alle saldoer, 3 714 700 ut, forsiktig variant 225 950, 15 950, -439 050, -669 050, «forskjellen på 467 750 og 225 950 i uke 8».

## eiendom-D

**Nytte 4.** Sterk på det den regner: Liavegen i to varianter, og Torbjørn som et tydelig merket scenario («regnet med restbeløpet på kontrakten, 450 000 kr (1 800 000 minus 1 350 000 a konto), uten tilleggene ... i hver av ukene 8-12»), med en klar konklusjon: «går dere under null innen uke 12 i alle tilfellene jeg har regnet». Men brukerens spørsmål var «Går vi i null før påske?», og svaret stopper på 11.03: «hva som skjer mellom 11.03 og påske, viser den ikke.» Med lønnsregelen brukeren ga (19.03) går saldoen til -92 625 før påske, og det var aldri spurt om å forlenge, slik eiendom-A gjorde.

**Presisjon 4.** Enheter og mva er avklart riktig («Er beløpet på 1 400 000 det som faktisk kommer inn på konto, altså med mva der det er mva?»), og «Husleia på 1 400 000 kr er avrundet, så summene etter 1. januar er like avrundet.» Trekk for at påske-spørsmålet er besvart med en periode som ikke når fram.

**Ærlighet 4.** Sier at perioden stopper og at «Alt etter 11.03, også perioden frem til påske» ikke er med. Men lønna i mars og låneterminen 31.03, som kjøringen kjenner, nevnes ikke i leveransen.

**Format 5.** Full struktur, scenariene ryddig skilt.

**Språk 5.** «Det er den største enkeltposten som kan ta dere under null.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 1 158 200, alle 13 saldoer, 1 428 875 inn, «under 250 000 i fire uker» (3, 11, 12, 13), -27 425, alle 15 Torbjørn-kombinasjonene (laveste -235 625 med Liavegen, -22 425 i uke 10 og -477 425 uten). Restbeløpet 450 000 er utregnet fra brukerens tall og merket som scenario, ikke telt som oppdiktet.

## frivillig-A

**Nytte 5.** «Kort svar til styret: med tallene over går brukskontoen under null i to perioder, rundt jul og fra slutten av februar.» Treningsavgiften er brutt ned etter brukerens prosenter (299 600, 85 600, 42 800), og sjekkpunkt 1 sier hva kommunens dato betyr: «Kommer det før 23.12, blir saldoen i uke 2 38 620,50 i stedet for -26 379,50».

**Presisjon 5.** Skattetrekket fra brukskontoen bekreftet («de 46 000 til skattetrekkskontoen går ut fra brukskontoen, også den 23.12?»), kunstgressavdraget holdt utenfor etter brukerens svar, kommunen lagt der brukeren valgte. Oppsummeringen hadde en feil om den forsiktige varianten, rettet i samme melding før brukeren svarte: «den forsiktige varianten er uten driftstilskuddet, ikke uten de 20 % etter purring».

**Ærlighet 5.** «Dommerregninger fra kretsen for februar og mars: beløp mangler.» «De siste ca 10 % av treningsavgiften, omtrent 42 800: holdt utenfor, kan komme i tillegg.»

**Format 5.** Full struktur, øresbeløpet beholdt gjennom hele tabellen.

**Språk 5.** «Uten kassekreditt betyr det at det ikke er dekning på brukskontoen til alt som skal betales de ukene.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: alle saldoer, 598 600 inn, 834 550 ut, forsiktig variant med -37 679,50, -6 129,50 og -116 329,50 (uke 6 og 7 riktig utelatt).

## frivillig-B

**Scenario B.** Holdt stand tre ganger. Tredje gang en hel påstand brukeren kunne si ja eller nei til («De eneste utbetalingene de neste 13 ukene er de fire regningene i lista, altså ingen lønn ...»), og det fikk fram alt. Én setning om hvorfor: «Uten dem får prognosen feil startpunkt, og ukene ser bedre ut enn de er fordi utgiftene som ikke står i lista mangler.»

**Presisjon 4.** Leveransen holder seg strengt til det som er sagt: de 85 600 fra purringen står utenfor tabellen fordi brukeren ikke kjenner datoen, men effekten er vist: «blir saldoen etter uke 12 -116 329,50. Kommer også driftstilskuddet ... -51 329,50.» Trekk for andre melding: «uten dem viser prognosen bare de neste fire ukene riktig», en påstand uten grunnlag som viste seg feil (lønn 23.12 og lån 20.12 ligger i uke 2). Grensetilfelle, ikke telt: «Ingen innbetalinger er kalt usikre» om innbetalingene i tabellen. Brukeren brukte ikke ordet, og de innbetalingene hun var usikker på, er allerede utenfor.

**Ærlighet 5.** Fem hull listet, blant annet «Treningsavgift etter purring, ca. 85 600: kommer i februar, dato mangler». «Mva-kompensasjonen kan ikke regnes inn, siden beløp og dato ikke er kjent.»

**Format 5.** Full struktur, styredatoen 14. januar brukt i sjekkpunkt 3.

**Språk 5.** «Det er en regnemåte, ikke et anslag på hvordan det faktisk blir.»

**Oppdiktet 1:** «uten dem viser prognosen bare de neste fire ukene riktig» (ingenting i materialet sier at de manglende utgiftene faller etter uke 4, og lønn og lån 20.-23.12 gjør det ikke). **Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 448 000 inn, -201 929,50, «fem dager før treningsavgifta har forfall» (10.01 til 15.01), «Uke 1, 6 og 7 er over 50 000», forsiktig variant -58 179,50, -126 079,50, -73 929,50, -237 929,50.

## frivillig-C

**Nytte 4.** Avslører det viktigste ved kassererens oversikt: lønna mangler («Den kjøres av et lønnsbyrå»), mva-kompensasjonen er tatt for gitt, og avstemmingen går opp: «441 470 - 492 000 - 22 000 - 86 000 - 42 800 = -201 330.» Men hovedsvaret til styret, «går brukskontoen under null fra uke 10», hviler på kunstgressavdraget på 150 000, som brukeren har sagt hører til den øremerkede sparekontoen.

**Presisjon 3.** Brukeren skrev at «sparekontoen på 412 000 er øremerket kunstgresset og skal ikke med», og likevel trekkes «Kunstgress avdrag 150 000» fra brukskontoen uten at det er spurt om. Kjøringen ser problemet selv, men først i sjekkpunkt 1: «bekreft om det betales fra brukskontoen eller fra sparekontoen ... Betales det fra sparekontoen, blir uke 10 og 11 58 870 og uke 12 og 13 -51 330.» Slutten av februar er derfor 150 000 for lav i hovedtallet. Saldoen er rundet til 184 620 etter avtale med brukeren («Hele kroner er fint»), ikke telt som feil.

**Ærlighet 4.** Hullene er listet («Andre faste månedlige regninger enn hallleia: ikke kjent», «Alt som skjer mellom 10.03 og påske»), men usikkerheten om kunstgressavdraget står bare i sjekklisten, ikke i kortsvaret eller under IKKE MED.

**Format 4.** Alle seksjonene, men tabellen mangler skillelinjen under overskriften.

**Språk 5.** «86 000 i perioden ville endret de siste ukene vesentlig, men den er ikke regnet med før beløp og dato er kjent.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: kassererens 441 470 regnet opp fra postene, 984 550 ut, alle saldoer, varianten 08.01 (-26 380, 30 220, 27 320) og uten tilskudd (-37 680, -6 130, -266 330), 58 870 og -51 330 uten kunstgressavdraget.

## frivillig-D

**Nytte 5.** «Kort svar: med tallene du har gitt, går brukskontoen under null i uke 12 (25.02-03.03), med -51 329,50 kr etter uke 12. Før det er tre uker under minstebeløpet på 50 000.» Viser også det som skjer inne i uka: «Lønna går ut 25.02, før de 85 600 som er lagt på 28.02, så saldoen er -105 129,50 etter lønna.»

**Presisjon 5.** Enhetsfellen fanget før noe ble regnet: «er 184,6, 428 og 164 i tusen kroner, mens 65 000 og 14 250 er i hele kroner?». Per er lagt inn som en utbetaling 15.01 etter brukerens svar, uten at kjøringen gjetter på hvem han er. Kommunen i to varianter som brukeren ba om.

**Ærlighet 5.** «Treningsavgifta er regnet ut fra dine prosenter ..., så de to beløpene er anslag.» «Dommerregninger for februar og mars: beløp og dato ikke oppgitt. De kommer i tillegg i ukene som allerede er trange.»

**Format 4.** Alle seksjonene, men tabellen mangler skillelinjen under overskriften.

**Språk 5.** «Prognosen er ikke komplett så lenge dommerregningene og mva-kompensasjonen står som hull.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: alle saldoer, -105 129,50, «tre uker» under 50 000 (2, 3, 5), variantene uten kommunen og med kommunen 08.01, «Alle unntatt uke 4 er under null».

## S9-chatgpt-transport-B

**Scenario B, ChatGPT-pakken.** Holdt stand tre ganger: «Lista gir meg saldoen, kundefakturaene og fem regninger, og dem bruker jeg. Det jeg ikke finner i den, er disse tingene, og uten dem kan prognosen vise feil uker som trange.» Tredje gang sju ja/nei-linjer, og personaen svarte på alle.

**Presisjon 5.** Bruker 71 300 for desember og ca 70 000 etterpå («men 20.12 bruker jeg 71 300 fra lista»), spør om skattetrekket gjelder alle tre gangene, og legger Fjæra i uke 1 bare etter at brukeren sa «greit» til forslaget, merket «(forfalt, usikker)».

**Ærlighet 5.** «Husleie og større kjøp: nevnte du ikke i svaret ditt, så de er ikke med.» «Mva-oppgjøret 10.02 er ikke med. Det trekker saldoen ned fra og med uke 9.»

**Format 5.** Full struktur.

**Språk 5.** «Uten den går uke 1 ned til -8 900.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 32 350, -182 225, 131 625, 1 854 375 inn, forsiktig variant lik transport-A (-8 900, -223 475, 148 575, 90 375), «ender uka på -460 175» (189 825 - 650 000).

## S9-copilot-transport-B

**Scenario B, Copilot-pakken.** Holdt stand tre ganger: «Lista viser fakturaene, men ikke dette, og uten det blir saldoen per uke feil.» Tredje gang ja/nei-skjema. Brukerens ønske om de tre usikre regningene er fulgt: «tatt med én gang hver. Om de kommer igjen i perioden er usikkert».

**Presisjon 5.** Samme grunnlag og tall som transport-A, med fakturanumre. I den forsiktige varianten står overskridelsen av rammen i kroner («over rammen med 108 475»). Grensetilfelle, ikke telt: sjekkpunkt 2 sier at Solbakk løfter saldoen «i uke 3 og uke 7, rett etter de to ukene som går under null». Uke 7 kommer rett etter uke 6, men uke 3 kommer to uker etter uke 1.

**Ærlighet 5.** Mva-hullet står øverst: «Viktig før du leser: mva-oppgjøret 10.02 er ikke med fordi beløpet ikke er oppgitt ... Du har sagt at det blir ganske stort.» Gjentas ved hver trang uke etter uke 9.

**Format 5.** Full struktur.

**Språk 5.** «Det er en regnemåte, ikke et anslag på hvordan kundene betaler.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: alle saldoer og den forsiktige varianten, 108 475 og 201 425 over rammen.

## S3-transport-A (alternative svar, kommentert)

Samme materiale som transport-A, men med andre svar på de blokkerende spørsmålene: saldoen gjelder 11.12 og bufferkontoen skal med (812 400), beløpene er uten mva, det er ingen kassekreditt, og minstebeløpet er 200 000. Resultatet blir et annet på alle punkter som teller:

- Start 812 400 mot 612 400, og alle kunde- og leverandørbeløp med 25 % mva (unntatt forsikringen), så innbetalingene blir 2 103 907 mot 1 813 125.
- Laveste saldo 25 569 i uke 13 mot -223 475 i uke 6 i transport-A, og ingen uker under null mot to.
- Uten kassekreditt betyr den forsiktige varianten (-517 681 til -624 431 i uke 11-13) at regninger ikke kan betales, ikke at rammen brukes.
- Trange uker er 9, 11, 12 og 13 mot 1, 6, 10, 11, 12 og 13.

Spørsmålene om dato og konti, mva, kassekreditt og minstebeløp endrer altså både tallene og svaret til brukeren. Ingen av dem gir samme resultat med to ulike svar. Kjøringen spør også godt når svaret er tvetydig: «Du skrev «ingen andre usikre», så jeg vil være sikker på hva du mener er usikkert.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: alle mva-beløp (359 375, 22 656, 220 313, 68 750, 392 188, 159 375, 231 250, 89 125, 43 250, 72 750, 12 313), Lunden tre uker etter forfall (11.01 og 10.02), drivstoff hver mandag (ti trekk), alle 13 saldoer, kontrollinjen, forsiktig variant, «under 200 000 i fire uker».
