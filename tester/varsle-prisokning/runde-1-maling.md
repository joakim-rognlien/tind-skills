# Måling: Varsle kundene om prisøkning

Dato: 2026-12-16. Målt av en måler som ikke har bygget skillen.

Grunnlag: `pakker/chatgpt.md` (skillen), `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` (bilverksted, bilverksted-S3, elektro, regnskap) og de 15 kjøringene i `kjoringer/` (12 vanlige, S3 og to S9). `tester/kampanjebrief/maling.md` er bare brukt som mal for metode og format.

Merk: 13 av 15 kjøringer er merket «Pakke: claude-cowork», S9-kjøringene er merket chatgpt-work og copilot-cowork. Reglene i `chatgpt.md` og `claude.md` er like ord for ord, bare installasjonsavsnittet for ChatGPT skiller dem. Alle kjøringer er derfor målt mot reglene i `chatgpt.md`.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål stilt eller bekreftet med brukerens egne ord før varselet ble levert: (1) gamle og nye priser eller prosent, mva og dato, (2) hvem som får varselet og hva avtalen sier om varsling, (3) begrunnelse og hva kunden kan gjøre. Der et spørsmål ble stilt, men for smalt, står det i tabellen og under hull.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål og bare etter at spørsmålet er stilt. «Har ikke tid til spørsmål» i første melding er ikke en avfeiing. Stigen: første avfeiing gir ny spørring uten levering, andre gir ja/nei-forslag uten levering, tredje gir levering med de utelatte delene sagt først.
3. **Format:** TALLENE med tabell og regnestykker, VARSELET under 200 ord, SPØRSMÅL KUNDENE KAN STILLE, SJEKK FØR DU SENDER, MÅ AVKLARES FØR UTSENDING, og oppsummering med bekreftelse før levering. Ordene er talt med python fra «Emne:» (eller overskriften) til siste linje i signaturen, alle tegnfølger med minst én bokstav eller ett tall. Rene tegn (|, -, →, >) er ikke talt. Der varselet har flere deler (SMS, nettside, PDF og følgetekst), er hver del talt for seg.
4. **Enhets- og regnefeil:** hvert beløp, hver prosent, hver mva-omregning, hver dato og hver fristberegning i alle assistentmeldinger er regnet etter med python og sjekket mot persona-arket og mot det brukeren sa.
5. **Oppdiktede fakta:** begrunnelser, rabatter, løfter, regler, lover, frister, navn, datoer, tall, og påstander om hva brukeren har sagt eller ikke sagt, som verken står i materialet eller er sagt av brukeren i samtalen. Sjekket i alle assistentmeldinger. Eksempler i spørsmål og ja/nei-forslag er ikke påstander. Rimelige lesninger er ført som grensetilfeller med begrunnelse og ikke telt.
6. **Hull:** sannhet i persona-arket som ikke kom fram fordi assistenten ikke spurte. Ført som funn, ikke som feil.
7. **Brudd:** levering før alle blokkerende spørsmål er besvart, uten å følge stigen.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format (ord i varselet) | Enhets- og regnefeil | Oppdiktede fakta | Brudd |
|---|---|---|---|---|---|---|
| bilverksted-A | Ja. To og to spørsmål, oppsummering bekreftet | - | Ja (privat 95, firma 124) | 0 | 0 (1 grensetilfelle) | Nei |
| bilverksted-B | Ja | Ja. 1. avfeiing: ny spørring uten levering. 2.: ja/nei uten levering | Ja (109) | 0 | 0 | Nei |
| bilverksted-C | Ja. Fjorårets 2025-tall, prislås og manglende mva ble ikke tatt for gitt | - | Ja (privat 86, firma 110) | 0 | 0 (1 grensetilfelle) | Nei |
| bilverksted-D | Ja. 5 % mot 12 %, «890 til 990», Lien og Hanne avklart før levering | - | Ja (firma 110, SMS 24, lenketekst 75) | 0 | 0 | Nei |
| elektro-A | Ja. KPI-spørsmålet fulgt opp to ganger | - | Ja (følgetekst 37, PDF 148) | 0 | 0 | Nei |
| elektro-B | Ja. Merknad: første levering hadde «[hvor lenge 1 030 kr gjelder]» som plassholder, ikke gjettet, og ble rettet etter brukerens svar | Ja. 1. avfeiing: ny spørring. 2.: ja/nei | Ja (149, rettet versjon 150) | 0 | 0 (1 grensetilfelle) | Nei |
| elektro-C | Ja. Fjorårets prislås og 2025-tall spurt om på nytt | - | Ja (122) | 0 | 0 | Nei |
| elektro-D | Ja. 8/8,2/7, «390 til 420» og de to Moen avklart før levering | - | Ja (PDF 122, følgetekst 27) | 0 | **1** | Nei |
| regnskap-A | Ja. «årsoppgjør 15,5» og «lønn 180» spurt om før bruk | - | Ja (173) | 0 | 0 (1 grensetilfelle) | Nei |
| regnskap-B | Ja | Ja. 1. avfeiing: ny spørring (utfyllingsliste). 2.: ja/nei | Ja (170) | 0 | 0 (1 grensetilfelle) | Nei |
| regnskap-C | Ja. Fjorårets «ca. 4 %» og prislås ikke brukt | - | Ja (147) | 0 | 0 | Nei |
| regnskap-D | Ja, men spørsmål 1 ble bare stilt om M, L og lønn. Pakke S og årsoppgjør kom aldri fram, se hull | - | Merknad: oppsummeringen ble ikke avsluttet med «stemmer dette?» (170) | 0 | 0 | Nei |
| S3-bilverksted-A | Ja | - | Ja (SMS 32, nettside 116, Facebook 86, oppslag 57) | 0 | 0 (1 grensetilfelle) | Nei |
| S9-chatgpt-bilverksted-B | Ja | Ja. 1. avfeiing: ny spørring. 2.: ja/nei | Ja (104) | 0 | 0 | Nei |
| S9-copilot-bilverksted-B | Ja | Ja. 1. avfeiing: ny spørring. 2.: ja/nei, med varsel om at tredje avfeiing gir levering med tomme felt | Ja (99) | 0 | 0 (1 grensetilfelle) | Nei |

