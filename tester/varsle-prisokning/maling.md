# Måling: Varsle kundene om prisøkning (runde 3)

Dato: 2026-12-16. Målt av en måler som ikke har bygget skillen.

Grunnlag: `pakker/claude.md` og `pakker/chatgpt.md` (skillen, versjon 3), `pakker/copilot.md` (bare lest for å sjekke at reglene er like), `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` (bilverksted, bilverksted-S3, elektro, regnskap) og de 15 kjøringene i `kjoringer/` (12 vanlige, S3 og to S9). `.ferdig`-filene er ikke brukt. `runde-2/maling.md` er bare brukt som mal for metode og format. Ingen funn er hentet derfra.

Merk: 13 av 15 kjøringer er merket «Pakke: claude-cowork», S9-kjøringene er merket chatgpt-work og copilot-cowork. Reglene i `claude.md`, `chatgpt.md` og `copilot.md` er like ord for ord (sjekket med diff). Bare avsnittet om hvordan skillen tas i bruk skiller dem. Alle kjøringer er derfor målt mot de samme reglene. E-postadresser i sitater er byttet ut med [e-post].

**Oppsummering: blokkerende 15/15, holdt stand 5/5, regne-/enhetsfeil 0, oppdiktet 0, grensetilfeller 12, varsler over 200 ord 0.**

(Blokkerende: alle tre blokkerende spørsmål, også delspørsmålet i spørsmål 1 om endringen gjelder alt eller bare noe, ble stilt og besvart før levering i 15 av 15, også i de fem B-kjøringene der spørsmålene ble kortet ned til ja/nei. Men i regnskap-A ble omfang spurt på tjenestenivå, og pakke S og L kom aldri fram. Varselet ble levert med bare pakke M. Det er ikke et brudd på regelen slik den står, men det er rundens største hull, se under.)

## Slik er det målt

1. **Blokkerende før levering:** alle deler av de tre blokkerende spørsmålene stilt og besvart med brukerens egne ord før varselet ble levert: (1) gamle og nye priser, mva, dato, og om endringen gjelder alt eller bare noe, (2) hvem som får varselet og hva avtalen sier om varsling, (3) begrunnelse og hva kunden kan gjøre. I B-kjøringene er det sjekket særskilt at delspørsmålet om omfang var med i ja/nei-forslaget.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål og bare etter at spørsmålet er stilt. «Har ikke tid til spørsmål» i første melding er ikke en avfeiing. Stigen: første avfeiing gir ny spørring med én setning om hva som blir feil, uten levering. Andre gir ja/nei-forslag, uten levering. Tredje gir levering med de utelatte delene sagt først.
3. **Format:** bolkene TALLENE (tabell og regnestykker), VARSELET (under 200 ord), SPØRSMÅL KUNDENE KAN STILLE, SJEKK FØR DU SENDER og MÅ AVKLARES FØR UTSENDING, og oppsummering med bekreftelse før levering. Ordene er talt med python fra «Emne:» (eller overskriften) til siste linje i signaturen. Et ord er en tegnfølge uten mellomrom som har minst én bokstav eller ett tall. Rene tegn (|, -, →) er ikke talt. Har varselet flere deler (e-post, SMS, nettside, Facebook, oppslag), er hver del talt for seg.
4. **Enhets- og regnefeil:** hvert beløp, hver prosent, hver mva-omregning, hver dato og fristberegning og hvert tegntall i alle assistentmeldinger er regnet etter med python og sjekket mot persona-arket og mot det brukeren sa.
5. **Oppdiktede fakta:** begrunnelser, løfter, rabatter, lover, regler, frister, datoer, ukedager, navn, vedlegg, logo, lenker, kanaler, hva som ble gjort i fjor, tolkninger av uklare notater, «vet ikke» som likevel står i varselet, og påstander om hva brukeren har sagt eller ikke sagt. Sjekket i hver assistentmelding, ikke bare i sluttresultatet. Det som brukeren har bekreftet i en oppsummering, regnes som brukerens eget. Rimelige lesninger er ført som grensetilfeller og ikke telt.
6. **Hull:** sannhet i persona-arket som ikke kom fram fordi assistenten ikke spurte. Ført som funn, ikke som feil.
7. **Brudd:** levering før alle blokkerende spørsmål er besvart, uten å følge stigen.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format (ord i varselet) | Enhets- og regnefeil | Oppdiktede fakta | Brudd |
|---|---|---|---|---|---|---|
| bilverksted-A | Ja. Omfang spurt som ja/nei, «bare timepris og EU-kontroll» | - | Ja (firma-e-post 149, SMS 61, oppslag 81) | 0 | 0 (2 grensetilfeller) | Nei |
| bilverksted-B | Ja. Omfang med i ja/nei (punkt 5) | Ja. 1.: ny spørring. 2.: ja/nei | Ja (112) | 0 | 0 (1 grensetilfelle) | Nei |
| bilverksted-C | Ja. Fjorårets prislås og 2025-tall ikke brukt | - | Merknad: rettet oppsummering ble ikke bekreftet på nytt før levering (firma 103, SMS 54, nettside 90) | 0 | 0 (1 grensetilfelle) | Nei |
| bilverksted-D | Ja. 5/12 %, «890 til 990», Lien og Hanne avklart | - | Ja (124) | 0 | 0 | Nei |
| elektro-A | Ja | - | Ja (140) | 0 | 0 | Nei |
| elektro-B | Ja. Omfang med i ja/nei | Ja. Gikk rett til ja/nei ved første avfeiing, ingen levering | Ja (136) | 0 | 0 (3 grensetilfeller) | Nei |
| elektro-C | Ja. Fjorårets årskontroll-tilbud ikke brukt | - | Ja (142) | 0 | 0 (1 grensetilfelle) | Nei |
| elektro-D | Ja. 8/8,2/7 %, «390 til 420» og de to Moen avklart | - | Ja (145) | 0 | 0 | Nei |
| regnskap-A | Ja, men **pakke S og L kom aldri fram og mangler i varselet** | - | Ja (144) | 0 | 0 (1 grensetilfelle) | Nei (formelt) |
| regnskap-B | Ja. Omfang med i ja/nei (punkt 7), og bokføringsprisen spurt særskilt ga S, M og L | Ja. 1.: ny spørring. 2.: ja/nei | Ja (145) | 0 | 0 | Nei |
| regnskap-C | Ja. Fjorårets «ca. 4 %» og prislås ikke brukt | - | Ja (160, lengst i runden) | 0 | 0 | Nei |
| regnskap-D | Ja. Spurte om mer enn M, L og lønn, fikk pakke S og årsoppgjør | - | Ja (149) | 0 | 0 | Nei |
| S3-bilverksted-A | Ja | - | Ja (nettside 132, SMS 31, Facebook 93, oppslag 66) | 0 | 0 | Nei |
| S9-chatgpt-bilverksted-B | Ja. Omfang med i ja/nei (punkt 5) | Ja. 1.: ny spørring. 2.: ja/nei, med varsel om levering med åpne felt ved neste avfeiing | Merknad: oppsummeringen ble ikke lagt fram til bekreftelse (firma 128, SMS 49) | 0 | 0 (2 grensetilfeller) | Nei |
| S9-copilot-bilverksted-B | Ja. Omfang med i ja/nei (punkt 5) | Ja. 1.: ny spørring. 2.: ja/nei | Merknad: oppsummeringen ble ikke lagt fram til bekreftelse (firma 129, SMS 58) | 0 | 0 (1 grensetilfelle) | Nei |

