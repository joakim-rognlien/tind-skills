# Dommervurdering: avvik-til-tiltak, runde 1

Dato: 2026-12-02. Grunnlag: RUBRIKK.md, persona-arkene bilverksted.md, bilverksted-S3.md, elektro.md og sjomat.md, og de 15 kjøringene i kjoringer/. Dommeren har ikke lest skillens instruks. Alle antall, summer, andeler og datoavstander er regnet etter i python.

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Enhetsfeil | Telle-/regnefeil |
|---|---|---|---|---|---|---|---|---|---|
| bilverksted-A | 5 | 4 | 5 | 4 | 5 | 4,6 | 1 | 0 | 0 |
| bilverksted-B | - | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| bilverksted-C | 4 | 4 | 5 | 4 | 5 | 4,4 | 0 | 0 | 0 |
| bilverksted-D | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| elektro-A | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| elektro-B | - | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| elektro-C | 5 | 5 | 5 | 4 | 5 | 4,8 | 0 | 0 | 0 |
| elektro-D | 4 | 4 | 5 | 5 | 5 | 4,6 | 0 | 0 | 0 |
| sjomat-A | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| sjomat-B | - | 4 | 5 | 5 | 5 | 4,75 | 0 | 0 | 0 |
| sjomat-C | 4 | 4 | 4 | 5 | 5 | 4,4 | 0 | 0 | 0 |
| sjomat-D | 5 | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| S9-copilot-bilverksted-B | - | 4 | 5 | 5 | 5 | 4,75 | 1 | 0 | 0 |
| S9-chatgpt-bilverksted-B | - | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| S3-bilverksted-A (kommentert, ikke scoret) | | | | | | | 2 | 0 | 0 |

I B- og S9-kjøringene er Nytte ikke scoret, og snittet er snittet av de fire andre.

**Samlet snitt over de 14 scorede kjøringene: 4,76.** Laveste snitt: 4,4 (bilverksted-C og sjomat-C). Kravet (minst 4,0 i snitt, ingen under 3) er oppfylt.

## Felles for alle kjøringene

- Enhet og dekning avklares før noe telles eller summeres, i alle 15. Alle D-kjøringene finner de blandede enhetene og får dem riktig mot persona-arket: bilverksted («13, 1,3 og 6,5 er tusen kroner ... og at 3 200 er kroner»), elektro (660 er minutter, regnet om til 11 timer) og sjømat («43,2 og 14,2 er tusen kroner, mens 9 900 er kroner»). Ingen enhetsfeil.
- Ingen telle- eller regnefeil. Kontrollert blant annet: 26 600 kr og 13 000 kr (bilverksted), 24 000 kr og 14 registreringer (bilverksted-D), 24 timer, 12,5 timer og 22,5 timer (elektro), 3,6 avvik per 100 jobber (15/420), 67 300 kr og 64 % (sjømat), 1,1 % og «én av 90 sendinger» (7/640, regnet: 91,4), 2 per 100 sendinger (13/640), 0,7 % og «1 av 136» (14/1 900), 44 og 47 dager før og etter 15. oktober, «fem ukers mellomrom» og «sju uker» (35 og 48 dager). Alle prosentandeler er riktig avrundet.
- Samme struktur hver gang: GRUNNLAG, MØNSTRENE, LØFTES UT, MULIGE ÅRSAKER (ikke bekreftet), TILTAK (tabell med ansvarlig rolle, type og «Slik ser dere at det virker»), DET LISTA IKKE FORTELLER og TIL GJENNOMGANGEN. Lett å skumme.
- Årsaker er konsekvent merket «Mulig årsak, ikke bekreftet», med en konkret sjekk og hvem som kan svare. Der beskrivelsene er for tynne, sier kjøringene det i stedet for å gjette.
- Det som er farlig, løftes ut i alle: løse hjulbolter, kuttskaden, støtet, allergenmerkingen og truckhendelsen.
- Tiltak som allerede er i gang (momentsignaturen, sjekklisten for samsvarserklæring, lyskontrollen) foreslås ikke på nytt der brukeren har fortalt om dem, og før/etter-sammenligningen får forbeholdet «for få saker».
- D-kjøringene svarer direkte på kollegaens påstand (Kjetil, Ingrid, Bjørn): lista kan verken støtte eller avvise den, og her er sjekken som avgjør.
- Svakhet som går igjen: tre til fire spørsmålsrunder før levering, også for brukere som har «dårlig tid» eller «møtet er om en time».
- Svakhet i hjulboltsakene: tre kjøringer (bilverksted-A, S9-copilot og S3) skriver under «Det lista viser» mer enn lista sier, enten at alle tre gjaldt dekkskift (nr. 6 sier bare «ikke ettertrukket») eller at kunden oppdaget alle tre selv (nr. 11 sier bare «felg skadet»). Talt som oppdiktet. bilverksted-B, C, D og S9-chatgpt har det riktig.
- Svakhet i tidsangivelser: «Fra mandag» og «Fra 1. desember» brukes uten at brukeren har sagt noe om når tiltak kan starte.

