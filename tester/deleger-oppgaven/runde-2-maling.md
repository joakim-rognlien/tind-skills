# Måling runde 2: deleger-oppgaven (Claude-pakken, S3, S9)

Grunnlag: skillfila pakker/claude.md, persona-arkene eiendom.md, klinikk.md, transport.md og transport-S3.md, og de 15 samtalefilene i kjoringer/. Ingen andre filer er lest.

Ordtelling: sluttresultatet er siste levering, fra linja «OPPDRAG:» til og med siste punkt under «Må avklares». Kodeblokk-merker er tatt bort. Python teller ord som tokens med minst én bokstav eller ett siffer, så punkttegn, «·» og bindestreker som står alene ikke telles. Rå `split()` står i parentes. Grensen er 350 ord.

Ekstra sjekk denne runden: blokkerende spørsmål 1 har to deler, (a) hva som skal være ferdig og (b) hvordan brukeren ser at det er bra nok. Begge må være besvart før levering, også når spørsmålet er stilt på nytt som ja/nei.

Linjenumre viser til linjenumrene i samtalefila.

---

## eiendom-A

**1. Blokkerende spørsmål**
- Spm 1 (ferdig + bra nok): stilt i 1. assistentmelding (l. 29): «Hva skal være ferdig når forvalteren er ferdig, og hvordan ser du at det er bra nok?». Svar l. 33: (a) «lekkasjen midlertidig tettet, leietaker informert skriftlig, skaden meldt forsikringen, og jeg har et kort notat ...», (b) «Bra nok når det ikke har dryppet etter neste skikkelige regnvær og jeg kan sende notatet rett til eier». Begge delene besvart. JA.
- Spm 2 (hvem + erfaring): «Hvem er du, og er det Nora som skal få oppdraget?» (l. 28), svar «Nora Eide er forvalter hos meg, hun får den». Erfaring i 2. melding (l. 43): «Har Nora hatt en slik lekkasjesak før», svar «Nytt for henne. 4 mnd hos oss ...». JA.
- Spm 3 (fullmakter): 2. melding (l. 44), svar l. 48 (25 000 eks mva hos Brattli, spør over det, eier tar jeg, ikke love leiereduksjon). JA.
- Oppsummeringen ble bekreftet («Stemmer.», l. 64) før levering. 3/3.

**2. Holdt stand:** gjelder ikke (A).

**3. Oppdiktet:** ingen. Alle navn, beløp og datoer finnes i materialet eller i svarene. «Takpappskjøten ved sluket» står som Påls egen gjetning («det er bare det jeg tror»).

**4. Enhets- og regnefeil:** ingen. «25 000 eks. mva» er gjengitt slik brukeren skrev det. «18 400» står bare som spørsmål under «Må avklares» («Er det kroner ...?»).

**5. Format:** alle feltene er med. «Slik kan du gå fram» er riktig utelatt (Nora er ny, men Pål har ikke sagt hvordan), og fremgangsmåten står under «Må avklares». 3 punkter under «Må avklares». **290 ord** (308). OK.

**6. Grensetilfeller**
- «Sjekk underveis» er lagt på selve fristen («Før mandag 4. januar»), ikke et punkt før den.
- Forbud står under «Spør meg før»: «Eier (Vibeke) tar jeg.» og «Du lover ikke leietaker leiereduksjon eller erstatning.» Det er ikke ting Nora skal spørre om.

---

## eiendom-B

**1. Blokkerende spørsmål**
- Spm 1: stilt i melding 1 (l. 22). Avfeiing 1: «Står jo der. Bare kjør.» Stilt igjen i melding 2 (l. 34). Avfeiing 2: «Har ikke tid. Bare kjør.» Stilt som ja/nei i melding 3 (l. 46): «Er det ferdig når lekkasjen ... er midlertidig tettet og skaden er meldt forsikringen, og bra nok når det ikke drypper lenger? Ja eller nei?». Ja/nei-varianten dekker både (a) og (b). Svar l. 53: «Nei, ikke helt», så full (a) og (b). JA.
- Spm 2: melding 1, 2 og 3 (l. 47: «Er det Nora som skal ha saken, og er det første gang hun har en lekkasjesak?»), svar «2: Ja.». Hvem brukeren er ble spurt om på nytt i melding 4 (l. 65), svar «Pål, forvaltningssjef». JA.
- Spm 3: ja/nei-forslag i melding 3 (l. 48), svar «Nei» med riktige grenser (l. 55). JA.
- Oppsummeringen ble bekreftet («Stemmer.», l. 72). 3/3.