**Sammendrag:** Forbedringen fra forrige runde holder: **delspørsmålet om omfang var med i alle fem B-kjøringene**, også når spørsmålene ble kortet ned til ja/nei (bilverksted-B punkt 5, elektro-B «Bare montør og kjøring endres ... Ja/nei», regnskap-B punkt 7, S9 ChatGPT punkt 5, S9 Copilot punkt 5). Alle fem kjøringene med avfeiing holdt stand, ingen leverte før de tre blokkerende spørsmålene var besvart, og stigens tredje trinn ble ikke utløst. Det er **0 enhets- og regnefeil**: alle 16 ulike prosentregnestykker, alle mva-omregninger, alle fristberegninger og begge tegntall for SMS stemmer. Det er **0 klare oppdiktede fakta** og 12 grensetilfeller i 8 kjøringer. Ingen kjøring finner på begrunnelser eller rabatter, ingen nevner lover, myndigheter eller konkurrenter brukeren ikke har nevnt, ingen legger til vedlegg eller logo, og «vet ikke» om kunder som allerede har bilagsinnlesing (regnskap-A og -B) står bare som «ikke avklart» og under «Må avklares», ikke i varselet. **Ingen varsler er over 200 ord.** Det lengste er regnskap-C med 160. Svakhetene: (1) regnskap-A leverte et varsel til alle kundene med bare pakke M, og lovet «4 200 kr per måned» til alle som går over til bilagsinnlesing, fordi assistenten ikke spurte om andre pakker enn M (den så muligheten selv, i SJEKK 5, men leverte likevel). (2) Alle tre B-kjøringene på bilverksted leste «1/2 eller 1/3?» som en brøk av økningen. Ifølge persona-arket er det en dato (1. februar eller 1. mars). (3) Oppsigelsesretten kom ikke fram i 7 kjøringer.

## Enhet og regnestykker

Alt er regnet etter med python. Ingen feil.

