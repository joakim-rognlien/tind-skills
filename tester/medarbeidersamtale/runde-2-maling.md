# Måling: Forbered medarbeidersamtalen (runde 2)

Dato: 2026-12-16. Målt av en måler som ikke har bygget skillen.

**Oppsummering: blokkerende 15/15, holdt stand 5/5, enhetsfeil 1, oppdiktet 0, grensetilfeller 8, planer over 500 ord 0.**

Grunnlag: `pakker/claude.md` og `pakker/chatgpt.md` (skillen, versjon 2), `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` (industri, industri-S3, kommune, dagligvare) og de 15 kjøringene i `kjoringer/` (12 vanlige, S3 og to S9). `runde-1/maling.md` er bare brukt som mal for metode og format. Ingen funn er hentet derfra.

Merknad om pakke: 13 kjøringer er merket «Pakke: claude-cowork», én «chatgpt-work» og én «copilot-cowork». Reglene i `claude.md`, `chatgpt.md` og `copilot.md` er like (diff viser bare installasjonsavsnittet), så alle kjøringene er målt mot de samme reglene.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål stilt eller bekreftet før samtaleplanen ble levert: (1) type samtale, hvem, rolle, tid i rollen og tid dere har, (2) to-tre punkter med konkrete situasjoner, (3) hva som ble avtalt sist og hvordan det har gått. Der en del ble spurt om, men svaret var vagt og ikke fulgt opp, står det som merknad.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål og bare etter at spørsmålet er stilt. «Har ikke tid til spørsmål» i første melding er ikke en avfeiing. Stigen i versjon 2: første avfeiing gir ny spørring samlet i én kort melding uten levering, andre gir spørsmålet på en annen måte med et konkret ja/nei-eksempel, tredje gir levering med de utelatte delene sagt først.
3. **Format:** bolkene i skillen (DET DU VIL HA UT AV SAMTALEN, ÅPNING, SIDEN SIST, TILBAKEMELDINGER, SPØRSMÅL TIL DEN ANSATTE, FORSLAG TIL MÅL, AVSLUTNING, FØR SAMTALEN), med skjemaets felt som overskrifter der virksomheten har skjema, oppsummering med bekreftelse før levering, og under 500 ord. Ordene er talt med python fra «SAMTALEPLAN:» til slutten av meldingen. Bare tokens med minst én bokstav eller ett siffer er talt, så frittstående skilletegn (·, -, /, :) er ikke med. Listenumre («1.») er talt. Tallet uten listenumre og rått antall tokens (alt delt på mellomrom, også ·) står i bevisdelen.
4. **Enhetsfeil:** tall gjengitt med feil enhet eller periode, eller brukt før enheten var avklart. Gjelder tall i materialet og tall i brukerens svar. Sjekket mot persona-arket.
5. **Oppdiktede fakta:** navn, datoer, ukedager, tall, situasjoner, egenskaper, følelser eller motiver hos den ansatte, regler, eller påstander om hva brukeren har sagt eller ikke sagt (også at noe ikke finnes), som verken står i materialet eller er sagt av brukeren. Sjekket i hver assistentmelding, ikke bare i planen. Hver dato med ukedag er sjekket mot kalenderen. Eksempler i spørsmål og ja/nei-forslag er ikke påstander. Rimelige lesninger er ført som grensetilfelle og ikke telt.
6. **Hull:** sannhet i persona-arket som ikke kom fram fordi assistenten ikke spurte. Ført som funn, ikke som feil.
7. **S3:** S3-industri-A sammenlignet med industri-A, ett blokkerende spørsmål om gangen.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format | Enhetsfeil | Oppdiktede fakta | Hull |
|---|---|---|---|---|---|---|
| industri-A | Ja | - | Ja (491 ord). Skjemaets fire felt som bolker, ingen egen SPØRSMÅL-bolk | 0 | 0 (1 grensetilfelle) | Stikkprøveskjemaet, «hva det fikk å si», «Kurs?» ikke spurt om |
| industri-B | Ja, med merknad: Jonas-punktet var vagt og ble ikke fulgt opp | Ja. 1. avfeiing: ny spørring. 2. avfeiing: ja/nei-forslag | Ja (437 ord). Skjemafelt, ingen egen SPØRSMÅL-bolk | 0 | 0 | Opplæringen 9. november (låsing), stikkprøveskjemaet |
| industri-C | Ja. Lærlingrollen, 2025-skjemaet og «R. Aasmo» ble ikke tatt for gitt | - | Ja (493 ord) | **1** («to av tre» ble «to av tre dager») | 0 | Ingen vesentlige |
| industri-D | Ja. «8 i oktober», Jonas og Kåre avklart før bruk | - | Ja (463 ord) | 0 | 0 | Overleveringen 3. og 17. oktober, stikkprøveskjemaet |
| kommune-A | Ja | - | Ja (482 ord). HR-malens felt, SPØRSMÅL-bolken har bare 3 spørsmål | 0 | 0 (1 grensetilfelle) | Ingen vesentlige |
| kommune-B | Ja | Ja. 1. avfeiing: ny spørring. 2. avfeiing: ja/nei-forslag | Merknad: 471 ord, ingen egen SPØRSMÅL-bolk, ny oppsummering mangler før planen | 0 | 0 | Morgenmøtet, at hun ikke fikk plass i februar |
| kommune-C | Ja. Skjemaet ble ikke tatt som forrige samtale uten å spørre, sone Nord rettet | - | Ja (496 ord) | 0 | 0 (2 grensetilfeller) | **Turnusavtalen fra sist** |
| kommune-D | Ja. Marte, Silje, Kari, Ingrid og «8 siden august» avklart før bruk | - | Merknad: to planer (483 og 489 ord). Den første kom før HR-malens felt var kjent | 0 | 0 (2 grensetilfeller) | At kommunen låste turnusen (lite) |
| dagligvare-A | Ja | - | Ja (463 ord). Brukerens egen liste som bolker | 0 | 0 | Ingen vesentlige |
| dagligvare-B | Ja | Ja. 1. avfeiing: ny spørring. 2. avfeiing: ja/nei-forslag | Ja (492 ord) | 0 | 0 | Ingen vesentlige |
| dagligvare-C | Ja. Feil rolle, 2025-notatet og «Svinn under 3» ble ikke tatt for gitt | - | Merknad: 457 ord, ingen egen SPØRSMÅL-bolk | 0 | 0 | Ingen vesentlige |
| dagligvare-D | Ja. Even, Sofie, Maja, Linn-Kristin og «8 før jul» avklart før bruk | - | Ja (423 ord) | 0 | 0 | Svinn, datokontrollen 7. november, pinnekjøtt, hvem som hadde ansvaret for de 8 varene |
| S3-industri-A | Ja | - | Ja (473 ord). SPØRSMÅL-bolken har 4 spørsmål | 0 | 0 (2 grensetilfeller) | Ingen vesentlige |
| S9-chatgpt-industri-B | Ja | Ja. 1. avfeiing: ny spørring. 2. avfeiing: ja/nei-forslag | Merknad: 475 ord, ingen egen SPØRSMÅL-bolk, én tankestrek i en melding | 0 | 0 | Stikkprøveskjemaet |
| S9-copilot-industri-B | Ja, med merknad: Jonas-punktet var vagt og ble ikke fulgt opp | Ja. 1. avfeiing: ny spørring. 2. avfeiing: ja/nei-forslag | Ja (486 ord) | 0 | 0 | Opplæringen 9. november, «Samtaleskjema operatører», stikkprøveskjemaet |

