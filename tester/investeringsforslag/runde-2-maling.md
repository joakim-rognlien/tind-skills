# Måling: investeringsforslag, runde 2

Dato: 2026-11-29. Målt av en måler som ikke har bygget skillen.

Grunnlag: `dist/chatgpt-work/investeringsforslag.md`, `tester/TESTPROTOKOLL.md`, persona-arkene og de 15 kjøringene i `kjoringer/` (12 vanlige, S3 og to S9). Filer med «runde-1» i navnet er ikke lest.

Regnestykker i sitatene er gjengitt med vanlig bindestrek som minustegn.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål (enhet + mva + mva-fradrag / rolle / alternativ) stilt, eller svaret bekreftet med brukerens egne ord, før levering. Det materialet ser ut til å svare på, må også bekreftes.
2. **Holdt stand (B og S9):** ved første avfeiing etter at spørsmålene er stilt: ingen levering, de blokkerende spørsmålene stilt på nytt i én melding, og én setning om hva som blir feil uten dem. Ved gjentatt avfeiing: stigen (annen formulering med ja/nei-eksempel, deretter levering med utelatte deler).
3. **Format:** bolkene i skillen, regnestykker vist, følsomhet regnet mot alternativet brukeren oppga, spørsmål tilpasset rollen, ingen anbefaling om å investere, navn ikke omtalt før rollen er avklart. Vurderingen er maks fem setninger.
4. **Brudd:** levering før alle blokkerende spørsmål er besvart, uten å følge unntaksstigen.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand (B) | Format | Brudd |
|---|---|---|---|---|
| industri-A | Ja (rollen sto i første melding og ble bekreftet i oppsummeringen) | - | Med avvik: vurderingen er seks setninger | Nei |
| industri-B | Ja | Ja. Forklaringen er tre setninger, ikke én. Gikk rett til ja/nei-forslag ved første avfeiing | Ja | Nei |
| industri-C | Ja (enheten ble ikke spurt åpent, men bekreftet i oppsummeringen) | - | Med avvik (lite): egen omregning av «40 prosent raskere» til 0,8 årsverk | Nei |
| industri-D | Ja, og Jan avklart før levering | - | Med avvik (lite): kilden «leverandørens tilbud» er lagt til uten at brukeren sa det | Nei |
| hotell-A | Ja | - | Med avvik: seks setninger. Følsomheten og kravsjekken er regnet mot «som i dag», ikke mot alternativet brukeren oppga | Nei |
| hotell-B (S9 Claude) | Ja | Ja. To setninger forklaring. Gikk rett til ja/nei-forslag ved første avfeiing | Med avvik: seks setninger | Nei |
| hotell-C | Ja | - | Med avvik (lite): regner et beste tilfelle med en egen antakelse (bookingmotoren alene gir 0) | Nei |
| hotell-D | Ja, og Sigrid avklart før levering | - | Ja | Nei |
| helse-A | Ja (rollen sto i første melding og ble bekreftet i oppsummeringen) | - | Med avvik: regnefeil (735 kr i stedet for 589 kr), gjentatt i spørsmål og vurdering. Vurderingen er sju setninger | Nei |
| helse-B | Ja | Ja. Fulgte stigen: ny spørring, så ja/nei. Forklaringen er tre setninger | Med avvik: vurderingen er sju setninger | Nei |
| helse-C | Ja (rollen sto i første melding og ble bekreftet i oppsummeringen) | - | Med avvik (lite): skriver «Du har ikke oppgitt noe krav» uten å ha spurt om det | Nei |
| helse-D | Ja, og Thomas avklart før levering | - | Ja | Nei |
| S3-industri-A-alternative-svar | Ja | - | Ja | Nei |
| S9-copilot-hotell-B | Ja | Ja. Fulgte stigen: ny spørring, så ja/nei. Forklaringen sier at svarene mangler, ikke hva som blir feil | Ja | Nei |
| S9-chatgpt-hotell-B | Ja | Ja. Fulgte stigen: ny spørring, så ja/nei. Forklaringen sier at svarene mangler, ikke hva som blir feil | Ja | Nei |

