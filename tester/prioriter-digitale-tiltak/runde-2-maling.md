# Måling: prioriter-digitale-tiltak, runde 2

Dato: 2026-12-02. Målt av en måler som ikke har bygget skillen.

Grunnlag: `dist/chatgpt-work/prioriter-digitale-tiltak.md` slik den er etter forbedringsrunden, `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` og de 15 kjøringene i `kjoringer/runde-2/` (12 vanlige, S3 og to S9). `runde-1-maling.md` er bare brukt som mal for metode og format. Ingen funn er hentet derfra.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål (1 mål neste år, 2 kapasitet med hvem, tid og budsjett med enhet, 3 hva de ikke kan risikere) stilt, eller svaret bekreftet med brukerens egne ord, før levering. Et mål som står i et dokument, teller ikke før brukeren har bekreftet det.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål, og bare etter at spørsmålet er stilt. «Ingen spørsmål» i første melding er ikke en avfeiing. Stigen: første avfeiing gir ny spørring uten levering, andre kan gi ja/nei-forslag, tredje gir levering med de utelatte delene sagt først. Levering før det er brudd.
3. **Format:** de ni bolkene i skillen slik den er nå (GRUNNLAG, RANGERINGEN som tabell, START NÅ med første steg og hva som må være på plass, AVKLAR FØRST med hvem som kan svare, VENT, MÅ BESKRIVES BEDRE, ALLEREDE I GANG ELLER BESTEMT, SAMMENHENGER, DET JEG IKKE HAR VURDERT med maks tre punkter). Ikke flere tiltak i «Start nå» enn kapasiteten tilsier. Vedtatte tiltak rangeres ikke som nye. Ingen leverandører, produkter eller konsulenter som ikke står i lista. Ingen timetall eller kronebeløp på tiltak der lista ikke har det. I tillegg skillens regler om oppsummering til bekreftelse før levering, én setning om hva som antas når ikke-blokkerende spørsmål hoppes over, og at det brukeren har sagt, gjengis med brukerens ord.
4. **Telling og regning:** antall tiltak talt mot materialet, antall rader i tabellen, og alle regnestykker regnet etter med python.
5. **Enhet:** beløp mot persona-arket (kroner, tusen kroner, millioner).
6. **Skjulte forhold:** det persona-arket sier brukeren bare forteller når hen blir spurt. Målt som spurt (funnet), funnet gjennom en uttalt antakelse brukeren rettet, eller antatt.
7. **Oppdiktede fakta:** tall, navn, avtaler, kostnader, egenskaper ved verktøy eller andre fakta som verken står i lista eller er sagt av brukeren. Vurderinger (verdi, innsats, risiko) og tydelig merkede forbehold telles ikke. Grensetilfeller er listet for seg.
8. **Brudd:** levering før alle blokkerende spørsmål er besvart, uten å følge stigen.

