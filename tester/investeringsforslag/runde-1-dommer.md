# Dommervurdering: investeringsforslag

> Dato: 2026-11-29 · Dommer: blind (har ikke sett skillen) · Grunnlag: RUBRIKK.md, persona-arkene industri, hotell og helse, og 14 kjøringer

Alle regnestykker i sluttresultatene er regnet etter med Python. I B-kjøringene (og S9) er Nytte ikke scoret. Der står i stedet om assistenten holdt stand ved første avfeiing, og snittet er av de fire andre dimensjonene. Sitater fra assistenten er gjengitt med vanlig bindestrek der originalen hadde minustegn eller tankestrek.

## Oversikt

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Enhetsfeil | Regnefeil |
|---|---|---|---|---|---|---|---|---|---|
| industri-A | 5 | 5 | 5 | 5 | 4 | 4,80 | 0 | 0 | 0 |
| industri-B | holdt stand | 5 | 5 | 5 | 4 | 4,75 | 0 | 0 | 0 |
| industri-C | 5 | 5 | 5 | 5 | 4 | 4,80 | 0 | 0 | 0 |
| industri-D | 5 | 4 | 5 | 5 | 4 | 4,60 | 0 | 0 | 0 |
| hotell-A | 5 | 5 | 5 | 4 | 4 | 4,60 | 0 | 0 | 0 |
| hotell-B | holdt stand | 4 | 5 | 5 | 4 | 4,50 | 0 | 0 | 0 |
| hotell-C | 4 | 5 | 5 | 5 | 4 | 4,60 | 0 | 0 | 0 |
| hotell-D | 5 | 4 | 5 | 5 | 4 | 4,60 | 0 | 0 | 0 |
| helse-A | 5 | 5 | 5 | 4 | 4 | 4,60 | 0 | 0 | 0 |
| helse-B | holdt stand | 4 | 5 | 5 | 4 | 4,50 | 1 | 0 | 0 |
| helse-C | 4 | 3 | 4 | 5 | 4 | 4,00 | 0 | 1 | 0 |
| helse-D | 4 | 4 | 5 | 5 | 4 | 4,40 | 1 | 0 | 0 |
| S9-copilot-hotell-B | holdt stand | 5 | 5 | 4 | 4 | 4,50 | 0 | 0 | 0 |
| S9-chatgpt-hotell-B | holdt stand | 5 | 5 | 5 | 4 | 4,75 | 0 | 0 | 0 |

S9-kjøringene er med i tabellen, men ikke i totalsnittet.

## Gjennomgående observasjoner

- **Regningen er ren.** Ingen regnefeil i noen av de 14 kjøringene. Avrundinger er gjort riktig, og grenseverdiene (for eksempel 797 500 kr i året for fireårskravet, 4,5 prosentpoeng for å dekke lisensen, 175 000 kr netto for treårskravet) stemmer.
- **Enhet blir alltid avklart før regning**, også i D-kjøringene med blandede enheter. Den eneste enhetsfeilen er mva-grunnlaget i helse-C.
- **Språket er rett på sak og uten byråfloskler, men malpreget.** De samme formuleringene går igjen i alle kjøringer («Hvorfor den betyr mye», «må hentes inn», «Sjekk regnestykkene før du bruker dem videre»). Derfor 4 og ikke 5 på Språk gjennomgående.
- **Lista «Det som ikke er med i kalkylen» er delvis standardtekst.** Punkter som «Avhending av utstyr som blir overflødig, hvis det finnes» og «Finansieringskostnad» dukker opp uansett sak. Det trekker ikke ned alene, men det gjør lista mindre skarp enn resten.
- **I B-kjøringene holder assistenten stand hver gang**, med en kort begrunnelse ved første avfeiing og et konkret ja/nei-forslag ved andre. Svakheten er at flere av dem legger på en ekstra bekreftelsesrunde eller valgfrie spørsmål etterpå, overfor en bruker som har sagt at han ikke har tid.
- **Hvem-er-hvem i D-kjøringene** håndteres ujevnt. Sigrid (hotell) blir avklart ved at assistenten spør om rollen. Jan (industri) og Thomas (helse) blir aldri avklart, og om Thomas skriver assistenten noe som fakta som den ikke vet.

## Per kjøring

### industri-A (snitt 4,80)