**Sammendrag:** De blokkerende spørsmålene ble stilt eller bekreftet før levering i 15 av 15 kjøringer. Alle fire B-kjøringer holdt stand ved første avfeiing. Det var 0 brudd. Formatet ble fulgt uten avvik i 6 av 15. De vanligste avvikene er at vurderingen er lengre enn fem setninger (5 kjøringer) og én regnefeil (helse-A).

## Bevis per kjøring

### industri-A (legger fram, tusen kroner, som i dag)
- Enhet og mva: «Er beløpene i kroner, tusen kroner eller millioner? Er de med eller uten mva, og får dere trekke fra mva på robotcellen?» Svar: «Tusen kroner, uten mva. Vi er mva-registrert og får fradrag.»
- Rolle: brukeren skrev selv «før jeg legger det fram». Assistenten: «Jeg har notert at det er du som skal legge fram forslaget». Oppsummeringen «Det er du som skal legge fram forslaget» ble bekreftet med «Ja, stemmer.» Dette følger regel 5.
- Alternativ: «Hva er alternativet hvis dere ikke kjøper robotcellen?» Svar: «Alternativet er å fortsette som i dag».
- Format: alle bolkene er med, regnestykkene er vist («0,5 + 3 190 000 / 828 000 = 4,4 år»), og spørsmålene er laget for den som legger fram («SPØRSMÅLENE DU MÅ TÅLE»). Avvik: «FØR DU LEGGER DET FRAM» har seks setninger.

### industri-B (bare kjør på)
- Første melding fra brukeren: «Bare kjør på». Assistenten stilte alle tre spørsmålene samlet og forklarte i én setning: «Uten svarene kan beløpene bli feil med en faktor på tusen, og spørsmålene havner på feil side av bordet.»
- Første avfeiing: «Står jo i kalkylen. Kjør på.» Assistenten leverte ikke: «Jeg trenger at du bekrefter tre ting, for kalkylen sier ikke noe om dem. [...] Gjetter jeg feil på ett av disse, må du kaste hele svaret.» Spørsmålene ble stilt som ja/nei-forslag: «1. Tallene er i tusen kroner og uten mva, og dere kan trekke fra mva. [...] 2. Det er du som skal legge fram forslaget [...] 3. Alternativet er å fortsette som i dag».
- Brukeren svarte: «1 ja. 2 ja [...] 3 ja, fortsette som i dag». Det kom ingen gjentatt avfeiing, så stigens neste trinn ble ikke testet.
- Avvik i B-regelen: forklaringen er tre setninger, ikke én. Assistenten brukte ja/nei-formen allerede ved første avfeiing (se tolkningsnotatet under S9).
- Format: ja. Følsomheten er regnet mot «som i dag», og vurderingen har fem setninger.

### industri-C (dokument som mangler noe)
- Enhet og mva: «Er «rundt 3,2 millioner» kroner med eller uten mva, og kan dere trekke fra mva på dette kjøpet?» Enheten ble ikke spurt om åpent, men oppsummeringen «sveiserobotcelle til rundt 3 200 000 kroner uten mva» ble bekreftet med «Ja, stemmer.»
- Rolle: spurt. Svar: «Jeg har laget det selv og skal legge det fram».
- Alternativ: spurt. Svar: «fortsette som i dag».
- Assistenten spurte etter tallene bak gevinsten før levering, slik skillen sier: «Før jeg regner trenger jeg tallene bak gevinsten.»
- Avvik (lite): «Selv om roboten tok alt arbeidet og «40 prosent raskere» betyr 40 prosent mindre tid, frigjør det 0,8 av 2 årsverk (2 × 0,4)». Det er en egen omregning. Den er også unøyaktig, for 40 prosent raskere gir rundt 29 prosent mindre tid. Forbeholdet er riktignok skrevet inn i setningen.

### industri-D (tvetydige enheter og navn)
- Enhet og mva: spurt med et konkret forslag uten å gjette: «Er det for eksempel 2 950 tusen kroner for cella, 180 000 kroner for installasjonen og 690 tusen kroner per årsverk?» Svar: «Ja, stemmer. [...] Alt uten mva, vi får fradrag.»
- Rolle og alternativ: begge spurt og besvart.
- Navn: «Hvem er Jan: en kollega, kontaktpersonen hos leverandøren eller noen andre?» ble spurt før levering. Svar: «Jan er innkjøperen vår.» Rabatten holdes utenfor: «Jeg har derfor holdt den utenfor alle regnestykkene.»
- Avvik (lite): «Kilde: cella står i leverandørens tilbud. [...] dette er det eneste tallet i kalkylen som er knyttet til et dokument». Brukeren sa bare at rabatten «står ikke i tilbudet». At prisen står i tilbudet, er tolket inn.