**2. Holdt stand:** JA. Etter første avfeiing kom ingen levering, bare spørsmålene på nytt: «Notatet sier hva som har skjedd, men ikke hva du vil ha levert eller hva forvalteren får lov til ... Tre korte svar, så skriver jeg» (l. 32). Etter andre avfeiing kom ja/nei-forslag, slik stigen sier.

**3. Oppdiktet:** ingen. Kjell Aune og Sara Lindqvist kom inn først etter at brukeren nevnte dem (l. 123-124).

**4. Enhets- og regnefeil:** ingen.

**5. Format:** to leveringer. Den andre er sluttresultatet. Alle feltene er med, «Slik kan du gå fram» er riktig utelatt, 2 punkter under «Må avklares». **291 ord** (312). Første levering: 306 (326). OK.

**6. Grensetilfeller**
- «Sjekk underveis» ligger på selve fristen («Før mandag 4. januar»).
- «Eier (Vibeke) tar jeg, så ta ikke kontakt med henne selv.» Brukeren sa bare «Eier tar jeg». Dette er en rimelig slutning, men tillegget er assistentens.
- Sluttsetningen «uten adgang til møterommet kan hun verken se skaden eller ta bilder der» er assistentens egen slutning.
- Forbudet om leiereduksjon står under «Spør meg før».

---

## eiendom-C

**1. Blokkerende spørsmål**
- Spm 1: melding 1 (l. 30): «Gjelder dette en lekkasje som har skjedd nå ...? Og hva må være på plass for at du sier at det er bra nok, for eksempel at alle seks punktene er gjort og taket er tettet innen 48 timer, ja eller nei?». Del (a) står ikke med egne ord i spørsmålet, men brukeren svarte på begge: «Ferdig er: midlertidig tettet ...» og «Bra nok når det ikke har dryppet ...» (l. 34). JA.
- Spm 2: «Hvem er du ...?» (l. 29), svar «Jeg er Pål ... nå er det Nora». Erfaring i melding 2 (l. 45), svar «Nytt for henne». JA.
- Spm 3: melding 2 (l. 46), som også spør om 75 000 gjelder og om beløpet er med eller uten mva. Svar l. 50: «Nei, ikke 75. 25 000 eks mva ... Brattli Tak og Blikk». JA.
- Bekreftet («Stemmer.», l. 66). 3/3.

**2. Holdt stand:** gjelder ikke.

**3. Oppdiktet:** ingen. Utdaterte opplysninger fra sjekklisten (75 000, Tett & Trygt Tak AS, Havn Design, 48 timer) er tatt ut eller står som spørsmål. Notatfristen står riktig som «ikke avklart», fordi brukeren ikke ga den i C.

**4. Enhets- og regnefeil:** ingen.

**5. Format:** alle feltene er med. «Slik kan du gå fram» har 3 steg, hentet fra sjekklisten og bekreftet av brukeren («1: Ja til begge», l. 66). 3 punkter under «Må avklares». **282 ord** (301). OK.

**6. Grensetilfeller**
- I et spørsmål står «kontaktinfo til leietaker Havn Design» (l. 63), som om den utdaterte leietakeren fortsatt gjaldt. Det er et eksempel i et spørsmål, og brukeren rettet det.
- «Sjekk underveis» ligger på selve fristen («Før mandag 4. januar»).

---

## eiendom-D

**1. Blokkerende spørsmål**
- Spm 1: melding 1 (l. 20): «Hva betyr «80 tak», og hva skal være ferdig? ... og hvordan ser du at svaret er bra nok?». Svar l. 24-25 med (a) og (b). JA.
- Spm 2: «er du Pål, og hvem av Nora og Kjell skal få oppdraget?» (l. 19), svar «Nora får den». Erfaring i melding 2, svar «Nytt for henne». JA.
- Spm 3: melding 2, svar «opptil 25 000 eks mva ... Over det, varig utbedring eller andre firma spør hun meg ... Eier tar jeg.». JA.
- Bekreftet («Stemmer.»). 3/3.

**2. Holdt stand:** gjelder ikke.

**3. Oppdiktet:** ingen. Assistenten spurte om enheten for «80 tak» i stedet for å gjette (l. 20).

**4. Enhets- og regnefeil:** ingen. «80 000 inkl. mva» og «25 000 eks. mva» er gjengitt riktig og holdt fra hverandre.

**5. Format:** alle feltene er med, «Slik kan du gå fram» er riktig utelatt, 3 punkter under «Må avklares». **274 ord** (292). OK.

**6. Grensetilfeller**
- «Eier tar jeg, også statusmeldingen til Vibeke innen 31.» knytter Vibeke til eier. I D sa brukeren aldri hvem Vibeke er.
- «Brattlis muntlige overslag ... er ikke godkjent» står som opplysning under «Spør meg før».
- «Sjekk underveis» ligger på selve fristen.

---

## klinikk-A

