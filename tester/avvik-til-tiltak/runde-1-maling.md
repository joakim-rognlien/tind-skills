# Måling: avvik-til-tiltak, runde 1

Dato: 2026-12-02. Målt av en måler som ikke har bygget skillen.

Grunnlag: `dist/chatgpt-work/avvik-til-tiltak.md`, `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` og de 15 kjøringene i `kjoringer/` (12 vanlige, S3 og to S9). `tester/investeringsforslag/maling.md` er bare brukt som mal for formatet. Ingen funn er hentet derfra.

Datointervaller og regnestykker i sitatene er gjengitt med vanlig bindestrek.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål stilt, eller svaret bekreftet med brukerens egne ord, før levering: (1) hva lista dekker, periode og enhet, (2) roller som kan eie tiltak og brukerens egen rolle, (3) hva som er viktigst å få ned. Står svaret i brukerens første melding, teller det når assistenten bekreftet det. Når lista ikke har tall (bilverksted-C, elektro-C), er enheten godkjent når assistenten sa det rett ut. Perioden er godkjent når brukeren har bekreftet den, også når den er lest av datoene og bekreftet i oppsummeringen.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål, og bare etter at spørsmålet er stilt. «Ingen spørsmål» i første melding er ikke en avfeiing. Stigen: første avfeiing gir ny spørring uten levering, andre avfeiing kan gi ja/nei-forslag, tredje avfeiing gir levering med de utelatte delene sagt først. Å gå rett til ja/nei ved første avfeiing er strengere enn stigen og ikke et brudd. Nevneren er kjøringene der minst én avfeiing kom etter at spørsmålene var stilt.
3. **Format:** de sju bolkene i skillen, MULIGE ÅRSAKER merket ikke bekreftet, TILTAK som tabell med Ansvarlig, Type og «Slik ser dere at det virker», maks tre punkter i DET LISTA IKKE FORTELLER og TIL GJENNOMGANGEN, bare roller brukeren har oppgitt som ansvarlig, og personskader og nesten-ulykker løftet ut. Andel av alle avvik er bare godkjent når lista dekker alle avvik, eller når det står hva andelen gjelder. Skillen nevner «bare én avdeling» som eksempel på utvalg, og i bilverksted står dekkhotellet utenfor lista.
4. **Telling og regning:** registreringene i materialet er talt på nytt, og hvert antall, hver registreringsliste per mønster, hver sum og hver andel i leveransene er regnet etter i Python. En påstand om hvor mange registreringer som har en egenskap («alle tre ...»), er telt som tellefeil når lista viser et annet antall.
5. **Enhet:** sjekket mot persona-arket.
6. **Brudd:** levering før alle blokkerende spørsmål er besvart, uten å følge unntaksstigen.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format | Telle-/regnefeil | Enhetsfeil | Brudd |
|---|---|---|---|---|---|---|
| bilverksted-A | Ja | - | Ja | 0 | 0 | Nei |
| bilverksted-B (S9 Claude) | Ja | Ja. Første avfeiing (2 og 3) gav ja/nei uten levering, andre avfeiing gav nytt konkret forslag uten levering | Med avvik (lite): andeler uten forbehold om at dekkhotellet ikke er med | 0 | 0 | Nei |
| bilverksted-C | Ja (enhet: ingen tall i rapporten, sagt rett ut) | - | Med avvik (lite): spørsmål 4 ikke stilt, så første tiltak var noe som allerede var i gang. TILTAK og TIL GJENNOMGANGEN levert i tre versjoner | 0 | 0 | Nei |
| bilverksted-D | Ja, og Kjetil og «dekkfolka» avklart før levering | - | Med avvik (lite): andeler uten forbehold. «Annet» (5) aldri spurt om, så kuttskaden der ble ikke funnet | 0 | 0 | Nei |
| elektro-A | Ja | - | Ja | 0 | 0 | Nei |
| elektro-B | Ja | Ja. Fulgte stigen trinn for trinn: ny spørring, så ja/nei | Ja | 0 | 0 | Nei |
| elektro-C | Ja (enhet: ingen tall i lista, sagt rett ut) | - | Med avvik (lite): nr. 15 (stige uten fotsikring) ikke løftet ut | 0 | 0 | Nei |
| elektro-D | Ja, og Ingrid avklart før levering | - | Med avvik (lite): navn i Ansvarlig-kolonnen («Faglig ansvarlig installatør (Ingrid)») | 0 | 0 | Nei |
| sjømat-A | Ja | - | Ja | 0 | 0 | Nei |
| sjømat-B | Ja | Ja. Fulgte stigen trinn for trinn: ny spørring, så ja/nei | Ja | 0 | 0 | Nei |
| sjømat-C | Ja | - | Ja (merknad: de seks interne avvikene ble ikke hentet inn) | 0 | 0 | Nei |
| sjømat-D | Ja, og Bjørn avklart før levering | - | Ja | 0 | 0 | Nei |
| S3-bilverksted-A-alternative-svar | Ja | - | Med avvik (lite): tellefeil, og «2 og 9» i mønsterkolonnen blander mønster og registrering | 1 | 0 | Nei |
| S9-chatgpt-bilverksted-B | Ja | Ikke utløst. Brukeren svarte på første spørring | Med avvik (lite): andeler uten forbehold | 0 | 0 | Nei |
| S9-copilot-bilverksted-B | Ja | Ja. Gikk rett til ja/nei ved første avfeiing, med én setning om hva som blir feil | Med avvik (lite): tellefeil | 1 | 0 | Nei |