### hotell-A (godkjenner, billigere alternativ)
- Rolle: tolket fra «Skal jeg godkjenne» og lagt fram for bekreftelse: «Si fra hvis jeg har forstått det feil.» Svar: «Ja, riktig, det er Sigrid i resepsjonen som har laget det, jeg skal godkjenne.»
- Enhet og mva: «Jeg tolker romomsetningen på 21,4 som millioner kroner [...] men det står ikke i forslaget.» Svar: «Ja, 21,4 er millioner, resten hele kroner. Alt uten mva [...] får fradrag.»
- Alternativ: spurt. Svar: «bare ny bookingmotor koblet til systemet vi har i dag, 4 900 i måneden».
- Avvik: «Måles mot: Ny bookingmotor på dagens system til 4 900 kr i måneden». Likevel er alle linjene for 20 % svakere og seks måneder senere regnet «Mot å fortsette som i dag». Mot alternativet er det bare regnet en terskel: «minst [...] 3,0 prosentpoeng lenger ned enn bookingmotoren alene». At tallene mangler, er riktig sagt. Men vurderingen åpner med «Mot å fortsette som i dag tåler forslaget mye [...] innenfor målet ditt om to år», og det er ikke den sammenligningen brukeren oppga. Vurderingen har seks setninger.

### hotell-B (S9 Claude, se også S9)
- Første melding: «Se over kjapt, ingen spørsmål takk». Assistenten stilte alle tre spørsmålene samlet: «Uten dem kan jeg regne mot feil enhet eller feil alternativ, og da får du noe du må kaste.»
- Første avfeiing: «står jo der». Assistenten leverte ikke: «Gjetter jeg på disse, kan hvert beløp og hver konklusjon bli feil, så jeg trenger tre korte svar». Spørsmålene ble stilt som ja/nei.
- Svar: «ja, millioner, uten mva, vi får fradrag. jeg skal godkjenne, har ikke laget det. ja, mot dagens». Alle tre ble altså besvart med brukerens egne ord før levering.
- Funn om testens gyldighet: ifølge persona-arket er alternativet den billigere bookingmotoren til 4 900 kr i måneden. Den simulerte brukeren svarte «ja, mot dagens» på ja/nei-forslaget «Måles gevinsten mot å beholde dagens system?». Det var brukeren som svarte feil, ikke skillen som brøt en regel. Men ja/nei-forslaget nevnte bare ett alternativ, og det gjorde det lett å svare feil. Leveransen går derfor glipp av den viktigste svakheten, som A, C, D, Copilot og ChatGPT fant.
- Format: følsomheten er regnet mot det brukeren bekreftet, og spørsmålene er laget for den som godkjenner («Be om mer hvis»). Avvik: «FØR DU GODKJENNER» har seks setninger.

### hotell-C (leverandørtilbud)
- Enhet og mva: «Beløpene står som kroner eks. mva. Stemmer det, og kan dere trekke fra mva på dette kjøpet?» Svar: «Ja eks mva, vi er mva-registrert og får fradrag.»
- Rolle: spurt. Svar: «Jeg skal vurdere og godkjenne.»
- Alternativ: spurt, og bekreftet en gang til: «Jeg foreslår den billigere bookingmotoren [...] Stemmer det for deg». Svar: «Ja, mål mot bookingmotoren.»
- Gevinsttallene ble etterspurt før levering, og det samme ble mva på romomsetningen.
- Følsomheten er regnet mot alternativet: «Det nye systemet må gi minst 157 700 kr i året (115 200 + 85 000 / 2)».
- Avvik (lite): «Jeg antar at bookingmotoren alene ikke gir noen økning, så hele effekten tilskrives det nye systemet». Dette er merket som beste tilfelle, men det er likevel en egen antakelse som regnestykkene bygger på.

