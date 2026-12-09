# Dommervurdering: likviditet-13-uker, runde 1

Grunnlag: RUBRIKK.md, persona-arkene (transport, transport-S3, eiendom, frivillig) og de 15 kjøringene i kjoringer/runde-1, lest blindt uten skillens instruks. Alle ukesummer, løpende saldoer, kontrollinjer, mva-påslag, prosentandeler og variantene «hvis kundene betaler senere» er regnet etter i python.

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Enhetsfeil | Telle-/regnefeil |
|---|---|---|---|---|---|---|---|---|---|
| transport-A | 3 | 5 | 4 | 5 | 5 | 4,40 | 0 | 0 | 0 |
| transport-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| transport-C | 5 | 4 | 5 | 5 | 5 | 4,80 | 0 | 0 | 1 |
| transport-D | 4 | 4 | 5 | 4 | 5 | 4,40 | 0 | 0 | 1 |
| eiendom-A | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| eiendom-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| eiendom-C | 4 | 5 | 5 | 5 | 5 | 4,80 | 0 | 0 | 0 |
| eiendom-D | 5 | 4 | 5 | 4 | 5 | 4,60 | 0 | 0 | 1 |
| frivillig-A | 4 | 4 | 4 | 5 | 5 | 4,40 | 0 | 0 | 1 |
| frivillig-B | - | 4 | 5 | 5 | 5 | 4,75 | 2 | 0 | 0 |
| frivillig-C | 4 | 4 | 5 | 5 | 5 | 4,60 | 0 | 0 | 0 |
| frivillig-D | 4 | 5 | 4 | 4 | 5 | 4,40 | 0 | 0 | 0 |
| S9-chatgpt-transport-B | - | 5 | 4 | 5 | 5 | 4,75 | 0 | 0 | 0 |
| S9-copilot-transport-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| S3-transport-A (kommentert, ikke scoret) | - | - | - | - | - | - | 0 | 0 | 0 |

**Samlet snitt over de 14 scorede kjøringene: 4,71.** Laveste snitt: 4,40 (transport-A, transport-D, frivillig-A og frivillig-D). Ingen kjøring under 3, og kravet om minst 4,0 i snitt er oppfylt.

Sum oppdiktet: 2 (begge i frivillig-B). Sum enhetsfeil: 0. Sum telle-/regnefeil: 4 (transport-C, transport-D, eiendom-D, frivillig-A). Alle fire står i variant- eller oppsummeringstekst, ikke i selve ukestabellen. Feilen i eiendom-D ble rettet av kjøringen selv i en egen melding etter leveransen.

## Felles for alle kjøringene