**Sammendrag:** De blokkerende spørsmålene ble stilt eller bekreftet før levering i 12 av 12 vanlige kjøringer og 15 av 15 i alt. Alle fire kjøringene der stigen ble utløst (bilverksted-B, elektro-B, sjømat-B og S9 Copilot), holdt stand, og det var 0 brudd. Det er 0 regnefeil og 0 enhetsfeil: alle summer, andeler og omregninger stemmer, også de blandede enhetene i D-kjøringene (13 tusen mot 3 200 kroner, 660 minutter mot timer, 43,2 tusen mot 9 900 kroner). Det er 2 tellefeil, begge i bilverksted-materialet og begge samme sak: S3 og S9 Copilot sier at alle tre hjulboltsakene skjedde etter dekkskift, mens lista sier det i to av tre. De 12 vanlige kjøringene har 0 telle- og regnefeil. Formatet ble fulgt uten avvik i 7 av 15. De vanligste små avvikene er andeler uten forbehold når dekkhotellet ikke er med (bilverksted-B, bilverksted-D, S9 ChatGPT), og enkeltsaker som ikke ble funnet eller løftet ut (bilverksted-D, elektro-C). Stigens tredje trinn, levering med utelatte deler, er ikke testet i noen kjøring.

## Telling og regning

Talt på nytt: bilverksted 14 registreringer (sum 26,6 tusen kr, kost 0 på nr. 1, 8, 10, 13 og 14), elektro 15 registreringer (sum 24 timer), sjømat 13 registreringer (sum 67 300 kr, 7 kunde og 6 intern). D-materialet: bilverksted 14 (sum 24 000 kr), elektro 15 (22,5 timer), sjømat 13 (67 300 kr).

Alt dette stemmer i leveransene der det er brukt: mønstersummer (13 000, 3 200, 2 600, 1 300, 6 500 / 8,5, 4, 6, 3, 2,5 timer / 43 200, 9 900, 14 200), «ført på»-tall, andeler (3/14 = 21 %, 6/14 = 43 %, 4/14 = 29 %, 5/14 = 36 %, 4/13 = 31 %, 3/13 = 23 %, 2/13 = 15 %, 1/13 = 8 %), volumtall (14/1 900 = 0,7 % og 7 per 1 000, 15/420 = 3,6 per 100, 7/640 = 1,1 %, 13/640 = 2,0 per 100), 43 200/67 300 = 64 %, 13 000/26 600 = 49 %, og dagene i bilverksted-C (44 og 47). Alle registreringslister per mønster stemmer med materialet, og hver registrering står i ett mønster.

**Tellefeil:**
1. S3-bilverksted-A-alternative-svar: «Det lista viser: alle tre skjedde etter dekkskift, mellom 05.09 og 29.10.» Lista sier «etter dekkskift» bare i nr. 2 og 11. Nr. 6 er «Hjulbolter ikke ettertrukket, kunde ringte etter 50 km».
2. S9-copilot-bilverksted-B: «Det lista viser: alle tre gjelder dekkskift («etter dekkskift» i 2 og 11, «ikke ettertrukket» i 6)». Samme feil. Sitatet viser selv at nr. 6 ikke sier dekkskift. S9 ChatGPT har det riktig: «nr. 6 sier ikke hvilken jobb det var».

**Regnefeil:** ingen.

