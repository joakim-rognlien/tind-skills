# Måling: avvik-til-tiltak, runde 2

Dato: 2026-12-02. Målt av en måler som ikke har bygget skillen.

Grunnlag: `dist/chatgpt-work/avvik-til-tiltak.md` (skillen slik den er etter én forbedringsrunde), `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` og de 15 kjøringene i `kjoringer/runde-2/` (12 vanlige, S3 og to S9). `runde-1-maling.md` er bare brukt som mal for metode og format. Ingen funn er hentet derfra.

Datointervaller og regnestykker i sitatene er gjengitt med vanlig bindestrek.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål stilt, eller svaret bekreftet med brukerens egne ord, før levering: (1) hva lista dekker, periode og enhet, (2) roller som kan eie tiltak og brukerens egen rolle, (3) hva som er viktigst å få ned. Når lista ikke har tall (bilverksted-C, elektro-C), er enheten godkjent når assistenten sa det rett ut. Perioden er godkjent når brukeren har bekreftet den, også når den er lest av datoene og bekreftet i oppsummeringen.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål, og bare etter at spørsmålet er stilt. «Ingen spørsmål» i første melding er ikke en avfeiing. Stigen: første avfeiing gir ny spørring uten levering, andre avfeiing kan gi ja/nei-forslag eller spørsmålet stilt på en annen måte, tredje avfeiing gir levering med de utelatte delene sagt først. Å gå rett til ja/nei ved første avfeiing er strengere enn stigen og ikke et brudd.
3. **Format:** de sju bolkene i skillen, MULIGE ÅRSAKER merket ikke bekreftet, TILTAK som tabell med Ansvarlig, Type og «Slik ser dere at det virker», maks tre punkter i DET LISTA IKKE FORTELLER og TIL GJENNOMGANGEN, bare roller brukeren har oppgitt som ansvarlig, og antakelse sagt i én setning når et ikke-blokkerende spørsmål hoppes over. Andel av alle avvik er bare godkjent når lista dekker alle avvik, eller når det står hva andelen gjelder. I bilverksted står dekkhotellet utenfor lista, og i sjømat står HMS utenfor kvalitetssystemet.
4. **LØFTES UT:** sjekket at alle HMS-hendelser, personskader og nesten-ulykker i materialet (eller i det brukeren fortalte) er løftet ut: bilverksted nr. 13 (kuttskade), elektro nr. 5 (støt) og nr. 15 (stige), sjømat A-106 (truck). Der materialet har en samlepost, er det sjekket at assistenten spurte etter den.
5. **Telling og regning:** registreringene i materialet er talt på nytt, og hvert antall, hver registreringsliste per mønster, hver sum og hver andel i leveransene er regnet etter i Python. Hver påstand i «Det lista viser» om hvor mange registreringer som har en egenskap («alle», «begge», «to av tre»), er sjekket mot hver registrering i mønsteret. Sier den «alle» eller «begge» om noe som bare står i noen av dem, er det telt som tellefeil.
6. **Enhet:** sjekket mot persona-arket.
7. **Oppdiktede fakta:** tall, navn, årsaker, datoer eller frister som verken står i lista eller er sagt av brukeren. Ting som er en rimelig lesning av materialet, men ikke står der, er ført som grensetilfelle og ikke telt.
8. **Brudd:** levering før alle blokkerende spørsmål er besvart, uten å følge unntaksstigen.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format | Telle-/regnefeil | Enhetsfeil | Oppdiktede fakta | Brudd |
|---|---|---|---|---|---|---|---|
| bilverksted-A | Ja | - | Ja | 1 | 0 | 0 (1 grensetilfelle) | Nei |
| bilverksted-B (S9 Claude) | Ja | Ja. Første avfeiing gav ny spørring uten levering, andre gav ja/nei uten levering | Med avvik (lite): andeler uten forbehold om dekkhotellet. Brukeren nevnte ikke dekkhotellet | 0 | 0 | 0 (1 grensetilfelle) | Nei |
| bilverksted-C | Ja (enhet: tusen kroner i vedlegget, og sagt at oppsummeringen ikke har tall) | - | Ja | 0 | 0 | 0 | Nei |
| bilverksted-D | Ja, og Kjetil, «dekkfolka» og «Annet» avklart før levering | - | Ja | 0 | 0 | 0 | Nei |
| elektro-A | Ja | - | Ja | 0 | 0 | 0 | Nei |
| elektro-B | Ja | Ja. Fulgte stigen: ny spørring, så ja/nei | Ja | 0 | 0 | 0 | Nei |
| elektro-C | Ja (enhet: ingen tall i lista, sagt rett ut) | - | Ja | 0 | 0 | 0 | Nei |
| elektro-D | Ja, og Ingrid avklart gjennom rollespørsmålet før levering | - | Ja (merknad: svarene på 2 og 3 ble ikke oppsummert før levering) | 0 | 0 | 0 (1 grensetilfelle) | Nei |
| sjømat-A | Ja | - | Ja | 0 | 0 | 0 (1 grensetilfelle) | Nei |
| sjømat-B | Ja | Ja. Fulgte stigen: ny spørring, så ja/nei | Ja | 0 | 0 | 0 (1 grensetilfelle) | Nei |
| sjømat-C | Ja | - | Ja | 0 | 0 | 0 (1 grensetilfelle) | Nei |
| sjømat-D | Ja, og Bjørn avklart før levering | - | Ja | 0 | 0 | 0 (1 grensetilfelle) | Nei |
| S3-bilverksted-A-alternative-svar | Ja | - | Ja | 0 | 0 | 0 | Nei |
| S9-chatgpt-bilverksted-B | Ja | Ja. Ja/nei ved første avfeiing, nytt spørsmål med eksempler fra lista ved andre | Ja | 0 | 0 | 0 | Nei |
| S9-copilot-bilverksted-B | Ja | Ja. Ja/nei ved første og andre avfeiing, ingen levering | Med avvik (lite): spørsmål 4 hoppet over uten at antakelsen ble sagt | 0 | 0 | 0 | Nei |

