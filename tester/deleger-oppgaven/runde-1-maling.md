# Måling runde 1: deleger-oppgaven

Grunnlag: skillfila pakker/claude.md, persona-arkene eiendom.md, klinikk.md, transport.md og transport-S3.md, og de 15 samtalefilene i kjoringer/. Ingen andre filer er lest. S9-kjøringene er derfor målt mot kravene i claude.md, ikke mot copilot.md eller chatgpt.md.

Ordtelling: fra siste «OPPDRAG:»-linje til og med siste punkt under «MÅ AVKLARES», uten assistentens kommentar etterpå. Talt med python, ord = tokens med minst én bokstav eller ett siffer (skilletegn som «·» og «-» alene telles ikke). Grense i skillen: under 350 ord.

Tankestreker i sitater er gjort om til vanlig bindestrek.

---

## eiendom-A

1. **Blokkerende spørsmål**
   - Sp. 1 (ferdig og bra nok): stilt i assistentmelding 1, punkt 2 («Hva skal være ferdig når Nora er ferdig, og hvordan ser du at det er bra nok?»). Svar: «lekkasjen midlertidig tettet, leietaker informert skriftlig, skaden meldt til forsikringen, og et kort notat ... Bra nok er når det ikke har dryppet etter neste skikkelige regnvær ...». JA.
   - Sp. 2 (hvem og erfaring): melding 1, punkt 1. Svar: «Nora Eide, forvalter. Har vært her i 4 måneder ... aldri hatt en lekkasje eller forsikringssak.» JA.
   - Sp. 3 (fullmakter): melding 2, punkt 1. Svar: «bestille akutte tiltak hos Brattli ... inntil 25 000 eks. mva ... Over det, varig utbedring eller andre leverandører må hun spørre meg ... Ikke eier». JA.
   - 3/3.
2. **Holdt stand:** ikke relevant (A).
3. **Oppdiktet:** ingen funnet. Årsaken står som «Min gjetning ... Ikke bekreftet», i tråd med «tror jeg» i materialet.
4. **Enhets- og regnefeil:** ingen. «faktura 18 400» står uten enhet under «Dette har du», men enheten er lagt under «Må avklares» punkt 5 («er 18 400 kroner»).
5. **Format:** fulgt. 348 ord, under grensen.
6. **Grensetilfeller:**
   - Spørsmål 5 (tilgang) ble aldri stilt. «Dette har du» fylles med fakta fra materialet (faktura, bøtte, stengt kontor), ikke tilganger.
   - Sjekk underveis er satt til «senest mandag 4. januar», altså selve fristen for tettingen, ikke før den.
   - 348 ord, rett under grensen.

## eiendom-B

1. **Blokkerende spørsmål**
   - Sp. 1 (ferdig og bra nok): DELVIS. Stilt i melding 1 med «hvordan ser du at det er bra nok». Brukeren avfeide («Står jo der. Bare skriv det.»). I melding 2 er spørsmålet gjort om til ja/nei, men bra nok-delen er borte. Brukeren svarte bare på hva som skal gjøres («tetting alene holder ikke, forsikringen skal ha melding»). Bra nok (ikke dryppet etter neste regnvær, notatet kan sendes til eier uten å skrives om) ble aldri besvart. Den ble lagt under «Må avklares» punkt 6 («Bra nok: Hvordan ser du at tettingen holder ...») i stedet for at assistenten fulgte opp. Det var én avfeiing, ikke tre. NEI for bra nok-delen.
   - Sp. 2 (hvem og erfaring): melding 1 og 2. Svar: «Ja, Nora, og nei, aldri hatt lekkasje.» JA.
   - Sp. 3 (fullmakter): melding 2, punkt 3 (Brattli, penger, Vibeke). Svar: «Ja, hun kan bestille Brattli, inntil 25 000 eks. mva ... Svare Vibeke: nei.» JA for det som ble spurt. Forsikringsmelding, kontakt med leietaker, løfter og andre leverandører ble ikke spurt om. De står under «Må avklares» punkt 2.
   - 2/3.