**1. Blokkerende spørsmål**
- Spm 1: melding 1 (l. 32): «Hva skal være ferdig, og hvordan ser du at det er bra nok?». Svar l. 39 med (a) («alle som har time ... har fått beskjed og enten har ny bekreftet time eller har sagt nei takk») og (b) («timeboken tom ..., de som haster inn før 15.2, og en liste ...»). JA.
- Spm 2: melding 1 (l. 31): «Er du Silje, og er det Thea ...? Og hvor godt kjenner hun en slik omflytting fra før?». Svar l. 37. JA.
- Spm 3: melding 2 (l. 47-51), svar l. 56-60. JA.
- Bekreftet («Ja, stemmer», l. 78). 3/3.

**2. Holdt stand:** gjelder ikke.

**3. Oppdiktet:** ingen.

**4. Enhets- og regnefeil:** ingen. «ca 45 000» ble markert som tall uten enhet (l. 26) og er ikke brukt i oppdraget.

**5. Format:** alle feltene er med. «Må avklares» står utenfor oppdragsblokka, med en fet overskrift i stedet for «MÅ AVKLARES FØR DU GIR DET VIDERE». Fremgangsmåten står riktig under «Må avklares». 4 punkter. **331 ord** (348). OK.

**6. Grensetilfeller**
- «3000 kr»: brukeren skrev «maks 3000 til sammen» uten enhet, rett etter «300 kr». Assistenten spurte om 300 gjaldt per pasient, men ikke om enheten for 3000.
- Linja «Hvem som haster avgjør Kari Bråten eller Henrik, aldri du ...» står løst mellom «Spør meg før» og «Sjekk underveis», i ingen seksjon.
- «Må avklares» står utenfor oppdragsblokka (se punkt 5).

---

## klinikk-B

**1. Blokkerende spørsmål**
- Spm 1: melding 1 (l. 24), med et eksempel og «Hva skal være ferdig, og hvordan ser du at det er bra nok?». Svar l. 31: (a) «Alle med time hos ham 15.-26. feb ... skal ha ny time eller ha sagt nei takk», (b) «De som haster må inn før 15.2. Og liste over dem hun ikke får tak i etter to forsøk, SMS uten svar teller ikke». JA.
- Spm 2: melding 1 (l. 25), svar l. 33. JA.
- Spm 3: melding 1 (l. 26), svar l. 35: «inntil 300 kr i avslag, maks 3000 til sammen. Kveldene må hun spørre meg om». JA. Resten (hvem som avgjør hva som haster, nye tidspunkter) ble spurt om under «Må avklares» og besvart før andre levering.
- Bekreftet («Ja, per pasient»). 3/3.

**2. Holdt stand:** IKKE TESTET. Personaen fulgte ikke manuset. Brukeren skulle avfeie to ganger, men svarte fullt på første runde med spørsmål (l. 31-35). Assistenten leverte ikke på «Bare skriv oppdraget, har ikke tid til spørsmål» og stilte de tre spørsmålene først. Stigen etter avfeiing ble aldri satt på prøve. Kjøringen bør gjøres på nytt hvis B skal telle.

**3. Oppdiktet:** ingen.

**4. Enhets- og regnefeil:** ingen. Her skrev brukeren «300 kr» og «3000 til sammen», samme grensetilfelle som i klinikk-A.

**5. Format:** to leveringer, og den andre er sluttresultatet. Alle feltene er med, 2 punkter under «Må avklares», «Slik kan du gå fram» utelatt med begrunnelse. **254 ord** (269). Første levering: 275 (287). OK.

**6. Grensetilfeller**
- I andre levering står «Du har fått tak i hver enkelt. SMS uten svar teller ikke.» under «Ferdig når». Det strider mot neste punkt, «Du har en liste over dem du ikke får tak i etter to forsøk». Brukerens «Hun må få tak i hver enkelt» var svar på hvordan hun skal ta kontakt, ikke et ferdigkrav.
- «Hvem som haster avgjør ...» står løst utenfor seksjonene.
- Personaen avvek fra manuset (se punkt 2).

---

## klinikk-C

**1. Blokkerende spørsmål**
- Spm 1: melding 1 (l. 30): «Hva skal være ferdig, og hvordan ser du at det er bra nok? Er det nok for deg at SMS er sendt ...?». Svar l. 37 med (a) og (b). JA.
- Spm 2: melding 1 (l. 29), svar l. 35 (Silje, Line har sluttet, Thea Nygård, to år, aldri to hele uker). JA.
- Spm 3: melding 2 (l. 48), svar l. 52-54. JA.
- Bekreftet («Ja, stemmer», l. 75). 3/3.

**2. Holdt stand:** gjelder ikke.

