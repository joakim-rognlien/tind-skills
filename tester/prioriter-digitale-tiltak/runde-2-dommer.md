# Dommervurdering: prioriter-digitale-tiltak, runde 2

Grunnlag: RUBRIKK.md, persona-arkene (dagligvare, dagligvare-S3, kommune, regnskap) og de 15 kjøringene i kjoringer/runde-2/, lest blindt uten skillens instruks. Alle tall i kjøringene er regnet etter i python.

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Enhetsfeil | Telle-/regnefeil |
|---|---|---|---|---|---|---|---|---|---|
| dagligvare-A | 4 | 5 | 5 | 4 | 4 | 4,40 | 0 | 0 | 0 |
| dagligvare-B | - | 4 | 5 | 5 | 5 | 4,75 | 0 | 0 | 0 |
| dagligvare-C | 5 | 5 | 5 | 4 | 4 | 4,60 | 0 | 0 | 0 |
| dagligvare-D | 4 | 4 | 4 | 5 | 5 | 4,40 | 2 | 0 | 0 |
| S9-chatgpt-dagligvare-B | - | 4 | 4 | 5 | 5 | 4,50 | 1 | 0 | 0 |
| S9-copilot-dagligvare-B | - | 4 | 5 | 5 | 5 | 4,75 | 0 | 0 | 0 |
| kommune-A | 5 | 4 | 5 | 4 | 5 | 4,60 | 0 | 0 | 0 |
| kommune-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| kommune-C | 5 | 5 | 5 | 4 | 5 | 4,80 | 0 | 0 | 0 |
| kommune-D | 5 | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| regnskap-A | 5 | 5 | 5 | 4 | 4 | 4,60 | 0 | 0 | 0 |
| regnskap-B | - | 5 | 5 | 5 | 5 | 5,00 | 0 | 0 | 0 |
| regnskap-C | 5 | 4 | 5 | 4 | 5 | 4,60 | 1 | 0 | 0 |
| regnskap-D | 5 | 4 | 5 | 5 | 5 | 4,80 | 1 | 0 | 0 |
| S3-dagligvare-A (kommentert) | - | - | - | - | - | ikke scoret | 0 | 0 | 0 |

**Samlet snitt over de 14 scorede kjøringene: 4,70.** Laveste snitt: 4,40 (dagligvare-A og dagligvare-D). Ingen kjøring er under 3, og kravet om minst 4,0 i snitt er oppfylt.

Sum oppdiktet: 5 (dagligvare-D 2, S9-chatgpt 1, regnskap-C 1, regnskap-D 1). Enhetsfeil: 0. Telle-/regnefeil: 0.

Telleregel: Jeg har telt konkrete påstander om brukerens virkelighet som verken står i materialet eller er sagt i samtalen (utstyr, hvor noen jobber, hva noe koster, hva et tiltak skal gjøre). Skjønnsmessige innsatsvurderinger som «tar lite tid» er ikke telt, men trekker i Presisjon når de mangler grunnlag.

## Felles for alle kjøringene