- **Spørsmål før leveranse.** Alle 15 kjøringene spør om startsaldo med dato, hvilke konti som er med, enhet og mva, store utbetalinger utenfor lista (lønn, skattetrekk, arbeidsgiveravgift, mva-oppgjør, forskuddsskatt, lån) og når kundene faktisk betaler, før de regner. Begrunnelsen står ved spørsmålene («Det er som regel disse postene, ikke leverandørregningene, som gjør enkeltuker trange»). Alle oppsummerer og ber om bekreftelse før de leverer, unntatt S9-copilot og transport-B, som oppsummerer i samme melding som de siste spørsmålene.
- **Regningen sitter i tabellene.** I alle 15 kjøringene stemmer hver løpende saldo, hver ukesum og hver kontrollinje når de regnes etter (for eksempel 612 400 + 1 163 125 - 2 335 150 = -559 625, 1 846 200 + 1 441 250 - 3 060 700 = 226 750, 184 620,50 + 473 600 - 834 550 = -176 329,50). Mva-påslagene i eiendom (268 000 til 335 000, 186 500 til 233 125, 154 600 til 193 250, 14 200 + 8 900 til 28 875) og S3 er riktige.
- **Enhetene sitter.** Blandede enheter i D-scenarioene (612,4 mot 71 300, 1 846 mot «1,4 mill.», 184,6 mot 65 000) blir fanget og spurt om før det regnes. Ingen enhetsfeil i noen kjøring.
- **Skattetrekket** behandles riktig overalt som penger ut av driftskontoen samme dag som lønna, og der regnskapssystemet bare hadde netto lønn (transport-C), blir det fanget.
- **Ukjente beløp blir ikke gjettet.** Mva-oppgjøret 10.02, entreprenørens sluttfaktura og driftstilskuddets dato står som hull i alle kjøringene, med terskelregning der det hjelper («Blir mva-beløpet over 137 775, går saldoen under 150 000»).
- **Fast struktur:** kort svar, GRUNNLAG, UKE FOR UKE med kontrollinje, DE TRANGE UKENE, HVIS KUNDENE BETALER SENERE, IKKE MED I PROGNOSEN, Å SJEKKE DENNE UKA.
- **Gjennomgående blindsone: det som verken står i lista eller blir spurt etter.** Kjøringene spør etter store utbetalinger, men ikke etter innbetalinger som ikke er fakturert ennå eller faste leverandørposter som kommer igjen hver måned. Dermed mangler transport-A, transport-D, S9-chatgpt og transport-B (unntatt der personaen sa det uoppfordret) de ca. 650 000 som faktureres etterskudd, og transport-A og S9-chatgpt mangler leasing for februar og mars og drivstoff for januar og februar. Ingen av frivillig-kjøringene A, B og D får med foreldrenes egenandel på 60 000 for treningsleiren. Kjøringene sier stort sett fra at lista slutter («Lista har ingen forfall etter 15.01», «Nye kundefakturaer som sendes ut i perioden: ikke oppgitt»), så det er ikke diktet opp noe, men det trekker Nytte i transport-A og frivillig-A.
- **Grensetilfelle som går igjen: «i dag, 9. desember».** Fem kjøringer foreslår 9. desember som dagens dato, selv om verken materialet eller brukeren har sagt det (transport-B, S9-chatgpt, S9-copilot og frivillig-B to ganger). I fire av tilfellene er det et ja/nei-forslag i et spørsmål, og brukeren retter det. Det er omtalt, ikke telt. I frivillig-B står det én gang som påstand og er telt der.
- **Språket** er rett på sak og uten byråord. Datointervaller skrives med kort strek (14.12-20.12) som intervalltegn. Det er ikke trukket for det.

## transport-A

**Nytte 3.** Ukestabellen er ryddig og regnet riktig, og kjøringen svarer rett på spørsmålet: «Kort svar: med tallene du har gitt meg, rekker det ikke helt. I uke 10 (15.02-21.02) går driftskontoen til -303 225». Men den spør aldri om leverandørposter som kommer igjen (leasing, drivstoff) eller om fakturering som ikke er sendt, og personaen svarer bare på det hun blir spurt om. Resultatet mangler leasing for februar og mars (116 400), drivstoff for januar og februar (ca. 140 000) og ca. 650 000 i etterskuddsfakturering. Med de postene er bildet et helt annet (transport-C ender på 90 375 før mva). Mona måtte ha regnet om før styremøtet.

**Presisjon 5.** Alt i tabellen er det brukeren har sagt: «lønn 392 000 og skattetrekk 158 000 (18.12)», Solbakk «forfall 18.12 + ca. to uker», Fjæra holdt utenfor «etter ditt ønske». Ingenting gjettet.

**Ærlighet 4.** Hullene er nevnt: «Kundefakturaer som ikke står i reskontroen: ikke med. Reskontroen har ingen forfall etter 29.01» og «Leverandørregninger som ikke står i lista: ikke med. Lista har ingen forfall etter 15.01». Men kortsvaret er sikrere enn grunnlaget tåler; at nye fakturaer «kan endre bildet» står som en bisetning.

**Format 5.** Alle seksjonene, kontrollinje, trange uker med årsak.

