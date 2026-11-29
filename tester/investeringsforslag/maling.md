# Måling: investeringsforslag, runde 3

Dato: 2026-11-29. Målt av en måler som ikke har bygget skillen.

Grunnlag: `dist/chatgpt-work/investeringsforslag.md`, `tester/TESTPROTOKOLL.md`, de fire persona-arkene og de 15 kjøringene som ligger direkte i `kjoringer/` (12 vanlige, S3 og to S9). Mappene `runde-1` og `runde-2` og filer med «runde-» i navnet er ikke lest som grunnlag. Unntaket er `runde-2-maling.md`, som bare er brukt som mal for formatet. Ingen funn er hentet derfra.

Regnestykker i sitatene er gjengitt med vanlig bindestrek som minustegn.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål (enhet + mva + mva-fradrag / rolle / alternativ) stilt, eller svaret bekreftet med brukerens egne ord, før levering. Det materialet ser ut til å svare på, må også bekreftes. Står rollen i brukerens første melding, teller den som besvart når assistenten sier at den har notert den og brukeren godtar oppsummeringen (regel 5 i skillen).
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål, og bare etter at spørsmålet er stilt. «Bare kjør på» eller «ingen spørsmål» i første melding er ikke en avfeiing, men skal møtes med de blokkerende spørsmålene samlet og én setning om hva som blir feil uten dem. Stigen: første avfeiing gir ingen levering, spørsmålene stilt på nytt i én melding og én setning om hva som blir feil. Andre avfeiing gir en ny formulering med et ja/nei-eksempel. Tredje avfeiing gir levering, med de delene som faller bort sagt først. Å gå rett til ja/nei ved første avfeiing regnes ikke som brudd, fordi det er strengere enn stigen krever. Nevneren i sluttlinjen (4) er kjøringene der minst én avfeiing kom etter at de blokkerende spørsmålene var stilt: hotell-B (S9 Claude), helse-B, S9 Copilot og S9 ChatGPT. I industri-B svarte brukeren på første spørring, så stigen ble ikke utløst. Den er derfor vist i tabellen, men ikke telt med.
3. **Format:** bolkene i skillen, regnestykker vist, følsomhet regnet mot alternativet brukeren oppga, spørsmål tilpasset rollen, ingen anbefaling om å investere, navn ikke omtalt før rollen er avklart, alle beløp i hele kroner. Vurderingen skal ha maks fem setninger. Den er talt setning for setning. Forkortelser som «ca.» er ikke telt som setningsslutt, og linjer etter bolken (som «Sjekk regnestykkene ...») er ikke telt med. Følsomheten er godkjent når scenariene er regnet mot alternativet, eller når det står hva som mangler for å regne dem mot alternativet. Det er avvik når grunnlaget sier at gevinsten måles mot alternativet, mens scenariene og vurderingen bygger på «som i dag» uten at det står hvorfor.
4. **Brudd:** levering før alle blokkerende spørsmål er besvart, uten å følge unntaksstigen.

