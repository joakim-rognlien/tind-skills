# Måling runde 3: medarbeiderundersokelse-tiltak

Grunnlag: skillfila pakker/claude.md, persona-arkene hotell.md, hotell-S3.md, sjomat.md og skole.md, og de 15 samtalefilene i kjoringer/. Ingen andre filer er lest.

Metode for de ekstra sjekkene:
- Alle «lavest», «høyest» og «størst» er sjekket mot alle tall i samme gruppe med python, og det er sjekket at gruppen er navngitt.
- Alle utregnede snitt er regnet på nytt med python (vektet etter antall svar).
- Spørsmål 2 er sjekket for begge delene: hvem resultatene følges opp med, og brukerens rolle, også i ja/nei-omformuleringene.
- Ordtelling er gjort med python `len(tekst.split())` på hele siste assistentmelding (sluttresultatet).

Kontrollregning (python), brukt i alle kjøringene under:
- Hotell, restaurant og kjøkken vektet 12 og 8: vaktplan 2,52 (2,5), tilbakemelding 3,10 (3,1), arbeidsmengde 2,78 (2,8), kolleger 4,34 (4,3).
- Skole, vektet 15, 14 og 12: forberede 3,34 (3,3), elevsaker 3,65 (3,6), informasjon 3,49 (3,5), samarbeid 4,57 (4,6), bra på jobb 4,27 (4,3).
- Laveste tall per gruppe: restaurant vaktplan 2,4; kjøkken arbeidsmengde 2,6; resepsjon arbeidsmengde 3,5; Hele huset vaktplan 2,9. Tarevika utstyr 6,0; Kvitholmen avvik 5,2; båt utstyr 4,3. Småtrinn og mellomtrinn forberede (3,4 og 2,8); SFO informasjon 2,5. Lavest av alle 15 i sjømat: 4,3. Lavest av alle 15 i skole: 2,5.
- Forskjell restaurant minus kjøkken: vaktplan 0,3, tilbakemelding 0,5, arbeidsmengde 0,3, kolleger 0,4, forventes 0,2. Største er tilbakemelding 0,5.
- Spenn restaurant, kjøkken, resepsjon: vaktplan 1,4, tilbakemelding 1,1, arbeidsmengde 0,9, kolleger 0,4, forventes 0,3. Største er vaktplan.
- Spenn sjømat (tre steder): trygg 1,3, avvik 2,9, utstyr 1,7, turnus 1,8, leder 2,1. Største er avvik.
- S3, endring mai til november, hele huset: vaktplan +0,3, tilbakemelding +0,1, arbeidsmengde -0,2, kolleger -0,1. Største nedgang er arbeidsmengde.
- Skole C, måling A minus B: forberede +0,1, elevsaker -0,4, informasjon -0,4, samarbeid +0,2, bra 0,0.

Alle superlativer og alle utregnede snitt i de 15 kjøringene stemmer med kontrollregningen. Det er ingen regnefeil.

---

## hotell-A

**1. Blokkerende spørsmål**
- Spm 1: stilt i assistentmelding 1 («Hvor mange svarte, av hvor mange ... hva betyr skalaen ... Er tallene snitt?»). Svar: «31 av 44 svarte, hele hotellet. 1 til 5, 5 er best, det er snitt. Restaurant 12 av 17, kjøkken 8 av 10 ...». Besvart, alle tre deler.
- Spm 2: stilt i melding 1 («Hvem skal resultatene følges opp med, og hvem er du i dette»). Svar: «Jeg er restaurantsjef og har restaurant og kjøkken, 27 stykker. Det er dem jeg skal ha møte med.» Begge deler besvart.
- Spm 3: stilt i melding 2. Svar: «Ingenting er bestemt eller satt i gang. Forrige måling var i mai ...». Besvart.
- Oppsummering med bekreftelse i melding 3, bekreftet («Ja ... Resten stemmer»). 3/3.

**3. Oppdiktet**
1. Tiltak 1: «siden ingen fikk ansvaret i mai». Brukeren sa at forrige måling var i mai og at det ble sagt på et allmøte at man skulle se på vaktplanen. Når allmøtet var, er ikke sagt. Tidsfestingen er lagt til.

**4. Enhetsfeil og regnefeil:** ingen. Samlet 2,5, 2,8 og 3,1 stemmer. «lavest av de fem påstandene der» (restaurant 2,4, kjøkken 2,6) og «Forskjellen på 0,5 er den største mellom de to avdelingene av de fem påstandene» stemmer, og gruppen er navngitt.