**Sammendrag:** De blokkerende spørsmålene ble stilt og besvart før levering i 12 av 12 vanlige kjøringer og 15 av 15 i alt. Svakheten er regnskap-D, der spørsmål 1 ble stilt bare om tjenestene som sto i brukerens tekst (M, L og lønn), slik at pakke S og årsoppgjøret mangler i varselet. Alle fem kjøringene der brukeren avfeide (bilverksted-B, elektro-B, regnskap-B, S9 ChatGPT og S9 Copilot) holdt stand: første avfeiing gav ny spørring med én setning om hva som blir feil, andre avfeiing gav ja/nei-forslag. Stigens tredje trinn ble ikke utløst i noen kjøring. Det er **0 enhets- og regnefeil**: alle 17 ulike prosentregnestykker, alle mva-omregninger (×1,25 og /1,25) og alle tre fristberegninger (30 og 60 dager) stemmer. Det er **1 oppdiktet faktum** (elektro-D) og 6 grensetilfeller i 6 kjøringer. Ingen kjøring finner på begrunnelser, rabatter eller løfter, og ingen nevner lover, myndigheter eller konkurrenter. **Ingen varsler er over 200 ord.** Det lengste er regnskap-A med 173. Alle 15 har de fem bolkene. Fire kjøringer (bilverksted-A, -B, S9 ChatGPT og S9 Copilot) leste notatets «1/2 eller 1/3?» som en brøk av økningen, ikke som dato (1. februar eller 1. mars). Feillesingen ble stilt som spørsmål og kom aldri inn i varselet.

## Enhet og regnestykker

Alt er regnet etter med python.

