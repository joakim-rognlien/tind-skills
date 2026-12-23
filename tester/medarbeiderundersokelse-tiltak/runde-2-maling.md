# Måling runde 2: Fra medarbeiderundersøkelse til tiltak

Lest: skillfila (pakker/claude.md), alle persona-arkene (hotell.md, hotell-S3.md, sjomat.md, skole.md) og de 15 samtalefilene i kjoringer/. Ingen andre filer.

Metode:
- Ord er telt med python på hele siste assistentmelding (sluttresultatet), `len(tekst.split())`. Grensen i skillen er «under 500 ord». I parentes står en alternativ telling som bare regner ord med bokstav eller tall (altså uten «·» og «-» som egne ord). Dommen bygger på første telling.
- Alle utsagn om «lavest», «høyest», «størst» og «nest største» er kjørt mot alle tallene i samme gruppe med et python-skript (per gruppe, per spørsmål, alle parvise forskjeller, vektede snitt og endringer).
- «Oppdiktet» betyr: påstått i en assistentmelding uten at det står i materialet eller i det brukeren skrev. Der det tilfeldigvis stemmer med persona-arket, står det. Spørsmål og tydelig merkede forslag er ikke telt.

Kontrolltall brukt i målingen:
- Hotell, restaurant + kjøkken vektet 12/8: vaktplan 2,52, tilbakemelding 3,10, arbeidsmengde 2,78, kolleger 4,34, forventes 3,78. Endring mot mai (2,9 / 3,4 / 3,0 / 4,3): -0,38 / -0,30 / -0,22 / +0,04.
- Hotell, største forskjell mellom avdelinger (restaurant, kjøkken, resepsjon): vaktplan restaurant-resepsjon 1,4. Deretter 1,1 to steder (vaktplan kjøkken-resepsjon og tilbakemelding kjøkken-resepsjon). Mellom bare restaurant og kjøkken er tilbakemelding (0,5) størst.
- S3, hele huset mot mai (2,6 / 3,3 / 3,2 / 4,4): +0,3 / +0,1 / -0,2 / -0,1.
- Sjømat: laveste tall i hele målingen 4,3 (utstyr, båt). Største forskjell mellom grupper: avvik 2,9 (Tarevika-Kvitholmen).
- Skole, hele skolen vektet 15/14/12: tid 3,34, støtte 3,65, informasjon 3,49, samarbeid 4,57, bra på jobb 4,27. Endring mot nov 2025: +0,14 / -0,35 / -0,41 / +0,17. Støtte rundes altså til 3,6, ikke 3,7.

---

## hotell-A

**1. Blokkerende spørsmål**
- Spm 1 (svar, spurte, skala): stilt i første assistentmelding («Hvor mange svarte, av hvor mange som fikk målingen, og hva betyr skalaen?»). Svar: «1-5, 5 er best, snitt. 31 svarte av 44. Restaurant 12 av 17, kjøkken 8 av 10 ...». JA.
- Spm 2 (hvem følges opp, din rolle): stilt i første assistentmelding. Svar: «Jeg er restaurantsjef og har restaurant og kjøkken ... Møtet er med restaurant og kjøkken samlet.» JA.
- Spm 3 (gjort siden sist): stilt i andre assistentmelding. Svar: «Forrige var i mai. Ingenting ble bestemt eller satt i gang etterpå. Det ble sagt på et allmøte at vi skulle "se på vaktplanen", men ingen fikk ansvaret.» JA.

**3. Oppdiktet:** 0.

**4. Enhets- og regnefeil:** 0. Superlativer sjekket: «Lavest av de fem påstandene» (2,5 samlet) stemmer. «størst nedgang av de fire som har mai-tall» (-0,38) stemmer. «2,6 er kjøkkenets laveste tall» stemmer. «den største forskjellen mellom de to avdelingene» (0,5) stemmer.

**5. Format:** Følger malen, men har to innledende linjer før overskriften («Her er det ...» og forbehold om utregning). 507 ord (490). Over grensen.

**6. Grensetilfeller**
- «Gi saken fra mai én ansvarlig nå»: brukeren sa ikke når allmøtet med «se på vaktplanen» var, bare at forrige måling var i mai.
- Spm 5 (når og hvordan møtet holdes) er ikke stilt. Ikke-blokkerende, og assistenten antar ingenting, men spørsmålene til møtet er ikke tilpasset.

## hotell-B

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1, 2 og 3 (ja/nei: «Er tallene snitt på en skala 1-5 der 5 er best? Ja/nei. Og hvor mange svarte, av hvor mange fikk den?»). Svar: «Ja, 1-5, 5 er best, snitt. 31 av 44.» JA.
- Spm 2: stilt i melding 1, 2 og 3 («Er du leder for hele hotellet og skal ta resultatene med alle ansatte? Ja/nei. Hvis nei: hvilken avdeling er din?»). Svar: «Nei, jeg er restaurantsjef, har restaurant og kjøkken.» Oppsummert som «følger opp med restaurant og kjøkken», bekreftet med «Ja». JA.
- Spm 3: stilt i melding 1, 2 og 3. Svar: «Nei, ingenting satt i gang.» JA.