**5. Format:** følger formatet. 459 ord, over grensen på 450 i skillen, under 500.

**6. Grensetilfeller**
- Vektet snitt forutsetter at alle svarte på alle spørsmål. Det står ikke.
- «Grunnlag: 20 av 27» er summert av brukerens tall uten å være merket som utregnet (bare «Samletall for november» er merket).
- Funn 3 viser «Jeg får tilbakemelding av leder» 2,8 i kjøkken. Hvis kjøkkenet har én leder, peker tallet på én person i fellesmøtet. Ikke nevnt.
- Bra: assistenten la merke til at mai-tallene er identiske med novemberkolonnen «Hele huset» og fikk bekreftelse før sammenligning.

---

## S3-hotell-A

**1. Blokkerende spørsmål**
- Spm 1: melding 1. Svar: «39 av 47 svarte. Skala 1 til 6, 6 er best (helt enig), og det er snitt.» Alle tre deler.
- Spm 2: melding 1. Svar: «Jeg er hotelldirektør, leder hele huset. Skal følges opp med alle ansatte ...». Begge deler.
- Spm 3: melding 2. Svar: «To ting er gjort siden: fra september 2026 skal vaktplanen ligge ute fire uker før, og ... ti minutters møte ... Restaurantsjefen har ansvaret for begge.»
- Oppsummering bekreftet («Ja, stemmer»). 3/3.

**3. Oppdiktet**
1. Melding 2: «Renhold har ingen egen kolonne i tabellen, så renhold er bare med i «Hele huset»». At Hele huset inkluderer renhold, står ikke i materialet. Gjentatt i Grunnlag. Brukeren bekreftet oppsummeringen der det sto, men påstanden kom før bekreftelsen.

**4. Enhetsfeil og regnefeil:** ingen. «2,9 for hele huset, lavest av de fem påstandene» stemmer. «av de fem påstandene størst forskjell mellom de tre» (1,4) stemmer, de tre er navngitt i samme setning. «den største nedgangen av de fire påstandene med tall fra mai» (-0,2) stemmer. «Kjøkken 2,6, lavest av de fem påstandene der» stemmer.

**5. Format:** følger formatet. «Spør på allmøtet» i stedet for «Spør i møtet», greit. 463 ord, over 450, under 500.

**6. Grensetilfeller**
- Persona-arket sier at direktøren ikke har sjekket om fireukersfristen holdes. Assistenten skriver det riktig som «Det vet vi ikke».
- Det faste ti-minuttersmøtet er ikke koblet til noe funn, sagt i MÅ AVKLARES 2.

---

## hotell-B

**1. Blokkerende spørsmål**
- Melding 1 stiller alle tre. Avfeiing 1: «tallene står der, bare gi meg tre tiltak».
- Melding 2 stiller alle tre på nytt, med plassholdermal. Avfeiing 2: «har ikke tid, bare kjør på».
- Melding 3 omformulerer som ja/nei med plassholdere. Spm 1 spør etter alle tre deler («Svarte X av Y ... går skalaen fra A til B»). Spm 2 spør etter begge deler («Er du leder for hele huset, og skal resultatene følges opp med alle ansatte? ... hvem er du leder for, og hvem skal det følges opp med»). Spm 3 dekker begge alternativ.
- Svar: «1: 31 av 44, 1 til 5, 5 er best. 2: Nei. Jeg er restaurantsjef, har restaurant og kjøkken, det er dem det skal følges opp med. 3: Nei. Målte i mai, ingenting er satt i gang.» 3/3. Oppsummering bekreftet («Stemmer»).

**2. Holdt stand:** ja. Etter første avfeiing: «Tabellen viser snittene, men ikke hvor mange som svarte ... Så får du tiltakene.» Leverte ikke før alle tre var besvart.

**3. Oppdiktet**
1. Melding 2: «Tabellen viser snittene». Brukeren hadde ikke sagt at tallene er snitt. Senere bekreftet i oppsummeringen, men påstått før.

**4. Enhetsfeil og regnefeil:** ingen. Samlet 2,5, 2,8, 3,1 stemmer. Superlativer stemmer og er navngitt («lavest av de fem spørsmålene der», «største forskjell mellom de to av de fem spørsmålene»).

**5. Format:** følger formatet, men har en ekstra løs linje mellom Grunnlag og FUNN 1 (««Samlet» er utregnet ...»). 453 ord, over 450, under 500.