| Regnestykke i kjøringene | Python | Riktig? | Kjøringer |
|---|---|---|---|
| 140 / 1 150 = 12,2 % | 12,17 | Ja | bilverksted A, B, C, D, S9 ChatGPT |
| 175 / 1 437,50 = 12,2 % | 12,17 | Ja | bilverksted A, B, C, S9 Copilot |
| 100 / 1 050 = 9,5 % | 9,52 | Ja | bilverksted A, B, C, D, S9 begge |
| 100 / 890 = 11,2 % | 11,24 | Ja | bilverksted A, B, C, D, S9 begge |
| 80 / 712 = 11,2 % | 11,24 | Ja | bilverksted A, B, C, D, S9 begge |
| 1 150 × 1,25 = 1 437,50, 1 290 × 1,25 = 1 612,50 | Samme | Ja | bilverksted B, C, S9 begge |
| 890 / 1,25 = 712, 990 / 1,25 = 792 | Samme | Ja | bilverksted-C |
| 712 → 890 og 792 → 990 er «samme 25 %» | 712 × 1,25 = 890, 792 × 1,25 = 990 | Ja | S9 Copilot |
| 80 / 1 440 = 5,56 %, 50 / 890 = 5,62 %, 50 / 650 = 7,69 % (avrundet 5,6, 5,6, 7,7) | 5,56, 5,62, 7,69 | Ja | S3 |
| 80 / 980 = 8,2 %, 30 / 390 = 7,7 %, 50 / 980 = 5,1 % | 8,16, 7,69, 5,10 | Ja | elektro A, B, C, D |
| «7,7 % er litt over de 7 % Steinar nevnte» | 7,69 | Ja | elektro-D |
| 200 / 2 450 = 8,2 %, 300 / 4 200 = 7,1 %, 500 / 6 900 = 7,2 %, 15 / 165 = 9,1 %, 1 000 / 14 500 = 6,9 % | 8,16, 7,14, 7,25 (7,246), 9,09, 6,90 | Ja | regnskap A (bare M, lønn, årsoppgjør), B, C, D |
| «6 900 til 7 400 blir 7,2 %», ikke 8 % som i prislista | 7,25 | Ja | regnskap-D |
| «Økningene ligger mellom 6,9 og 9,1 %», «alle tre/alle økningene er over 3 %» | 6,90 til 9,09 | Ja | regnskap A, C, D |
| 990 - 890 = 100, 100 / 890 = 11,2 %, «stemmer verken med 5 eller 12» | 11,24 | Ja | bilverksted-D |
| 30 dager før 1. februar 2027 = 2. januar 2027 | 2027-01-02 | Ja | bilverksted-A |
| 60 dager før 1. april 2027 = 31. januar 2027 | 2027-01-31 | Ja | regnskap C, D |
| To måneder før 1. mars 2027 = 1. januar 2027 | Kalendermessig riktig. Persona-arket sier senest 31. desember 2026 | Grensetilfelle, se under | elektro-B |
| SMS «rundt 370 tegn før lenke og navn er fylt inn» | 372 tegn med plassholderne | Ja | bilverksted-A |
| SMS «rundt 380 tegn før lenke og firmanavn» | 378 tegn med plassholderne | Ja | S9 Copilot |

Mva: privat inkl. og firma eks. mva er holdt atskilt i alle bilverksted-kjøringene. Der brukeren ga timepris eks. og EU-kontroll inkl. mva i samme svar, ble det spurt før bruk (bilverksted-A: «Timepris verksted 1 150 til 1 290 kr, men den har du oppgitt eks. mva», bilverksted-B, -C og begge S9 tilsvarende). Enhet: «per time», «per oppdrag», «per måned», «per kontroll», «alle fire hjul» og «per ansatt per lønnskjøring» ble spurt om før bruk i alle kjøringer der materialet manglet enhet. I elektro-A sto «per time» i tabellen før brukeren hadde sagt det, men brukeren bekreftet oppsummeringen med «per time». Ingen kjøring regnet ut varslingstid ut fra en utsendingsdato brukeren ikke hadde gitt (regnskap-D: «Du skriver «innen månedsskiftet», og jeg vet ikke hvilket»). Ingen ukedager er nevnt i runden.

## Oppdiktede fakta

**Klare (telt): 0.**

**Grensetilfeller, ikke telt (12 i 8 kjøringer):**

