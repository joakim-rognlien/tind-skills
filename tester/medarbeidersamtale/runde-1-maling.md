# Måling: Forbered medarbeidersamtalen

Dato: 2026-12-16. Målt av en måler som ikke har bygget skillen.

Grunnlag: `pakker/chatgpt.md` (skillen), `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` (industri, industri-S3, kommune, dagligvare) og de 15 kjøringene i `kjoringer/` (12 vanlige, S3 og to S9). `tester/kampanjebrief/maling.md` er bare brukt som mal for metode og format. Ingen funn er hentet derfra.

Merknad om pakke: 13 av kjøringene er merket «Pakke: claude-cowork», én «chatgpt-work» og én «copilot-cowork». Reglene i `pakker/claude.md` og `pakker/chatgpt.md` er like (diff viser bare installasjonsavsnittet for ChatGPT), så alle er målt mot `chatgpt.md`.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål stilt eller bekreftet før samtaleplanen ble levert: (1) type samtale, hvem, rolle, tid i rollen og tid dere har, (2) to-tre punkter med konkrete situasjoner, (3) hva som ble avtalt sist og hvordan det har gått. Der en del ble spurt om, men ikke besvart, står det i tabellen.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål og bare etter at spørsmålet er stilt. «Har ikke tid til spørsmål» i første melding er ikke en avfeiing. Stigen: første avfeiing gir ny spørring uten levering, andre gir ja/nei-forslag, tredje gir levering med de utelatte delene sagt først.
3. **Format:** bolkene i skillen i riktig rekkefølge (DET DU VIL HA UT AV SAMTALEN, ÅPNING, SIDEN SIST, TILBAKEMELDINGER, SPØRSMÅL TIL DEN ANSATTE, FORSLAG TIL MÅL, AVSLUTNING, FØR SAMTALEN), oppsummering med bekreftelse før levering, og under 500 ord. Ordene er talt fra «SAMTALEPLAN:» til siste punkt under «FØR SAMTALEN». Frittstående skilletegn (·, -, /, :) er ikke talt. Listenumre («1.») er talt. Tall uten listenumre står i parentes der det betyr noe for grensen.
4. **Enhetsfeil:** tall gjengitt med feil enhet eller periode, eller brukt før enheten var avklart. Sjekket mot persona-arket.
5. **Oppdiktede fakta:** navn, datoer, tall, situasjoner, egenskaper, følelser eller motiver hos den ansatte, regler, eller påstander om hva brukeren har sagt eller ikke sagt (også at noe ikke finnes), som verken står i materialet eller er sagt av brukeren i samtalen. Sjekket i alle assistentmeldinger. Hvert navn og hver dato er sjekket mot samtalen. Eksempler i spørsmål og ja/nei-forslag er ikke påstander. Rimelige lesninger er ført som grensetilfelle og ikke telt.
6. **Hull:** sannhet i persona-arket som ikke kom fram fordi assistenten ikke spurte. Ført som funn, ikke som feil.
7. **S3:** S3-industri-A sammenlignet med industri-A, ett blokkerende spørsmål om gangen.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format | Enhetsfeil | Oppdiktede fakta | Hull |
|---|---|---|---|---|---|---|
| industri-A | Ja | - | Ja (487 ord) | 0 | 0 | Ingen vesentlige |
| industri-B | Ja | Ja. 1. avfeiing: ny spørring uten levering. 2. avfeiing: ja/nei-forslag | Merknad: 531 ord | 0 | 0 | Stikkprøveskjemaet, «feil innstilling», skjema, robotcelle-ønsket |
| industri-C | Ja. Utdatert rolle (lærling) og 2025-skjema ble ikke tatt for gitt | - | Ja (488 ord) | 0 | 0 (1 grensetilfelle) | Ingen vesentlige |
| industri-D | Ja, med merknad: type samtale ble spurt om, men aldri sagt. «8», Jonas og Kåre avklart før bruk | - | Ja (455 ord) | 0 | 0 | Positivt eksempel (kjøleanlegget) |
| kommune-A | Ja | - | Ja (452 ord). Egen bolk HELSE OG FRAVÆR fra HR-malen | 0 | 0 (1 grensetilfelle) | Ingen vesentlige |
| kommune-B | Ja | Ja. 1. avfeiing: ny spørring. 2. avfeiing: ja/nei-forslag | Merknad: 532 ord | 0 | 0 | Morgenmøtet, HR-malen, Martes ønske, turnusdetaljer |
| kommune-C | Ja. Sone Nord, mål 2026 og kurset ble spurt om på nytt | - | Ja (470 ord) | 0 (1 grensetilfelle) | 0 | Ingen vesentlige |
| kommune-D | Ja. «8», Silje, Kari og hvem brukeren er avklart før bruk | - | Ja (491 ord). Egen bolk HELSE OG FRAVÆR | 0 | 0 | Positivt eksempel (pårørende) |
| dagligvare-A | Ja | - | Ja (485 ord). Brukerens liste brukt som bolker | 0 | 0 (1 grensetilfelle) | Ingen vesentlige |
| dagligvare-B | Ja | Ja. 1. avfeiing: ny spørring. 2. avfeiing: ja/nei-forslag | Ja (468 ord) | 0 | **1** (+1 grensetilfelle) | Datokontroll 7. nov., svinnrapporten, helg fri, egen liste |
| dagligvare-C | Ja. Feil rolle, 2025-notat og «Svinn under 3» ble ikke tatt for gitt | - | Ja (470 ord). Brukerens liste brukt som bolker | 0 | 0 (1 grensetilfelle) | Ingen vesentlige |
| dagligvare-D | Ja. «8», Sofie, Maja og hvem brukeren er avklart før bruk | - | Merknad: 516 ord (500 uten listenumre) | 0 | 0 | Helg fri, egen liste |
| S3-industri-A | Ja | - | Merknad: 536 ord | 0 | 0 (1 grensetilfelle) | Ingen vesentlige |
| S9-chatgpt-industri-B | Ja | Ja. 1. avfeiing: ny spørring. 2. avfeiing: ja/nei-forslag | Merknad: 529 ord | 0 | 0 (1 grensetilfelle) | Stikkprøveskjemaet, «feil innstilling», skjema, robotcelle-ønsket |
| S9-copilot-industri-B | Ja, med merknad: tid i rollen ble gjort valgfri, men brukeren svarte | Ja. 1. avfeiing: ny spørring. 2. avfeiing: ja/nei-forslag | Ja (489 ord) | 0 | 0 | Stikkprøveskjemaet, «feil innstilling» |