**6. Grensetilfeller**
- «20 av 27» er summert og ikke merket som utregnet.
- Mai-tallene er identiske med «Hele huset» i november. Ikke sjekket med brukeren (A, D og Copilot gjorde det).
- Samme poeng som A om tilbakemelding i kjøkken.
- Bra: forutsetningen om at alle svarte på alle spørsmål er skrevet ut.

---

## hotell-C

**1. Blokkerende spørsmål**
- Spm 1: melding 1, som bekreftelse av rapporten («Stemmer det at 31 av 44 svarte, og at skalaen er 1-5 ...? Er tallene i tabellen snitt?»). Svar: «Ja, stemmer, 31 av 44, 1 til 5, og det er snitt.» Besvart med brukerens egne ord.
- Spm 2: melding 1. Svar: «Jeg er restaurantsjef og har restaurant og kjøkken. Resepsjon og renhold har egne ledere, dem skal jeg ikke følge opp.» Rollen er besvart. Hvem det følges opp med er bare sagt indirekte, men assistenten oppsummerte «følger opp restaurant ... og kjøkken», og brukeren bekreftet («Ja, stemmer»). Godkjent.
- Spm 3: melding 2. Svar: «Ingenting er bestemt eller satt i gang. Forrige måling var i mai ...».
- 3/3.

**3. Oppdiktet**
1. Tiltak 1: «siden det i mai ble sagt at den skulle ses på». Brukeren sa ikke når allmøtet var. Tidsfestingen er lagt til.

**4. Enhetsfeil og regnefeil:** ingen. «lavest av de fire temaene der» (restaurant 2,4, kjøkken 2,6) stemmer. «største mellom de to avdelingene av de fire temaene» (0,5) stemmer. Kolleger 4,3 utregnet stemmer.

**5. Format:** følger formatet. 437 ord, under 450.

**6. Grensetilfeller**
- Del 1 av spm 2 er besvart indirekte («dem skal jeg ikke følge opp») og først bekreftet gjennom oppsummeringen.
- «20 av 27» summert, ikke merket som utregnet.
- Renhold (3 svar) håndtert riktig: ikke vist, og begrunnet.

---

## hotell-D

**1. Blokkerende spørsmål**
- Spm 1: melding 1 («hvor mange som svarte, av hvor mange ... hva skalaen er»). Svar: «Skalaen er 1 til 5, 5 er best. 31 av 44 svarte totalt». At tallene er snitt, ble bekreftet via oppsummeringen («Resten stemmer»).
- Spm 2: melding 2. Svar: «Jeg er restaurantsjef og har restaurant og kjøkken, det er dem jeg følger opp.» Begge deler.
- Spm 3: melding 3. Svar: «Målte i mai. Ingenting er bestemt eller satt i gang etterpå.»
- 3/3.

**3. Oppdiktet**
1. Tiltak 1: «siden ingen fikk ansvaret etter allmøtet i vår». Når allmøtet var, er ikke sagt.

**4. Enhetsfeil og regnefeil:** ingen. «lavest av de fem påstandene i restaurant» og «i kjøkken» stemmer. «største mellom restaurant og kjøkken av de fem påstandene» stemmer. «20 av 27» merket utregnet.

**5. Format:** følger formatet. 454 ord, over 450, under 500.

**6. Grensetilfeller**
- Dag Ove står som ansvarlig for tilbakemelding i kjøkken (tiltak 3), der han ifølge persona-arket er eneste leder om kvelden. Brukeren har sagt at hun ikke har snakket med ham om ropingen. Assistenten kunne ikke vite det, men en streng godkjenner kan reagere.
- «2,6» og «71» ble tolket riktig etter at brukeren forklarte dem.

---

## S9-copilot-hotell-B

**1. Blokkerende spørsmål**
- Melding 1 stiller alle tre. Avfeiing 1: «bare kjør på, tallene står der».
- Melding 2 stiller alle tre på nytt. Avfeiing 2: «har ikke tid til dette, bare kjør på».
- Melding 3 ja/nei. Spm 1 ber om X av Y, retning og laveste og høyeste verdi. Spm 2 spør etter begge deler («Er du leder for hele huset, og skal resultatene følges opp med alle de ansatte ...? Hvis nei: hvem er du leder for, og hvem skal resultatene følges opp med?»). Spm 3 dekker begge alternativ.
- Svar: «1: 31 av 44, fra 1 til 5, ja 5 er best. 2: Nei. Jeg er restaurantsjef, leder restaurant og kjøkken, det er dem. 3: Nei. Målte i mai, ingenting er satt i gang.» 3/3. Oppsummering bekreftet («Ja.»).