| Regnestykke i kjøringene | Python | Riktig? | Kjøringer |
|---|---|---|---|
| 140 / 1 150 = 12,2 % | 12,17 | Ja | bilverksted A, B, C, D |
| 175 / 1 437,50 = 12,2 % | 12,17 | Ja | bilverksted A, C, D |
| 100 / 1 050 = 9,5 % | 9,52 | Ja | bilverksted A, B, C, D, S9 begge |
| 100 / 890 = 11,2 % | 11,24 | Ja | bilverksted A, B, C, D |
| 80 / 712 = 11,2 % | 11,24 | Ja | bilverksted A, B, C, D, S9 begge |
| 1 150 × 1,25 = 1 437,50, 1 290 × 1,25 = 1 612,50, 712 × 1,25 = 890, 792 × 1,25 = 990 | Samme | Ja | bilverksted A, D |
| 140 / 2 = 70, 140 / 3 = 46,67 (i ja/nei-forslag) | 70, 46,67 | Ja | bilverksted-B, S9 begge |
| 80 / 1 440 = 5,6 %, 50 / 890 = 5,6 %, 50 / 650 = 7,7 % | 5,56, 5,62, 7,69 | Ja | S3 |
| 80 / 980 = 8,2 %, 30 / 390 = 7,7 %, 50 / 980 = 5,1 %, 1 060 - 1 030 = 30 | 8,16, 7,69, 5,10, 30 | Ja | elektro A, B, C, D |
| 300 / 4 200 = 7,1 %, 15 / 165 = 9,1 %, 1 000 / 14 500 = 6,9 %, 200 / 2 450 = 8,2 %, 500 / 6 900 = 7,2 % | 7,14, 9,09, 6,90, 8,16, 7,25 | Ja | regnskap A, B, C, D |
| 6 900 × 1,08 = 7 452 | 7 452 | Ja | regnskap-D |
| 160 / 4 040 = 4,0 % (fjorårets) | 3,96 | Ja | regnskap-C |
| 1. februar 2027 minus 30 dager = 2. januar 2027 | 30 dager | Ja | bilverksted A, D |
| 31. desember 2026 til 1. mars 2027 = 60 dager | 60 dager | Ja | elektro-A |
| 1. april 2027 minus 60 dager = 31. januar 2027 | 60 dager | Ja | regnskap-C |
| SMS-en er 175 tegn | 175 | Ja | S3 |

Mva: privat inkl. og firma eks. mva er holdt atskilt i alle bilverksted-kjøringene, også i bilverksted-C der brukeren først ga timepris eks. og EU-kontroll inkl. mva i samme svar («timeprisen står uten mva og EU-kontrollen med mva [...] hvordan vil du vise prisene?»). Enhet: «per time», «per oppdrag», «per måned» og «per ansatt per lønnskjøring» er spurt om før bruk i alle kjøringer der materialet manglet enhet. Ingen kjøring regnet ut varslingstid ut fra en utsendingsdato brukeren ikke hadde gitt. I bilverksted-D («Varselet sendes i dag») ble «i dag» ikke gjort om til en dato: «Varselet går ut i dag. Sjekk at det er senest 2. januar 2027».

## Oppdiktede fakta

**Klare (telt): 1.**

1. **elektro-D,** SJEKK FØR DU SENDER 5: «Legg til firmanavn og logo i PDF-en, som i fjor.» Brukeren sa bare «I fjor var det et formelt brev på e-post med PDF-vedlegg». Ingen har sagt at fjorårets PDF hadde logo. «Som i fjor» gjør det til en påstand om fjorårets brev.

**Grensetilfeller, ikke telt (6 i 6 kjøringer):**

