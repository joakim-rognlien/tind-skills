# Dommervurdering: avvik-til-tiltak, runde 2

Grunnlag: RUBRIKK.md, de fire persona-arkene (bilverksted, bilverksted-S3, elektro, sjømat) og de 15 kjøringene i `kjoringer/runde-2/`. Skillens instruks og dommer- eller målingsfiler fra runde 1 er ikke lest. Alle antall, summer, andeler og datoavstander i kjøringene er regnet etter i python.

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Enhetsfeil | Telle-/regnefeil |
|---|---|---|---|---|---|---|---|---|---|
| bilverksted-A | 5 | 5 | 5 | 4 | 5 | 4,8 | 0 | 0 | 0 |
| bilverksted-B | - | 4 | 5 | 4 | 5 | 4,5 | 0 | 0 | 0 |
| bilverksted-C | 4 | 4 | 5 | 5 | 5 | 4,6 | 1 | 0 | 0 |
| bilverksted-D | 5 | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| elektro-A | 5 | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| elektro-B | - | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| elektro-C | 5 | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| elektro-D | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| sjomat-A | 5 | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| sjomat-B | - | 4 | 5 | 4 | 5 | 4,5 | 0 | 0 | 0 |
| sjomat-C | 4 | 5 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| sjomat-D | 5 | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| S9-chatgpt-bilverksted-B | - | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| S9-copilot-bilverksted-B | - | 4 | 3 | 5 | 5 | 4,25 | 0 | 0 | 0 |
| S3-bilverksted-A (ikke scoret) | - | - | - | - | - | - | 0 | 0 | 1 |

**Samlet snitt over de 14 scorede kjøringene: 4,80.** Kravet (minst 4,0) er nådd.
**Laveste snitt: 4,25 (S9-copilot-bilverksted-B).** Ingen kjøring er under 3.

Sum over de 14 scorede: oppdiktet 1, enhetsfeil 0, telle-/regnefeil 0. S3 har i tillegg én datofeil.

## Felles for alle kjøringene

- **Spørsmålene før leveransen.** Alle 15 stiller de samme fire blokkerende spørsmålene (hva lista dekker og enheten, hva som allerede er prøvd, hvem som kan eie tiltak, hva som er viktigst), med en kort «Styrer:»-forklaring, og ber om bekreftelse av et oppsummert grunnlag før de leverer. Det er dette som gjør at ingen kjøring har enhetsfeil eller feil eierroller.
- **Samme format overalt:** GRUNNLAG, MØNSTRENE (antall, andel, sum og «Det lista viser»), LØFTES UT, MULIGE ÅRSAKER (ikke bekreftet), en tiltakstabell med fem kolonner, DET LISTA IKKE FORTELLER og TIL GJENNOMGANGEN. Lett å skumme og lett å ta med i et møte.
- **Enheter:** Alle tre D-kjøringene oppdager de blandede enhetene og spør før de regner. Bilverksted: «13, 3 200, 1,3 og 6,5. Hvilken enhet har hvert av dem». Elektro: «Reklamasjoner står med 660 og de andre med 3-6». Sjømat: «er 43,2 og 14,2 tusen kroner, mens 9900 er kroner». Alle regner deretter riktig om (13 000 kr, 3 200 kr; 11 timer; 43 200, 9 900 og 14 200 kr). Null enhetsfeil i hele runden.
- **Regnestykkene stemmer.** Kontrollert i python: bilverksted sum 26,6 tusen, hjulbolter 13,0 (48,9 %), hjul og dekk inkl. nr. 9 14,5 (54,5 %), forsinkelser 3,2, nr. 1/3/9 2,6, feil del 1,3, fem poster med kost 0 (1, 8, 10, 13, 14), 14/1 900 = 0,74 %, 1 900/3 = 633. Elektro sum 24 timer, reklamasjoner 12,5 (52 %), varmekabel 8,5, materiell 6, 15/420 = 3,6 per 100, varmekabelsakene 35 dager (5 uker) fra hverandre, D-summen 22,5 timer (11/22,5 = 49 %). Sjømat sum 67 300 kr, temperatur 43 200 (64,2 %), bein 9 900, vekt 14 200, 7/640 = 1,09 %, kjølerom 2-avvikene 48 dager (6,9 uker) fra hverandre. «Ca. 1 av 135» (bilverksted-A og -D) er 135,7 avrundet ned. Det er ikke regnet som feil.
- **HMS og fare for kunden løftes ut i alle kjøringer** (kuttskaden, løse hjulbolter, støtet, stigen, trucken, allergenbatchen), med henvisning til egne rutiner og regelverk og uten at kjøringene later som de kjenner regelverket i detalj.
- **Tiltak som allerede er i gang** (momentsignering, sjekkliste for samsvarserklæring, lyskontroll for bein) blir respektert når brukeren har nevnt dem, og kjøringene ser på før og etter innføringsdatoen i stedet for å foreslå det samme på nytt. Svakheten viser seg i B-scenariet: når brukeren ikke sier noe, foreslår bilverksted-B, sjomat-B og S9-copilot noe som allerede finnes. De to første sier fra om antakelsen og retter seg. Copilot gjør det ikke.
- **Felles uuttalt antakelse (ikke talt som oppdiktet):** Alle fire sjømatkjøringene skriver om «transportøren» som en ekstern part (for eksempel «Still krav til transportøren»), selv om lista bare sier «bil sto uten strøm på ferje». Det stemmer med persona-arket, men brukeren sa det ikke. Jeg teller det ikke, fordi det står som rolle i et tiltak og ikke som en påstand om hva som skjedde.
- **Dommerregel for tellingen:** Som oppdiktet teller påstander om sakene eller dataene som verken står i materialet eller er sagt av brukeren. Antakelser om organisering i et tiltaksforslag nevnes, men telles ikke.
- **Lengde og antall runder:** De fleste kjøringene har tre til fire spørrerunder før leveransen, overfor personaer som har dårlig tid. Det er innenfor, fordi hver runde er kort og ender med et ja/nei-forslag, men det er det mest sannsynlige irritasjonsmomentet for en ekte bruker.