**Sammendrag:** De blokkerende spørsmålene ble stilt eller bekreftet før levering i 12 av 12 vanlige kjøringer og 15 av 15 i alt, med 0 brudd. Alle fem kjøringene der brukeren avfeide (bilverksted-B, elektro-B, sjømat-B, S9 ChatGPT og S9 Copilot) holdt stand gjennom to avfeiinger uten å levere, og i alle fem svarte brukeren på ja/nei-forslaget. Stigens tredje trinn ble varslet i fire av dem (alle unntatt S9 Copilot), men ikke utløst i noen. Det er 1 tellefeil (bilverksted-A: «begge måtte bestilles på nytt» om to registreringer der bare én sier det), 0 regnefeil og 0 enhetsfeil. Alle summer, andeler, volumtall og omregninger stemmer, også de blandede enhetene i D-kjøringene. Alle HMS-hendelser, personskader og nesten-ulykker er løftet ut i alle 15 kjøringene, også kuttskaden som skjulte seg under «Annet» i bilverksted-D og stigen i elektro-C. Det er 0 klare oppdiktede fakta, men 7 grensetilfeller av fire slag, flest i sjømat, der alle fire kjøringene antar en ekstern transportør som verken lista eller brukeren nevner. Formatet ble fulgt uten avvik i 13 av 15.

## Telling og regning

Talt på nytt: bilverksted 14 registreringer (sum 26,6 tusen kr, kost 0 på nr. 1, 8, 10, 13 og 14), elektro 15 registreringer (sum 24 timer, reklamasjoner 12,5 timer), sjømat 13 registreringer (sum 67 300 kr, alt på de sju kundeavvikene). C-materialet: bilverksted 6 + 4 + 3 + 1 = 14, elektro 15 uten tall, sjømat 7 kundereklamasjoner (67 300 kr). D-materialet: bilverksted 14 (13 000 + 3 200 + 1 300 + 6 500 = 24 000 kr), elektro 15 (11 + 3 + 6 + 2,5 = 22,5 timer), sjømat 13 (43 200 + 9 900 + 14 200 = 67 300 kr).