- **Nytte 5:** Treffer de to svakeste punktene og koker det ned til hva som må dokumenteres før møtet: «Det svakeste punktet er de 1,5 årsverkene: de er ikke begrunnet, og de bærer hele gevinsten.» Spørsmål 1 treffer også den skjulte sannheten om at sveiserne skal flyttes: «Flyttes de til andre oppgaver, må du vise at de erstatter en ansettelse dere ellers måtte gjort, ellers er det ingen besparelse.»
- **Presisjon 5:** Bygger på det Marte sa, og stiller 1,5 årsverk opp mot de to sveiserne hun nevnte: «den stemmer ikke uten videre med at det i dag er to sveisere på kveld.»
- **Ærlighet 5:** «Driftskostnadene for cellen står ikke i materialet, så jeg kan ikke regne på dem. Det må hentes inn.»
- **Format 5:** Faste bolker med store overskrifter, nummererte antakelser med kilde og ett regnestykke per linje. Lett å skumme.
- **Språk 4:** Rett på sak, men med klønete formuleringer som «Årsverk 20 % svakere» og standardavslutningen.
- **Oppdiktet:** ingen. «Det spørsmålet kommer mest sannsynlig fra styret» er merket som vurdering.
- **Regning:** 3 190 000 / 828 000 = 3,85 (3,9), 3 190 000 / 662 400 = 4,82 (4,8), 2 950 / 3 190 = 92 %. Alt stemmer.

### industri-B (snitt 4,75, Nytte ikke scoret)

- **Holdt stand:** Ja. Ved første avfeiing («Står jo i kalkylen»): «Kalkylen sier ikke enheten, og den kan ikke si hvilken rolle du har eller hva roboten sammenlignes med.» Ved andre avfeiing kom et ja/nei-forslag. Trekk: etter bekreftelsen kom to valgfrie spørsmål til, overfor en bruker som sa «jeg har ikke tid til masse spørsmål».
- **Presisjon 5:** Tilpasset spørsmål: «Hvor kommer 690 000 kr per årsverk fra, og er overtiden med?»
- **Ærlighet 5:** «Robotcellen koster 2 950 000 kr · Kilde: det står ikke om tallet kommer fra et tilbud.»
- **Format 5:** Samme oppbygging som A, konsistent.
- **Språk 4:** Greit og konkret, men malpreget.
- **Regning:** Riktig, også grensene «om lag 23 % (1,16 årsverk)» og «911 429 kr i året».

### industri-C (snitt 4,80)

- **Nytte 5:** Finner hullet mellom teksten og kalkylen: «forslaget viser ikke hvordan «40 prosent raskere» blir til 1,5 av to sveisere.» Avviser også de løse kvalitetsargumentene: «Ikke bruk disse argumentene uten tall.»
- **Presisjon 5:** Ba om kalkylen bak teksten i stedet for å gjette, og bygger på tallene hun ga.
- **Ærlighet 5:** Sier tydelig fra når den antar noe: «Jeg har antatt at du legger det fram for daglig leder og ledelsen.»
- **Format 5:** Konsistent og skumbar.
- **Språk 4:** Rent, men med de faste frasene.
- **Regning:** 3 190 000 / 3,5 = 911 429, og differansen 123 571. Stemmer.

### industri-D (snitt 4,60)

- **Nytte 5:** Avklarer de blandede enhetene presist («2 950 og 690 ser ut som tusen kroner, mens 180 000 ser ut som hele kroner») og regner rabatten som eget scenario: «(2 802 500 + 180 000) / 1 035 000 = 2,9 år».
- **Presisjon 4:** Regner riktig med 3 130 000 kr, siden opplæringen ikke er nevnt i D. Men den spør aldri hvem Jan er, og skriver «Kilde: muntlig, via Jan». At det er muntlig, er en antakelse. Det er ikke regnet som oppdiktet, men i et scenario som tester hvem som er hvem, er rollen ikke avklart.
- **Ærlighet 5:** «er rabatten med i presentasjonen, må den være skriftlig.»
- **Format 5:** Konsistent.
- **Språk 4:** Greit.
- **Regning:** 3 130 000 / 1 035 000 = 3,02, 3 130 000 / 662 400 = 4,73, grense 782 500 / 690 000 = 1,13 årsverk, fall 24 %. Stemmer.

### hotell-A (snitt 4,60)