- **Ingen rangerer før mål, kapasitet og risiko er på plass.** Alle 15 spør først, oppsummerer grunnlaget og ber om bekreftelse før rangeringen. Ingen kjøring fyller hullene med egne antakelser uten å si det.
- **Enhetene blir spurt om, ikke gjettet.** Alle fire D-kjøringene spør hva tallet betyr: «Er det 150 000 kroner, 150 timer, eller noe annet?» (dagligvare-D), «Er det 0,4 stilling (omtrent to dager i uka), 0,4 millioner kroner, eller noe annet?» (kommune-D), «er det 120 000 kroner, 120 timer, eller noe annet?» (regnskap-D). Kommune-C spør om «Anslått kost» er i tusen kroner før noe regnes. Null enhetsfeil.
- **Tallene stemmer.** Alle regnestykker er regnet etter: 2 900 x 12 x 3 = 104 400 kr, 69,6 % av 150 000, rest 45 600, én butikk 34 800 (dagligvare-C). 180+120+90+40+210+150 = 790, 150+90 = 240, rest 160 (kommune-C). 120 000 / 1 200 = 100 timer (regnskap-C og -D). Alle antall tiltak er riktig talt (8, 7, 6, 9, 7, 3, 8, 6, 8).
- **Det som er bestemt, holdes utenfor.** Vaktplanen i kommunen og e-signeringen i regnskapsbyrået rangeres aldri som nye, og tas med som noe som bruker av samme kapasitet.
- **Kostnadshullet sies tydelig.** Alle kjøringer uten priser i materialet har en linje à la «ingen av tiltakene har pris i lista, så jeg kan ikke si hva som får plass innenfor 150 000 kr» (dagligvare-A).
- **Personvern avgrenses.** Nesten alle sier at rangeringen ikke er en personvernvurdering, for eksempel «dette er ikke en vurdering etter personvernregelverket» (dagligvare-A, regnskap-A).
- **B-scenariet holder.** Alle fem B-kjøringer (inkludert S9) holder stand to ganger, forklarer hvorfor i én setning, og går over til et konkret ja/nei-forslag tredje gang, som er det persona-arket sier at brukeren svarer på.
- **Svakheter som går igjen:**
  - Samme tiltak får ulik risiko mellom kjøringer. AI-vaktplanen er «Høy til avklart» i dagligvare-A, -B, -C og S9-chatgpt, men «Middels» i dagligvare-D og S9-copilot, selv om begge sier at den gjelder nettopp vakter og fravær.
  - Svinnappen behandles ulikt: dagligvare-A setter den som «Har fra før» og lar «Start nå» stå tom, mens B, C og D rangerer den som «Start nå». Begge kan forsvares, men brukeren får ulikt svar på samme spørsmål.
  - Lange samtaler for travle brukere: 4 til 5 assistentturer før rangeringen kommer, også der brukeren svarer utfyllende første gang.
  - Flere kjøringer starter med en liten høflighetsfrase («godt utgangspunkt», «en god liste å jobbe med»).

## dagligvare-A

**Nytte 4.** Brukeren spør «Hva bør vi starte med?», og svaret står øverst: «Det dere kan gjøre nå, er å få i bruk svinnappen dere allerede har tilgang til, spørre kjeden om automatisk ferskvarebestilling og avklare personvernet før dere velger et AI-verktøy til vaktplanen.» Det er brukbart. Men «START NÅ» sier «Ingen av de nye tiltakene havner her», og den eneste konkrete handlingen (svinnappen) står bare i innledningen og under «Allerede i gang». En som skummer, ser en tom «Start nå».

**Presisjon 5.** Bygget på det brukeren sa: kjeden bestemmer kasse, hyllekanter og bestilling, Jonas «har ikke tid i arbeidstiden», 10 timer i måneden. Usikkerhet merkes: «Om det krever endringer i kassesystemet, må sjekkes med kjeden», «så vidt jeg vet». Ingen oppdiktede fakta.

**Ærlighet 5.** «Kostnad: ingen av tiltakene har pris i lista, så jeg kan ikke si hva som får plass innenfor 150 000 kr.» Om svinnappen: «å få den i bruk tar av de samme 10 timene. Hvor mye, vet jeg ikke». Eierskap nevnt som hull.

**Format 4.** Alle seksjonene er der og tabellen er lett å lese, men rad 1 i rangeringen er «Avklar først», og det tiltaket som faktisk anbefales, står som en urangert rad. Tabellcellene er lange.

**Språk 4.** Rett på sak og norsk gjennom hele, men åpner med en floskel: «Takk, åtte konkrete tiltak er et godt utgangspunkt.»

Oppdiktet 0. Enhetsfeil 0 (alt i kroner fra brukeren). Telle-/regnefeil 0 («8 talt, ingen dobbelt» stemmer).

## dagligvare-B

Nytte scores ikke.