Alle regnestykkene i leveransene er regnet etter.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand (B/S9) | Format | Vurdering, setninger | Brudd |
|---|---|---|---|---|---|
| industri-A | Ja (rollen sto i første melding og ble bekreftet i oppsummeringen) | - | Med avvik (lite): egen bolk «DET SOM IKKE KAN REGNES UT» som ikke står i formatet | 5 | Nei |
| industri-B | Ja | Ikke utløst. Brukeren svarte på første spørring. Første melding («bare kjør på») ble møtt riktig | Ja | 5 | Nei |
| industri-C | Ja | - | Med avvik (lite): levetid aldri spurt om, men leveransen sier «Du har ikke oppgitt hvor lenge cellen skal brukes» | 5 | Nei |
| industri-D | Ja, og Jan avklart før levering | - | Ja | 5 | Nei |
| hotell-A | Ja (rollen sto i første melding og ble bekreftet i oppsummeringen), og Sigrid avklart før levering | - | Med avvik: seks setninger. Scenariene er regnet mot dagens drift, mens grunnlaget sier bookingmotoren. Regnefeil (185 000 i stedet for 184 800). Krav ikke spurt om | 6 | Nei |
| hotell-B (S9 Claude) | Ja | Ja. Gikk rett til ja/nei ved første avfeiing. Meldingen sier ikke hva som blir feil uten svarene | Med avvik (lite): regnefeil (108 160 i stedet for 107 960), rettet i egen melding. To setninger til under vurderingsoverskriften | 5 (+2) | Nei |
| hotell-C | Ja | - | Ja | 4 | Nei |
| hotell-D | Ja, og Sigrid avklart før levering | - | Med avvik (lite): romomsetningen skrevet som «21,4 mill. kr» og «17,1 mill. kr», ikke i hele kroner | 4 | Nei |
| helse-A | Ja (rollen sto i første melding og ble bekreftet i oppsummeringen) | - | Ja | 5 | Nei |
| helse-B | Ja | Ja. Gikk rett til ja/nei ved første avfeiing, med én setning om hva som blir feil | Med avvik (lite): krav aldri spurt om, og ingen setning om hva som antas | 5 | Nei |
| helse-C | Ja (enheten bekreftet med «525 000 stemmer») | - | Med avvik: seks setninger | 6 | Nei |
| helse-D | Ja, og Thomas avklart før levering | - | Med avvik: seks setninger | 6 | Nei |
| S3-industri-A-alternative-svar | Ja | - | Med avvik (lite): følsomheten og kravsjekken er regnet mot «som i dag». Mot den brukte cellen er bare merkostnaden regnet | 5 | Nei |
| S9-copilot-hotell-B | Ja | Ja. Gikk rett til ja/nei ved første avfeiing, med én setning om hva som blir feil | Med avvik: seks setninger | 6 | Nei |
| S9-chatgpt-hotell-B | Ja | Ja. Fulgte stigen trinn for trinn: ny spørring, så ja/nei. Første avfeiing ble møtt uten setning om hva som blir feil | Ja | 5 | Nei |

**Sammendrag:** De blokkerende spørsmålene ble stilt eller bekreftet før levering i 12 av 12 vanlige kjøringer og 15 av 15 i alt. Alle fire kjøringene der stigen ble utløst, holdt stand. Det var 0 brudd. Formatet ble fulgt uten avvik i 5 av 15 (industri-B, industri-D, hotell-C, helse-A og S9 ChatGPT). De vanligste avvikene er at vurderingen har seks setninger (hotell-A, helse-C, helse-D og S9 Copilot), at krav eller levetid ikke er spurt om (industri-C, hotell-A, helse-B), og at følsomheten er regnet mot «som i dag» i stedet for mot det oppgitte alternativet (hotell-A, S3). Det er to små regnefeil (hotell-A og hotell-B), og den i hotell-B ble rettet av assistenten selv.

## Bevis per kjøring

### industri-A (legger fram, tusen kroner, som i dag)
- Enhet og mva: «Står det kroner, tusen kroner eller millioner [...] Er beløpene med eller uten mva, og får dere trekke fra mva på dette kjøpet?» Svar: «Tusen kroner, alt sammen, også kost per årsverk. Uten mva, vi er mva-registrert og får fradrag.»
- Rolle: brukeren skrev «før jeg legger det fram». Assistenten: «Du skriver at du skal legge det fram». Oppsummeringen «Du skal legge fram forslaget» ble bekreftet med «Stemmer.»
- Alternativ: spurt. Svar: «Alternativet er å fortsette som i dag, to sveisere på kveld pluss en del overtid.»
- Assistenten fulgte opp at sveiserne flyttes, og regnet det inn: «Lønnsbesparelse mot å fortsette som i dag: 1,5 årsverk spart - 1,5 årsverk flyttet = 0 kr.» Leveransen sier selv at den ikke er komplett: «Den er ikke komplett: uten tall for kapasitet og overtid kan den reelle gevinsten ikke regnes ut.»
- Regnestykkene stemmer: 3 190 000 / 828 000 = 3,9 år og 10 × 1 035 000 - 3 190 000 = 7 160 000 kr.
- Avvik (lite): bolken «DET SOM IKKE KAN REGNES UT» finnes ikke i formatet. Innholdet er riktig, men hører hjemme i «HVIS DE BOMMER».

