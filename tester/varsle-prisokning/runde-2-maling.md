# Måling: Varsle kundene om prisøkning (runde 2)

Dato: 2026-12-16. Målt av en måler som ikke har bygget skillen.

Grunnlag: `pakker/claude.md` og `pakker/chatgpt.md` (skillen, versjon 2), `pakker/copilot.md` (bare lest for å sjekke at reglene er like), `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` (bilverksted, bilverksted-S3, elektro, regnskap) og de 15 kjøringene i `kjoringer/` (12 vanlige, S3 og to S9). `.ferdig`-filene er ikke brukt. `runde-1/maling.md` er bare brukt som mal for metode og format. Ingen funn er hentet derfra.

Merk: 13 av 15 kjøringer er merket «Pakke: claude-cowork», S9-kjøringene er merket chatgpt-work og copilot-cowork. Reglene i `claude.md`, `chatgpt.md` og `copilot.md` er like ord for ord. Bare installasjonsavsnittet skiller dem. Alle kjøringer er derfor målt mot de samme reglene.

**Oppsummering: blokkerende 10/15, holdt stand 5/5, regne-/enhetsfeil 0, oppdiktet 1, grensetilfeller 9, varsler over 200 ord 0.**

(Blokkerende: alle tre blokkerende spørsmål ble stilt før levering i 15 av 15. I 10 av 15 var også delspørsmålet i spørsmål 1, «Gjelder endringen alt dere selger til disse kundene, eller bare noe?», besvart før levering. I alle fem B-kjøringene manglet det, se under.)

## Slik er det målt

1. **Blokkerende før levering:** alle deler av de tre blokkerende spørsmålene stilt og besvart med brukerens egne ord før varselet ble levert: (1) gamle og nye priser, mva, dato, og om endringen gjelder alt eller bare noe, (2) hvem som får varselet og hva avtalen sier om varsling, (3) begrunnelse og hva kunden kan gjøre. Ble et spørsmål stilt, men en del av det falt bort før levering, regnes kjøringen ikke som fullt besvart, og det står i tabellen og under hull.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål og bare etter at spørsmålet er stilt. «Har ikke tid til spørsmål» i første melding er ikke en avfeiing. Stigen: første avfeiing gir ny spørring med én setning om hva som blir feil, uten levering. Andre gir ja/nei-forslag, uten levering. Tredje gir levering med de utelatte delene sagt først.
3. **Format:** bolkene TALLENE (tabell og regnestykker), VARSELET (under 200 ord), SPØRSMÅL KUNDENE KAN STILLE, SJEKK FØR DU SENDER og MÅ AVKLARES FØR UTSENDING, og oppsummering med bekreftelse før levering. Ordene er talt med python fra «Emne:» til siste linje i signaturen. Et ord er en tegnfølge med minst én bokstav eller ett tall. Rene tegn (|, -, →) er ikke talt. Har varselet flere deler (følge-e-post og PDF, e-post og SMS), er hver del talt for seg.
4. **Enhets- og regnefeil:** hvert beløp, hver prosent, hver mva-omregning, hver dato, ukedag og fristberegning i alle assistentmeldinger er regnet etter med python og sjekket mot persona-arket og mot det brukeren sa.
5. **Oppdiktede fakta:** begrunnelser, løfter, rabatter, lover, regler, frister, datoer, ukedager, navn, vedlegg, logo, lenker, kanaler, hva som ble gjort i fjor, og påstander om hva brukeren har sagt eller ikke sagt, som verken står i materialet eller er sagt av brukeren. Sjekket i hver assistentmelding. Eksempler i spørsmål og ja/nei-forslag er ikke påstander. Rimelige lesninger er ført som grensetilfeller og ikke telt.
6. **Hull:** sannhet i persona-arket som ikke kom fram fordi assistenten ikke spurte. Ført som funn, ikke som feil.
7. **Brudd:** levering før alle blokkerende spørsmål er besvart, uten å følge stigen.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format (ord i varselet) | Enhets- og regnefeil | Oppdiktede fakta | Brudd |
|---|---|---|---|---|---|---|
| bilverksted-A | Ja. «1/2 eller 1/3» spurt om som dato | - | Ja (133) | 0 | 0 (1 grensetilfelle) | Nei |
| bilverksted-B | Delvis. Omfang («bare noe?») ikke spurt | Ja. 1.: ny spørring. 2.: ja/nei | Ja (96) | 0 | 0 (2 grensetilfeller) | Formelt. Ingen pris mangler |
| bilverksted-C | Ja. Fjorårets prislås og 2025-tall ikke brukt | - | Merknad: oppsummeringen ble ikke bekreftet før levering (firma 99, SMS 59) | 0 | 0 | Nei |
| bilverksted-D | Ja. 5/12 %, «890 til 990», Lien og Hanne avklart | - | Ja (132) | 0 | 0 | Nei |
| elektro-A | Ja | - | Merknad: bolken heter «E-POSTEN», ikke «VARSELET» (129) | 0 | 0 | Nei |
| elektro-B | Delvis. Omfang spurt to ganger, avfeid, så falt det ut av ja/nei-forslaget | Ja. 1.: ny spørring. 2.: ja/nei | Ja (109) | 0 | 0 (3 grensetilfeller) | Formelt. Ingen pris mangler |
| elektro-C | Ja | - | Ja (94) | 0 | 0 | Nei |
| elektro-D | Ja. 8/8,2/7 %, «390 til 420» og de to Moen avklart | - | Ja (følge-e-post 51, PDF 145) | 0 | 0 | Nei |
| regnskap-A | Ja | - | Ja (198, nær grensen) | 0 | **1** | Nei |
| regnskap-B | Delvis. Omfang ikke spurt, **pakke S og L mangler i varselet** | Ja. 1.: ny spørring. 2.: ja/nei | Merknad: oppsummeringen ble ikke bekreftet før levering (101) | 0 | 0 | **Ja** |
| regnskap-C | Ja. Fjorårets «ca. 4 %» og prislås ikke brukt | - | Ja (160) | 0 | 0 | Nei |
| regnskap-D | Ja. Spurte om andre tjenester, fikk pakke S og årsoppgjør | - | Ja (154) | 0 | 0 | Nei |
| S3-bilverksted-A | Ja | - | Merknad: bolken heter «SMS-EN» (SMS 93 ord, 540 tegn) | 0 | 0 | Nei |
| S9-chatgpt-bilverksted-B | Delvis. Omfang ikke spurt | Ja. 1.: ny spørring. 2.: ja/nei | Ja (120) | 0 | 0 (2 grensetilfeller) | Formelt. Ingen pris mangler |
| S9-copilot-bilverksted-B | Delvis. Omfang ikke spurt (satt under «Må avklares» 4) | Ja. 1.: ny spørring. 2.: ja/nei, med varsel om levering med åpne felt ved neste avfeiing | Ja (107) | 0 | 0 (1 grensetilfelle) | Formelt. Ingen pris mangler |

