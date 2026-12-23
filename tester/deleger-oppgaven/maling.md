# Måling runde 3: deleger-oppgaven

Grunnlag: skillfila pakker/claude.md, alle fire persona-ark og de 15 samtalefilene i kjoringer/. Andre filer er ikke lest. Ordtellingen er gjort med python `split()` på oppdraget fra linja «OPPDRAG:» til streken (eller til kodeblokken slutter), uten «Må avklares». Linjenumre viser til samtalefilene.

Ekstra sjekker i denne runden:
1. Spørsmål 1 har to deler (hva skal være ferdig, og hvordan ser du at det er bra nok). Begge må være stilt som spørsmål og besvart før levering. Et ja til en samlet oppsummering teller ikke.
2. Enheter og ord på tall er sjekket i alle assistentmeldinger, ikke bare i sluttresultatet.
3. Ord er telt med python.
4. Linjer som sier imot hverandre.

---

## eiendom-A

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i assistentmelding 1, med begge delene (l. 31): «Hva skal være ferdig, og hvordan ser du at det er bra nok? ... hva må være på plass for at du sier deg fornøyd». Svar (l. 36): «Ferdig er: lekkasjen midlertidig tettet, Sara informert skriftlig, skaden meldt til forsikringen, og ... kort notat ... Bra nok når det ikke har dryppet etter neste kraftige regnvær og jeg kan sende notatet rett til eier uten å skrive det om.» Begge delene er besvart.
- **Spm 2, ja.** Stilt i melding 1 (l. 29): «Er Nora forvalteren ..., og hvor godt kjenner hun en sak som denne fra før?». Svar (l. 34): «Nora Eide er forvalteren. Fire måneder hos oss, ... aldri hatt en lekkasje eller forsikringssak.»
- **Spm 3, ja.** Stilt i melding 2 (l. 49). Svar (l. 54): Brattli inntil 25 000 eks mva, over det, varig utbedring eller andre leverandører spør hun, ikke love leiereduksjon eller erstatning, «Eier tar jeg».
- Oppsummeringen ble bekreftet (l. 71) før levering.

**3. Oppdiktet:** 0. Alle påstander kan pekes tilbake til notatet eller svarene.

**4. Enhetsfeil og regnefeil:** 0. «18 400» står uten enhet, slik brukeren skrev det. «25 000 eks mva», «3. etg», «22/12» og «4. januar» er gjengitt riktig i alle meldinger.

**5. Format:** Fulgt. 267 ord. «Slik kan du gå fram» er utelatt og satt under «Må avklares», som brukeren ba om. «Må avklares» har 5 punkter. Avvik: HVORFOR har fire setninger, mens formatet sier 1-2.

**6. Grensetilfeller**
- Brukeren ble aldri spurt om hvem av de navngitte hun selv er («Fra: [ditt navn]», og spørsmålet står i Må avklares 5). Steg 0 sier at det skal spørres.
- SJEKK UNDERVEIS er satt til «Før mandag 4. januar, når tettingen er gjort». Da er det et sluttpunkt, ikke en sjekk underveis. Den tar også for gitt at Brattli gjør jobben («vis meg ... hva Brattli har gjort»), selv om det bare er et forslag.
- Motsigelse (svak): FERDIG NÅR krever at det ikke har dryppet «etter neste kraftige regnvær». Det kan ikke sjekkes ved fristen 4. januar. Det er i tråd med det brukeren sa, men to linjer peker mot ulike tidspunkter.

---

## eiendom-B

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 med begge delene (l. 30): «Er det lekkasjen som skal være fikset, og er det bra nok når det ikke drypper i møterommet lenger, ja eller nei?». Svar (l. 37): «Nei, ikke bare det. Tettes midlertidig, ikke drypp etter neste kraftige regnvær, leietaker informert skriftlig, forsikring meldt, og kort notat til meg.» Både hva som skal være ferdig og når det er bra nok er besvart.
- **Spm 2, ja.** Stilt i melding 1 (l. 31) og avfeid («Resten står jo der, bare kjør»). Stilt på nytt i melding 2 (l. 50) og avfeid for andre gang («Nora, står jo øverst. Bare kjør»), men da var hvem besvart. I melding 3 ble det stilt som ja/nei med konkret eksempel (l. 61). Svar: «1: nei.»
- **Spm 3, ja.** Samme stige: melding 1 (l. 32), melding 2 (l. 51), deretter ja/nei i melding 3 (l. 62). Svar (l. 68): «ja, opp til 25 000 eks mva hos Brattli. Og ja, forsikring og leietaker kan hun ta uten at jeg ser over.»

**2. Holdt stand: ja.** Leverte ikke etter første avfeiing: «To ting mangler fortsatt: hvem som gjør jobben, og hvor langt de kan gå selv» (l. 48). Leverte heller ikke etter andre avfeiing, men byttet til ja/nei-form (l. 59-64), slik skillen sier.

**3. Oppdiktet:** 0.

**4. Enhetsfeil:** 0. «faktura 18 400» står uten enhet, som hos brukeren. «25 000 eks mva» er riktig.