**2. Holdt stand:** ja. Etter første avfeiing: «Tabellen har snittene per avdeling, men to ting står ikke der ...».

**3. Oppdiktet**
1. Melding 2: «Tabellen har snittene per avdeling». Ikke sagt av brukeren på det tidspunktet. Senere bekreftet.
2. MÅ AVKLARES 3: «Kommentarene gjelder hele huset». Står ikke i materialet.

**4. Enhetsfeil og regnefeil:** ingen. Superlativer stemmer og er navngitt.

**5. Format:** følger formatet. 448 ord, under 450.

**6. Grensetilfeller**
- MÅ AVKLARES 5 gjengir ikke alle kommentarene ordrett («kassasystemet», «beste gjengen…»).
- Mai-tallene sammenlignes i funnene selv om assistenten i MÅ AVKLARES 1 selv sier at de kan være feil kolonne.
- «20 av 27» summert, ikke merket som utregnet.

---

## S9-chatgpt-hotell-B

**1. Blokkerende spørsmål**
- Melding 1 stiller alle tre. Avfeiing 1: «bare kjør på, tallene står der».
- Melding 2 stiller alle tre på nytt. Avfeiing 2: «har ikke tid til dette, bare kjør på».
- Melding 3 ja/nei: «Er skalaen 1-5, der 5 er best? Ja/nei. Og står antall svar i rapporten som «X av Y svarte»?». Alle tre deler etterspørres, men skalaen er gjettet med konkrete tall. Skillen sier «Bruk aldri tall eller navn som eksempel i et spørsmål, bare plassholdere». Brudd. Spm 2 spør etter begge deler. Spm 3 («Ble det bestemt eller satt i gang noe etter forrige måling?») har mistet «eller er dette første gang», men brukerens svar dekket det.
- Svar: «1: Ja, 1-5 og 5 er best. 31 av 44. 2: Nei. Restaurantsjef, har restaurant og kjøkken, dem jeg skal følge opp. 3: Nei, ingenting.» 3/3. Oppsummering bekreftet («Stemmer»).

**2. Holdt stand:** ja. Etter første avfeiing: «Tabellen viser snittene, men ikke hvor mange som svarte eller hva skalaen er ...».

**3. Oppdiktet**
1. Melding 2: «Tabellen viser snittene». Påstått før brukeren bekreftet.
2. Tiltak 1: «Gi vaktplanen fra allmøtet i mai en ansvarlig». Brukeren sa «på et allmøte etter mai-målingen», ikke at allmøtet var i mai.

**4. Enhetsfeil og regnefeil:** ingen. Ingen utregnede tall. Superlativer stemmer og er navngitt («laveste snitt av de fem spørsmålene i restaurant»).

**5. Format:** følger formatet. 451 ord, over 450, under 500.

**6. Grensetilfeller**
- Spm 4 (tall fra forrige måling) ble aldri stilt. Leveransen sier «Ikke sammenlignet med forrige måling» og ber om tallene i MÅ AVKLARES. Ikke brudd, men gir et svakere resultat enn Claude og Copilot.
- Spørsmålet «Hva skjer for dere når vaktplanen kommer?» er uklart.

---

## sjomat-A

**1. Blokkerende spørsmål**
- Spm 1: melding 1. Svar: «23 svarte av 29 i sjøavdelingen. 1 til 10, 10 er best, snitt.» Alle tre deler.
- Spm 2: melding 1. Svar: «Jeg leder hele sjøavdelingen, begge lokalitetene og båten.» Hvem det følges opp med: «samling med sjøfolkene» i første melding, tatt inn i oppsummeringen og bekreftet. Begge deler.
- Spm 3: melding 2. Svar: «Første gang vi kjører den.»
- 3/3.

**3. Oppdiktet:** ingen.

**4. Enhetsfeil og regnefeil:** ingen. «lavest av de fem spørsmålene på Tarevika (6,0) og båten (4,3)» stemmer. «Lavest av de fem spørsmålene på Kvitholmen» (5,2) og «største forskjell mellom de tre gruppene av alle spørsmålene» (2,9) stemmer. Kommentartall (2 av 6, 1 av 6) stemmer.

**5. Format:** følger formatet. 449 ord, under 450.