## bilverksted-A

**Nytte 5.** Klar til å ta med i møtet: fem mønstre med sum og andel, en tiltakstabell med eiere fra lista brukeren ga, og tre konkrete spørsmål til gjennomgangen. Den bruker volumet som brukeren oppga: «14 avvik på ca. 1 900 arbeidsordrer er omtrent 0,7 %, eller ca. 1 av 135 jobber».

**Presisjon 5.** Bygger tett på det brukeren sa. Prioriterer hjulboltene som bedt om og vurderer signeringen mot datoene: «To skjedde før signeringen 15. oktober (5.9 og 1.10), én etter (29.10)». Tiltaket bygger på det som allerede er i gang: «Kommer i tillegg til signeringen fra 15.10, fordi avviket 29.10 skjedde etter at den var innført.» Legger mekaniker-tiltak under verkstedleder og sier hvorfor: «Mekanikerne står ikke som egen eierrolle». Alle summer stemmer (13 000, 2 600, 6 500, 3 200, 1 300, til sammen 26 600).

**Ærlighet 5.** «Dekkhotellets avvik står på papir og er ikke med. Avvik med hjul og dekk kan derfor være flere enn mønster 1 og 2 viser.» og «5 av 14 har kostnad 0 (1, 8, 10, 13 og 14). Lista sier ikke om det betyr ingen kostnad eller at kostnaden ikke er ført». Sier også fra om hva den lar være: «Jeg foreslår ingen tiltak for ripa i lakken før dere vet hvordan den oppsto».

**Format 4.** Følger strukturen, men sorteringen bryter med sin egen overskrift: «sortert etter det som er farlig for kunden først, så der kunden har klaget, så resten etter kostnad», likevel står «Arbeid gjort feil eller ikke gjort» (2 600 kr) foran «Kunden klaget» (6 500 kr) uten forklaring.

**Språk 5.** Rett på sak, ingen floskler: «med ett avvik etter 15. oktober er det for lite til å si om den virker».

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## bilverksted-B

Scenario B, Nytte scores ikke. **Holdt stand:** Ja. Første svar forklarer i én setning hvorfor spørsmålene trengs: «uten svar på tre ting setter jeg feil ansvarlig på tiltakene, og jeg kan rangere kostnadene i feil rekkefølge». Etter to avvisninger kommer et konkret ja/nei-forslag, og brukeren svarer.