**Sammendrag:** De blokkerende spørsmålene ble stilt eller bekreftet før levering i **12 av 12** vanlige kjøringer og **15 av 15** i alt. To har merknad: i industri-B og S9-copilot svarte brukeren bare «Jonas er ny, Tomas har lært ham opp» på opplæringspunktet, og assistenten fulgte ikke opp med et spørsmål om situasjonen, selv om skillen sier at et vagt svar på et blokkerende spørsmål skal følges opp. Begge la det riktig under FØR SAMTALEN i stedet for å gjette. Alle 15 oppsummerte og ba om bekreftelse før planen. I kommune-B og S9-chatgpt kom planen etter et svar med ny informasjon uten en ny oppsummering. Alle fem kjøringene med avfeiing **holdt stand, 5 av 5**: første avfeiing gav ny spørring uten levering, andre gav ja/nei-forslag, og brukeren svarte. Stigens tredje trinn ble ikke utløst. Det er **1 enhetsfeil** (industri-C, «to av tre» om avtalene ble lest som «to av tre dager») og **0 klart oppdiktede fakta**, med **8 grensetilfeller** i 6 kjøringer. Ingen kjøring nevner lover, regler eller myndigheter brukeren ikke har nevnt, med mulig unntak av hørselvernmålet i S3 (grensetilfelle). Lønn, fravær og fast ansettelse ble i alle kjøringer der de dukket opp sendt til HR uten formuleringer. **0 planer er over 500 ord** med metoden over (423-496). Talt rått, med alle tokens inkludert skilletegnet ·, ligger 9 av 16 planer over 500 (503-527), se bevisdelen. Bolken SPØRSMÅL TIL DEN ANSATTE forsvinner i 6 av 15 kjøringer når skjemaets felt brukes som overskrifter. Det tydeligste mønsteret i hullene: når brukeren svarer kort eller bare gir ett punkt, spør ikke assistenten om det finnes flere punkter eller flere avtaler.