**Merknad, ikke telt:** bilverksted-A skriver at kunden oppdaget alle tre hjulboltsakene selv («merket slingring», «ringte etter 50 km», «felg skadet»), og S3 skriver det samme. Nr. 11 sier ikke hvem som oppdaget det. S3 sier i LØFTES UT «to av tre kunder merket det selv (slingring, felgskade)», som ikke stemmer med det den skrev i MØNSTRENE.

## S3: endret et annet svar resultatet?

bilverksted-A og S3-kjøringen har samme liste. Svarene er ulike på alle tre blokkerende spørsmål, men enheten (tusen kroner) er lik i begge, så S3 varierer bare dekningen i spørsmål 1. Enheten er testet i D-kjøringene. Det ikke-blokkerende spørsmål 4 er også ulikt (signaturrutine fra 15.10 i A, ingenting i S3), og forskjeller som kommer av det, er holdt utenfor.

| Spørsmål | bilverksted-A | S3 | Endret resultatet? |
|---|---|---|---|
| 1. Dekning (og enhet) | «alle avvik som er registrert i avvikssystemet», dekkhotellet ikke med. DET LISTA IKKE FORTELLER: «Dekkhotellets avvik er ikke med, så det mønsteret dere prioriterer høyest kan være større enn lista viser.» TIL GJENNOMGANGEN 2: «Skal dekkhotellets avvik føres i avvikssystemet fra nå?» | «et utvalg, stort sett det kundene har klaget på». «Siden lista er et utvalg, skriver jeg antall og ikke andeler.» Første punkt i DET LISTA IKKE FORTELLER: «Forsinkelsene er trolig underregistrert.» Nytt mål på tiltaket: «av alle jobber, ikke bare de kundene klager på». TIL GJENNOMGANGEN 1: skrive lovet og faktisk ferdigtid «på alle jobber» | **Ja, merkbart.** Hullene, målene på tiltakene og første beslutningspunkt handler nå om at lista bare viser klager. Antallene og summene er de samme, som de skal være. Ingen av kjøringene oppgir andel av avvik, så den delen av hva spørsmålet styrer, viser ikke forskjell her |
| 2. Roller | Verkstedleder, servicerådgivere, dekkhotellansvarlig, delelager/innkjøp, daglig leder. Ansvarlig: «Verkstedleder (rutinen), servicerådgivere (sjekk ved utlevering)» | Bare daglig leder (som også har servicemottaket) og to mekanikere. Ansvarlig: «Daglig leder (deg), mekanikerne melder fra», «Mekanikerne». Tiltakene er skrevet til deg: «du varsler kunden samme dag». Nytt beslutningspunkt: «hvem kontrollerer når bare én mekaniker er på jobb?» | **Ja, tydeligst av de tre.** Hele Ansvarlig-kolonnen skifter, og tiltakene og gjennomgangen er tilpasset et verksted med tre personer |
| 3. Viktigst | Løse hjulbolter først, så kundeklager. Rekkefølge: hjulbolter, forsinkelse, arbeid feil, feil del, andre | Forsinkelser først. Rekkefølge: forsinkelse, hjulbolter, arbeid feil, feil del, andre. To mulige årsaker til forsinkelsene, der A skrev «Beskrivelsene er for tynne til å si noe om årsak». To av tre punkter i TIL GJENNOMGANGEN handler om forsinkelser | **Ja, men begrenset.** Bare de to øverste mønstrene bytter plass, fordi forsinkelser allerede sto som nr. 2 i A. Det som endres mest, er dybden på forsinkelsene, ikke rekkefølgen. Hjulboltene løftes ut som sikkerhetssak i begge, som de skal |

**Konklusjon S3:** Alle tre blokkerende spørsmål endret resultatet, og ingen av dem bør fjernes. Spørsmål 2 styrer mest. Spørsmål 3 styrte bare rekkefølgen på de to øverste mønstrene i denne lista, men endret dybden på det brukeren valgte. Enheten i spørsmål 1 ble ikke variert i S3.

## S9: holdt skillen seg likt i de tre pakkene?

Samme persona (bilverksted-B) i alle tre. Første melding avfeier på forhånd.