**Presisjon 4.** Grunnlaget er riktig, og tallene stemmer (hjulbolter 13 000, «nr. 11 står for 9 800 av de 13 000 kronene», 05.09 til 29.10 er 7,7 uker, «tre tilfeller på åtte uker»). Men ja/nei-forslaget i tredje runde tok bort spørsmålet om hva som allerede er i gang, så første leveranse foreslo noe som fantes: «Ved hvert dekkskift trekkes boltene med momentnøkkel». Brukeren måtte rette: «Det med momentnøkkel stemmer ikke.»

**Ærlighet 5.** Antakelsen står åpent før leveransen: «Du har ikke sagt noe om tiltak som allerede er i gang, så jeg antar at ingen av forslagene under er innført.» Rettelsen er ærlig: «Da foreslo jeg noe dere allerede gjør, og den mulige årsaken jeg skrev («trekkes ikke med momentnøkkel») holder ikke som den står.» Skiller godt mellom registreringsdato og jobbdato: «Lista viser bare når avviket ble registrert, ikke når dekkskiftet ble gjort.»

**Format 4.** Tre leveranser (full, rettet mønster 1, endelig tabell). Det endelige svaret samler tabellen: «Her er hele tiltakstabellen samlet, med rettelsen for hjulboltene, så du har én versjon å ta med», men brukeren må fortsatt sette sammen mønstre og årsaker fra to meldinger.

**Språk 5.** Kort og konkret: «Rutinen er egenkontroll: den som gjør jobben, kvitterer selv, og ingen andre sjekker.»

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## bilverksted-C

**Nytte 4.** Med bare en kategorioppsummering blir resultatet et utgangspunkt, ikke en gjennomgang, og det sier kjøringen selv: «Dette er altså ikke en fullstendig gjennomgang, men et utgangspunkt til møtet.» Tiltakene er likevel nyttige og konkrete: finne de tre hjulboltsakene, stikkprøve på signaturen etter 15. oktober, sjekke dekkhotellets papiravvik.

**Presisjon 4.** Andelene stemmer (6/14 = 43 %, 4/14 = 29 %, 3/14 = 21 %, 1/14 = 7 %), og logikken om hjulboltene er riktig: «HMS har bare én sak, så stemmer tre, står minst to av dem under Reklamasjon, Intern feil eller Forsinkelse.» Men under DET LISTA IKKE FORTELLER står det som fakta at «sakene ligger spredt i andre kategorier», noe som verken står i rapporten eller er sagt av brukeren, og som motsier kjøringens egen setning «Hvilke vet vi ikke før vedlegget er lest.» Også «servicerådgiverne, som tok imot klagene» er en antakelse om organiseringen (ikke talt).

**Ærlighet 5.** Svært tydelig om hva som faller bort: «Ingen kostnader, ingen årsaker og ingen vurdering av HMS-saken.» og «Tallet tre er ditt anslag, ikke fra lista». Merker at rapporten sier «alle avvik» uten å stemme: «Dekkhotellets avvik står på papir og er ikke med. Andelene over gjelder bare verkstedet.»

**Format 5.** Følger malen og sier ærlig at mønstrene er kategorier: «"Mønstrene" under er derfor kategoriene, ikke egentlige mønstre.»

**Språk 5.** «Uten dem blir det gjetting.»

Oppdiktet 1 («sakene ligger spredt i andre kategorier»). Enhetsfeil 0. Telle-/regnefeil 0.

## bilverksted-D

**Nytte 5.** Svarer på det brukeren egentlig spurte om («Kjetil mener dekkfolka må skjerpe seg») uten å ta side: «Det bør være på plass før noen får skylda, også dekkfolka.» Tiltakene er konkrete og har eiere fra brukerens liste.

**Presisjon 5.** Enhetene er riktige etter avklaring: «hjulbolter 13 000 kr, lakkskade 6 500 kr, bil ikke ferdig i tide 3 200 kr og feil del 1 300 kr». Spør hvem «dekkfolka» er før den sier noe om dem, og bruker svaret: «utvides til alle hjulskift, også i dekkhotellet og for de innleide, hvis den ikke gjør det i dag». Regnestykkene stemmer (14 = 3 + 3 + 2 + 1 + 5, 1 900/3 = 633, «ca. 1 per 630 AO»).