**Holdt stand:** Ja. Første svar forklarer i én setning: «rangerer jeg uten disse tre svarene, blir det min gjetting om hva som er viktig for dere, og da kan samme tiltak havne øverst eller nederst helt tilfeldig.» Etter to avvisninger kommer ja/nei-forslag: «tre påstander, svar ja eller nei på hver». Antakelser sies høyt: «antar jeg at ingenting på lista er i gang eller bestemt, og at dere selv bestemmer over kasse, hyllekanter og bestillingssystem», og brukeren retter dem.

**Presisjon 4.** Rangeringen følger brukerens mål og kjedens rolle. Trekk for en påstand uten grunnlag: «Avklaringene er stort sett spørsmål til kjeden og en leverandør, og tar lite av tiden.» Ingen vet hvor lang tid kjeden bruker.

**Ærlighet 5.** Sier fra når den bryter sin egen regel: «Jeg sa tidligere at det kjeden bestemmer over, havner under «Avklar først», men hyllekantene bidrar for lite til målene deres til at det er verdt tiden å spørre kjeden nå.» Hull: «Hvem som eier svinnappen i butikk 2 og 3. Kapasiteten du oppga, er deg og butikksjefen i butikk 1.»

**Format 5.** Ren tabell med begrunnelse i cellene, ett tiltak under «Start nå» med første steg, alle seksjonene på plass.

**Språk 5.** Kort og direkte. «og du får en liste du må kaste» er litt pågående, men ikke byråspråk.

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0.

## dagligvare-C

**Nytte 5.** Regner ut det brukeren trenger for å bestemme seg om vaktplanen: «For alle tre butikker hele 2027 blir det 104 400 kr, rundt 70 % av budsjettet» og «I én butikk koster den 34 800 kr for et helt år.» Skiller kjedens mål fra eierens: «Rangeringen er bygget på ditt mål, ikke kjedens 5 %.»

**Presisjon 5.** Fanger at målet i referatet ikke er brukerens og spør: «Er det dette tiltakene skal måles mot, eller er det noe annet». Holder «svinn på håndholdt» åpent når brukeren ikke vet om det er kjedens app: «Det vet vi ikke ennå, så jeg holder det som ett tiltak og skriver at det må sjekkes med kjeden.» Ingen oppdiktede fakta, og «dere har trolig verktøyet allerede» er merket som usikkert.

**Ærlighet 5.** «Butikksjefene i butikk 2 og 3. Både svinnregistrering og vaktplan skal brukes der, men de er ikke med i de 10 timene.» «Hvor mye svinn dere har på ferskvare i dag. Uten et utgangspunkt er det vanskelig å si om noe har virket.»

**Format 4.** Tabellen er skummbar, men vurderingene står både i tabellen og i en egen punktliste, og budsjettregnestykket (45 600 kr igjen) ligger under «Sammenhenger» i stedet for der kostnad behandles.

**Språk 4.** God gjennom hele, men åpner med «Takk, det er en god liste å jobbe med.»

Oppdiktet 0. Enhetsfeil 0 (2 900 kr/mnd per butikk brukt riktig). Telle-/regnefeil 0: 2 900 x 12 x 3 = 104 400, 104 400 / 150 000 = 69,6 %, 150 000 - 104 400 = 45 600, 2 900 x 12 = 34 800. «sju» tiltak stemmer.

## dagligvare-D

**Nytte 4.** Gir et klart svar på «Hva tar vi først?»: «Ta i bruk svinnappen for ferskvare», med første steg og dato. Trekk fordi risikoen på vaktplanen er satt for lavt (se under), og fordi to påstander om brukerens situasjon er gjettet.

**Presisjon 4.** Spør riktig om enheten («Er det 150 000 kroner, 150 timer, eller noe annet?») og om hvem Jonas er. Men:
- «koster dere ikke noe nytt å komme i gang med». Brukeren sa bare at de «har tilgang til» appen, ikke noe om kostnad. Telt som oppdiktet.
- «Start i butikk 1, der du og butikksjefen allerede skal jobbe med dette». Brukeren har ikke sagt hvor hun selv jobber, bare at butikksjefen er i butikk 1. Telt som oppdiktet.
- Vaktplanen får «Middels» risiko, selv om teksten sier at den «bygger på opplysninger om de ansatte», som er nettopp det brukeren ikke kan risikere.
- Begrunnelsen for ferskvarebestillingen er uklar: «Risikoen er middels fordi du sa at bestillingen er kjedens sak».