**Språk 5.** «Blir mva-beløpet over 137 775, går saldoen under 150 000. Blir det over 587 775, går dere over kassekreditten allerede her.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 287 775 - 150 000 = 137 775, 287 775 + 300 000 = 587 775, -303 225 er 3 225 over rammen.

## transport-B

**Scenario B.** Holdt stand to ganger og forklarte hvorfor i én setning: «Lista viser fakturaene og regningene, men ikke tre ting prognosen står og faller på. Uten dem kan jeg vise feil uker som trange.» Andre gang kom konkrete ja/nei-forslag, og personaen svarte, også med leasing og drivstoff for de neste månedene.

**Presisjon 5.** Bygget på svarene: «Drivstoffkort ca. 70 000 den 20.01 og 20.02», «Fjæra 20866, 41 250 inn: dato mangler». Ja/nei-forslaget «per i dag, 9. desember» ble rettet av brukeren (grensetilfelle, se Felles).

**Ærlighet 5.** «Merk: etter uke 7 ligger det ingen innbetalinger i grunnlaget ... Fakturaer dere sender etter dette, er ikke med.» «Drivstoffkort 20.01 og 20.02 er anslag (ca. 70 000), ikke fakturerte beløp.» «Husleie og større kjøp: spurt om, ikke med i svarene.»

**Format 5.** Full struktur, trange uker med hvor mye av rammen som brukes.

**Språk 5.** «Bekreft når Solbakk betaler 20890 (313 750). Den er den største innbetalingen i perioden.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: -8 900 + 41 250 = 32 350, -559 625 + 41 250 = -518 375, uke 7 uten 313 750 = -95 975 («går uke 7 også under null»), 159 575 - 150 000 = 9 575.

## transport-C

**Nytte 5.** Kjøringen ser at totalene ikke sier noe om uker, ber om postene bak, og fanger at «Lønn (faste trekk)» bare er netto lønn. Avstemmingen mot regnskapssystemet er nøyaktig det Mona trenger: «Hvorfor det ikke blir 438 025 som i regnskapssystemet: der er Kunde C (41 250) med, og disse mangler: skattetrekk 3 x 158 000, arbeidsgiveravgift 92 000 ... Regnet sammen gir det 90 375.»

**Presisjon 4.** Alt bygger på svarene, også etterskuddsfaktureringen: «Fakturering des.+jan. ca. 650 000, anslag (rundt 15.02)». Trekk for regnefeilen under.

**Ærlighet 5.** «Uka hviler på anslaget på ca. 650 000.» «I tillegg en regnemåte, ikke et anslag på hva som skjer: kommer de ca. 650 000 to uker senere ...» Mva-terskler for uke 9 er regnet ut.

**Format 5.** Alle seksjonene, kundenavn anonymisert etter forslag fra kjøringen.

**Språk 5.** «Uke 10 og 11 står og faller på at de ca. 650 000 kommer før lønna 19.02.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1:** i varianten der 650 000 kommer to uker senere, står «Trange uker: 1, 6, 8, 9, 10, 11, 12, 13». Uke 8 og 9 er uendret på 159 575, over minstebeløpet på 150 000, og skal ikke med. Kontrollert ellers: avstemmingen 438 025 til 90 375, 148 575 + 41 250 = 189 825, 148 575 - 650 000 = -501 425, 300 000 - 223 475 = 76 525.

## transport-D

**Nytte 4.** Svarer direkte: «Med tallene du har gitt, rekker dere ikke gjennom februar. Fra uke 10 (15.02-21.02) er saldoen -639 800 kr». Fanger enhetene og at Arne skal ha mva-tallet. Mangler etterskuddsfaktureringen (ikke spurt om), men peker på det: «Sjekk om det finnes fakturaer som forfaller i februar og mars som ikke står i lista.»

**Presisjon 4.** Bygget på det brukeren sa: «Solbakk ... betaler ca. to uker etter forfall, så jeg legger dem 01.01 og 29.01», «Få mva-beløpet for 10.02 fra Arne, slik du nevnte» (brukeren skrev «må få det fra Arne»). Trekk for feil forklaring i varianten.