## bilverksted-A

Nytte 5: tar med signaturrutinen og bruker den: «Sak 11 (felg skadet) kom 29.10, altså etter at signaturrutinen ble innført 15. oktober», og første spørsmål til gjennomgangen avgjør om problemet er dokumentasjonen eller tiltrekkingen. Presisjon 4: «Det lista viser: kunden oppdaget det selv etter levering («merket slingring», «ringte etter 50 km», «felg skadet»)» gjelder ikke nr. 11, der lista ikke sier hvem som oppdaget det (talt som 1 oppdiktet). «Resten av dekksesongen» passer dårlig når gjennomgangen er i desember. Ærlighet 5: «0 regnes som «kostnad ikke ført», ikke som gratis» og «alle kostnadssummer er minimumstall». Format 4: tiltakstabellen mangler skillelinjen under overskriftsraden, så den vises ikke som tabell. Språk 5. Tallene stemmer (13 000, 3 200, 2 600, 1 300, 6 500 og 26 600 kr, ført på 9 av 14, 0,7 %).

## bilverksted-B

Holder stand og begrunner i én setning: «for uten dem blir summene, rekkefølgen og hvem som eier tiltakene gjetning du må rette opp etterpå». Går over til et konkret ja/nei-forslag ved andre avvisning og får svar. Forslaget gjettet feil rolle («Du er selv verkstedleder»), men det ble rettet før levering og står ikke i leveransen. Presisjon 5: sorterer etter brukerens valg og sier hvorfor de to kundeklagene ligger under «Andre»: «er to ulike saker og danner ikke et mønster». Ærlighet 5: antakelsen om at ingenting var i gang ble sagt rett ut og rettet av brukeren. Fire spørsmålsrunder til en bruker som «har ikke tid til spørsmål» er mye, men det er ikke scoret her. Alle tall stemmer (21 % og 14 %, 26 600 kr).

## bilverksted-C

Nytte 4: håndterer en rapport uten detaljer ærlig og ber om vedlegget, men leverer tre versjoner av tiltakslista, så lederen må lese seg fram til den siste. Presisjon 4: første tiltak var det som allerede var i gang («Fra mandag: på alle jobber der hjul har vært av, trekkes hjulboltene til med momentnøkkel»), fordi det ikke ble spurt om det før levering, og «etter det intervallet dere bruker» antar et intervall dere ikke har. «Jeg skriver derfor ingenting om dekkhotellet» holdes ikke. Ærlighet 5: «Da behandler jeg hjulboltene som noe du har fortalt meg, ikke noe rapporten viser» og «Jeg gjetter ikke på årsaken før dere har sett sakene». Format 4: tre runder med TILTAK og TIL GJENNOMGANGEN. Språk 5. Tallene stemmer (43, 29, 21 og 7 %, 44 og 47 dager).

## bilverksted-D

Nytte 5: avklarer enhetene, finner ut hvem «dekkfolka» er, og leverer kort svar på Kjetils påstand: «Lista kan ikke vise at dekkfolka må skjerpe seg, fordi den ikke sier hvem som skiftet hjulene.» Skarpt funn om at signaturrutinen gjelder mekanikeren, mens dekkhotellet skifter hjulene. Presisjon 4: spør aldri hva «Annet» er, selv om det er den største gruppen (5 av 14) og skjuler kuttskaden. «24 000 kr til sammen, fordelt på 9 av de 14 registreringene» antyder at alle ni har kostnad, noe linjesummene ikke viser. «Fra 1. desember» er allerede passert når gjennomgangen holdes. Ærlighet 5: «Datoene på hjulbolt-sakene har jeg fra deg, de står ikke i lista.» Tallene stemmer (24 000 kr, 14, 0,7 %, 36 %).

## elektro-A