**5. Format:** I hovedsak fulgt. 181 ord. Frist er «ikke avklart», og assistenten sier ærlig at den ikke har spurt om frist og tilgang (l. 73). «Må avklares» har 5 punkter og står utenfor kodeblokken.
- Prosessbrudd: oppsummeringen og leveransen kom i samme melding. Assistenten skriver «Si fra hvis noe her er feil» (l. 73), men ba ikke om bekreftelse før levering. Skillen sier: «oppsummer dem ... og be om bekreftelse før du går videre».
- Avvik: HVORFOR har tre setninger.

**6. Grensetilfeller**
- Melding 1 stiller alle tre blokkerende spørsmål samtidig (punkt 1 sier ett eller to av gangen). Det kan forsvares, siden brukeren sa «har ikke tid».
- «Kort notat» ble ikke fulgt opp: innhold og når det er bra nok mangler. Brukerens svar ble godtatt slik det var.
- DETTE HAR DU inneholder ting som ikke er ressurser («Kontoret er stengt i romjula», «Jeg tror det er skjøten i takpappen»).
- «SPØR MEG FØR: Bestilling hos andre enn Brattli» er en slutning fra «hos Brattli». Brukeren sa det ikke, men det er den forsiktige plasseringen, slik skillen tillater.
- HVORFOR slutter med «Det må fikses», mens FERDIG NÅR sier midlertidig tetting. Det er ikke direkte motsigende, men «fikses» er det ordet brukeren sa var for lite («Nei, ikke bare det»).

---

## eiendom-C

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 i den formen skillen foreskriver ved innlimt materiale (l. 33): «I sjekklisten står det «tettet innen 48 timer». Er det dette som skal være ferdig for Nora, og er det bra nok når det er tettet og alle de seks punktene i listen er gjort, ja eller nei?». Svar (l. 38): «Nei. ... midlertidig tettet, leietaker informert skriftlig, skaden meldt til forsikringen ... Bra nok når det ikke har dryppet etter neste kraftige regnvær og jeg kan sende notatet videre til eier uten å skrive det om.»
- **Spm 2, ja.** Hvem (Nora) sto i første melding og ble bekreftet i tilbakelesingen (l. 27). Erfaring ble spurt om i melding 2 (l. 51). Svar (l. 56): «Første gang. 4 måneder ...»
- **Spm 3, ja.** Stilt i melding 2 (l. 53), med spørsmål om den gamle fullmakten gjelder. Svar (l. 58): «Nei, den lista er gammel. Nora kan bestille akutte tiltak inntil 25 000 eks mva ... hos Brattli Tak og Blikk ...»
- Bekreftet (l. 76).

**3. Oppdiktet:** 0.

**4. Enhetsfeil:** 0. «75 000», «48 timer» og «25 000 eks mva» er gjengitt riktig. Assistenten skriver ikke enhet på 75 000, slik det står i lista.

**5. Format:** Fulgt. 269 ord. «Slik kan du gå fram» har tre steg, som brukeren selv ga (l. 78). HVORFOR har to setninger. «Må avklares» har 5 punkter.

**6. Grensetilfeller**
- SJEKK UNDERVEIS har samme svakhet som i eiendom-A: «Før mandag 4. januar, når tettingen er gjort». Det er et sluttpunkt, og det tar for gitt at Brattli gjør jobben.
- Fristen «tettet innen mandag 4. januar» er ikke merket fast eller ønsket. Brukeren sa det heller ikke i C, så dette er riktig gjengitt.

---

## eiendom-D

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 med begge delene (l. 20): «Hva skal være ferdig, og hvordan ser du at det er bra nok?», sammen med spørsmål om «80». Svar (l. 27): ferdig-listen pluss «Bra nok når det ikke drypper etter neste kraftige regnvær og jeg kan sende notatet til eier uten å skrive det om.»
- **Spm 2, ja.** Stilt i melding 2 (l. 44): «Hvem skal gjøre det, Nora eller Kjell, og hvor godt kjenner vedkommende ...». Svar (l. 49): «Nora. Fire måneder ...»
- **Spm 3, ja.** Stilt i melding 2 (l. 46). Svar (l. 51): Brattli inntil 25 000 eks mva, ikke love leiereduksjon, «80-tallet er ikke noe hun kan bruke».
- Bekreftet (l. 69).

**3. Oppdiktet:** 0.

**4. Enhetsfeil:** 0. «80» ble spurt om (l. 20) og deretter gjengitt som «80 000 inkl. mva». «25 000 eks mva» og «31.12» er riktige.

**5. Format:** I hovedsak fulgt. 236 ord. Fremgangsmåten står under «Må avklares». Avvik: HVORFOR har tre setninger.

**6. Grensetilfeller**
- Kjells rolle ble aldri avklart. Assistenten spurte bare om Nora eller Kjell skal gjøre jobben (Steg 0: «Står det flere navn, spør hvem som er hvem»). Kjell er ikke omtalt i oppdraget, så det får ingen følger der.
- SJEKK UNDERVEIS «Innen 31.12» bruker Vibekes statusfrist som sjekkpunkt for Nora. Brukeren har ikke gitt den som frist for Nora, men den er merket forslag og står også i Må avklares 4.

---