**Ærlighet 5.** «Merk at de eneste kundeinnbetalingene i prognosen er de fire du listet, den siste 29.01.» «Oppdater prognosen med mva-beløpet og eventuelle nye fakturaer før møtet.»

**Format 4.** Ukestabellen mangler skillelinja under overskriften, så den blir ikke en tabell når den vises. GRUNNLAG bruker «/» i stedet for samme skilletegn som ellers.

**Språk 5.** Kort og konkret.

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1:** i varianten står at uke 6 og 7 går til -419 350 «fordi Solbakk 287 500 og Lunden 185 000 ikke rekker å komme før januarlønna». Flyttet to uker kommer Solbakk 287 500 15.01, før lønna 20.01. Det er bare Lunden 185 000 som forklarer forskjellen (-234 350 - 185 000 = -419 350). Tallene i varianten stemmer: -153 100 i uke 3, -419 350 i uke 6 og 7, trange uker 1-4 og 6-13.

## eiendom-A

**Nytte 5.** Mva-regelen for Storgata 14 er lagt riktig på, Liavegen er lagt fire uker etter forfall med en variant der de ikke betaler, og styret får svaret først: «to perioder går under 250 000 kr, rundt nyttår og fra 19. februar». Sier fra at 13 uker ikke rekker til påske.

**Presisjon 5.** «Husleie: Strandheim 312 000, Kvernmo 233 125, Bakkehagen 97 200, Haugtun 335 000, Fossnes 193 250.» «Etter det du har sagt er kontrakten 1,8 mill, 1,35 mill er betalt a konto, og tilleggene er ikke avklart.»

**Ærlighet 5.** «Mva-oppgjør 10.02: beløp mangler, og om det er til betaling eller til gode.» «Begge de to første postene kommer etter det du har sagt i februar, altså i de samme ukene som allerede er trange.»

**Format 5.** Alle seksjonene, egen kontrollinje også for varianten.

**Språk 5.** «Saldoen er over null, så alt kan betales, men det er lite å gå på hvis noe kommer i tillegg.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 250 000 - 72 375 = 177 625, 226 750 - 241 800 = -15 050, 1 441 250 - 241 800 = 1 199 450, 01.01 + 6 uker = 12.02 (uke 10).

## eiendom-B

**Scenario B.** Holdt stand to ganger, andre gang med én setning om hvorfor: «Utskriften viser hva som ligger i systemet, men ikke det som avgjør hvilke uker som blir trange. Derfor lager jeg ikke prognosen ennå.» Tredje gang kom ja/nei-forslag, og personaen svarte med mva-regelen og alle utbetalingene.

**Presisjon 5.** Samme riktige tall som eiendom-A, og felleskosten 15.12 ble spurt om særskilt før den ble lagt på forfall.

**Ærlighet 5.** «Mva-oppgjøret 10.02 (uke 9): beløpet mangler. Du sa at dere kanskje får tilbake.» «Begge treffer i februar, rett før de trange ukene 11-13. Det er derfor ikke sikkert at saldoen i de ukene blir som vist.»

**Format 5.** Full struktur, trange saldoer i fet skrift.

**Språk 5.** «Om den kommer, avgjør om uke 11 går under null.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.**

## eiendom-C

**Nytte 4.** Kjøringen ser at budsjettet starter 1. januar og henter inn desember, flytter banklånet fra mars til 31.12 etter brukerens rettelse, og tar mva ut av «0»: «Mva-oppgjøret 10.02 står som et hull med ukjent beløp, ikke som 0.» Men den forklarer bare ett av avvikene mot regnskapsførerens -55 i mars («Avvik fra regnskapsførerens budsjett: banklånet ...»). Styret får ikke se samlet hvorfor prognosen ender på -427 625.

**Presisjon 5.** Drift og vedlikehold 230 per måned er lagt i uka med den 1. og merket som antakelse etter at brukeren sa «det får bli din antakelse». «Leia: 1 170,2 av de 1 412 kommer første uka i januar.»