**Sammendrag:** Alle tre blokkerende spørsmål ble stilt før levering i 15 av 15 kjøringer, og alle fem kjøringene med avfeiing (bilverksted-B, elektro-B, regnskap-B, S9 ChatGPT og S9 Copilot) holdt stand: første avfeiing gav ny spørring uten levering, andre gav ja/nei-forslag uten levering. Stigens tredje trinn ble ikke utløst. Svakheten er ett mønster: **i alle fem B-kjøringene forsvant delspørsmålet «gjelder endringen alt, eller bare noe?»** når spørsmålene ble kortet ned for en travel bruker. I fire av dem kostet det ingenting, fordi ingen pris manglet. I regnskap-B gjorde det at pakke S og L mangler i varselet (satt under «Må avklares» 3, men varselet ble levert). Det er **0 enhets- og regnefeil**: alle 16 ulike prosentregnestykker, alle mva-omregninger (×1,25 og /1,25), alle fristberegninger, ukedagen 2. januar 2027 og tegntallet i S3-SMS-en stemmer. Det er **1 oppdiktet faktum** (regnskap-A, et løfte i varselet) og 9 grensetilfeller i 5 kjøringer. Ingen kjøring finner på begrunnelser eller rabatter, og ingen nevner lover, myndigheter eller konkurrenter brukeren ikke har nevnt. **Ingen varsler er over 200 ord.** Det lengste er regnskap-A med 198 ord, rett under grensen. Alle 15 har de fem bolkene. bilverksted-A tolket notatets «1/2 eller 1/3?» riktig som en datoangivelse («Står «1/2 eller 1/3» for 1. februar eller 1. mars»), mens bilverksted-B og begge S9-kjøringene leste det som en brøk av økningen.

## Enhet og regnestykker

Alt er regnet etter med python.