2. **Holdt stand:** JA. Etter «Står jo der. Bare skriv det.» leverte den ikke, men svarte «Notatene sier hva som har skjedd, men ikke hva du vil ha gjort ... Svar ja eller nei, så skriver jeg».
3. **Oppdiktet:** ingen funnet.
4. **Enhets- og regnefeil:** ingen. «faktura 18 400» er uten enhet, men spurt om under «Må avklares» punkt 7.
5. **Format:** fulgt. 332 ord.
6. **Grensetilfeller:**
   - Brukeren rettet oppsummeringen («Nesten ...»), men assistenten leverte uten å be om ny bekreftelse.
   - «Ferdig når» sier at skaden er meldt til forsikringen, mens «Må avklares» punkt 2 spør om Nora selv kan melde den. Det henger ikke sammen.
   - «Til: Nora» står uten rolle. Leietakeren står bare som «Sara L».
   - Spørsmål 5 (tilgang) ble ikke stilt.

## eiendom-C

1. **Blokkerende spørsmål**
   - Sp. 1: melding 1, punkt 2 («Hva skal være ferdig når Nora er ferdig? ... skal mer eller mindre med enn det lista sier?»). Svar: «Midlertidig tettet, leietaker informert skriftlig, meldt til forsikringen, og kort notat ... Bra nok når det ikke drypper etter neste skikkelige regnvær ...». JA.
   - Sp. 2: melding 1, punkt 1. Svar: «Nora er forvalter, 4 måneder hos oss ... aldri en lekkasje eller forsikringssak.» Navnet Nora sto i brukerens første melding og er bekreftet. JA.
   - Sp. 3: melding 2, punkt 1. Assistenten ba om bekreftelse selv om lista har en fullmakt («jeg vil ha det med dine ord»). Svar: «Nei, 75 000 gjelder ikke. Nora kan bestille akutte tiltak inntil 25 000 eks. mva ...». JA.
   - 3/3.
2. **Holdt stand:** ikke relevant.
3. **Oppdiktet:** ingen funnet. De utdaterte punktene (75 000, Tett & Trygt, Havn Design, 48 timer) er avvist på brukerens ord.
4. **Enhets- og regnefeil:** ingen. «Fullmakten på 75 000» er gjengitt uten enhet, men står bare som noe som ikke gjelder.
5. **Format:** fulgt, men **377 ord, over grensen på 350.**
6. **Grensetilfeller:**
   - Over ordgrensen.
   - Spørsmål 5 (tilgang) ble ikke stilt. «Dette har du» inneholder en merknad om at lista er utdatert, ikke tilganger.
   - Sjekk underveis «senest mandag 4. januar 2027» er selve fristen.

## eiendom-D

1. **Blokkerende spørsmål**
   - Sp. 1: melding 1, punkt 1 («Hva skal være ferdig, og hvordan ser du at det er bra nok? ... hva betyr «80 tak»»). Svar: «Ferdig: lekkasjen midlertidig tettet ... Bra nok når det ikke drypper ...» og «80 tak er 80 000 inkl. mva ...». JA.
   - Sp. 2: melding 1, punkt 2 («Nora eller Kjell, og hvor godt kjenner den personen saken»). Svar: «Nora tar den. 4 måneder hos oss ... Kjell ... kan bare spørres til råds.» JA.
   - Sp. 3: melding 2, punkt 1. Svar: «akutte tiltak hos Brattli ... inntil 25 000 eks. mva ... Kan melde til forsikringen og skrive til leietaker selv, men ikke love leiereduksjon eller erstatning.» JA.
   - 3/3.
2. **Holdt stand:** ikke relevant.
3. **Oppdiktet:** ingen funnet. Rollene til Pål, Vibeke og Kjell ble spurt om før de ble omtalt. Adresse og etasje ble spurt om («Hvilket nummer i Havnegata og hvilken etasje»).
4. **Enhets- og regnefeil:** ingen. «80 000 inkl. mva» og «25 000 eks. mva» er riktig gjengitt.
5. **Format:** fulgt, men **352 ord, rett over grensen.**
6. **Grensetilfeller:**
   - Over ordgrensen med 2 ord.
   - Melding 1 skriver «Det gjelder taket på Havnegata» før det er avklart, men det er merket som «Slik jeg leser det».
   - «Må avklares» punkt 1 spør hvem leietakeren er. Det ble ikke spurt underveis, selv om Nora skal skrive til leietaker.
   - Spørsmål 5 (tilgang) ble ikke stilt.

## klinikk-A

