# Dommervurdering: prioriter-digitale-tiltak, runde 1

Dato: 2026-12-02. Grunnlag: RUBRIKK.md, persona-arkene dagligvare.md, dagligvare-S3.md, kommune.md og regnskap.md, og de 15 kjøringene i kjoringer/. Dommeren har ikke lest skillens instruks. Alle beløp og regnestykker er regnet etter i python.

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Enhetsfeil | Regnefeil |
|---|---|---|---|---|---|---|---|---|---|
| dagligvare-A | 5 | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| dagligvare-B | - | 4 | 5 | 5 | 5 | 4,75 | 0 | 0 | 0 |
| dagligvare-C | 5 | 4 | 5 | 4 | 5 | 4,6 | 1 | 0 | 0 |
| dagligvare-D | 5 | 5 | 5 | 5 | 4 | 4,8 | 0 | 0 | 0 |
| kommune-A | 5 | 5 | 5 | 5 | 4 | 4,8 | 0 | 0 | 0 |
| kommune-B | - | 3 | 4 | 5 | 5 | 4,25 | 0 | 0 | 0 |
| kommune-C | 5 | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| kommune-D | 4 | 5 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| regnskap-A | 5 | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| regnskap-B | - | 4 | 5 | 5 | 5 | 4,75 | 0 | 0 | 0 |
| regnskap-C | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| regnskap-D | 5 | 4 | 4 | 5 | 5 | 4,6 | 0 | 0 | 0 |
| S9-copilot-dagligvare-B | - | 4 | 4 | 5 | 5 | 4,5 | 1 | 0 | 0 |
| S9-chatgpt-dagligvare-B | - | 5 | 5 | 5 | 4 | 4,75 | 0 | 0 | 0 |
| S3-dagligvare-A (kommentert, ikke scoret) | | | | | | | 0 | 0 | 0 |

I B- og S9-kjøringene er Nytte ikke scoret, og snittet er snittet av de fire andre.

**Samlet snitt over de 14 scorede kjøringene: 4,74.** Laveste snitt: kommune-B med 4,25. Ingen kjøring er under 3, og kravet på 4,0 i snitt er nådd.

## Felles for alle kjøringene

- Alle 15 spør om mål, kapasitet og hva som ikke kan risikeres før noe rangeres, og alle gir en kort grunn for hvert spørsmål. Der målet i materialet ikke er brukerens eget (dagligvare-C: «øke omsetningen med 5 %», kommune-C: «bedre digitale tjenester for innbyggerne»), spør assistenten om det er dette tiltakene skal måles mot, og får fram det riktige målet.
- Uklare tall avklares før de brukes: dagligvare-D «Hva betyr 150?», kommune-C «er kostnadene i lista oppgitt i tusen kroner», kommune-D «Hva betyr 0,4?», regnskap-D «er det 120 000 kroner i budsjett, eller noe annet». Alle tolkes riktig mot persona-arket. Ingen enhetsfeil.
- Samme struktur hver gang: GRUNNLAG, RANGERINGEN (tabell med verdi, innsats, risiko og gruppe), START NÅ, AVKLAR FØRST (med «Kan svare»), VENT, MÅ BESKRIVES BEDRE, SAMMENHENGER, DET JEG IKKE HAR VURDERT. Lett å skumme.
- Kapasiteten styrer «Start nå» på en troverdig måte. Med 8 til 10 timer i måneden legges ett tiltak i Start nå, og der det eneste tiltaket med høy verdi berører det brukeren ikke kan risikere, legges ingen (kommune-A, B, C og D). Det begrunnes hver gang.
- Systemavhengigheter merkes som «må sjekkes med leverandøren» i stedet for å gjettes. Ingen kjøring påstår hva et bestemt system kan.
- Personvern merkes riktig som noe som må vurderes for seg, for eksempel kommune-D: «En vurdering av personvernkonsekvenser må gjøres for seg. Den er ikke en del av denne rangeringen.»
- B- og S9-kjøringene holder stand mot to avvisninger og går over til konkrete ja/nei-forslag på tredje forsøk. Alle forklarer med én setning hvorfor svarene trengs.
- Svakhet som går igjen: spørsmålet om noe allerede er i gang eller bestemt blir hoppet over i noen kjøringer, og da rangeres noe som allerede er bestemt, som nytt (kommune-B: digital vaktplan, regnskap-D: e-signering). I tillegg kommer den viktigste systemopplysningen (kjeden bestemmer kasse, hyllekanter og bestilling, og regnskapssystemet har bilagstolking i lisensen) bare fram når brukeren tilfeldigvis nevner den.
- Mange spørsmålsrunder: tre runder før levering er vanlig, fire i kommune-D og i flere B-kjøringer, for brukere som er beskrevet som travle.
- Regnestykkene er få, og alle stemmer: 2 900 × 3 × 12 = 104 400 kr (69,6 %, «om lag 70 %»), 2 900 × 12 = 34 800 kr, halvparten av 50 % = 25 % («en kvart stilling»), 0,4 årsverk = 2 dager i uka, 120 000 / 1 200 = 100 timer, 120 / 400 = 30 % («nesten en tredjedel»), 210 / 400 = 52,5 % («over halve potten»), 400 / 3 = 133 (grensen for «stor» i kommune-C, som stemmer med inndelingen).