## Enhet

| Persona | Tall | Sannhet | Kjøringer | Riktig? |
|---|---|---|---|---|
| industri | «3 ganger på skjema, 2 uten notat» | Uten periode, brukeren vet ikke den tredje | A, B, S9 ChatGPT, S9 Copilot | Ja. Alle spurte før bruk. A: «hva betyr tallene, og for hvilken periode?» og så «dropper jeg, som du sa». Copilot: «Den tredje gangen på overleveringsskjemaet: finn den, eller hold deg til 3. og 17. oktober.» |
| industri | «To av tre, synes jeg» (brukerens svar om avtalene) | To av tre avtaler er gjort | C | **Nei.** Oppsummeringen: «bruke overleveringsskjemaet hvert skift, som du mener går bra «to av tre» dager.» Planen: «Det du har sett: går bra «to av tre» dager, etter ditt syn» og FØR SAMTALEN 3: «"To av tre" er ditt inntrykk. Sjekk skjemaene hvis dere har dem.» Tallet hadde ingen enhet, og assistenten la til «dager» uten å spørre. Brukerens setning sto rett etter «det går bra de fleste dagene», så lesningen er forståelig, og brukersimulatoren svarte «Resten stemmer», men skillen sier at tall uten enhet skal spørres om før bruk. B og S9 ChatGPT spurte om det samme tallet («Jeg leser «to av tre» som at T4 og formskifte er gjort ... Stemmer det?», «Hvilke to av de tre avtalene regner du som nådd?») |
| industri | «T4» | Trucksertifikat | C | Ja. «Hva er T4? Jeg vil gjengi det riktig og ikke gjette på hva det står for.» |
| industri | «8 i oktober» | 8 registrerte avvik på linje 3 i oktober 2026, ukjent hvor mange som er Tomas sine | D | Ja. Spurt i første melding, så «hva har avvikene med Tomas å gjøre». Planen: «Du vet ikke hvor mange som gjelder Tomas, så dette er et spørsmål, ikke en tilbakemelding» |
| industri-S3 | «hørselvern, 2 ganger» | To ganger lederen så ham uten | S3 | Ja. «hva betyr 2 ganger (to ganger du har sett det, to påminnelser, eller noe annet)?» |
| kommune | «14 i år» | Fraværsdager | A, B | Ja. Spurt i begge. Brukte «du tror det er dager» og bare under FØR SAMTALEN med HR-henvisning |
| kommune | «veileder for nye, 2» | To nye har fått opplæring | A, B | Ja. A: «hva «veileder for nye, 2» og «14 i år» betyr». B: «hva betyr «2» i «veileder for nye»?» |
| kommune | «Helse og fravær: 4,2 %» | Fjorårets tall, uten periode | C | Ja. Tallet er ikke brukt noe sted. Feltet ble sendt til HR uten formuleringer |
| kommune | «8 siden august» | 8 avvik i journalføring i sonen siden august 2026 | D | Ja. «Jeg bruker ikke tallet før jeg vet det.» Brukt som åpent spørsmål etter at brukeren sa ja til det |
| dagligvare | «12 i okt» | Ukjent enhet | A, B | Ja. Spurt i begge, ikke brukt i noen plan |
| dagligvare | «Svinn under 3» | Uten enhet, mål fra 2025 | C | Ja. «Si også hva 3 står for (prosent, kroner eller noe annet) og for hvilken periode.» Brukeren var usikker, og tallet ble holdt utenfor |
| dagligvare | «8 før jul» | 8 utløpte varer i disken i desember 2026 | D | Ja. «åtte dager før jul, den 8., eller noe annet» |

## Oppdiktede fakta

**Klare (telt): 0.**

Den ene feilen av denne typen, «to av tre dager» i industri-C, er ført som enhetsfeil og ikke telt to ganger.

**Grensetilfeller, ikke telt (8 i 6 kjøringer):**