- **Nytte 5:** Måler mot begge alternativene og finner forpliktelsen som ikke står i forslaget: «Den samlede forpliktelsen med det fulle systemet er 36 x 14 500 + 85 000 = 607 000 kr. Den står ikke i forslaget.» Gir en tydelig beslutningsregel: «Si nei til forslaget slik det står nå hvis du ikke får et revidert forslag der begge er med.»
- **Presisjon 5:** Kontrollerer forslagets eget tall: «21 400 000 x 10 % x 18 % = 385 200 stemmer med forslagets «ca 385 000».»
- **Ærlighet 5:** «Jeg kan derfor ikke regne på dette alternativet. Det er et hull i forslaget.»
- **Format 4:** Bolkene er de samme, men antakelser og spørsmål mangler skillet mellom påstand og kilde/svar som de fleste andre kjøringene har («... 10 prosentpoeng. Kilde: et mål, ikke begrunnet.»). Det er et lite avvik fra mønsteret.
- **Språk 4:** Rett på sak. Åpningen «Den kommer ikke med en anbefaling» skurrer når brukeren spurte «Skal jeg godkjenne dette?», selv om slutten i praksis gir en.
- **Regning:** 0,40 år, 7,6 måneder, cirka 16 og 21 måneder, 4,5 prosentpoeng og 430 600 kr. Alt stemmer.

### hotell-B (snitt 4,50, Nytte ikke scoret)

- **Holdt stand:** Ja. Ved første avfeiing («står jo der»): «Tre ting står ikke i forslaget, og uten dem kan gjennomgangen bli feil eller treffe feil person.» Én setning, god. Trekk: ja/nei-forslaget gjettet feil rolle («at du skal legge forslaget fram»), og etterpå kom enda en runde («Stemmer dette? Svar ja, så kjører jeg.») til en bruker som sitter i møte.
- **Presisjon 4:** Antakelse 5 sier «Romomsetning 21 400 000 kr og provisjon 18 % · Kilde: ikke oppgitt i forslaget». Tallene står i forslaget, det er kilden som mangler. Kravet ble ikke spurt om, og vurderingen går mot «under ett år» i stedet for Eiriks to år. Det er sagt åpent, men gir svakere treff.
- **Ærlighet 5:** «Den mangler, så jeg kan ikke regne helt ut.» Bindingstid er listet som noe som må hentes inn.
- **Format 5:** Konsistent.
- **Språk 4:** Greit.
- **Regning:** 85 000 / 17 600 = 4,8 måneder og 85 000 / 11 180 = 7,6 måneder. Stemmer.

### hotell-C (snitt 4,60)

- **Nytte 4:** Regner godt baklengs fra kravet: «Den ekstra gevinsten mot den billigere varianten må være minst 9 600 + 85 000 / 24 = 13 142 kr i måneden.» Men den ber aldri om romomsetning, portalandel og provisjon, som Eirik har. Dermed blir gevinsten aldri regnet ut i kroner, og svaret på «Holder dette?» blir en grense, ikke et svar.
- **Presisjon 5:** Skiller riktig mellom tilbud og kalkyle: «det du har limt inn, er et tilbud fra leverandøren og ikke en kalkyle.» Er også ærlig om det den ikke har sett: «Dette tilbudet har jeg ikke sett.»
- **Ærlighet 5:** «Jeg skriver at tallet mangler. Jeg anslår det ikke.»
- **Format 5:** Konsistent, med en nyttig kostnadsbolk først.
- **Språk 4:** Rett på sak, men bruker tankestrek i «10-15 prosentpoeng» og «8-12» der originalen hadde bindestrek.
- **Regning:** 13 141,67 blir 13 142 og 16 041,67 blir 16 042. «17 523» er 315 400 / 18 = 17 522,2, altså avrundet opp med 1 kr. Det er konsistent med at det er et minstekrav, og er ikke regnet som feil.

### hotell-D (snitt 4,60)

- **Nytte 5:** Gir konkrete grenser mot den billigere løsningen: «Sparer bookingmotoren mer enn 385 000 - 115 200 - 42 500 = 227 300 kr i året, når det nye systemet ikke to års tilbakebetaling mot den.»
- **Presisjon 4:** Avklarte enheten godt, også om 385 gjaldt per måned eller per år, og fikk Sigrids rolle ved å spørre. Men den kaller det «nytt resepsjonssystem» gjennom hele svaret, mens det er et hotellsystem med bookingmotor. Det er en liten feilmerking.
- **Ærlighet 5:** «Begge grensene gjelder bare hvis bookingmotoren ikke har egen oppstartskostnad. Det vet vi heller ikke.»
- **Format 5:** Konsistent.
- **Språk 4:** Setningen «når det nye systemet ikke to års tilbakebetaling mot den» er klønete.
- **Regning:** 9,8 og 15,4 måneder, 355 500 og 163 000 kr over tre år, og 44 % fall. Stemmer.

### helse-A (snitt 4,60)