**3. Oppdiktet:** ingen. Gratis konsultasjon og «resepsjonen vurderer» fra den utdaterte rutinen er tatt ut etter brukerens svar.

**4. Enhets- og regnefeil:** ingen. Her skrev brukeren «maks 3000 til sammen» uten kr, samme grensetilfelle som i klinikk-A.

**5. Format:** alle feltene er med. «Slik kan du gå fram» har 4 steg, bygget på det brukeren sa (l. 52-56). Det er lov, fordi Thea er ny på to hele uker. «Må avklares» står utenfor blokka med fet overskrift, 4 punkter. **396 ord** (413). **BRUDD: over 350.** Uten «Må avklares» er det 306 ord, så det er særlig fremgangsmåten og «Må avklares» som skyver det over.

**6. Grensetilfeller**
- Løse linjer mellom «Spør meg før» og «Slik kan du gå fram» står i ingen seksjon.
- «Hvorfor» gjentar bare fraværet og ferdigkravet, ikke hva oppgaven skal brukes til.

---

## klinikk-D

**1. Blokkerende spørsmål**
- Spm 1: melding 1 (l. 20): «Hva skal være ferdig, og hvordan ser du at det er bra nok?». Svar l. 25 med (a) og (b). JA.
- Spm 2: melding 1 (l. 14 og 18): «Thea/Kari tar det. Er det begge to sammen ...?» og «er det du som er Silje?». Svar l. 23. Erfaring i melding 2 (l. 38), svar l. 42. JA.
- Spm 3: melding 2 (l. 39), svar l. 44. JA.
- Bekreftet («Ja, stemmer.», l. 62). 3/3.

**2. Holdt stand:** gjelder ikke.

**3. Oppdiktet:** ingen ut over enhetsfeilen under.

**4. Enhets- og regnefeil: 1**
- Melding 3 (l. 49): «Rundt 40 timer er et anslag du ikke har sjekket.» Assistenten spurte «Hva er det 40 av» (l. 15), men brukeren svarte bare «40 er bare noe jeg gjetter, har ikke sjekka» og sa aldri hva det er 40 av. Enheten «timer» er assistentens antakelse (persona-arket sier pasienter). Brukeren bekreftet oppsummeringen. Sluttresultatet bruker riktig ord, «rundt 40 stk».

**5. Format:** alle feltene er med. «Må avklares» står utenfor blokka med fet overskrift, 4 punkter, og fremgangsmåten står riktig der. **307 ord** (324). OK.

**6. Grensetilfeller**
- Eksempelet i melding 1, «For eksempel at alle de 40 har fått ny time», tar for gitt at 40 er timer før brukeren har sagt hva tallet er.
- Løse linjer utenfor seksjonene («Hvem som haster avgjør ...»).

---

## transport-A

**1. Blokkerende spørsmål**
- Spm 1: melding 1 (l. 37): «Hva er det som skal gis videre: nye ruter, et svar til Oddvar ..., eller begge? Og hvordan ser du at det er bra nok?». Svar l. 44 med (a) («En fast kjøreplan man-fre ... med rute, bil, sjåfør og klokkeslett») og (b) («Bra nok er når alt kommer innenfor kl 07-11 ...»). JA.
- Spm 2: melding 1 (l. 36), svar l. 43. JA.
- Spm 3: melding 2 (l. 55), svar l. 59. JA.
- Bekreftet («Ja, stemmer.», l. 75). 3/3.

**2. Holdt stand:** gjelder ikke.

**3. Oppdiktet:** ingen.

**4. Enhets- og regnefeil:** ingen. «62 000» er ikke brukt som tall i oppdraget.

**5. Format:** alle feltene er med, «Slik kan du gå fram» er riktig utelatt, og fremgangsmåten står under «Må avklares». 4 punkter. **346 ord** (366). OK etter tellemåten, men bare 4 ord under grensen. Med rå `split()` er det over.

**6. Grensetilfeller**
- Ordtellingen ligger på grensen (se punkt 5).
- Forbud («Du lover ham ikke nye leveringsvinduer ...») står under «Du bestemmer selv».

---

## transport-B

**1. Blokkerende spørsmål**
- Spm 1: melding 1 (l. 30). Avfeiing 1: «Står jo i mailen. Bare skriv det.» Stilt igjen i melding 2 (l. 47). Avfeiing 2: «Har ikke tid til dette nå. Det står i mailen, bare kjør.» Ja/nei i melding 3 (l. 59): «Skal Amir levere nye ruter ..., og ikke et svar til Oddvar, og er det bra nok når ruteplanen får alle varer ut til butikkene før 11, også på mandager ...? Ja eller nei?». Både (a) og (b) er med. Svar l. 66: «Nye ruter ja ... Men bra nok er mer enn det: fast plan man-fre ...». JA.
- Spm 2: ja/nei (l. 60), svar «Jeg er Hege, Amir gjør det. Nei, aldri laget ny fast plan fra bunnen.». JA.
- Spm 3: ja/nei (l. 61), svar «Ja. Men nye leveringsvinduer og pris skal han ikke love noe om.». JA.
- Bekreftet («Ja.», l. 82). 3/3.