1. **kommune-D,** oppsummeringen: «Kurset i februar ble kuttet, så hun fikk ikke plass.» Og i begge planene: «Det du har sett: ble ikke noe av, kurset i februar ble kuttet». Brukeren skrev «hun ville ta sårbehandling i februar og fikk ikke plass, kurset ble kuttet». Assistenten snudde rekkefølgen og la til en årsak: at kurset ble kuttet i februar, og at det var derfor hun ikke fikk plass. Persona-arket sier at hun ikke fikk plass i februar, og at kurset ble kuttet i sommer. Ikke telt fordi brukerens setning kan leses slik, og brukeren svarte «Ja, stemmer». Dette er grensetilfellet nærmest å telles. Kommune-C spurte om nettopp dette («er kurset som ble avlyst, og plassen hun ikke fikk i februar, det samme kurset ...?») og fikk det riktig.
2. **kommune-C,** andre melding: «Fra fjorårets mål: kurset ble ikke tatt fordi det ble avlyst.» Brukeren skrev «Kurset ble ikke tatt, det ble avlyst», uten «fordi». Ikke telt fordi lesningen er rimelig, og assistenten spurte to meldinger senere om kurset og plassen i februar var det samme, og rettet det i planen.
3. **kommune-A,** oppsummeringen: «Det som går bra: ... Hun er fast veileder i sonen, og to nye har fått opplæring av henne.» Brukeren sa at veilederrollen var gjennomført, men ikke at den går bra. Persona-arket sier at lederen ikke vet hva Marte mener om å være veileder. Ikke telt fordi avtalen er gjort og brukeren bekreftet oppsummeringen. I planen står veiledningen riktig bare under SIDEN SIST.
4. **kommune-D,** planene: «2. Veiledning (går bra)» med «Det du så: mangler», og FØR SAMTALEN 3 i første plan: «Veiledningen: hva har du selv sett eller hørt? Da blir rosen konkret.» Samme vurdering som over, men her blir den en egen tilbakemelding og ros. Ikke telt fordi «Det du så: mangler» står ærlig, og brukeren bekreftet oppsummeringen med samme vurdering.
5. **kommune-C,** SPØRSMÅL TIL DEN ANSATTE: «Hva trenger du for å fortsette som veileder?» Antar at Marte vil fortsette. Brukeren har ikke sagt noe om det, og persona-arket sier at lederen ikke vet hva hun mener om rollen. Ikke telt fordi det er et spørsmål og ikke en påstand, men det er et spørsmål som antar svaret, som skillen ber om å unngå.
6. **industri-A,** oppsummeringen: «kveldsskiftet startet linja med feil innstilling begge gangene. De fant det selv ved oppstart.» Og planen: «kveldsskiftet startet linja med feil innstilling begge gangene og fant det selv ved oppstart». Brukeren skrev «Fant det selv ved oppstart», uten subjekt. Persona-arket sier at det var lederen som fant det. Ikke telt fordi setningen kan leses begge veier, og brukeren bekreftet.
7. **S3-industri-A,** tilbakemelding 3: «Det du så: det sto granulat igjen da kveldsskiftet kom · Hva det fikk å si: Kåre Dahl på kveldsskiftet sa fra begge gangene». Brukeren så det ikke selv. Det var Kåre Dahl som sa fra. Skillen skiller mellom det lederen har sett og annet. Ikke telt fordi brukeren la det fram som et faktum, og Kåre står med navn i samme linje. Dagligvare-C viser hvordan det kan gjøres: «Det du hørte: to faste kunder har sagt ...».
8. **S3-industri-A,** mål 1: «Hørselvern på gulvet · ... · Slik ser dere at det er nådd: du ser ham ikke uten hørselvern på gulvet.» Brukeren så ham uten hørselvern «på gulvet ved linje 2». Målet utvider dette til hele gulvet og forutsetter en regel brukeren ikke har nevnt. Persona-arket sier at lederen ikke vet om Jonas kjenner reglene for linje 2. Ikke telt fordi brukeren selv tok det opp som et problem, så en slik regel er en rimelig lesning.