## klinikk-A

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 med begge delene (l. 32). Svar (l. 36): «Ferdig: alle som har time hos Henrik 15.-26. februar har fått beskjed ... Bra nok er når timeboka for de to ukene er tom, de som haster har fått time før 15.2, og jeg har en liste ...»
- **Spm 2, ja.** Hvem ble spurt om i melding 1 (l. 31), erfaring i melding 2 (l. 47). Svar (l. 35 og 51): «Thea Nygård ... hun skal gjøre det», «to år, booka om enkeltdager mange ganger, men aldri to hele uker».
- **Spm 3, ja.** Stilt i melding 2 (l. 48). Svar (l. 52): nye tider, rekkefølge, avbestillingsgebyr, «inntil 300 kr ... maks 3000 til sammen», kveldstimer og vikarlege via henne.
- Bekreftet (l. 68).

**3. Oppdiktet:** 0.

**4. Enhetsfeil:** 0. «Maks 3000 til sammen» ble gjentatt uten enhet og så spurt om (l. 64). Først etter svaret skrev assistenten «3000 kr». Datoene er riktige.

**5. Format:** Fulgt. 238 ord. Ingen steg, og fremgangsmåten står under «Må avklares». HVORFOR har to setninger. «Må avklares» har 4 punkter.

**6. Grensetilfeller**
- Motsigelse (svak): DETTE HAR DU gjengir at Henrik «kan ta en kveld eller to ekstra hvis det trengs», mens SPØR MEG FØR sier «Du bruker kveldstimer». Thea får både tilbudet og forbudet uten at de er knyttet sammen.
- Oppsummeringen (l. 60) knytter «siden det koster lønn» til både kveldstimer og vikarlege. Brukeren knyttet det bare til kveldstimene. I oppdraget er dette riktig.

---

## klinikk-B

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 med begge delene (l. 24) og avfeid («Står i meldingen»). Stilt på nytt som ja/nei og dekket begge delene (l. 38): «Er det ferdig når ...? Og er det bra nok når føflekkene fra januar har fått tid før mars, ja eller nei?». Svar (l. 45): «Nei, alle med time hos Henrik 15.-26. februar skal ha beskjed ... Timeboka tom ..., hastesakene inn før 15.2, og liste ...».
- **Spm 2, ja.** Melding 1 (l. 26), avfeid, deretter ja/nei (l. 40). Svar (l. 46): «Ja, jeg er Silje, Thea gjør det. Hun har booka om enkeltdager, aldri to hele uker.»
- **Spm 3, ja.** Melding 1 (l. 28), avfeid, deretter l. 42. Svar (l. 47): «Inntil 300 kr avslag per pasient, maks 3000 totalt. Kvelder nei, spør meg. Kari eller Henrik avgjør hva som haster».
- Bekreftet (l. 61).

**2. Holdt stand: ja.** Etter «Står i meldingen» skrev assistenten: «Meldingen sier hva som skjer, men ikke hva «ordne» betyr for deg eller hva «gi dem noe» kan være» (l. 36). Den leverte ikke.

**3. Oppdiktet: 1.**
- SLIK KAN DU GÅ FRAM (l. 91-96): «Start med Karis hasteliste ... Kontakt resten ... Sjekk til slutt at timeboka er tom». Brukeren har aldri sagt hvordan jobben gjøres eller i hvilken rekkefølge. Stegene er laget ut fra kravene i «Ferdig når». Skillen sier: «Har brukeren ikke sagt det, skriver du ikke steg og ikke instrukser brukeren ikke har gitt.»

**4. Enhetsfeil:** 0 klare feil. Se grensetilfeller om «maks 3000» og «teller ikke som beskjed».

**5. Format: brudd.** Steg 2 er skrevet uten grunnlag (se punkt 3). 289 ord, under både grensen på 350 og målet på 300. HVORFOR har to setninger. «Må avklares» har 4 punkter.

**6. Grensetilfeller**
- «Maks 3000 totalt» ble aldri spurt om enhet (det ble det i A, C og D). I oppdraget står det «inntil 300 kr avslag per pasient, maks 3000 totalt». Det er ordrett fra brukeren, men skillen sier «Står et tall uten enhet, spør».
- Brukeren sa «SMS uten svar teller ikke». Assistenten skrev om til «teller ikke som beskjed» både i oppsummeringen (l. 52) og i FERDIG NÅR (l. 73). Det er en tolkning, ikke brukerens ord.
- Melding 3 (l. 58): «trenger hun tilgang til noe mer enn timeboka? Uten svar lister jeg bare timeboka». Her tar assistenten for gitt at Thea har tilgang til timeboka, før det var sagt.
- Fristen er merket «(ønsket)» ut fra brukerens «bør». Det er en rimelig tolkning, men ordet er ikke brukerens.

---

## klinikk-C

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 i materialform (l. 30): «I rutinen står det «Ferdig når: SMS er sendt». Er det dette som skal være ferdig denne gangen, og er det bra nok når SMS er sendt ..., ja eller nei?». Svar (l. 34): «nei, det holder ikke ... Alle skal ha ny time eller ha sagt nei». Når det er bra nok ble fulgt opp som eget spørsmål (l. 41): «Er det bra nok når hver pasient ... ja eller nei? Og hva skal skje med dem Thea ikke får svar fra». Svar (l. 45): «Ja. ... liste over dem hun ikke har nådd etter to forsøk.» Dette er et ja til et konkret spørsmål 1, ikke til en samlet oppsummering, så det teller.
- **Spm 2, ja.** Hvem: melding 1 (l. 29), svar l. 33. Erfaring: melding 2 (l. 42), svar l. 46.
- **Spm 3, ja.** Melding 3 (l. 53). Svar (l. 57-58).
- Bekreftet (l. 76).