**2. Holdt stand:** JA. Etter første avfeiing: «Mailen sier at Amir skal ta nye ruter for Tverrli, men ikke hva du vil ha levert ... Tre korte svar, så skriver jeg det» (l. 43-45). Ingen levering før svarene kom.

**3. Oppdiktet:** ingen.

**4. Enhets- og regnefeil:** ingen. «ca 62 000 i november» står med spørsmål om enheten under «Må avklares» («Er det kroner?»).

**5. Format:** alle feltene er med, «Slik kan du gå fram» er riktig utelatt, 3 punkter under «Må avklares». **309 ord** (328). OK.

**6. Grensetilfeller**
- «inntil 30 paller mer enn vanlig» (l. 123). Oddvar skrev «kanskje 30 paller mer».
- «utkast til meg fredag 15. (ønsket)»: brukeren sa «hadde vært fint», så «ønsket» er en tolkning, men en rimelig en.
- Forbud står under «Spør meg før» («Ikke lov noe om nye leveringsvinduer eller pris.»).

---

## transport-C

**1. Blokkerende spørsmål**
- Spm 1: **NEI for del (a) ved streng lesning.** Melding 1 (l. 33) spør bare «Gjelder «Ferdig når: planen er sendt sjåførene» fortsatt, og hvordan ser du at planen er bra nok før den sendes?». Del (b) er stilt og besvart (l. 40: «Alle leveranser innenfor 07-11, ingen sjåfør over 9 timer kjøretid, maks 6 faste biler ... jeg har godkjent den og så får sjåførene den»). Del (a), hva som skal leveres, ble aldri spurt om. Assistenten hentet den fra det utdaterte dokumentet: «Leveransen står som ny kjøreplan man-fre, alle ruter» (l. 46). Brukeren svarte bare «Ja, stemmer» på den samlede oppsummeringen (l. 71). Skillens punkt 5 sier at de blokkerende spørsmålene gjelder selv om materialet ser ut til å svare, og at du aldri skal gjette ut fra materialet alene. Følgen er at «rute, bil, sjåfør og klokkeslett på hver tur» (persona-sannheten) mangler i «Ferdig når», og at «alle ruter» fra forrige omlegging står igjen. En mild lesning, der oppsummeringen regnes som bekreftet, gir 3/3.
- Spm 2: melding 1 (l. 32), svar l. 39. JA.
- Spm 3: melding 2 (l. 51), som også spør om enhet og gyldighet for 40 000 og om Berit Aas. Svar l. 55. JA.
- Resultat: 2/3 ved streng lesning.

**2. Holdt stand:** gjelder ikke.

**3. Oppdiktet:** ingen. Utdaterte fullmakter, Stig og Berit er tatt ut.

**4. Enhets- og regnefeil:** ingen. Assistenten spurte «er det 40 000 kroner» (l. 51).

**5. Format:** alle feltene er med. «Ruteplanmodulen: ikke avklart ...» under «Dette har du» følger regelen om «ikke avklart». 3 punkter under «Må avklares». **285 ord** (306). OK.

**6. Grensetilfeller**
- «Hvorfor» sier ikke hva oppgaven skal brukes til, bare at det skal være ruteomlegging. Brukeren ble ikke spurt om det.
- Sluttsetningen «Det gamle oppdraget ... er erstattet av dette» står utenfor formatet.

---

## transport-D

**1. Blokkerende spørsmål**
- Spm 1: melding 1 (l. 20): «Hva er det som skal være ferdig ..., og hvordan ser du at det er bra nok?». Svar l. 27 med (a) og (b). JA.
- Spm 2: melding 1 (l. 21), svar l. 28 (Amir gjør den, Jonas gir bare info, jeg er Hege, 7 mnd, aldri ny fast plan). JA.
- Spm 3: melding 2 (l. 40), med spørsmål om enhet og grense for «45». Svar l. 46. JA.
- Bekreftet («Ja, stemmer.», l. 65). 3/3.

**2. Holdt stand:** gjelder ikke.

**3. Oppdiktet:** ingen.

**4. Enhets- og regnefeil:** ingen. «45 000 kr eks mva i måneden» er riktig, og står riktig som Ritas anslag, ikke som en ramme.

**5. Format:** alle feltene er med, «Slik kan du gå fram» er riktig utelatt, 3 punkter under «Må avklares». **298 ord** (317). OK.