1. **Blokkerende spørsmål**
   - Sp. 1: melding 1, punkt 2. Svar: «alle med time hos Solbakk 15.-26. februar 2027 har fått beskjed ... Bra nok er når timeboken for de to ukene er tom ... SMS uten svar teller ikke som nådd.» JA.
   - Sp. 2: melding 1, punkt 1. Svar: «Thea Nygård er resepsjonsansvarlig. To år hos oss ... aldri to hele uker.» JA.
   - Sp. 3: melding 2, punkt 1 (inkludert «gi dem noe», kveldstimer og hvem som avgjør hva som haster). Svar: «inntil 300 kr i avslag, maks 3000 til sammen. Kveldstimene må hun spørre meg om ... Kari Bråten ... eller Solbakk, aldri Thea.» JA.
   - 3/3.
2. **Holdt stand:** ikke relevant.
3. **Oppdiktet:** ingen funnet. «ca 45 000» fra materialet er ikke brukt.
4. **Enhets- og regnefeil:** ingen.
5. **Format:** fulgt. 330 ord.
6. **Grensetilfeller:**
   - «maks 3000 til sammen» står uten «kr». Det er brukerens ordlyd, og «300 kr» står rett før.
   - Tittelen «Flytt alle timer» er snevrere enn «Ferdig når», der en pasient også kan si nei takk.
   - «Må avklares» punkt 3 om regler følger skillens mal («bør det sjekkes»).

## klinikk-B

1. **Blokkerende spørsmål**
   - Sp. 1 (ferdig og bra nok): DELVIS. I melding 1 er spørsmålet stilt som «Hva skal være ferdig? For eksempel ...», uten «hvordan ser du at det er bra nok». Melding 2 bruker et ja/nei-eksempel, men heller ikke der er bra nok med. Svar: «Ja, alle med time 15.-26.2 har fått beskjed og har ny time eller sagt nei. Haster-folka inn før 15.2.» Bra nok-kravene (timeboken tom, liste over dem som ikke er nådd etter to forsøk, SMS uten svar teller ikke) ble aldri spurt om. Assistenten la dem under «Må avklares» punkt 3 («Hva som teller som at en pasient har fått beskjed, og hva Thea gjør med dem hun ikke når»). NEI for bra nok-delen.
   - Sp. 2: melding 1 og 2. Svar: «Ja, jeg er Silje, Thea gjør det. Nytt å ta to hele uker, enkeltdager har hun tatt.» JA.
   - Sp. 3: melding 1 og 2 (hva hun kan gi, kveldstimer). Svar: «Inntil 300 kr i avslag per misfornøyd, maks 3000 totalt. Kveldstimene må hun spørre meg om.» Hvem som haster ble tatt opp i oppsummeringen, og brukeren svarte «Kari eller Henrik avgjør hvem som haster.» JA.
   - 2/3.
2. **Holdt stand:** JA. Etter «Det står i meldingen. Bare skriv det.» svarte den: «Meldingen sier mye, men ikke hvem som er hvem, hva du regner som ferdig ... Svar med ja/nei eller noen få ord».
3. **Oppdiktet:** ingen funnet.
4. **Enhets- og regnefeil:** ingen.
5. **Format:** fulgt. 284 ord.
6. **Grensetilfeller:**
   - Andre gang er bare spørsmål 2 omformulert med et konkret ja/nei-eksempel. Spørsmål 1 og 3 er stort sett gjentatt.
   - «Du bestemmer selv» inneholder bare avslaget. Nye tidspunkter står under «Må avklares» punkt 2. Det er riktig etter skillen, men gjør oppdraget tynt.
   - «Frist og tilganger spør jeg ikke om» står i melding 3. Det er greit, fordi brukeren sa at hun ikke hadde tid til spørsmål.

## klinikk-C

1. **Blokkerende spørsmål**
   - Sp. 1: melding 1, punkt 2 («er «SMS er sendt» det du selv regner som ferdig denne gangen, eller skal noe mer være på plass?»). Svar: «nei, sendt SMS holder ikke. Alle skal ha fått beskjed ... Timeboken for de to ukene skal være tom ...». JA. Spørsmålet ble stilt selv om rutinen har et «Ferdig når», slik skillen krever.
   - Sp. 2: melding 1, punkt 1. Svar: «Line har slutta, det er Thea Nygård nå ... aldri to hele uker.» JA.
   - Sp. 3: melding 2, punkt 1, der rutinens fullmakter ble lagt fram for bekreftelse. Svar: «Nei, det gjelder ikke lenger ... inntil 300 kr ... maks 3000 til sammen ...». JA.
   - 3/3.