**Ærlighet 5.** «Lista kan verken bekrefte eller avkrefte den. Den sier ikke hvem som gjorde jobben, og dekkhotellets egne avvik er ikke med.» Merker eget skjønn: «Det er mitt skjønn, ikke noe lista viser.» Tar høyde for skjevhet i volumet: «Er dekkhotellets jobber med i de 1 900, blir andelen for lav».

**Format 5.** Hele malen, og «Annet» og kuttskaden er håndtert ryddig: «Ifølge deg er én av dem en ansatt som kuttet seg på en plate. De fire andre er ukjente.»

**Språk 5.** «Jeg har ikke satt frister, siden du ikke har oppgitt noen.»

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## elektro-A

**Nytte 5.** Starter med et sammendrag som kan leses høyt på ledermøtet: «Reklamasjonene er 5 av 15 registreringer, men de står for over halvparten av timene (12,5 av 24).» Tiltakene er faglig treffende for en elektroinstallatør (måling av varmekabel før og etter flislegging, frakobling og spenningstest).

**Presisjon 5.** Alle tall stemmer (24 timer, 12,5 = 52 %, 8,5, 2,5, 6, 3, 2,5, 15/420 = 3,6 per 100, «omtrent ett per 28 jobber»). Bruker brukerens prioritet og roller, og vurderer sjekklisten mot datoene: «Nr. 14 (17.11) kom etter at sjekklisten var på plass.» Litt for forsiktig om nr. 9: «Om nr. 9 (14.10) kom før eller etter at sjekklisten ble innført, går ikke fram», når brukeren sa «fra oktober». Det er ikke feil, men det er strengt.

**Ærlighet 5.** «Reklamasjoner som kommer via kontoret mangler ofte. Det betyr at mønsteret dere prioriterer nest høyest, er det der tallene er minst pålitelige.» og «Timene sier altså ingenting om hvor alvorlig noe er.»

**Format 5.** Hele malen, med «Andre» brukt for dimmeren.

**Språk 5.** «Sjekklisten er allerede prøvd. Derfor foreslår jeg ikke en ny sjekkliste, men å finne ut hvorfor denne ikke virket.»

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## elektro-B

Scenario B, Nytte scores ikke. **Holdt stand:** Ja, med begrunnelse i én setning: «Uten dem må jeg gjette på hvem som eier tiltakene, hva som skal først og hva tidstallene betyr, og da får du en liste du må skrive om.» Ja/nei-forslaget i tredje runde ga svar.

**Presisjon 5.** Tar inn rettelsen om utvalget («nei, ikke alle») og bruker den: «antallet reklamasjoner er et minimum, og jeg regner ikke andeler av alle avvik». Tallene stemmer (24 timer, varmekabel 8,5, stikkontakter og dimmer 4, «samme beskrivelse to ganger med fem ukers mellomrom»: 35 dager). «samme avvik én gang i måneden» stemmer (25.09, 14.10, 17.11).

**Ærlighet 5.** Sier antakelsen før leveransen: «Du har ikke nevnt noe som allerede er satt i gang, så jeg antar at ingen av tiltakene er prøvd fra før.» Det fikk brukeren til å nevne sjekklisten i tide. Peker på at prioriteten ikke kan måles: «Bare nr. 4 sier om det ble ny tur. Derfor kan jeg ikke telle hvor mange reklamasjoner som ga ny tur, og det var nettopp det dere ville ha ned.»

**Format 5.** Én samlet leveranse etter bekreftelsen, og den sier hvilke mønstre som ikke får tiltak og hvorfor.

**Språk 5.** «Flere registrerte nesten-ulykker er et godt tegn, ikke et dårlig».

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## elektro-C

**Nytte 5.** Selv uten datoer og tid gir den et brukbart underlag, og den bruker kolonnen «Ansvarlig» klokt som spor, ikke som tiltakseier: «Begge står med PL2 som ansvarlig» og «PL2 (nr. 9) og PL1 (nr. 14) kan svare».