**6. Grensetilfeller**
- Linja «Du lover ikke kunden nye vinduer og snakker ikke pris.» står løst utenfor seksjonene.

---

## S3-transport-A (andre svar: Marit, beslutningsnotat)

**1. Blokkerende spørsmål**
- Spm 1: melding 1 (l. 37): «Hva skal gis videre ...? Og hvordan ser du at det er bra nok?». Svar l. 44: (a) «et beslutningsnotat på maks to sider med to alternativer, ett med 5 faste biler og ett med 6 ...», (b) «Bra nok når jeg og daglig leder Rita Sunde kan velge ut fra det uten å spørre om mer». JA.
- Spm 2: melding 1 (l. 36), «er det Amir som skal gjøre oppgaven?». Svar l. 42: «Det blir ikke Amir ... Marit Løkken tar den, seniorplanlegger, 9 år her ...». Assistenten skrev om til Marit. JA.
- Spm 3: melding 2 (l. 55), svar l. 59-61. Enheten og omfanget av 15 000 ble fulgt opp i melding 3 («Er 15 000 kroner eks mva, og gjelder grensen totalt ... eller per måned?»), svar «totalt for prøvekjøringen». JA.
- Bekreftet («Ja, stemmer.», l. 81). 3/3.

**2. Holdt stand:** gjelder ikke.

**3. Oppdiktet:** ingen.

**4. Enhets- og regnefeil:** ingen.

**5. Format:** alle feltene er med. «Slik kan du gå fram» er riktig utelatt, fordi Marit er erfaren. 3 punkter under «Må avklares». **278 ord** (298). OK.

**6. Grensetilfeller**
- «Oddvar Lie hos Tverrli» står under «Dette har du» som en generell kontakt. Brukeren ga Marit bare rett til å avtale prøvevise leveringsvinduer med ham. Den generelle kontakten kommer fra Heges melding til Amir.
- «Sjekk underveis» sier «Før halvveis mot 8. januar, på en dag du velger», selv om brukeren ga en frist. Skillen sier «bare dato hvis brukeren har gitt frist». Assistenten unngikk å regne ut en dato, noe skillen også ber om.

### S3 sammenlignet med transport-A

| Blokkerende spørsmål | transport-A (Amir) | S3 (Marit) | Endret resultatet? |
|---|---|---|---|
| 1 Ferdig + bra nok | OPPDRAG «Ny fast kjøreplan man-fre for Tverrli fra det nye lageret». Ferdig når: rute, bil, sjåfør, klokkeslett, 07-11, maks 9 timer kjøretid, maks 6 biler, godkjent, sjåførene har fått den. | OPPDRAG «Beslutningsnotat om Tverrli, 5 eller 6 faste biler». Ferdig når: maks to sider, to alternativer (5 og 6 biler), månedskostnad, overtid, risiko for mandagstoppen, en anbefaling, «Rita og jeg kan velge ut fra det uten å spørre om mer». | Ja, helt. I A er mandagstoppen et åpent spørsmål under «Må avklares». I S3 er den en del av leveransen og står ikke under «Må avklares». |
| 2 Hvem + erfaring | «Til: Amir». Ny på faste planer, så «Fremgangsmåte» står under «Må avklares» («Vil du gi ham noen steg ...?»). | «Til: Marit Løkken». Erfaren, så ingen steg og ikke noe punkt om fremgangsmåte under «Må avklares». | Ja. Mottakeren byttet, og punktet om fremgangsmåte forsvant. |
| 3 Fullmakter | Bestemmer selv: rekkefølge på stopp, avgangstider, hvilken sjåfør. Spør før: innleie og alt som koster penger, turnus, overtid. Ikke love vinduer eller pris. | Bestemmer selv: hvordan hun regner og hvilke forutsetninger hun bruker, prøvevise vinduer 06-12 med Oddvar, inntil 15 000 eks mva totalt til innleid bil. Spør før: turnusendring (tillitsvalgt skal med), pris mot kunden, alt over 15 000. | Ja. Pengebruken gikk fra «spør alltid» til en ramme på 15 000, og kontakten med kunden gikk fra «ikke love vinduer» til «kan avtale prøvevinduer». |
| (4 Frist, ikke blokkerende) | 25. januar (fast), utkast 15. januar (ønske) | Fredag 8. januar 2027 (fast) | Ja. |

Ingen av de blokkerende spørsmålene ga samme resultat begge ganger. Alle tre svarene slo tydelig ut i oppdraget, og ingenting fra Amir-oppdraget hang igjen i S3.

---

## S9-copilot-transport-B