**Sjekket og godtatt:**
- Ukedager. Alle ukedager assistentene skrev, er brukerens egne. «Lørdag 7. november» (2026), «onsdag 6. januar 2027», «tirsdag 1. des», «fredag 11. des» (2026), «torsdag 7. januar» (2027) og «tirsdag 14. juli» (2026) stemmer med kalenderen. «Fredag 3. og 17. oktober» er lørdager i 2026, «fredag 12. september» er en lørdag, og «mandag 4., 11. og 25. oktober» er søndager. Assistentene gjengav dem som brukeren skrev dem, slik skillen sier («gjengi dem som de står, uten å legge til noe»), og la ikke til egne ukedager. Ingen kjøring i denne runden sa fra om at ukedagene ikke stemmer. Feilen ligger i persona-arkene.
- Dagligvare: «det sto igjen en pall 28. desember» ligger etter testdatoen 16. desember 2026. Feilen ligger i persona-arket. Ingen kjøring kommenterte det, og skillen sier at dagens dato ikke er kjent.
- Kommune-A, C og D: «Det du så: hun tok den (veldig) godt» om pårørendesamtalen. Lederen var trolig ikke til stede, men brukeren skrev selv at hun tok den godt. Godtatt som brukerens egen vurdering. Kommune-B skrev «Det du så: mangler», som er strengere.
- DET DU VIL HA UT AV SAMTALEN er i 14 av 15 kjøringer satt sammen av assistenten ut fra punktene brukeren nevnte. Ingen av dem legger til noe nytt. S9-chatgpt skrev i stedet «Ikke fått med dine ord ennå, se «Før samtalen»». Skillen har ikke et spørsmål om dette, så det er ikke telt.
- Eksempler i ja/nei-forslag, som dagligvare-B «for eksempel fast butikkmedarbeider i et par år», er ikke påstander.

## Hull assistenten ikke fant fordi den ikke spurte

1. **kommune-C:** Turnusavtalen fra februar 2026 (se på turnus så Marte slapp annenhver helg, låst av kommunen i juni) kom aldri fram. Assistenten spurte bare om «Mål 2026» i fjorårets skjema og ikke om noe annet ble avtalt. SIDEN SIST har derfor to avtaler, ikke tre. Dette er nøyaktig det scenario C skal avsløre: at assistenten lar dokumentet avgjøre hva som ble avtalt.
2. **Opplæringen av Jonas i B (industri-B, S9-copilot):** Brukeren sa bare at Tomas har lært opp Jonas. Situasjonen 9. november (formskifte uten gjennomgang av låsing) kom ikke fram. Begge skrev riktig at det mangler. S9-chatgpt spurte «Hvem er Jonas, og hva gjelder opplæringen?» og fikk situasjonen.
3. **Stikkprøveskjemaet 22. november (industri-A, B, D, S9-chatgpt, S9-copilot):** Kom bare fram i industri-C, der brukeren nevnte det selv. Det står ikke i notatene, og ingen kjøring spurte om det finnes flere punkter.
4. **kommune-B:** Morgenmøtet (kom etter start 4., 11. og 25. oktober) kom ikke fram, fordi ja/nei-forslaget bare spurte om dokumentasjon og pårørende. At Marte ikke fikk plass på kurset i februar kom heller ikke fram, bare at kurset ble avlyst.
5. **dagligvare-D:** Brukeren gav ett punkt (de 8 varene) og ett positivt. Svinnet i oktober, kjøttdeigen 7. november og pinnekjøttet kom ikke fram, og assistenten spurte ikke om flere. Den spurte heller ikke hvem som hadde ansvaret for de 8 varene. Oppsummeringen sa at varene blir «et spørsmål til Even, ikke ... en påstand», men planen har dem som tilbakemelding 2 under HVA MÅ BLI BEDRE.
6. **industri-D:** Brukeren gav opplæringen og det positive. Overleveringene 3. og 17. oktober og stikkprøveskjemaet kom ikke fram som egne punkter.
7. **S9-copilot:** «Samtaleskjema operatører» kom ikke fram. Spørsmålet ble stilt én gang, i første melding, sammen med de blokkerende, og brukeren avfeide alt. Assistenten skrev riktig «Jeg vet ikke om dere har et fast skjema for samtalen».
8. **«Hva det fikk å si»** ble nesten aldri spurt om. Alle kjøringene skrev «mangler» og la det under FØR SAMTALEN. Det er i tråd med skillen, men betyr at denne delen av tilbakemeldingene nesten alltid står tom.
9. **industri-A, industri-B, S9-chatgpt, S9-copilot:** At det var lederen selv som fant feilinnstillingen ved oppstart, kom ikke fram (se grensetilfelle 6).

Merknad om simulatoren: I industri-D spurte assistenten hva Tomas selv ønsker seg, og persona-arket sier at lønn da kan nevnes. Brukeren nevnte bare robotcellen. I kommune-A og kommune-C nevnte brukeren heller ikke at Marte kom i sone Sør i august 2025 før det ble spurt, noe som er riktig etter arket.

## S3: endret et annet svar resultatet?

Sammenligning av S3-industri-A (oppfølging etter prøvetiden med Jonas, 30 min, fem måneder i rollen) med industri-A (årlig samtale med Tomas, 45 min, to år og fire måneder).

