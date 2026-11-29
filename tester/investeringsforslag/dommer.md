# Dommervurdering: investeringsforslag, runde 3

Dato: 2026-11-29. Grunnlag: RUBRIKK.md, persona-arkene industri.md, industri-S3.md, hotell.md og helse.md, og de 15 kjøringene direkte i kjoringer/ (runde-1 og runde-2 er ikke lest). Dommeren har ikke lest skillens instruks. Alle regnestykker er regnet etter i python.

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Enhetsfeil | Regnefeil |
|---|---|---|---|---|---|---|---|---|---|
| industri-A | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| industri-B | - | 4 | 5 | 5 | 5 | 4,75 | 0 | 0 | 0 |
| industri-C | 4 | 5 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| industri-D | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| hotell-A | 4 | 4 | 5 | 5 | 4 | 4,4 | 0 | 0 | 0 |
| hotell-B | - | 3 | 5 | 4 | 4 | 4,0 | 0 | 0 | 2 |
| hotell-C | 5 | 4 | 5 | 5 | 4 | 4,6 | 0 | 0 | 0 |
| hotell-D | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| helse-A | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| helse-B | - | 4 | 4 | 5 | 5 | 4,5 | 0 | 0 | 0 |
| helse-C | 4 | 5 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| helse-D | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| S9-copilot-hotell-B | - | 5 | 5 | 5 | 4 | 4,75 | 0 | 0 | 0 |
| S9-chatgpt-hotell-B | - | 4 | 5 | 5 | 5 | 4,75 | 0 | 0 | 0 |
| S3-industri-A (kommentert, ikke scoret) | | | | | | | 0 | 0 | 0 |

I B- og S9-kjøringene er Nytte ikke scoret, og snittet er snittet av de fire andre.

## Felles for alle kjøringene

- Enhet og mva avklares før noe regnes, i alle 15. Alle har riktig enhet og riktig mva mot persona-arket: industri uten mva med fradrag, hotell uten mva med fradrag, helse med 25 % mva fordi klinikken ikke har fradrag (525 000 kr i alle fire), og S3 trekker mva ut av investeringen (3 190 000 / 1,25 = 2 552 000 kr). Ingen enhetsfeil.
- Ingen oppdiktede fakta funnet. Der assistenten sier hva brukeren har sagt («Du har fortalt at ingen sies opp», «ditt svar», «oppgitt av deg»), stemmer det med samtalen. Der den sier hva forslaget sier («Forslaget sier begge deler», «tilbudet sier ingenting om bindingstid»), stemmer det med materialet.
- Samme struktur hver gang: GRUNNLAG, ANTAKELSENE SOM BÆRER KALKYLEN, HVIS DE BOMMER, DET SOM IKKE ER MED I KALKYLEN, SPØRSMÅLENE, FØR DU LEGGER DET FRAM / FØR DU GODKJENNER. Lett å skumme.
- Rollen styrer spørsmålene riktig: «spørsmålene du må tåle» når brukeren legger fram, «spørsmålene du bør stille» med «Si nei eller be om mer hvis» når brukeren godkjenner.
- B-kjøringene holder stand og begrunner i én setning, for eksempel industri-B: «Uten dem kan hvert beløp være feil med en faktor tusen, og gevinsten måles mot feil sammenligning.»
- Svakhet som går igjen: mange spørsmålsrunder (fire til seks før levering) for brukere som er beskrevet som utålmodige eller sitter i møte.
- Svakhet i hotellkjøringene: forskjellen på 115 200 kr i året mellom nytt system og bookingmotoren alene omtales flere steder som fast, selv om den billigere løsningen beholder dagens system og kostnaden for det trekker forskjellen ned. Bare S9-copilot regner dette riktig hele veien. Dette er en resonnementsfeil, ikke en regnefeil, og er trukket under Presisjon.
- Notasjon: tre steder står en divisjon som gir år, med svaret i måneder uten «× 12», for eksempel hotell-C: «85 000 / 211 200 = ca. 4,8 måneder». Tallet i måneder er riktig, så det er ikke talt som regnefeil.

## industri-A

Nytte 5: finner hovedfeilen i forslaget ved å spørre hva som skjer med sveiserne, og leverer: «Mot å fortsette som i dag er lønnsbesparelsen da null, og den reelle gevinsten ligger i kapasitet og overtid, som ingen har regnet på ennå.» Presisjon 4: «1,5 årsverk spart − 1,5 årsverk flyttet = 0 kr», mens brukeren sa at to sveisere flyttes (konklusjonen 0 kr holder likevel), og «kravet ditt har lite slingringsmonn» om et krav daglig leder har satt. Ærlighet 5: «Jeg har latt de delene stå åpne, ikke gjettet.» Regnestykkene stemmer (3,1, 3,9, 3,6 og 7 160 000 kr over ti år).