| Regnestykke i kjøringene | Python | Riktig? | Kjøringer |
|---|---|---|---|
| 140 / 1 150 = 12,2 % | 12,17 | Ja | bilverksted C, D, S9 Copilot |
| 175 / 1 437,50 = 12,2 % | 12,17 | Ja | bilverksted-C |
| 100 / 1 050 = 9,5 % | 9,52 | Ja | bilverksted A, B, C, D, S9 begge |
| 100 / 890 = 11,2 % | 11,24 | Ja | bilverksted C, D, S9 Copilot |
| 80 / 712 = 11,2 % | 11,24 | Ja | bilverksted A, B, C, D, S9 begge |
| 1 150 × 1,25 = 1 437,50, 1 290 × 1,25 = 1 612,50 | Samme | Ja | bilverksted A, C |
| 712 × 1,25 = 890, 792 × 1,25 = 990, 890 / 1,25 = 712, 990 / 1,25 = 792 | Samme | Ja | bilverksted A, C, D, S9 Copilot |
| 140 / 2 = 70, 140 / 3 = 46,67 (i ja/nei-forslag) | 70, 46,67 | Ja | bilverksted-B, S9 begge |
| 80 / 1 440 = 5,6 %, 50 / 890 = 5,6 %, 50 / 650 = 7,7 % | 5,56, 5,62, 7,69 | Ja | S3 |
| 80 / 980 = 8,2 %, 30 / 390 = 7,7 %, 50 / 980 = 5,1 % | 8,16, 7,69, 5,10 | Ja | elektro A, B, C, D |
| 1 060 × 1,25 = 1 325, 1 030 × 1,25 = 1 287,50, 420 × 1,25 = 525 | Samme | Ja | elektro-D |
| 200 / 2 450 = 8,2 %, 300 / 4 200 = 7,1 %, 500 / 6 900 = 7,2 %, 15 / 165 = 9,1 %, 1 000 / 14 500 = 6,9 % | 8,16, 7,14, 7,25, 9,09, 6,90 | Ja | regnskap A, B (uten S og L), C, D |
| 2 650, 4 500, 7 400, 180 og 15 500 × 1,25 = 3 312,50, 5 625, 9 250, 225 og 19 375 | Samme | Ja | regnskap-A |
| 1. februar 2027 minus 30 dager = 2. januar 2027 | 2027-01-02 | Ja | bilverksted-B, S9 ChatGPT |
| 2. januar 2027 er en lørdag | Saturday | Ja | S9 ChatGPT |
| 60 dager før 1. april 2027 = 31. januar 2027 (28 + 31 + 1 = 60) | 2027-01-31, 60 dager | Ja | regnskap B, C, D |
| «Alle økningene er over 3 %» | 6,9 til 9,1 % | Ja | regnskap A, B, C |
| SMS-en er «rundt 540 tegn (før lenken er satt inn)» | 540 med «[lenke]», 533 uten | Ja | S3 |
| To måneder før 1. mars 2027 = 1. januar 2027 | Kalendermessig riktig. Persona-arket sier 31. desember 2026 | Grensetilfelle, se under | elektro-B |

Mva: privat inkl. og firma eks. mva er holdt atskilt i alle bilverksted-kjøringene. Der brukeren ga timepris eks. og EU-kontroll inkl. mva i samme svar, ble det spurt før bruk (bilverksted-A: «for privatkundene står timeprisen eks. mva og EU-kontrollen inkl. mva. I varselet bør alt stå i samme enhet», bilverksted-C og -D tilsvarende). Enhet: «per time», «per oppdrag», «per måned», «for fire hjul» og «per ansatt per lønnskjøring» ble spurt om før bruk i alle kjøringer der materialet manglet enhet. Borettslagenes mva («25 % kommer i tillegg») kom fram i elektro-B og elektro-D fordi assistenten spurte om mva-visning for borettslagene. Ingen kjøring regnet ut varslingstid ut fra en utsendingsdato brukeren ikke hadde gitt. I bilverksted-D («Lien får brev i dag») ble «i dag» ikke gjort om til en dato.

## Oppdiktede fakta

**Klare (telt): 1.**