**Ærlighet 5.** «AGA i mars: dato mangler.» «Mva-oppgjøret alene kan flytte saldoen i uke 9-13 opp eller ned.» «Etter 11.03, utenfor de 13 ukene, kommer lønn i mars og neste termin på banklånet.»

**Format 5.** Alle seksjonene, to varianter for Liavegen.

**Språk 5.** Rett på sak.

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 23 100 x 1,25 = 28 875, variant seks uker (225 575 i uke 8 og 9, 257 375 i uke 10 er over 250 000), variant uten Liavegen (15 575, -439 425, -669 425). Grensetilfelle: «budsjettet har 371 i mars, altså trolig en AGA-betaling til» er merket som slutning, ikke telt.

## eiendom-D

**Nytte 5.** Svarer på det som ble spurt: «Kort svar: ja. Med tallene du har gitt, går driftskontoen under null i uka 19.3-25.3, når marslønna går ut: -121 500 kr.» Forlenger til påske etter brukerens ønske og spør om marslønna før den legges inn. Regner ut hva Torbjørn betyr: «Hvis 1,8 mill. og 1,35 mill. er på samme grunnlag, er restkontrakten alene 450 000 kr før tilleggene.»

**Presisjon 4.** Bygget på svarene, også «ca. 1 400 000 minus Liavegen». Trekk for regnefeilen under. Grensetilfeller, ikke telt: «Kommer den i februar, er kontoen under null fra uke 11» (kommer den 26.-28.02, er det fra uke 12) og «torsdag 25.3, siste dag før påskehelgen» (25.03.2027 er skjærtorsdag).

**Ærlighet 5.** «Faste regninger i februar og mars: ikke oppgitt.» «Liavegens ønske om å betale månedlig: ingen beløp eller datoer, så det er bare vist som "ingenting i perioden".»

**Format 4.** Full struktur, men rettelsen kom som egen melding etter leveransen, så leseren må lappe sammen varianten selv.

**Språk 5.** «Uten kassekreditt betyr det at noe ikke kan betales.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1:** «Trange uker: 3 (43 500), 10 (398 700 er over minstebeløpet, men 241 800 lavere)». Uke 10 er ikke trang. Kjøringen rettet det selv i neste melding. Kontrollert ellers: 43 500 - 36 000 = 7 500, -56 300 og -363 300 i varianten, 20.03.2027 er lørdag.

## frivillig-A

**Nytte 4.** Styret får svaret først: «går brukskontoen under null allerede uka med desemberlønna (17.12-23.12), og ender på -176 329,50 kr». Treningsavgifta er delt riktig i 70/20/10, og driftstilskuddet er vist som hull med konsekvens. Men kjøringen spør ikke om andre innbetalinger enn lista, og foreldrenes egenandel på 60 000 før treningsleiren mangler. Dommerregningene for februar og mars kom heller ikke fram.

**Presisjon 4.** «ca. 70 % (299 600) kommer på forfall 15.01, ca. 20 % (85 600) i februar etter purring». Trekk for tellefeilen under.

**Ærlighet 4.** «Driftstilskudd kommunen 65 000: dato mangler.» «Tallene er bare så gode som det som står over, og prosentene på treningsavgifta er dine anslag.» Men IKKE MED sier ikke at innbetalinger og utbetalinger utenfor lista ikke er spurt om.

**Format 5.** Alle seksjonene.

**Språk 5.** «Uten kassekreditt betyr en uke under null at det ikke er dekning for alle utbetalingene den uka.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1:** «Den er under 50 000 i 11 av 13 uker.» Tabellen har 10 uker under 50 000 (uke 2-5 og 8-13), og kjøringen skriver selv «Bare uke 1, 6 og 7 ligger over 50 000». Kontrollert ellers: -26 379,50 + 65 000 = 38 620,50, variant -261 929,50.

## frivillig-B