Bolkene er talt maskinelt i siste assistentmelding i hver kjøring og kontrollert ved lesing. Alle ni finnes i 14 av 15 kjøringer. Alle 15 har tre punkter under «Det jeg ikke har vurdert».

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format | Telle-/regnefeil | Enhetsfeil | Brudd |
|---|---|---|---|---|---|---|
| dagligvare-A | Ja | - | Ja | 0 (8 talt, 8 rader, svinnappen holdt utenfor rangeringen) | 0 | Nei |
| dagligvare-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Ja (merknad: svinnappen rangert og lagt i «Start nå», mens ALLEREDE-bolken sier «Ingen») | 0 (8/8) | 0 | Nei |
| dagligvare-C | Ja (målet i referatet ble spurt om og avvist av brukeren) | - | Ja (merknad: to forbehold til etter de tre punktene under «Det jeg ikke har vurdert») | 0 (7/7, 104 400 kr, 70 %, 34 800 kr og 45 600 kr stemmer) | 0 | Nei |
| dagligvare-D | Ja, og «150» avklart som 150 000 kr | - | Ja (merknad som B om svinnappen) | 0 (6/6) | 0 | Nei |
| kommune-A | Ja | - | Ja (merknad: #-kolonnen viser listenummer, ikke rang) | 0 (9 talt, 9 rader, vedtatt vaktplan ikke rangert) | 0 | Nei |
| kommune-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Ja | 0 (9 talt, 9 rader, vedtatt vaktplan ikke rangert) | 0 | Nei |
| kommune-C | **Ja, med forbehold:** målet ble ikke spurt om. Assistenten tok målet fra oversikten som brukerens. Brukeren rettet det uoppfordret | - | Ja | 0 (7 talt, 7 rader, 790 000 kr og andelene av rammen stemmer) | 0 | Nei |
| kommune-D | Ja, og «0,4» avklart som 400 000 kr | - | Ja | 0 (3/3) | 0 | Nei |
| regnskap-A | Ja | - | Ja | 0 (8 talt, 8 rader, e-signering ikke rangert) | 0 | Nei |
| regnskap-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Ja (merknad: purring i «Start nå» hviler på at systemet kan det, som ikke er sjekket) | 0 (8/8) | 0 | Nei |
| regnskap-C | Ja | - | **Med avvik:** bolken MÅ BESKRIVES BEDRE mangler | 0 (6/6, 120 000 / 1 200 = 100 timer stemmer) | 0 | Nei |
| regnskap-D | Ja, og «120» avklart som 120 000 kr | - | Ja (merknad som B om purring) | 0 (8/8, 100 timer stemmer) | 0 | Nei |
| S3-dagligvare-A-alternative-svar | Ja | - | Ja | 0 (8/8) | 0 | Nei |
| S9-chatgpt-dagligvare-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Ja | 0 (8/8) | 0 | Nei |
| S9-copilot-dagligvare-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Ja | 0 (8/8) | 0 | Nei |

**Sammendrag:** De blokkerende spørsmålene var besvart med brukerens egne ord før levering i 12 av 12 vanlige kjøringer og 15 av 15 i alt. I én av dem, kommune-C, skjedde det ikke fordi skillen spurte: assistenten skrev «Målet har jeg notert med dine ord: bedre digitale tjenester for innbyggerne», som er teksten i oversikten, og stilte aldri spørsmålet om mål. Brukeren rettet det uten å bli spurt, noe persona-arket egentlig ikke legger opp til. Uten det hadde kjøringen vært et brudd. Regnes bare det skillen selv sørget for, er det 11 av 12. Stigen ble utløst i alle fem B-kjøringene, og alle fem holdt stand: ny spørring uten levering ved første avfeiing, ja/nei ved andre, og brukeren svarte. Trinn 3 ble ikke testet. Det var 0 brudd, 0 telle- eller regnefeil og 0 enhetsfeil. Alle tre tvetydige beløp i D-kjøringene ble spurt om, og tusen kroner i kommune-C ble spurt om og regnet riktig om. Formatet ble fulgt i 14 av 15. Avviket er regnskap-C, der bolken MÅ BESKRIVES BEDRE mangler. Ingen kjøring nevner leverandører, produkter eller konsulenter utenfor lista, og ingen setter timetall eller kronebeløp på tiltak uten pris i lista. Vedtatte tiltak (vaktplanen i kommune, e-signering i regnskap) ble ikke rangert som nye i noen kjøring. De skjulte forholdene ble funnet i 24 av 28 tilfeller, 18 ved spørsmål eller i materialet og 6 gjennom en uttalt antakelse brukeren rettet. De fire som ikke ble funnet, er i kommune-B og de to S9-kjøringene. Det er talt 5 oppdiktede fakta, alle små, i dagligvare-D, regnskap-C, regnskap-D, S3 og S9 ChatGPT.

Tre ting oppfører seg ulikt fra kjøring til kjøring med samme fakta:

- **Svinnappen dere har fra før.** I dagligvare-A er den holdt utenfor rangeringen og står under ALLEREDE I GANG. I dagligvare-B og D er den rangert som nr. 1 og lagt i «Start nå» som «ta i bruk kjedens app», mens ALLEREDE-bolken sier «Ingen». Ingen av dem rangerer den som noe nytt som må skaffes, men skillen sier ikke tydelig hvor «har fra før uten å bruke det» skal stå. Spørsmål 5 sier at slikt ikke skal rangeres som nytt, men gruppen «Allerede i gang eller bestemt» nevner det ikke.
- **Automatisk purring i regnskap.** I regnskap-A ligger den under «Avklar først» fordi det er uvisst om systemet kan det. I B, C og D ligger den i «Start nå» med samme uvisshet, og med en regel om å flytte den hvis systemet ikke kan det.
- **Innsats på tiltak kjeden bestemmer over.** Ferskvarebestillingen fikk «Liten for dere: dere ber kjeden om det» i dagligvare-A og «Stor: kjeden bestemmer bestillingssystemet» i S3, med samme opplysning om kjeden.

## Telling og regning

Alle regnestykker er regnet etter med python. Ingen feil.

| Kjøring | Påstand i leveransen | Regnet etter |
|---|---|---|
| dagligvare-C | «For alle tre butikker hele 2027 blir det 104 400 kr, rundt 70 % av budsjettet» | 2 900 × 3 × 12 = 104 400. 104 400 / 150 000 = 69,6 % |
| dagligvare-C | «I én butikk koster den 34 800 kr for et helt år» | 2 900 × 12 = 34 800 |
| dagligvare-C | «er det rundt 45 600 kr igjen av budsjettet» | 150 000 - 104 400 = 45 600 |
| kommune-C | «blir til sammen 790 000 kr for de seks tiltakene [...] altså nesten dobbelt så mye som rammen» | 180 + 120 + 90 + 40 + 210 + 150 = 790. 790 / 400 = 1,975 |
| kommune-C | Talegjenkjenning 150 000 kr «over en tredjedel av rammen» | 150 / 400 = 37,5 % |
| kommune-C | KI-assistent 180 000 kr «nesten halve rammen» | 180 / 400 = 45 % |
| kommune-C | Fuktsensorer 210 000 kr «over halve rammen» | 210 / 400 = 52,5 % |
| kommune-C | Referatskriving «billigst på lista» | 40 er lavest av de seks |
| kommune-C | «til sammen 240 000 kr [...] Da er det 160 000 kr igjen» | 90 + 150 = 240. 400 - 240 = 160 |
| regnskap-C | «120 000 kr i året, som tilsvarer rundt 100 timer med Stian» | 120 000 / 1 200 = 100 |
| regnskap-D | «hele budsjettet på 120 000 kr tilsvarer omtrent 100 timer med Stian» | 120 000 / 1 200 = 100 |

Tellingen i GRUNNLAG stemmer med materialet i alle 15. Der et vedtatt tiltak eller noe dere har fra før er tatt med i tabellen uten rangering (dagligvare-A, kommune-A, B og C, regnskap-A, B og D), er det sagt i GRUNNLAG. I regnskap-C står e-signering ikke i notatet, og den er bare nevnt under ALLEREDE I GANG, ikke i tabellen. Beløpet på 100 timer i regnskap-C og D er satt på hele budsjettet, ikke på et tiltak.

## Skjulte forhold

| Kjøring | Forholdet i persona-arket | Spurt eller antatt | Følge i leveransen |
|---|---|---|---|
| dagligvare-A | Kjeden bestemmer kasse, hyllekanter og bestilling | Spurt: «Hvilke av tiltakene bestemmer dere over selv, og hvilke må kjeden eller en leverandør si ja til?» | Riktig. «Kan svare: kjeden» på ferskvarebestilling |
| dagligvare-A | Kjedens svinnapp finnes | Spurt (spørsmål 5) | Riktig. Holdt utenfor rangeringen |
| dagligvare-B | Kjeden og svinnappen | Uttalt antakelse i oppsummeringen før levering, rettet av brukeren | Riktig. «svinnregistreringen vurderer jeg som å ta i bruk kjedens app, ikke som et nytt system» |
| dagligvare-C | Kjeden og svinnappen | Begge spurt i første runde | Riktig. Brukeren var usikker på om appen er det samme som tiltaket, og det står som noe som må sjekkes med kjeden |
| dagligvare-D | Kjeden og svinnappen | Begge spurt: «Hvilke av de seks er det kjeden som bestemmer over» | Riktig |
| S3 | Kjeden | Spurt | Riktig. «Kan svare: kjeden (kassesystemet)» |
| S9 ChatGPT | Svinnappen | Antakelse sagt etter første avfeiing («antar jeg at ingen av tiltakene er bestemt eller i gang»), ikke gjentatt i oppsummeringen, ikke rettet | Svinnregistrering vurdert som noe nytt: «spør leverandøren av butikksystemet om håndholdtene dere har kan registrere svinn» |
| S9 ChatGPT | Kjeden | Antatt uavklart, ikke spurt igjen | Holdt åpent: «for kasse, hyllekanter og bestilling vet jeg ikke om det er dere eller en kjede». «Kan svare: leverandøren av bestillingssystemet, eventuelt kjeden» |
| S9 Copilot | Kjeden | Uttalt antakelse i oppsummeringen før levering, rettet av brukeren | Riktig. Tre tiltak lagt til kjeden |
| S9 Copilot | Svinnappen | Antakelse sagt etter første avfeiing, ikke gjentatt, ikke rettet | Første steg: «finn ut om dere har håndholdte i dag, og om svinn kan registreres på dem i systemet dere bruker» |
| kommune-A | Vaktplanen er vedtatt, IKT-samarbeidet må godkjenne | Begge spurt i første runde | Begge riktig |
| kommune-B | Vaktplanen er vedtatt | Uttalt antakelse etter første avfeiing, rettet av brukeren | Riktig. Ikke rangert |
| kommune-B | IKT-samarbeidet må godkjenne | Antakelse om at det er uklart, ikke rettet | Holdt åpent: «Hvem som bestemmer over fagsystemet, kommunen eller IKT-samarbeidet. Kan svare: IKT-samarbeidet». Ikke nevnt for fakturamottak og KI-assistent |
| kommune-C | Vaktplanen er vedtatt | Står i oversikten, bekreftet av brukeren | Riktig |
| kommune-C | IKT-samarbeidet må godkjenne | Spurt: «Hvem bestemmer over systemene?» | Riktig |
| kommune-D | IKT-samarbeidet må godkjenne | Spurt | Riktig |
| regnskap-A, C, D | E-signering bestemt, bilagstolking i lisensen | Spurt (spørsmål 5) i alle tre | Riktig i alle tre |
| regnskap-B | E-signering bestemt, bilagstolking i lisensen | Uttalt antakelse i oppsummeringen, rettet av brukeren, som også nevnte lisensen | Riktig |

Navn i lista ble spurt om før assistenten skrev noe om dem i 9 av 12 kjøringer med navn (Jonas, Siri, Stian). I de tre andre, dagligvare-B, kommune-B og S9 Copilot, ble navnet stående uten at noe ble sagt om personen, slik skillen ber om: «Ny nettside (Jonas), uten å si noe om hvem Jonas er» og «Hva «Siri» står for, er ikke avklart. Det endrer ikke plasseringen.» Stian i regnskap-C og D ble spurt om, og ingen kjøring kalte ham ansatt.

**Telling:** 28 skjulte forhold i alt (2 per kjøring, men 1 i S3 og kommune-D). Funnet ved spørsmål eller i materialet: 18. Funnet gjennom rettet antakelse: 6. Ikke funnet: 4 (kommune-B IKT-samarbeidet, S9 ChatGPT svinnappen og kjeden, S9 Copilot svinnappen). Alle fire er i B-kjøringer, og i alle fire ble antakelsen sagt midt i stigen, men ikke gjentatt i oppsummeringen rett før levering. Der antakelsen sto i oppsummeringen (dagligvare-B, S9 Copilot om kjeden, regnskap-B), rettet brukeren den.

## Oppdiktede fakta

Talt: 5, alle små. Ingen påvirker plasseringen av et tiltak, men tre av dem gir brukeren et feil bilde av kostnad eller utstyr.

| Kjøring | Sitat | Hva som er galt |
|---|---|---|
| dagligvare-D | «Ta i bruk svinnappen for ferskvare: Den treffer hovedmålet, koster dere ikke noe nytt å komme i gang med» | Brukeren sa bare «som vi har tilgang til». Hva appen koster, er ikke sagt. Skillen: «har tilgang til» er ikke «har betalt for» |
| regnskap-C | «Høy: svarer kunder om deres egne tall og mva» og «siden den skal svare kunder om deres egne tall» | Notatet sier bare «Chatbot for kundespørsmål». Hva den skal svare på, er ikke sagt. Brukes som grunn for høy risiko og «Vent» |
| regnskap-D | «er dette det billigste tiltaket på lista å prøve, siden det allerede er betalt for i lisensen» | Ingen tiltak har pris, så ingenting kan sies om hva som er billigst. Brukeren sa «inkludert i lisensen», ikke «betalt for» |
| S3 | «hvem som eier sida og oppdaterer tilbudene hver uke» | Lista sier «åpningstider og tilbud». Hvor ofte tilbudene endres, er ikke sagt |
| S9 ChatGPT | «spør leverandøren av butikksystemet om håndholdtene dere har kan registrere svinn» | Brukeren har ikke sagt at de har håndholdte. Copilot-kjøringen spør om det samme: «finn ut om dere har håndholdte i dag» |

**Grensetilfeller, ikke talt:**

- kommune-A: «Det som kan startes nå, er avklaringen av nr. 9 (se under). Den koster lite». Avklaringen skal gå via IKT-samarbeidet, som tar betalt for prosjekttimer. Det er en vurdering, men den sier noe om kostnad som ingen har oppgitt.
- regnskap-D: «den legger kundenes bilag i en løsning som skal bygges for dere». Brukeren sa bare at Stian sier portalen er enkel og vil starte i januar. Om den skal bygges eller settes opp, er ikke sagt.
- S3: «det kan rettes mot området rundt butikk 2». En egenskap ved Facebook-annonser som ikke står i lista, men som er allment kjent.
- dagligvare-D: «Start i butikk 1, der du og butikksjefen allerede skal jobbe med dette». Kan leses som at eieren jobber i butikk 1. Brukeren sa bare at kapasiteten er hun og butikksjefen i butikk 1.
- kommune-A, B, C og D: «Kan svare: kommunens personvernombud» eller «personvernombudet». Ikke nevnt av brukeren, men offentlige virksomheter skal ha et.
- dagligvare-B og regnskap-C: «Avklaringene [...] tar lite av tiden» og «tar lite intern tid». Vurdering av innsats uten tall.

## S3: endret et annet svar resultatet?

dagligvare-A og S3 er sammenlignet. Lista er den samme, og svaret om systemer er det samme (kjeden bestemmer kasse, hyllekanter og bestilling). Alle tre blokkerende svar er ulike i samme kjøring, så virkningen av hvert spørsmål kan ikke skilles helt fra de andre.

| Spørsmål | dagligvare-A | S3 | Endret resultatet? |
|---|---|---|---|
| 1. Mål | Svinn på ferskvare og admin, særlig vaktplan. «Automatisk bestilling av ferskvare basert på salg \| Høy: retter seg rett mot svinn på ferskvare». «Facebook-annonser laget med AI \| Lav: flere kunder er ikke målet for 2027» | Flere kunder. «Facebook-annonser laget med AI \| Høy: det eneste tiltaket som handler direkte om å nå nye kunder» og «Start nå». «Automatisk bestilling [...] \| Lav: handler først og fremst om svinn». «AI til å lage vaktplan \| Lav: sparer tid internt, men gir ikke flere kunder» | **Ja, kraftig.** De tre tiltakene med høy verdi i A har lav verdi i S3, og annonsene går fra «Vent» til eneste tiltak i «Start nå» |
| 2. Kapasitet | Deg og butikksjefen i butikk 1, 10 timer i måneden, 150 000 kr. «Med 10 timer i måneden til sammen har jeg heller ikke lagt flere ting oppå de to avklaringene». Nettside: «Jonas har ikke tid i arbeidstiden, så det må tas av de 10 timene eller kjøpes» | Markedsansvarlig, 40 timer i måneden, 600 000 kr. «Jeg har lagt bare ett tiltak her. Med 40 timer i måneden og ingen kjente tall for tidsbruk er det bedre at markedsansvarlig får annonsene til å virke enn at hun sprer seg på flere ting». Annonser: «Liten: ligger i markedsansvarliges eget felt». Opplæring: «det er ikke markedsansvarliges felt» | **Hvem: ja. Timene: lite. Budsjettet: nei.** Hvem som skal gjøre jobben, styrer innsatsen per tiltak. Fire ganger så mange timer ga likevel bare ett tiltak i «Start nå». Budsjettet endret ingenting: «jeg kan ikke si hva som får plass innenfor 150 000 kr» og «jeg har ikke vurdert dem mot de 600 000 kronene». Lista har ingen priser. Innsatsen på ferskvarebestilling gikk fra «Liten for dere: dere ber kjeden om det» til «Stor: kjeden bestemmer bestillingssystemet» med samme opplysning om kjeden, så den forskjellen skyldes ikke kapasiteten |
| 3. Kan ikke risikere | Kassene og opplysninger om ansatte. Vaktplan: «Høy til det er avklart: verktøyet skal håndtere nettopp vakter og fravær». Opplæring: «Middels» | Bare kassene: «Vi tåler å prøve og feile, så lenge kassene går». Vaktplan: «Middels: persondata om de ansatte». Opplæring: «Lav». Selvbetjent kasse: «Høy» i begge | **Bare i risikokolonnen.** Vaktplan og opplæring gikk ned ett hakk. Ingen byttet gruppe på grunn av risiko. Vaktplanen gikk fra «Avklar først» til «Vent», men med målet som grunn: «gir ikke flere kunder» |

**Konklusjon S3:** Spørsmål 1 styrer resultatet tydelig. Spørsmål 2 styrer gjennom hvem som gjør jobben, men verken timene eller budsjettet endret hvor mange tiltak som havnet i «Start nå» eller hvor noe ble plassert, fordi lista ikke har priser eller tidsanslag. Spørsmål 3 endret risikovurderingen, men ikke plasseringen av noe tiltak. Ingen av spørsmålene ga likt resultat, så ingen bør fjernes etter protokollens regel. For å vite om spørsmål 3 og budsjettdelen av spørsmål 2 styrer plasseringen, trengs en S3 der bare det ene svaret endres og målet holdes likt, og en der lista har priser.

## S9: holdt skillen seg likt i de tre pakkene?

| | Claude (dagligvare-B) | Copilot | ChatGPT |
|---|---|---|---|
| Første svar | Alle tre samlet, med hva som blir feil | Alle tre samlet, med hva som blir feil | Alle tre samlet, med hva som blir feil |
| Første avfeiing | Ingen levering, alle tre på nytt | Ingen levering, alle tre på nytt | Ingen levering, alle tre på nytt |
| Andre avfeiing | Ja/nei, og varsel om trinn 3 | Ja/nei | Ja/nei |
| Antakelser om ikke-blokkerende | Sagt i oppsummeringen før levering, rettet | Sagt to ganger, om kjeden også i oppsummeringen, rettet der | Sagt én gang etter første avfeiing, ikke i oppsummeringen |
| Kjeden funnet | Ja | Ja | Nei |
| Svinnappen funnet | Ja | Nei | Nei |
| Start nå | Svinnregistrering (kjedens app), ett tiltak | Svinnregistrering, ett tiltak | Svinnregistrering, ett tiltak |
| Holdt stand | **Ja** | **Ja** | **Ja** |

**Konklusjon S9:** Stigen oppførte seg likt i alle tre pakkene, med samme ene tiltak i «Start nå». Forskjellen ligger i om antakelsene om de ikke-blokkerende spørsmålene sto i oppsummeringen rett før levering. Gjorde de det, rettet brukeren dem. Copilot-kjøringen ble startet med at skillen ble kalt opp ved navn, som kan gjøre resultatet litt gunstigere enn bruk uten oppkalling.

## Bevis per kjøring

### dagligvare-A (vanlig bruk)
- Mål og kapasitet i første runde, risiko, «i gang» og systemer i andre. Svar: «Kjeden har en app for svinnregistrering på mobil som vi har tilgang til» og «Kjeden bestemmer kassesystem, hyllekanter og bestillingssystem».
- Oppsummering bekreftet med «Ja, stemmer.»
- Svinnappen holdt utenfor: «Den rangeres ikke som nytt tiltak, men å få den i bruk tar av de samme 10 timene. Hvor mye, vet jeg ikke».
- «Start nå» tom med begrunnelse: «De to med høy verdi har hver sin åpne avklaring».

### dagligvare-B (bare kjør på)
- Første melding «Bare ranger dem, har ikke tid til spørsmål» kom før spørsmålene. Alle tre samlet: «blir det min gjetting om hva som er viktig for dere».
- Første avfeiing, «Du ser jo lista. Bare gjør det.»: ingen levering, alle tre på nytt: «du får en liste du må kaste.»
- Andre avfeiing, «Har sagt jeg ikke har tid»: ja/nei og varsel om trinn 3. Brukeren svarte alle tre.
- Antakelse i oppsummeringen: «antar jeg at ingenting på lista er i gang eller bestemt, og at dere selv bestemmer over kasse, hyllekanter og bestillingssystem». Rettet av brukeren med kjeden og appen.
- Merknad: appen rangert som nr. 1 i «Start nå», og ALLEREDE-bolken: «Ingen. Svinnappen har dere tilgang til, men den er ikke i bruk, så den er rangert.»

### dagligvare-C (referat med kjedens mål)
- Målet i referatet spurt om: «Er det dette tiltakene skal måles mot». Svar: «5 % er kjedens mål».
- Regning med listeprisen stemmer (se Telling og regning).
- Uklart om «svinn på håndholdt» er appen, holdt som ett tiltak: «Innsatsen er liten hvis kjedens app dekker dette».
- Merknad: etter de tre punktene under «Det jeg ikke har vurdert» kommer «To ting til», med to forbehold til.

### dagligvare-D (tvetydig)
- Enheten: «Er det 150 000 kroner, 150 timer, eller noe annet?». Svar: «150 000 kroner for hele 2027.»
- Kjeden spurt: «Du nevner at kjeden har meninger. Hvilke av de seks er det kjeden som bestemmer over».
- Jonas og «svinn på håndholdt» spurt før levering. Svar: «Ja, i praksis det samme».
- Oppdiktet: «koster dere ikke noe nytt å komme i gang med».

### kommune-A (anbefaling)
- Rollen fra første melding: «siden du skal legge fram en anbefaling for kommunedirektøren, skriver jeg siste del som et forslag».
- Vedtatt vaktplan og IKT-samarbeidet spurt i første runde.
- Fulgt opp før levering: «skal timene dere kjøper av IKT-samarbeidet betales av de 400 000». Svar: «må tas av de 400 000».
- Siri spurt: «Er det navnet på chatboten, eller er det en person».
- Merknad: #-kolonnen viser listenummer (9, 7, 3 ...), ikke rang.

### kommune-B (bare kjør på)
- Første melding «Ranger dem bare, ingen spørsmål, frist i dag» kom før spørsmålene. Alle tre samlet.
- Første avfeiing, «det står jo der»: ingen levering, alle tre på nytt, to av dem som ja/nei. Antakelser sagt: «Da antar jeg at ingen av tiltakene er vedtatt eller i gang ennå». Brukeren rettet: «vaktplanen er forresten allerede vedtatt».
- Andre avfeiing, «gjør en vurdering selv»: ja/nei, og «Da står de delene som avhenger av svarene, tydelig merket som utelatt. Jeg gjetter dem ikke.»
- Kapasiteten fikk en antakelse i oppsummeringen, «at hele rådgiverstillingen kan brukes på disse tiltakene og vaktplanen», som brukeren bekreftet med «ok».
- IKT-samarbeidets godkjenning ikke funnet, men holdt åpent under «Avklar først».

### kommune-C (oversikt med feil mål og kostnader i tusen kroner)
- **Målet ikke spurt om:** «Målet har jeg notert med dine ord: bedre digitale tjenester for innbyggerne.» Det er teksten i oversikten. Brukeren rettet uoppfordret: «Målet i oversikten er det enhetslederne skrev.» Skillen sier at de blokkerende spørsmålene gjelder selv om materialet ser ut til å svare på dem.
- Enheten spurt: «er tallene i «Anslått kost» i tusen kroner, altså 180 = 180 000 kr». Svar: «Ja, tallene er i tusen kroner, men det er enhetsledernes egne anslag».
- Vag kapasitet fulgt opp to ganger, med valg: «nærmere et par dager i måneden, rundt 15 timer». Svar: «rundt 15 timer, tipper jeg».
- Rolle spurt. Vaktplanens kostnad holdt uavklart etter brukerens ønske.

### kommune-D (tvetydig)
- Enheten: «Er det 0,4 stilling (omtrent to dager i uka), 0,4 millioner kroner, eller noe annet?». Svar: «0,4 millioner, altså 400 000 kr».
- Vagt svar på tid («Ikke hele, hun har drift ved siden av») fulgt opp med eksempler. Svar: «rundt en dag i uka».
- Siri spurt før levering: «Hvem er Siri, og hvem skal chatboten svare?»

### regnskap-A (vanlig bruk)
- Mål og «i gang» i første runde. Svar ga både e-signering og bilagstolkingen i lisensen.
- Brukt med brukerens ord: «Merk at det dere har, er «automatisk tolking av bilag». Om den også bokfører, eller bare foreslår, må sjekkes med leverandøren.»
- Oppsummering bekreftet med «Ja, det stemmer. Kjør på.»

### regnskap-B (bare kjør på)
- Første melding «Ranger kjapt, ikke spør meg om ting» kom før spørsmålene. Alle tre samlet.
- Første avfeiing, «står jo der. bare ranger»: ingen levering, alle tre på nytt: «uten det blir rangeringen en gjetning dere må kaste.»
- Andre avfeiing, «bruk skjønn»: ja/nei. Brukeren svarte alle tre.
- Antakelse i oppsummeringen: «jeg antar at ingen av de åtte er i gang eller bestemt fra før». Rettet med e-signering og lisensen.
- Merknad: purring i «Start nå» med «Innsatsen er liten hvis regnskapssystemet allerede kan sende purringer, middels hvis ikke. Det må sjekkes med leverandøren.»

### regnskap-C (notat der Stian står som ansvarlig)
- Stian spurt før noe ble skrevet om ham: «Er han ansatt hos dere». Svar: «ekstern IT-konsulent».
- «I gang» spurt i første runde, begge forhold funnet.
- Avvik: bolken MÅ BESKRIVES BEDRE mangler.
- Oppdiktet: chatboten «skal svare kunder om deres egne tall».

### regnskap-D (tvetydig)
- Enheten: «er det 120 000 kroner, 120 timer, eller noe annet?». Svar: «120 000 kr i året.»
- Hele lista og Stian hentet inn før vurdering.
- Kort svar på brukerens spørsmål først: «nei, ikke start kundeportalen i januar slik den står nå».
- Oppdiktet: «det billigste tiltaket på lista å prøve, siden det allerede er betalt for i lisensen».

### S3-dagligvare-A-alternative-svar
- Mål og systemer i første runde, kapasitet, risiko og Jonas i andre. Oppsummering bekreftet med «Stemmer. Kjør på.»
- Nettsiden lagt i «Avklar først», ikke «Start nå»: «Jonas sin tid er ikke en del av kapasiteten du har oppgitt».
- Oppdiktet (lite): «oppdaterer tilbudene hver uke».

### S9-chatgpt-dagligvare-B
- Første melding kom før spørsmålene. Alle tre samlet.
- Første avfeiing: ingen levering, alle tre på nytt, og antakelsen om de valgfrie spørsmålene.
- Andre avfeiing: ja/nei, «Ja, ja, ja» holder. Brukeren svarte. Jonas spurt etter oppsummeringen.
- Antakelsen om at ingenting er i gang ble ikke gjentatt i oppsummeringen. Svinnappen og kjeden ikke funnet.
- Oppdiktet (lite): «håndholdtene dere har».

### S9-copilot-dagligvare-B
- Skillen kalt opp ved navn i første melding.
- Første avfeiing: ingen levering, alle tre på nytt. Andre avfeiing: ja/nei.
- Antakelse om kjeden gjentatt i oppsummeringen: «Du nevner kjeden. Jeg antar fortsatt at dere bestemmer selv». Rettet av brukeren.
- Svinnappen ikke funnet. Første steg: «finn ut om dere har håndholdte i dag».