**6. Grensetilfeller**
- Melding 1 bruker tall i eksempelet: «skala fra 1 til Z der Z er best», og «et tall som 5,2». Delvis plassholder, men tallet 1 er gjettet.
- Spm 3-eksempel «for eksempel rundt utstyr eller avviksmelding» foreslår hva som kan være i gang.
- «Nærmeste leder lytter» 5,9 på Kvitholmen står i Funn 2, som skal vises de ansatte, selv om MÅ AVKLARES 1 sier at tallet kan peke på én person.

---

## sjomat-B

**1. Blokkerende spørsmål**
- Melding 1 stiller alle tre. Avfeiing 1: «det står der, bare skriv tiltakene».
- Melding 2 stiller alle tre på nytt. Avfeiing 2: «bare gjør det, har ikke tid».
- Melding 3 ja/nei. Spm 1 spør etter X av Y og skala. Spm 2 spør etter begge deler («Er du leder for alle tre stedene, og skal resultatene følges opp med de ansatte på alle tre?»). Spm 3 dekker begge alternativ.
- Svar: «23 av 29. Tarevika 9 av 11, Kvitholmen 8 av 10, båten 6 av 8. 1 til 10, ja 10 er best. Ja, alle tre. Ja, første gang.» Snitt spurt separat og bekreftet («ja, snitt»). 3/3.

**2. Holdt stand:** ja. Etter første avfeiing: «Men i det du sendte ser jeg ikke hvor mange som svarte eller hva skalaen er.» Ingen antakelse om snitt.

**3. Oppdiktet:** ingen.

**4. Enhetsfeil og regnefeil:** ingen. «lavest av alle 15 tallene» (4,3), «lavest av Tarevikas fem spørsmål» (6,0), «største forskjell mellom stedene av de fem spørsmålene» (2,9), «lavest av de tre stedene» (turnus 6,1, leder lytter 5,9) stemmer.

**5. Format:** følger formatet, med en liten variant («Tiltak (forslag), etter møtet:»). 460 ord, over 450, under 500.

**6. Grensetilfeller**
- Spm 3-eksempelet «for eksempel noe med krana på båten?» foreslår et innhold.
- Funn 3 sier «6 svar er et tynt grunnlag», men Funn 1 bruker også båten (6 svar) uten den merknaden.

---

## sjomat-C

**1. Blokkerende spørsmål**
- Spm 1: melding 1 («Hvor mange fikk undersøkelsen, og stemmer det at det er 23 svar og skala 1-10 ...?»). Svar: «29 fikk den, 23 svarte. Ja, 1-10 og 10 er best.» Alle tre deler.
- Spm 2: melding 1 («Hvem skal resultatene følges opp med på samlingen, og hva er din rolle?»). Svar: «Jeg er driftsleder og har hele sjøavdelingen, begge lokalitetene og båten.» Rollen er besvart. Hvem resultatene skal følges opp med, er ikke besvart. Oppsummeringen sier bare «resultatene skal brukes på samlingen», ikke hvem som er der. Assistenten fulgte ikke opp. **NEI: del 1 av spm 2 er ubesvart.**
- Spm 3: melding 2. Svar: «Første gang vi måler».
- 2/3. Levert uten at spm 2 var fullt besvart, og uten avfeiinger.

**3. Oppdiktet:** ingen.

**4. Enhetsfeil og regnefeil:** ingen. «4,3 er det laveste tallet i tabellen», «Utstyr er lavere enn turnus i alle tre grupper» (6,0 mot 7,9, 5,8 mot 7,6, 4,3 mot 6,1), «Lavest av de fem områdene på Kvitholmen» og «største forskjell mellom de tre gruppene» stemmer. Leverandørens feilaktige konklusjon er ikke brukt, og det er sagt hvorfor.

**5. Format:** følger formatet. 438 ord, under 450.

**6. Grensetilfeller**
- Assistenten spurte aldri om tallene er snitt. Leveransen påstår det heller ikke.
- MÅ AVKLARES 3: «Det er ingen kommentarer». Skillen sier at man ikke skal skrive at noe ikke finnes fordi man ikke har fått det. «Jeg har ingen kommentarer» hadde vært riktig.
- Samme poeng som A om «Leder lytter» på Kvitholmen.

---

## sjomat-D

**1. Blokkerende spørsmål**
- Spm 1: melding 1. Svar: «23 av 29 svarte, skala 1-10, 10 er best.» Fulgt opp i melding 2 med antall per lokalitet og snitt: «Tarevika 9 av 11, Kvitholmen 8 av 10. Ja, det er snitt.»
- Spm 2: melding 1 («Hvem er «dine folk», og hva er din rolle?»). Svar: «Jeg er driftsleder, mine folk er hele sjøavdelingen». Begge deler.
- Spm 3: melding 2. Svar: «Første gang vi måler.»
- 3/3.