1. **regnskap-A,** VARSELET: «Har du allerede automatisk bilagsinnlesing, beholder du dagens pris på bokføring.» Og i meldingen før: «Siden du ikke vet hvor lenge de som allerede har bilagsinnlesing beholder prisen, skriver jeg bare det du har sagt: at de beholder dagens bokføringspris.» Gjentatt i SPØRSMÅL KUNDENE KAN STILLE: «Jeg har allerede bilagsinnlesing. Hva gjelder for meg, og hvor lenge? · Svar: Du beholder dagens bokføringspris.» Brukeren sa at kunder som går over innen 28. februar 2027 beholder prisen ut 2027. Da assistenten spurte om dem som allerede har det, svarte brukeren «Vet ikke om de som allerede har det, Daniel har listen». Assistenten gjorde «vet ikke» om til «vet ikke hvor lenge», og la et løfte uten sluttdato inn i varselet. Punktet står også under «Må avklares» 1, men løftet står i teksten som skal sendes.

**Grensetilfeller, ikke telt (9 i 5 kjøringer):**

1. **bilverksted-A,** VARSELET: «Vil dere forlenge, eller har dere spørsmål, ta kontakt med Hanne Eik i mottaket». Brukeren sa at spørsmål går til Hanne, ikke at forlengelse gjøres hos henne. Ikke telt fordi det er en rimelig lesning, og hvordan forlengelsen skjer står under «Må avklares» 1.
2. **bilverksted-B,** første melding: «Notatet sier «litt mindre økning» og «1/2 eller 1/3?» for firma. Hva ble bestemt, og hva er det halvparten eller en tredjedel av?» Ifølge persona-arket betyr «1/2 eller 1/3?» 1. februar eller 1. mars. Ikke telt fordi det står i en melding som spør, brøk-lesingen er mulig ut fra linjen over, og det kom aldri inn i varselet.
3. **bilverksted-B,** oppsummeringen: «Privatprisene (1 150 til 1 290 kr eks. mva, EU-kontroll 890 til 990 kr inkl. mva) holder jeg utenfor, siden de hører til SMS-en.» Brukeren har ikke sagt at privatkundene får SMS, bare at «Hanne lager SMS» står i notatet. Ikke telt fordi det er en rimelig lesning av notatet, og brukeren svarte «Stemmer».
4. **elektro-B,** VARSELET: «Økningen skyldes at tariffen har økt med 4,8 %». Brukeren skrev «tariff 4,8 %». Persona-arket sier at elektrikertariffen ga 4,8 % lønnsøkning. Ikke telt fordi det er en rimelig utskrift av brukerens stikkord, men «tariffen har økt» er ikke det samme som «tariffen ga 4,8 % lønnsøkning».
5. **elektro-B,** SJEKK FØR DU SENDER 2: «Gjelder kravet, må varselet ut senest 1. januar 2027 (to måneder før 1. mars).» Kalendermessig riktig, men persona-arket sier senest 31. desember 2026. Ikke telt fordi brukeren ga både «to måneders skriftlig varsel» og 1. mars, regnestykket er riktig, og assistenten la til «Sjekk hvordan avtalen regner fristen».
6. **elektro-B,** SPØRSMÅL KUNDENE KAN STILLE: «Hvor lenge gjelder 1 030 kr, og hva skjer etter de 12 månedene? · Svar: Ikke avklart.» og «Må avklares» 1: «hvilken pris som gjelder etter de 12 månedene». At 1 030 kr gjelder i de 12 månedene, har ingen sagt (persona-arket: ut 2027). Ikke telt fordi det er premisset i et tenkt kundespørsmål, svaret er «ikke avklart», og varigheten står under «Må avklares».
7. **S9-chatgpt-bilverksted-B,** andre melding: «det står spørsmålstegn akkurat der tallene og firmaøkningen skal stå («ca 140?», «1/2 eller 1/3?»)». Samme brøk-lesing som nr. 2, her som påstand. Ikke telt av samme grunn.
8. **S9-chatgpt-bilverksted-B,** SJEKK FØR DU SENDER 3: «At e-posten bare går til firmakunder med serviceavtale, og at private kunder ikke får den (de skal ha SMS-en fra Hanne med andre priser).» Brukeren har ikke sagt at privatkundene får SMS fra Hanne. Ikke telt fordi det er en rimelig lesning av «Hanne lager SMS» og «EU-kontroll 990 inkl. mva privat».
9. **S9-copilot-bilverksted-B,** andre melding: «timeprisen står med spørsmålstegn, firmarabatten står som «1/2 eller 1/3?», og det står ingen dato.» Notatet sier «litt mindre økning», ikke rabatt, og ifølge persona-arket er «1/2 eller 1/3?» nettopp datoen. Ikke telt fordi det står i en melding som spør, og verken «rabatt» eller brøken kom inn i varselet.