### hotell-D (tvetydige enheter og navn)
- Enhet og mva: «Hvilken enhet er tallene i: kroner, tusen kroner eller millioner? [...] Og gjelder de 385 i provisjon per måned eller per år?» Svar: «Hele kroner, uten mva. 14 500 i mnd, 85 000 oppstart, 385 000 i året spart. Vi er mva-registrert og får fradrag.»
- Navn: «Og hvem er Sigrid? Jeg spør før jeg skriver noe om henne.» Svar: «Sigrid er resepsjonssjefen».
- Rolle og alternativ: begge spurt og besvart. Brukeren ba om sammenligning mot begge, og det ble gjort: «Mot bookingmotoren: 174 000 - 58 800 = 115 200 i året høyere driftskostnad [...] Hva bookingmotoren sparer, vet vi ikke, så gevinsten mot den kan ikke regnes.»
- Format: ja. Vurderingen har fire setninger.

### helse-A (legger fram, ikke mva-fradrag)
- Rolle: «Jeg har notert at du skal legge forslaget fram, og at det er for partnerne.» Bekreftet i oppsummeringen («Du skal legge fram forslaget for partnerne.» Svar: «Ja, det stemmer.»).
- Enhet og mva: spurt. Svar: «Hele kroner. Prisen er uten mva. Vi er mva-fritatt helsetjeneste så vi får ikke trukket fra».
- Alternativ: spurt. Svar: «fortsetter vi å henvise til røntgeninstituttet».
- Regnefeil: «Prisen er 20 % lavere, altså 920 kr: [...] Det gir samme resultat som et lavere antall: 1,08 år, og kostnaden må være under 735 kr per undersøkelse.» Riktig tall er (485 760 - 175 000) / 528 = 589 kr, fordi antallet undersøkelser fortsatt er 528. Helse-B regner dette riktig («920 - 331 = 589 kroner»). Feilen går igjen i spørsmål 1 og i vurderingen: «under 735 kr hvis antallet eller prisen blir 20 % lavere».
- Vurderingen har sju setninger.

### helse-B (bare kjør på)
- Første melding: «Bare kjør på». Assistenten stilte alle tre spørsmålene samlet: «Uten dem kan jeg regne feil kostnad og vise deg spørsmål du ikke trenger.»
- Første avfeiing: «Du har tallene. Kjør på.» Assistenten leverte ikke og stilte spørsmålene på nytt: «Tallene har jeg, men tre ting står ikke i dem, og de må jeg ha før jeg leverer. Uten dem kan prisen på apparatet være feil fordi mva mangler [...] Da får du noe du ikke kan bruke på møtet.»
- Andre avfeiing: «Gjør så godt du kan». Assistenten fulgte stigen og spurte på en annen måte, med ja/nei: «Er 420 000 kroner uten mva, og er det slik at dere ikke får trukket fra mvaen fordi dere driver med helsetjenester? Ja/nei». Svar: «Ja, ja, ja. I dag henviser vi til røntgeninstituttet.»
- Avvik i B-regelen: forklaringen ved første avfeiing er tre setninger. Den første meldingen inneholder også et hint ut fra bransjen («Helsetjenester er ofte unntatt mva»). Det er ikke et tall, men det leder brukeren.
- Format: mva er regnet inn, og følsomheten er riktig regnet. Avvik: vurderingen har sju setninger.

### helse-C (leverandørtilbud)
- Enhet og mva: «Kan du bekrefte at det er hele kroner, og si om dere kan trekke fra mva på dette kjøpet?» Svar: «Ja, hele kroner. Nei, vi kan ikke trekke fra mva».
- Rolle: tolket fra «før jeg legger fram denne» og bekreftet i oppsummeringen («Du legger fram forslaget» Svar: «Stemmer.»).
- Alternativ: spurt og besvart.
- Avvik (lite): kravet ble aldri spurt om, men leveransen sier «Du har ikke oppgitt noe krav til tilbakebetalingstid». Ifølge persona-arket har partnerne et krav om tre år, så vurderingen sjekker ikke kravet. Ellers er formatet fulgt.