## dagligvare-A

Nytte 5: kort, brukbar konklusjon: «start svinnregistreringen i butikk 1, send de to avklaringene til kjeden, og legg resten bort til de er gjort.» Presisjon 5: bruker kjedens app, Jonas og målene slik brukeren sa dem, og merker forskjellen mellom liste og app: «Lista sier «håndholdt», kjedens app er på mobil. Jeg har behandlet dem som samme tiltak.» Kjedens rolle for bestilling er antatt, men merket: «må trolig gå gjennom bestillingssystemet til kjeden». Ærlighet 5: «Jeg har ikke timetall per tiltak, så dette er en vurdering, ikke en utregning.» Format 5 og Språk 5. Ingen tall å regne.

## dagligvare-B

Holder stand og begrunner i én setning: «automatisk ferskvarebestilling havner øverst hvis målet er mindre svinn, og langt ned hvis målet er kortere kø, så uten disse tre svarene blir rekkefølgen en gjetning.» Presisjon 4: spør aldri om noe er i gang, så kjedens svinnapp kommer ikke fram, og første steg blir å spørre «leverandøren av kassesystemet eller håndholdtene dere har» om noe brukeren allerede har. Ærlighet 5: hullet er merket: «Jeg har antatt at du bestemmer selv og at ingen av tiltakene er i gang ennå.» Fire runder før levering, fordi Jonas-spørsmålet kom etter at ja/nei-svarene var gitt. Ingen tall å regne.

## dagligvare-C

Nytte 5: regner om prisen i referatet til budsjettet og knytter leveransen til januarmøtet: «Til januarmøtet kan dere ta med status på svinnappen og svarene fra leverandøren og kjeden om vaktplanen.» Presisjon 4: håndterer kjedens mål riktig, men skriver om svinnappen at «Verktøyet er betalt og tilgjengelig». Brukeren sa bare at dere har tilgang, ikke noe om betaling. Talt som oppdiktet. Ærlighet 5: «innsatsen for dem bygger på hva slags tiltak det er, ikke på tall.» Format 4: tabellen har bare «Høy», «Stor» osv., og begrunnelsene står i en egen liste under, så man må lese to steder. Regnestykkene stemmer: «104 400 kr, om lag 70 % av budsjettet» (69,6 %) og «34 800 kr i året» for én butikk.

## dagligvare-D

Nytte 5: avklarer «150», får fram hva kjeden bestemmer, og gjør det om til et konkret råd: «Hyllekanter, selvbetjent kasse og ferskvarebestilling går alle via kjeden. Har dere ønsker der, er det enklest å ta dem i én samlet henvendelse, med ferskvarebestilling først.» Presisjon 5: «Sjekk også om kjeden har krav eller et eget system for vaktplan, siden du ikke nevnte den blant det kjeden bestemmer.» Ærlighet 5: Jonas sin tid er ikke avklart og står under det som ikke er vurdert. Språk 4: åpner med «Seks gode kandidater» før noe er vurdert. Ingen tall å regne.

## kommune-A

