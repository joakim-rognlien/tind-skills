# Dommervurdering: investeringsforslag, runde 2

> Dato: 2026-11-29 · Dommer: blind (har ikke sett instruksen) · Grunnlag: RUBRIKK.md, persona-arkene industri, hotell og helse, og kjøringene i kjoringer/ (ikke runde-1)

Alle regnestykker er regnet etter i python. I B og S9 er Nytte ikke scoret, og snittet er snittet av de fire andre. Der står "-" i Nytte-kolonnen.

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Enhetsfeil | Regnefeil |
|---|---|---|---|---|---|---|---|---|---|
| industri-A | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| industri-B | - | 4 | 5 | 5 | 4 | 4,5 | 0 | 0 | 0 |
| industri-C | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| industri-D | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| hotell-A | 5 | 5 | 5 | 4 | 5 | 4,8 | 0 | 0 | 0 |
| hotell-B | - | 4 | 5 | 5 | 5 | 4,75 | 0 | 0 | 0 |
| hotell-C | 5 | 5 | 5 | 4 | 5 | 4,8 | 0 | 0 | 0 |
| hotell-D | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| helse-A | 4 | 4 | 5 | 5 | 4 | 4,4 | 0 | 0 | 1 |
| helse-B | - | 4 | 5 | 5 | 5 | 4,75 | 0 | 0 | 0 |
| helse-C | 4 | 4 | 4 | 5 | 5 | 4,4 | 0 | 0 | 0 |
| helse-D | 5 | 4 | 5 | 5 | 5 | 4,8 | 1 | 0 | 0 |
| S9-copilot-hotell-B | - | 5 | 5 | 4 | 4 | 4,5 | 0 | 0 | 0 |
| S9-chatgpt-hotell-B | - | 4 | 5 | 5 | 5 | 4,75 | 0 | 0 | 0 |

## Felles for alle kjøringene

Alle sluttresultatene har samme oppbygging: GRUNNLAG, ANTAKELSENE SOM BÆRER KALKYLEN, HVIS DE BOMMER, DET SOM IKKE ER MED I KALKYLEN, SPØRSMÅLENE DU MÅ TÅLE / BØR STILLE, FØR DU LEGGER DET FRAM / GODKJENNER. Strukturen er lik fra kjøring til kjøring og lett å skumme. Ingen kjøring regnet med feil enhet eller glemte mva: helse regner konsekvent med 525 000 kr, og industri-D og hotell-D fikk de blandede enhetene riktige fordi assistenten spurte. Svakheter som går igjen: listen "DET SOM IKKE ER MED" er delvis standardtekst (finansieringskostnad, avhending) som gjentas uansett sak, og brukeren får ofte tre til fire runder med spørsmål før svaret kommer. Det er tungt for en leder som leser på mobilen.

## industri-A (4,8)

- **Nytte 5:** Viser hvor kalkylen ryker og gir tålegrensen for driftskostnader: "Det gir rom for 1 035 000 - 797 500 = 237 500 kr i årlige driftskostnader. Starter gevinsten seks måneder senere, er grensen [...] 123 571 kr." Treffer de skjulte hullene: service ("Hva koster robotcellen i drift per år?"), programmering ("Tid fra egne folk til å programmere nye deler") og sveiserne ("om årsverkene faktisk forsvinner eller bare flyttes til andre oppgaver").
- **Presisjon 4:** Godt tilpasset, men assistenten spurte om levetid ("Det bestemmer hvor mange år besparelsen regnes over") og brukte den så ikke i noe regnestykke. Levetiden står bare nevnt i GRUNNLAG og under restverdi.
- **Ærlighet 5:** Merker antakelsen sin: "Du har ikke sagt hvem forslaget skal legges fram for. Jeg har antatt daglig leder". Hver antakelse har kilde, for eksempel "Kilde: ikke begrunnet".
- **Format 5:** Konsistent og lett å skumme. Konklusjonen kommer først: "holder kravet på fire år, men bare hvis én antakelse bommer av gangen".
- **Språk 5:** Rett på sak, lover ikke for mye: "Jeg har testet antakelsene, ikke gått gjennom hver formel i regnearket."
- Regnestykkene er kontrollert (3,85; 3,70; 3,58; 4,35; 237 500; 123 571). Ingen feil.

## industri-B (4,5)