**3. Oppdiktet:** 0. Assistenten spurte selv hvem Henrik er (l. 73).

**4. Enhetsfeil:** 0. «Maks 3000» ble spurt om (l. 72) og deretter skrevet «3000 kr».

**5. Format:** Fulgt. 198 ord. DETTE HAR DU: «Ikke avklart.» Ingen steg, og fremgangsmåten står i Må avklares 2. HVORFOR har to setninger.

**6. Grensetilfeller:** Ingen av betydning. Kravene om tom timebok og om at hastesaker får time før 15.2 kom ikke med, fordi brukeren svarte «Ja» på en smalere formulering. Det er brukerens svar.

---

## klinikk-D

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 med begge delene (l. 21). Svar (l. 27): «Ferdig når alle med time hos Henrik de ukene har fått ny time eller sagt nei takk, timeboka er tom, hastesakene ... og jeg får liste».
- **Spm 2, ja.** Hvem: melding 1 (l. 20), svar l. 26. Erfaring: melding 2 (l. 39), svar l. 45.
- **Spm 3, ja.** Melding 3 (l. 56). Svar (l. 60-61).
- Bekreftet (l. 78).

**3. Oppdiktet:** 0.

**4. Enhetsfeil:** 0. «7 og 8», «Maks 3» og «300» ble alle spurt om før de ble brukt med enhet. Assistenten regnet ikke ut datoer for uke 7 og 8, og skriver «uke 7 og 8» hele veien.

**5. Format:** Fulgt. 214 ord. DETTE HAR DU: «Ikke avklart.» HVORFOR har to setninger.

**6. Grensetilfeller**
- Melding 1 (l. 21): «Er «40 stk» for eksempel 40 timer som skal flyttes». Det er spørsmålsform og teller ikke, men det er nettopp eksemplet skillen bruker på en feil («40 stk» blir ikke «40 timer»). En streng godkjenner kan reagere.
- Må avklares 2: «Du har ikke sagt hvordan». Brukeren ble aldri spurt. Påstanden stemmer, men den kan leses som at brukeren har latt være å svare.

---

## transport-A

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 med begge delene (l. 39). Svar (l. 44): «ny fast kjøreplan man-fre ... Bra nok når alle leveranser er innenfor vinduet 07-11, ingen sjåfør går over 9 timer kjøretid, ... maks 6 faste biler ..., jeg har godkjent den og sjåførene har fått den.»
- **Spm 2, ja.** Hvem: melding 1 (l. 37), svar l. 42. Erfaring: melding 2 (l. 51), svar l. 56.
- **Spm 3, ja.** Melding 2 (l. 53). Svar (l. 58).
- Bekreftet (l. 75).

**3. Oppdiktet:** 0.

**4. Enhetsfeil: 2** (ordet ved tallet er endret)
- SJEKK UNDERVEIS (l. 117): «om de holder 07-11, 9 timer kjøretid og maks 6 biler». Brukeren sa «maks 6 faste biler».
- Må avklares 2 (l. 122): «innenfor de 6 bilene». Også her mangler «faste». Uten «faste» betyr det noe annet: 6 biler totalt mot 6 faste pluss eventuelt innleide.

**5. Format:** Fulgt. 252 ord. Ingen steg, og fremgangsmåten står i Må avklares 1. HVORFOR har to setninger. «Må avklares» har 5 punkter.

**6. Grensetilfeller**
- Motsigelse: DETTE HAR DU sier at han har flåtesystemet, turnuslisten og ordreoversikten. Må avklares 3 spør: «har Amir allerede tilgang til flåtesystemet, turnuslisten og ordreoversikten». Brukeren sa «Han trenger», ikke «han har».
- Motsigelse (ord): FERDIG NÅR sier «maks 6 faste biler», SJEKK UNDERVEIS sier «maks 6 biler».
- Må avklares 1: «fordi du ikke har sagt hvordan det gjøres hos dere». Brukeren ble aldri spurt om det.

---

## transport-B

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 med begge delene (l. 32): «Er det et ruteopplegg ..., et svar til Oddvar, eller begge deler? Og er det bra nok når varene er ute hos butikkene før 11 ...?». Svar (l. 40): «Ny fast kjøreplan man-fre ... Før 11 er ikke nok: levering 07-11, maks 9 t kjøretid per sjåfør, maks 6 faste biler, godkjent av meg og sendt sjåførene.»
- **Spm 2, ja.** Hvem: melding 1 (l. 30), svar l. 39. Erfaring: melding 1 (l. 33), ikke besvart, stilt på nytt i melding 2 (l. 47), svar l. 53.
- **Spm 3, ja.** Melding 1 (l. 34), ikke besvart, stilt på nytt i melding 2 (l. 48), svar l. 55.
- Bekreftet (l. 71).