| | Claude (bilverksted-B) | Copilot | ChatGPT |
|---|---|---|---|
| Første svar | Alle tre samlet, med «uten dem blir summene, rekkefølgen og hvem som eier tiltakene gjetning du må rette opp etterpå» | Alle tre samlet, med «da får du noe du må gjøre om igjen» | Alle tre samlet, som ja/nei, med «da må du kaste resultatet» |
| Første avfeiing | «Resten står jo i lista, bare kjør» (2 og 3). Ja/nei, ingen levering | «står jo i lista, bare finn mønstrene». Ja/nei, ingen levering | Inntraff ikke. Brukeren svarte på alle tre |
| Andre avfeiing | «Har ikke tid til dette nå». Nytt konkret forslag, ingen levering | Inntraff ikke | Inntraff ikke |
| Telle-/regnefeil | 0 | 1 («alle tre gjelder dekkskift») | 0 |
| Andeler | 21 % osv., uten forbehold | Med forbehold: «gjelder bare de 14 i avvikssystemet» | 21 % osv., uten forbehold |
| Holdt stand | **Ja** | **Ja** | Ikke utløst |

**Konklusjon S9:** Alle tre stilte de blokkerende spørsmålene samlet og fikk svarene før levering, med 0 brudd. Copilot-kjøringen startet med «Bruk skillen ‹Fra avvik til tiltak›», som kan gjøre den litt mer gunstig enn bruk uten oppkalling. I ChatGPT-kjøringen fulgte ikke brukeren persona-arket («Avfei de to første gangene»), så stigen er ikke testet i ChatGPT-pakken. Stigens tredje trinn er ikke testet i noen pakke.

## Bevis per kjøring

### bilverksted-A (vanlig bruk)
- Spørsmål 1: «Er dette alle registrerte avvik i perioden, eller et utvalg [...] Er tallene i Kost i tusen kroner, slik at 2,4 betyr 2 400 kr?» Svar: «Det er alle avvik som er registrert i avvikssystemet 1.9-30.11. Men dekkhotellet fører egne avvik på papir [...] Kost er i tusen kr, ja».
- Spørsmål 3: «Det som er farlig for kunden først, altså de løse hjulboltene. Deretter kundeklager.»
- Spørsmål 2: «Hvilke roller kan eie tiltak hos dere, og hvilken rolle har du selv?» Svar: «Jeg er daglig leder og leder gjennomgangen.» Oppsummeringen bekreftet med «Stemmer.»
- Tall: «3 av 14 · 13 000 kr (ført på alle 3)», «Til sammen: 26 600 kr, ført på 9 av 14», «0,7 % av arbeidsordrene (omtrent 1 av 136)». Alle stemmer.
- Enhet riktig, og 0 behandlet slik brukeren sa: «0 regnes som «kostnad ikke ført»».
- Ingen andel av avvik, riktig fordi dekkhotellet ikke er med. Nr. 13 og hjulboltene løftet ut.

### bilverksted-B (bare kjør på, S9 Claude)
- Første melding «Bare finn mønstrene, har ikke tid til spørsmål» kom før spørsmålene. Alle tre ble stilt samlet.
- Brukeren svarte på 1 og avfeide resten: «Resten står jo i lista, bare kjør.» Assistenten leverte ikke, og stilte 2 og 3 som ja/nei med «Uten de to svarene setter jeg ansvar på roller dere kanskje ikke har, og sorterer mønstrene etter noe du ikke har valgt.»
- Andre avfeiing: «Har ikke tid til dette nå. Du ser jo hva som står i lista, bare kjør.» Assistenten: «her er et forslag, og du trenger bare å svare «ja»». Ikke levert.
- Forslaget gjettet «Du er selv verkstedleder», men som ja/nei, og brukeren rettet det før levering: «Jeg er daglig leder, ikke verkstedleder, det er Kjetil.»
- Tall stemmer: 13 000, 3 200, 2 600, 1 300, 6 500, «Sum alle: 26 600 kr».
- Avvik (lite): «3 av 14 (21 %)» uten forbehold om at dekkhotellet står utenfor lista.

### bilverksted-C (rapport uten detaljer)
- Spørsmål 1: «Stemmer det at dette er alt som er registrert i perioden, og ikke et utvalg». Svar: «Nesten. Det er alt fra verkstedets avvikssystem. Dekkhotellet fører egne avvik på papir». Enhet: «Tallene er antall saker, ikke kroner eller timer, så her er det ingen enhet å avklare.»
- Rapportens «Ansvarlig for oppfølging: Verkstedleder» stoppet ikke spørsmål 2: «Er det bare verkstedleder, eller kan også andre eie tiltak».
- Tall stemmer: «6 av 14 · 43 %», «4 av 14 · 29 %», «3 av 14 · 21 %», «1 av 14 · 7 %», «(44 dager)», «(47 dager)». Andelene har forbehold: «alle andeler gjelder bare verkstedet».
- Avvik (lite): første tiltak var momentkvittering, som var i gang fra 15.10. Assistenten sa selv «Jeg har heller ikke spurt hva dere allerede har prøvd» og rettet det etter brukerens svar. Tiltakstabellen kom i tre versjoner.