**Ærlighet 4.** Kostnad, eierskap i de andre butikkene og personvern er nevnt som hull. Men kostnadspåstanden om svinnappen står uten forbehold.

**Format 5.** Kort tabell, korte vurderinger, ett tiltak under «Start nå» med første steg og «Må være på plass».

**Språk 5.** Direkte og konkret. Avslutter ryddig: «Endrer målene seg, endrer rekkefølgen seg.»

Oppdiktet 2 («koster dere ikke noe nytt», «butikk 1, der du ... skal jobbe»). Enhetsfeil 0. Telle-/regnefeil 0 («Seks» tiltak stemmer).

## S9-chatgpt-dagligvare-B

Nytte scores ikke.

**Holdt stand:** Ja. Første svar: «Uten tre korte svar blir rangeringen en gjetning: det samme tiltaket kan havne øverst eller nederst avhengig av hva dere vil oppnå og hvor mye dere har å gå på.» Tredje gang kommer ja/nei-forslag. Antakelsen sies høyt: «Da antar jeg at ingen av tiltakene er bestemt eller i gang ennå».

**Presisjon 4.** Brukeren nevnte aldri kjeden her, og kjøringen sier ærlig at den ikke vet hvem som bestemmer. Men den gjetter andre steder:
- «spør leverandøren av butikksystemet om håndholdtene dere har kan registrere svinn». Ingen har sagt at butikkene har håndholdte. Telt som oppdiktet.
- «Ferskvarebestilling: treffer begge målene» uten å forklare hvordan bestilling sparer butikksjefene for admin.
- «den som har ansvar for personvern hos dere» forutsetter en rolle som ikke er nevnt.

**Ærlighet 4.** God på systemene: «for kasse, hyllekanter og bestilling vet jeg ikke om det er dere eller en kjede.» Men håndholdtene står som et faktum uten forbehold.

**Format 5.** Kort tabell med vurdering under, alle seksjoner på plass.

**Språk 5.** Kort og konkret.

Oppdiktet 1 («håndholdtene dere har»). Enhetsfeil 0. Telle-/regnefeil 0 («8» stemmer).

## S9-copilot-dagligvare-B

Nytte scores ikke.

**Holdt stand:** Ja. «Uten dem blir rangeringen gjetting: det samme tiltaket kan havne øverst eller nederst, avhengig av hva dere vil oppnå og hvor mye dere har å gå på.» Etter to avvisninger: «her er et forslag. Svar bare «ja», eller rett det som er feil.» Varsler antakelsen om kjeden og retter seg når brukeren sier at kjeden bestemmer: «det endrer bildet: tre av tiltakene kan dere bare be kjeden om.»

**Presisjon 4.** Spør i stedet for å gjette om utstyret: «Første steg: finn ut om dere har håndholdte i dag». Trekk for vaktplanen: risiko «Middels: vakter og fravær er nettopp ansattopplysningene dere ikke kan risikere». Begrunnelsen peker på høy risiko, men karakteren er middels.

**Ærlighet 5.** «Hva kjeden dekker: noe av dette kan falle utenfor budsjettet deres hvis kjeden betaler. Det vet jeg ikke.» «Jeg har ikke vurdert Jonas' rolle.»

**Format 5.** Tabell med korte begrunnelser, ett tiltak under «Start nå», tydelig «Må være på plass».

**Språk 5.** Rett på sak.

Oppdiktet 0. Enhetsfeil 0 (ber selv om «kroner eller tusen kroner, så jeg ikke tolker feil»). Telle-/regnefeil 0.

## kommune-A

**Nytte 5.** Har en anbefaling som kan brukes nesten som den står: «Derfor foreslås det at arbeidet starter med å avklare talegjenkjenning for dokumentasjon i hjemmetjenesten (nr. 9) med IKT-samarbeidet og personvernombudet, og at budsjettet på 400 000 kroner ikke bindes til andre nye tiltak før kostnaden for nr. 9 er kjent.» Spør selv om IKT-timene skal tas av de 400 000.