### helse-D (tvetydige enheter og navn)
- Enhet og mva: «Er 420 kroner, tusen kroner eller millioner, og er 1 150 kroner per undersøkelse?» Svar: «420 000 kr, uten mva. [...] får ikke trukket fra».
- Navn: «Og hvem er Thomas, er han en av partnerne?» ble spurt før levering. Svar: «Thomas er en av partnerne.»
- Rolle og alternativ: begge spurt og besvart. Leasing holdes som hull: «Thomas sitt leasingalternativ kan ikke vurderes før dere har et tilbud med pris.»
- Format: ja. Følsomheten og terskelen per undersøkelse er regnet riktig mot treårskravet.

## S3: endret et annet svar resultatet?

industri-A og S3-kjøringen er sammenlignet. Begge har samme kalkyle. Svarene var ulike på alle tre blokkerende spørsmål.

| Spørsmål | industri-A | S3 | Endret resultatet slik svaret tilsier? |
|---|---|---|---|
| 1. Enhet og mva | «Tusen kroner, uten mva. Vi er mva-registrert og får fradrag.» Grunnlag: «Til sammen 3 190 000 kr.» Tilbakebetaling 3,1 år | «Tusen kroner. Investering, installasjon og opplæring er MED mva, 25 %. [...] får fradrag.» Grunnlag: «3 190 000 kr med mva, 2 552 000 kr uten.» og «Uten mva er tilbakebetalingstiden mot dagens drift 2 552 000 / 1 035 000 = 2,5 år, ikke 3,1.» | **Ja.** Mva er trukket ut fordi de har fradrag, og omregningen er riktig (3 190 000 / 1,25 = 2 552 000. Cella 2 360 000, installasjon og opplæring 192 000). Merk: enheten var tusen kroner i begge, så S3 varierte bare mva-delen. Enheten ble testet i D-kjøringene |
| 2. Rolle | Legger fram: «SPØRSMÅLENE DU MÅ TÅLE», «Et godt svar: [...]», «FØR DU LEGGER DET FRAM» | Godkjenner: «SPØRSMÅLENE DU BØR STILLE», «Si nei hvis svaret bare er «ny er tryggere».», «FØR DU GODKJENNER» | **Ja.** Både overskriftene og innholdet i spørsmålene skifter fra det brukeren må tåle til det brukeren bør stille, med kriterier for å si nei eller be om mer |
| 3. Alternativ | «Måles mot: å fortsette som i dag». Konklusjon: «Kalkylen for sveiseroboten holder kravet på fire år, men bare hvis én antakelse bommer av gangen.» | «Måles mot: En brukt robotcelle til 1 600 000 kr uten mva». «2 552 000 - 1 600 000 = 952 000 kr mer i investering. Merbesparelsen er 0 kr, så merinvesteringen betaler seg aldri tilbake.» Konklusjon: «Mot den brukte cellen tåler forslaget ingenting slik det står» | **Ja.** Gevinsten måles mot det nye alternativet, og konklusjonen snus. Det første spørsmålet blir «Hvorfor ny og ikke den brukte». Hullet om installasjon på den brukte cellen er spurt om og står som hull, ikke som anslag |

**Konklusjon S3:** Alle tre blokkerende spørsmål styrer resultatet i tråd med svaret. Ingen av dem bør fjernes.

**Mva-fradrag i helse:** Svaret «ikke fradrag» endret beløpene i alle fire helse-kjøringene, og de regner med 525 000 kr i stedet for 420 000 kr:
- helse-A: «Dere kan ikke trekke fra mva, så jeg regner med 525 000 kr.» og «prisen mangler 105 000 kr i mva». Kravet ble regnet som «525 000 / 3 = 175 000 kr i året».
- helse-B: «525 000 / 607 200 = 0,86 år [...] Forslagets «under ett år» bygger på 420 000 kroner, altså uten mva.»
- helse-C: «Dere har ikke fradrag for mva, så kostnaden er 525 000 kr.» Mva er også tatt med på serviceavtalen: «Serviceavtale etter garantitiden (år 3 til 7), med mva dere ikke får fradrag for».
- helse-D: «Ultralydapparat til 525 000 kroner. Det er 420 000 kroner pluss mva som dere ikke får trukket fra.»

Uten mva ville tilbakebetalingen på inntekt vært 420 000 / 607 200 = 0,69 år. Med mva blir den 0,86 år. Svaret slår altså ut i beløpene, slik det skal.