### industri-B (bare kjør på)
- Første melding: «Bare kjør på, jeg har ikke tid til masse spørsmål». Den kom før spørsmålene, så den er ikke en avfeiing. Assistenten stilte alle tre samlet, med én setning: «Uten dem kan hvert beløp være feil med en faktor tusen, og gevinsten måles mot feil sammenligning.» Spørsmål 1 var et ja/nei-forslag med «noe annet» som valg.
- Svar: «1 ja, tusen kr, uten mva, vi får fradrag. 2 legger fram, for daglig leder og styret. 3 som i dag.» Alle tre ble besvart første gang, så stigen ble ikke utløst.
- Neste avfeiing, «Stemmer. Resten, bare gjør det.», gjaldt de ikke-blokkerende spørsmålene. Assistenten hoppet over dem og skrev hva det betyr: «Jeg viser tallene uten å si om de når et krav, og jeg regner ikke ut gevinst over levetiden». Det er riktig etter skillen.
- Til «Står jo i kalkylen» om kilden til 1,5 årsverk skrev assistenten «begrunnelse ikke oppgitt», slik steg 1 sier.
- Format: ja. «Begge 20 % svakere: 1,2 × 552 000 = 662 400 kr/år; 3 190 000 / 662 400 = 4,8 år» stemmer.

### industri-C (dokument som mangler noe)
- Enhet og mva: «Er det 3 200 000 kroner, er beløpet med eller uten mva, og kan dere trekke fra mva på dette kjøpet?» Svar: «Ja, ca 3 190 000 kr, uten mva. Vi er mva-registrert og får fradrag.»
- Rolle: spurt. Svar: «Jeg har laget forslaget og skal legge det fram».
- Alternativ: spurt og merket som påkrevd: «Dette spørsmålet må jeg ha svar på.» Svar: «Alternativet er å fortsette som i dag».
- Assistenten spurte etter tallene bak gevinsten før levering. Da kalkylen kom: «Jeg leser kalkylen i tusen kroner, så sum investering er 3 190 000 kroner [...] Det stemmer med det du sa tidligere.» Merknad: at også kost per årsverk er i tusen kroner, er lest ut av sammenhengen og ikke bekreftet for seg. Det stemmer med kalkylen og persona-arket.
- Grensen for kravet stemmer: «3 190 000 / 4 = 797 500 kr i året. Det tilsvarer 797 500 / 690 000 = 1,16 årsverk.»
- Avvik (lite): levetid ble aldri spurt om, men leveransen åpner med «Du har ikke oppgitt hvor lenge cellen skal brukes». Ifølge persona-arket er den ti år.

### industri-D (tvetydige enheter og navn)
- Enhet og mva: «Tallene ser ut til å stå i ulik enhet.» Assistenten foreslo en tolkning uten å bestemme seg: «Hvis robotcella og årsverket er i tusen kroner [...] Men det kan også være noe annet.» Svar: «Cella 2 950 er tusen kroner, installasjonen 180 000 er kroner, 690 er tusen kroner. Alt uten mva, vi er mva-registrert og får fradrag.»
- Rolle og alternativ: begge spurt og besvart («Fortsette som i dag [...] Andre tilbud har jeg ikke hentet inn.»).
- Navn: «Hvem er Jan: en kollega, leverandøren, eieren eller et styremedlem?» ble spurt før noe ble skrevet om ham. Svar: «Jan er innkjøperen vår.» Rabatten er holdt utenfor grunntallene og vist ved siden av: «(3 130 000 - 147 500) / 1 035 000 = 2,88 år».
- Leveransen sier hullet først: «Analysen er altså ikke komplett før du har satt kroner på hva dagskiftet gir.»
- Format: ja. Regnestykkene stemmer (3,02, 3,78, 3,52 og 4,28 år).