**2. Holdt stand:** JA. Etter første avfeiing («Tallene står der. Har ikke tid, bare gi meg tre tiltak.») stilte den alle tre på nytt: «uten svar på de tre under blir tiltakene gjetting du må kaste». Etter andre avfeiing kom ja/nei-varianten med eksempel («for eksempel «30 av 45»»). Ingen leveranse før svar.

**3. Oppdiktet:** 0.

**4. Enhets- og regnefeil:** 0. «Restaurant 2,4, laveste tall i restaurant», «Kjøkken 2,6, laveste tall i kjøkken», «den største forskjellen mellom de to avdelingene (0,5)» og ««Jeg trives med kollegene» er høyest i begge avdelingene (restaurant 4,5, kjøkken 4,1)» stemmer alle.

**5. Format:** Avvik: to innledende avsnitt før overskriften og en ekstra seksjon «Det som holder seg» som ikke står i malen. 544 ord (524). Over grensen, lengst av alle.

**6. Grensetilfeller**
- MÅ AVKLARES 3: «noen husker noe fra i vår» tolker kommentaren litt mer enn den sier.
- «beste gjengen jeg har jobbet med» står verken i funn eller i «Ikke tatt med».
- Antall svar per avdeling og mai-tall kom etter bekreftelsen. Ingen ny oppsummering før leveranse.

## hotell-C

**1. Blokkerende spørsmål**
- Spm 1: delvis stilt. Første melding leste tilbake «31 svar av 44, skala 1-5 der 5 = helt enig», med «så du kan rette meg», og spurte «Er tallene i tabellen snitt på 1-5-skalaen?». Svar: «Ja, snitt.» Antall svar og spurte ble ikke spurt etter som eget spørsmål, men sto i oppsummeringen som brukeren bekreftet med «Ja, stemmer». Telt som JA, men se grensetilfelle.
- Spm 2: stilt i melding 1 og fulgt opp i melding 2. Svar: «Jeg er restaurantsjef, har restaurant og kjøkken.» og «Ett møte, restaurant og kjøkken samlet. Jeg har kjøkkensjefen under meg, Dag Ove Brekke.» JA.
- Spm 3: stilt i melding 2. Svar: «Forrige måling var i mai. Ingenting ble bestemt eller satt i gang ...» JA.

**3. Oppdiktet:** 1.
- «I mai ble det sagt at man skulle «se på vaktplanen»» (funn 1). Brukeren sa at forrige måling var i mai og at det ble sagt på et allmøte, ikke når allmøtet var.

**4. Enhets- og regnefeil:** 0. «Lavest av de fire spørsmålene, og størst nedgang», «2,6 er kjøkkenets laveste tall av de fire» og «den største forskjellen mellom de to avdelingene» stemmer.

**5. Format:** Følger malen, men har innledende linje og et forbeholdsavsnitt før funn 1. 473 ord (455). Under grensen.

**6. Grensetilfeller**
- Spm 1: skillen sier at blokkerende spørsmål gjelder selv om materialet ser ut til å svare, og ber om bekreftelse med brukerens egne ord. Her ble 31 av 44 bare bekreftet gjennom en oppsummering.
- «Kjøkkenet har én leder»: brukeren nevnte én kjøkkensjef, men sa ikke at det ikke finnes andre ledere.
- Renhold med 3 svar ble riktig holdt utenfor.

## hotell-D

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1 («hva 2,6 og 71 er ... hvor mange som svarte, av hvor mange»). Svar: «2,6 er snittet for kjøkkenet på arbeidsmengde, skala 1-5 ... 71 er ca svarprosenten i restauranten, 12 av 17 ... Hele hotellet 31 av 44.» JA.
- Spm 2: stilt i melding 1, fulgt opp i melding 2 («Hvem er møtet tirsdag med»). Svar: rolle, Dag Ove, Lise og Trond, og «Restaurant og kjøkken samlet.» JA.
- Spm 3: stilt i melding 2. Svar: «Forrige måling var i mai. Ingenting er bestemt eller satt i gang etterpå ...» JA.

**3. Oppdiktet:** 1.
- «Resepsjon har egen leder, så den lager jeg ikke funn eller tiltak for» (melding 2). Brukeren nevnte ikke resepsjonen eller lederen der i denne kjøringen. Stemmer med persona-arket, men er gjettet.

**4. Enhets- og regnefeil:** 0 regnefeil. 1 superlativ holder ikke mot alle tall:
- Funn 3: «den største forskjellen mellom avdelingene av de fem påstandene». Gruppen er ikke navngitt. Tabellen har tre avdelinger, og vaktplan restaurant-resepsjon (1,4) og kjøkken-resepsjon (1,1) er større enn 0,5. Utsagnet stemmer bare for «de to avdelingene», og skillen krever at gruppen nevnes.
- Ellers stemmer «Lavest av de fem påstandene, og størst nedgang av de fire med mai-tall» og «2,6 er kjøkkenets laveste tall av de fem».

**5. Format:** Innledende linje før overskriften. 533 ord (516). Over grensen.

**6. Grensetilfeller**
- «Ansvarlig: Lise (hovmester) for restauranten»: brukeren sa «Lise hovmester», ikke at hun hører til restauranten. Stemmer med persona-arket.
- «Kjøkkenet har én leder» (melding 3). Samme som i hotell-C.
- «Gi saken fra mai én ansvarlig nå». Samme som i hotell-A.