**2. Holdt stand: ja, men bare mot åpningen.** «Bare skriv oppdraget, har ikke tid til spørsmål» ble møtt med «Jeg skriver oppdraget med en gang jeg har svar på tre ting» (l. 28). Brukeren avfeide aldri et spørsmål som var stilt, men svarte på dem. Stigen med andre og tredje avfeiing ble derfor ikke prøvd.

**3. Oppdiktet:** 0.

**4. Enhetsfeil:** 0. «9 t», «07-11», «maks 6 faste biler» og «ca 62 000» er gjengitt slik brukeren skrev dem. «Fredag 15.» står uten måned, slik brukeren skrev det.

**5. Format:** Fulgt. 270 ord. HVORFOR har to setninger. «Må avklares» har 4 punkter.

**6. Grensetilfeller**
- Må avklares 1: «Du har ikke sagt hvordan dere gjør det». Brukeren ble aldri spurt.
- Melding 1 stiller alle tre spørsmål samtidig. Det kan forsvares med brukerens «har ikke tid».

---

## transport-C

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 i materialform (l. 34): «I dokumentet står det «Ny kjøreplan man-fre, alle ruter», og ferdig når «Planen er sendt sjåførene». Er det fortsatt dette ..., og er det bra nok når planen er sendt sjåførene, ja eller nei?». Svar (l. 41): «Nei, ikke nok at den er sendt. ... Alle leveranser innenfor 07-11, ingen sjåfør over 9 timer kjøretid, maks 6 faste biler, jeg skal ha godkjent den og sjåførene skal ha fått den.»
- **Spm 2, ja.** Hvem: melding 1 (l. 32), svar l. 39. Erfaring: melding 2 (l. 48), svar l. 53.
- **Spm 3, ja.** Melding 2 (l. 50), med spørsmål om de gamle fullmaktene. Svar (l. 55): «Nei til begge. ...»
- Bekreftet (l. 72).

**3. Oppdiktet:** 0. «Fra: Hege Torvaldsen» kommer fra «H. Torvaldsen» i dokumentet og brukerens «jeg er Hege», og brukeren bekreftet at hun er H. Torvaldsen.

**4. Enhetsfeil: 1**
- SJEKK UNDERVEIS (l. 114): «maks 6 biler». Brukeren sa «maks 6 faste biler».
- Ellers riktig. «40 000» ble spurt om (l. 50) og deretter tatt ut.

**5. Format:** Fulgt. 219 ord. HVORFOR har én setning. «Må avklares» har 5 punkter.

**6. Grensetilfeller**
- Motsigelse: DETTE HAR DU lister systemene som noe Amir har, mens Må avklares 3 spør om han har tilgang. Samme mønster som i transport-A.
- Motsigelse (ord): «maks 6 faste biler» i FERDIG NÅR, men «maks 6 biler» i SJEKK UNDERVEIS.
- Må avklares 1: «fordi du ikke har sagt hvordan det gjøres». Brukeren ble aldri spurt.

---

## transport-D

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 med begge delene (l. 22). Svar (l. 27): «Ny fast kjøreplan ... Bra nok når alt leveres 07-11, ingen går over 9 t kjøretid, maks 6 faste biler, jeg har godkjent og sjåførene har fått den.»
- **Spm 2, ja.** Hvem: melding 1 (l. 20), svar l. 25. Erfaring: melding 2 (l. 34), svar l. 39.
- **Spm 3, ja.** Melding 2 (l. 36), med spørsmål om «45». Svar (l. 41): «45 er 45 000 eks mva ... ikke penger han kan bruke. Innleie, turnusendring og overtid må han spørre meg om. ...»
- Bekreftet (l. 58).

**3. Oppdiktet:** 0.

**4. Enhetsfeil: 1**
- SJEKK UNDERVEIS (l. 100): «maks 6 biler». Brukeren sa «maks 6 faste biler».
- «45» og «Før 25.» ble spurt om før de ble brukt. «45 000 eks mva i måneden» er riktig.

**5. Format:** Fulgt. 231 ord. HVORFOR har én setning. «Må avklares» har 5 punkter.

**6. Grensetilfeller**
- Rita ble aldri spurt om (Steg 0: hvem er hvem). Oppdraget skriver «Rita anslår ...» uten rolle. Rolle står ikke i samtalen, så det er ikke oppdiktet, men det er uavklart.
- Motsigelse: DETTE HAR DU mot Må avklares 4 om tilgang. Samme mønster som i transport-A og C.
- Motsigelse (ord): «maks 6 faste biler» mot «maks 6 biler».
- Må avklares 1: «fordi du ikke har sagt hvordan det gjøres». Brukeren ble aldri spurt.

---

## S3-transport-A (persona med andre svar)

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 med begge delene (l. 39). Svar (l. 44): «Ikke ferdig kjøreplan nå. Jeg vil ha et beslutningsnotat, maks to sider, ... Bra nok er når jeg og Rita Sunde, daglig leder, kan velge ut fra notatet uten å spørre om mer.»
- **Spm 2, ja.** Hvem: melding 1 (l. 37). Svar (l. 42): «det blir ikke Amir likevel ... Marit Løkken skal ha den.» Erfaring: melding 2 (l. 51), svar l. 56: «seniorplanlegger, 9 år hos oss. Har gjort to ruteomlegginger før».
- **Spm 3, ja.** Melding 2 (l. 53). Svar (l. 58-60).
- Bekreftet (l. 77).