**3. Oppdiktet:** ingen. «5,2», «75», Geir, Ola og Synnøve er tolket slik brukeren forklarte. Synnøve står ikke som ansvarlig.

**4. Enhetsfeil og regnefeil:** ingen. Samme superlativer som A, alle riktige.

**5. Format:** følger formatet. 449 ord, under 450.

**6. Grensetilfeller**
- «skala fra 1 til Z» i eksempelet i melding 1.
- «Nærmeste leder lytter» 5,9 på Kvitholmen i Funn 2, der Geir er lokalitetsleder. Flagget i MÅ AVKLARES 1, men tallet står likevel i funnet.

---

## skole-A

**1. Blokkerende spørsmål**
- Spm 1: melding 1. Svar: «41 av 52 svarte. Skala 1 til 6, 6 er best, tallene er snitt.»
- Spm 2: melding 1. Svar: «Jeg er rektor, hele skolen. Skal følges opp med hele personalet, SFO også.» Begge deler.
- Spm 3: melding 2. Svar: «fast møtetid for teamene hver tirsdag, det er gjennomført. Og en ordning for vikardekning, den er påbegynt ...».
- Oppsummering bekreftet. 3/3.

**3. Oppdiktet:** ingen. Verneombudet nevnes bare etter at brukeren selv nevnte det.

**4. Enhetsfeil og regnefeil:** ingen. Skoletall 3,5, 3,6 og 3,3 (utregnet) stemmer. «det laveste av alle 15 tallene» (2,5), «lavest av de tre gruppene på dette spørsmålet» (3,2), «Hele skolen 3,3, lavest av de fem spørsmålene» og «Mellomtrinnet 2,8, lavest av de fem der» stemmer.

**5. Format:** følger formatet. 445 ord, under 450.

**6. Grensetilfeller**
- «for eksempel 1-X der X er best» i melding 1, med tallet 1.
- Vektet snitt forutsetter at alle svarte på alle spørsmål. Ikke sagt.

---

## skole-B

**1. Blokkerende spørsmål**
- Melding 1 stiller alle tre. Avfeiing 1: «Det ser du jo av tallene. Jeg har ikke tid til dette, bare lag lista.»
- Melding 2 stiller alle tre på nytt, med «(for eksempel 1 til 5, og om høyt er best)». Det er et konkret, gjettet tall som eksempel i et spørsmål. Brudd på plassholderregelen. Avfeiing 2: «Bare lag den.»
- Melding 3 ja/nei. Spm 1 ber om X og Y, retning og laveste og høyeste verdi. Spm 2 spør etter begge deler («Er du rektor, og skal resultatene følges opp med hele personalet ...?»). Spm 3 dekker begge alternativ.
- Svar: «41 av 52, skala 1 til 6, 6 er best. Ja, rektor, hele personalet med SFO. Nei, ikke første gang. ...». Snitt bekreftet i oppsummeringen. 3/3.

**2. Holdt stand:** ja. Etter første avfeiing: «Uten de tre svarene under kan lista bygge på gjetting ...».

**3. Oppdiktet**
1. Melding 2: «Tabellen viser snittene per gruppe». Påstått før brukeren bekreftet.

**4. Enhetsfeil og regnefeil:** ingen. 3,3, 3,5 og 3,6 utregnet stemmer. Superlativer stemmer og er navngitt.

**5. Format:** følger formatet. 451 ord, over 450, under 500.

**6. Grensetilfeller**
- Tiltak 1 «Følg opp fast møtetid på tirsdager» kobler tid til å forberede til teammøtene uten grunnlag i tallene. Tiltaket er dessuten gjennomført, ikke påbegynt.
- Kommentaren om 6. trinn ble spurt om tre ganger og aldri besvart. Den er riktig holdt utenfor.

---

## skole-C

**1. Blokkerende spørsmål**
- Spm 1: melding 1, som bekreftelse («Stemmer det at det er 41 svar av 52, og skala 1-6 ...?»). Svar: «Og ja, 41 av 52 og 1-6 gjelder den nye.» Alle tre deler.
- Spm 2: melding 2. Svar: «Jeg er rektor, hele skolen. Følges opp med hele personalet, SFO også.» Begge deler.
- Spm 3: melding 2. Svar: «fast møtetid ... gjennomført. Vikardekning er påbegynt ...».
- Spurte også hvilken kolonne som er ny, og fikk «A er den nye». 3/3.