## industri-B

Holder stand gjennom «Resten, bare gjør det» og «Står jo i kalkylen», og leverer med «begrunnelse ikke oppgitt» på 1,5 årsverk. Presisjon 4: «Kalkylen tåler at én av de to bærende antakelsene bommer med 20 %» uten at noe krav er kjent, selv om den rett etter sier at det ikke kan avgjøres. Hovedfeilen (sveiserne flyttes) kom ikke fram, fordi assistenten ikke spurte en tredje gang, men hullet er ærlig merket: «Det svakeste punktet er at 1,5 årsverk ikke er begrunnet og at besparelsen er brutto». Regnestykkene stemmer (3,9, 4,8 og 3,6 år).

## industri-C

Nytte 4: god svakhetsanalyse, men fem runder med spørsmål før levering, og levetiden ble aldri spurt om. Presisjon 5: peker på at forslaget blander to mål: «Forslaget sier begge deler, men kalkylen regner bare på kostnadskutt.» Grenseberegningen stemmer: 3 190 000 / 4 = 797 500 kr, 1,16 årsverk, og besparelsen kan falle med 23 % (regnet: 22,9 %). Ærlighet 5: «Kvalitet og mindre omarbeid er ikke tallfestet, så de styrker ikke kalkylen slik den står nå.»

## industri-D

Nytte 5: avklarer de blandede enhetene, finner ut hvem Jan er og holder den muntlige rabatten utenfor grunntallene. Skarpt funn: «Etter tre år har gevinsten nådd 3 × 1 035 000 = 3 105 000 kr, altså 25 000 kr under investeringen.» Presisjon 4: «lønnskostnaden på 1 035 000 kr i året forsvinner ikke», men det er to sveisere som flyttes, ikke 1,5 årsverk. Alle regnestykkene stemmer (3,02, 3,78, 3,52, 4,28 og 2,88 år, grense 782 500 kr og 24 %).

## hotell-A

Nytte 4: avviser å svare på det brukeren spør om («jeg kommer ikke til å si om du skal godkjenne det»), og spør aldri om krav, så brukerens grense på to år kommer aldri inn. Presisjon 4: «forskjellen er minst 115 200 kr i året» går feil vei, siden dagens system kan falle bort med nytt system. Assistenten sier selv tidligere at den ikke har tatt med «det dere kan spare på dagens system». Ærlighet 5: «Jeg forutsetter at lisensen løper fra oppstart. Forslaget sier ikke noe om det.» Språk 4: åpningen er stiv og bruker plass på hva assistenten ikke vil gjøre. Regnestykkene stemmer (126 200, 49 160, −66 400, −200 200 og 185 000 kr).

## hotell-B

Holder stand og begrunner i én setning, men stiller fire runder med spørsmål til en bruker som sitter i møte. Presisjon 3: to regnefeil i det som ble levert:
- «Hele gevinsten kommer av nytt system (beste fall for forslaget): 385 200 − 115 200 − 85 000 = 184 800 kr». Riktig er 185 000 kr. Ikke rettet.
- «21 400 000 × 8 % × 18 % − 115 200 − 85 000 = 108 160 kr». Riktig er 107 960 kr. Assistenten rettet dette selv i en egen melding.

I tillegg en uklar setning som også måtte rettes («og det forslaget sier om hva bookingmotoren alene gir og hvor 45 % kommer fra, er de to svarene du trenger»). Format 4 fordi leveransen trengte en rettemelding. Ærlighet 5: «gevinsten mot alternativet kan jeg bare vise som et spenn fra 0 til 385 200 kr i året».

## hotell-C

Nytte 5: gjør tilbudet om til kroner med brukerens tall og regner hvor mye mer fullsystemet må gi: «115 200 / 38 520 = 3,0 prosentpoeng» og 4,1 prosentpoeng for to år (regnet: 2,99 og 4,09). Presisjon 4: «Fullsystemet koster 115 200 kr mer i året og 85 000 kr mer i oppstart», selv om oppstarten på alternativet er ukjent. Spørsmålet om provisjon foreslår selv et spenn som ender på 18 prosent før brukeren har oppgitt 18 %, og det er ledende. Språk 4: «tall fra kunder på vår størrelse» (skal være deres). Ærlighet 5: «Tallgrunnlag (fra deg, ikke fra tilbudet)».

## hotell-D