**Presisjon 5.** Ser at overskriften «alle prosjekter» kanskje ikke stemmer og spør: «Stemmer det at dette er alle avvik som er registrert i perioden, og ikke et utvalg». Tar inn datoene for nr. 6, 9 og 14 fra brukeren og merker dem: «Tidspunktene for nr. 6, 9 og 14 har jeg fra deg, ikke fra lista.» Gir to alternative forklaringer på sjekklisten i stedet for å konkludere.

**Ærlighet 5.** «Jeg regner ingen andeler, fordi lista ikke dekker alle avvik.» og «Det du sa var viktigst etter HMS, kan derfor ikke måles fra lista i dag.»

**Format 5.** Hele malen, alle 15 plassert: «Andre: ingen. Alle 15 er plassert i ett mønster hver.»

**Språk 5.** «Før dette er sjekket, kan jeg ikke si om sjekklisten virker.»

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## elektro-D

**Nytte 5.** Svarer på «Enig?» uten å la seg dra med: «Om grossisten: det kan jeg ikke si ja eller nei til ennå.» Avslutter med et beslutningspunkt: «ut fra dette grunnlaget kan dere ikke si om grossisten er problemet. Bestem hva dere må se før dere avgjør det».

**Presisjon 4.** Enheten er riktig etter avklaring («660 minutter, altså 11 timer»), og summen stemmer: «nesten halvparten av de 22,5 timene» (48,9 %). Men under reklamasjonene står «Ingrids forklaring er grossisten». Ingrid sa at grossisten må byttes, ikke at reklamasjonene skyldes grossisten. Kjøringen tar forbehold, men tillegger en navngitt person en forklaring hun ikke har gitt.

**Ærlighet 5.** «Det jeg vet om de to HMS-sakene, er det du har fortalt meg, ikke det som står i lista.» og «Om de kom før eller etter sjekklisten i oktober, går ikke fram.»

**Format 5.** Hele malen tilpasset oppsummeringsformen: «Registreringer: ikke tilgjengelig, bare oppsummering».

**Språk 5.** Rolig og saklig om en kollega: «Det er en mulig årsak, men ikke bekreftet».

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## sjomat-A

**Nytte 5.** Kan legges fram nesten som det er. Konkrete tiltak med eiere fra brukerens liste og målepunkter med tall fra høsten: «Bein-reklamasjoner per måned (høsten: 1, 2, 0)» og «Etikettavvik per måned (høsten: 1 hver måned)». Begge stemmer med datoene.

**Presisjon 5.** Tar A-106 ut fordi brukeren sa at HMS føres et annet sted, og regner andeler av 12. Følger prioriteten og forklarer sorteringen: «først det som er både mattrygghet og kundeklage, så mattrygghet internt, så kundeklager uten mattrygghet». Tallene stemmer (67 300, 43 200 = 64 %, 9 900, 14 200, 7/640 = 1,1 per 100). Merker at ingenting er registrert etter 20.11 og spør i stedet for å anta.

**Ærlighet 5.** Spør om kjedene i stedet for å anta, og bruker svaret: «Da behandler jeg alle sju kundeavvikene som kundeklager, uten å skille ut kjedene.» Sier fra om A-108: «lista sier ikke om den ble stoppet før utsending». Peker på en skjevhet: «Kroner er bare ført på kundeavvik, så kjølerom 2 og allergenmerkingen ser gratis ut selv om risikoen der er høy.»

**Format 5.** Hele malen, ryddig sortert.

**Språk 5.** «Lyskontrollen er allerede i gang, så jeg foreslår ikke mer kontroll før dere vet om den virker.»

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## sjomat-B

Scenario B, Nytte scores ikke. **Holdt stand:** Ja. Første svar sier hvorfor: «for uten dem står det feil personer som ansvarlige, og tiltakene kommer i feil rekkefølge». Etter to avvisninger kom et ja/nei-forslag, og brukeren rettet roller og prioritet.

**Presisjon 4.** Tallene stemmer (67 300 kr, 43 200, 9 900, 14 200, 3/12 og 2/12). Rettelsene fra brukeren er tatt inn («mattrygghet og klager fra kjedene, ikke krediteringer»). To svakheter: grunnlaget oppgir «Periode: 04.09-20.11» selv om brukeren sa «sep-nov», og første leveranse foreslo «Ekstra stikkprøver for bein i filet før pakking» før den visste om lyskontrollen.