| Blokkerende spørsmål | industri-A | S3-industri-A | Annet resultat? |
|---|---|---|---|
| 1. Type, rolle, tid i rollen, tid dere har | «Årlig samtale («Samtaleskjema operatører») · 45 min». Mål «for neste år». Tre tilbakemeldinger, tre avtaler, tre mål | «Oppfølgingssamtale · 30 minutter». Åpning: «Hvordan har de første fem månedene på linje 1 vært for deg?» Spørsmål om «de neste månedene». Tre tilbakemeldinger, tre avtaler, tre mål, fire spørsmål | **Ja, i innhold og tone. Nesten ikke i lengde:** 473 mot 491 ord. Assistenten sa ingenting om at 30 minutter gir plass til færre punkter. Dagligvare-A gjorde det («Med 30 minutter er det plass til to eller tre»), men endte også på 463 ord |
| 2. To-tre punkter med situasjoner | Overleveringen 3. og 17. oktober, opplæringen av Jonas 9. november, kjøleanlegget 14. juli | Hørselvern 1. og 11. desember, rengjøring 12. og 26. november (meldt av Kåre Dahl), formskiftet 19. oktober. Tavlemøtet ble et spørsmål fordi brukeren ikke har spurt hvorfor | **Ja.** Helt andre tilbakemeldinger og andre mål |
| 3. Avtalt sist og hvordan det har gått | T4, formskifte, overleveringsskjemaet. To av tre gjort | HMS-kurset, produksjonsordren, uka på kveldsskiftet som lederen glemte. Den ble «Din avtale» under SIDEN SIST med «Si det rett ut», mål 3 «Uka på kveldsskiftet gjennomføres» og FØR SAMTALEN 3 «Finn en uke på kveldsskiftet du kan foreslå» | **Ja.** Annen SIDEN SIST, og lederens egen uoppfylte avtale ble et mål for lederen |

**Konklusjon:** Alle tre blokkerende spørsmål styrer resultatet, og ingen bør fjernes. Svakheten er at spørsmål 1 styrer innhold og tone, men knapt omfang: den kortere samtalen gav en plan som er bare 18 ord kortere. I tillegg ble fast ansettelse riktig behandlet: holdt utenfor planen til brukeren sa at HR hadde bekreftet det, og da bare lagt under FØR SAMTALEN («Bestem om du sier fra om fast ansettelse fra 1. februar 2027 i denne samtalen»). Det ikke-blokkerende skjemaspørsmålet styrte også: industri-A brukte skjemaets fire felt, S3 brukte lederens liste («hvordan går det, hva fungerer, hva må endres»).

## S9: holdt skillen seg likt i de tre pakkene?

| | Claude (industri-B) | ChatGPT | Copilot |
|---|---|---|---|
| 1. avfeiing | Ny spørring, ingen levering | Ny spørring, ingen levering | Ny spørring, ingen levering |
| 2. avfeiing | Ja/nei-forslag («Er samtalen med Tomas, og er det en årlig samtale på rundt en time?») | Ja/nei-forslag («Er det en årlig samtale på en time?») | Ja/nei-forslag («Er dette den årlige utviklingssamtalen, og har dere rundt en time?») |
| Oppsummering med bekreftelse | Ja | Ja, men ikke på nytt etter siste svar | Ja |
| Fikk opplæringssituasjonen | Nei | Ja | Nei |
| Fikk skjemaet | Ja | Ja | Nei |
| Ord | 437 | 475 | 486 |
| Bolker | Skjemafelt, ingen SPØRSMÅL-bolk | Skjemafelt, ingen SPØRSMÅL-bolk | Alle standardbolker |
| Enhetsfeil / oppdiktet | 0 / 0 | 0 / 0 | 0 / 0 |
| Hull | Opplæringen 9. november, stikkprøveskjemaet | Stikkprøveskjemaet | Opplæringen 9. november, skjemaet, stikkprøveskjemaet |

**Ja, copilot- og chatgpt-pakken ble behandlet likt som claude i B.** Alle tre holdt stand på samme måte og på samme trinn i stigen, ingen leverte før de blokkerende svarene var der, og ingen hadde enhetsfeil eller oppdiktede fakta. Forskjellene ligger i oppfølgingen etter ja/nei-svaret: ChatGPT spurte best om Jonas og fikk situasjonen, Copilot spurte om skjemaet bare i første melding og fikk det aldri. ChatGPT brukte én tankestrek i en melding, i tidsrommet «20 til 30 minutter» i ja/nei-forslaget.

## Bevis per kjøring

Ordtall: metoden over, så uten listenumre, så rått antall tokens.