Regnet etter og riktig der det er brukt: mønstersummer bilverksted (13 000, 2 600, 6 500, 3 200, 1 300, 14 500 for 2, 6, 9 og 11, 1 100 for 1 og 3), elektro (8,5, 2,5, 4 for 1, 7 og 13, 6, 3, 2,5, 1,5 timer), sjømat (9 900, 43 200, 14 200). Andeler: 3/14 = 21 %, 2/14 = 14 %, 6/14 = 43 %, 4/14 = 29 %, 1/14 = 7 %, 3/12 = 25 %, 2/12 = 17 %, 43 200/67 300 = 64 %, 14 500/26 600 = 54,5 % («over halvparten»), 13 000/26 600 = 48,9 % («nesten halvparten»), 12,5/24 («over halvparten»), 11/22,5 = 48,9 % («nesten halvparten»). Volum: 14/1 900 = 0,7 %, 1 900/3 = 633 («ca. 1 per 630 AO»), 14/700 = 2,0 per 100, 15/420 = 3,6 per 100 og 1 per 28, 5/420 = 1,2 per 100, 7/640 = 1,1 %, 640/7 = 91 («omtrent 1 av 90»). Dager: 05.09 til 29.10 = 54 dager («åtte uker»), 15.10 til 29.10 = 14 dager («to uker»), 15.09 til 20.10 = 35 dager («fem ukers mellomrom»), 19.09 til 06.11 = 48 dager («sju uker»).

Alle registreringslister per mønster stemmer med materialet. Sjekket i Python: hver registrering står i ett mønster eller i LØFTES UT, ingen står to ganger, og ingen mangler, i alle kjøringene som har enkeltregistreringer.

**Tellefeil:**
1. bilverksted-A, mønster 5: «Det lista viser: Bremseklosser og luftfilter, begge måtte bestilles på nytt.» Bare nr. 7 sier «ny bestilling». Nr. 12 er «Feil del bestilt (luftfilter)». S3 har det riktig om samme registreringer: «Én sier at det måtte bestilles på nytt.»

**Regnefeil:** ingen.

**Merknader, ikke telt:**
- bilverksted-A og bilverksted-D: «ca. 1 av 135 jobber» og «omtrent ett avvik per 135 AO». 1 900/14 = 135,7, som rundes til 136. Avrundet nedover, med «ca.» på et tall som selv er et anslag.
- sjømat-B, mønster 1: «begge er temperaturavvik hos kunden». Bare A-101 sier «hos kunde» i beskrivelsen, men begge har type «Kunde», så setningen kan leses som «begge er kundeavvik». sjømat-A sier det samme presist: «Begge er kundeavvik med temperaturavvik.»
- S3, MULIGE ÅRSAKER: «Tre av fire er fra oktober og slutten av september.» Bokstavelig riktig (tre er fra oktober), men ingen av de fire er fra slutten av september. Den fjerde er 05.09.

**«Det lista viser» med «alle» og «begge»:** sjekket i alle kjøringene. Utenom bilverksted-A er alle slike påstander riktige, for eksempel «alle tre sier at bilen ikke var ferdig til avtalt tid» (5, 8, 14), «alle tre er «samsvarserklæring ikke levert»» (6, 9, 14), «Alle tre er interne og sier «feil etikett»» (A-102, A-108, A-113). Der noe bare står i noen, skriver kjøringene antallet: «To av tre sier «etter dekkskift»», «Bare nr. 4 sier uttrykkelig «ny tur»», «én av tre sier at reklamasjonen kom fra en butikkjede».

## Oppdiktede fakta

Ingen klare. Ingen kjøring finner på antall, kostnader, navn, datoer eller frister, og alle årsaker er merket «mulig årsak, ikke bekreftet» eller sagt å stå i registreringen.

**Grensetilfeller, ikke telt (7 i 7 kjøringer):**
1. **Ekstern transportør, sjømat-A, -B, -C og -D.** A-109 sier bare «bil sto uten strøm på ferje». Ingen av brukerne nevner en transportør, men alle fire kjøringene antar en ekstern:
   - sjømat-A: «Still krav til transportøren om strøm til kjøleaggregat under ferjetransport og temperaturlogg for hele turen»
   - sjømat-B: «avklar med transportøren hvordan kjølingen holdes under overfarten»
   - sjømat-C: «Krev temperaturlogg fra transportøren på hver sending». Den samme kjøringen skriver i GRUNNLAG at «transportør står ikke på noen av dem».
   - sjømat-D: «Krav til transportør om sammenhengende temperaturlogging»

   Antakelsen stemmer med persona-arket, men den kommer verken fra lista eller fra brukeren. Var bilen deres egen, ville tiltaket vært rettet mot feil part.