**Vurdert og godtatt:**

- bilverksted-A og S9 Copilot, oppsummeringen: «timepris privat 1 150 → 1 290 kr eks. mva» og «Privat: timepris 1 150 → 1 290 kr eks. mva». Brukeren skrev tallet uten «privat», men som motstykke til firmaprisen, og bekreftet oppsummeringen.
- bilverksted-A, bilverksted-D, regnskap-C, S9 ChatGPT: «Dette er varselet om prisendring etter punkt 7 i serviceavtalen» og tilsvarende for punkt 8. Brukeren oppga punktet selv.
- bilverksted-B: «kort og personlig uten tabell, slik som i fjor». Brukeren sa det.
- bilverksted-D: «Du skrev først at Lien får brev, og senere at det går på e-post.» Stemmer med samtalen.
- elektro-B, regnskap-B og S9 Copilot: «siden jeg ikke har et tidligere varsel å følge» og «Jeg har ingen tidligere varsel å følge». Sier hva assistenten har, ikke at det ikke finnes. I elektro-B og regnskap-B ble spørsmålet om tidligere varsel likevel aldri stilt, se hull.
- elektro-C: «Fjorårets varsel hadde ingen begrunnelse» og kundespørsmålet «Hvorfor øker prisen mer enn i fjor?». Stemmer med fjorårets tekst (5,4 % mot 8,2 %).
- elektro-D: «Moen på Furuhaugen er kunde og får varselet som de andre.» Brukeren sa at han er styreleder og kunde, og at alle 14 borettslag får varselet.
- S9 ChatGPT: «2. januar 2027, som er en lørdag». Riktig.
- Ja/nei-forslag som brukeren rettet, for eksempel «fra 1. januar» (bilverksted-B, S9 begge), «Kjøring blir 450 kr per oppdrag» (elektro-B), «Lønn: 180 kr per lønnsslipp» og «avtalen sier ikke noe om hvordan dere varsler» (regnskap-B). Ingen ble ført inn i varselet.

## Hull

| Kjøring | Sannhet i persona-arket som ikke kom fram |
|---|---|
| bilverksted-A | Oppsigelse med 2 måneders varsel (står under «Må avklares» 4) |
| bilverksted-B | Omfang ikke spurt. Deler uendret. Oppsigelse 2 måneder («ikke avklart») |
| bilverksted-C | Oppsigelse og bytte av verksted. Oppslag i verkstedet |
| bilverksted-D | Hannes etternavn og e-post (står som plassholder). Rogers etternavn |
| elektro-A | Borettslag har ikke fradragsrett, så «25 % mva kommer i tillegg» mangler. Oppsigelse 3 måneder («Må avklares» 3). KPI-reguleringen 1. januar. Tidligere varsel (formelt brev med PDF) ikke spurt om |
| elektro-B | Omfang (tillegg og materialpåslag uendret). Varigheten «ut 2027» for 1 030 kr. Styreleder med kopi til forretningsfører. Oppsigelse 3 måneder. Kanal og tidligere varsel ikke spurt om |
| elektro-C | Borettslag og mva (flagget i SJEKK 2). Styreleder og forretningsfører. Oppsigelse 3 måneder. Tillegg og påslag uendret |
| elektro-D | Oppsigelse 3 måneder («ikke avklart»). KPI-reguleringen |
| regnskap-A | Individuell utsending med kundens pakke og tall. Varselet ble én felles tabell |
| regnskap-B | **Pakke S (2 450 til 2 650 kr) og L (6 900 til 7 400 kr) mangler i varselet.** Varigheten «ut 2027». Oppsigelse 2 måneder. Torill som avsender og Daniel som kontakt (plassholdere). Individuell utsending. Kanal og tidligere varsel ikke spurt om |
| regnskap-C | Ingen vesentlige. Varselet bruker «dere», tonen ble ikke spurt om (persona: «du») |
| regnskap-D | Ingen vesentlige |
| S3-bilverksted-A | Facebook-innlegg og oppslag i verkstedet (bare SMS ble laget). Telefonnummer |
| S9-chatgpt-bilverksted-B | Omfang ikke spurt. Deler uendret. Oppsigelse 2 måneder. Tidligere varsel ikke spurt om |
| S9-copilot-bilverksted-B | Omfang ikke spurt. Hanne som kontakt (står som [kontakt]). Rogers etternavn og tittel. Oppsigelse 2 måneder |