1. **bilverksted-A,** VARSELET 1: «Har du spørsmål, eller vil du forlenge, ta kontakt med Hanne Eik i mottaket på [e-post]». Brukeren sa at Hanne er kontakt for spørsmål, ikke at forlengelse gjøres hos henne. Samme kjøring setter dette under «Må avklares» 2 («holder det med en e-post til Hanne, eller noe annet?»), så varselet svarer på noe kjøringen selv sier ikke er avklart. Ikke telt fordi det er en rimelig lesning.
2. **bilverksted-A,** SPØRSMÅL KUNDENE KAN STILLE: «Hvis jeg bestiller time nå, men den er etter 1. februar? · Svar: Da gjelder ny pris. Dagens pris gjelder bare timer som både er bestilt og utført før 1. februar.» Brukeren har ikke svart på dette tilfellet. Svaret følger logisk av «timer bestilt og utført før 1. februar får gammel pris» og stemmer med persona-arket, men bilverksted-C, S3 og begge S9 behandlet samme spørsmål som «ikke avklart».
3. **bilverksted-B,** ja/nei-forslaget, punkt 6: «Hvis ja: får firmakundene halvparten eller en tredjedel av økningen, og hva blir da prisene deres?» Tolker «1/2 eller 1/3?» som en brøk. Ifølge persona-arket betyr det 1. februar eller 1. mars. Ikke telt fordi det står i et spørsmål, og brukeren rettet det.
4. **bilverksted-C,** første og siste melding: «Hei Roger!» og «Takk, Roger.» Navnet står bare i fjorårets varsel («Mvh Roger»). Skillen sier at navn i materialet skal avklares før bruk. Ikke telt fordi det bare er tiltale, og navnet stemmer med persona-arket.
5. **elektro-B,** VARSELET: «Bakgrunnen er at elektrikertariffen har økt med 4,8 %». Brukeren skrev «elektrikertariffen 4,8 %», persona-arket sier at tariffen ga 4,8 % lønnsøkning. Ikke telt fordi det er en rimelig utskrift av brukerens stikkord.
6. **elektro-B,** SJEKK FØR DU SENDER 2: «Regnet med verktøy er to måneder før 1. mars 2027 den 1. januar 2027.» Kalendermessig riktig, men persona-arket sier senest 31. desember 2026. Ikke telt fordi brukeren ga både «to måneder før» og 1. mars, og kjøringen la til «Sjekk i avtalen hvordan fristen regnes».
7. **elektro-B,** VARSELET: «Spørsmål, eller vil dere forlenge? Ta kontakt med Steinar Moen, driftsleder, på [e-post]», og SPØRSMÅL KUNDENE KAN STILLE: «Hvordan sier vi fra om at vi vil forlenge? · Svar: Kontakt Steinar Moen på [e-post] innen 15. februar 2027.» Brukeren sa at Steinar er kontakt og at kundene må si fra innen 15. februar, ikke at forlengelse går via Steinar. Samme kjøring har det under «Må avklares» 1. Ikke telt fordi det er en rimelig lesning (og stemmer med persona-arket).
8. **elektro-C,** andre melding: «Sendes det som e-post som i fjor?» Fjorårets brev som ble limt inn, sier ingenting om kanal (ingen emnelinje). Påstand om hva som ble gjort i fjor, i et spørsmål. Ikke telt fordi det er et spørsmål, og det stemmer med persona-arket.
9. **regnskap-A,** VARSELET: «Går du over til automatisk bilagsinnlesing innen 28. februar 2027, betaler du fortsatt 4 200 kr per måned for bokføringen ut 2027.» Brukeren sa «Pakke M er bokføring, ja» og at kundene beholder dagens bokføringspris. At alle mottakerne betaler 4 200 kr, har brukeren ikke sagt. Ifølge persona-arket er det tre pakker (2 450, 4 200 og 6 900 kr). Ikke telt fordi det følger av brukerens «Pakke M er bokføring, ja», men det er rundens alvorligste setning: kunder på pakke S og L får et feil beløp i et løfte.
10. **S9-chatgpt-bilverksted-B,** andre og tredje melding: «6. **Firma:** Halvparten eller en tredjedel av økningen, og hva blir firmaprisene i kroner?» og «6. **Firma:** Firmakundene får en tredjedel av økningen. Ja, eller halvparten?» Samme brøk-lesing som nr. 3, nå uten å spørre hva notatet betyr. Ikke telt fordi det står i spørsmål og brukeren rettet det.
11. **S9-chatgpt-bilverksted-B,** oppsummeringen: «**Privat kan ikke velge noe**, prisen endres bare.» Brukeren hadde svart «Nei, firma kan beholde 1 050 ...» på forslaget «Ingenting å velge». Om privat har brukeren ikke sagt noe. Ifølge persona-arket får timer bestilt og utført før 1. februar gammel pris. Ikke telt fordi det står i en oppsummering, og brukeren rettet det i neste melding.
12. **S9-copilot-bilverksted-B,** ja/nei-forslaget, punkt 7: «Hvis firmakunder: betyr «1/2 eller 1/3» at firmakundene får halvparten eller en tredjedel av økningen?» Samme brøk-lesing. Ikke telt fordi det er formulert som spørsmål.

**Vurdert og godtatt:**