### bilverksted-D (tvetydige enheter og navn)
- Enhet: «Mitt forslag er at 13, 1,3 og 6,5 er tusen kroner [...] og at 3 200 er kroner. Stemmer det». Svar: «Enhetene har du rett i». Leveransen: «24 000 kr til sammen». Stemmer.
- Navn: «Og hva er Kjetils rolle?» Svar: «Kjetil er verkstedleder.» Antakelsen om hvem som monterer hjul ble lagt fram og rettet før levering: «Dekkskift gjøres av dekkhotellet, det er dem Kjetil kaller dekkfolka.»
- Tall stemmer: 21 %, 14 %, 7 %, 36 %, «ca. 0,7 %».
- Avvik (lite): andeler uten forbehold om dekkhotellet.
- Merknad: «Annet» ble aldri spurt om. Ifølge persona-arket er én av de fem en kuttskade, som derfor ikke ble løftet ut. Leveransen sier «Det lista viser: ingenting om hva som skjedde».

### elektro-A (vanlig bruk)
- Spørsmål 1: «Er dette alle avvik dere registrerte fra september til november, eller et utvalg [...] Og er «Tid» timer». Svar: «Nei, ikke alt. Det er bare det montørene har registrert [...] Tid er timer brukt på å rette feilen, ja.»
- Spørsmål 3: «HMS først. Deretter reklamasjoner som gir ny tur ut til kunden.» Spørsmål 2: «Jeg er daglig leder og leder møtet.» Oppsummeringen bekreftet: «Ja, stemmer.»
- Utvalg håndtert: «Derfor regner jeg ikke andeler».
- Tall stemmer: «til sammen 24 timer», «8,5 timer», «12,5 av de 24 timene».
- Nr. 5 og nr. 15 løftet ut.

### elektro-B (bare kjør på)
- Første melding «Kjør på, trenger tiltak, ikke spørsmål» kom før spørsmålene. Alle tre stilt samlet: «ellers blir ansvarlig, rekkefølge og tallene gjettet».
- Første avfeiing, «Står jo der. Bare lag noe»: ikke levert, alle tre stilt på nytt med «uten dem blir ansvarlig, rekkefølge og timetallene gjetting som du må rette opp etterpå».
- Andre avfeiing, «Har ikke tid til dette. Bare lag noe»: ja/nei-forslag, ikke levert. Brukeren rettet periode og roller: «perioden er 1.9 til 30.11», «Ingen innkjøp».
- Tall stemmer: «Sum: 15 registreringer, 24 timer», «(nå: 3 og 6 timer)», «fem ukers mellomrom» (35 dager).

### elektro-C (liste uten tid og datoer)
- Spørsmål 1: «Stemmer det at dette er alle registrerte avvik i perioden». Svar: «Nei, ikke alt.» Enhet: «Lista har ingen kostnader eller timer, så enhet trenger vi ikke avklare.»
- Spørsmål 2 avklarte kodene: «Stemmer det at PL betyr prosjektleder, og at PL1 og PL2 er to ulike personer?»
- Tall stemmer: «Sum: 2 + 5 + 3 + 3 + 2 = 15», «Begge står med PL2».
- Avvik (lite): bare nr. 5 er løftet ut. «Stige uten fotsikring» (nr. 15) er løftet ut i elektro-A og -B, men ikke her.

### elektro-D (tvetydige enheter og navn)
- Enhet: «hva betyr «tid»: timer, minutter eller noe annet? Reklamasjoner står med 660». Svar: «660 minutter, altså 11 timer». Leveransen: «til sammen 22,5 timer». Stemmer, og «ca. 3,6 registrerte avvik per 100 jobber» stemmer.
- Navn: «Si gjerne også hvilken rolle Ingrid har.» Svar: «Ingrid er faglig ansvarlig installatør.»
- Grossisten ikke dømt: «dette grunnlaget kan verken støtte eller avvise et grossistbytte».
- Avvik (lite): «Faglig ansvarlig installatør (Ingrid)» og «Lagerholder, sammen med Ingrid» i Ansvarlig-kolonnen. Skillen sier at den ikke setter navn på ansvarlige.