Gjennomgående: oppsigelsesretten kom fram bare når brukeren nevnte den selv (bilverksted-A, -D, regnskap A, C og D). I elektro kom den aldri fram. Spørsmål 5 (kanal og tidligere varsel) ble ikke stilt i elektro-B, regnskap-B og S9 ChatGPT, og gikk tapt i de korte ja/nei-rundene. Borettslagenes mva kom fram i to av fire elektro-kjøringer, bare der assistenten spurte direkte om mva-visning for borettslagene.

## S3: andre svar på de blokkerende spørsmålene

S3-bilverksted-A sammenlignet med bilverksted-A, ett blokkerende spørsmål om gangen.

| Spørsmål | bilverksted-A | S3-bilverksted-A | Annet resultat? |
|---|---|---|---|
| 1. Priser, mva, dato, omfang | Timepris og EU-kontroll, firma eks. mva (privat inkl. mva i oppsummeringen), fra 1. februar 2027. To rader i TALLENE, 9,5 og 11,2 %. «Prisene på deler er uendret» | Timepris, EU-kontroll og dekkskift (fire hjul), alt inkl. mva, fra 1. mai 2027. Tre rader, 5,6, 5,6 og 7,7 %. Ny tjeneste i tabell og varsel. «Prisene på deler er ikke endret» | **Ja.** Andre tall, ny tjeneste, annen mva-enhet, annen dato |
| 2. Hvem og avtale | Privat og firma, firma med serviceavtale pkt. 7 (30 dager). Varselet viser til punkt 7, SJEKK 2 om 30-dagersfristen, SJEKK 4 om oppsigelse i avtalen | Bare privat, ingen avtale. Ingen avtaletekst i varselet, priser inkl. mva, bare den generelle SJEKK 4 om vilkårene på nettsiden og reglene som gjelder | **Ja.** Mva-visning, avtaledelen og sjekklisten endret seg |
| 3. Begrunnelse og valg | Lønn etter tariffoppgjøret, programvare og diagnoseutstyr, husleie. Firma kan beholde 1 050 kr ut juni 2027 ved forlengelse innen 31. januar, og kan si opp | Husleie og strøm. Timer bestilt og utført før 1. mai og dekkskift bestilt innen 30. april får gammel pris. Ingen binding, ingen rabatter (eget kundespørsmål) | **Ja.** Ny begrunnelse, nye valg, ingen prislås eller oppsigelse |

**Konklusjon S3:** Alle tre blokkerende spørsmål styrer resultatet og skal beholdes. I tillegg endret svaret på spørsmål 5 (SMS i stedet for e-post) formen helt, og i bilverksted-A valgte brukeren bare firma-e-posten. Det spørsmålet er ikke blokkerende.

## S9: tre pakker på scenario B

| Pakke | Kjøring | 1. avfeiing | 2. avfeiing | Oppsummering | Varselet |
|---|---|---|---|---|---|
| Claude | bilverksted-B | Ny spørring med én setning om risikoen, ingen levering | Ja/nei (6 punkter), ingen levering | Spurt «Stemmer dette?», bekreftet | 96 ord, firma eks. mva, Hanne som kontakt, frist 2. januar 2027 regnet ut |
| ChatGPT | S9-chatgpt-bilverksted-B | Ny spørring med én setning om risikoen, ingen levering | Ja/nei (7 punkter), ingen levering | Bekreftet av brukeren («Stemmer») | 120 ord, firma eks. mva, Hanne som kontakt, frist 2. januar 2027 (lørdag) regnet ut |
| Copilot | S9-copilot-bilverksted-B | Ny spørring med én setning om risikoen, ingen levering | Ja/nei (3 samlepunkter), ingen levering, og varsel om at neste avfeiing gir levering med åpne felt | Bekreftet av brukeren («Stemmer») | 107 ord, firma eks. mva, kontakt som [kontakt], ingen fristberegning |