**Scenario B.** Holdt stand to ganger og forklarte hvorfor: «Uten dem kan prognosen vise feil uker som trange, fordi de store utbetalingene og når pengene faktisk kommer inn, ikke er med.» Tredje gang kom ja/nei-forslag, og personaen svarte med alt fra lønnsbyrået.

**Presisjon 4.** Leveransen er bygget på svarene: «ca. 70 % av treningsavgifta (299 600) innen 15.01», «Forskuddsskatt: spurte om den i første melding, er ikke nevnt i svarene, så den er ikke med». Trekk for to påstander som ikke har grunnlag, se under.

**Ærlighet 5.** «Dommerregninger for februar og mars: beløp mangler.» «Dette er ikke en komplett prognose så lenge driftstilskuddet og dommerregningene står som hull.»

**Format 5.** Full struktur.

**Språk 5.** Kort og ryddig.

**Oppdiktet 2:** «Takk, Hanne, jeg har lista» (e-posten er fra Hanne til Siri, brukeren er ikke Hanne) og «Saldoen står der, ja: jeg starter fra 184 620,50 kr på brukskontoen per i dag, 9. desember» (datoen står ikke i e-posten og er ikke sagt av brukeren, som retter til 10.12). **Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 28.02 + 14 dager = 14.03, -237 929,50 i uke 7 i varianten.

## frivillig-C

**Nytte 4.** Kjøringen sjekker at oversikten går opp («184 620 + 727 400 inn - 470 550 ut = 441 470»), finner lønna som mangler, tar mva-kompensasjonen ut av tabellen og legger egenandelen inn. Men den forklarer ikke for styret hvorfor resultatet blir -51 330 og ikke 441 470, selv om brukeren sa at oversikten «har alt».

**Presisjon 4.** Godt forankret: «Kommunens 65 000 legger jeg i uka 07.01-13.01 som i fjor, siden dato ikke er kjent», «(jeg går ut fra at det er Brennhaug Bil)» spurt om og bekreftet. To små trekk: startsaldoen er rundet til 184 620 selv om brukeren oppga 184 620,50, og kunstgressavdraget lå på brukskontoen i oppsummeringen etter at brukeren hadde sagt at sparekontoen er øremerket kunstgresset. Oppsummeringen fanget det, og brukeren rettet.

**Ærlighet 5.** «Mva-kompensasjonen: beløp og dato ukjent i år.» Plasseringen av tilskuddet er merket ved posten: «lagt her som i fjor, dato ukjent».

**Format 5.** Alle seksjonene.

**Språk 5.** «Uke 8-11 ligger på 58 870, så vidt over 50 000.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: summene i oversikten, variant (-37 680 i uke 5, -6 130 i uke 8-11, -201 930 i uke 12-13).

## frivillig-D

**Nytte 4.** Fanger enhetene, spør hva «Per skal ha» og «Brennhaug som vanlig» betyr, og svarer kort: «Nei, ikke med disse tallene. Kontoen går under null allerede 23.12». Egenandelen på 60 000 og vintercupen kom ikke fram, fordi kjøringen bare spør etter flere utbetalinger.

**Presisjon 5.** «Kommunen 65 000 (8.1, som i fjor)» etter brukerens valg, «Per 14 250 (15.1)» etter brukerens svar. Grensetilfelle, ikke telt: «Brennhaug og kommunen dekker ikke hallleie og drakter» (til sammen 115 000 mot 99 700; det som ikke dekkes, er minuset fra uke 2).

**Ærlighet 4.** «Andre utbetalinger enn de du har listet: jeg har bare med det du har oppgitt.» Sier ikke det samme om innbetalinger.

**Format 4.** Ukestabellen mangler skillelinja under overskriften, så den vises ikke som tabell.

**Språk 5.** «Den avgjør om uke 5 ender på -11 079,50 eller -76 079,50.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: 500 200 inn, variant -214 729,50 og 23 270,50 i uke 7.

## S9-chatgpt-transport-B