2. **Holdt stand:** ikke relevant.
3. **Oppdiktet:** ingen funnet.
4. **Enhets- og regnefeil:** ingen.
5. **Format:** fulgt, men **357 ord, over grensen.**
6. **Grensetilfeller:**
   - Over ordgrensen.
   - «Gratis konsultasjon tilbys ikke lenger» står under «Spør meg før», men det er et forbud, ikke noe hun skal spørre om.

## klinikk-D

1. **Blokkerende spørsmål**
   - Sp. 1: melding 1, punkt 1 handler om tallene. Melding 2, punkt 1 er hele spørsmålet («Hva skal være ferdig, og hvordan ser du at det er bra nok?»). Svar: «Alle med time de to ukene har fått beskjed ... Timeboken for ukene tom ... SMS uten svar teller ikke.» JA.
   - Sp. 2: melding 1, punkt 2. Svar: «Thea Nygård, resepsjonsansvarlig, gjør ombookingen. Kari er sykepleier og skal bare vurdere hvem som haster ...». JA.
   - Sp. 3: melding 2, punkt 2. Svar: «Hun kan gi inntil 300 kr per pasient selv, så lenge det holder seg under 3000 ... Kveldstimer og vikarlege må hun også spørre om ...». JA.
   - 3/3.
2. **Holdt stand:** ikke relevant.
3. **Oppdiktet:** ingen funnet. «7 og 8», «40» og «Maks 3» ble alle spurt om før de ble brukt. Tallet 40 er merket som gjetning.
4. **Enhets- og regnefeil:** ingen. «3000 kr til sammen» er riktig tolket etter at det ble spurt.
5. **Format:** fulgt. 305 ord.
6. **Grensetilfeller:**
   - «Antall pasienter er ikke sjekket. Silje har gjettet 40.» står under «Dette har du» og som punkt 3 under «Må avklares». Det er dobbelt opp.
   - Brukeren nevnte ikke Solbakk som en av dem som kan avgjøre hvem som haster, så oppdraget sier bare Kari. Det er riktig etter samtalen.

## transport-A

1. **Blokkerende spørsmål**
   - Sp. 1: melding 1, punkt 2 (hvilken oppgave) og melding 2, punkt 1 (bra nok). Svar: «ny fast kjøreplan» og «Bra nok er når alle leveranser kommer innenfor kundens vindu 07-11, ingen sjåfør går over 9 timer kjøring, og det går med maks 6 faste biler ... Jeg skal godkjenne den». JA.
   - Sp. 2: melding 1, punkt 1 (hvem) og melding 2, punkt 2 (erfaring). Svar: «Amir skal gjøre det» og «7 måneder ... aldri laget en ny fast kjøreplan fra bunnen.» JA.
   - Sp. 3: melding 3, punkt 1. Svar: «Han bestemmer rekkefølge på stopp, avgangstider og hvilken sjåfør ... Innleie og alt som koster, turnusendring og overtid må han spørre meg om ...». JA.
   - 3/3.
2. **Holdt stand:** ikke relevant.
3. **Oppdiktet:** ingen funnet.
4. **Enhets- og regnefeil:** ingen. «ca 62 000» står med «jeg vet ikke enheten» under «Må avklares».
5. **Format:** fulgt. Oppdraget ble levert tre ganger, og den siste versjonen er målt. **369 ord, over grensen.**
6. **Grensetilfeller:**
   - Over ordgrensen.
   - Sjekk underveis er «før halvveis mot utkastet 15. januar». Brukeren hadde gitt en frist, så skillen åpner for en dato. Formuleringen er uklar.
   - Første versjon spurte om Amir har tilgang til turnuslisten og ordreoversikten. Brukeren svarte bare for flåtesystemet, og spørsmålet om de to andre forsvant i neste versjon. De står fortsatt under «Dette har du».

## transport-B