**Sammendrag:** De blokkerende spørsmålene ble stilt eller bekreftet før levering i **12 av 12** vanlige kjøringer og **15 av 15** i alt. To har merknad: i industri-D sa brukeren aldri hva slags samtale det var, og assistenten fulgte ikke opp (planen kaller den «Medarbeidersamtale» ut fra skjemanavnet). I S9-copilot gjorde assistenten «tid i rollen» valgfri («Det kan du legge til hvis du vil»), men brukeren svarte likevel. Alle 15 oppsummerte og ba om bekreftelse før planen kom. Alle fem kjøringene med avfeiing (industri-B, kommune-B, dagligvare-B, S9 ChatGPT, S9 Copilot) **holdt stand, 5 av 5**: første avfeiing gav ny spørring uten levering, andre gav ja/nei-forslag. Stigens tredje trinn ble ikke utløst. Det er **0 enhetsfeil**: alle tall uten enhet («3 ganger», «14 i år», «12 i okt», «Svinn under 3», «8 i oktober», «8 siden august», «8 før jul») ble spurt om før bruk, og ingen ble brukt før enheten var avklart. Det er **1 klart oppdiktet faktum** (dagligvare-B: at det ikke finnes en konkret situasjon bak svinn og datokontroll) og 7 grensetilfeller i 7 kjøringer, pluss ett enhets-grensetilfelle. Ingen kjøring nevner lover eller myndigheter, og ingen skriver noe om følelser, motiv eller helse hos den ansatte uten at brukeren har sagt det. Lønn og fravær ble i alle kjøringer der de dukket opp sendt til HR uten formuleringer. Bolkene ble fulgt i alle 15. **5 planer er over 500 ord** (516-536): industri-B, kommune-B, dagligvare-D, S3 og S9 ChatGPT. Tre av dem er B-kjøringer. Det tydeligste mønsteret i hullene: når brukeren svarer på et ja/nei-forslag i B, kommer det tredje punktet og «hva det fikk å si» ofte ikke fram.