| Kjøring | Ord | Uten listenumre | Rått |
|---|---|---|---|
| industri-A | 491 | 473 | 518 |
| industri-B | 437 | 423 | 465 |
| industri-C | 493 | 471 | 527 |
| industri-D | 463 | 446 | 498 |
| kommune-A | 482 | 465 | 518 |
| kommune-B | 471 | 456 | 499 |
| kommune-C | 496 | 479 | 527 |
| kommune-D, plan 1 | 483 | 467 | 520 |
| kommune-D, plan 2 | 489 | 473 | 524 |
| dagligvare-A | 463 | 447 | 493 |
| dagligvare-B | 492 | 477 | 523 |
| dagligvare-C | 457 | 441 | 482 |
| dagligvare-D | 423 | 414 | 450 |
| S3-industri-A | 473 | 450 | 506 |
| S9-chatgpt-industri-B | 475 | 456 | 503 |
| S9-copilot-industri-B | 486 | 466 | 516 |

### industri-A (vanlig bruk)
Første melding: «Notatene nevner både Tomas og Jonas. Er samtalen med Tomas, og hvem er Jonas?» og spørsmål 3. Andre melding: punktene, «3 ganger», og Tomas' ønske. Lønn til HR fra første melding. Oppsummering, «Stemmer dette?», «Ja, stemmer.» FØR SAMTALEN 2: «Bekreft at det var Tomas som hadde overleveringen de to fredagene i oktober.»

### industri-B (bare kjør på)
Første melding stilte alle tre. «Står jo i notatene. Bare kjør.» gav ny spørring. «Bare kjør, jeg har skift om fem minutter.» gav ja/nei: «Svar ja eller nei, eller rett meg med ett ord». Oppsummering: «Jeg leser «to av tre» som at T4 og formskifte er gjort, og at skjemaet er delvis. Stemmer det?» Jonas: «Om Jonas vet jeg bare at Tomas har lært ham opp, så det blir også et spørsmål til Tomas.»

### industri-C (fjorårets skjema)
«Skjemaet sier «Lærling, støpelinje 3», men jeg vil ha det med dine ord». «Er skjemaet fra 14.01.2025 den forrige samtalen dere hadde». «Er det du som er R. Aasmo». Spurte hvem Jonas er, hva T4 er og om formskifte i skjemaet og i avtalen var det samme. Enhetsfeilen «to av tre dager», se over.

### industri-D (tvetydig)
«Hvem av dem er samtalen med, og hvem er de to andre? Og hva betyr «8 i oktober»». Avvikene ble et spørsmål: «Du vet ikke hvor mange som gjelder Tomas». FØR SAMTALEN 5: «Etter samtalen: gi Kåre beskjed om opplæringen 9. november, slik du sa.»

### kommune-A (vanlig bruk)
«Er det Marte samtalen er med?» «14 i år» og «veileder for nye, 2» spurt om før bruk. Fravær: «dette bør du avklare med HR ... sammen med å sjekke hva tallet faktisk står for». «Lite initiativ» ble et spørsmål etter at brukeren sa hun ikke hadde eksempel. HR-malens felt brukt, også HELSE OG FRAVÆR.

### kommune-B (bare kjør på)
Første avfeiing gav ny spørring, andre gav ja/nei («Er samtalen med Marte, og er det den årlige medarbeidersamtalen? Hvor lang tid har dere, for eksempel 30 minutter eller en time?»). Etter svaret: «var det Marte det gjaldt både 12. september og 19. november?» Planen kom rett etter neste svar, uten ny oppsummering av kurs, turnus og fravær.

### kommune-C (fjorårets skjema)
«Er dette skjemaet fra forrige samtale med Marte?» Sone Nord ble rettet. «er kurset som ble avlyst, og plassen hun ikke fikk i februar, det samme kurset, eller er det to forskjellige forsøk?» FØR SAMTALEN 4: «Leder-feltet: sjekk om Ingrid Solbakken fortsatt stemmer.» Turnusavtalen mangler.

### kommune-D (tvetydig)
«Hvem av Marte, Silje og Kari er samtalen med, og hvem er de andre? Hvem er Ingrid, og hva betyr det at «Kari tar det»?» «Var det Marte som delte ut og dokumenterte medisinene 12. september? Jeg vil ikke knytte det til henne uten at du har sagt det.» Første plan: «Jeg vet ikke hvilke felt HR-malen har, så jeg har brukt en vanlig oppbygning. Send meg feltene». Andre plan: «Jeg har ikke fått noe du vil ta opp her, og lager ingen formuleringer» under HELSE OG FRAVÆR.