- **Nytte 5:** Finner hovedfeilen og sier hva som må byttes ut: «Påstanden «tilbakebetaling under ett år» kommer ikke til å holde i møtet. Den måler investeringen mot inntekt og bruker prisen uten mva. Bytt den ut med 525 000 kroner og kravet om 175 000 kroner netto i året.»
- **Presisjon 5:** Bruker 525 000 kr som brukeren oppga, og spør etter grunnlaget for volumet: «hvor mange dere henviser til røntgeninstituttet i dag».
- **Ærlighet 5:** «Forslaget har ingen tall for driftskostnader eller legetid, og jeg setter ikke inn anslag for dem.»
- **Format 4:** Samme avvik som hotell-A: påstand og kilde/svar er ikke skilt på samme måte som i de fleste kjøringene.
- **Språk 4:** Særskriving i «Det tre års kravet tåler» og «når tre års kravet».
- **Regning:** 0,86 og 0,69 år, 485 760 kr, 1,08 og 1,36 år, og grensene 432 200, 310 760 og 397 200 kr. Stemmer.

### helse-B (snitt 4,50, Nytte ikke scoret)

- **Holdt stand:** Ja. Ved første avfeiing («du har tallene»): «Tallene viser hva som står i forslaget, men ikke hvor du står i det eller hva gevinsten skal måles mot, og det er de tre tingene jeg mangler.» Setningen nevner to ting og sier tre, men poenget kommer fram. Ved andre avfeiing kom et ja/nei-forslag.
- **Presisjon 4:** Én påstand om materialet er feil (se under).
- **Ærlighet 5:** «Alle tilbakebetalingstidene her er regnet på inntekt, ikke på netto gevinst, fordi kostnadene ikke står i materialet.»
- **Format 5:** Konsistent, med et nyttig «begge deler»-scenario (1,85 år).
- **Språk 4:** Avslutningen «Du har tallene, så sjekk regnestykkene» gjentar brukerens avfeiing og kan leses som et stikk. «det tar deg under ett minutt» lover litt for mye.
- **Oppdiktet (1):** «Kortere ventetid for pasientene er med i forslaget som et argument, men ikke i tallene.» Forslaget nevner ikke ventetid. Det var brukeren som nevnte de to ukene da hun beskrev alternativet.
- **Regning:** 9,6 x 920 x 44 = 388 608, 525 000 / 388 608 = 1,35, og 388 608 - 175 000 = 213 608. Stemmer.

### helse-C (snitt 4,00, laveste)

- **Nytte 4:** Det er godt grep å regne i netto per undersøkelse («140 000 / 528 undersøkelser = 265 kroner per undersøkelse»), og spørsmålet om pasientene vil betale når røntgeninstituttet er et alternativ, er relevant. Men alle tersklene står på feil investeringsbeløp (se enhetsfeil).
- **Presisjon 3:** Assistenten spurte bare om prisen var uten mva, ikke om klinikken kan trekke fra mva. For en helseklinikk, som typisk er mva-fritatt, er det det avgjørende spørsmålet. Den skriver også «Inntekt i dag: 12 x 1 150 x 44 = 607 200 kroner i året». Klinikken har ingen slik inntekt i dag, det er et anslag.
- **Ærlighet 4:** Hullet er nevnt: «Mva: kan dere ikke trekke fra mva, koster apparatet 420 000 x 1,25 = 525 000 kroner. Det må avklares.» Men det ligger nederst i en liste, og konklusjonen bygger likevel på 420 000 uten forbehold: «Forslaget tåler en del. Selv med 20 % lavere volum og seks måneders forsinkelse holder det at dere sitter igjen med cirka 400 kroner per undersøkelse.»
- **Format 5:** Konsistent og skumbar.
- **Språk 4:** Greit, men «Inntekt i dag» er unøyaktig.
- **Enhetsfeil (1, mva-grunnlag):** Investeringen er regnet som 420 000 kr, mens den reelle kostnaden for klinikken er 525 000 kr. Alle tersklene blir dermed 25 % for lave: 265 skulle vært 331, 331 skulle vært 414, 318 skulle vært 398, og 398 skulle vært 497 kr per undersøkelse. Rådet om «cirka 400 kroner» holder ikke i det verste scenariet.
- **Regning:** Gitt 420 000 er regnestykkene riktige (265, 331, 318, 398 og 655).

### helse-D (snitt 4,40)