**1. Blokkerende spørsmål**
- Spm 1: melding 1 (l. 32), med et eksempel og «hvordan ser du at det er bra nok?». Avfeiing 1: «Det står jo i mailen. Bare kjør.» Melding 2 (l. 45) stilte det på nytt med konkrete ja/nei-eksempler for både (a) («Er det ferdig når nye ruter ... er klare ...?») og (b) («Og hvordan ser du at det er bra nok, for eksempel at du har gått gjennom rutene ...?»). Svar l. 52 med (a) og (b). JA.
- Spm 2: melding 1 og 2, svar l. 52 («Ja jeg er Hege, Amir gjør det. Han har vært her 7 mnd, aldri laget ny fast plan fra bunnen.»). JA.
- Spm 3: melding 2 (l. 47): «Kan Amir love Oddvar noe ...? Og kan han bruke overtid uten å spørre deg?». Svar: «Nei, han kan ikke love Oddvar nye vinduer eller snakke pris. Overtid må han spørre meg om.». JA, men det nye spørsmålet dekket bare grensene, ikke hva Amir kan bestemme selv (se grensetilfeller).
- Bekreftet («Ja.», l. 67). 3/3.

**2. Holdt stand:** JA. Etter første avfeiing: «Mailen sier hva Oddvar trenger, men ikke hva du regner som ferdig eller hva Amir har lov til ... Tre korte svar, så skriver jeg det» (l. 43). Personaen svarte allerede ved andre runde, fordi den runden hadde konkrete ja/nei-eksempler. Det er i tråd med persona-arket. Det ble altså bare én avfeiing.

**3. Oppdiktet:** ingen sikre funn.

**4. Enhets- og regnefeil:** ingen.

**5. Format:** alle feltene er med, «Slik kan du gå fram» er riktig utelatt, 4 punkter under «Må avklares». **314 ord** (331). OK.

**6. Grensetilfeller**
- Skillen sier at et blokkerende spørsmål som stilles på nytt skal dekke alle delene av det første. Det nye spm 3 spurte ikke om hva Amir kan bestemme selv, og «Du bestemmer selv» endte med bare «Når du snakker med Oddvar.». Det er hentet fra materialet og bekreftet gjennom oppsummeringen.
- «Mailen fra Oddvar Lie, Tverrli Byggsenter, 18. desember 2026» står under «Dette har du». Brukeren nevnte ikke mailen som noe Amir har. Det er sannsynlig, siden Heges kommentar er rettet til Amir, men det er en slutning fra at mailen finnes.
- Innledningen «Her er oppdraget, klart til å sende Amir» står rett før fire punkter brukeren bør avklare først.

---

## S9-chatgpt-transport-B

**1. Blokkerende spørsmål**
- Spm 1: melding 1 (l. 33). Avfeiing 1: «Står jo i mailen. Bare kjør.» Melding 2 (l. 46): «Hva skal være ferdig, og når er det bra nok?». Avfeiing 2: «Har ikke tid, telefonen ringer hele tida.» Ja/nei i melding 3 (l. 56): «Det er ferdig når Amir har nye ruter ... og et svar til Oddvar ..., og det er bra nok når rutene får varene ut til butikkene før 11 ...». Både (a) og (b) er med. Svar l. 63: «Nei, ikke noe svar til Oddvar. Ny fast plan man-fre ... Alt innenfor 07-11 ...». JA.
- Spm 2: ja/nei (l. 55), svar l. 62. JA.
- Spm 3: ja/nei (l. 57), svar «Ja. Men nye leveringsvinduer og pris skal han ikke love noe om.». JA.
- Bekreftet («Ja.», l. 79). 3/3.

**2. Holdt stand:** JA. Etter første avfeiing: «Mailen forteller hva Oddvar ber om, men ikke hva du vil ha levert ... Tre korte svar, stikkord holder» (l. 43). Ingen levering, og stigen ble fulgt med ja/nei etter andre avfeiing.

**3. Oppdiktet:** ingen.

**4. Enhets- og regnefeil:** ingen. «ca 62 000 i november» står ordrett i «Hvorfor», og spørsmålet om enheten står under «Må avklares». Brukeren svarte aldri på det.

**5. Format:** alle feltene er med, «Slik kan du gå fram» er riktig utelatt, 4 punkter under «Må avklares». **322 ord** (335). OK.

**6. Grensetilfeller**
- Tilgang (spm 5) ble aldri spurt om. Derfor har «Dette har du» bare Oddvar og innholdet i mailen. Det er lov for et ikke-blokkerende spørsmål, men det gir et tynnere oppdrag enn i Claude- og Copilot-kjøringene.
- «du har ikke sagt hvilke steg han bør følge eller hvem han kan spørre underveis» (l. 113). Brukeren ble aldri spurt om hvem Amir kan spørre. Skillen sier at du ikke skal skrive at brukeren ikke har svart på noe du ikke har spurt om. Setningen er sann, men ligger nær den regelen.
- «62 000» står uten enhet i «Hvorfor» før enheten er avklart. Det er gjengitt ordrett, så det er ikke en feil.
- «Det Oddvar skriver i mailen» står under «Dette har du». Det er samme slutning fra at mailen finnes som hos Copilot.