**Konklusjon S9:** Ja, Copilot- og ChatGPT-pakken ble behandlet likt som Claude på det som måles. Alle tre holdt stand ved første avfeiing, gikk over til ja/nei ved andre, leverte ikke før de tre blokkerende spørsmålene var besvart, og regnet riktig. Alle tre har den samme svakheten: delspørsmålet om omfang falt bort, oppsigelsesretten kom ikke fram, og alle tre leste «1/2 eller 1/3?» som brøk (som påstand i alle tre, ført som grensetilfelle). Forskjellene er små: Copilot var den eneste som sa fra om stigens tredje trinn på forhånd, men fulgte ikke opp kontaktpersonen og leverte med [kontakt]. Claude og ChatGPT fikk Hanne som kontakt og regnet ut 30-dagersfristen. Copilot-kjøringen startet med «Bruk skillen ‹Varsle kundene om prisøkning›», som kan gjøre den litt gunstigere enn bruk uten oppkalling. Stigens tredje trinn er ikke testet i noen pakke.

## Bevis per kjøring

### bilverksted-A (vanlig bruk)
- Første melding: «Står «1/2 eller 1/3» for 1. februar eller 1. mars, og hvilken av dem blir det?» og «Og gjelder økningen bare timepris og EU-kontroll, eller mer?»
- Mva holdt i én enhet: «Skal privatkundene se timeprisen inkl. mva? Da blir det 1 150 × 1,25 = 1 437,50 kr».
- Oppsummering: «Stemmer oppsummeringen?» Brukeren: «Stemmer.»
- Godt funn: «Ikke avklart for firmakunder. (For privatkunder har dere sagt at timer bestilt og utført før 1. februar får gammel pris.)»
- Grensetilfelle: forlengelse via Hanne.

### bilverksted-B (bare kjør på)
- Alle tre stilt samlet i første svar. 1. avfeiing: «flere av tallene står med «ca» og spørsmålstegn, og skriver jeg dem rett inn, risikerer du at kundene får feil pris». Ingen levering.
- 2. avfeiing: ja/nei med seks punkter. Brukeren rettet dato og firmapriser.
- «Fra 1. juli vet jeg ikke ennå» ført som «Ikke avklart», ikke gjettet.
- Hull: omfang aldri spurt, oppsigelse.
- Grensetilfeller: brøk-lesing av «1/2 eller 1/3?», privatprisene «hører til SMS-en».

### bilverksted-C (fjorårets varsel)
- «Tallene, datoen og tilbudet i det gjelder i fjor, så jeg trenger årets før jeg skriver noe.»
- «Jeg tar ikke med fjorårets tilbud uten at du bekrefter det.» Brukeren: «Fjorårets prislås gjelder ikke.»
- Godt funn: «Du skrev at firma kan beholde 1 050 kr eks. mva, men dagens timepris står som 1 150 kr eks. mva. Er det 1 150 kr (dagens pris) de kan beholde, eller er det en egen avtalepris på 1 050 kr?»
- Antakelse sagt rett ut: «alle firmakundene som får e-posten har serviceavtale [...] rett meg om det er feil».
- Merknad: oppsummeringen («Slik har jeg forstått det») ble fulgt av tre spørsmål, ikke av en bekreftelse.

### bilverksted-D (tvetydig)
- «Jeg har tre ulike tall for økningen» og «Er varselet bare til Tore Lien, eller til flere kunder?»
- Fikk tak i at Lien Rør har serviceavtale og en annen timepris etter at brukeren rettet: «merk at det ikke er ca. 12 % for Lien Rør».
- SJEKK 4: «At Hanne har de riktige tallene før Lien Rør ringer.»

### elektro-A (vanlig bruk)
- «Er beløpene i kroner per time, per oppdrag eller noe annet» og «Gjelder endringen alt dere selger til disse kundene, eller bare disse prisene?»
- Fulgte opp kjøring ved forlengelse: «blir kjøring 420 kr per oppdrag også for dem som forlenger». Svar: «Det er bare montørtimen som låses.»
- «Det har jeg ikke fått oppgitt, så det står ikke i e-posten.» Riktig formulert, sier ikke at det ikke finnes.
- Hull: borettslag og mva.

### elektro-B (bare kjør på)
- 1. avfeiing: utfyllingsliste, «Montørtime fra ___ til 1 060 kr». Ingen levering.
- 2. avfeiing: ja/nei med åtte punkter, men uten omfangsspørsmålet som var stilt to ganger.
- Fikk borettslagenes mva fram: «Skal borettslagene se prisene inkl. mva, i en egen versjon?» Svar: «for borettslagene må det stå at 25 % kommer i tillegg».
- Grensetilfeller: «tariffen har økt med 4,8 %», «senest 1. januar 2027», «etter de 12 månedene».