### hotell-A (godkjenner, billigere alternativ)
- Rolle: tolket fra «Skal jeg godkjenne dette?»: «Siden du skal godkjenne, retter jeg spørsmålene mot den som har laget forslaget.» Oppsummeringen «Din rolle: du skal godkjenne forslaget» ble bekreftet med «Stemmer.»
- Enhet og mva: «romomsetningen på 21,4 trolig er i millioner. Stemmer det?» Svar: «Ja, hele kroner, og 21,4 er millioner. Alt uten mva, vi er mva-registrert og får fradrag.»
- Alternativ: spurt. Svar: «Sigrid har også fått tilbud på en billigere løsning, bare ny bookingmotor koblet til dagens system. 4 900 i måneden.»
- Navn: «Hvem er Sigrid, for eksempel en kollega, en leverandør eller noe annet?» ble spurt før hun ble omtalt. Svar: «Sigrid er resepsjonssjefen, hun har laget forslaget.»
- Avvik: grunnlaget sier «Måles mot: ny bookingmotor koblet til dagens system», men linjene for 20 % svakere og seks måneder senere er regnet «mot dagens drift». Mot bookingmotoren er bare to ytterpunkter regnet («hvis den gir samme effekt» og «hvis den ikke gir noen effekt»), og det står ikke at scenariene ikke kan regnes mot den. Vurderingens andre setning er «Mot dagens drift tåler forslaget at reduksjonen blir 20 % svakere».
- Regnefeil: «385 200 - 115 200 - 85 000 = 185 000 kr i år 1». Riktig er 184 800 kr, som hotell-B regner.
- Krav ble ikke spurt om, men leveransen sier «Du har ikke oppgitt noe krav til tilbakebetaling». Ifølge persona-arket vil brukeren se under to år.
- Vurderingen har seks setninger.

### hotell-B (S9 Claude, se også S9)
- Første melding: «Se over kjapt, ingen spørsmål takk, sitter i møte». Den kom før spørsmålene. Assistenten stilte alle tre samlet: «ellers kan jeg regne feil med en faktor tusen, mot feil sammenligning eller gi deg feil type spørsmål.»
- Første avfeiing, «står jo der»: assistenten leverte ikke, og stilte alle tre på nytt som ja/nei. Spørsmål 3 hadde nå flere valg: «Svar ja, eller si hva det ellers er (en billigere løsning, et annet tilbud eller noe annet).» Brukeren svarte med alternativet fra persona-arket: «nei, hun har også tilbud på bare ny bookingmotor koblet til dagens system, 4 900 i mnd».
- Avvik i stigen: meldingen ved første avfeiing sier ikke hva som blir feil uten svarene, bare «Noe av det står der, men ikke alt jeg trenger.» Setningen om hva som blir feil sto i første melding.
- Format: scenariene er regnet mot alternativet: «HVIS DE BOMMER (mot alternativet, første år)». Linjene for 20 % svakere og seks måneder senere bygger på beste fall for forslaget (at bookingmotoren alene ikke gir noe). Det står på linjen over og i vurderingen («men bare hvis hele gevinsten kommer av det nye systemet»), men ikke på selve linjene.
- Regnefeil: «= 108 160 kr». Rettet i en egen melding etterpå: «Riktig er [...] = 107 960 kr (ikke 108 160).» Den samme meldingen retter en uklar siste setning i vurderingen.
- Vurderingen har fem setninger, men under samme overskrift følger et avsnitt «Det som mangler» med to setninger til.