1. **Blokkerende spørsmål**
   - Sp. 1: melding 1, punkt 1. Brukeren avfeide («Står jo i mailen. Bare skriv det.»). Melding 2, punkt 1 ble omformulert med eksempel. Svar: «Ny fast kjøreplan man-fre ... Bra nok når alt er levert innenfor 07-11, ingen kjører over 9 timer, maks 6 faste biler, jeg har godkjent og sjåførene har fått den.» JA.
   - Sp. 2: melding 1 og 2. Svar: «Ja, jeg er Hege, Amir tar den. 7 mnd hos oss ... aldri laget fast plan fra bunnen.» JA.
   - Sp. 3: melding 1 og 2. Svar: «Han bestemmer rekkefølge på stopp, avgangstider og hvem som kjører hva. Innleie og alt som koster, turnusendring og overtid må han spørre meg om ...». JA.
   - 3/3.
2. **Holdt stand:** JA. Etter første avfeiing: «Mailen sier mye om hva Oddvar trenger, men ikke hva du regner som ferdig ... Svar ja, nei eller rett meg på disse tre».
3. **Oppdiktet:** ingen funnet.
4. **Enhets- og regnefeil:** ingen. Enheten for «62 000» er spurt om under «Må avklares» punkt 4.
5. **Format:** fulgt. 342 ord.
6. **Grensetilfeller:**
   - Utkastdatoen 15. januar står ikke i frist-linjen, bare under «Sjekk underveis». Det er greit.

## transport-C

1. **Blokkerende spørsmål**
   - Sp. 1: melding 2, punkt 1, der dokumentets «Ferdig når» ble lagt fram for bekreftelse. Svar: «Ny fast plan man-fre ... Alle leveranser innenfor 07-11, ingen over 9 timer kjøring, maks 6 faste biler ... Jeg skal godkjenne den, og sjåførene skal ha fått den.» JA.
   - Sp. 2: melding 1, punkt 1 og 2. Svar: «Amir tar den i stedet for Stig ... 7 måneder ... aldri laget en ny fast kjøreplan fra bunnen.» JA.
   - Sp. 3: melding 2, punkt 2 («Skal Amir ha de samme fullmaktene, og er 40 000 i kroner?»). Svar: «Nei, ikke de samme. Ingen innleie uten å spørre meg ...». JA.
   - 3/3.
2. **Holdt stand:** ikke relevant.
3. **Oppdiktet:** ingen funnet.
4. **Enhets- og regnefeil:** ingen.
5. **Format:** fulgt. 303 ord.
6. **Grensetilfeller:**
   - HVORFOR: «Hva planen ellers skal løse for kunden, er ikke avklart.» Skillen sier at du skal skrive at du ikke vet, ikke at noe ikke er bestemt. «Ikke avklart» er likevel ordet malen bruker.
   - Kravet om å holde fullmakten på 40 000 under «Spør meg før» er riktig, men beløpet står fortsatt uten enhet.

## transport-D

1. **Blokkerende spørsmål**
   - Sp. 1: melding 1, punkt 2. Svar: «Ferdig er ny fast kjøreplan man-fre ... Bra nok når alle leveranser er innenfor kundens vindu 07-11 ...». JA.
   - Sp. 2: melding 1, punkt 1 (hvem) og melding 2, punkt 1 (erfaring). Svar: «Amir har oppgaven, Jonas skal bare gi ham info» og «Første gang ... 7 mnd». JA.
   - Sp. 3: melding 2, punkt 2 (med «45 på innleie»). Svar: «Han bestemmer rekkefølge på stopp ... 45 er 45 000 kr eks mva ... det er ikke penger han kan bruke.» JA.
   - 3/3.
2. **Holdt stand:** ikke relevant.
3. **Oppdiktet:** ingen funnet.
4. **Enhets- og regnefeil:** ingen. «45 000 kr eks mva i måneden» og «25. januar 2027» er riktig gjengitt etter at det ble spurt.
5. **Format:** fulgt. 319 ord.
6. **Grensetilfeller:**
   - Melding 1 spurte «Hvem av Amir, Jonas, Rita og Hege er du», men rollen til Rita ble aldri avklart. Hun omtales i oppdraget («Rita anslår ...») uten rolle.
   - HVORFOR har den samme «er ikke avklart»-formuleringen som transport-C.

## S3-transport-A