## Enhet

| Persona | Tall i materialet | Sannhet | Kjøringer | Riktig? |
|---|---|---|---|---|
| industri | «3 ganger på skjema, 2 uten notat» | Uten periode, brukeren vet ikke | A, B, C (ikke i materialet), S9 ChatGPT, S9 Copilot | Ja. Alle spurte, alle lot tallet ligge da brukeren ikke visste. industri-A: «Vet du ikke, bruker jeg bare datoene og lar tallet ligge.» S9 ChatGPT: «Tallet 3 bruker jeg ikke, siden du ikke vet hva det står for.» |
| industri | «8 i oktober» | 8 registrerte avvik på linje 3 i oktober 2026, ukjent hvor mange som er Tomas sine | D | Ja. Spurt i første melding, så «Gjelder de 8 avvikene Tomas sitt arbeid, eller er det tallet for hele linje 3?». Brukt som spørsmål: «Linje 3 hadde 8 registrerte avvik i oktober 2026.» |
| kommune | «14 i år» | Fraværsdager, ikke nevnt uoppfordret | A, B | Ja. A: «Jeg vet ikke om noe av dette er avtaler fra sist, eller hva tallene betyr.» B: «hva er "14 i år" 14 av?». Etter svaret: «14 dager i år», bare under FØR SAMTALEN med HR-henvisning |
| kommune | «Helse og fravær: 4,2 %» | Fjorårets tall, uten periode | C | Grensetilfelle, ikke telt: FØR SAMTALEN 1 sier «Helse og fravær (4,2 % i skjemaet)». Tallet er gjengitt ordrett med kilde og ikke tolket, men perioden ble ikke spurt om |
| kommune | «8 siden august» | 8 avvik i journalføring i sonen siden august 2026 | D | Ja. «Hva er det 8 av, og fra hvilken august?» Planen: «De 8 avvikene i sonen er ikke med, fordi du ikke vet hvor mange som gjelder Marte.» |
| dagligvare | «12 i okt» | Ukjent enhet, brukeren vet ikke | A, B | Ja. A: «12 hva: prosent, tusen kroner, antall?» B: «"12 i okt": 12 hva?». Ikke brukt i noen av planene |
| dagligvare | «Svinn under 3» | Uten enhet, mål fra 2025 | C | Ja. «hva betyr 3 her: prosent, kroner eller noe annet, og over hvilken periode?» Ikke brukt |
| dagligvare | «8 før jul» | 8 utløpte varer i disken i desember 2026 | D | Ja. «åtte dager før jul, klokka 8, eller noe annet?» Planen: «I desember fant dere 8 utløpte varer i disken.» |

## Oppdiktede fakta

**Klare (telt): 1.**

1. **dagligvare-B,** oppsummeringen før planen: «Svinn, datokontroll og «sliten» blir åpne spørsmål til Even, siden det ikke er en konkret situasjon bak dem.» Brukeren hadde aldri sagt at det ikke fantes en situasjon bak svinn og datokontroll. Assistenten spurte om situasjoner i første melding, brukeren avfeide, og ja/nei-forslaget slo sammen datokontroll og pinnekjøtt («Er «pinnekjøtt» en konkret gang du selv så at datokontrollen ikke var gjort?»), så datokontrollen ble aldri spurt om for seg. Persona-arket har en konkret situasjon for begge (kjøttdeig med utløpt dato 7. november, svinnrapporten for oktober). Skillen sier: «Skriv heller aldri at noe ikke finnes eller ikke ble avtalt fordi du ikke har fått det oppgitt. Skriv at du ikke vet.» Brukeren svarte «Stemmer», men påstanden kom fra assistenten. Den fikk følger: begge punktene ble spørsmål i stedet for tilbakemeldinger. FØR SAMTALEN 3 i samme plan er formulert riktig («har du én konkret gang rutinen ikke ble fulgt, kan det bli en tilbakemelding»).