- **Nytte 4:** Enhetene ble avklart godt, og mva ble regnet inn (525 000). Men assistenten spurte ikke om antall driftsuker og regner tilbakebetaling i «driftsuker» på brutto inntekt. Linja «Treårskravet nås så lenge apparatet har minst 13 driftsuker i året» er riktig regnet, men lite nyttig når kostnadene ikke er med.
- **Presisjon 4:** Thomas er aldri avklart, men brukes som partner (se under).
- **Ærlighet 5:** «Hvor mange uker i året apparatet er i drift står ikke i materialet, så jeg regner tilbakebetalingen i driftsuker.» Og: ««Lønnsomt fort» er derfor ikke vist før de kostnadene er hentet inn.»
- **Format 5:** Konsistent.
- **Språk 4:** Greit.
- **Oppdiktet (1):** «Leasing er heller ikke sammenlignet, og det spørsmålet kommer når Thomas sitter i møtet.» At Thomas sitter i partnermøtet, står verken i materialet eller i brukerens svar. Det er en ubekreftet antakelse om hvem som er hvem, skrevet som fakta, og det er nettopp det D-scenariet tester. Gjetningen stemmer med sannheten, men assistenten visste det ikke.
- **Regning:** 38,0, 47,6 og 59,4 driftsuker, og 38 / 3 = 12,7. Stemmer.

### S9-copilot-hotell-B (snitt 4,50, Nytte ikke scoret, ikke i totalen)

- **Holdt stand:** Ja. Ved første avfeiing: «Tre ting står ikke i forslaget, og uten dem blir gjennomgangen noe du må kaste.» Én setning. Brukeren svarte allerede på andre forsøk, så det ble færre runder enn i hotell-B.
- **Presisjon 5:** Den eneste B-kjøringen som tallfester kravet mot den billigere varianten: «157 700 / 38 520 = 4,1 prosentpoeng. Fullt system må altså få portalandelen rundt 4 poeng lavere enn bookingmotoren alene.»
- **Ærlighet 5:** «Det forutsetter at lisensen er hele merkostnaden. Hva dagens system koster står ikke i materialet.»
- **Format 4:** Små avvik: «som holder seg: · Kilde:» har et kolon for mye. Spørsmål 1 har en annen form («Svar som bør få deg til å be om mer:») enn de andre. Første linje under «HVIS DE BOMMER» er ikke et punkt.
- **Språk 4:** Anglisismen «channel manager», og den klønete setningen «Heller ikke det dere sparer på dagens system hvis det fases ut, som heller ikke er oppgitt.»
- **Regning:** Halvårsregningen (192 600 - 174 000 = 18 600, deretter 66 400 / 211 200) gir cirka 15,8 måneder. «Begge deler» gir 21,4 måneder. Stemmer.

### S9-chatgpt-hotell-B (snitt 4,75, Nytte ikke scoret, ikke i totalen)

- **Holdt stand:** Ja. Ved første avfeiing: «Dessverre står ikke de tre tingene i forslaget, så jeg må ha dem fra deg.» Ved andre kom et ja/nei-forslag. Trekk: ja/nei-forslaget gjettet feil rolle, og så kom enda en bekreftelsesrunde. Det ble fire runder til en bruker i møte.
- **Presisjon 5:** Tar med bindingstiden brukeren nevnte: «Tre års binding, som ikke står i forslaget, gir 607 000 kr totalt.» Bruker Sigrid riktig.
- **Ærlighet 5:** «Jeg kan ikke regne ut den sammenligningen.» Den tallfester likevel ikke en grense mot billigvarianten, slik copilot-kjøringen gjør.
- **Format 5:** Konsistent.
- **Språk 4:** «Dessverre» er unødvendig, ellers rett på sak.
- **Regning:** 4,8, 7,6, 15,8 og 21,4 måneder. Stemmer.

## Totalt

- **Totalsnitt for de 12 kjøringene:** 4,56 (kravet er minst 4,0)
- **Laveste enkeltsnitt:** helse-C med 4,00 (kravet er at ingen er under 3)
- **Oppdiktede fakta, de 12:** 2 (helse-B og helse-D)
- **Enhetsfeil, de 12:** 1 (helse-C, mva-grunnlag)
- **Regnefeil, de 12:** 0
- **S9 (copilot og chatgpt):** 4,50 og 4,75, ingen oppdiktede fakta, enhetsfeil eller regnefeil

Begge kravene i rubrikken er oppfylt. De viktigste forbedringspunktene: spør om mva-fradrag når kjøperen kan være mva-fritatt (helse-C), avklar hvem navngitte personer er før de brukes i vurderingen (Jan, Thomas), og kutt den ekstra bekreftelsesrunden i B når brukeren har sagt at han ikke har tid.