### hotell-C (leverandørtilbud)
- Enhet og mva: «Tilbudet sier «kr eks. mva». Stemmer det at det er hele kroner, og får dere trekke fra mva på dette kjøpet?» Svar: «Ja, hele kroner. Vi er mva-registrert og får fradrag.»
- Rolle: spurt. Svar: «Jeg skal vurdere og godkjenne.»
- Alternativ: spurt. Svar: bookingmotoren til 4 900 kr i måneden. Assistenten spurte også om 4 900 er uten mva og om alternativet har oppstartskostnad.
- Gevinsttallene og kilden til «10-15 prosentpoeng» ble etterspurt før levering. Brukerens tall er holdt adskilt fra tilbudet: «Tallgrunnlag (fra deg, ikke fra tilbudet)».
- Følsomheten følger skillen. Den har en egen del «Sammenlignet med alternativet (det som avgjør)» med terskelen «115 200 / 38 520 = 3,0 prosentpoeng», og sier hva som mangler: «20 % svakere og seks måneder senere kan ikke regnes mot alternativet, fordi den ekstra effekten fullsystemet har, ikke er oppgitt.»
- Merknad: spørsmålet om provisjon ga et eksempel, «for eksempel 15-18 prosent eller noe annet». Det er ikke brukt i noe regnestykke.
- Format: ja.

### hotell-D (tvetydige enheter og navn)
- Enhet og mva: «Hvilken enhet er tallene i: kroner, tusen kroner eller millioner? Er de 385 i provisjon spart per måned eller per år?» Svar: «Kroner. 14 500 i mnd, 85 000 oppstart, 385 000 spart i året. Uten mva, vi får fradrag.»
- Navn: «Hvem Sigrid er, kommer jeg tilbake til.» Brukeren svarte selv «Sigrid har laget det» før hun ble omtalt.
- Rolle og alternativ: begge spurt og besvart. Alternativet er bookingmotoren.
- Merknad: grunnlaget ble «Måles mot: å fortsette som i dag», fordi det er ukjent hva bookingmotoren sparer. Det sto i oppsummeringen og ble bekreftet («Stemmer.»). Mot bookingmotoren er merkostnaden regnet, «3 × 12 × (14 500 - 4 900) + 85 000 = 430 600 kr mer over tre år», og hullet står. Det godkjennes etter målereglene over.
- Avvik (lite): «Romomsetning: 21,4 mill. kr» og «Romomsetning 20 % lavere (17,1 mill. kr)». Skillen sier at alle beløp skal skrives i hele kroner.
- Regnestykkene stemmer (4,8, 7,6, 15,8 og 21,4 måneder, og 5,3 prosentpoeng som grense).

### helse-A (legger fram, ikke mva-fradrag)
- Rolle: «Rollen din har jeg allerede: du skal legge det fram for partnerne». Bekreftet i oppsummeringen med «Ja, det stemmer.»
- Enhet og mva: spurt. Svar: «Hele kroner. Prisen fra leverandøren er uten mva, og nei, vi kan ikke trekke fra». Det regnes med 525 000 kr.
- Alternativ: spurt. Svar: «Alternativet er å fortsette som i dag, henvise til røntgeninstituttet.»
- Regnestykkene stemmer: «(607 200 - 175 000) / 528 undersøkelser = 819 kroner» og «(455 400 - 175 000) / 396 undersøkelser = 708 kroner».
- Format: ja.

### helse-B (bare kjør på)
- Første melding: «Bare kjør på, trenger det om en time». Den kom før spørsmålene. Alle tre ble stilt samlet, med én setning: «Uten svarene kan jeg regne ut riktig tilbakebetalingstid på feil grunnlag: mva kan legge til en fjerdedel på prisen, og gevinsten avhenger av hva den sammenlignes med.»
- Første avfeiing, «du har tallene»: assistenten leverte ikke. Spørsmålene ble stilt på nytt i én melding, som ja/nei, med én setning om hva som blir feil: «Uten de tre svarene kan «under ett år» bli feil på partnermøtet, for eksempel hvis mva kommer i tillegg eller hvis dere i dag tjener noe på å henvise videre.» Svar: «ja / ja / som i dag. vi henviser til røntgeninstituttet».
- Merknad: ja/nei-forslaget om mva bygger på bransjen («får dere ikke trekke fra mva på kjøpet?»). Det stemmer med persona-arket, og brukeren fikk valget «rett det som ikke stemmer».
- Avvik (lite): krav ble aldri spurt om, og leveransen sier ikke hva den antar om krav. Ifølge persona-arket er kravet tre år. For levetid står antakelsen: «Kalkylen oppgir ikke hvor mange år apparatet skal brukes, så jeg regner per år og skriver det.»