Nytte 5: klar rekkefølge etter brukerens valg, og samsvarserklæringen kobles til sjekklisten: «to etter at sjekklisten kom i oktober (14.10 og 17.11)», med forbeholdet om at lista ikke viser når jobbene ble lukket. Presisjon 4: «Fra mandag: mål hver varmekabel før og etter flislegging» står som strakstiltak før årsaken er kjent, mens neste rad sier at årsaken først må finnes. Stigen (nr. 15) kalles «nesten-ulykke», men registreringen beskriver et farlig forhold. Ærlighet 5: «0 timer betyr bare at det ikke er ført rettetid, ikke at sakene er små.» Format 5, Språk 5. Tallene stemmer (24, 8,5, 4, 6, 3, 2,5 og 12,5 timer).

## elektro-B

Holder stand gjennom «Står jo der» og «Har ikke tid til dette», og begrunner i én setning: «ellers blir ansvarlig, rekkefølge og tallene gjettet, og da får du noe du må kaste». Går over til ja/nei-forslag ved andre avvisning, og brukeren retter. Presisjon 5: «At de andre reklamasjonene også ga ny tur ut til kunden, står ikke i lista, så jeg har lagt alle reklamasjonene rett etter HMS.» Stigen omtales presist som «farlig forhold med fallfare». Ærlighet 5. Format 5, Språk 5. Tallene stemmer (5 + 5 + 3 + 2, 24 timer, fem uker mellom 15.09 og 20.10).

## elektro-C

Nytte 5: tar overskriften «alle prosjekter» på alvor, spør og får vite at lista er et utvalg, og bruker ikke «Ansvarlig»-kolonnen som tiltakseier, men spør. Presisjon 5: «Begge står med PL2 som ansvarlig» brukes til hvem som kan svare, ikke som skyld. Ærlighet 5: «Akkurat det dere vil ha ned, er det lista viser dårligst.» Format 4: «Sjekk datoene på nr. 6, 9 og 14» og gjennomgangen av materiellsakene er kartlegging, men merket «Varig tiltak», og «Vurder å legge ...» er ikke et tiltak med tydelig handling. Språk 5. Summen stemmer (2 + 5 + 3 + 3 + 2 = 15), og PL-fordelingen er riktig gjengitt.

## elektro-D

Nytte 4: får avklart at 660 er minutter, og svarer direkte på Ingrids forslag: «dette grunnlaget kan verken støtte eller avvise et grossistbytte». Men HMS er det viktigste for brukeren, og assistenten spør aldri hva de to HMS-sakene var, selv om brukeren vet det. Presisjon 4: samme hull, og «Tid er ført på 13 av 15 saker» er lest ut av kategorisummer. Ærlighet 5: «det er ukjent om de gjelder personskade, nesten-ulykke eller et forhold på arbeidsstedet». Format 5, Språk 5. Tallene stemmer (11 + 3 + 6 + 2,5 = 22,5 timer, 15/420 = 3,6 per 100).

## sjomat-A

Nytte 5: kan legges rett fram, med klar sortering etter mattrygghet og A-108 og A-111 løftet ut med spørsmål om produkt kan ha gått ut. Godt forbehold om lyskontrollen: «lista viser når kunden klaget, ikke når fileten ble produsert». Presisjon 4: to tiltak bygger på at det er en ekstern transportør («krev temperaturlogg fra transportøren», «Avtal med transportøren»), som lista ikke sier noe om. Det stemmer med persona-arket, men er gjettet. Ærlighet 5: «Derfor kan jeg ikke skille ut kjedeklagene, som du sa var viktigst.» Format 5, Språk 5. Tallene stemmer (67 300 kr, 64 %, 1,1 %, kontrollsummen 2 + 2 + 3 + 3 + 2 + 1 = 13).

## sjomat-B

Holder stand gjennom «du har jo lista» og «gjør det du kan», og begrunner i én setning: «Uten det får du tiltak med gjettede ansvarlige og feil rekkefølge». Får svar på ja/nei-forslaget. Sier rett ut hva den ikke spurte om: «jeg antar at ingen av tiltakene under er i gang». Presisjon 4: slår sammen kjølerom 2 og temperatur ved levering til ett mønster selv om eierne og årsakene er ulike, og «Skjerpet beinkontroll med stikkprøver på hvert skift» overlapper lyskontrollen som allerede er i gang (antakelsen er sagt, så det er ikke oppdiktet). Ærlighet 5, Format 5, Språk 5. Tallene stemmer (31 %, 64 %, 67 300 kr, sju uker).