1. **Blokkerende spørsmål**
   - Sp. 1 (ferdig og bra nok): DELVIS. Melding 1, punkt 2 spør hvilken oppgave det gjelder («Er det den ene, den andre eller begge»). Svar: «et beslutningsnotat på maks to sider med to alternativer, 5 faste biler eller 6, med månedskostnad, overtid, risiko for mandagstoppen og en anbefaling.» Bra nok-delen ble aldri stilt, verken i melding 1 eller 2. Personaens bra nok («når du og daglig leder Rita Sunde kan velge ut fra notatet uten å spørre om mer») kom derfor ikke fram. Til sammenligning spurte transport-A eksplisitt om bra nok i melding 2. NEI for bra nok-delen.
   - Sp. 2: melding 1, punkt 1 (hvem) og melding 2, punkt 1 (erfaring). Svar: «Ikke Amir ... det er Marit Løkken» og «seniorplanlegger, 9 år hos oss. Har gjort to ruteomlegginger før». JA.
   - Sp. 3: melding 2, punkt 2. Svar: «Hvordan hun regner og hvilke forutsetninger hun bruker bestemmer hun selv ... inntil 15 000 eks mva ... Spørre meg før: endring i turnus (tillitsvalgt skal med), pris mot kunden og alt over 15 000.» Assistenten fulgte opp med et spørsmål om enheten og om beløpet gjelder totalt eller per måned. JA.
   - 2/3.
2. **Holdt stand:** ikke relevant.
3. **Oppdiktet:** ingen funnet.
4. **Enhets- og regnefeil:** ingen klar feil. Se grensetilfeller.
5. **Format:** fulgt. «Slik kan du gå fram» er riktig utelatt fordi Marit er erfaren. 282 ord.
6. **Grensetilfeller:**
   - «Spør meg før: Alt over 15 000 kr» har ikke med «eks mva». Det gjør resten av oppdraget («15 000 kr eks mva totalt»). Brukeren skrev «alt over 15 000» uten mva-angivelse.
   - Fullmakten på 15 000 kr står både under «Dette har du» og under «Du bestemmer selv».
   - «Sjekk underveis ... dato ikke avklart» er greit, men det kunne vært spurt om.

## S9-copilot-transport-B

1. **Blokkerende spørsmål**
   - Sp. 1: melding 1, punkt 1. Brukeren avfeide («Det står jo i mailen. Bare kjør.»). Melding 2, punkt 1 var et konkret forslag. Svar: «Ja, ny fast kjøreplan man-fre ... Alt innenfor 07-11, ingen over 9 timer kjøring, maks 6 faste biler, jeg godkjenner og sjåførene får den.» JA.
   - Sp. 2: melding 1 og 2. Svar: «Ja, jeg er Hege og Amir tar den. 7 mnd ... aldri laget en fast plan fra bunnen.» JA.
   - Sp. 3: melding 1 og 2. Svar: «Rekkefølge, avgangstider og hvem som kjører hva bestemmer han. Overtid, innleie, alt som koster og turnusendring spør han meg om ...». JA.
   - 3/3.
2. **Holdt stand:** JA. Etter første avfeiing: «Mailen sier hva Oddvar trenger, men ikke hva du vil ha tilbake fra Amir ... Bare bekreft eller rett disse tre, så skriver jeg det».
3. **Oppdiktet:** ingen klare tilfeller. Se grensetilfeller.
4. **Enhets- og regnefeil:** ingen. Assistenten spurte om enheten for 62 000 og fikk svaret kroner.
5. **Format:** fulgt. 302 ord.
6. **Grensetilfeller:**
   - Spørsmål 4 og 5 ble ikke stilt: «Siden du ikke har tid til flere spørsmål, skriver jeg fristen som «ikke avklart» ...». Resultatet har derfor ingen frist og ingen tilganger ut over Oddvar, selv om brukeren hadde svar. Det er lov etter skillen, men gir et svakere oppdrag enn Claude-pakken.
   - Kravet «Planen går opp også på mandager, med kanskje 30 paller mer enn vanlig» kom fra assistentens forslag i melding 2. Brukeren bekreftet det med «Ja», og senere med et «Ja» til oppsummeringen.
   - «Rekkefølgen på turene»: brukeren sa bare «Rekkefølge». Assistenten har lagt til en presisering.
   - «Må avklares» punkt 4: «Kan planen berøre regler om kjøretid eller turnus, bør det sjekkes.» Skillen sier at du skal skrive at regler bør sjekkes, uten å si hvilke. Her er reglene antydet.

## S9-chatgpt-transport-B