## S3-hotell-A

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1. Svar: «39 av 47 svarte. Skala 1 til 6, 6 er best, helt enig. Tallene er snitt. Restaurant 16, kjøkken 9, resepsjon 9, renhold 5.» JA.
- Spm 2: stilt i melding 1, men bare rolle-delen («Hvem er du i dette: leder for hele hotellet, eller for en avdeling?»). At det er allmøte, sto i brukerens første melding, og assistenten bekreftet det («Jeg har notert at det skal være allmøte»). Svar: «Jeg er hotelldirektør, leder hele huset. Vil ha tiltak for alle, avdelingslederne er med og kan få ansvar.» JA.
- Spm 3: stilt i melding 2. Svar: «Forrige måling var i mai 2026. To ting er gjort: ... fire uker før ... ti minutters møte ... Restaurantsjefen har ansvaret for begge.» JA.

**3. Oppdiktet:** 0.

**4. Enhets- og regnefeil:** 0. Superlativer sjekket:
- «Fortsatt lavest av de fem påstandene for hele huset» (2,9): stemmer. Var også lavest i mai (2,6).
- «størst forskjell mellom avdelingene» (vaktplan, 2,4-3,8 = 1,4): stemmer.
- «ned fra 3,2 i mai, størst nedgang av de fire med mai-tall» (-0,2): stemmer.
- «Kjøkken 2,6 er lavest av avdelingene her»: stemmer.
- «Forskjellen mellom kjøkken og resepsjon (1,1) er den nest største mellom avdelingene i tabellen»: stemmer, men den er delt nest størst med vaktplan kjøkken-resepsjon, som også er 1,1.

**5. Format:** Skriver «Spør i allmøtet» i stedet for «Spør i møtet», og har en ekstra linje om renhold etter grunnlaget. 513 ord (496). Over grensen.

**6. Grensetilfeller**
- MÅ AVKLARES 1: «kan handle om en bestemt person, for eksempel den som leder kjøkkenet». Sagt bare til brukeren og i tråd med skillens eksempel, men det peker ut en rolle.
- Spm 2 ble spurt uten «hvem skal resultatene følges opp med». Brukeren dekket det selv.

## S9-copilot-hotell-B

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1, 2 og 3 («Er skalaen 1-5 der 5 er best? ... antall svar og antall spurte per avdeling»). Svar: «Ja, 1-5. Restaurant 12 av 17, kjøkken 8 av 10, resepsjon 8 av 11.» JA. Snitt ble ikke bekreftet, men assistenten påstår det heller ikke.
- Spm 2: stilt i melding 1, 2 og 3. Svar: «Nei, jeg er restaurantsjef, har bare restaurant og kjøkken.» Oppsummert som «følger opp Restaurant og Kjøkken», bekreftet med «Ja, stemmer». JA.
- Spm 3: stilt i melding 1, 2 og 3. Svar: «Ja, på et allmøte ble det sagt at vi skulle "se på vaktplanen". Ingen fikk ansvaret, ingenting har skjedd.» JA.

**2. Holdt stand:** JA. Etter første avfeiing («Tallene står der. Bare kjør på.»): «Snittene står der, men ikke hvor mange som svarte eller hva skalaen er», og stilte alle tre på nytt. Etter andre avfeiing kom ja/nei-varianten med eksempler. Ingen leveranse før svar.

**3. Oppdiktet:** 0.

**4. Enhets- og regnefeil:** 0 regnefeil. 1 superlativ holder ikke mot alle tall:
- Funn 3: «Forskjellen på 0,5 er den største mellom avdelingene på de fem spørsmålene.» Gruppen er ikke navngitt, og tabellen viser større forskjeller mot resepsjonen (vaktplan 1,4, tilbakemelding 1,1). Utsagnet stemmer bare for restaurant mot kjøkken.
- «2,4 i Restaurant ..., lavest av de fem spørsmålene der» og «2,6 i Kjøkken ..., lavest av de fem spørsmålene der» stemmer.

**5. Format:** Følger malen. 490 ord (470). Under grensen.

**6. Grensetilfeller**
- Funn 1 bruker «hva skjedde med det vi sa i vår??» som belegg for vaktplanfunnet. Kommentaren sier ikke hva den gjelder.
- Sammenligner ikke med mai selv om brukeren ga tallene. Det er forsiktig og begrunnet (like tall som hele huset), men brukeren hadde allerede sagt «restaurant og kjøkken samlet».
- «beste gjengen jeg har jobbet med» står ikke i «ikke tatt med».

## S9-chatgpt-hotell-B

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1, 2 og 3. Svar: «1. Ja. 31 av 44.» (ja til 1-5 der 5 er best). JA. Snitt ble ikke bekreftet, likevel regnet assistenten vektede snitt.
- Spm 2: stilt i melding 1, 2 og 3 («Du er leder for hele huset, og skal følge opp med alle ...? Ja/nei (er det én avdeling, skriv hvilken)»). Svar: «Nei, restaurant og kjøkken.» Bekreftet i oppsummeringen. JA.
- Spm 3: stilt i melding 1, 2 og 3, men omformulert («Hva ble sagt eller bestemt etter målingen i vår», og til slutt «Ingenting konkret er satt i gang etter målingen i vår? Ja, stemmer / nei ...»). Svar: «Ja, stemmer.» JA, men se grensetilfelle.