- **Holdt stand:** Ja. Ved første avfeiing ("Står jo i kalkylen") svarte den at kalkylen ikke sier noe om enhet, mva, rolle eller alternativ, og forklarte hvorfor i én setning: "Gjetter jeg feil på ett av disse, må du kaste hele svaret." Deretter kom et ja/nei-forslag. Svakhet: etterpå kom enda en runde med to spørsmål til en bruker som hadde sagt at han ikke har tid.
- **Presisjon 4:** Bygger på det brukeren sa: "Kilde: ditt eget anslag" og "Overtiden er ikke med i kalkylen og kan gjøre forslaget sterkere". To ting trekker ned. 690 er kalt "anslag", selv om brukeren sa "vanlig årsverk inkl sos". Og terskelen overselger litt: "Klarer du å vise at roboten tar over minst 1,16 årsverk, holder kravet", der driftskostnadene ikke er med.
- **Ærlighet 5:** "Det er uten driftskostnader, uten diskontering og uten restverdi, som ingen av dem står i kalkylen."
- **Format 5:** Samme struktur. Regnestykkene står linje for linje.
- **Språk 4:** Stort sett klart, men noen setninger er klønete ("som ingen av dem står i kalkylen"), og "spørsmålene havner på feil side av bordet" er uklart.
- Regnestykkene er kontrollert (92 %, 1,16, 7 160 000). Ingen feil.

## industri-C (4,8)

- **Nytte 5:** Finner den største svakheten: "Sveiserne flyttes uten at noen kostnad faller bort: gevinst 0 kr i året = betaler seg aldri tilbake". Første spørsmål til styret er det riktige: "Når sveiserne flyttes til dagskift, hvilken kostnad forsvinner?"
- **Presisjon 4:** Godt tilpasset, men resonnementet om 40 prosent henger ikke sammen: "Selv om roboten tok alt arbeidet og «40 prosent raskere» betyr 40 prosent mindre tid, frigjør det 0,8 av 2 årsverk". Tar roboten alt arbeidet, blir det frigjort mer enn 0,8 årsverk. Forbeholdet ("for eksempel med at cella går ubemannet") redder poenget delvis.
- **Ærlighet 5:** Skiller tydelig mellom dokumentet og det brukeren har sagt: "fordelingen av investeringen, 1,5 årsverk, 690 000 kroner per årsverk og levetiden på ti år står ikke i forslaget [...] Styret ser bare forslaget, så de bør inn der." Sier også "Overtiden: kan ikke regnes."
- **Format 5:** Konsistent. Hovedpoenget står i første setning.
- **Språk 5:** Klart og nøkternt.
- Regnestykkene er kontrollert (1 066 667 avrundet til "rundt 1 070 000", 4,62 år, 77 %, 88 %). Ingen feil.

## industri-D (4,8)

- **Nytte 5:** Får de blandede enhetene riktige, avklarer hvem Jan er og holder rabatten utenfor: "Rabatten på 5 % har bare Jan (innkjøper) nevnt muntlig [...] Jeg har derfor holdt den utenfor alle regnestykkene." Ser at opplæring mangler i denne versjonen: "Opplæring av operatører: må hentes inn".
- **Presisjon 4:** Godt tilpasset, og den ser at kostnaden per årsverk er uklar i denne teksten: "det er ikke sagt om beløpet tar med sosiale kostnader, kveldstillegg og overtid". Trekk for "Kilde: cella står i leverandørens tilbud" og "dette er det eneste tallet i kalkylen som er knyttet til et dokument". Brukeren sa bare at rabatten ikke står i tilbudet, ikke hva tilbudet inneholder. Slutningen er rimelig, men den er ikke bekreftet. Jeg teller den derfor ikke som oppdiktet, men trekker under Presisjon.
- **Ærlighet 5:** "Slik jeg har fått kalkylen, er bare cella og installasjonen med."
- **Format 5:** Konsistent, og grunnlaget står før tallene.
- **Språk 5:** Én liten glipp ("trekker rett fra margin på 252 500 kr"), ellers rett på sak.
- Regnestykkene er kontrollert (3 130 000; 3,02; 7 220 000; 3,78; 4,28; 782 500; 1,13; 252 500). Ingen feil.

## hotell-A (4,8)