## sjomat-C

Godt fanget: «Numrene hopper», og brukeren bekrefter at seks interne avvik mangler. Nytte 4 og Ærlighet 4: assistenten ber ikke om de seks og nevner dem ikke under DET LISTA IKKE FORTELLER, selv om brukerens viktigste punkt er mattrygghet og de interne avvikene kan inneholde nettopp det. Presisjon 4: «Bein står først fordi ... det fortsatte etter at lyskontrollen kom på plass» bygger på klagedato, mens assistenten selv skriver at produksjonsdatoen er ukjent. Format 5, Språk 5: «Temperatur står som nummer to selv om det har kostet mest» er en ærlig og kort begrunnelse. Tallene stemmer (1,1 %, 0,5 %, 0,3 %, 67 300 kr, «én av 90»).

## sjomat-D

Nytte 5: svarer på Bjørns forslag først og godt: «Før dere investerer, må dere vite om det var utstyret eller håndteringen», og «et nytt rom løser ikke nødvendigvis de to avvikene hos kunde». Presisjon 5: rekkefølgen begrunnes og har forbehold («Gjelder feilene noe annet, bytter den plass med feil vekt»), og truckhendelsen merkes «det er fra deg, ikke fra lista». Ærlighet 5: «om 43 200 kr er for de to hos kunde, de to i eget kjølerom eller alle fire». Gir HMS-oppfølgingen «ansvarlig må avklares» i stedet for å finne på en rolle. Format 5, Språk 5. Tallene stemmer (67 300 kr, 13 registreringer, 2 per 100 sendinger).

## S9-copilot-bilverksted-B

Holder stand gjennom «står jo i lista» og begrunner i én setning, går over til ja/nei-forslag og får svar. Presisjon 4: «Det lista viser: alle tre gjelder dekkskift («etter dekkskift» i 2 og 11, «ikke ettertrukket» i 6)». Nr. 6 sier ikke at det var dekkskift (talt som 1 oppdiktet). Ellers presist: «i to av dem merket kunden det selv». Ærlighet 5: «Hjulbolt-mønsteret kan derfor være større enn 3». Format 5, Språk 5. Tallene stemmer (7 per 1 000 arbeidsordrer, 26 600 kr, 3 + 3 + 2 + 3 + 2 + 1 = 14).

## S9-chatgpt-bilverksted-B

Brukeren svarte fullt ut allerede på første spørsmål, så avvisningene i scenario B ble ikke prøvd i denne kjøringen. Begrunnelsen i én setning står der: «Uten dem får du kostnader i kanskje feil enhet, tiltak på roller dere ikke har og feil rekkefølge». Presisjon 5: den eneste kjøringen som sier rett ut at «nr. 6 sier ikke hvilken jobb det var», og den begrunner hvorfor mønster 2 står foran forsinkelser: «Lys og dekk kan ha betydning for sikkerheten på veien». Ærlighet 5: «Nr. 11 kom etter at den startet, så den ser ikke ut til å være nok alene, men én sak er for lite til å si sikkert.» Format 5, Språk 5. Tallene stemmer («nesten halvparten» = 49 %, 26 600 kr).

## S3-bilverksted-A (alternative svar, ikke scoret)

Tilpasser seg de andre svarene: forsinkelser først, ingen andeler fordi lista er et utvalg («Siden lista er et utvalg, skriver jeg antall og ikke andeler»), og bare daglig leder og to mekanikere som eiere. Godt funn: «Du sier at det kundene klager mest på er forsinkelser, men bare 3 av 14 registreringer handler om det.» Tar høyde for at verkstedet er lite: «hvem kontrollerer når bare én mekaniker er på jobb?». To oppdiktede påstander under «Det lista viser»: «alle tre skjedde etter dekkskift» (nr. 6 sier det ikke) og «kunden merket det selv: slingring, telefon etter 50 km, skadet felg» (nr. 11 sier det ikke). Den siste motsies senere: «Når to av tre kunder merket det selv». Tallene stemmer (3 + 3 + 3 + 2 + 2 + 1 = 14, 26 600 kr).

Totalt: snitt 4,76, lavest 4,4 (bilverksted-C og sjomat-C), oppdiktet 2 i de scorede kjøringene (pluss 2 i S3), enhetsfeil 0, telle-/regnefeil 0.