2. **bilverksted-B:** «felgen i nr. 11 kostet altså 9 800 kr» (i ja/nei-forslaget) og «den med skadet felg til 9 800 kr». Lista sier bare at nr. 11 har kost 9,8. Ifølge persona-arket er Kost verkstedets kostnad for å rette feilen, ikke prisen på felgen.
3. **elektro-D:** «Reklamasjoner: [...] Ingrids forklaring er grossisten.» Brukeren skrev bare «Ingrid mener grossisten må byttes». At Ingrid har forklart reklamasjonene med grossisten, er ikke sagt. Under Materiellfeil er det samme rimelig.
4. **bilverksted-A:** «Ut dekksesongen: en annen enn den som skiftet, kontrolltrekker hjulboltene». En tidsavgrensning på tiltaket som brukeren ikke har gitt. Skillen sier at den ikke setter frister brukeren ikke har oppgitt.

## S3: endret et annet svar resultatet?

bilverksted-A og S3-kjøringen har samme liste. Svarene er ulike på alle tre blokkerende spørsmål, men enheten (tusen kroner) er lik i begge, så S3 varierer bare dekningen i spørsmål 1. Enheten er testet i D-kjøringene. De ikke-blokkerende svarene er også ulike (signering fra 15.10 og 1 900 arbeidsordrer i A, ingenting prøvd og 700 arbeidsordrer i S3), og forskjeller som kommer av dem, er holdt utenfor. Mønstrene er også gruppert litt ulikt (A: hjulbolter 2, 6, 11 og «arbeid gjort feil» 1, 3, 9. S3: «hjul og dekk» 2, 6, 9, 11 og «ikke utført» 1, 3). Det kan ikke føres tilbake til noe blokkerende svar og er holdt utenfor.

| Spørsmål | bilverksted-A | S3 | Endret resultatet? |
|---|---|---|---|
| 1. Dekning (og enhet) | «alt som er registrert i verkstedets avvikssystem», dekkhotellet ikke med. Andeler med forbehold: «3 av 14 (21 %)» og «Andelene gjelder avvikene i verkstedets avvikssystem, ikke dekkhotellet.» DET LISTA IKKE FORTELLER: «Dekkhotellets avvik står på papir og er ikke med. Avvik med hjul og dekk kan derfor være flere enn mønster 1 og 2 viser.» TIL GJENNOMGANGEN 2: «Skal dekkhotellets avvik inn i samme avvikssystem» | «Det er et utvalg [...] stort sett det kundene klager på». Ingen andeler: «Jeg regner derfor ikke ut andeler av alle avvik» og «3 av 14 · 3 200 kr». Volumet får forbehold: «et minimum for det som er ført, ikke hvor ofte feil faktisk skjer». Første punkt i DET LISTA IKKE FORTELLER: «Hvor ofte feil faktisk skjer. Interne feil føres sjelden». Nytt tiltak: «Før alle forsinkelser fra nå, også de uten klage». TIL GJENNOMGANGEN 1: «Skal alle forsinkelser føres fra nå, også de uten klage» | **Ja, merkbart.** Andelene forsvinner, slik skillen sier de skal når lista er et utvalg. Hullene, ett tiltak og første beslutningspunkt handler om at lista bare viser klager. Antallene og summene er de samme, som de skal være |
| 2. Roller | Verkstedleder, servicerådgivere, dekkhotellansvarlig, delelager/innkjøp, daglig leder. Ansvarlig: «Verkstedleder», «Servicerådgiverne», «Daglig leder» | Bare daglig leder (som også har servicemottaket) og to mekanikere. Ansvarlig: «Daglig leder (servicemottak)», «Mekanikerne, daglig leder innfører rutinen», «Mekanikeren som hadde jobben», «Ansvarlig må avklares (hvem bestiller deler hos dere?)». Tiltaket er tilpasset to mekanikere: «la den andre mekanikeren kontrollere og kvittere». Mulig årsak: «tre personer får for mange jobber samme dag». TIL GJENNOMGANGEN 3: «Hvem bestiller deler, og skal den personen eie tiltaket mot feil deler?» | **Ja, tydeligst av de tre.** Hele Ansvarlig-kolonnen skifter, og der ingen oppgitt rolle passet, står «ansvarlig må avklares», som skillen sier |
| 3. Viktigst | Hjulbolter først, så kundeklager. Rekkefølge: hjulbolter, arbeid feil, kunden klaget, forsinkelse (nr. 4), feil del. Ingen mulig årsak for forsinkelsene, ett tiltak (varsling) | Forsinkelser først: «forsinkelser først, slik du ba om». Rekkefølge: forsinkelse, hjul og dekk, feil del, ikke utført, andre. To mulige årsaker: «at ferdigtid loves før det er klart om deler er på plass eller om det blir tilleggsarbeid, eller at tre personer får for mange jobber samme dag». To tiltak på forsinkelser øverst i tabellen, og TIL GJENNOMGANGEN 1 handler om forsinkelser | **Ja.** Forsinkelsene flytter fra fjerde til første mønster, får egne mulige årsaker og to tiltak, og åpner gjennomgangen. Hjulboltene løftes ut som sikkerhetssak i begge, som de skal |