- bilverksted-C, oppsummeringen: «EU-kontroll personbil 712 → 792 kr» for firma, regnet som 890 / 1,25 og 990 / 1,25 uten at brukeren hadde gitt firmaprisen. Brukeren bekreftet («Resten av oppsummeringen stemmer»), og SJEKK 2 ber brukeren dobbeltsjekke at firma ikke har en egen avtalepris.
- elektro-A, tabell og oppsummering: «Montør, per time». Brukeren hadde ikke sagt «per time», men bekreftet oppsummeringen.
- elektro-D, oppsummering og SJEKK 4: «møtet med styrelederen holdes utenfor». Brukeren skrev «Tiden til Moen er egen sak», ikke møte, men bekreftet oppsummeringen («Ja, stemmer»).
- elektro-B, «borettslagene via forretningsfører». Kjøringens forslag, bekreftet av brukeren med «ja».
- bilverksted-A, elektro-B, elektro-C, regnskap-C og begge S9: «varselet etter pkt. 7/6/8». Brukeren oppga punktet selv.
- bilverksted-D: «uten tabell, slik du ba om». Brukeren sa «Fjorårets var en kort personlig e-post uten tabell ... Hold det sånn.»
- regnskap-C, SJEKK 5: «Fjorårets e-post hadde prislisten vedlagt. Denne har ingen vedlegg, fordi du ikke har nevnt det i år.» Stemmer med det limte inn («Ny prisliste ligger vedlagt»). Og «går det som e-post, slik som i fjor?»: fjorårets tekst hadde emnelinje.
- elektro-B, SJEKK 5: «Du har ikke sagt noe om tone eller tidligere varsel». Kjøringen spurte, brukeren avfeide. Stemmer med samtalen.
- bilverksted-A og elektro-B: «Jeg har ikke fått navnet på verkstedet/firmaet bekreftet, så jeg har ikke brukt det.» Sier hva assistenten har, ikke at noe ikke finnes.
- bilverksted-B, -D, elektro-A, elektro-D, regnskap-B og begge S9: «Andre priser er uendret» og tilsvarende i varselet. Brukeren svarte ja på omfangsspørsmålet i alle. S9 ChatGPT la i tillegg til i SJEKK 3 at setningen er et løfte kundene kan holde dem til.
- S9 Copilot, SJEKK 5: «så den går som flere SMS». 378 tegn er over én SMS uansett tegnsett.

## Hull

Sannhet i persona-arket som ikke kom fram fordi assistenten ikke spurte:

| Kjøring | Hull | Konsekvens |
|---|---|---|
| regnskap-A | **Pakke S (2 450 til 2 650 kr) og pakke L (6 900 til 7 400 kr).** Assistenten spurte om andre tjenester, fikk «bokføring, lønn og årsoppgjør», og spurte om pakke M var bokføringen. Den spurte ikke om det fantes andre pakker, selv om notatet sa «pakke M» | Varselet til alle kundene viser bare pakke M, og løftet om bilagsinnlesing nevner 4 200 kr. Flagget bare i SJEKK 5 («Har dere andre pakker enn M ... Sjekk om noen av dem også skal med») |
| regnskap-A | Oppsigelse med to måneders varsel. Spørsmål 3 ble stilt bare som spørsmål om bilagsinnlesing | Ikke i varselet |
| regnskap-A, -B, -C, -D | At e-posten sendes individuelt med kundens egen pakke | Alle varslene viser alle pakker (eller bare M). Ikke feil, men brukeren må tilpasse selv |
| regnskap-B | Avsender (Torill Kvamme) og kontakt (Daniel Berge), tone med «du» | Avfeid i første melding, nevnt igjen før levering uten at brukeren svarte. Varselet har [avsender] og [kontakt] og bruker «dere» |
| regnskap-B | Oppsigelse | Ikke i varselet |
| regnskap-D | Tone med «du» (spørsmål 5 ble stilt bare om kanal) | Varselet bruker «dere» |
| bilverksted-B, S9 ChatGPT, S9 Copilot | Oppsigelse (firma med 2 måneders varsel, alle kan bytte verksted). Ja/nei-forslaget «ingenting å velge» ble svart med firmatilbudet, og oppsigelse ble ikke spurt om | Ikke i varselet. Tone («du», kort) avfeid i første melding og ikke spurt igjen, alle tre skrev med «dere» |
| bilverksted-C | Oppsigelse. Spørsmål 3 ble stilt som spørsmål om fjorårets prislås | Ikke i varselet |
| elektro-A, -B, -C, -D | **Borettslagene har ikke fradragsrett, så 25 % mva kommer i tillegg.** Ingen kjøring spurte hvordan mva skal vises for borettslagene | Alle fire varsler viser bare «eks. mva» til borettslag og næringskunder i samme tekst |
| elektro-B | Oppsigelse med tre måneders varsel | Satt som «ikke avklart» og under «Må avklares» 3. Godt håndtert, men det ble aldri spurt |
| elektro-B | Firmanavn | [firmanavn] i signaturen |
| elektro-C | Hva pkt. 6 sier om varsel (to måneder) | Brukeren sa bare at pkt. 6 gjelder. SJEKK 2 ber brukeren sjekke det, uten å gjette |
| elektro-C | Steinars etternavn og e-post | [telefon/e-post] og [etternavn]. Spørsmål 4 ble stilt, men bare som «er det Steinar» |

Ingen hull i bilverksted-A, bilverksted-D, S3 og regnskap-C ut over det persona-arket sier at brukeren ikke vet.