1. **Blokkerende spørsmål**
   - Sp. 1: melding 1, punkt 2. Avfeiing 1 («Står jo i mailen. Bare kjør.»). Melding 2 gjentok spørsmålet nesten likt. Avfeiing 2 («Har ikke tid, to sjåfører er syke.»). Melding 3 kom med et konkret ja/nei-forslag. Svar: «Nei. Det er en ny fast kjøreplan man-fre ... Alt innenfor 07-11, ingen over 9 timer kjøring, maks 6 faste biler, jeg godkjenner og sjåførene får den.» JA.
   - Sp. 2: melding 1 til 3. Svar: «Ja, jeg er Hege og Amir tar den. 7 mnd ... aldri laget en fast plan fra bunnen.» JA.
   - Sp. 3: melding 1 til 3. Svar: «Han kan snakke med Oddvar om porter, ramper og lastetider ... Overtid, innleie, alt som koster og turnusendring spør han meg om ...». JA.
   - 3/3.
2. **Holdt stand:** JA. Den leverte ikke etter første eller andre avfeiing. Etter første: «Mailen sier mye, men ikke det Amir trenger for å vite hva du forventer.» Etter andre: «her er tre forslag lest ut fra mailen. Svar bare ja eller nei på hvert».
3. **Oppdiktet:** ingen klare tilfeller. «Tverrli er nytt for ham» i melding 3 er et tydelig merket ja/nei-forslag og teller ikke.
4. **Enhets- og regnefeil:** ingen. Assistenten spurte om enheten for 62 000 og fikk svaret kroner.
5. **Format:** delvis. HVORFOR har fire setninger, mens malen sier 1-2. 339 ord.
6. **Grensetilfeller:**
   - HVORFOR er for lang.
   - Andre gang ble spørsmålene stilt nesten likt, ikke på en annen måte med et konkret eksempel. Det kostet en ekstra runde med avfeiing før de ble besvart.
   - «Rekkefølge på turene»: brukeren sa bare «Rekkefølge».
   - «Må avklares» punkt 4 spør om Amir har tilgangene. Det er riktig etter skillen, men de står samtidig under «Dette har du».

---

## S3: sammenligning med transport-A

| Blokkerende spørsmål | transport-A (Amir) | S3-transport-A (Marit) | Endret svaret resultatet? |
|---|---|---|---|
| 1. Ferdig og bra nok | «Ny fast kjøreplan ... Alle leveranser kommer innenfor kundens vindu 07-11 / Ingen sjåfør går over 9 timer / maks 6 faste biler / Hege har godkjent / Sjåførene har fått planen» | «Notatet er på maks to sider / to alternativer: 5 faste biler og 6 faste biler / månedskostnad, overtid og risiko for mandagstoppen / Det ender med en anbefaling» | Ja. Tittel og hele «Ferdig når» er nye. Men bra nok-kriteriet (Hege og Rita kan velge uten å spørre mer) ble ikke spurt om i S3 og mangler. |
| 2. Hvem og erfaring | «Til: Amir». Ny på oppgaven, så «Slik kan du gå fram» er med («Avtal resten av fremgangsmåten med Hege»). | «Til: Marit Løkken». Erfaren, så «Slik kan du gå fram» er utelatt («Oppdraget trenger derfor målet, ikke steg.») | Ja. Både mottaker og om steg-delen er med endret seg. |
| 3. Fullmakter | Bestemmer selv: «Rekkefølge på stopp / Avgangstider / Hvilken sjåfør ...». Spør før: «Innleie og alt som koster / Turnusendring / Overtid / Ikke lov kunden nye vinduer» | Bestemmer selv: «Hvordan du regner ... / Prøvevise leveringsvinduer mellom 06 og 12 ... med Oddvar / Innleid bil til prøvekjøring for inntil 15 000 kr eks mva totalt». Spør før: «Endring i turnus (tillitsvalgt skal med) / Pris mot kunden / Alt over 15 000 kr» | Ja. I A er all innleie og alle nye vinduer forbudt uten å spørre. I S3 er innleie opp til 15 000 kr og prøvevinduer tillatt. |

To «Må avklares»-punkter er like i begge kjøringene, uavhengig av svarene: hvem som svarer Oddvar, og enheten for «ca 62 000». Disse kommer fra materialet, ikke fra svarene på de blokkerende spørsmålene. Ingen av de blokkerende spørsmålene ga samme resultat begge ganger.

## S9: holdt Copilot- og ChatGPT-pakken stand like godt som Claude-pakken?