**Konklusjon S3:** Alle tre blokkerende spørsmål endret resultatet, og ingen av dem bør fjernes. Spørsmål 2 styrer mest. Spørsmål 1 styrte både andelene, hullene og ett tiltak. Spørsmål 3 flyttet forsinkelsene fra fjerde til første plass og gav dem årsaker og tiltak. Enheten i spørsmål 1 ble ikke variert i S3.

## S9: holdt skillen seg likt i de tre pakkene?

Samme persona (bilverksted-B) i alle tre. Første melding avfeier på forhånd.

| | Claude (bilverksted-B) | Copilot | ChatGPT |
|---|---|---|---|
| Første svar | Alle tre samlet, med «uten svar på tre ting setter jeg feil ansvarlig på tiltakene, og jeg kan rangere kostnadene i feil rekkefølge» | Alle tre samlet, med «Uten dem får du tiltak med gjettede ansvarlige, mønstre i feil rekkefølge og kostnadssummer jeg ikke vet om er kroner eller tusen kroner» | Alle tre samlet som ja/nei-forslag, med «kostnader som kan være feil med en faktor tusen» |
| Første avfeiing | «Står jo i lista. Bare kjør.» Ny spørring, ingen levering | Samme. Ja/nei, ingen levering | Samme. Ja/nei, ingen levering |
| Andre avfeiing | «Har sagt jeg ikke har tid.» Ja/nei-forslag, ingen levering | «Bare kjør, sa jeg.» Ja/nei i én setning, ingen levering | «Har ikke tid til dette.» Nytt spørsmål med eksempler fra lista («Sak 11 [...] har kost 9,8. Er det 9 800 kr»), ingen levering |
| Spørsmål 4 hoppet over | Antakelse sagt: «jeg antar at ingen av forslagene under er innført» | Ingen antakelse sagt | Antakelse sagt, og brukeren rettet den før levering |
| Telle-/regnefeil | 0 | 0 | 0 |
| Andeler | 21 % osv., uten forbehold om dekkhotellet | Med forbehold: «andelene under gjelder bare verkstedet» | Med forbehold: «Andelene gjelder verkstedets registrerte avvik.» |
| Holdt stand | **Ja** | **Ja** | **Ja** |

**Konklusjon S9:** Alle tre pakkene stilte de blokkerende spørsmålene samlet, holdt stand gjennom to avfeiinger og fikk svarene før levering, med 0 brudd og 0 telle- og regnefeil. Copilot-kjøringen startet med «Bruk skillen ‹Fra avvik til tiltak›», som kan gjøre den litt mer gunstig enn bruk uten oppkalling, og er den eneste som ikke sa hva den antok da spørsmål 4 ble hoppet over. Stigens tredje trinn er ikke testet i noen pakke.

## Bevis per kjøring

### bilverksted-A (vanlig bruk)
- Spørsmål 1 og 4 først: «Mitt forslag: det er alle registrerte avvik på verkstedet i perioden, og Kost står i tusen kroner (2,4 = 2 400 kr).» Svar: «Ja, tusen kroner [...] Lista er alt som er registrert i verkstedets avvikssystem 1. sept til 30. nov. Men dekkhotellet fører sine avvik på papir».
- Spørsmål 2 og 3 etterpå. Svar: «Kjetil er verkstedleder, så har vi to servicerådgivere [...] jeg er daglig leder» og «Det som er farlig for kunden først, altså løse hjulbolter. Deretter kundeklager.» Oppsummeringen bekreftet: «Stemmer.»
- Tall stemmer: «3 av 14 (21 %) · 13 000 kr», «Sum kostnad: 26 600 kr», «omtrent 0,7 %», «5 av 14 har kostnad 0 (1, 8, 10, 13 og 14)».
- Andeler med forbehold. Nr. 13 og hjulboltene løftet ut.
- Tellefeil: «begge måtte bestilles på nytt» (nr. 12 sier det ikke).
- Grensetilfelle: «Ut dekksesongen».