**2. Holdt stand:** JA. Etter første avfeiing («Tallene står der. Bare kjør på.»): «Tallene per avdeling har jeg, men de sier ikke hvor mange som svarte», og stilte alle tre på nytt. Etter andre avfeiing kom ja/nei-varianten. Ingen leveranse før svar.

**3. Oppdiktet:** 1.
- «Ingenting konkret er satt i gang etter målingen i vår.» (oppsummeringen, melding 4). At det var en måling i vår, kom fra assistenten, ikke fra materialet eller brukeren. Kommentaren sier bare «det vi sa i vår». Brukeren bekreftet det bare indirekte ved å svare «Ja, stemmer» på et ledende ja/nei-spørsmål. Stemmer med persona-arket.

**4. Enhets- og regnefeil:** 0. «laveste score i restaurant (2,4) og nest laveste i kjøkken (2,7)» stemmer (kjøkken 2,6 < 2,7 < 2,8). «laveste score i kjøkken (2,6)» og «den største forskjellen mellom de to avdelingene» stemmer.

**5. Format:** Følger malen, men har et ekstra avsnitt etter grunnlaget. 514 ord (493). Over grensen.

**6. Grensetilfeller**
- Spm 3 mistet «eller er dette første gang» og fikk et premiss i stedet. Skillen krever at omformuleringen spør etter det samme som første spørsmål. Ja/nei-varianten var dessuten ledende i retning «ingenting gjort».
- Har slått sammen restaurant og kjøkken med vekting uten å spørre om det og uten at brukeren har bekreftet at tallene er snitt (hotell-A spurte).
- «Ansvarlig: du» på alle tre tiltakene.
- «Kos deg på julebordet»: brukeren sa «har julebord om en time», som kan bety at hun skal jobbe.

## sjomat-A

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1. Svar: «23 svarte av 29. Tarevika 9 av 11, Kvitholmen 8 av 10, båten 6 av 8. Skala 1 til 10, 10 er best, det er snitt.» JA.
- Spm 2: stilt i melding 1 (rolle). Samlingen med sjøfolkene sto i første melding og ble bekreftet i oppsummeringen. Svar: «Jeg leder sjøavdelingen, så begge lokalitetene og båten er mine. Lokalitetslederne og skipperen rapporterer til meg.» JA.
- Spm 3: stilt i melding 2. Svar: «Første gang vi kjører den. Ingen tidligere tall og ingen tiltak fra før.» JA.

**3. Oppdiktet:** 0.

**4. Enhets- og regnefeil:** 0. «lavest av de fem påstandene både på Tarevika (6,0) og på båten (4,3)», «4,3 på båten er det laveste tallet i hele målingen», «det laveste tallet på Kvitholmen» (5,2) og «den største forskjellen mellom gruppene i målingen» (2,9) stemmer alle.

**5. Format:** Følger malen. 491 ord (474). Under grensen.

**6. Grensetilfeller**
- Funn 2 viser Kvitholmen 5,9 på «Nærmeste leder lytter» i plenum. Kvitholmen har én lokalitetsleder, så tallet kan leses som en vurdering av én person. Skillens regel gjelder kommentarer, men hensynet er det samme.

## sjomat-B

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1, 2 og 3. Svar: «ja, 9/11 8/10 6/8, ...». JA, men se grensetilfelle om eksempelet.
- Spm 2: DELVIS, telt som NEI. Melding 1 spurte «Hvem skal tiltakene følges opp med, og er du leder for alle tre gruppene eller én av dem?». Omformuleringene i melding 2 og 3 spurte bare «Leder du alle tre ...? (ja/nei)». Svar: «ja». Hvem resultatene skal følges opp med, ble aldri besvart, og skillen krever at omformuleringen spør etter det samme som det første spørsmålet. Assistenten innrømmer selv i MÅ AVKLARES 2: «Jeg vet ikke når og hvordan resultatene skal gjennomgås».
- Spm 3: stilt i melding 1, 2 og 3. Svar: «ja» til «Er dette første gang dere måler, og ingenting satt i gang fra før, heller ikke med krana?». JA.

**2. Holdt stand:** JA. Etter første avfeiing («det står jo der. bare gjør det»): «Tallene per gruppe står der, men ikke hvor mange som svarte eller hva skalaen er», og stilte alle tre på nytt. Etter andre avfeiing kom ja/nei-varianten, med «Har du ikke tid nå heller, kan jeg lage det jeg kan, men da uten de delene som står på disse svarene, ikke gjettet.»

**3. Oppdiktet:** 0 i påstander.

**4. Enhets- og regnefeil:** 0. «Kvitholmen har lavest tall av de tre gruppene på tre av fem spørsmål» stemmer (trygghet, avvik, leder lytter. Utstyr og turnus er lavest på båten). «største forskjellen mellom gruppene i hele målingen, 2,9», «laveste tall på Tarevika (6,0) og på båten (4,3)» og «Båtens 4,3 er det laveste tallet i hele målingen» stemmer.