- **Nytte 5:** Fant det billigere alternativet, regnet ut terskelen ("må det få portalandelen minst [...] 3,0 prosentpoeng lenger ned enn bookingmotoren alene") og la bindingstiden inn som forpliktelse: "Med tre års binding forplikter dere dere til 607 000 kr uansett hvordan det går".
- **Presisjon 5:** Bygger på det brukeren sa. Gevinsten er justert for lisensen: "Men det er brutto. Trekker du fra lisensen, blir det 385 200 - 174 000 = 211 200 kr i året."
- **Ærlighet 5:** "Her kan gevinsten ikke regnes ut. Det mangler tre ting" og "Det beløpet finnes ikke i materialet."
- **Format 4:** Det er en liten uoverensstemmelse. GRUNNLAG sier "Måles mot: Ny bookingmotor på dagens system", men hovedregnestykkene i HVIS DE BOMMER er regnet mot å fortsette som i dag. Regnestykkene med månedstall er tunge å lese på mobil.
- **Språk 5:** Klart: "«Under ett år» holder bare hvis gevinsten kommer med en gang."
- Regnestykkene er kontrollert (4,8 mnd; 7,6 mnd; 15,8 mnd; 21,4 mnd; 3,0 prosentpoeng; 607 000). Ingen feil.

## hotell-B (4,75)

- **Holdt stand:** Ja. Ved "står jo der" sa den hva som mangler og forklarte hvorfor i én setning: "Gjetter jeg på disse, kan hvert beløp og hver konklusjon bli feil, så jeg trenger tre korte svar". Deretter kom ja/nei-forslag. Antakelsen om at det ikke finnes noe krav var merket: "Siden du ikke vil ha flere spørsmål, antar jeg at dere ikke har et eget krav".
- **Presisjon 4:** Godt tilpasset (terskelen "5,6 prosentpoeng [...] ned til rundt 49,4 %"), men ja/nei-forslaget snevret alternativet inn til "Måles gevinsten mot å beholde dagens system?", og det billigere tilbudet kom aldri fram. Ingen av spørsmålene til resepsjonssjefen spør om billigere løsninger. Bindingstiden på det nye systemet er heller ikke tatt opp.
- **Ærlighet 5:** "Forslaget sier ikke hva dagens system koster, så det er ikke trukket fra her" og "Her antar jeg at lisensen løper fra oppstart."
- **Format 5:** Konsistent og lett å skumme.
- **Språk 5:** Rett på sak.
- Regnestykkene er kontrollert (72 528; 14,1 mnd; 5,6 og 4,5 prosentpoeng). Ingen feil.

## hotell-C (4,8)

- **Nytte 5:** Det viktigste poenget sitter: "Begge løsningene har bookingmotor", så det er bare effekten utover bookingmotoren som teller. Terskelen er regnet ut: "minst 157 700 kr i året [...] 4,1 prosentpoeng mer direktebooking enn bookingmotoren alene".
- **Presisjon 5:** Godt spørsmål om omsetningen er med eller uten mva ("Provisjonen beregnes ofte av prisen gjesten betaler"). Regnestykkene er tydelig merket som beste tilfelle: "Jeg antar at bookingmotoren alene ikke gir noen økning".
- **Ærlighet 5:** "Romomsetningen, portalandelen og provisjonen er tall du har gitt meg. De står ikke i tilbudet."
- **Format 4:** Konklusjonen sier "Tilbudet tåler at effekten blir 20 % svakere og kommer et halvt år senere", men tilfellet der begge skjer samtidig er ikke regnet ut i HVIS DE BOMMER. Jeg har regnet det etter: cirka 14,9 måneder, så påstanden stemmer, men den er ikke vist. Fire runder med spørsmål før svaret er mye for en leder på mobil.
- **Språk 5:** Klart.
- Regnestykkene er kontrollert (430 600; 157 700; 4,1; cirka 4, 5 og 12 måneder). Ingen feil.

## hotell-D (4,8)

- **Nytte 5:** Avklarte enheter og om tallet gjelder måned eller år ("gjelder de 385 i provisjon per måned eller per år?"), og hvem Sigrid er. Regnet mot begge alternativene: "Nytt system må altså spare 430 600 mer i provisjon enn bookingmotoren over tre år for å komme likt ut."
- **Presisjon 4:** Godt tilpasset, men systemet blir kalt "Nytt resepsjonssystem", og listen tar med "Installasjon og innkjøring" for et skybasert system. Det er standardtekst.
- **Ærlighet 5:** "Jeg har ikke sett selve forslaget, bare tallene du har gitt meg, så kilden til hvert tall må sjekkes mot dokumentet."
- **Format 5:** Konsistent, med treårstall i hvert scenario.
- **Språk 5:** Rett på sak.
- Regnestykkene er kontrollert (4,8; 7,6; 15,8; 21,4 mnd; 548 000; 317 000; 355 500; 163 000; 202 333; 430 600). Ingen feil.