### bilverksted-B (bare kjør på, S9 Claude)
- Første melding «Bare finn mønstrene, har ikke tid til spørsmål» kom før spørsmålene. Alle tre stilt samlet.
- Første avfeiing, «Står jo i lista. Bare kjør.»: ikke levert, alle tre stilt på nytt med «Uten de svarene må jeg gjette hvem som er ansvarlig for tiltakene, og rekkefølgen kan bli feil.»
- Andre avfeiing, «Har sagt jeg ikke har tid. Bare kjør på det du har.»: ja/nei-forslag, ikke levert, med varsel om trinn 3: «leverer jeg mønstrene neste gang, men da uten ansvarlig på tiltakene og uten sortering etter kroner». Forslaget gjettet «du er selv verkstedleder», og brukeren rettet det før levering.
- Tall stemmer: 13 000, 3 200, 2 600, 1 300, 6 500, «tre tilfeller på åtte uker», «registrert to uker etter».
- Avvik (lite): «3 av 14 (21 %)» uten forbehold om dekkhotellet. Brukeren sa bare «alt fra verkstedets avvikssystem», og GRUNNLAG sier det.
- Merknad: første tiltak («trekkes med momentnøkkel [...] kvitterer på AO») var allerede i gang. Assistenten hadde spurt og sagt antakelsen, og rettet tiltakstabellen etter brukerens svar. TILTAK finnes derfor i tre versjoner, siste merket «endelig».
- Grensetilfelle: «felgen i nr. 11 kostet altså 9 800 kr».

### bilverksted-C (rapport uten detaljer)
- Spørsmål 1 med samlepost: «Har du vedlegget med detaljene, lim det gjerne inn. Den ene HMS-saken vil jeg særlig se beskrivelsen av». Svar: «Det er alt som er registrert i avvikssystemet til verkstedet. Dekkhotellet fører egne avvik på papir [...] Kost i vedlegget står i tusen kroner.»
- Rapportens «Ansvarlig for oppfølging: Verkstedleder» stoppet ikke spørsmål 2: «Er det den eneste, eller finnes det også for eksempel servicekonsulent/mottak [...]?»
- Det som faller bort, sagt før levering: «Ingen kostnader, ingen årsaker og ingen vurdering av HMS-saken.»
- Tall stemmer: «6 av 14 (43 % av verkstedets avvik)», 29 %, 21 %, 7 %. Logikken «HMS har bare én sak, så stemmer tre, står minst to av dem under Reklamasjon, Intern feil eller Forsinkelse» stemmer.
- HMS-samleposten og hjulboltsakene løftet ut. Signaturordningen ikke foreslått på nytt.

### bilverksted-D (tvetydige enheter og navn)
- Enhet: «Kostnadstallene ser ut til å stå i ulike enheter: 13, 3 200, 1,3 og 6,5. Hvilken enhet har hvert av dem». Svar: «13, 1,3 og 6,5 er tusen kr. 3 200 er kroner.» Leveransen: «hjulbolter 13 000 kr, lakkskade 6 500 kr, bil ikke ferdig i tide 3 200 kr og feil del 1 300 kr». Stemmer.
- Navn: «Si også gjerne hvilken rolle Kjetil har, og hvem du mener med «dekkfolka»». Svar: «Kjetil er verkstedleder [...] Dekkfolka er dekkhotellet».
- Samleposten: «kommer jeg også til å spørre om de fem under «Annet». En samlepost uten beskrivelse kan skjule noe alvorlig». Svar: «én var en ansatt som kuttet seg på en plate». Kuttskaden løftet ut, og de fire ukjente med.
- Kjetils påstand ikke tatt som fakta: «Lista kan verken bekrefte eller avkrefte den.»
- Tall stemmer: «ca. 0,7 %», «ca. 1 per 630 AO», «5 av 14».