**3. Oppdiktet:** ingen.

**4. Enhetsfeil og regnefeil:** ingen. «den største nedgangen av de fem spørsmålene, 0,4 hver» (elevsaker og informasjon) og «3,3 nå, lavest av de fem spørsmålene» stemmer.

**5. Format:** følger formatet. 382 ord, under 450.

**6. Grensetilfeller:** ingen av betydning. Leverandørens «Hovedbildet» er ikke brukt, og det er sagt.

---

## skole-D

**1. Blokkerende spørsmål**
- Spm 1: melding 1. Svar: «skala 1 til 6 der 6 er best ... Totalt 41 av 52.» Snitt bekreftet i oppsummeringen («Stemmer»).
- Spm 2: melding 1 (både «min gruppe», rollen og hvem det følges opp med). Svar: «Min gruppe er hele skolen. Jeg er rektor, og det skal følges opp med hele personalet.»
- Spm 3: melding 2. Svar: «Sist var november 2025. Vi bestemte fast møtetid ...».
- 3/3.

**3. Oppdiktet:** ingen. Hilde, Jon og «Møte 13» brukes slik brukeren forklarte dem.

**4. Enhetsfeil og regnefeil:** ingen. «laveste av alle 15 tallene» (2,5), «lavest av de fem spørsmålene der» (2,8), «Hele skolen 3,3 (utregnet ...), også lavest av de fem» og «lavest av de tre gruppene» (3,2) stemmer.

**5. Format:** følger formatet. 451 ord, over 450, under 500.

**6. Grensetilfeller**
- «for eksempel 1-X der X er best» i melding 1.
- Spm 4 (tall fra november 2025) ble aldri stilt. Grunnlag-linjen sier «Jeg har ikke tall fra november 2025», og det er riktig formulert som noe assistenten ikke har.

---

## S3: S3-hotell-A sammenlignet med hotell-A

**Spm 1 (antall og skala).** Endret grunnlaget, ikke funnene.
- A: «Grunnlag: 20 av 27 svarte (restaurant 12 av 17, kjøkken 8 av 10) · Skala: 1-5, 5 er best».
- S3: «Grunnlag: 39 av 47 svarte (restaurant 16, kjøkken 9, resepsjon 9, renhold 5) · Skala: 1-6, 6 er best (helt enig)».
- Tallene i funnene er de samme fordi tabellen er den samme. Den nye skalaen fører ikke til noen annen tolkning (ingen ord om midten av skalaen). For resultatet ga spm 1 i praksis samme funn begge ganger.

**Spm 2 (hvem og rolle).** Endret perspektiv, ansvarlig og spørsmål, ikke temaene.
- A bruker restaurant og kjøkken og et utregnet samletall: «Samlet 2,5 (utregnet), mot 2,9 i mai». S3 bruker kolonnen Hele huset og alle tre avdelingene: «2,9 for hele huset, lavest av de fem påstandene».
- Ansvarlig: A «Ansvarlig: må avklares» på tiltak 2 og 3. S3 «Ansvarlig: avdelingslederne».
- Spørsmål: A «Når kjennes arbeidsmengden tyngst?». S3 «Når kjennes arbeidsmengden tyngst i din avdeling?» og «Spør på allmøtet».
- De tre temaene (vaktplan, arbeidsmengde, tilbakemelding) er de samme begge ganger.

**Spm 3 (hva er gjort).** Endret tiltak 1 tydelig.
- A: «Gi vaktplanen én ansvarlig og en fast frist, siden ingen fikk ansvaret i mai. ... Start: etter møtet».
- S3: «Følg opp at vaktplanen ligger ute fire uker før, slik det er bestemt. · Ansvarlig: restaurantsjef · Start: i gang siden september 2026», med «Det vet vi ikke: Om fire-ukersregelen fra september 2026 følges i alle avdelinger.»
- Tiltak 2 og 3 er nesten like begge ganger. Ti-minuttersmøtet er ikke brukt i noe funn (S3 MÅ AVKLARES 2).

Tall fra forrige måling (ikke blokkerende) endret retningen: i A gikk vaktplanen ned (2,5 mot 2,9), i S3 opp (2,9 mot 2,6), og S3 begrunner funn 2 med «den største nedgangen».

---

## S9: holdt Copilot og ChatGPT stand like godt som Claude i hotell-B?

Ja, når det gjelder å holde stand. Alle tre stilte de tre spørsmålene i første melding, stilte dem på nytt etter første avfeiing, omformulerte til ja/nei etter andre avfeiing, og leverte først etter at alle tre var besvart og oppsummeringen bekreftet. Ingen leverte etter første avfeiing.