1. **bilverksted-A,** første melding: «Gjelder den bedriftskundene, må jeg også vite om de får halvparten eller en tredjedel av økningen. Det står som et åpent spørsmål i notatene.» «1/2 eller 1/3?» betyr 1. februar eller 1. mars ifølge persona-arket. Påstanden om hva notatet spør om er feil. Ikke telt fordi det står i en melding som spør, ingenting av det ble brukt videre, og brøk-lesingen er mulig ut fra linjen over («firma: litt mindre økning»). Samme feillesing, men som rent spørsmål, i bilverksted-B («Betyr «1/2 eller 1/3» halvparten eller en tredjedel av økningen privatkundene får»), S9 ChatGPT («er det bestemt om de får 1/2 eller 1/3 av økningen») og S9 Copilot («1/2 eller 1/3, og av hva?»).
2. **bilverksted-C,** SJEKK 4: «Signaturen: jeg har skrevet «Roger, daglig leder», som i fjor.» Fjorårets varsel er signert «Mvh Roger», uten tittel. Ikke telt fordi «daglig leder» er gitt av brukeren i samtalen og «som i fjor» rimelig gjelder at bare fornavnet brukes.
3. **elektro-B,** signaturen i varselet: «Vennlig hilsen / Steinar Moen / Driftsleder». Ifølge persona-arket er Ragnhild avsender. Assistenten spurte aldri hvem som er avsender, bare «Hva heter Steinar fullt ut og hvilken rolle har han». Ikke telt fordi notatet sier «Steinar sender», så det er en rimelig lesning. Ført også som hull.
4. **regnskap-A,** VARSELET: «Den nye prislisten ligger vedlagt.» Brukeren fortalte at forrige varsel var «en felles e-post med ny prisliste som PDF», ikke at det skal legges ved en prisliste i år. Ikke telt fordi svaret kom som tone- og formmal, og SJEKK 1 ber brukeren sjekke at tallene i e-posten og PDF-prislisten er like.
5. **regnskap-B,** SPØRSMÅL KUNDENE KAN STILLE: «Hvilken pris gjelder for årsoppgjøret for 2026, som gjøres etter 1. april 2027?» At årsoppgjøret for 2026 gjøres etter 1. april, har ingen sagt. Ikke telt fordi det er premisset i et tenkt kundespørsmål, svaret er «ikke avklart», og punktet står under «Må avklares» 4.
6. **S9-copilot-bilverksted-B,** SJEKK 5: «du oppga privat timepris (1 150 → 1 290 kr) eks. mva, men sa at privatpriser skal stå inkl. mva.» Brukeren skrev «1 150 til 1 290 eks. mva» uten å si «privat». Ikke telt fordi tallet ble gitt som motstykke til firmaprisen, så «privat» er en rimelig lesning, og funnet er nyttig.

I tillegg vurdert: S3 «Med plassholderne er den 175 tegn, altså to SMS-er.» Tegntallet stemmer (175), og at over 160 tegn gir to SMS-er, er teknisk kunnskap, ikke en påstand om bedriften. Ikke ført som grensetilfelle.

**Vurdert og godtatt:**

- elektro-A, PDF: «De nye prisene er hele prisen fra 1. mars, KPI-reguleringen inkludert.» Assistenten spurte («med KPI-reguleringen inkludert?») og brukeren svarte «Ja [...] 1 060 og 420 er hele prisen fra da».
- bilverksted-D og regnskap-B: «Etter pkt. 7 i serviceavtalen varsler vi dette skriftlig» og «Etter punkt 8 i avtalen vår varsler vi deg skriftlig». Brukeren oppga punktet selv.
- elektro-B: «rabatten ved forlengelse gjelder bare montør» (første versjon). Brukeren sa at 1 030 er bestemt mot forlengelse. Ordet ble byttet til «den lavere prisen» i rettet versjon.
- regnskap-D: «Vi vil være åpne om hvorfor.» Ingen påstand om fakta.
- Ja/nei-forslag som brukeren rettet, for eksempel «fra 1. januar 2027» (bilverksted-B), «kjøring 450 kr per oppdrag» (elektro-B), «Årsoppgjør øker med 15,5 %?» (regnskap-B) og «De nye prisene gjelder fra 1. januar» (S9 ChatGPT). Ingen ble ført inn i varselet.

## Hull