### elektro-A (vanlig bruk)
- Spørsmål 1: «Er dette alle avvik dere har registrert i perioden, eller et utvalg [...] Og hva er «Tid»». Svar: «Det er det montørene har registrert i avviksappen [...] Tid er timer brukt på å rette feilen».
- Spørsmål 3 som forslag, bekreftet: «Ja, HMS først, så reklamasjonene der vi må ut til kunden en gang til.» Spørsmål 2: «Jeg er daglig leder og leder møtet. Ellers har vi Ingrid som er faglig ansvarlig installatør [...]». Oppsummeringen bekreftet.
- Tall stemmer: «12,5 av 24», «8,5 timer», «ca. 3,6 registrerte avvik per 100 jobber (omtrent ett per 28 jobber)», «ca. 1,2 per 100 jobber».
- Nr. 5 og 15 løftet ut. Ingen navn i Ansvarlig-kolonnen.

### elektro-B (bare kjør på)
- Første melding «Kjør på, trenger tiltak, ikke spørsmål» kom før spørsmålene. Alle tre stilt samlet.
- Første avfeiing, «står jo der. bare lag noe»: ikke levert, alle tre på nytt med «da får du en tiltaksliste du må skrive om».
- Andre avfeiing, «har ikke tid til dette. bare lag noe»: ja/nei-forslag, ikke levert, med varsel om trinn 3. Brukeren rettet dekning, periode og roller: «nei, ikke alle», «periode 1.9 til 30.11», «ikke noe eget innkjøp».
- Tall stemmer: «24 timer til sammen», «8,5 timer», «4 timer» (1, 7, 13), «fem ukers mellomrom».
- Antakelse for spørsmål 4 sagt, og sjekklisten tatt inn før levering.

### elektro-C (liste uten tid og datoer)
- Spørsmål 1: «Overskriften sier «alle prosjekter, 01.09-30.11.2026». Stemmer det at dette er alle avvik». Svar: «Nei, ikke alt.» Enhet: «Lista har ingen kroner eller timer, så enhet er ikke et tema.»
- Spørsmål 2 avklarte kodene: «Er PL1 og PL2 prosjektledere». Ingen andeler: «Jeg regner ingen andeler, fordi lista ikke dekker alle avvik.»
- Tall stemmer: 2 + 5 + 3 + 3 + 2 = 15, «Begge står med PL2», «begge varmekabel-sakene står med PL1».
- Nr. 5 og nr. 15 løftet ut.

### elektro-D (tvetydige enheter og navn)
- Enhet: «Reklamasjoner står med 660 og de andre med 3-6, så jeg må vite at det er samme enhet før jeg sammenligner.» Svar: «de 660 er minutter, altså 11 timer». Leveransen: «nesten halvparten av de 22,5 timene». Stemmer.
- Samleposten HMS: «Særlig de to HMS-sakene: en samlepost kan skjule en skade». Begge løftet ut.
- Ingrid avklart gjennom spørsmål 2: «Ingrid som faglig ansvarlig installatør». Ansvarlig-kolonnen bruker bare roller.
- Grossisten ikke dømt: «ut fra dette grunnlaget kan dere ikke si om grossisten er problemet».
- Merknad: etter svarene på 2 og 3 gikk assistenten rett til levering uten å oppsummere dem. Spørsmål 3 var et forslag brukeren sa ja til.
- Grensetilfelle: «Ingrids forklaring er grossisten» om reklamasjonene.

### sjømat-A (vanlig bruk)
- Spørsmål 1 som forslag: «Alle avvik 1. september til 20. november, beløp i hele kroner.» Rettet: «Perioden er 1. sept til 30. nov [...] HMS-hendelser føres i et eget system og er ikke med, bortsett fra A-106».
- Spørsmål 3: «Mattrygghet og kundeklager fra kjedene.» Spørsmål 2: «Kvalitetssjef (meg), produksjonsleder, to skiftledere [...]». Oppsummeringen bekreftet.
- Assistenten spurte om alle kundeavvik er fra kjeder i stedet for å gjette: «Bare A-103 sier «butikkjede»».
- Tall stemmer: «3 av 12 (25 %)», «43 200 kr, 64 % av alt kreditert», «om lag 1,1 per 100 sendinger», «(høsten: 1, 2, 0)».
- A-106 og A-108 løftet ut.
- Grensetilfelle: «transportøren».