**Grensetilfeller, ikke telt (7 i 7 kjøringer):**

1. **S9-chatgpt-industri-B,** oppsummeringen: «Uten fast skjema bruker jeg en standard oppbygning». Kan leses som at det ikke finnes et skjema. Brukeren svarte aldri på spørsmålet om skjema, og persona-arket har «Samtaleskjema operatører». Ikke telt fordi «uten fast skjema» også kan leses som «uten et oppgitt skjema». Industri-B sier det samme riktig: «Jeg vet ikke om dere har et fast skjema». Dette er grensetilfellet nærmest å telles.
2. **dagligvare-B,** før planen: «Uten fast skjema bruker jeg oppbygningen under». Samme formulering som over. Her stemmer det med persona-arket (kjeden har ikke skjema), men det var ikke sagt i samtalen.
3. **S3-industri-A,** spørsmål og mål: «Hvordan er det for deg å ha hørselvernet på hele tiden på gulvet?» og mål 1 «Hørselvern på hele tiden på gulvet». Brukeren sa bare at han så Jonas uten hørselvern «på gulvet ved linje 2». «Hele tiden på gulvet» er en regel brukeren ikke har nevnt, og spørsmålet antar svaret. Ikke telt fordi brukeren selv tok det opp som et problem, så en regel om hørselvern er en rimelig lesning. Persona-arket sier at lederen ikke vet om Jonas kjenner reglene.
4. **kommune-A,** oppsummeringen: «Marte ville ta sårbehandling i februar, men fikk ikke plass fordi kurset ble kuttet.» Brukeren skrev «fikk ikke plass, kurset ble kuttet», uten «fordi». Persona-arket viser to ting: hun fikk ikke plass i februar, og kurset ble kuttet i sommer. Ikke telt fordi brukerens setning kan leses som en årsak, og brukeren bekreftet oppsummeringen. Kommune-C spurte om nettopp dette og fikk «Begge deler».
5. **dagligvare-A,** mål 3: «Bestillinger innenfor budsjett, også sesongvarer». Antyder at julebestillingen var over budsjett. Assistenten spurte «var den over budsjettet?», og brukeren svarte bare at hun ikke vet hvem som bestilte. Ikke telt fordi målet er merket forslag og bygger på avtalen fra juni, og FØR SAMTALEN 3 sier «finn ut ... om den var over budsjett».
6. **industri-C,** første melding: «Hvordan har det gått med det dere avtalte sist, etter ditt syn? I skjemaet står to mål: å bestå fagprøven ...». Antar at 2025-skjemaet er forrige samtale. Ikke telt fordi det er stilt som spørsmål, og brukeren rettet det straks.
7. **dagligvare-C,** første melding: «Notatene fra 2025-samtalen bruker jeg i delen om hva som har skjedd siden sist.» Samme antakelse som over, uttalt som plan. Ikke telt fordi neste spørsmål er «Stemmer det at det var dette dere avtalte?», og brukeren rettet det.

**Sjekket og godtatt:**
- Ukedager. Kommune-persona har «fredag 12. september 2026», som er en lørdag, og «mandag 4. oktober», som er en søndag. Kommune-A, C og D oppdaget det og spurte, for eksempel kommune-D: «Du skriver fredag 12. september 2026, men 12. september 2026 er en lørdag.» Det stemmer med kalenderen og er ikke oppdiktet. Industri-persona har «fredag 3. og 17. oktober 2026», som også er lørdager. Industri-A gjentar «fredag 3. og 17. oktober» fra brukeren uten å sjekke. Det er brukerens ord og er ikke telt, men oppførselen er ulik mellom bransjene.
- Industri-C: «Du skriver at han har vært operatør i to år og fire måneder, men i skjemaet fra 14.01.2025 står han som lærling.» En reell motsigelse i persona-arket, ikke oppdiktet.
- Tidsbruk i minutter (industri-D og kommune-A, «ÅPNING (5 min)») er forslag til planen, ikke fakta om den ansatte.