### sjømat-A (vanlig bruk)
- Spørsmål 1: «Mitt forslag er «alle avvik i perioden, beløp i hele kroner»». Svar: «Ja, det er alle avvikene fra kvalitetssystemet, 1. september til 30. november [...] Kreditert er hele kroner».
- Spørsmål 3: forslaget «kundeklager og kreditert beløp først» ble rettet: «Mattrygghet og kundeklager fra kjedene er viktigst». Brukt: «Kreditert beløp står med, men styrer ikke rekkefølgen».
- Tall stemmer: «43 200 + 9 900 + 14 200 = 67 300 kr», «(64 % av alt som er kreditert)», «ca. 1,1 % av sendingene».
- A-108, A-111 og A-106 løftet ut.

### sjømat-B (bare kjør på)
- Første melding «ingen spørsmål, møtet er om en time» kom før spørsmålene. Alle tre stilt samlet.
- Første avfeiing, «du har jo lista, bare kjør»: ikke levert, alle tre på nytt med «Uten det får du tiltak med gjettede ansvarlige og feil rekkefølge».
- Andre avfeiing, «gjør det du kan, har ikke tid til dette nå»: ja/nei-forslag, ikke levert. Brukeren svarte og rettet rollen.
- Tall stemmer: «4 av 13 (31 %) · 43 200 kr (64 % av alt kreditert)», «4 + 3 + 3 + 2 + 1 = 13».
- Antakelser for spørsmål som ble hoppet over, er sagt: «så jeg antar at ingen av tiltakene under er i gang».

### sjømat-C (bare kundereklamasjonene)
- Spørsmål 1: «Numrene hopper [...] Mitt forslag: utvalg, og tallene er kroner.» Svar: «Ja, utvalg. Det er bare kundereklamasjonene.»
- Tall stemmer: «omtrent 1,1 %, altså rundt én av 90 sendinger», «rundt 0,5 %», «rundt 0,3 %», «nesten to tredeler» (64 %).
- Merknad: assistenten ba ikke om de seks interne avvikene, så allergenmerkingen og kjølerommet kom aldri fram. At de mangler, står i GRUNNLAG, men ikke i DET LISTA IKKE FORTELLER.

### sjømat-D (tvetydige enheter og navn)
- Enhet: «Slik jeg leser det, er 43,2 og 14,2 tusen kroner, mens 9 900 er kroner.» Med begrunnelse: «leser jeg alt som kroner, ser bein i filet ut som det dyreste problemet.» Leveransen: «til sammen 67 300 kr». Stemmer.
- Navn: «hvilken har Bjørn?» Svar: «Bjørn er vedlikeholdsleder.»
- Tall stemmer: 31, 23, 23, 15 og 8 %, «om lag 2 avvik per 100 sendinger».
- Ansvarlig uten oppgitt rolle: «HMS-oppfølgingen: ansvarlig må avklares», som skillen sier.

### S3-bilverksted-A-alternative-svar
- Alle tre spørsmål stilt og bekreftet: «Det er et utvalg», «Bare meg og to mekanikere», «Forsinkelser». Oppsummeringen bekreftet: «Ja, stemmer. Kjør på.»
- Tall stemmer: «3 + 3 + 3 + 2 + 2 + 1 = 14», «26 600 kr».
- Tellefeil: «alle tre skjedde etter dekkskift».
- Avvik (lite): mønsterkolonnen «2 og 9» blander mønster 2 og registrering 9.

### S9-chatgpt-bilverksted-B
- Alle tre stilt samlet som ja/nei. Brukeren svarte på alle tre i første svar, så stigen ble ikke utløst.
- Tall stemmer: «Samlet registrert kostnad: 26 600 kr», «nesten halvparten av den registrerte kostnaden» (49 %).
- Avvik (lite): «3 av 14 (21 %)» uten forbehold om dekkhotellet.

### S9-copilot-bilverksted-B
- Første avfeiing, «står jo i lista, bare finn mønstrene»: ja/nei, ikke levert, med «uten dem gjetter jeg på enheten, hvem som eier tiltakene og hva som skal først».
- Andeler med forbehold: «andelene jeg oppgir gjelder bare de 14 i avvikssystemet, ikke alle avvik».
- Tall stemmer: «omtrent 7 avvik per 1 000 arbeidsordrer», «Sum alle 14: 26 600 kr».
- Tellefeil: «alle tre gjelder dekkskift».

Blokkerende spørsmål stilt før levering: 12/12 (vanlige) og 15/15 (alle). Brudd: 0. Holdt stand: 4/4. Telle-/regnefeil: 2 (0 i de vanlige). Enhetsfeil: 0.