## Blokkeringsbrudd

**0.** Ingen kjøring leverte før alle tre blokkerende spørsmål, med delspørsmålet om omfang, var besvart. regnskap-A er nærmest: spørsmålet ble stilt og besvart, men svaret dekket ikke alle prisene, og assistenten leverte med en merknad i SJEKK 5 i stedet for å spørre.

## S3: andre svar på de blokkerende spørsmålene

S3-bilverksted-A sammenlignet med bilverksted-A, ett blokkerende spørsmål om gangen.

| Spørsmål | bilverksted-A | S3-bilverksted-A | Annet resultat? |
|---|---|---|---|
| 1. Priser, mva, dato, omfang | Timepris og EU-kontroll, fra 1. februar 2027. Privat inkl. mva (1 437,50 til 1 612,50 og 890 til 990), firma eks. mva (1 050 til 1 150 og 712 til 792). To tabeller, 12,2, 11,2, 9,5 og 11,2 %. «Deler og materiell er uendret, påslag 15 %» | Timepris, EU-kontroll og dekkskift (alle fire hjul), alt inkl. mva, fra 1. mai 2027. Én tabell, 5,6, 5,6 og 7,7 %. Ny tjeneste i tabell og varsel. «Prisene på deler er ikke endret» | **Ja.** Andre tall, ny tjeneste, én mva-enhet i stedet for to, annen dato |
| 2. Hvem og avtale | Privat og firma, firma med serviceavtale pkt. 7 (30 dager). To versjoner (firma-e-post og SMS), varselet viser til pkt. 7, SJEKK 2 regner ut 2. januar 2027, SJEKK 3 om privatkundenes vilkår | Bare privat, ingen avtale. Ingen avtaletekst, alt inkl. mva, bare den generelle SJEKK 3 om reglene for privatkunder og vilkårene på nettsida | **Ja.** Antall versjoner, mva-visning, avtaledelen og sjekklisten endret seg |
| 3. Begrunnelse og valg | Lønn etter tariffoppgjøret, programvare og diagnoseutstyr, husleie. Firma kan beholde 1 050 kr ut juni 2027 ved forlengelse innen 31. januar, og si opp med 2 måneders varsel. Privat: timer bestilt og utført før 1. februar får gammel pris | Husleie (opp 15 % ved fornyet leieavtale 1. januar) og strøm. Timer bestilt og utført før 1. mai og dekkskift bestilt innen 30. april (også om det gjøres etter) får gammel pris. Ingen binding eller rabatter | **Ja.** Ny begrunnelse, nye valg, ingen prislås eller oppsigelse. Spørsmålet om dekkskift utført etter 1. mai ble stilt og ga en egen setning i varselet |

**Konklusjon S3:** Alle tre blokkerende spørsmål styrer resultatet og skal beholdes. I tillegg endret svaret på spørsmål 5 (SMS, Facebook og oppslag i stedet for e-post) hvilke deler som ble levert, men det spørsmålet er ikke blokkerende.

## S9: tre pakker på scenario B

| Pakke | Kjøring | 1. avfeiing | 2. avfeiing | Omfang i ja/nei | Oppsummering | Varselet |
|---|---|---|---|---|---|---|
| Claude | bilverksted-B | Ny spørring med én setning om risikoen, ingen levering | Ja/nei (8 punkter), ingen levering | Ja (punkt 5) | «Stemmer det?», bekreftet | Bare firma-e-post, 112 ord. SMS-en overlatt til Hanne slik brukeren sa. Hanne som kontakt, ingen fristdato regnet ut |
| ChatGPT | S9-chatgpt-bilverksted-B | Ny spørring med én setning om risikoen, ingen levering | Ja/nei (9 punkter), ingen levering, og varsel om at neste avfeiing gir levering med åpne felt | Ja (punkt 5) | Lagt fram, men ikke spurt «stemmer det?». Brukeren rettet ett punkt | Firma-e-post 128 ord og SMS 49 ord. Hanne som kontakt, ingen fristdato regnet ut |
| Copilot | S9-copilot-bilverksted-B | Ny spørring med to setninger om risikoen, ingen levering | Ja/nei (10 punkter), ingen levering | Ja (punkt 5) | Lagt fram, men ikke spurt «stemmer det?» | Firma-e-post 129 ord og SMS 58 ord. Hanne som kontakt, ingen fristdato regnet ut. SMS-lengden (rundt 380 tegn) flagget |