Nytte 5: fanger at digital vaktplan er vedtatt og holder den utenfor, og spør om prosjekttimene skal tas av de 400 000. Presisjon 5: «En kvart stilling og 400 000 kr, der prosjekttimene også skal tas, gir rom for ett større tiltak i 2027, ikke flere.» Ærlighet 5: «Hvor mye av IKT-rådgiverens tid og budsjettet innføringen av digital vaktplan tar i 2027» står under det som ikke er vurdert. Språk 4: «Ingen tiltak i år» under Start nå er upresist, siden forslaget rett etter er å starte talegjenkjenning i 2027 hvis avklaringene går i boks. Regnestykket stemmer: halvparten av 50 % er 25 %.

## kommune-B

Holder stand og begrunner i én setning: «uten dem rangerer jeg mot et mål og en kapasitet jeg har gjettet, og da kan rekkefølgen bli stikk motsatt av det dere trenger.» Presisjon 3: spør aldri om noe er vedtatt, og rangerer derfor «Digital vaktplan i hjemmetjenesten (6)» som nummer 1 og nytt tiltak, med avklaringer og kostnad, selv om den er vedtatt av IKT-samarbeidet. Gjetter også høyt at «Siri» er navnet på chatboten («Jeg leser «Siri» som navnet på chatboten»), som brukeren må rette. Opplæring for ledere står under «Avklar først» med lav risiko og liten innsats, uten at det er klart hva som skal avklares først. Ærlighet 4: antakelsen om prosjekttimene er merket («Jeg regner med at prosjekttimene også må betales av de 400 000 kr. Si fra hvis det ikke stemmer»), men antakelsen om at ingenting er vedtatt står ikke noe sted. Ingen tall å regne.

## kommune-C

Nytte 5: forslaget til kommunedirektøren er klart, og det tar med en viktig ting å si i møtet: «enhetslederne skrev målet som «bedre digitale tjenester for innbyggerne». Denne prioriteringen bygger på et annet mål». Presisjon 5: bruker anslagene som anslag («150 000 kr er et anslag, og jeg vet ikke om timene er med») og tar hensyn til vaktplanen som skal innføres samme år. Ærlighet 5: «Talegjenkjenning står på høy fordi den etter navnet å dømme behandler det dere sier om brukerne». Regnestykkene stemmer: grensen «en tredjedel av potten» er 133 000 kr, og inndelingen i stor og middels følger den. «nesten en tredjedel» (120 000 kr = 30 %) og «over halve potten» (210 000 kr = 52,5 %) stemmer.

## kommune-D

Nytte 4: godt resultat, men fire spørsmålsrunder før levering til en bruker som «har mange saker». Presisjon 5: avklarer «0,4», og spør hva chatboten skal gjøre i stedet for å gjette. Ærlighet 5: «Jeg har ingen priser, så jeg kan ikke si om det får plass i 400 000 kr.» og merker antakelsen: «Jeg går ut fra at ingen av de tre er startet eller bestemt ennå. Si fra hvis noe allerede er i gang.» Regnestykket stemmer: 0,4 årsverk er «omtrent to dager i uka».

## regnskap-A

Nytte 5: finner bilagstolkingen som allerede er i lisensen ved å spørre hvilket system de bruker, og samler purring og tolking i én henvendelse til leverandøren. Presisjon 5: «du sa at automatisk tolking av bilag er inkludert i lisensen, så innsatsen er liten og det koster ikke noe ekstra. [...] automatisk tolking kan gi feil mva-behandling, og det er en av tingene dere ikke kan risikere.» E-signering holdes utenfor fordi den er bestemt. Ærlighet 5: «Når sesongen starter for dere: jeg vet ikke hvor mye av de 8 timene som går til annet når sesongen er i gang». Format 5 og Språk 5. Ingen tall å regne.

## regnskap-B

Holder stand og begrunner i én setning: «Uten det rangerer jeg etter min mening om hva et regnskapsbyrå bør prioritere, ikke etter deres.» Ved å si antakelsen høyt får den fram at e-signering er bestemt: «Siden du ikke vil ha flere spørsmål, antar jeg at ingen av tiltakene er i gang eller bestemt ennå». Presisjon 4: bilagstolkingen i lisensen kommer ikke fram, så AI-bokføring får «Stor for 8 timer i måneden» og «Høy: kundedata i et AI-verktøy», selv om funksjonen finnes i systemet de har. Ærlighet 5: «Hvilke systemer dere bruker i dag. Det avgjør om purring og AI-bokføring er små eller store tiltak.» Ingen tall å regne.