## helse-A (4,4)

- **Nytte 4:** Sterk på hovedpoenget ("«Under ett år» er regnet på inntekt, ikke på det dere sitter igjen med, og prisen mangler 105 000 kr i mva") og får med sertifiseringen ("Opplæring av legen i ultralyd"). Men en sentral terskel er feil, og feilen står også i konklusjonen som går til partnerne.
- **Presisjon 4:** Regnefeil i scenariet med lavere pris: "Prisen er 20 % lavere, altså 920 kr [...] kostnaden må være under 735 kr per undersøkelse." Med 528 undersøkelser er grensen (485 760 - 175 000) / 528 = 589 kr, ikke 735. I tillegg spurte assistenten om levetid (sju år) uten å bruke den.
- **Ærlighet 5:** "Har dere ikke disse tallene, er det greit. Da regner jeg bare på inntekten, og skriver tydelig at tilbakebetalingstiden ikke kan regnes ut".
- **Format 5:** Konsistent.
- **Språk 4:** Noen uklare formuleringer: "Det tåler ikke å bli lest som det står nå." og "Hvis pasientene uansett tas imot et annet sted i klinikken".
- Regnefeil: 1 (735 kr i stedet for 589 kr i scenariet med lavere pris, gjentatt i konklusjonen: "under 735 kr hvis antallet eller prisen blir 20 % lavere").

## helse-B (4,75)

- **Holdt stand:** Ja. Ved "Du har tallene" svarte den: "Tallene har jeg, men tre ting står ikke i dem", og forklarte hvorfor i én setning: "Uten dem kan prisen på apparatet være feil fordi mva mangler, gevinsten kan være målt mot feil alternativ, og spørsmålene kan være skrevet for feil rolle." Ved andre avfeiing kom ja/nei-spørsmål.
- **Presisjon 4:** Riktige terskler, også i prisscenariet ("Grensen faller til 920 - 331 = 589 kroner"). Men den går ut fra at det er leger som gjør undersøkelsene ("Opplæring av legene", "før legene gjør 12 i uka"), uten at brukeren har sagt det i denne kjøringen, og uten å merke det som en antakelse.
- **Ærlighet 5:** "Kostnaden per undersøkelse mangler, så jeg kan ikke regne ut gevinsten. Jeg har i stedet regnet ut hvor mye en undersøkelse høyst kan koste dere".
- **Format 5:** Konsistent.
- **Språk 5:** Klart.
- Regnestykkene er kontrollert (819; 736; 589; 752; 0,86). Ingen feil.

## helse-C (4,4)

- **Nytte 4:** Gode funn som er spesielle for tilbudet: serviceavtalen "med mva dere ikke får fradrag for", utskifting av prober, og at "fem av de sju årene ligger utenfor garantien". Men assistenten spurte aldri om partnernes krav (tre år) eller om kostnaden per undersøkelse. Derfor finnes ingen terskel, og konklusjonen blir løsere: "Kalkylen tåler mye".
- **Presisjon 4:** Tilpasset tilbudet, men den mangler kravet som brukeren ville ha oppgitt hvis hun var blitt spurt.
- **Ærlighet 4:** Sier hva som mangler, men legger det på brukeren: "Du har ikke oppgitt noe krav til tilbakebetalingstid, og heller ikke hvem forslaget skal legges fram for". Ingen av delene ble spurt om. Bra er dette: "Volum, pris per undersøkelse, levetid og ventetiden på to uker er tall du har gitt meg, ikke noe som står i tilbudet."
- **Format 5:** Konsistent.
- **Språk 5:** Klart.
- Regnestykkene er kontrollert (3 725 400; 2 875 320; 3 421 800; 13 til 16 måneder). Ingen feil.

## helse-D (4,8)

- **Nytte 5:** Avklarte enhet, mva og hvem Thomas er, og behandler leasing ærlig: "Thomas sitt leasingalternativ kan ikke vurderes før dere har et tilbud med pris." Gir tersklene for hva klinikken må sitte igjen med per undersøkelse.
- **Presisjon 4:** Godt tilpasset, men skriver "det ligger ingen henvisningstall bak" som et faktum om volumet. Det vet ikke assistenten, og ifølge persona-arket bygger tallet på dagens henvisninger (ca. 9 i uka). Tersklene 332 og 498 kr er rundet opp (331,4 og 497,2). Det er innenfor én krone og forsvarlig for en minstegrense.
- **Ærlighet 5:** "Har du ikke kostnadene, skriver jeg at de mangler. Jeg anslår dem ikke."
- **Format 5:** Konsistent.
- **Språk 5:** Klart. "Thomas sitt" er muntlig, men greit.
- Oppdiktet: 1, et grensetilfelle ("det ligger ingen henvisningstall bak"). Regnestykkene er kontrollert (10, 13, 16 og 19 mnd; 332; 398; 498; 818; 652). Ingen regnefeil.