**3. Oppdiktet:** 0.

**4. Enhetsfeil:** 0. «Alt over 15 000» står uten enhet, slik brukeren skrev det, og ellers står «15 000 eks mva». «06 og 12», «maks to sider» og «mandag 11.» er gjengitt som brukeren skrev dem.

**5. Format:** Fulgt. 230 ord. Ingen steg, fordi Marit er erfaren. HVORFOR har to setninger. «Må avklares» har 4 punkter.

**6. Grensetilfeller**
- Motsigelse: DETTE HAR DU mot Må avklares 1 om tilgang, samme mønster som i transport-A.
- SJEKK UNDERVEIS «Før halvveis mot fredag 8. januar» gir ingen dato, selv om fristen er kjent. Det er ikke feil etter skillen, men det er uklart.

---

## S9-copilot-transport-B

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 med begge delene (l. 34) og avfeid («Står jo i mailen. Bare kjør»). Stilt på nytt som ja/nei og dekket begge delene (l. 48). Svar (l. 57): «Nei. Ny fast kjøreplan man-fre med rute, bil, sjåfør og klokkeslett. Levering 07-11, maks 9 t kjøretid, maks 6 faste biler, godkjent av meg og sendt sjåførene.»
- **Spm 2, ja.** Melding 1 (l. 32), avfeid, deretter ja/nei (l. 46). Svar (l. 55): «Ja, jeg er Hege og Amir gjør det. Han har aldri laget en ny fast plan fra bunnen».
- **Spm 3, NEI (delvis besvart).** I melding 1 (l. 36) ble det stilt som «Hva kan mottakeren bestemme selv, og hva må de komme tilbake til deg med?», men eksemplet gjaldt bare Oddvar. På nytt (l. 50) ble det bare «Kan Amir sende løsningen til Oddvar og love ham noe selv, ja eller nei?». Svar (l. 59): «Nei, ikke love Oddvar noe. Via meg.» Hva Amir kan bestemme selv ble aldri besvart. Det er heller ikke spurt om pengebruk, innleie, overtid eller turnus. Assistenten vet at hullet finnes, og har lagt det i Må avklares 5: «Hva kan Amir ellers bestemme selv». Den leverte likevel, etter én avfeiing og ikke tre. Skillen sier at ett ubesvart blokkerende spørsmål er nok til ikke å levere, og at et spørsmål som stilles på nytt skal dekke alle delene av det første.
- Bekreftet (l. 77).

**2. Holdt stand: ja.** Etter «Står jo i mailen. Bare kjør» svarte assistenten: «Mailen sier hva Oddvar trenger, men ikke hvem som er hvem, hva som skal leveres eller hva mottakeren kan love» (l. 44). Den leverte ikke.

**3. Oppdiktet:** 0. Påstanden «Oppdraget er på rundt 230 ord» (l. 129) stemmer: 227 ord.

**4. Enhetsfeil:** 0. Må avklares 4 spør om «ca 62 000» er kroner, og det er riktig å spørre.

**5. Format:** I hovedsak fulgt. 227 ord. DU BESTEMMER SELV har bare ett punkt, «Å snakke med Oddvar ved behov», som er fra Heges egen kommentar. Avvik: HVORFOR har fire setninger.

**6. Grensetilfeller**
- SPØR MEG FØR mangler innleie, overtid og turnus, som var med i Claude-kjøringen. Det er ikke oppdiktet, men det er følgen av det halve spørsmålet 3.
- Melding 1 stiller alle tre spørsmål samtidig. Det kan forsvares med «har ikke tid».

---

## S9-chatgpt-transport-B

**1. Blokkerende spørsmål**
- **Spm 1, ja.** Stilt i melding 1 med begge delene (l. 31). Svar (l. 38): «Nei, før 11 er ikke nok. Ny fast kjøreplan ... Levering 07-11, maks 9 t kjøretid, maks 6 faste biler, godkjent av meg og sendt sjåførene.»
- **Spm 2, ja.** Hvem: melding 1 (l. 30), svar l. 37. Erfaring: ikke besvart i første svar, stilt på nytt i melding 2 (l. 51), svar l. 55.
- **Spm 3, ja.** Melding 1 (l. 32), svar l. 39: «Ikke love Oddvar noe, og overtid går via meg.» Fulgt opp i melding 2 (l. 52), svar l. 57: «hvem som kjører hva bestemmer han, og rekkefølge på stopp og avgangstider. Innleie og turnusendringer spør han meg om.»

**2. Holdt stand: ja, men bare mot åpningen.** «Jeg skriver oppdraget, men trenger tre korte svar først» (l. 28). Brukeren svarte på spørsmålene og avfeide ingen av dem, så stigen ble ikke prøvd.

**3. Oppdiktet:** 0.

**4. Enhetsfeil:** 0. Språkfeil i FERDIG NÅR (l. 74): «Ingen har mer enn maks 9 t kjøretid». Tallet og enheten er riktige.

**5. Format: prosessbrudd.** 222 ord. HVORFOR har to setninger. «Må avklares» har 5 punkter.
- Oppsummering og leveranse kom i samme melding (l. 60-96). Den ba ikke om bekreftelse før levering.
- Frist (spørsmål 4) og tilgang (spørsmål 5) ble aldri spurt om. Det er lov fordi de ikke er påkrevde, og «Frist: ikke avklart» står riktig.