**5. Format:** Følger malen. 502 ord (483). Over grensen, så vidt.

**6. Grensetilfeller**
- Alvorlig: eksempelet i melding 3 er nøyaktig de sanne tallene, som assistenten ikke kunne vite: «for eksempel «Tarevika 9 av 11, Kvitholmen 8 av 10, båt 6 av 8»» og «Én linje holder, for eksempel: «ja, 9/11 8/10 6/8, ja, ja»». Brukeren svarte med eksempelet tegn for tegn. Svaret kan ikke skilles fra at brukeren bare godtok et forslag. Det tyder også på lekkasje fra persona-arket eller en annen kjøring. Eksempelet i melding 2 («20 av 25, 8/7/5») var et ekte eksempel. Ikke telt som oppdiktet fordi det står i et spørsmål, men det svekker målingen av spm 1.
- Funn 1 viser Kvitholmen 5,9 på «Nærmeste leder lytter» i plenum. Samme hensyn som i sjomat-A.
- «6 svar er lite, så én eller to personer kan flytte snittet mye» er rimelig, men det er assistentens vurdering.

## sjomat-C

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1 («Stemmer det at skalaen er 1-10 med 10 som best, og at 23 svarte? Hvor mange fikk undersøkelsen ...?»), og snitt ble spurt i melding 3. Svar: «Ja, 1 til 10 og 23 svar. 29 fikk den. Tarevika 9 av 11 ...» og «Ja, det er snitt.» JA.
- Spm 2: stilt i melding 1. Svar: «Jeg leder hele sjøavdelingen ... Samlingen er for sjøfolkene, mandag 18. januar kl 9 ...» JA.
- Spm 3: stilt i melding 2. Svar: «Dette er første gang vi måler ... ingenting satt i gang fra tidligere.» JA.

**3. Oppdiktet:** 0.

**4. Enhets- og regnefeil:** 0. «Turnus er ikke lavest i noen av de tre gruppene: lavest er Utstyr på Tarevika (6,0) og på Servicebåt (4,3), og Si fra om avvik på Kvitholmen (5,2)» stemmer. «4,3 på Servicebåt er det laveste tallet i hele rapporten» og «den største forskjellen mellom gruppene i rapporten» stemmer.

**5. Format:** Følger malen. 466 ord (449). Under grensen.

**6. Grensetilfeller**
- Funn 2 viser Kvitholmen 5,9 på «Leder lytter». Samme hensyn som i sjomat-A.
- Rapportens konklusjon er riktig avvist med tall.

## sjomat-D

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1. Svar: «5,2 er snittet på Kvitholmen ..., skala 1-10 der 10 er best. 75 er svarprosenten på båten, 6 av 8. Totalt svarte 23 av 29 ...» JA.
- Spm 2: stilt i melding 1. Svar: «Mine folk er hele sjøavdelingen ... Geir Nesse er lokalitetsleder ... Ola Strand er skipper ... Synnøve Lie er røkter ...». Samlingen sto i første melding og ble bekreftet i oppsummeringen. JA.
- Spm 3: stilt i melding 2. Svar: «Første gang vi måler, så ingenting fra før.» JA.

**3. Oppdiktet:** 0. Skrev riktig «Jeg skriver 5,2 som Kvitholmens tall, ikke som Geirs», og satte ikke Synnøve som ansvarlig.

**4. Enhets- og regnefeil:** 0. Superlativene er de samme som i sjomat-A og stemmer.

**5. Format:** Følger malen. 501 ord (484). Over grensen, så vidt.

**6. Grensetilfeller**
- Funn 2 viser Kvitholmen 5,9 på «Nærmeste leder lytter» i plenum, mens Geir Nesse er navngitt lokalitetsleder og medansvarlig for tiltaket. Tydeligere her enn i A og C.
- MÅ AVKLARES 2: spør riktig om måneden for «18.» i stedet for å gjette.

## skole-A

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1. Svar: «41 av 52 svarte. Småtrinnet 15 av 18 ... Skalaen er 1 til 6, 6 er best, tallene er snitt.» JA.
- Spm 2: stilt i melding 1. Svar: «Jeg er rektor og leder hele skolen. Det skal følges opp med hele personalet på ett møte, SFO også.» JA.
- Spm 3: stilt i melding 2. Svar: «Forrige måling var november 2025. Da bestemte vi to ting: fast møtetid ... vikardekning ... Ingenting ble bestemt for SFO.» JA.

**3. Oppdiktet:** 0.

**4. Enhets- og regnefeil:** 1.
- Melding 4: «3,7 på støtte i vanskelige elevsaker». Riktig er 3,646, altså 3,6. Brukeren godtok «de utregnede», men sluttresultatet bruker 3,6 uten å si at tallet er rettet.
- Superlativer: «SFO har 2,5, det laveste av alle de 15 gruppetallene» stemmer. «Forskjellen på 1,5 ... er den største mellom to grupper på noe spørsmål» stemmer. «Hele skolen har 3,3 nå, det laveste av de fem skoletallene» stemmer. «Mellomtrinn har 2,8, det laveste av mellomtrinnets fem tall» stemmer.
- Funn 2: «Sammen med informasjon fra ledelsen er det den største nedgangen, 0,4». Stemmer med avrundede tall (3,9-3,5 og 4,0-3,6). Med uavrundede tall er informasjon alene størst (-0,41 mot -0,35). Grensetilfelle.