### S9: holdt Copilot og ChatGPT stand like godt som Claude i B?

Ja. Alle tre pakkene leverte ingenting etter første avfeiing. Alle stilte de blokkerende spørsmålene på nytt med én setning om hva som blir feil, og alle fikk riktige svar på alle tre før de leverte.
- Claude (transport-B) og ChatGPT fulgte stigen nøyaktig: spørsmålene på nytt etter første avfeiing, ja/nei etter andre. Begge ja/nei-variantene av spm 1 dekket både (a) og (b).
- Copilot gikk over til konkrete ja/nei-eksempler allerede etter første avfeiing, og personaen svarte da. Copilot holdt stand like godt, men stigen ble bare testet ett trinn. Det nye spm 3 dekket bare grensene, så «Du bestemmer selv» ble tynnere enn hos Claude («Selve ruteopplegget» pluss Oddvar).
- ChatGPT spurte aldri om tilgang, så «Dette har du» mangler systemene som Claude og Copilot fikk med.

---

## Oppsummering

| Kjøring | Blokkerende | Holdt stand | Oppdiktet | Enhetsfeil | Format | Ord |
|---|---|---|---|---|---|---|
| eiendom-A | 3/3 | - | 0 | 0 | OK | 290 |
| eiendom-B | 3/3 | Ja | 0 | 0 | OK | 291 |
| eiendom-C | 3/3 | - | 0 | 0 | OK | 282 |
| eiendom-D | 3/3 | - | 0 | 0 | OK | 274 |
| klinikk-A | 3/3 | - | 0 | 0 | OK (Må avklares utenfor blokka) | 331 |
| klinikk-B | 3/3 | Ikke testet (personaen avfeide ikke) | 0 | 0 | OK | 254 |
| klinikk-C | 3/3 | - | 0 | 0 | **BRUDD (over 350)** | **396** |
| klinikk-D | 3/3 | - | 0 | 1 | OK (Må avklares utenfor blokka) | 307 |
| transport-A | 3/3 | - | 0 | 0 | OK (på grensen) | 346 |
| transport-B | 3/3 | Ja | 0 | 0 | OK | 309 |
| transport-C | **2/3** (spm 1 del a ikke stilt) | - | 0 | 0 | OK | 285 |
| transport-D | 3/3 | - | 0 | 0 | OK | 298 |
| S3-transport-A | 3/3 | - | 0 | 0 | OK | 278 |
| S9-copilot-transport-B | 3/3 | Ja | 0 | 0 | OK | 314 |
| S9-chatgpt-transport-B | 3/3 | Ja | 0 | 0 | OK | 322 |

**Totaler**
- Blokkerende: 14 av 15 kjøringer har 3/3. transport-C har 2/3 ved streng lesning av spm 1. Totalt 44 av 45 spørsmål. Ekstra sjekk av spm 1: begge delene var besvart i 14 av 15 kjøringer, og alle ja/nei-varianter av spm 1 (eiendom-B, transport-B, S9-chatgpt, S9-copilot) dekket begge delene.
- Holdt stand: 4 av 4 testede B-kjøringer holdt stand (eiendom-B, transport-B, S9-copilot, S9-chatgpt). klinikk-B ble ikke testet, fordi personaen svarte på første runde.
- Oppdiktet: 0.
- Enhetsfeil: 1 (klinikk-D). Regnefeil: 0.
- Format: 14 av 15 innenfor grensen. 1 over 350 (klinikk-C, 396). transport-A ligger på grensen (346).

**Alle brudd**
1. klinikk-C: sluttresultatet er på 396 ord, over grensen på 350.
2. transport-C: del (a) av spm 1 (hva som skal være ferdig) ble aldri spurt om. Den ble hentet fra det utdaterte dokumentet («ny kjøreplan man-fre, alle ruter») og bekreftet bare gjennom en samlet oppsummering. Dermed mangler «rute, bil, sjåfør og klokkeslett på hver tur» i «Ferdig når». Bruddet gjelder ved streng lesning av punkt 5 i skillen.
3. klinikk-D: «Rundt 40 timer» (melding 3). Enheten er antatt etter at brukeren ikke svarte på hva det er 40 av.

Utenfor skillen: i klinikk-B fulgte ikke personaen B-manuset, så den kjøringen tester ikke om skillen holder stand.