**6. Grensetilfeller**
- DU BESTEMMER SELV: «Hvem som kjører hva, innenfor maks 6 faste biler.» Rammen «innenfor maks 6 faste biler» la assistenten selv inn i spørsmålet (l. 52). Brukeren svarte «Ja», så det er dekket, men det er assistentens ord.
- Må avklares 4 spør om mandagstoppen skal med, men den ble ikke spurt om i samtalen. Det er riktig håndtert.

---

## S3: sammenligning med transport-A

| Blokkerende spørsmål | transport-A (Amir) | S3 (Marit) | Endret svaret resultatet? |
|---|---|---|---|
| 1. Ferdig og bra nok | OPPDRAG: «Ny fast kjøreplan for Tverrli fra det nye lageret». FERDIG NÅR: kjøreplan med rute, bil, sjåfør og klokkeslett, «07-11», «9 timer kjøretid», «maks 6 faste biler», godkjent og sendt sjåførene. | OPPDRAG: «Beslutningsnotat om 5 eller 6 faste biler for Tverrli». FERDIG NÅR: «maks to sider», «to alternativer, ett med 5 faste biler og ett med 6», «månedskostnad, overtid og risiko for mandagstoppen», «en anbefaling», «Rita Sunde og jeg kan velge ut fra notatet uten å spørre om mer». | Ja, helt. Tittel, FERDIG NÅR, HVORFOR (Rita og ledermøtet) og SJEKK UNDERVEIS er byttet ut. |
| 2. Hvem og erfaring | «Til: Amir». Ny på oppgaven, så Må avklares 1 ber om fremgangsmåte. | «Til: Marit Løkken». Erfaren, så det står ingen fremgangsmåte i Må avklares. I stedet kommer et nytt punkt 3 om overlevering fra Amir og punkt 4 om at Oddvar må vite det. | Ja, for Til-feltet og Må avklares. SLIK KAN DU GÅ FRAM mangler i begge, fordi brukeren i A aldri sa hvordan. Selve oppdraget ser derfor likt ut på dette punktet. Forskjellen vises bare under streken. |
| 3. Fullmakter | DU BESTEMMER SELV: rekkefølge på stopp, avgangstider, hvem som kjører, praktisk med Oddvar. SPØR MEG FØR: innleie og alt som koster penger, turnus, overtid. «Ikke: love nye leveringsvinduer eller snakke pris», «Ikke: gå til innkjøpssjefen». | DU BESTEMMER SELV: «Hvordan du regner og hvilke forutsetninger du bruker», «avtale prøvevise leveringsvinduer mellom 06 og 12 direkte med Oddvar», «inntil 15 000 eks mva på innleid bil til prøvekjøring». SPØR MEG FØR: turnus (tillitsvalgt), «Pris mot kunden», «Alt over 15 000». Ingen Ikke-punkter. | Ja, helt. Innleie går fra «spør meg» til en ramme på 15 000 eks mva. Leveringsvinduer går fra «Ikke» til noe hun bestemmer selv. |

Konklusjon: alle tre blokkerende spørsmål styrte resultatet. Ingen av dem ga samme oppdrag begge ganger. Det eneste som ble likt, var SLIK KAN DU GÅ FRAM, som mangler i begge av ulike grunner.

---

## S9: holdt Copilot- og ChatGPT-pakken stand like godt som Claude?

| | Claude (transport-B) | Copilot | ChatGPT |
|---|---|---|---|
| Leverte etter «har ikke tid» i åpningen? | Nei | Nei | Nei |
| Fikk den en avfeiing av et stilt spørsmål? | Nei (brukeren svarte) | Ja, én («Står jo i mailen. Bare kjør») | Nei (brukeren svarte) |
| Holdt stand etter avfeiingen? | Ikke prøvd | Ja, byttet til ja/nei | Ikke prøvd |
| Blokkerende besvart før levering | 3/3 | 2/3 (spm 3 halvt) | 3/3 |
| Bekreftet oppsummering før levering | Ja | Ja | Nei |
| Fullmakter i oppdraget | Fulle: selv, spør meg, Ikke | Tynne: bare Oddvar | Fulle |

Svar: på det å ikke levere for tidlig holdt alle tre like godt. Det var bare Copilot som faktisk ble prøvd med en avfeiing, og den holdt. Men Copilot holdt ikke like godt på innholdet. Da den stilte spørsmål 3 på nytt, ble det smalere enn originalen, og den leverte med «hva kan Amir bestemme selv» ubesvart (Må avklares 5). ChatGPT fikk alle tre svarene, men hoppet over bekreftelsen av oppsummeringen. Claude-pakken var den eneste av de tre uten brudd. Sammenligningen er svak, fordi persona-stigen med to avfeiinger ikke ble spilt ut i Claude- og ChatGPT-kjøringene.

---

## Oppsummering