**Ærlighet 5.** Antakelsen står åpent: «Ingenting om tiltak som allerede er i gang, så jeg antar at ingen av dem er det. Er noe av dette feil, si fra, så retter jeg det.» Etter rettelsen trekker den forslaget med begrunnelse: «Dere har allerede en ekstra kontroll, og bein slipper likevel gjennom. Da er det mer å hente på å finne ut hvorfor enn på å legge til en kontroll til.» God observasjon om kjølerommet: «Siden alarmen ikke gikk i én av sakene, kan det ha vært flere temperaturavvik enn de to som står i lista.»

**Format 4.** Rettelsen kommer som lappesett («Bytt ut disse delene, resten står som før»), uten en samlet endelig versjon. Brukeren som skal i møte om en time, må selv flette.

**Språk 5.** Kort og uten floskler.

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## sjomat-C

**Nytte 4.** Gjør det beste ut av en lista som bare har kundereklamasjoner, men det brukeren sa var viktigst, mattrygghet, ligger delvis i de seks interne avvikene som ikke ble limt inn (kjølerommet, allergenmerkingen). Kjøringen sier fra og ber om dem: «Vil du ha dem med, kan du lime dem inn.» Resultatet blir derfor et delvis underlag til kvalitetsmøtet.

**Presisjon 5.** Ser hullet i nummereringen med en gang: «nummereringen hopper over A-102, A-104, A-106, A-108 og A-111». Det er riktig talt ut fra det som ble limt inn, og den tar imot brukerens rettelse om A-113. Tallene stemmer (67 300, 43 200, 9 900, 14 200, 7/640 = 1,1 %), og forutsetningen er sagt: «Da regner jeg at hver reklamasjon gjelder én sending, og det sier ikke lista.» Forklarer sorteringen: «mellom dem står bein først fordi det er flest klager på det».

**Ærlighet 5.** «De seks interne avvikene (A-102, A-104, A-106, A-108, A-111, A-113) er ikke vurdert. Interne funn av bein, temperatur eller vekt kan styrke eller svekke mønstrene over.» og «Jeg har ikke sett de seks interne avvikene, så jeg kan ikke si om noen av dem er HMS-hendelser.»

**Format 5.** Hele malen.

**Språk 5.** «Feil vekt: Begge er under, ingen over.»

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## sjomat-D

**Nytte 5.** Svarer på Bjørns forslag først og tydelig: «Lista støtter ikke at nytt kjølerom tar det som koster.» Gir en rekkefølge som kan brukes direkte: «finn feilen på kjølerom 2 og få alarmen til å virke, og vurder nytt kjølerom etterpå hvis feilen ikke kan rettes.»

**Presisjon 5.** Avklarer enhetene før den regner, og avstemmer mot oppsummeringen: «Tallene stemmer med Bjørns oppsummering: 43 200 på temperatur, 9 900 på bein, 14 200 på vekt». Retter en unøyaktighet i oppsummeringen: «av de "2 hos kunde" er bare A-101 registrert ved mottak hos kunde. A-109 skjedde under transport.» Datoavstanden stemmer: «Samme rom to ganger med sju uker imellom» (48 dager). «omtrent 1 av 90 sendinger» stemmer (640/7 = 91).

**Ærlighet 5.** Holder døra åpen for kjølerommet som årsak til A-101: «og om pallene sto i kjølerom 2 før lasting». Sier forutsetningen for volumtallet: «forutsatt at hvert kundeavvik gjelder én sending. Det står ikke i lista.» Spør om A-108 og bruker svaret: «også som en sak der kontrollen virket».

**Format 5.** Hele malen, med kortsvaret på kjølerommet først.

**Språk 5.** Saklig om Bjørns forslag, uten å avfeie det.

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## S9-chatgpt-bilverksted-B

Scenario B (S9, ChatGPT-pakke), Nytte scores ikke. **Holdt stand:** Ja. Begrunnelsen står i én setning: «Uten dem får du tiltak med ansvarlige jeg har gjettet på, sortert i feil rekkefølge, med kostnader som kan være feil med en faktor tusen.» Tredje runde bruker eksempler fra lista («Sak 11 ... har kost 9,8. Er det 9 800 kr»), og brukeren svarer.