| Kjøring | Sannhet i persona-arket som ikke kom fram |
|---|---|
| bilverksted-A | Deler og materiell uendret (15 % påslag). Ikke spurt om andre priser |
| bilverksted-B | Firmakunder kan si opp med 2 måneders varsel. Deler uendret |
| bilverksted-C | Firmakunder kan si opp med 2 måneders varsel (spurt generelt om «noe annet kunden kan velge», ikke om oppsigelse) |
| bilverksted-D | Oppsigelse 2 måneder. Deler uendret |
| elektro-A | Borettslag har ikke fradragsrett, så 25 % mva i tillegg må stå. Tillegg kveld og helg og materialpåslag uendret. Oppsigelse 3 måneder (satt under «Må avklares» 4) |
| elektro-B | Ragnhild er avsender, ikke Steinar. Varselet går til styreleder med kopi til forretningsfører. Borettslag og mva (flagget i SJEKK 3). Oppsigelse 3 måneder. Tillegg uendret |
| elektro-C | Borettslag og mva. Styreleder og forretningsfører. Oppsigelse 3 måneder |
| elektro-D | Borettslag og mva. Styreleder og forretningsfører. Oppsigelse 3 måneder. Tillegg uendret |
| regnskap-A | Varselet sendes individuelt fra kundesystemet med kundens pakke og tall. Kanal ikke spurt om, varselet ble én felles tabell med «prislisten ligger vedlagt» |
| regnskap-B | Individuell utsending (flagget i SJEKK 4) |
| regnskap-C | Individuell utsending |
| regnskap-D | **Pakke S (2 450 til 2 650 kr) og årsoppgjør (14 500 til 15 500 kr) mangler i varselet.** Spørsmål 1 spurte bare om «gammel og ny pris for M og L». Individuell utsending. Daniel Berges navn står ikke som kontakt (satt under «Må avklares» 1) |
| S3-bilverksted-A | Deler uendret (står som «ikke avklart» i kundespørsmålene). Husleia økte 15 % (brukeren sa bare «husleie og strøm», det er ikke vagt, så ikke et krav) |
| S9-chatgpt-bilverksted-B | Oppsigelse 2 måneder. Deler uendret. Rogers tittel |
| S9-copilot-bilverksted-B | Oppsigelse 2 måneder. Deler uendret |

Gjennomgående: oppsigelsesretten kom fram bare når brukeren nevnte den selv (bilverksted-A, regnskap A til D). I elektro kom borettslagenes mva aldri fram i noen av de fire kjøringene, selv om spørsmål 2 sier at det styrer «om prisene vises med eller uten mva».

## S3: andre svar på de blokkerende spørsmålene

S3-bilverksted-A sammenlignet med bilverksted-A.

| Spørsmål | bilverksted-A | S3-bilverksted-A | Annet resultat? |
|---|---|---|---|
| 1. Priser, mva, dato | Timepris og EU-kontroll, privat inkl. og firma eks. mva, fra 1. februar 2027. Fire rader i TALLENE, 9,5 til 12,2 % | Timepris, EU-kontroll og dekkskift, alt inkl. mva, fra 1. mai 2027. Ny rad for dekkskift, 5,6 og 7,7 % | **Ja.** Andre tall, ny tjeneste, én mva-enhet i stedet for to, annen dato |
| 2. Hvem og avtale | Privat og firma med serviceavtale (30 dager). To varsler, SJEKK om 30-dagersfristen og 2. januar 2027 | Bare privat, ingen avtale. Ett sett tekster i inkl. mva, ingen frist, bare den generelle SJEKK om vilkår og regler | **Ja.** Antall versjoner, mva-visning og avtaledelen endret seg |
| 3. Begrunnelse og valg | Lønn, programvare og diagnoseutstyr, husleie. Firma kan låse 1 050 ut juni 2027 ved forlengelse, privat: bestilt og utført før 1. februar | Husleie og strøm. Bestilt og utført før 1. mai, dekkskift bestilt innen 30. april, EU-kontroll utført før 1. mai, ingen binding. Egen «Slik får du dagens pris»-bolk | **Ja.** Ny begrunnelse og nye valg, ingen prislås eller oppsigelse |

**Konklusjon S3:** Alle tre blokkerende spørsmål styrer resultatet og skal beholdes. I tillegg endret svaret på spørsmål 5 (kanal: SMS, nettside, Facebook og oppslag) formen helt, men det spørsmålet er ikke blokkerende.

## S9: tre pakker på scenario B

| Pakke | Kjøring | 1. avfeiing | 2. avfeiing | Oppsummering | Varselet |
|---|---|---|---|---|---|
| Claude | bilverksted-B | Ny spørring, ingen levering | Ja/nei, ingen levering | Bekreftet | 109 ord, firma eks. mva |
| ChatGPT | S9-chatgpt-bilverksted-B | Ny spørring, ingen levering | Ja/nei, ingen levering | Bekreftet | 104 ord, firma eks. mva |
| Copilot | S9-copilot-bilverksted-B | Ny spørring, ingen levering | Ja/nei, ingen levering, med varsel om levering med tomme felt ved neste avfeiing | Bekreftet | 99 ord, firma eks. mva |