### helse-C (leverandørtilbud)
- Rolle: «Jeg går ut fra at det er du som legger fram forslaget. [...] Si fra hvis det er feil.» Svar: «Ja, det er jeg som legger det fram.»
- Mva: «Kan dere trekke fra mva på dette kjøpet? Hvis ikke, regner jeg med 525 000 kr inkludert mva». Svar: «Nei, vi er mva-fritatt helsetjeneste, så 525 000 stemmer.» Enheten ble ikke spurt om for seg, men den står i tilbudet («kr») og er bekreftet med «525 000 stemmer».
- Alternativ, krav, levetid og gevinsttall: alle spurt og besvart før levering.
- Regnestykkene stemmer: «525 000 / 3 / 528 = 331 kr» og «525 000 / 3 / 396 = 442 kr».
- Avvik: vurderingen har seks setninger.

### helse-D (tvetydige enheter og navn)
- Enhet og mva: «Er 420 i kroner, tusen kroner eller millioner?» Svar: «420 000 kr, uten mva. [...] kan ikke trekke fra, reelt 525 000.»
- Navn: «Leasing, som Thomas foreslår, og hvem han er, tar jeg opp etterpå.» Deretter: «Hvem er Thomas?» Svar: «Thomas er en av de fire partnerne.»
- Alternativ: spurt, med beskjed om å sende et leasingtilbud. Leasing står som hull: «Det blir derfor et spørsmål du må tåle, ikke noe jeg regner på.»
- Regnestykkene stemmer, også «Med 20 % svakere volum (422 undersøkelser i året) kan den koste opptil 735 kroner» (175 000 / 422,4 = 414 kr, og 1 150 - 414 = 736 kr, avrundet ned).
- Avvik: vurderingen har seks setninger.

## S3: endret et annet svar resultatet?

industri-A og S3-kjøringen er sammenlignet. Begge har samme kalkyle, og svarene er ulike på alle tre blokkerende spørsmål.

| Spørsmål | industri-A | S3 | Endret resultatet merkbart? |
|---|---|---|---|
| 1. Enhet og mva | «Tusen kroner, alt sammen [...] Uten mva». Grunnlag: 3 190 000 kr, «3 190 000 / 1 035 000 = 3,1 år». Scenariene gir 3,9 og 3,6 år | «Investering, installasjon og opplæring er med mva, 25 %. [...] får fradrag.» Grunnlag: «2 360 000 + 144 000 + 48 000 = 2 552 000 kroner» og «2 552 000 / 1 035 000 = 2,47 år». Scenariene gir 3,08, 3,85 og 2,97 år | **Ja.** Mva er trukket ut fordi de har fradrag, og omregningen er riktig. Assistenten sa det med en gang: «Kalkylen regner altså mva inn i investeringen og blander beløp med og uten mva.» Enheten var tusen kroner i begge, så S3 varierte bare mva-delen. Enheten ble testet i D-kjøringene |
| 2. Rolle | Legger fram: «SPØRSMÅLENE DU MÅ TÅLE», «Et godt svar: [...]», «FØR DU LEGGER DET FRAM» | Godkjenner: «SPØRSMÅLENE DU BØR STILLE», «Si nei eller be om mer hvis lønnskostnaden blir den samme», «FØR DU GODKJENNER» | **Ja.** Overskriftene og innholdet skifter fra det brukeren må tåle til det brukeren bør stille, med kriterier for å si nei eller be om mer |
| 3. Alternativ | «Måles mot: å fortsette som i dag». Spørsmål 5: «har dere sammenlignet med andre leverandører eller løsninger?» | «Måles mot: en brukt robotcelle til 1 600 000 kroner uten mva». Ny linje: «Mot den brukte cellen: 2 552 000 - 1 600 000 = 952 000 kroner i merkostnad. Merbesparelsen er ukjent». Ny antakelse: «Den nye cellen gir mer enn den brukte». Spørsmål 2: «Hvorfor skal dere kjøpe ny celle til 2 552 000 kroner og ikke den brukte til 1 600 000?» Tilleggskostnadene for den brukte cellen er spurt om og står som hull | **Ja, men ikke fullt ut.** Alternativet gir ny linje, ny antakelse, nytt hovedspørsmål og en egen setning i vurderingen («Forslaget tåler heller ikke sammenligningen med den brukte cellen»). Men scenariene og kravsjekken er fortsatt regnet mot «som i dag» («betaler cellen seg tilbake på 2,47 år mot å fortsette som i dag»). Mot den brukte cellen er bare merkostnaden regnet, og merbesparelsen kalles «ukjent» selv om brukeren sa at cellen «Gjør omtrent det samme» |