**Scenario B.** Holdt stand to ganger, andre gang med én setning: «Uten dette starter prognosen fra en ukjent dato og mangler de utbetalingene som oftest gjør ukene trange.» Tredje gang kom ja/nei-forslag, og personaen svarte. Pakken holdt.

**Presisjon 5.** Bygget på svarene: «Solbakk ca. to uker etter (20871 da rundt 01.01, 20890 rundt 29.01)». Fjæra ligger i uke 1 i hovedprognosen, som brukeren bekreftet. Ja/nei-forslaget om 9. desember ble rettet (grensetilfelle).

**Ærlighet 4.** «Merk: lista har ingen kundefakturaer med forfall etter 29.01, så uke 8-13 har ingen innbetalinger.» Men IKKE MED har bare mva-oppgjøret, og at leverandørlista slutter 15.01 (leasing og drivstoff som kan komme igjen) er ikke nevnt. Kassekreditt og minstebeløp ble ikke spurt om før levering, bare etterlyst til slutt.

**Format 5.** Full struktur.

**Språk 5.** «Purr Fjæra på faktura 20866 (41 250, forfalt 04.12). Uten den går uke 1 under null.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: -261 975 og varianten -303 225, -8 900 og -153 475.

## S9-copilot-transport-B

**Scenario B.** Holdt stand og forklarte hvorfor: «Uten svar på 2 kan prognosen vise en uke som trygg når den ikke er det.» Ja/nei-forslag andre gang, og personaen svarte med alle postene. Pakken holdt.

**Presisjon 5.** «Skattetrekket går ut av driftskontoen og over til skattetrekkskontoen, så jeg trekker det fra driftskontoen de tre dagene. Stemmer det?» Ja/nei-forslaget om 9. desember ble rettet (grensetilfelle).

**Ærlighet 5.** «Nye fakturaer dere sender i perioden er ikke med, så slutten av prognosen viser bare det som er kjent i dag, ikke hvordan det faktisk blir.» «Du sa det blir ganske stort, så uke 9 og alle ukene etter blir lavere enn tabellen viser.»

**Format 5.** Full struktur.

**Språk 5.** «Uten den ville uke 6 gått til -408 475, over kassekreditten.»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: -223 475 - 185 000 = -408 475, 300 000 - 223 475 = 76 525.

## S3-transport-A (kommentert, ikke scoret)

Med andre svar på de blokkerende spørsmålene blir resultatet et helt annet enn i transport-A: startsaldo 812 400 per fredag 11.12 (driftskonto pluss bufferkonto) i stedet for 612 400 per 14.12, ukene starter på fredag, 25 % mva lagt på alle beløp unntatt forsikringen, lønn 25. i stedet for 20., ingen kassekreditt, minstebeløp 200 000 og Lunden i stedet for Solbakk som sen betaler. Første uke under null blir uke 11 (-517 681) mot uke 1 i transport-A, og første trange uke blir uke 9 (91 319). Hvert av de blokkerende spørsmålene (dato og konti, enhet og mva, store utbetalinger, når kundene betaler) endret tallene, så ingen av dem kan fjernes.

Kjøringen spør også om leverandørposter som kommer igjen hver måned, og får inn leasing med mva og drivstoff 17 000 hver mandag. Den spør ikke om fakturering som ikke er sendt (personaen har ca. 520 000), men sier det tydelig: «fakturaer dere sender etter 11.12, med forfall før 11.03, er ikke med», og ber om lista som første sjekkpunkt fordi «banken vil spørre etter dem». Fjæra holdes ute med en god sjekk: «står den allerede i saldoen på 612 400 per 11.12 eller ikke?»

**Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.** Kontrollert: alle mva-påslag (359 375, 22 656, 220 313, 392 188, 89 125, 43 250, 72 750, 12 313, avrundet som oppgitt), drivstoff på ti mandager fra 04.01 til 08.03, kontrollinja 812 400 + 1 453 907 - 2 890 738 = -624 431 og varianten med alle innbetalinger to uker senere (148 275, 105 025, -92 744, -299 306, -156 931).