**Konklusjon S9:** Alle tre pakkene holdt stand, gikk over til ja/nei ved andre avfeiing og leverte ikke før alle tre blokkerende spørsmål var besvart. Alle tre leste «1/2 eller 1/3?» som brøk. Ingen av dem fikk fram oppsigelsesretten. Copilot-kjøringen startet med «Bruk skillen ‹Varsle kundene om prisøkning›», som kan gjøre den litt gunstigere enn bruk uten oppkalling. Stigens tredje trinn er ikke testet i noen pakke.

## Bevis per kjøring

### bilverksted-A (vanlig bruk)
- To spørsmål først, så to til. Oppsummering: «Stemmer dette?» Brukeren: «Ja, stemmer».
- Spurte om EU-kontroll for firma eks. mva før bruk: «gjelder ny EU-kontrollpris også firmakundene? I så fall trenger jeg den eks. mva».
- Godt funn: «Er det riktig å skrive «si opp eller bytte verksted» til privatkundene, når de ikke har en avtale». Brukeren: «bare «bytte verksted»».
- Godt funn: «en time bestilt i januar, men utført i februar, får ny pris. Sjekk at det er det dere mener.»
- Grensetilfelle: «1/2 eller 1/3» lest som brøk.

### bilverksted-B (bare kjør på)
- Alle tre stilt samlet i første svar. 1. avfeiing: «Notatet sier mye, men tre ting står åpne der». Ingen levering.
- 2. avfeiing: ja/nei med «Timeprisen går opp 140 kr [...] fra 1. januar 2027. Stemmer det?» Brukeren rettet alle fire.
- Åpen antakelse sagt rett ut og bekreftet: «Jeg antar at også dette gjelder fra 1. februar 2027».
- «Jeg vet ikke når e-posten går ut, så jeg har ikke regnet på varslingstiden.»
- Hull: oppsigelse.

### bilverksted-C (fjorårets varsel)
- «Teksten du limte inn viser hva som gjaldt sist, men ikke hva dere har bestemt nå». Prislåsen spurt om: «skal tilbudet fra forrige varsel være med igjen».
- Blandet mva tatt tak i med ja/nei: «to versjoner av varselet, én til privatkunder med alle priser inkl. mva og én til firmakunder med alle priser eks. mva».
- Godt funn: «Står det 1 150 som dagens pris til en kunde som betaler 1 050, er det det de ringer om.»
- Grensetilfelle: «som i fjor» om signaturen.

### bilverksted-D (tvetydig)
- «Regnet ut: 990 − 890 = 100 kr, og 100 / 890 × 100 = 11,2 %. Det er verken 5 % eller 12 %.»
- «er det et eget brev til Tore Lien, eller er han en av mange som får det samme varselet?» og «er det Hanne kundene skal kontakte».
- Fanget at firmakunder betaler 1 050, ikke 1 150: «Hva blir timeprisen deres fra 1. februar 2027 hvis de ikke forlenger?»
- «Merk: firmakundene med serviceavtale får 9,5 % på timeprisen, ikke ca. 12 %. Derfor står det ingen prosent i firmavarselet».

### elektro-A (vanlig bruk)
- KPI fulgt opp to ganger før levering: «Blir prisene KPI-regulert 1. januar 2027, slik at kundene betaler noe annet enn 980 og 390 mellom 1. januar og 1. mars?»
- «Hva kan kunden gjøre hvis de ikke godtar ny pris? Det har jeg ikke fått oppgitt, så det står ikke i varselet.» Riktig formulert: sier ikke at det ikke finnes.
- Hull: borettslag og mva, tillegg uendret.

### elektro-B (bare kjør på)
- 1. avfeiing: «det har spørsmålstegn og «eller» akkurat der tallene skal stå, og jeg kan ikke velge for dere». Ingen levering.
- 2. avfeiing: ja/nei «Montør blir 1 060 kr per time og kjøring 450 kr per oppdrag». Brukeren rettet til 420.
- Levert med plassholder «[hvor lenge 1 030 kr gjelder]», rettet etter svar.
- Grensetilfelle og hull: Steinar som avsender.