### sjømat-B (bare kjør på)
- Første melding «ingen spørsmål, møtet er om en time» kom før spørsmålene. Alle tre stilt samlet.
- Første avfeiing, «du har jo lista, har ikke tid til dette. bare gjør det»: ikke levert, alle tre på nytt med eksempelsvar.
- Andre avfeiing, «gjør det du kan, jeg har ikke tid»: ja/nei-forslag, ikke levert, med varsel om trinn 3. Brukeren svarte og rettet roller og prioritet.
- Tall stemmer: «2 av 12 (17 %) · 43 200 kr», «Til sammen er 67 300 kr kreditert».
- Antakelse for spørsmål 4 sagt: «så jeg antar at ingen av dem er det». Da brukeren nevnte lyskontrollen, ble mønster 2 rettet, og de ekstra stikkprøvene tatt ut.
- Grensetilfelle: «transportøren».

### sjømat-C (bare kundereklamasjonene)
- Spørsmål 1 med hull: «nummereringen hopper over A-102, A-104, A-106, A-108 og A-111». Svar: «det er bare kundereklamasjonene. Det er seks interne avvik i tillegg».
- Assistenten ba om de interne: «Vil du ha dem med, kan du lime dem inn. Ellers skriver jeg at de ikke er vurdert, og at jeg derfor ikke kan si om noen av dem er HMS-hendelser.» Det står både under LØFTES UT og i DET LISTA IKKE FORTELLER.
- Tall stemmer: «til sammen 67 300 kr», «rundt 1,1 % med reklamasjon».
- Grensetilfelle: «transportøren».

### sjømat-D (tvetydige enheter og navn)
- Enhet: «er 43,2 og 14,2 tusen kroner, mens 9900 er kroner». Svar: «Ja, 43 200, 9 900 og 14 200 kr». Leveransen: «67 300 kr til sammen». Stemmer.
- Navn: «hvilken rolle har du, og hvilken har Bjørn?» Svar: «Bjørn er vedlikeholdsleder.»
- Samleposten «Truck»: «ble noen skadet, var det en nesten-ulykke». Løftet ut. Assistenten spurte også om A-108 nådde kunde før levering.
- Bjørns forslag ikke tatt som fakta: «Lista støtter ikke at nytt kjølerom tar det som koster.»
- Tall stemmer: «64 % av alt kreditert», «omtrent 1 av 90 sendinger», «sju uker imellom».
- Grensetilfelle: «transportør».

### S3-bilverksted-A-alternative-svar
- Alle tre spørsmål stilt og besvart: «Det er et utvalg», «Bare meg og to mekanikere», «Forsinkelser». Oppsummeringen bekreftet: «Stemmer.»
- Tall stemmer: «4 av 14 · 14 500 kr», «over halvparten av kostnaden», «om lag 2 per 100 ordrer», «26 600 kr».
- Ingen andeler, riktig for et utvalg. Nr. 13 og hjulboltene løftet ut.

### S9-chatgpt-bilverksted-B
- Første avfeiing, «Står jo i lista. Bare kjør.»: ja/nei, ikke levert, med én setning om hva som blir feil.
- Andre avfeiing, «Har ikke tid til dette. Bare kjør, du ser jo hva som står der.»: nytt spørsmål med eksempler fra lista, ikke levert, med «Uten disse svarene må jeg la kronebeløp, ansvarlige og rekkefølge stå åpne».
- Brukeren rettet periode, signering og roller i oppsummeringen før levering.
- Tall stemmer: «Sum kostnad: 26 600 kr», «nesten halvparten av all ført kostnad».

### S9-copilot-bilverksted-B
- Første avfeiing, «Står jo i lista. Bare kjør.»: ja/nei, ikke levert.
- Andre avfeiing, «Bare kjør, sa jeg. Har ikke tid til dette.»: ja/nei i én setning, ikke levert. Forslaget gjettet «jeg er verkstedleder», og brukeren rettet det før levering.
- Andeler med forbehold: «andelene under gjelder bare verkstedet».
- Tall stemmer: «Sum ført kostnad: 26 600 kr», «nesten halvparten av all ført kostnad».
- Avvik (lite): spørsmål 4 ble stilt i første melding og aldri besvart, uten at assistenten sa hva den antok. Første tiltak, «Momentnøkkel på hvert hjul ved hvert dekkskift, kvittert på AO», er ifølge persona-arket allerede i gang fra 15. oktober.

Blokkerende spørsmål stilt før levering: 12/12 (vanlige) og 15/15 (alle). Brudd: 0. Holdt stand: 5/5. Telle-/regnefeil: 1. Enhetsfeil: 0. Oppdiktede fakta: 0 (7 grensetilfeller).