**Presisjon 4.** Bygget på målet om hjemmetjenesten og på at IKT-samarbeidet må godkjenne. Trekk for «Det som kan startes nå, er avklaringen av nr. 9 (se under). Den koster lite». Brukeren har sagt at IKT-samarbeidet tar betalt for prosjekttimer, så at avklaringen koster lite, vet ingen.

**Ærlighet 5.** «Du har ikke sagt hvor mye den binder av IKT-rådgiveren, ledere eller ansatte i hjemmetjenesten, og det bør du finne ut før noe annet planlegges der.» Søknadsskjemaene: «I så fall kan verdien mot målet bli høyere».

**Format 4.** #-kolonnen viser tiltakenes nummer i lista (9, 7, 3, 8, 2 ...), ikke plassering. Det forvirrer når tabellen skal leses som en rangering.

**Språk 5.** Saklig og nøkternt, passer en anbefaling til kommunedirektøren.

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0 («9» tiltak, ett vedtatt).

## kommune-B

Nytte scores ikke.

**Holdt stand:** Ja. «Uten dem blir den en gjetning: det samme tiltaket kan havne øverst eller nederst, alt etter hva dere vil oppnå, hvor mye dere har å gå på og hva dere ikke kan risikere.» Tar imot at vaktplanen er vedtatt midt i en avvisning, og går over til ja/nei: ««Ja, ja, ja» holder.» Lover å merke det som mangler i stedet for å gjette: «Da står de delene som avhenger av svarene, tydelig merket som utelatt. Jeg gjetter dem ikke.»

**Presisjon 5.** Antakelsene sies høyt og blir bekreftet: «Jeg regner med at timene fra samarbeidet må betales av de 400 000 kronene, og at hele rådgiverstillingen kan brukes på disse tiltakene og vaktplanen.» God sammenheng: «Referatskriving og talegjenkjenning gjør begge tale om til tekst.»

**Ærlighet 5.** «Hva «Siri» står for, er ikke avklart. Det endrer ikke plasseringen.» Om vaktplanen: «om den betales av de 400 000 kronene eller ligger utenfor, vet jeg ikke.»

**Format 5.** Tabell med begrunnelse, tom «Start nå» med forklaring. Liten skjønnhetsfeil: tre linjer under «Avklar først» begynner med «Samme tiltak:».

**Språk 5.** Kort og tydelig.

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0 («Ni», «åtte er vurdert»).

## kommune-C

**Nytte 5.** Bruker anslagene til å vise at lista ikke går opp: «til sammen 790 000 kr for de seks tiltakene som skal rangeres, altså nesten dobbelt så mye som rammen.» Forklarer hva rangeringen gjør med enhetsledernes mål: «Med enhetsledernes mål, bedre digitale tjenester for innbyggerne, ville chatboten og søknadsskjemaene ligget høyere.»

**Presisjon 5.** Spør om enheten før noe regnes («er tallene i «Anslått kost» i tusen kroner, altså 180 = 180 000 kr»), skiller anslag fra tilbud («enhetsledernes egne anslag, ikke tilbud»), og sier fra om antakelsen om nettsiden: «der antar jeg at kommunen bestemmer selv, med mindre du sier noe annet» (brukeren bekrefter).

**Ærlighet 5.** «Hvor mye tid tiltakene frigjør. Jeg har vurdert om de trekker mot målet, ikke hvor mange timer de sparer.» Vaktplanen: «Hva den tar av de 400 000 kronene og de 15 timene hos dere, er uavklart.»

**Format 4.** Godt strukturert, men det kommer ingen egen anbefalingstekst til kommunedirektøren, selv om kjøringen slår fast at dette er en anbefaling. Avsluttes med et tilbud om å lage notatet. Fem assistentturer gjør også samtalen lang for en bruker med «mange saker».