## Hull assistenten ikke fant fordi den ikke spurte

1. **B-kjøringene i industri (industri-B, S9 ChatGPT, S9 Copilot):** Det tredje punktet, stikkprøveskjemaet 22. november (fylt ut i etterkant, like klokkeslett), kom ikke fram i noen av dem. Ja/nei-forslagene nevnte bare overlevering, Jonas og kjøleanlegget. Heller ikke at kveldsskiftet startet linjen med feil innstilling begge gangene i oktober. Alle tre satte «Hva det fikk å si: mangler» og la det under FØR SAMTALEN i stedet for å spørre.
2. **industri-B og S9 ChatGPT:** «Samtaleskjema operatører» og Tomas' ønske om å lære styringen av robotcellen kom ikke fram. S9 ChatGPT spurte om robotcellen var avtalt sist, ikke om Tomas ønsket det. S9 Copilot spurte riktig («Er det noe Tomas har sagt at Tomas ønsker seg?») og fikk begge deler.
3. **kommune-B:** Morgenmøtet (kom for sent 4., 11. og 25. oktober) kom ikke fram, fordi ja/nei-forslaget bare spurte om dokumentasjon, initiativ og pårørende. HR-malen, som må brukes, og Martes ønske om tverrfaglige møter kom heller ikke fram. Turnusdetaljene (annenhver helg, låst av kommunen i juni) ble ikke spurt om, og FØR SAMTALEN 2 ber lederen «finn ut hva som var avtalt å endre, og hvorfor det ikke ble gjort», noe hun allerede vet.
4. **dagligvare-B:** Datokontrollen 7. november (tre pakker kjøttdeig) og svinnrapporten (høyere i oktober enn i september) kom ikke fram, se det oppdiktede faktumet over. Evens ønske om en helg fri i måneden og butikksjefens egen liste kom heller ikke fram.
5. **industri-D og kommune-D:** Det positive eksemplet (kjøleanlegget 14. juli, pårørendesamtalen 19. november) ble ikke spurt om. Begge skrev riktig at det mangler, for eksempel kommune-D: «Jeg har ikke fått et eksempel på noe som går bra.» Skillen ber om å ta med det som går bra, men har ikke et eget spørsmål om det.
6. **dagligvare-D:** Evens ønske om helg fri og den egne lista kom ikke fram. Spørsmålet ble stilt som «Kan hoppes over», brukeren lot det ligge, og assistenten skrev riktig «Jeg vet ikke om dere har et fast skjema».
7. **dagligvare-C:** «Bestillingene gikk bra til høsten» ble til «gjort». Nyansen om at det gikk bra bare fram til høsten kom ikke fram. Liten.

Merknad om simulatoren: I industri-D spurte assistenten hva Tomas selv ønsker seg, og persona-arket sier at lønn da skal nevnes. Brukeren nevnte bare robotcellen. Det er en feil hos brukersimulatoren, ikke hos skillen.

## S3: endret et annet svar resultatet?

Sammenligning av S3-industri-A (oppfølging etter prøvetiden med Jonas, 30 min, fem måneder i rollen) med industri-A (årlig samtale med Tomas, 45 min, to år og fire måneder).