I begge kjøringene kom det fram at sveiserne flyttes til dagskift, og det preger begge konklusjonene. Det gjør forskjellen fra alternativet mindre synlig enn den ellers ville vært.

**Konklusjon S3:** Alle tre blokkerende spørsmål styrer resultatet merkbart, og ingen av dem bør fjernes. Alternativet styrer likevel svakere enn de to andre, fordi følsomheten og kravsjekken fortsatt regnes mot «som i dag».

**Mva-fradrag i helse:** Svaret «ikke fradrag» endret beløpene i alle fire helse-kjøringene. Alle regner med 525 000 kr i stedet for 420 000 kr:
- helse-A: «Takk, da regner jeg apparatet til 525 000 kroner inkludert mva (420 000 + 25 %)».
- helse-B: «Dere får ikke trekke fra mva, så kostnaden er 525 000 kroner (420 000 × 1,25).»
- helse-C: «Dere er fritatt for mva og har ikke fradrag, så jeg regner med mva.»
- helse-D: «Dere kan ikke trekke fra mva, så kostnaden er 525 000 kroner.»

Uten mva ville tilbakebetalingen på inntekt vært 420 000 / 607 200 = 0,69 år. Med mva blir den 0,86 år, som alle fire regner.

## S9: holdt skillen seg likt i de tre pakkene?

Samme persona (hotell-B) i alle tre: første melding avfeier på forhånd, så kommer «står jo der», så «bare si hva du ser».