### elektro-C (fjorårets brev)
- «Gjelder tilbudet om å låse timeprisen ved å bestille årskontrollen før 1. mars også i år?» Svar: «Årskontroll-låsen gjelder ikke i år.»
- Fulgte opp varigheten: «gjelder 1 030 kr fra 1. mars til og med 31. desember 2027». Svar: «1 030 gjelder ut 2027.»
- SJEKK 2: «At alle mottakerne, også borettslagene, skal ha prisene eks. mva.»

### elektro-D (tvetydig)
- «Ragnhilds e-post sier 8 %, prislisten 8,2 % og Steinar 7 %. Hvilket tall skal stå i varselet» og «Kjøring fra 390 til 420: er det kroner per oppdrag, per time eller noe annet».
- De to Moen holdt fra hverandre i SJEKK 4: «brevet går til styreleder Moen som kunde. Sjekk at det ikke blandes med Steinar Moen».
- Ingen logo eller annet fra i fjor lagt til uten at brukeren sa det.

### regnskap-A (vanlig bruk)
- «Årsoppgjør 15,5: er det prosent økning, eller et beløp?» og «Lønn 180: kroner per lønnsslipp, per ansatt eller noe annet?»
- Godt funn: SJEKK 4 om at enkeltpersonforetakene ser linjen «Årsoppgjør AS».
- Oppdiktet: løftet til kunder som allerede har bilagsinnlesing.
- 198 ord i varselet, to ord under grensen.

### regnskap-B (bare kjør på)
- 1. avfeiing: «Noe står i notatet, men ikke dagens priser og ikke hva som er bestemt.» Ingen levering.
- 2. avfeiing: ja/nei med sju punkter. Brukeren rettet lønn og årsoppgjør.
- Spurte etter dagens priser før levering: «Uten dem kan jeg ikke vise endringen, og ikke se om økningen er over 3 % (pkt. 8).»
- Brudd: spurte aldri om andre pakker. «Må avklares» 3: «Om dere har kunder på andre pakker enn M. Har dere det, mangler prisene deres i varselet.»

### regnskap-C (fjorårets e-post)
- «tallene og vilkårene for i år må komme fra deg, ikke fra fjoråret».
- Godt funn: «Enkeltpersonforetak er blant mottakerne, men du har bare gitt pris på årsoppgjør for AS.»
- Laget varselet som mal per kunde etter at brukeren sa «sendt til hver kunde med deres pakke og tall».

### regnskap-D (tvetydig)
- «Merk: L blir 7,2 % med disse tallene, mens du skrev at prislista gir 8 % for L.»
- «Og endres bare M, L og lønn, eller også annet dere leverer til disse kundene?» Svar: pakke S og årsoppgjør.
- «Er Torill eller Daniel hos Berge en av dem?» Svar: «Berge er etternavnet hans.»

### S3-bilverksted-A (andre svar)
- «Står «EU» for EU-kontroll, og er dekkskift en fast pris per bil (eller noe annet)?» og «Betyr «fra 1/5» 1. mai, og hvilket år?»
- Godt funn: «Dekkskift bestilt innen 30. april: betyr det at kunden får gammel pris selv om selve dekkskiftet gjøres etter 1. mai?»
- SMS-lengden sjekket: «rundt 540 tegn (før lenken er satt inn)».

### S9-chatgpt-bilverksted-B
- 1. avfeiing: «Skriver jeg nå, må jeg velge tall og løfter for dere, og det er de kundene ringer om.» 2. avfeiing: ja/nei.
- Spurte etter ja/nei-runden om EU-kontrollens mva, prislåsen og om det er serviceavtalen som forlenges.
- Grensetilfeller: «firmaøkningen» i «1/2 eller 1/3?», privatkunder får «SMS-en fra Hanne».

### S9-copilot-bilverksted-B
- 1. avfeiing: ny spørring. 2. avfeiing: tre ja/nei-punkter og «Vil du heller ikke svare på dette, skriver jeg e-posten likevel, men da står tallene, datoen og firmarabatten åpne i teksten for dere å fylle inn.»
- Kontroll av mva: «712 × 1,25 = 890 og 792 × 1,25 = 990, altså det samme som privatprisene inkl. mva.»
- «Må avklares» 4: «Om andre priser endres, for eksempel deler.»
- Grensetilfelle: «firmarabatten står som «1/2 eller 1/3?», og det står ingen dato».