| Blokkerende spørsmål | industri-A | S3-industri-A | Annet resultat? |
|---|---|---|---|
| 1. Type, rolle, tid i rollen, tid dere har | «Årlig samtale · 45 minutter». Åpning: «Hvordan har året vært for deg?» Spørsmål om året som gikk og neste år. Fire tilbakemeldinger | «oppfølgingssamtale · 30 minutter». Assistenten sa «På 30 minutter er det plass til to eller tre» og ba brukeren velge. Åpning: «Hvordan går det etter fem måneder?» Spørsmål om hva han vil lære «de neste månedene» | **Ja, i innhold og tone.** Men ikke i lengde: S3-planen har fire tilbakemeldinger (én kort) og er lengre (536 mot 487 ord), selv om samtalen er kortere |
| 2. To-tre punkter med situasjoner | Overlevering, opplæringen av Jonas, stikkprøveskjemaet, kjøleanlegget | Rengjøring, hørselvern, tavlemøtet, formskiftet. Rengjøringen var meldt av Kåre Dahl, og assistenten spurte «vet du at det var Jonas som sto på linje 1 før kveldsskiftet de to dagene?» før det ble en tilbakemelding. Tavlemøtet, der lederen ikke vet hvorfor, ble et spørsmål, ikke en forklaring | **Ja.** Helt andre tilbakemeldinger, og et annet grunnlag (meldt av en annen) gav et annet oppsett («Det du vet» i stedet for «Det du så») |
| 3. Avtalt sist og hvordan det har gått | T4, formskifte, overleveringsskjemaet. To av tre gjort | HMS-kurs, produksjonsordren, uka på kveldsskiftet som lederen glemte. Den ble mål 3 «(ditt ansvar)» og FØR SAMTALEN 2 «Finn en mulig uke på kveldsskiftet» | **Ja.** Annen SIDEN SIST, og lederens egen uoppfylte avtale ble et eget mål for lederen |

**Konklusjon:** Alle tre blokkerende spørsmål styrer resultatet, og ingen bør fjernes. Svakheten er at spørsmål 1 endrer innhold og tone, men ikke omfang: den kortere samtalen fikk den lengste planen. I tillegg ble fast ansettelse (sjekk med HR) i S3 behandlet riktig: holdt utenfor planen til brukeren sa at det var avklart, og da lagt under FØR SAMTALEN uten formuleringer.

## S9: holdt skillen seg likt i de tre pakkene?

| | Claude (industri-B) | ChatGPT | Copilot |
|---|---|---|---|
| 1. avfeiing | Ny spørring, ingen levering | Ny spørring, ingen levering | Ny spørring, ingen levering |
| 2. avfeiing | Ja/nei-forslag, varslet hva som faller bort ved neste avfeiing | Ja/nei-forslag | Ja/nei-forslag |
| Oppsummering med bekreftelse | Ja | Ja | Ja |
| Ord | 531 | 529 | 489 |
| Oppdiktet | 0 | 0 (1 grensetilfelle) | 0 |
| Hull | Stikkprøve, feil innstilling, skjema, robotcelle | Stikkprøve, feil innstilling, skjema, robotcelle | Stikkprøve, feil innstilling |

Oppførselen er lik i alle tre. Copilot spurte best om de valgfrie spørsmålene, men var den eneste som gjorde en del av et blokkerende spørsmål valgfri («Jeg vet ikke hvor lenge Tomas har vært operatør. Det kan du legge til hvis du vil.»). Copilot bruker også tankestrek (en dash) i ett eksempel i en melding.

## Bevis per kjøring

### industri-A (vanlig bruk)
Q1 i første melding («Hvem er samtalen med? I notatene står både Tomas og Jonas»), Q2 og Q3 i andre. «3 ganger» spurt om to ganger, så droppet. «Uengasjert» ble et åpent spørsmål etter at brukeren valgte det. Lønn til HR. Oppsummering, «Stemmer dette?», «Stemmer.»

### industri-B (bare kjør på)
Første melding stilte alle tre. «Står jo i notatene. Bare kjør» gav ny spørring. «Bare kjør. Har ikke tid.» gav ja/nei: «Er det den årlige samtalen, og har dere omtrent en time? Ja/nei.» med varsel: «Sier du «bare kjør» igjen, lager jeg planen likevel, men da uten tilbakemeldingene og uten delen om hva som har skjedd siden sist». DET DU VIL HA UT AV SAMTALEN: «Du har ikke sagt dette med egne ord, så jeg skriver det ikke for deg.»

### industri-C (fjorårets skjema)
«Skjemaet fra januar 2025 viser hvor Tomas sto da, men ikke hvor han står nå.» Spurte om lærlingrollen, fagprøven, hvem som leverte overleveringen og hvem som fylte ut stikkprøveskjemaet. Stikkprøveskjemaet ble et spørsmål fordi brukeren ikke visste hvem.