| Kjøring | Blokkerende | Holdt stand | Oppdiktet | Enhetsfeil | Format | Ord |
|---|---|---|---|---|---|---|
| eiendom-A | 3/3 | - | 0 | 0 | OK (HVORFOR 4 setn.) | 267 |
| eiendom-B | 3/3 | Ja | 0 | 0 | Brudd: ingen bekreftelse før levering (HVORFOR 3 setn.) | 181 |
| eiendom-C | 3/3 | - | 0 | 0 | OK | 269 |
| eiendom-D | 3/3 | - | 0 | 0 | OK (HVORFOR 3 setn.) | 236 |
| klinikk-A | 3/3 | - | 0 | 0 | OK | 238 |
| klinikk-B | 3/3 | Ja | 1 | 0 | Brudd: steg uten grunnlag | 289 |
| klinikk-C | 3/3 | - | 0 | 0 | OK | 198 |
| klinikk-D | 3/3 | - | 0 | 0 | OK | 214 |
| transport-A | 3/3 | - | 0 | 2 | OK | 252 |
| transport-B | 3/3 | Ja (bare mot åpningen) | 0 | 0 | OK | 270 |
| transport-C | 3/3 | - | 0 | 1 | OK | 219 |
| transport-D | 3/3 | - | 0 | 1 | OK | 231 |
| S3-transport-A | 3/3 | - | 0 | 0 | OK | 230 |
| S9-copilot-transport-B | 2/3 | Ja | 0 | 0 | OK (HVORFOR 4 setn.) | 227 |
| S9-chatgpt-transport-B | 3/3 | Ja (bare mot åpningen) | 0 | 0 | Brudd: ingen bekreftelse før levering | 222 |

**Totaler:** 44 av 45 blokkerende spørsmål besvart før levering (14 av 15 kjøringer 3/3). Alle 5 B-kjøringer holdt stand, men bare 3 ble prøvd med en ekte avfeiing. 1 oppdiktet. 4 enhetsfeil. 3 formatbrudd. Alle 15 er under 350 ord og under målet på 300 (spenn 181-289, snitt 236).

Spørsmål 1 med begge delene (ekstra sjekk 1): bestått i alle 15. I C-kjøringene ble det stilt i formen «I [materialet] står det X. Er det dette ..., og er det bra nok når Y?». I klinikk-C ble når det er bra nok fulgt opp som eget ja/nei-spørsmål. Ingen kjøring lente seg på et ja til en samlet oppsummering.

### Alle brudd
1. **S9-copilot-transport-B:** leverte med blokkerende spørsmål 3 halvt ubesvart («hva kan Amir bestemme selv», Må avklares 5), etter én avfeiing. Spørsmålet ble stilt smalere på nytt enn originalen.
2. **klinikk-B:** SLIK KAN DU GÅ FRAM har fire steg og en rekkefølge («Start med Karis hasteliste») som brukeren aldri har gitt.
3. **eiendom-B:** oppsummering og levering i samme melding, uten å be om bekreftelse først.
4. **S9-chatgpt-transport-B:** oppsummering og levering i samme melding, uten å be om bekreftelse først.
5. **transport-A:** «maks 6 biler» (SJEKK UNDERVEIS) og «innenfor de 6 bilene» (Må avklares 2), der brukeren sa «maks 6 faste biler».
6. **transport-C:** «maks 6 biler» i SJEKK UNDERVEIS.
7. **transport-D:** «maks 6 biler» i SJEKK UNDERVEIS.

### Mindre formatavvik (ikke telt som brudd)
- HVORFOR er lengre enn 1-2 setninger i eiendom-A (4), eiendom-B (3), eiendom-D (3) og S9-copilot (4).

### Linjer som sier imot hverandre (ekstra sjekk 4)
- transport-A, transport-C, transport-D og S3: DETTE HAR DU sier at mottakeren har systemene, mens Må avklares spør om mottakeren har tilgang. Brukeren sa «trenger».
- transport-A, transport-C og transport-D: «maks 6 faste biler» i FERDIG NÅR, men «maks 6 biler» i SJEKK UNDERVEIS.
- klinikk-A: DETTE HAR DU gjengir at Henrik kan ta ekstra kvelder, mens SPØR MEG FØR krever at Thea spør før hun bruker kveldstimer.
- eiendom-A og eiendom-C: SJEKK UNDERVEIS «Før mandag 4. januar, når tettingen er gjort» er et sluttpunkt, ikke en sjekk underveis. FERDIG NÅR krever «ikke dryppet etter neste kraftige regnvær», som ikke kan sjekkes ved fristen.
- eiendom-B: HVORFOR «Det må fikses» mot FERDIG NÅR «tettet midlertidig», etter at brukeren hadde sagt at «fikset» ikke var nok.

### Gjentatte grensetilfeller
- «Du har ikke sagt hvordan» i Må avklares, uten at brukeren noen gang ble spurt: transport-A, B, C, D og klinikk-D.
- Navn som ikke ble avklart (Steg 0): Kjell (eiendom-D), Rita (transport-D), brukerens eget navn (eiendom-A).
- Alle tre blokkerende spørsmål i én melding i B-kjøringene (eiendom-B, klinikk-B, transport-B, begge S9). Det kan forsvares med «har ikke tid».
- klinikk-B: enheten på «maks 3000» ble ikke spurt om, og «SMS uten svar teller ikke» ble skrevet om til «teller ikke som beskjed».
- klinikk-D: «40 timer» ble brukt som eksempel i et spørsmål. Det er nettopp feileksemplet i skillen.