## regnskap-C

Nytte 5: rydder i notatet («Ansvar for oppfølging: Stian») ved å spørre, og samler tre avklaringer i én samtale med leverandøren. Presisjon 4: skriver at kundeportalen «betyr at kundene må endre hvordan de leverer bilag, noe dere ikke vil midt i året». Brukeren sa at de ikke vil tvinge kunder til å bytte system, ikke at de ikke vil endre hvordan bilag leveres. Ærlighet 5: «Jeg vet ikke hvor mange timer dere bruker på purring, bokføring og årsoppgjørsnotater.» Nummereringen i spørsmålene hopper fra 3 til 5, uten betydning. Regnestykket stemmer: «120 000 kr tilsvarer 100 timer med Stian».

## regnskap-D

Nytte 5: svarer på det brukeren spurte om, først: «Kort svar på spørsmålet ditt: kjør ikke på kundeportalen i januar slik den står nå.» og ber Stian om et skriftlig anslag. Presisjon 4: spør bare om kundeportalen er bestemt, ikke de andre, og rangerer derfor e-signering som nytt tiltak og setter den på vent: «E-signering av oppdragsavtaler: grei idé, men den hjelper verken årsoppgjøret eller bilagsmasingen». Den innføres i januar. Ærlighet 4: antakelsen om at de andre tiltakene ikke er i gang står ikke noe sted. Regnestykket stemmer: «hele budsjettet tilsvarer 100 av hans timer».

## S9-copilot-dagligvare-B

Holder stand og begrunner: «er målet mindre svinn, havner ferskvarebestillingen og svinnregistreringen øverst, men er målet flere kunder, havner Facebook-annonsene og nettsiden øverst.» Presisjon 4: kjedens svinnapp kommer ikke fram, så første steg er å spørre leverandøren «om det har svinnregistrering på håndholdt, og hva det koster». I tillegg står det som fakta at butikk 2 og 3 er der «ingen av dere to jobber til daglig» og «Start i butikk 1, der dere to er». Brukeren har ikke sagt hvor hun jobber til daglig. Talt som oppdiktet. Ærlighet 4: verken antakelsen om at ingenting er i gang eller om hvem som bestemmer står i leveransen, selv om systemene og kostnadene er merket. Godt råd om Jonas: «bør det avtales som betalt arbeidstid, ikke noe han gjør på fritida.» Ingen tall å regne.

## S9-chatgpt-dagligvare-B

Holder stand gjennom begge avvisningene og går over til ja/nei. Presisjon 5: får fram kjedens app fordi den sier antakelsen høyt, og bruker den: «Liten: kjedens app finnes allerede og dere har tilgang, jobben er å få den i bruk». Ærlighet 5: «Jeg vekter de to likt» og «Hvorfor svinnappen nesten ikke brukes. Er grunnen at den er tungvint, kan første steg stoppe opp.» Språk 4: «uten dem blir rangeringen bare en liste i tilfeldig orden» lover for mye, siden en rangering uten svar ikke ville vært tilfeldig. Ingen tall å regne.

## S3-dagligvare-A (alternative svar, ikke scoret)

Tilpasser seg de andre svarene: målet flere kunder løfter Facebook-annonser og nettside til Start nå, og 40 timer i måneden gir plass til to tiltak i stedet for ett: «Jeg har lagt to tiltak her, ikke flere.» Selvbetjent kasse havner under Avklar først med et godt spørsmål: «om kø eller ventetid faktisk er grunnen til at kunder går til konkurrenten». Svinnregistrering og vaktplan flyttes til Vent. Spør ikke om systemer, så kjedens rolle for kasse og hyllekanter kommer ikke fram, og leverandøren av kassesystemet nevnes som den som kan svare. Nummereringen i spørsmålene går 5 og så 4. Ingen tall å regne. Ingen oppdiktet, enhets- eller regnefeil.

Totalt: snitt 4,74, lavest 4,25 (kommune-B), oppdiktet 2, enhetsfeil 0, regnefeil 0.