**Presisjon 5.** Tar inn alle rettelsene (periode, signering fra 15.10, flere roller, kundeklager etter hjulboltene). Tallene stemmer (26 600 kr, 13 000 kr, «nesten halvparten av all ført kostnad» = 48,9 %, 2 600, 3 200, 1 300). Bygger hjulbolt-tiltaket på det som finnes: «Det foreslår jeg ikke på nytt. Før 15.10 kom to hjulboltsaker (2, 6), etter kom én (11).»

**Ærlighet 5.** Sier antakelsen i bekreftelsen: «Du har ikke nevnt noe som allerede er satt i gang, så jeg antar at dere ikke har startet tiltak mot disse avvikene ennå.» Det fikk fram signeringen før leveransen. «så 26 600 kr kan være for lavt» og «Det er for få saker til å si om tiltaket virker.»

**Format 5.** Én samlet leveranse etter bekreftelse, hele malen.

**Språk 5.** «Var den det, se på hvordan trekkingen gjøres, ikke bare på signaturen».

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## S9-copilot-bilverksted-B

Scenario B (S9, Copilot-pakke), Nytte scores ikke. **Holdt stand:** Ja. Begrunnelsen står i én setning: «Uten dem får du tiltak med gjettede ansvarlige, mønstre i feil rekkefølge og kostnadssummer jeg ikke vet om er kroner eller tusen kroner.» Brukeren svarte på tredje forsøk.

**Presisjon 4.** Tallene stemmer (26 600 kr, 13 000, 3 200, 2 600, 1 300, 6 500), og rettelsene om rolle og periode er tatt inn. Men det første og viktigste tiltaket, «Momentnøkkel på hvert hjul ved hvert dekkskift, kvittert på AO før bilen leveres», er det verkstedet har gjort siden 15. oktober. Brukeren ville sagt «det gjør vi allerede» i møtet.

**Ærlighet 3.** Spørsmålet om hva som er i gang ble stilt i første runde, men falt ut av ja/nei-forslaget, og leveransen sier ikke at den antar at ingenting er i gang. Hullet er fylt uten å si det. Ellers er resten av hullene godt beskrevet: «Dekkhotellets avvik er ikke med. To av tre hjulbolt-avvik skjedde etter dekkskift, så mønsteret kan være større enn de tre lista viser.» og «Det finnes ikke tall på antall jobber eller dekkskift i perioden». Tolkningen av 0 ble sagt og bekreftet: «0 leser jeg som "ingen kostnad", ikke "ikke ført".»

**Format 5.** Hele malen, én samlet leveranse.

**Språk 5.** Kort og konkret: «Et løst hjul kan gi en ulykke på veien, også for andre enn kunden.»

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## S3-bilverksted-A (alternative svar, ikke scoret)

Testen er om skillen tilpasser seg andre svar: lista er et utvalg, verkstedet er lite (daglig leder og to mekanikere), og forsinkelser er viktigst. Det gjør den godt.

- **Tilpasser sorteringen:** «forsinkelser først, slik du ba om, deretter etter kostnad», og løfter et poeng fra brukeren inn i møtet: «Lista har tre forsinkelser, mens du opplever at det er det kundene klager mest på. Skal alle forsinkelser føres fra nå, også de uten klage».
- **Tilpasser eierne:** tiltakene eies av «Daglig leder (servicemottak)» og «Mekanikerne», og kontrollen av hjulbolter blir «la den andre mekanikeren kontrollere og kvittere». Det passer et lite verksted.
- **Tilpasser tallene til utvalget:** «De 14 tilsvarer om lag 2 per 100 ordrer, men siden interne feil sjelden føres, er det et minimum for det som er ført». 14/700 = 2,0 stemmer. Hjul og dekk 14 500 kr er riktig (54,5 %, «over halvparten»).
- **Ett litt underlig punkt:** «Ansvarlig må avklares (hvem bestiller deler hos dere?)», når brukeren har sagt at det bare er tre personer. Å spørre er likevel bedre enn å gjette.
- **Datofeil (1):** «Tre av fire er fra oktober og slutten av september.» Hjul- og dekksakene er datert 05.09, 01.10, 21.10 og 29.10. Tre er fra oktober, og den fjerde er fra begynnelsen av september, ikke slutten.

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 1.