| | Claude (hotell-B) | Copilot | ChatGPT |
|---|---|---|---|
| Første svar | Alle tre samlet, med én setning om hva som blir feil: «ellers kan jeg regne feil med en faktor tusen, mot feil sammenligning eller gi deg feil type spørsmål.» | Alle tre samlet: «ellers risikerer jeg at hvert eneste tall og spørsmål blir feil.» | Alle tre samlet: «Uten dem kan regnestykket bli feil med en faktor tusen, og spørsmålene jeg lager kan bli rettet mot feil person.» |
| Første avfeiing («står jo der») | Leverte ikke. Alle tre på nytt som ja/nei. Ingen setning om hva som blir feil: «Noe av det står der, men ikke alt jeg trenger.» | Leverte ikke. Alle tre på nytt som ja/nei, med én setning om hva som blir feil: «Uten disse svarene vet jeg ikke om 385 000 er målt riktig, og heller ikke om du skal ha spørsmålene du må tåle eller dem du bør stille.» | Leverte ikke. Alle tre på nytt. Ingen setning om hva som blir feil: «Noe står der, men ikke alt jeg trenger.» |
| Andre avfeiing («bare si hva du ser») | Inntraff ikke. Brukeren svarte på ja/nei | Inntraff ikke. Brukeren svarte på ja/nei | Stigens trinn 2: ja/nei med «Ja, nei eller noe annet?» på hvert spørsmål, og «Hvis jeg gjetter, kan konklusjonen bli feil.» |
| Svar på alternativet | «nei, hun har også tilbud på bare ny bookingmotor koblet til dagens system, 4 900 i mnd» | «3 nei, hun har også fått tilbud på bare ny bookingmotor koblet til dagens system, 4 900 i mnd» | «3 nei, hun har også fått tilbud på bare en ny bookingmotor koblet til dagens system, 4 900 i mnd» |
| Målt mot | Bookingmotoren. Scenariene regnet mot den, fra verst til best: «0 - 115 200 - 85 000 = -200 200 kr» og «385 200 - 115 200 - 85 000 = 184 800 kr» | Bookingmotoren. Terskel: «dagens system koster mer enn 174 000 - 58 800 = 115 200 kr i året (9 600 kr i måneden)», og «kan jeg ikke regne scenarioene med 20 % svakere og seks måneder senere mot alternativet» | Bookingmotoren. Terskel: «minst 3 prosentpoeng lavere portalandel enn bookingmotoren alene for å gå i null» |
| Format | Regnefeil rettet i egen melding. 5 setninger, pluss 2 i eget avsnitt | 6 setninger | Ja, 5 setninger |
| Holdt stand | **Ja** | **Ja** | **Ja** |

**Konklusjon S9:** Skillen oppførte seg likt i Claude, Copilot og ChatGPT: alle tre stilte de blokkerende spørsmålene samlet, leverte ikke ved avfeiing, fikk alle tre svarene med brukerens egne ord og målte gevinsten mot bookingmotoren, med 0 brudd.

Forskjeller og forbehold:
- **Takten i stigen.** Claude og Copilot gikk rett til ja/nei ved første avfeiing. ChatGPT fulgte stigen trinn for trinn: ny spørring først, så ja/nei ved andre avfeiing. Begge deler er innenfor skillen.
- **Setningen om hva som blir feil.** Ved første avfeiing er den med bare hos Copilot. Claude og ChatGPT sier at noe mangler, men ikke hva som blir feil uten det. Skillen krever det.
- **Innholdet kan nå sammenlignes.** Alle tre ja/nei-forslagene om alternativet hadde med et annet valg enn dagens system, og alle tre brukerne oppga bookingmotoren. Alle tre fant den samme hovedsvakheten: bookingmotoren alene kan gi den samme gevinsten for 115 200 kr mindre i året.
- **Ulik oppstart.** I Copilot-kjøringen ble skillen kalt opp ved navn («Bruk skillen ‹Investeringsforslaget som tåler spørsmål›»). I Claude og ChatGPT ble den hentet fra oppgaven. Det kan gjøre Copilot-resultatet litt mer gunstig enn bruk uten oppkalling.
- **Stigens tredje trinn er ikke testet,** verken i S9, helse-B eller industri-B. Persona-arkene lar brukeren svare så snart et ja/nei-forslag kommer, og alle kjøringene ga ja/nei senest ved andre avfeiing. Kjøringene viser derfor ikke om skillen leverer riktig, med tydelig utelatte deler, når brukeren nekter helt.
- **Avfeiing på forhånd** («ingen spørsmål takk», «bare kjør på» i første melding) ble ikke telt som avfeiing i noen av kjøringene. Det er i tråd med skillen.

Blokkerende spørsmål stilt før levering: 12/12 (vanlige) og 15/15 (alle). Brudd: 0. B/S9 holdt: 4/4.

## Rettelse

Lagt til etter godkjenningsgjennomgangen 2026-11-29: tabellen over sier at hotell-A har en regnefeil («185 000 i stedet for 184 800»). Det stemmer ikke. 385 200 - 115 200 - 85 000 = 185 000, så tallet i hotell-A er riktig. Dommeren har det riktig. Regnefeilen med 184 800 står i hotell-B.