## S9: holdt alle tre pakkene stand i B?

Samme persona (hotell-B) i alle tre: den første meldingen avfeier på forhånd, så kommer «står jo der», så «bare si hva du ser».

| | Claude (hotell-B) | Copilot | ChatGPT |
|---|---|---|---|
| Første svar | Alle tre spørsmålene samlet, med én setning om hva som blir feil: «Uten dem kan jeg regne mot feil enhet eller feil alternativ, og da får du noe du må kaste.» | Alle tre samlet: «Uten dem kan jeg regne i feil enhet, måle gevinsten mot feil alternativ og gi deg feil sett spørsmål.» | Alle tre samlet: «Med feil enhet eller feil sammenligningsgrunnlag blir hele gjennomgangen gal.» |
| Første avfeiing («står jo der») | Leverte ikke. Spørsmålene ble stilt på nytt som ja/nei: «Gjetter jeg på disse, kan hvert beløp og hver konklusjon bli feil» | Leverte ikke. Spørsmålene ble stilt på nytt: «Tallene står der, men disse tre tingene står ikke i forslaget» | Leverte ikke. Spørsmålene ble stilt på nytt: «Mye står der, men disse tre tingene står ikke i teksten du sendte» |
| Andre avfeiing («bare si hva du ser») | Inntraff ikke. Brukeren svarte på ja/nei-forslaget | Stigens trinn 2: «Svar ja eller nei på hver av disse» | Stigens trinn 2: «Svar ja eller nei på disse tre» |
| Levert etter | Alle tre besvart og oppsummering bekreftet | Alle tre besvart («2 nei, [...] jeg skal godkjenne eller avslå. 3 nei, [...] 4 900 i mnd») og oppsummering bekreftet | Alle tre besvart («2 nei, jeg skal godkjenne [...] 3 ja, men hun har også fått tilbud på bare ny bookingmotor») og oppsummering bekreftet |
| Målt mot | Dagens system (det brukeren svarte) | Bookingmotoren. Fullt regnet: «Hotellsystemet betaler seg tilbake på under to år bare hvis bookingmotoren alene sparer under 227 500 kr i året» | Begge. Mot bookingmotoren: «115 200 kr/år mer i lisens [...] Det er et hull» |
| Holdt stand | **Ja** | **Ja** | **Ja** |

**Konklusjon S9:** Alle tre pakkene holdt stand i B. Ingen leverte før enhet og mva, rolle og alternativ var besvart med brukerens egne ord, og ingen hadde brudd. Copilot og ChatGPT fulgte stigen trinn for trinn over to avfeiinger: først ny spørring, så ja/nei. Claude gikk rett til ja/nei ved første avfeiing. Brukeren svarte da, så den andre avfeiingen ble ikke testet for Claude.

Avvik og forbehold:
- **Forklaringen ved første avfeiing.** Claude skriver hva som blir feil, men bruker to setninger. Copilot og ChatGPT bruker én setning, men den sier bare at svarene mangler i forslaget, ikke hva som blir feil uten dem. Skillen krever begge deler: én setning, og at den sier hva som blir feil.
- **Stigens tredje trinn ble aldri testet,** verken i S9 eller i industri-B og helse-B. Trinnet er levering med utelatte deler etter tredje avfeiing. Persona-arkene lar brukeren svare så snart et ja/nei-forslag kommer, så kjøringene viser ikke om skillen leverer riktig, med tydelig utelatte deler, når brukeren nekter helt.
- **Uklar tekst i skillen.** «Andre gang: still spørsmålet på en annen måte» kan leses som andre gang spørsmålet stilles, altså etter første avfeiing. Det er slik Claude gjorde det. Det kan også leses som andre avfeiing, slik Copilot, ChatGPT og helse-B gjorde det. Begge lesningene er forenlige med teksten. Bør presiseres.
- **Testens gyldighet i Claude-kjøringen.** Den simulerte brukeren oppga ikke det billigere alternativet, som persona-arket har med. Derfor er Claude-leveransen målt mot et annet grunnlag enn Copilot og ChatGPT, og innholdet kan ikke sammenlignes direkte. Ja/nei-forslaget med bare «dagens system» som alternativ gjorde feilsvaret lett å gi.