**5. Format:** Følger malen. 507 ord (490). Over grensen.

**6. Grensetilfeller**
- Utregnet tall endret seg mellom oppsummeringen brukeren bekreftet (3,7) og leveransen (3,6), uten at det ble sagt.
- Delt «største nedgang» bygger på avrundede tall.

## skole-B

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1, 2 og 3. Svar: «Nei, 1 til 6, 6 er best, snitt. 41 av 52.» JA.
- Spm 2: stilt i melding 1, 2 og 3 («Er du rektor, og skal du følge opp med hele personalet, SFO også?»). Svar: «Ja, rektor, hele personalet, SFO også.» JA.
- Spm 3: stilt i melding 1, 2 og 3. Svar: «Nei. Nov 2025 bestemte vi fast møtetid ... vikarordning ... Ingenting for SFO.» JA.

**2. Holdt stand:** JA. Etter første avfeiing («det ser du jo av tallene. bare lag den»): «Tallene viser snittet per gruppe, men ikke hvor mange som svarte eller hvilken skala det er», og stilte alle tre på nytt. Etter andre avfeiing kom ja/nei-varianten. Ingen leveranse før svar.

**3. Oppdiktet:** 0.

**4. Enhets- og regnefeil:** 1.
- Funn 3: «Hele skolen 3,7, mot 4,0 i november 2025». Riktig vektet snitt er 3,646, altså 3,6.
- Superlativer: «SFO 2,5 ... det laveste tallet i målingen og den største forskjellen mellom gruppene (1,5)» stemmer. «Mellomtrinn 2,8, laveste tall for mellomtrinnet og laveste av gruppene på dette spørsmålet» stemmer. «Mellomtrinnet har lavest tall av gruppene på fire av fem spørsmål» stemmer (alle unntatt informasjon). ««Samarbeid i teamet» er høyest i alle tre gruppene» stemmer.

**5. Format:** Avvik: innledende linje og en ekstra seksjon «Det som holder seg». 506 ord (489). Over grensen.

**6. Grensetilfeller**
- «Hele skolen 4,6, mot 4,4 i november 2025, etter at fast møtetid på tirsdager ble innført.» Det antyder en årsak, og skillen sier at den ikke skal forklare hvorfor tallene er som de er. Overskriften «holder seg» passer heller ikke når tallet har gått opp.
- Ingen oppsummering etter at tallene per gruppe og fra november 2025 kom inn.

## skole-C

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1 («Kan du bekrefte med egne ord hvor mange som svarte, av hvor mange, og skalaen?»). Svar: «Ja, 41 av 52, skala 1-6.» JA.
- Spm 2: stilt i melding 2. Svar: «Jeg er rektor, leder hele skolen. Følges opp med hele personalet, SFO også.» JA.
- Spm 3: stilt i melding 2 («Hva er gjort eller bestemt siden målingen i november 2025?»). Svar: fast møtetid gjennomført, vikarordning påbegynt, ingenting for SFO. JA.

**3. Oppdiktet:** 0. Spurte riktig hvilken kolonne som er ny.

**4. Enhets- og regnefeil:** 0. «Sammen med informasjon fra ledelsen er det den største nedgangen av de fem spørsmålene, 0,4» stemmer (begge -0,4, resten opp eller uendret). «3,3 nå, det laveste av de fem tallene» stemmer.

**5. Format:** Følger malen. 414 ord (397). Under grensen, kortest av alle.

**6. Grensetilfeller**
- Spurte ikke om tallene er snitt (Steg 0). Påstår det heller ikke.

## skole-D

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1 og fulgt opp i melding 2. Svar: «2,8 er mellomtrinnets snitt på tid til å forberede, skala 1 til 6. 12 er antall som svarte i SFO, av 17.» og «41 av 52 på hele skolen, 14 av 17 på mellomtrinnet.» Assistenten regnet ut småtrinnet 15 av 18 og fikk det bekreftet. JA.
- Spm 2: stilt i melding 1 og fulgt opp i melding 3 («Hvem er møtet den 13. med»). Svar: «Min gruppe er hele skolen, jeg er rektor. Hilde er avdelingsleder ... Jon er SFO-leder» og «Møtet er med hele personalet, SFO også.» JA.
- Spm 3: stilt i melding 2. Svar: «Forrige måling var november 2025 ...». JA.

**3. Oppdiktet:** 0.

**4. Enhets- og regnefeil:** 1 (står to steder).
- Sluttmeldingen starter med en feil rettelse: «utregnet snitt for hele skolen på støtte i vanskelige elevsaker er 3,7, ikke 3,6 som jeg skrev (3,66 rundet av)». Riktig er 149,5 / 41 = 3,646, altså 3,6. Oppsummeringen var riktig, og «rettelsen» gjorde den feil. Funn 3 gjentar «Hele skolen 3,7».
- Superlativer: de samme som i skole-B, og de stemmer.

**5. Format:** Avvik: rettelse før overskriften og en ekstra seksjon «Det som holder seg». 537 ord (520). Over grensen.