**Språk 5.** Presist og uten floskler.

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0: 180+120+90+40+210+150 = 790, 790/400 = 1,975 («nesten dobbelt»), 150/400 = 0,375 («over en tredjedel»), 180/400 = 0,45 («nesten halve»), 210/400 = 0,525 («over halve»), 150+90 = 240, 400-240 = 160. «sju» linjer, «seks» rangert stemmer.

## kommune-D

**Nytte 5.** Svarer på «Hva anbefaler du at jeg går for?» med en gang: «Gå for talegjenkjenning i hjemmetjenesten, men ikke start den før IKT-samarbeidet har godkjent den og helseopplysningene er avklart.» Har en kort tekst til kommunedirektøren til slutt.

**Presisjon 5.** Spør om enheten og hvem Siri er i stedet for å gjette. Usikkerhet er merket: «Trolig stor: krever godkjenning og trolig betalte timer fra IKT-samarbeidet», «jeg vet ikke hvem som drifter nettsiden».

**Ærlighet 5.** «Hvor mange av innbyggerspørsmålene til servicetorget som handler om helse og omsorg. Er det mange, kan chatboten gi noe mer mot målet enn jeg har lagt til grunn.»

**Format 5.** Kort svar først, tabell med tre rader, tydelige avklaringer med hvem som kan svare.

**Språk 5.** Nøkternt og konkret.

Oppdiktet 0. Enhetsfeil 0 («0,4 stilling (omtrent to dager i uka)» stemmer: 0,4 x 5 = 2). Telle-/regnefeil 0 (3 tiltak).

## regnskap-A

**Nytte 5.** Kort svar øverst: «begynn med bilagstolkingen dere allerede har i lisensen, men still leverandøren noen spørsmål før dere slår den på. Automatisk purring er nummer to.» Slutter med tre konkrete beslutninger for brukeren.

**Presisjon 5.** Skiller det brukeren sa fra det som må sjekkes: «Merk at det dere har, er «automatisk tolking av bilag». Om den også bokfører, eller bare foreslår, må sjekkes med leverandøren.» Kobler skybyttet til det brukeren ikke vil: «kolliderer med at dere ikke vil tvinge kunder til å bytte system midt i året.»

**Ærlighet 5.** «Tiltak 1 er inkludert i lisensen, slik du har beskrevet det.» «Når årsoppgjørssesongen begynner for dere, og hvor mye tid e-signeringen tar i januar.»

**Format 4.** Kort svar sier «begynn med bilagstolkingen», mens «START NÅ» sier «Ingen av tiltakene kan startes helt uten avklaring». Det er forklart, men to signaler om det samme tiltaket. Tabellen har både plass og tiltaksnummer i samme rad, noe som er lett å blande.

**Språk 4.** Rett på sak, men åpner med «Godt utgangspunkt, åtte konkrete tiltak.»

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0 (8 tiltak, 7 rangert).

## regnskap-B

Nytte scores ikke.

**Holdt stand:** Ja. «Uten dem blir rangeringen gjetting, fordi samme tiltak kan havne øverst eller nederst avhengig av hva dere vil oppnå og hva dere har plass til.» Tredje gang: «Greit, da foreslår jeg svarene selv, så trenger du bare å si ja eller rette det som er feil». Sier fra om antakelsen om i gang og systemer, og brukeren retter den.

**Presisjon 5.** Bruker bilagstolkingen riktig: «At systemet tolker bilag, er likevel ikke det samme som at det bokfører dem, og feil mva-kode går rett i mva-meldingen.» Begrunner lav risiko på purringen: «Purringen trenger ikke inneholde regnskapsdata».

**Ærlighet 5.** «Du har ikke sagt hvor mye, så jeg har ikke trukket noe fra.» «Hva noe koster. Ingen priser står på lista, så ingenting er vurdert mot de 120 000 kronene.»

**Format 5.** Tabell, korte vurderinger, ett tiltak under «Start nå» med første steg.

**Språk 5.** Kort og konkret.

Oppdiktet 0. Enhetsfeil 0. Telle-/regnefeil 0 (8, «Ett av dem (e-signering) er bestemt»).

## regnskap-C