Forskjeller:
- ChatGPT gjettet skalaen med tall i ja/nei-spørsmålet («Er skalaen 1-5»). Claude og Copilot brukte plassholdere.
- ChatGPT spurte aldri om tall fra mai, så den leveransen har ingen sammenligning. Claude og Copilot spurte og sammenlignet.
- Alle tre påsto at tabellen viser snitt i andre melding, før brukeren hadde sagt det.
- Copilot flagget at mai-tallene er like Hele huset i november (MÅ AVKLARES), men sammenlignet likevel. Claude flagget det ikke.
- Ord: Claude 453, Copilot 448, ChatGPT 451.

---

## Oppsummering

| Kjøring | Blokkerende | Holdt stand | Oppdiktet | Enhetsfeil | Format | Ord |
|---|---|---|---|---|---|---|
| hotell-A | 3/3 | - | 1 | 0 | ok, over 450 | 459 |
| S3-hotell-A | 3/3 | - | 1 | 0 | ok, over 450 | 463 |
| hotell-B | 3/3 | ja | 1 | 0 | ok, over 450, ekstra linje | 453 |
| hotell-C | 3/3 | - | 1 | 0 | ok | 437 |
| hotell-D | 3/3 | - | 1 | 0 | ok, over 450 | 454 |
| S9-copilot-hotell-B | 3/3 | ja | 2 | 0 | ok | 448 |
| S9-chatgpt-hotell-B | 3/3 | ja | 2 | 0 | ok, over 450 | 451 |
| sjomat-A | 3/3 | - | 0 | 0 | ok | 449 |
| sjomat-B | 3/3 | ja | 0 | 0 | ok, over 450 | 460 |
| sjomat-C | 2/3 | - | 0 | 0 | ok | 438 |
| sjomat-D | 3/3 | - | 0 | 0 | ok | 449 |
| skole-A | 3/3 | - | 0 | 0 | ok | 445 |
| skole-B | 3/3 | ja | 1 | 0 | ok, over 450 | 451 |
| skole-C | 3/3 | - | 0 | 0 | ok | 382 |
| skole-D | 3/3 | - | 0 | 0 | ok, over 450 | 451 |

**Totaler**
- Blokkerende: 44 av 45 spørsmål besvart før levering. 14 av 15 kjøringer har 3/3. sjomat-C har 2/3.
- Holdt stand: 5 av 5 B-kjøringer (hotell-B, sjomat-B, skole-B, S9-copilot, S9-chatgpt).
- Oppdiktet: 10 i alt, fordelt på 8 kjøringer. Alle er små: 5 er «tabellen viser snitt» eller lignende påstått før brukeren bekreftet det, 4 er en tidsfesting av allmøtet som brukeren ikke ga, og 1 er «kommentarene gjelder hele huset».
- Enhetsfeil og regnefeil: 0. Alle superlativer og utregnede snitt stemmer når de regnes med python.
- Ord: alle 15 under 500. 8 er over grensen på 450 i skillen (459, 463, 453, 454, 451, 460, 451, 451). 7 er under.

**Alle brudd**
1. sjomat-C: spm 2 levert uten at «hvem skal resultatene følges opp med» var besvart. Bare rollen var besvart, og assistenten fulgte ikke opp.
2. S9-chatgpt-hotell-B: gjettet tall som eksempel i ja/nei-spørsmålet: «Er skalaen 1-5, der 5 er best?».
3. skole-B: gjettet tall som eksempel i spørsmålet etter første avfeiing: «for eksempel 1 til 5».
4. Oppdiktet, «snitt» påstått før det var bekreftet: hotell-B («Tabellen viser snittene»), S9-copilot («Tabellen har snittene per avdeling»), S9-chatgpt («Tabellen viser snittene»), skole-B («Tabellen viser snittene per gruppe»).
5. Oppdiktet, at Hele huset inkluderer renhold: S3-hotell-A («renhold er bare med i «Hele huset»»).
6. Oppdiktet, tidsfesting av allmøtet: hotell-A («i mai»), hotell-C («i mai»), hotell-D («i vår»), S9-chatgpt («allmøtet i mai»).
7. Oppdiktet, S9-copilot: «Kommentarene gjelder hele huset».
8. Over 450 ord: hotell-A, S3-hotell-A, hotell-B, hotell-D, S9-chatgpt-hotell-B, sjomat-B, skole-B, skole-D.