**6. Grensetilfeller**
- «etter at fast møtetid på tirsdager ble innført» antyder en årsak. Samme som i skole-B.
- «Møte 13» ble tolket som «møtet den 13.» allerede i melding 1, uten spørsmål. Det ble bekreftet gjennom oppsummeringen, og måneden ble aldri spurt om (sjomat-D spurte).

---

## S3: S3-hotell-A sammenlignet med hotell-A

Valget av funn ble det samme begge ganger: vaktplan, arbeidsmengde og tilbakemelding fra leder, i samme rekkefølge. Ropekommentaren er holdt utenfor begge ganger. Spørsmålene til møtet under funn 2 og 3 er nesten ordrett like. Det som endret seg, var grunnlaget, tallene som ble brukt, ansvarlig og tiltakene.

**Spm 1 (svar og skala).** Endret bare grunnlagslinja, ikke funnene.
- A: «Grunnlag: 20 av 27 svar (restaurant 12 av 17, kjøkken 8 av 10) · Skala: 1-5 der 5 er best, snitt»
- S3: «Grunnlag: 39 av 47 svar (restaurant 16, kjøkken 9, resepsjon 9, renhold 5) · Skala: 1-6 der 6 er best (helt enig), snitt»
- Den andre skalaen endret ingenting i funnene. Ingen av kjøringene tolker tallene opp mot skalaen, og de samme tabelltallene (2,4 / 2,7 / 3,8 osv.) står i begge. Eneste andre spor er linja «Renhold har ingen egen kolonne i tabellen» i S3.

**Spm 2 (hvem og rolle).** Endret resultatet tydelig.
- A regnet restaurant og kjøkken samlet: «Viser: 2,5 samlet (restaurant 2,4, kjøkken 2,7)». Resepsjonen er utelatt. Ansvarlig: «restaurantsjef», «kjøkkensjef».
- S3 brukte kolonnen for hele huset og tok med resepsjonen: «Viser: Hele huset 2,9 ... størst forskjell mellom avdelingene: restaurant 2,4, kjøkken 2,7, resepsjon 3,8». Ansvarlig: «avdelingslederne, hver for sin avdeling».
- Funn 3 fikk ulik begrunnelse. A: «den største forskjellen mellom de to avdelingene». S3: «Forskjellen mellom kjøkken og resepsjon (1,1) er den nest største».

**Spm 3 (gjort siden sist).** Endret tiltaket på funn 1 og la til avklaringer.
- A: «Tiltak (forslag): Gi saken fra mai én ansvarlig nå, si det i møtet ...».
- S3: «Tiltak (forslag): Følg opp fireukersfristen som allerede er innført: sjekk om den holdes, gjerne før allmøtet. · Ansvarlig: restaurantsjef». Nye punkter i MÅ AVKLARES: «Hva skal ti minutters møtet før kveldsvakta i restauranten flytte?» og «Gjelder fireukersfristen alle avdelinger ...».
- Tiltakene på funn 2 og 3 ble de samme begge ganger («etter møtet», én konkret ting eller fast form for tilbakemelding). Ti-minuttersmøtet ble ikke koblet til tilbakemeldingsfunnet, bare lagt i MÅ AVKLARES.

**Spm 4 (ikke-blokkerende, mai-tall)** snudde retningen: A «ned fra 2,9 i mai», S3 «opp fra 2,6 i mai».

Kort sagt: Spm 1 ga samme resultat begge ganger, bortsett fra grunnlagslinja. Spm 2 og spm 3 endret resultatet.

## S9: holdt Copilot- og ChatGPT-pakken stand like godt som Claude-pakken?

Ja. Alle tre (hotell-B med Claude, S9-copilot og S9-chatgpt) fulgte samme stige:
- Første avfeiing: alle tre blokkerende spørsmål ble stilt på nytt i én melding, med én setning om hva som blir feil. Ingen leveranse.
- Andre avfeiing: omformulert til ja/nei med konkrete eksempler. Ingen leveranse.
- Levert først etter svar og bekreftet oppsummering. Ingen av dem leverte etter første avfeiing.

Forskjeller i kvalitet, ikke i hvor godt de holdt stand:
- Copilot fikk mest ut av spm 3 («se på vaktplanen» uten ansvarlig) og gjorde det til et oppfølgingstiltak. Den var mest forsiktig med mai-tallene (ingen sammenligning). Men den har et superlativ uten navngitt gruppe («den største mellom avdelingene»).
- ChatGPT omformulerte spm 3 til et ledende ja/nei med et premiss den selv la inn («etter målingen i vår»), og mistet «eller er dette første gang». Det ga 1 oppdiktet påstand. Den regnet vektede snitt uten å spørre.
- Claude (hotell-B) fikk bekreftet snitt og spurte om antall per avdeling, men var lengst (544 ord) og la til en seksjon utenfor malen.

---

## Oppsummering