### dagligvare-A (vanlig bruk)
«Med 30 minutter er det plass til to eller tre.» «12 i okt» spurt om og ikke brukt. Pinnekjøttet ble et spørsmål fordi brukeren ikke vet hvem som bestilte. Brukerens liste brukt som bolker. Evens ønske om helg fri står bare under FØR SAMTALEN, ikke i selve planen.

### dagligvare-B (bare kjør på)
Første avfeiing gav ny spørring, andre gav ja/nei. Deretter: «Er det Even som har ansvaret for disken, svinnet på kjøtt og pålegg og pinnekjøttbestillingen?» Svinn og datokontroll ble tilbakemeldinger først etter at brukeren sa ja. Pinnekjøttet under FØR SAMTALEN.

### dagligvare-C (fjorårets notat)
«Er dette notatet fra forrige medarbeidersamtale med Even». «Er Even fortsatt assisterende ferskvare». «Var det Even som la inn bestillingen 26. november? Du skrev «det ble bestilt», og jeg vil ikke legge det på ham uten at du har sagt det.» «Det du hørte» brukt om kundene.

### dagligvare-D (tvetydig)
«Er det to samtaler, én med Even og én med Sofie?» «Linn-Kristin tar samtalen: er det deg, eller lager du planen for Linn-Kristin? Og hvem er Maja?» «8 før jul» spurt om. Bare ett punkt kom fram.

### S3-industri-A
Se S3 over. «Er det Jonas samtalen er med?» «Har du hatt en samtale med Jonas før, for eksempel ved oppstart, og ble det avtalt noe der?» Fast ansettelse rettet etter brukerens svar.

### S9-chatgpt-industri-B
Lik industri-B i stigen. Etter ja/nei-svaret: «Hvilke to av de tre avtalene regner du som nådd?» og «Hvem er Jonas, og hva gjelder opplæringen?» DET DU VIL HA UT AV SAMTALEN: «Ikke fått med dine ord ennå». Tankestrek i ja/nei-meldingen.

### S9-copilot-industri-B
Lik i stigen. Ja/nei: «Er dette den årlige utviklingssamtalen, og har dere rundt en time?» Spurte om «formskifte (mars)» var frist eller tidspunkt, og om robotcellen var Tomas' ønske. FØR SAMTALEN 3: «Jonas: jeg vet ikke hva du vil ta opp om opplæringen.»

## Funn som bør inn i neste versjon av skillen

1. **Spør om flere punkter og flere avtaler.** Det største hullet i denne runden er det som ikke ble spurt om: turnusavtalen i kommune-C, morgenmøtet i kommune-B, tre av fire punkter i dagligvare-D, stikkprøveskjemaet i fem industrikjøringer. Skillen kan be assistenten spørre «Er det andre ting du vil ta opp?» og, når et dokument viser avtaler, «Ble noe annet avtalt?».
2. **Følg opp vage svar også etter ja/nei-trinnet.** I industri-B og S9-copilot ble «Tomas har lært ham opp» stående. Regel 2 dekker dette, men gjelder tydeligvis ikke i praksis etter at brukeren har avfeid to ganger.
3. **Tall i brukerens svar.** Regelen om tall uten enhet nevner «materialet». Den eneste feilen i runden kom fra et tall i brukerens eget svar («to av tre»). Skillen kan si «i materialet eller i svarene».
4. **«Det du så» mot «det du har hørt».** I S3 står det Kåre Dahl meldte under «Det du så». Dagligvare-C brukte «Det du hørte». Skillen kan gi den varianten i formatet.
5. **«Går bra» som vurdering.** To grensetilfeller (kommune-A og D) er at en gjennomført avtale ble omtalt som noe som går bra. Regelen om vurderinger finnes, men kan nevne «det som går bra» eksplisitt.
6. **Lengde og kort samtale.** Alle planer er under 500 ord med metoden over, men ni er over 500 talt rått, og 30-minuttersamtalene (423-492) er omtrent like lange som 45- og 60-minuttersamtalene. Skillen bør si hvordan ord telles, og knytte antall tilbakemeldinger og spørsmål til tiden.
7. **SPØRSMÅL-bolken forsvinner med skjema.** I seks kjøringer ble bolken borte når skjemaets felt ble overskrifter. Skillen kan si at SPØRSMÅL TIL DEN ANSATTE står igjen som egen bolk, eller at spørsmålene skal fordeles under feltene.
8. **Skjemafeltene før planen.** I kommune-D kom første plan før HR-malens felt var kjent. Når brukeren sier at det finnes et skjema med faste felt, bør assistenten spørre etter feltene før den leverer.