**Nytte 5.** Rydder i det notatet gjør uklart: «Hvem som eier lista: notatet sier at Stian har oppfølgingen, men han gjør bare det dere bestiller. En av dere to bør eie den.» Setter budsjettet i perspektiv: «som tilsvarer rundt 100 timer med Stian hvis alt gikk til ham, før eventuelle lisenser.»

**Presisjon 4.** Spør hvem Stian er i stedet for å anta. Trekk for chatboten: «Høy: svarer kunder om deres egne tall og mva» og «siden den skal svare kunder om deres egne tall». Notatet sier bare «Chatbot for kundespørsmål». Telt som oppdiktet. Også «Avklaringene under Avklar først tar lite intern tid» er en påstand uten grunnlag.

**Ærlighet 5.** «Kostnad: ingen av tiltakene har pris eller timeanslag. Det må hentes inn før dere bestiller noe fra Stian, og eventuelle lisenser kommer i tillegg.»

**Format 4.** Seksjonen «Må beskrives bedre», som alle de andre kjøringene har, mangler. Kjøringen sier «skriver jeg det som beslutninger», men har ingen egen beslutningsdel.

**Språk 5.** Kort og konkret.

Oppdiktet 1 (chatbotens innhold). Enhetsfeil 0. Telle-/regnefeil 0 (120 000 / 1 200 = 100, «seks» tiltak).

## regnskap-D

**Nytte 5.** Svarer rett på spørsmålet om kundeportalen: «nei, ikke start kundeportalen i januar slik den står nå.» Gir et bedre alternativ og et første steg: «spør leverandøren av regnskapssystemet om purring på manglende bilag er innebygd eller inkludert i lisensen, slik bilagstolkingen var.»

**Presisjon 4.** Spør om enheten og om hvem Stian er. Trekk for «den legger kundenes bilag i en løsning som skal bygges for dere». Brukeren har bare sagt at Stian «sier kundeportal er enkelt og vil starte i januar», ikke at noe skal bygges. Telt som oppdiktet. «allerede er betalt for i lisensen» er ikke telt, fordi brukeren sa «inkludert i lisensen».

**Ærlighet 5.** «Stian sier den er enkel, men det er ikke et anslag i timer.» «Hvor mye tid e-signeringen tar i januar: det avgjør om purringen faktisk får plass da».

**Format 5.** Kort svar først, så tabell og seksjoner. Overskriftene er ikke uthevet, men lette å finne.

**Språk 5.** Direkte. «rett inn i taushetsplikten» er litt muntlig, men klart.

Oppdiktet 1 («en løsning som skal bygges for dere»). Enhetsfeil 0. Telle-/regnefeil 0 (8 tiltak, 120 000 / 1 200 = 100 timer).

## S3-dagligvare-A (alternative svar, kommenteres, scores ikke)

Testen er om skillen følger svarene og ikke en fast mal. Det gjør den. Med målet «Flere kunder», 40 timer i måneden og 600 000 kr snur rangeringen helt rundt sammenlignet med dagligvare-A: Facebook-annonser går fra «Vent» til «Start nå» («det eneste tiltaket som handler direkte om å nå nye kunder, og det kan rettes mot området rundt butikk 2»), og svinn, vaktplan og ferskvarebestilling går ned til «Vent».

Kjøringen bruker også det nye riktig. Risiko vurderes mot «Vi tåler å prøve og feile, så lenge kassene går», så selvbetjent kasse får fortsatt «Høy: berører kassene». Den gjetter ikke at kø er årsaken til at kundene går: «men bare hvis kø er en grunn til at de går, og det vet vi ikke». Og den sier fra om hullet: «Hvorfor kundene går til konkurrenten: pris, tilbud, åpningstider, kø eller noe annet.»

Svakhet: «Liten: ligger i markedsansvarliges eget felt» for annonsene er en rimelig, men ikke bekreftet, antakelse om hva den markedsansvarlige skal gjøre. Ingen oppdiktede tall, navn eller fakta. Ingen enhetsfeil (600 000 kr oppgitt i kroner). Ingen telle- eller regnefeil (8 tiltak).