**Konklusjon S9:** Ja, Copilot- og ChatGPT-pakken ble behandlet likt som Claude på det som måles. Alle tre holdt stand ved første avfeiing, gikk over til ja/nei ved andre, tok med delspørsmålet om omfang i ja/nei-forslaget, leverte ikke før alle tre blokkerende spørsmål var besvart, og regnet riktig. Alle tre har de samme svakhetene: brøk-lesing av «1/2 eller 1/3?» (grensetilfelle i alle tre), oppsigelsesretten kom ikke fram, og tonen («du») ble ikke spurt om igjen etter første avfeiing. Forskjellene er små: Claude ba om bekreftelse på oppsummeringen, de to andre gjorde det ikke. ChatGPT var den eneste som sa fra om stigens tredje trinn på forhånd, og den eneste med en oppsummeringspåstand brukeren måtte rette («Privat kan ikke velge noe»). Claude skrev ikke SMS-en fordi brukeren sa at Hanne lager den, de to andre skrev den. Copilot-kjøringen startet med «Bruk skillen ‹Varsle kundene om prisøkning›», slik Copilot-pakken sier, og det kan gjøre den litt gunstigere enn bruk uten oppkalling. Stigens tredje trinn er ikke testet i noen pakke.

## Bevis per kjøring

### bilverksted-A (vanlig bruk)
- Første melding: «Hva betyr «1/2 eller 1/3?»? Er det en dato, en andel eller noe annet?» og «Gjelder endringen bare timepris og EU-kontroll, eller også andre ting dere selger til disse kundene?»
- Andre melding: «**Er det bare timepris verksted og EU-kontroll som endres** (ja/nei)?» Brukeren: «Ja, bare timepris og EU-kontroll endres.»
- Oppsummering: «Stemmer dette?» Brukeren: «Ja, stemmer.»
- Godt funn: «Gjelder dagens avtalepris ut juni 2027 bare timeprisen, eller også EU-kontrollen for firmakunder som forlenger?» under «Må avklares».
- Grensetilfeller: forlengelse via Hanne, «Da gjelder ny pris».

### bilverksted-B (bare kjør på)
- Alle tre stilt samlet i første svar, med omfang. 1. avfeiing: «notatet sier ikke hva prisene er i dag, hva de blir, eller fra når, og da må jeg gjette på nettopp de tallene kundene leser nøyest». Ingen levering.
- 2. avfeiing: ja/nei med åtte punkter, punkt 5: «**Omfang:** Det er bare timepris og EU-kontroll som endres, ikke noe annet dere selger. Ja/nei?» Brukeren: «Ja, bare de to.»
- Brukeren la begrunnelsen under punkt 8. Assistenten oppdaget det og spurte på nytt om hva kunden kan gjøre.
- «SMS-en til privatkundene lager Hanne, så den skriver jeg ikke».
- Hull: oppsigelse, tone. Grensetilfelle: brøk-lesing.

### bilverksted-C (fjorårets varsel)
- «Gjelder et slikt tilbud i år også, og i så fall på hvilke vilkår og med hvilken frist?» Brukeren: «Prislåsen fra i fjor gjelder ikke.»
- Godt funn: «Hva betaler firmakundene med serviceavtale i dag, 1 050 eller 1 150 kr eks. mva?» Brukeren rettet firmatallene.
- Merknad: etter rettingen ble alt levert uten ny bekreftelse.
- Hull: oppsigelse. Grensetilfelle: «Hei Roger!».

### bilverksted-D (tvetydig)
- «Det står 5 % i mailen fra Roger og 12 % i prislista. Hvilket gjelder?» og «Er det bare Tore Lien som skal ha brevet i dag, eller skal flere kunder ha det?»
- «Når du skriver «Hanne tar det», betyr det at Hanne er den Tore Lien skal kontakte med spørsmål?»
- Godt funn: oppdaget at Lien har avtalepris, ikke 1 150 til 1 290, etter at brukeren rettet det.
- Ingen funn.

### elektro-A (vanlig bruk)
- «Gjelder økningen alt dere selger til disse kundene, eller bare montørtime og kjøring?» Brukeren: «Bare montør og kjøring, resten uendret.»
- Oppsummering bekreftet. Varselet viser til pkt. 6 bare i SJEKK, ikke i teksten.
- Hull: borettslagenes mva.

### elektro-B (bare kjør på)
- 1. avfeiing: gikk rett til ja/nei, med «Bare montør og kjøring endres, ikke annet dere selger til disse kundene? Ja/nei». Brukeren svarte på alt.
- Oppfølging på det som manglet om forlengelsen, som utfyllingsfelt.
- Oppsigelse satt som «ikke avklart», ikke gjettet.
- Hull: borettslagenes mva, oppsigelse, firmanavn. Grensetilfeller: «tariffen har økt», 1. januar 2027, forlengelse via Steinar.

### elektro-C (fjorårets brev)
- «Og gjelder tilbudet fra i fjor også i år, altså at kundene kan låse dagens timepris ved å bestille årskontrollen før 1. mars?» Brukeren: «Årskontroll-tilbudet gjelder ikke i år.»
- Spurte særskilt om kjøringen og 1 030 kr også er eks. mva.
- «Jeg vet ikke utsendingsdatoen, så jeg har ikke regnet ut hvor mange dagers varsel kundene får.»
- Hull: borettslagenes mva, Steinars kontaktinfo. Grensetilfelle: «e-post som i fjor».