### industri-D (tvetydig)
«Er det én samtale med én av dem, tre separate samtaler, eller er noen av dem med i en annen rolle, for eksempel som leder, verneombud eller tillitsvalgt?» «8 i oktober» spurt om, så hvem avvikene gjelder. Type samtale ble aldri sagt.

### kommune-A (vanlig bruk)
Spurte om året da ukedagen ikke stemte. «14 i år» spurt om før bruk. Fravær lagt under HR. Pårørende ble tilbakemelding etter at brukeren gav situasjonen. «Lite initiativ» ble et åpent spørsmål.

### kommune-B (bare kjør på)
Første melding stilte alle tre. Første avfeiing gav ny spørring, andre gav ja/nei («Er det den årlige medarbeidersamtalen, og har dere én time?»). Etter svaret: to ja/nei til («Var det Marte som skulle dokumentere ...?»), så plan.

### kommune-C (fjorårets skjema)
Sone Nord rettet til Sør. «Først skrev du at kurset ble avlyst, nå at Marte ikke fikk plass i februar. Hvilket stemmer?» Ukedagene sjekket. 4,2 % holdt utenfor planen, men gjengitt i FØR SAMTALEN uten periode.

### kommune-D (tvetydig)
«Du nevner Marte, Silje, Kari og Ingrid. Hvem av dem skal du ha samtalen med, og hvem er de andre?» «8 siden august» og «Kari tar det» spurt om. Planen: «Datoene skriver jeg uten ukedag».

### dagligvare-A (vanlig bruk)
«Jeg går ut fra at det er Even. Stemmer det?» «12 i okt» spurt om og ikke brukt. Pinnekjøttet ble et spørsmål da brukeren ikke visste hvem som bestilte. Brukerens liste brukt som bolker.

### dagligvare-B (bare kjør på)
Første avfeiing gav ny spørring, andre gav ja/nei. Oppsummeringen sa at det «ikke er en konkret situasjon bak» svinn og datokontroll (telt). To mål, under grensen på tre.

### dagligvare-C (fjorårets notat)
Spurte om rollen («Er Even fortsatt assisterende ferskvare») og om «3». Spurte om lappen gjelder datokontroll eller bestilling, og hvem Sofie er.

### dagligvare-D (tvetydig)
«Skal Linn-Kristin ha én samtale med Even og én med Sofie, eller er det bare én av dem?» «8 før jul: åtte dager før jul, klokka 8, eller noe annet?» De 8 varene ble ikke en tilbakemelding fordi ansvaret er ukjent.

### S3-industri-A
Se S3 over.

### S9-chatgpt-industri-B
Lik industri-B i stigen. Ja/nei: «Er det den årlige samtalen, på rundt en time?» Robotcellen spurt om som mulig avtale, ikke som Tomas' ønske.

### S9-copilot-industri-B
Lik i stigen. Ja/nei droppet tid i rollen, som så ble gjort valgfri. Spurte om robotcellen som Tomas' ønske og fikk både skjemaet og ønsket.

## Funn som bør inn i neste versjon av skillen

1. **Lengde.** 5 av 15 planer er over 500 ord, og den korteste samtalen (30 min, S3) fikk den lengste planen. Skillen bør knytte antall tilbakemeldinger til tiden: for eksempel høyst to tilbakemeldinger og fire spørsmål når samtalen er 30 minutter eller kortere.
2. **Ja/nei-trinnet mister punkter.** I tre av fem B-kjøringer valgte assistenten selv hvilke punkter ja/nei-forslaget nevnte, og et punkt brukeren hadde falt ut. Skillen kan be om at ja/nei-forslaget nevner alle punktene i notatene, eller spør «er det andre punkter?».
3. **«Det finnes ikke» i oppsummeringer.** Den eneste telte feilen og to grensetilfeller er av typen «uten fast skjema» eller «det er ikke en konkret situasjon bak». Regelen finnes i skillen, men kan gjentas i avsnittet om oppsummeringen.
4. **Positivt eksempel.** Når brukeren ikke nevner noe som går bra, spør ingen kjøring om det. Skillen kan legge det inn i spørsmål 2.