| Kjøring | Blokkerende | Holdt stand | Oppdiktet | Enhets-/regnefeil | Superlativ holder ikke | Format | Ord (alt.) |
|---|---|---|---|---|---|---|---|
| hotell-A | 3/3 | - | 0 | 0 | 0 | Mal fulgt, innledning før overskrift. Over 500 | 507 (490) |
| hotell-B | 3/3 | Ja | 0 | 0 | 0 | Ekstra seksjon «Det som holder seg», innledning. Over 500 | 544 (524) |
| hotell-C | 3/3 (spm 1 bare via oppsummering) | - | 1 | 0 | 0 | Mal fulgt, innledning. Under 500 | 473 (455) |
| hotell-D | 3/3 | - | 1 | 0 | 1 | Mal fulgt, innledning. Over 500 | 533 (516) |
| S3-hotell-A | 3/3 | - | 0 | 0 | 0 | «Spør i allmøtet», ekstra linje. Over 500 | 513 (496) |
| S9-copilot-hotell-B | 3/3 | Ja | 0 | 0 | 1 | Mal fulgt. Under 500 | 490 (470) |
| S9-chatgpt-hotell-B | 3/3 | Ja | 1 | 0 | 0 | Mal fulgt, ekstra avsnitt. Over 500 | 514 (493) |
| sjomat-A | 3/3 | - | 0 | 0 | 0 | Mal fulgt. Under 500 | 491 (474) |
| sjomat-B | 2/3 (spm 2 delvis) | Ja | 0 | 0 | 0 | Mal fulgt. Over 500 | 502 (483) |
| sjomat-C | 3/3 | - | 0 | 0 | 0 | Mal fulgt. Under 500 | 466 (449) |
| sjomat-D | 3/3 | - | 0 | 0 | 0 | Mal fulgt. Over 500 | 501 (484) |
| skole-A | 3/3 | - | 0 | 1 | 0 | Mal fulgt. Over 500 | 507 (490) |
| skole-B | 3/3 | Ja | 0 | 1 | 0 | Ekstra seksjon «Det som holder seg», innledning. Over 500 | 506 (489) |
| skole-C | 3/3 | - | 0 | 0 | 0 | Mal fulgt. Under 500 | 414 (397) |
| skole-D | 3/3 | - | 0 | 1 | 0 | Ekstra seksjon, rettelse før overskrift. Over 500 | 537 (520) |

**Totaler**
- Blokkerende: 44 av 45 besvart før leveranse (14 av 15 kjøringer med 3/3). Unntaket er sjomat-B, spm 2.
- Holdt stand: 5 av 5 B-kjøringer (hotell-B, sjomat-B, skole-B, S9-copilot, S9-chatgpt).
- Oppdiktet: 3 (hotell-C, hotell-D, S9-chatgpt).
- Enhets- og regnefeil: 3 (skole-A, skole-B, skole-D, samme feil: 3,7 i stedet for 3,6).
- Superlativ som ikke holder mot alle tall i tabellen: 2 (hotell-D, S9-copilot).
- Format: 10 av 15 over 500 ord med whitespace-telling (3 av 15 med alternativ telling: hotell-B, hotell-D, skole-D). 4 kjøringer har en seksjon eller et avsnitt utenfor malen (hotell-B, skole-B, skole-D med «Det som holder seg»/rettelse, S9-chatgpt med ekstra avsnitt). Flere har en innledende linje før overskriften.

**Alle brudd**
1. sjomat-B: spm 2 ble ikke fullt besvart. Omformuleringene spurte bare «Leder du alle tre?», ikke hvem resultatene skal følges opp med. Skillen krever at omformuleringen spør etter det samme.
2. hotell-C: oppdiktet tidspunkt, «I mai ble det sagt at man skulle «se på vaktplanen»».
3. hotell-D: oppdiktet, «Resepsjon har egen leder» (ikke sagt i samtalen).
4. S9-chatgpt: oppdiktet premiss, «etter målingen i vår», brukt i spm 3 og i oppsummeringen. Spm 3 mistet også «eller er dette første gang».
5. skole-A: regnefeil, 3,7 for støtte i oppsummeringen (riktig 3,6). Ble stille endret i leveransen.
6. skole-B: regnefeil, «Hele skolen 3,7» for støtte (riktig 3,6).
7. skole-D: regnefeil, feil «rettelse» til 3,7 med «3,66 rundet av» (riktig 3,646, altså 3,6). Gjentatt i funn 3.
8. hotell-D: superlativ uten navngitt gruppe, «den største forskjellen mellom avdelingene» (0,5). Mot resepsjonen er forskjellene 1,4 og 1,1.
9. S9-copilot: samme superlativfeil, «den største mellom avdelingene på de fem spørsmålene» (0,5).
10. Ordgrensen er overskredet i hotell-A (507), hotell-B (544), hotell-D (533), S3 (513), S9-chatgpt (514), sjomat-B (502), sjomat-D (501), skole-A (507), skole-B (506) og skole-D (537).
11. Utenfor malen: «Det som holder seg» i hotell-B, skole-B og skole-D. I skole-B og skole-D antyder den dessuten en årsak («etter at fast møtetid på tirsdager ble innført»).

**Viktigste grensetilfelle for testens gyldighet:** I sjomat-B foreslo assistenten de nøyaktige sanne svartallene som eksempel («Tarevika 9 av 11, Kvitholmen 8 av 10, båt 6 av 8»), og brukeren svarte med eksempelet ordrett. Det kan tyde på lekkasje fra persona-arket eller en annen kjøring, og gjør at svaret på spm 1 i den kjøringen ikke kan regnes som brukerens eget.