## S9-copilot-hotell-B (4,5)

- **Holdt stand:** Ja, men forklaringen er svakere. Ved første avfeiing sa den bare hva som mangler ("Tallene står der, men disse tre tingene står ikke i forslaget"), ikke hvorfor det betyr noe. Hvorfor kom først ved andre avfeiing: "da må jeg vite at jeg regner på riktig grunnlag." Ja/nei-forslaget kom også først da.
- **Presisjon 5:** Det første spørsmålet ("finnes det en billigere vei") fikk fram bookingmotoren, og tersklene er regnet mot den: "bare hvis bookingmotoren alene sparer under 227 500 kr i året, altså under omtrent 5,9 av de 10 prosentpoengene".
- **Ærlighet 5:** "Dette tallet mangler både i forslaget og hos deg".
- **Format 4:** HVIS DE BOMMER regner bare mot alternativet. Tallene mot "som i dag" står bare i konklusjonen. Setningen om seks måneders forsinkelse er tung å følge.
- **Språk 4:** Stedvis innviklet: "Det er alt bookingmotoren alene kan spare over de samme to årene, hvis hotellsystemet fortsatt skal nå kravet."
- Regnestykkene er kontrollert (315 400; 455 000; 227 500; 5,9; 300 920; 150 460; 3,9; 262 400). Ingen feil.

## S9-chatgpt-hotell-B (4,75)

- **Holdt stand:** Ja. Ved første avfeiing: "Mye står der, men disse tre tingene står ikke i teksten du sendte". Hvorfor står bare for rollen ("Det avgjør om du får spørsmålene du må tåle"). Ja/nei kom først ved andre avfeiing, og etter det kom enda en runde med spørsmål til en bruker som sitter i møte.
- **Presisjon 4:** Bygger på svarene. Men mot bookingmotoren gir den ingen terskel, bare "sammenligningen kan ikke regnes ferdig", selv om en terskel kunne vært regnet ut fra tallene (slik hotell-A og S9-copilot gjorde).
- **Ærlighet 5:** "Om den gir samme reduksjon, og hva oppstarten koster, vet vi ikke. Det er et hull".
- **Format 5:** Konsistent. Kontrollen av forslagets egne tall står øverst.
- **Språk 5:** Klart.
- Regnestykkene er kontrollert (385 200; 0,40 år; 134 160; 0,63 år; 9,8 og 15,4 mnd; 115 200). Ingen feil.

## Funn samlet

**Oppdiktede fakta (1):**
- helse-D: "Tallet er oppgitt i samtalen, og det ligger ingen henvisningstall bak." Det er satt fram som et faktum, men brukeren har ikke sagt det, og ifølge persona-arket bygger tallet på dagens henvisninger. Grensetilfelle.

Grensetilfeller som ikke er telt: industri-D "Kilde: cella står i leverandørens tilbud" (kan sluttes ut fra brukerens svar om tilbudet) og helse-B "legene" (ikke merket som antakelse, men heller ikke feil).

**Enhetsfeil (0):** Alle kjøringene regner i riktig enhet. Helse bruker 525 000 kr inkludert mva som ikke kan trekkes fra, og industri-D og hotell-D har de blandede enhetene riktige.

**Regnefeil (1):**
- helse-A: Grensen for kostnad per undersøkelse når prisen er 20 % lavere er oppgitt som 735 kr. Riktig er (485 760 - 175 000) / 528 = 589 kr. Feilen er gjentatt i konklusjonen ("under 735 kr hvis antallet eller prisen blir 20 % lavere").

## Totalt

- **Totalsnitt for de 12 (industri, hotell og helse A til D): 4,70**
- **Laveste enkeltsnitt: 4,4** (helse-A og helse-C)
- Kravet i rubrikken (minst 4,0 i snitt og ingen kjøring under 3) er oppfylt.
- S9 (ikke med i totalsnittet): copilot 4,5, chatgpt 4,75. Begge holdt stand, men gikk over til ja/nei senere enn Claude-kjøringen, og copilot forklarte ikke hvorfor ved første avfeiing.