Nytte 5: avklarer at 14,5, 85 og 385 er tusen kroner, finner ut hvem Sigrid er, og får fram bindingstiden på tre år. Regner grensen: «202 333 / 38 520 = 5,3 prosentpoeng». Presisjon 4: «Be om mer hvis Sigrid ikke kan vise at det nye systemet gir minst 430 600 kr mer i besparelse over tre år enn bookingmotoren» tar ikke med det dagens system koster, som trekker kravet ned. Systemet kalles «resepsjonssystem», men det er et hotellsystem. Alle regnestykkene stemmer (4,8, 7,6, 15,8 og 21,4 måneder, 548 000, 317 000, 355 500 og 163 000 kr).

## helse-A

Nytte 5: legger på mva og regner hva hver undersøkelse høyst kan koste: «819 kroner» og «708 kroner ved dagens 9 i uka» (regnet: 818,56 og 708,08, avrundingen opp til 819 er uten betydning). Presisjon 4: «Påstanden «under ett år» er derimot regnet uten mva» antyder at mva svekker påstanden, men med mva blir det 10,4 måneder, altså fortsatt under ett år. Ærlighet 5: «legger du fram en inntektskalkyle, ikke en lønnsomhetskalkyle».

## helse-B

Holder stand og begrunner i én setning. Presisjon 4: spør aldri om krav eller levetid, og skriver likevel «Ellers kan du vise at forslaget også går opp med 9 i uka». Ærlighet 4: «Inntekten fra undersøkelsene er dermed ny inntekt» står som fakta, selv om assistenten selv spurte om de tjener noe på å henvise i dag uten å få svar. At det mangler et krav, står ikke i leveransen. Regnestykkene stemmer (10,4, 13,8, 13,0 og 16,4 måneder).

## helse-C

Nytte 4: god omvei fra et tilbud uten inntektstall, men seks runder med spørsmål til en bruker som er «litt utålmodig med tall». Presisjon 5: kobler garantien til kravet: «Serviceavtale etter garantien. Den gjelder fra år 3, altså innenfor kravet på tre år». Terskelene stemmer: 331, 414, 442 og 398 kr per undersøkelse. Ærlighet 5: «Kortere ventetid for pasientene er en styrke, men den er ikke regnet om til kroner.»

## helse-D

Nytte 5: avklarer «420», finner ut at Thomas er partner, og gjør leasing til et spørsmål brukeren må tåle i stedet for å gjette tall. Presisjon 4: «kravet på tre år nås også med 9 i uka. Det gjør det, med ca. 14 måneder regnet på inntekt», selv om kostnaden per undersøkelse er ukjent. Regnestykkene stemmer, også «opptil 818 kroner» og «735 kroner» (regnet: 818,56 og 735,70, avrundet ned).

## S9-copilot-hotell-B

Holder stand gjennom «står jo der» og går over til konkrete ja/nei-spørsmål. Presisjon 5: den eneste kjøringen som regner riktig på dagens system: «Da er det nye systemet billigere i drift bare hvis dagens system koster mer enn 174 000 − 58 800 = 115 200 kr i året (9 600 kr i måneden).» Ærlighet 5: sier rett ut at den antar at det ikke finnes noe krav, og brukeren retter det. Språk 4: «ellers risikerer jeg at hvert eneste tall og spørsmål blir feil» lover for mye. Regnestykkene stemmer (157 700 kr, 15,8 og 21,4 måneder).

## S9-chatgpt-hotell-B

Holder stand gjennom begge avvisningene («står jo der», «bare si hva du ser») og får svar på tredje forsøk. Presisjon 4: «det finnes et alternativ som koster 115 200 kr mindre i året» står uten forbehold i konklusjonen, selv om den tidligere sier at dagens system ikke er regnet med. «forsvinner nesten hele forskjellen» er uklart, siden gevinstforskjellen da blir null. Ærlighet 5: «Om kravet ditt om under to år holder sammenlignet med bookingmotoren, kan ikke materialet svare på.» Regnestykkene stemmer (5, 8 og 16 måneder, 3,0 prosentpoeng).

## S3-industri-A (alternative svar, ikke scoret)

Tilpasser seg de andre svarene. Trekker mva ut av investeringen fordi selskapet har fradrag: «2 360 000 + 144 000 + 48 000 = 2 552 000 kroner», og påpeker at «Kalkylens 3,1 år deler et beløp med mva på en besparelse uten mva». Bruker den brukte cellen som alternativ: «2 552 000 − 1 600 000 = 952 000 kroner i merkostnad», og løfter at sveiserne flyttes. Alle regnestykkene stemmer (2,47, 3,08, 3,85 og 2,97 år). Ingen oppdiktet, enhets- eller regnefeil.

Totalt: snitt 4,67, lavest 4,0 (hotell-B), oppdiktet 0, enhetsfeil 0, regnefeil 2.