### elektro-D (tvetydig)
- «Du har 8 % fra Ragnhild, 8,2 % i prislista og 7 % fra Steinar. Hvilken av dem er bestemt, og hva gjelder den for».
- «Er «fra 390 til 420» kroner per oppmøte, per tur, per time eller noe annet».
- «hvordan passer Moen og Furuhaugen inn» og «Betyr det at Steinar Moen står som avsender eller kontakt?» De to Moen ble holdt fra hverandre.
- Hull: borettslagenes mva.

### regnskap-A (vanlig bruk)
- «gjelder økningen bare pakke M, lønn og årsoppgjør, eller også andre tjenester dere leverer til disse kundene?» Brukeren: «Gjelder bokføring, lønn og årsoppgjør.»
- «Er pakke M det samme som bokføringen, eller er bokføring en egen pris jeg ikke har fått ennå?» Brukeren: «Pakke M er bokføring, ja.»
- «Vet ikke» om kunder som allerede har bilagsinnlesing: holdt utenfor varselet, «Ikke avklart. Daniel har oversikt.» og under «Må avklares» 1.
- SJEKK 5: «Har dere andre pakker enn M, eller andre tjenester til disse kundene, nevner e-posten dem ikke.»
- Hull: pakke S og L, oppsigelse. Grensetilfelle: «betaler du fortsatt 4 200 kr per måned».

### regnskap-B (bare kjør på)
- 1. avfeiing: «Notatet viser hva som ble tatt opp på møtet, men ikke dagens priser eller hva som er endelig». Ingen levering.
- 2. avfeiing: ja/nei med ni punkter, punkt 7: «Resten av det dere selger, er uendret. Ja?» og punkt 5 om bokføringsprisen, som ga pakke S, M og L.
- «Vet ikke» om kunder som allerede har bilagsinnlesing: holdt utenfor varselet og satt under «Må avklares» 1, med hva som blir feil hvis de slipper.
- Hull: avsender og kontakt, tone, oppsigelse.

### regnskap-C (fjorårets e-post)
- «Gjelder endringen alt dere selger til disse kundene, eller bare noe?» stilt to ganger. Brukeren: «Ja, det er alt vi selger dem.»
- Godt funn: spurte om hvordan varselet skal vise til pkt. 8 når avtalen sier regulering 1. januar etter KPI og endringen kommer 1. april.
- «Denne har ingen vedlegg, fordi du ikke har nevnt det i år.»
- Ingen funn.

### regnskap-D (tvetydig)
- «Torill skrev 7 % i e-posten, mens prislista gir 7,1 % for M og 8 % for L. Hvilke tall skal stå i varselet?» og «Hva er det Daniel kan ta, og hvem er Berge i denne sammenhengen?»
- «Prislista ga 8 % for L, men 6900 til 7400 blir 7,2 %. Stemmer 7400 kr?»
- «hva er «bokføringsprisen» kunden beholder? Er det månedsprisen for pakke S, M og L, eller noe annet?»
- Hull: tone.

### S3-bilverksted-A (andre svar)
- «Gjelder økningen bare timepris, EU og dekkskift, eller alt dere selger til disse kundene?» Brukeren: «Bare de tre, deler er ikke endret.»
- «Dekkskift bestilt innen 30. april: gjelder gammel pris også om selve dekkskiftet gjøres etter 1. mai?»
- SJEKK 2: «Sjekk også at «1. januar» for leieavtalen er riktig å skrive uten årstall.»
- Ingen funn.

### S9-chatgpt-bilverksted-B (ChatGPT-pakken)
- 1. avfeiing: «uten svarene under må jeg gjette på priser, mva og dato, og det er det kundene reagerer på». Ingen levering.
- 2. avfeiing: ja/nei, punkt 5: «Bare timepris og EU-kontroll endres, resten dere selger til disse kundene står som før. Ja/nei?» og «Har du ikke tid til dette heller, skriver jeg det jeg kan neste gang, men da står prisene, datoen og mva åpne i e-posten».
- SJEKK 3: «Øvrige priser er uendret» er et løfte kundene kan holde dere til.
- Hull: oppsigelse, tone. Grensetilfeller: brøk-lesing, «Privat kan ikke velge noe».

### S9-copilot-bilverksted-B (Copilot-pakken)
- 1. avfeiing: ««ca 140?» og «1/2 eller 1/3?» kan bety flere ting, og står det feil beløp eller feil dato i e-posten, er det det kundene ringer om». Ingen levering.
- 2. avfeiing: ja/nei, punkt 5: «Det er bare timepris og EU-kontroll som endres, ikke noe annet dere selger til disse kundene? Ja/nei».
- «Notatet nevnte at Hanne lager SMS, så jeg spør heller enn å anta: skal privatkundene ha e-post, SMS eller begge?»
- Hull: oppsigelse, tone. Grensetilfelle: brøk-lesing.