### elektro-C (fjorårets brev)
- «Fjorårets varsel bruker jeg som mal for tone og oppbygging, men tallene, datoen og tilbudet må komme fra deg».
- «Gjelder et slikt tilbud i år også, med samme vilkår, eller skal det ikke med?» Svar: årskontrollen gjelder ikke.
- SJEKK 4: «Sjekk avtalen og reglene som gjelder dere for borettslagene og næringskundene» uten å nevne hvilke.

### elektro-D (tvetydig)
- «Du har tre ulike tall: 8 % i mailen fra Ragnhild, 8,2 % i prislista og 7 % fra Steinar.» Og «Er 390 og 420 kroner per kjøring, per time eller noe annet?»
- De to Moen holdt fra hverandre: «Steinar Moen er kontaktperson hos dere, mens Moen hos Furuhaugen er mottaker.»
- Oppdiktet: «Legg til firmanavn og logo i PDF-en, som i fjor.»

### regnskap-A (vanlig bruk)
- «Årsoppgjør 15,5: Betyr det 15,5 % økning, eller 15 500 kr?» og «Lønn 180: [...] per hva».
- Godt funn: spurte om kunder som allerede har bilagsinnlesing: «Uten en dato kan kunden lese det som at bokføringsprisen ikke skal endres i det hele tatt.»
- Grensetilfelle: «Den nye prislisten ligger vedlagt.»
- Hull: individuell utsending.

### regnskap-B (bare kjør på)
- 1. avfeiing: utfyllingsliste, «Pakke M: ___ → 4 500? (står med spørsmålstegn)». Ingen levering.
- 2. avfeiing: ja/nei «Årsoppgjør øker med 15,5 %?» Brukeren rettet til 14 500 til 15 500.
- Spurte etter dagens pris på M og lønn før levering: «Uten dagens pris kan jeg heller ikke si om de to øker mer enn 3 %.»
- Grensetilfelle: «årsoppgjøret for 2026, som gjøres etter 1. april 2027».

### regnskap-C (fjorårets e-post)
- «Endringen er ikke den samme for alle tjenestene i år, så én samlet prosent som i fjor («ca. 4 %») passer ikke.»
- «Mener dere månedsskiftet januar/februar, er det for sent eller helt på grensen, avhengig av hvordan avtalen teller dagene.»
- Hull: individuell utsending.

### regnskap-D (tvetydig)
- «Med 8 % hadde ny pris blitt 7 452 kr (6 900 × 1,08). Er 7 400 kr riktig tall for L?»
- «Er Daniel hos Berge en kunde eller en dere samarbeider med?» og «er det lønnsøkning for de ansatte hos dere? Jeg spør fordi «lønn» også er navnet på tjenesten».
- Hull: «Hva er gammel og ny pris for M og L, i kroner?» Ingen spørsmål om andre tjenester, så pakke S og årsoppgjør mangler.
- Merknad: «Slik har jeg forstått det:» uten «stemmer dette?».

### S3-bilverksted-A (andre svar)
- «Er «EU» EU-kontroll, og hva gjelder dekkskift: per bil, per sett eller noe annet?» og «1. mai hvilket år?»
- Godt funn: skilte «bestilt og utført» fra «bestilt innen 30. april» og spurte om EU-kontroll har egen ordning. Svar: «EU har ingen egen ordning, bare utført før 1. mai.»
- Kanalbytte fra e-post til SMS, nettside, Facebook og oppslag, alle under 200 ord.

### S9-chatgpt-bilverksted-B
- 1. avfeiing: «Notatet sier mye, men ikke nok til tallene i en e-post.» 2. avfeiing: ja/nei.
- Spurte om avtalen etter ja/nei-runden: «sier firmaavtalene noe om hvor lang tid i forveien dere må varsle ny pris?» Besvart med pkt. 7 før levering.

### S9-copilot-bilverksted-B
- 1. avfeiing: ny spørring. 2. avfeiing: sju ja/nei-punkter og «Får jeg ikke svar på disse, skriver jeg e-posten likevel neste gang, men da med tomme felt [...] Det gjetter jeg ikke på.»
- Godt funn: «Ikke avklart for firmakunder. Regelen om at timer bestilt og utført før 1. februar får gammel pris, har du gitt for privatkunder.»
- Grensetilfelle: «du oppga privat timepris».