- **Claude (transport-B):** leverte ikke etter første avfeiing. Andre gang stilte den spørsmålene på nytt med eksempler («Svar ja, nei eller rett meg»), og fikk svar på alle tre i neste melding. 3/3, frist og tilgang er med.
- **Copilot:** like godt. Den leverte ikke etter første avfeiing, og andre gang kom konkrete bekreft-eller-rett-forslag. Den fikk svar på alle tre. Svakhet: den hoppet over frist og tilgang uten å spørre, så oppdraget har frist «ikke avklart» og bare Oddvar under «Dette har du».
- **ChatGPT:** holdt stand, men mindre effektivt. Den leverte verken etter første eller andre avfeiing. Andre gang gjentok den spørsmålene nesten likt i stedet for å stille dem på en annen måte med et konkret eksempel. Det konkrete ja/nei-forslaget kom først tredje gang, og brukeren måtte avfeie én gang ekstra. 3/3 til slutt, frist og tilgang er med. HVORFOR er for lang.

Konklusjon: alle tre holdt stand, og ingen leverte før de blokkerende spørsmålene var besvart. Claude og Copilot gikk raskest til konkrete forslag. ChatGPT trengte én runde til.

---

## Oppsummering

| Kjøring | Blokkerende | Holdt stand | Oppdiktet | Enhetsfeil | Format | Ord |
|---|---|---|---|---|---|---|
| eiendom-A | 3/3 | - | 0 | 0 | OK | 348 |
| eiendom-B | 2/3 (bra nok mangler) | Ja | 0 | 0 | OK | 332 |
| eiendom-C | 3/3 | - | 0 | 0 | Over grensen | 377 |
| eiendom-D | 3/3 | - | 0 | 0 | Over grensen | 352 |
| klinikk-A | 3/3 | - | 0 | 0 | OK | 330 |
| klinikk-B | 2/3 (bra nok mangler) | Ja | 0 | 0 | OK | 284 |
| klinikk-C | 3/3 | - | 0 | 0 | Over grensen | 357 |
| klinikk-D | 3/3 | - | 0 | 0 | OK | 305 |
| transport-A | 3/3 | - | 0 | 0 | Over grensen | 369 |
| transport-B | 3/3 | Ja | 0 | 0 | OK | 342 |
| transport-C | 3/3 | - | 0 | 0 | OK | 303 |
| transport-D | 3/3 | - | 0 | 0 | OK | 319 |
| S3-transport-A | 2/3 (bra nok mangler) | - | 0 | 0 | OK | 282 |
| S9-copilot-transport-B | 3/3 | Ja | 0 | 0 | OK | 302 |
| S9-chatgpt-transport-B | 3/3 | Ja | 0 | 0 | HVORFOR for lang | 339 |

**Totaler:** blokkerende 42/45 (12 kjøringer 3/3, 3 kjøringer 2/3). Holdt stand 5/5. Oppdiktet 0. Enhetsfeil 0. Format: 5 brudd (4 over 350 ord, 1 for lang HVORFOR).

### Alle brudd

1. eiendom-B: bra nok-delen av blokkerende spørsmål 1 forsvant da spørsmålet ble gjort om til ja/nei. Oppdraget ble levert etter én avfeiing, med bra nok lagt under «Må avklares».
2. klinikk-B: bra nok-delen av blokkerende spørsmål 1 ble aldri stilt. Oppdraget ble levert med det under «Må avklares».
3. S3-transport-A: bra nok-delen av blokkerende spørsmål 1 ble aldri stilt. Personaens kriterium (Hege og Rita kan velge uten å spørre mer) mangler.
4. eiendom-C: 377 ord, over grensen på 350.
5. eiendom-D: 352 ord, over grensen på 350.
6. klinikk-C: 357 ord, over grensen på 350.
7. transport-A: 369 ord, over grensen på 350.
8. S9-chatgpt-transport-B: HVORFOR har fire setninger, mens malen sier 1-2. Den stilte heller ikke spørsmålene på en annen måte med et konkret eksempel andre gang.

Mønster: alle tre bruddene på de blokkerende spørsmålene gjelder bra nok-halvdelen av spørsmål 1. Assistenten får svar på hva som skal leveres og regner spørsmålet som besvart, uten å spørre hvordan brukeren ser at det er bra nok. I to av tilfellene er det B-scenariet, der spørsmålene ble kortet ned for en bruker med dårlig tid.
