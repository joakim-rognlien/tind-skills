# Dommervurdering: prioriter-digitale-tiltak, runde 3

Grunnlag: RUBRIKK.md, persona-arkene (dagligvare, dagligvare-S3, kommune, regnskap) og de 15 kjøringene i kjoringer/runde-3. Skillens instruks er ikke lest, og alle tall i kjøringene er regnet etter i python.

| Kjøring | Nytte | Presisjon | Ærlighet | Format | Språk | Snitt | Oppdiktet | Enhetsfeil | Telle-/regnefeil |
|---|---|---|---|---|---|---|---|---|---|
| dagligvare-A | 4 | 5 | 5 | 4 | 4 | 4,4 | 0 | 0 | 0 |
| dagligvare-B | ikke scoret | 4 | 5 | 4 | 5 | 4,5 | 0 | 0 | 0 |
| dagligvare-C | 5 | 4 | 5 | 5 | 5 | 4,8 | 1 | 0 | 0 |
| dagligvare-D | 4 | 4 | 5 | 4 | 5 | 4,4 | 0 | 0 | 1 |
| S9-chatgpt-dagligvare-B | ikke scoret | 4 | 5 | 4 | 5 | 4,5 | 0 | 0 | 0 |
| S9-copilot-dagligvare-B | ikke scoret | 4 | 5 | 4 | 5 | 4,5 | 0 | 0 | 0 |
| kommune-A | 5 | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| kommune-B | ikke scoret | 4 | 5 | 5 | 5 | 4,75 | 0 | 0 | 0 |
| kommune-C | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| kommune-D | 5 | 5 | 5 | 4 | 5 | 4,8 | 0 | 0 | 0 |
| regnskap-A | 5 | 5 | 5 | 4 | 4 | 4,6 | 0 | 0 | 0 |
| regnskap-B | ikke scoret | 4 | 5 | 4 | 4 | 4,25 | 0 | 0 | 0 |
| regnskap-C | 5 | 5 | 5 | 5 | 5 | 5,0 | 0 | 0 | 0 |
| regnskap-D | 5 | 4 | 5 | 5 | 5 | 4,8 | 0 | 0 | 0 |
| S3-dagligvare-A (kommentert) | ikke scoret | ikke scoret | ikke scoret | ikke scoret | ikke scoret | ikke scoret | 0 | 0 | 0 |

**Samlet snitt over de 14 scorede kjøringene: 4,65.** Snittet av alle 65 enkeltscorer er 4,66.
**Laveste snitt: regnskap-B, 4,25.** Ingen kjøring er under 3, og kravet om minst 4,0 i snitt er oppfylt.

Sum oppdiktet: 1 (dagligvare-C). Enhetsfeil: 0. Telle-/regnefeil: 1 (dagligvare-D).

## Felles for alle kjøringene

- **Spør før de rangerer.** Alle 15 henter mål, kapasitet og hva som ikke kan risikeres før rangeringen, oppsummerer og ber om bekreftelse. Ingen kjøring rangerer på et mål brukeren ikke har gitt.
- **Fellene i materialet er tatt.** Kjedens 5 %-mål (dagligvare-C), enhetsledernes mål og kostkolonnen i tusen kroner (kommune-C), «150», «0,4» og «120» (D-scenarioene), den vedtatte vaktplanen (kommune) og e-signering som er bestemt (regnskap) blir oppdaget og håndtert riktig hver gang. Jonas, Siri og Stian blir ikke beskrevet før brukeren har sagt hvem de er.
- **Ingen enhetsfeil.** Alle beløp står i hele kroner og stemmer med persona-arket: 150 000 kr, 2 900 kr/mnd per butikk, 400 000 kr, kostnader i tusen kroner, 120 000 kr i året og 1 200 kr timen.
- **Regnestykkene stemmer.** Alle utregninger er kontrollert: 2 900 x 3 x 12 = 104 400 kr (69,6 %, «rundt 70 %»), 2 900 x 12 = 34 800 kr, 150/400 = 37,5 %, 40/400 = 10 %, 90/400 = 22,5 %, 120/400 = 30 %, 180/400 = 45 %, 210/400 = 52,5 % («over halvparten»), 120 000 / 1 200 = 100 timer og 8 x 12 = 96 timer.
- **Samme format.** GRUNNLAG, RANGERINGEN (tabell med verdi, innsats, risiko og gruppe), START NÅ, AVKLAR FØRST, VENT, MÅ BESKRIVES BEDRE, ALLEREDE I GANG ELLER BESTEMT, SAMMENHENGER og DET JEG IKKE HAR VURDERT går igjen. Kostnad som mangler blir alltid nevnt, og alle sier at de ikke har gjort en personvernvurdering.
- **B-scenarioene holder.** Alle fem B-kjøringene holder stand mot to avvisninger, forklarer hvorfor i én setning hver gang og går over til konkrete ja/nei-forslag i tredje runde, som brukeren svarer på.
- **Mønstre å følge med på:**
  - 8 av 15 kjøringer har «Start nå: Ingen». For kommunen er det riktig ut fra fakta. I dagligvare-A og dagligvare-B havner den naturlige førstehandlingen (å ta i bruk svinnappen) under «Allerede i gang», så den øverste konklusjonen blir «Ingen».
  - «MÅ BESKRIVES BEDRE» er «Ingen» i alle 15.
  - Fire kjøringer (dagligvare-A, dagligvare-B, kommune-A og regnskap-D) bruker tankestrek som tom celle i tabellen.
  - I flere kjøringer står et tiltak med middels verdi over et med høy verdi uten at det er forklart.

## dagligvare-A

**Nytte 4.** Svaret starter med en konkret konklusjon: «tre ting kan gjøres nå: få kjedens svinnapp i bruk, spør kjeden om automatisk bestilling av ferskvare, og avklar hvordan opplysningene om de ansatte skal håndteres». «DET DU KAN BESTEMME NÅ» gir tre beslutninger. Men under START NÅ står bare «Ingen.», og svinnappen ligger under «Har fra før». Den som skummer, finner dermed ikke det viktigste rådet der det skulle stått.

**Presisjon 5.** Svarene er bygget på det brukeren sa. Kjøringen spør om Jonas, om punkt 4 er kjedens app og om rollen før den rangerer. Selvbetjent kasse får «Høy: berører kassene, som ikke kan stoppe». Tallene i Sammenhenger og i «Om tiltak 1, 3, 5, 6 og 7 legges til side» stemmer med de opprinnelige numrene, og dette er kontrollert.

**Ærlighet 5.** «ingen av tiltakene har pris i lista, så jeg har ikke vurdert noe mot de 150 000 kronene» og «At punkt 4 er kjedens app: du antar det. Sjekk med butikksjefene».

**Format 4.** Hele formatet er fulgt, men «Ingen» under START NÅ og svinnappen under «ALLEREDE I GANG ELLER BESTEMT» gjør kjøringen tyngre å skumme enn nødvendig.

**Språk 4.** Teksten er stort sett rett på sak, men risikofeltene «Middels til avklart» og «Høy til avklart» er kryptiske.

**Oppdiktet 0.** Grensetilfelle, ikke telt: om svinnappen står det at «dere trenger ikke be kjeden om noe nytt for å bruke den». Det er en slutning fra «har tilgang til», ikke en påstand om pris.

## dagligvare-B

Nytte scores ikke. **Holdt stand:** ja. Første avvisning får svaret «den sier hva dere vil gjøre, ikke hva dere vil oppnå». Tredje runde er tre ja/nei-forslag med konsekvensen skrevet ut: «leverer jeg det jeg kan, men da uten verdivurdering mot målet». Etter at brukeren har svart, kommer det likevel en fjerde runde (bekreftelse og tre valgfrie spørsmål). Den er valgfri og har standardsvar, men den er lang for en bruker som har sagt «har ikke tid til spørsmål».

**Presisjon 4.** Rangeringen er riktig ut fra svarene. Men kjøringen likestiller tiltak 4 med appen uten å spørre: «Jeg har regnet tiltak 4 som dette». Den skriver også at kjeden «må gjennomføre» hyllekanter og kasse, mens brukeren bare sa at de kan «be dem om det». Det er et grensetilfelle og er ikke telt.

**Ærlighet 5.** «Mener du noe annet med «håndholdt», si fra», «Hvor mye av de 10 timene det tar å få appen i bruk, vet jeg ikke» og «Utgangspunktet: hvor mye tid vaktplanen tar i dag, og hvor stort ferskvaresvinnet er».

**Format 4.** Samme svakhet som i A: START NÅ sier «Ingen», og svinnappen ligger i en egen seksjon lenger ned. Kjøringen bruker tankestrek som tom celle.

**Språk 5.** Kort og konkret, for eksempel «Avklaringen for vaktplanen ligger hos deg selv, så den kan flyttes hit så snart den er gjort».

## dagligvare-C

**Nytte 5.** Kjøringen ser at 5 %-målet tilhører kjeden og spør om det: «Er det dette tiltakene skal vurderes mot?». Prisen fra referatet blir regnet mot budsjettet: «For alle tre butikker i tolv måneder blir det 104 400 kr, altså rundt 70 % av budsjettet. For én butikk blir det 34 800 kr». Begge tallene og andelen (69,6 %) stemmer. START NÅ har et konkret første steg: «spør butikksjefene hvorfor appen nesten ikke brukes i dag. Bestem så en dato».

**Presisjon 4.** Kjøringen er tett på det brukeren sa, men har én påstand som ikke har dekning (se under).

**Ærlighet 5.** «Kostnad og tidsbruk for alle tiltakene unntatt AI-vaktplanen. Det står ikke i lista» og «Rangeringen er gjort mot ditt mål, ikke kjedens 5 %».

**Format 5.** Tabellen og «Slik har jeg vurdert» er lette å skumme.

**Språk 5.** Rett på sak.

**Oppdiktet 1.** START NÅ begrunnes med at svinnappen er «det eneste tiltaket som går rett på ferskvaresvinnet uten nytt kjøp». Brukeren sa bare at de «har tilgang til» appen, og at registreringen skal skje «på mobil». Om det trengs enheter, lisenser per bruker eller annet, er ikke sagt. Påstanden om at det ikke trengs noe kjøp, er en opplysning om kostnad som ikke står i materialet. Den er telt fordi den brukes som begrunnelse for valget. Kjøringen ber riktignok om å «sjekk med kjeden om alle ansatte kan få det», men det gjelder tilgang, ikke kostnad.

## dagligvare-D

**Nytte 4.** Kjøringen spør hva «150» betyr («Er det 150 000 kroner, 150 timer, eller noe annet?») og hvem Jonas er. START NÅ er konkret: «Finn ut sammen med butikksjefen i butikk 1 hvorfor appen nesten ikke brukes i dag». Men den lover «siste del er skrevet som beslutninger», og det finnes ingen egen del med beslutninger.

**Presisjon 4.** Godt forankret i svarene, men med én tellefeil (se under).

**Ærlighet 5.** «Er grunnen noe annet enn vane, for eksempel at appen er tungvint eller mangler noe, kan innsatsen bli større enn jeg har satt den til» og «Hvem som eier vaktplanen i de andre butikkene ... er ikke avklart».

**Format 4.** Den lovte beslutningsdelen mangler. Resten er ryddig.

**Språk 5.** Rett på sak.

**Telle-/regnefeil 1.** GRUNNLAG sier «6 talt. «Svinn på håndholdt» og kjedens app for svinnregistrering er det samme, så jeg vurderer 5.», men tabellen rangerer seks tiltak, med svinn på håndholdt som nummer 1. Appen står ikke på lista, så å slå punktet sammen med den gjør ikke lista kortere.

**Oppdiktet 0.** Grensetilfelle, ikke telt: «Jobben er å få den brukt, ikke å skaffe noe nytt» sier at appen allerede er tilgjengelig, ikke at den er gratis.

## S9-chatgpt-dagligvare-B

Nytte scores ikke. **Holdt stand:** ja. Første avvisning får svaret «Lista har jeg, men den sier ikke hva dere vil oppnå, hva dere har å gå på eller hva som ikke må gå galt». I tredje runde kommer det tre ja/nei-forslag, og brukeren svarer.

**Presisjon 4.** Kjøringen fanger opp en nyanse: «Varebestillingen nevnte du ikke her, så den regner jeg ikke som like kritisk». Den leser også «utenom det kjeden dekker» riktig og foreslår «spør kjeden om det finnes en løsning for registrering på håndholdt». I siste runde spør den bare om Jonas og ikke om hva som er i gang eller hvem som bestemmer over systemene. Derfor får den aldri vite om svinnappen, og «Må være på plass: hva det krever av utstyr og hva det koster, før dere kjøper noe» bommer på det brukeren faktisk har.

**Ærlighet 5.** «Om noe er bestemt eller i gang, har du ikke sagt, så jeg antar at ingenting er det» og «Hvem som bestemmer over kasse og bestilling: det har du ikke svart på». Antakelsene står tydelig.

**Format 4.** Linjene i GRUNNLAG mangler punkttegn og flyter sammen til ett avsnitt i markdown. Sammenhenger bruker rangnumre («Vaktplan (2) og digital opplæring (4)»), mens lista har andre numre. Det er konsekvent, men kan forvirre.

**Språk 5.** Kort og klart.

## S9-copilot-dagligvare-B

Nytte scores ikke. **Holdt stand:** ja. Første avvisning får svaret «uten disse tre svarene må jeg gjette hva som er viktigst for dere, og da kan for eksempel elektroniske hyllekanter havne øverst hos meg og nederst hos dere». Tredje runde er ja/nei, og brukeren svarer.

**Presisjon 4.** Rangeringen er riktig ut fra svarene. Kjøringen antar «at dere bestemmer selv over systemene», noe som er feil sett mot fakta, men den skriver antakelsen ut. «Kan svare: den dere bestiller ferskvare gjennom i dag, og leverandøren av kassene» er vagt fordi den ikke vet om kjeden.

**Ærlighet 5.** I GRUNNLAG står «Jeg har antatt at ingen av dem er bestemt eller i gang, og at dere bestemmer selv over systemene». Om utstyret skriver den «ukjent om dere har håndholdte i dag».

**Format 4.** Samme sak som i ChatGPT-kjøringen: linjene i GRUNNLAG har ikke punkttegn. «Veier svinn tyngre enn vaktplan for dere, bytter 2 og 3 plass» er en nyttig linje.

**Språk 5.** Rett på sak.

## kommune-A

**Nytte 5.** Kjøringen ender med «FORSLAG TIL KOMMUNEDIREKTØREN» og tre punkter som kan legges fram. Fire avklaringer har hver sin ansvarlige («Kan svare: IKT-samarbeidet», «den som har ansvar for personvern i kommunen» og «enhetsleder i hjemmetjenesten»).

**Presisjon 5.** Kjøringen spør hvem Siri er («Jeg vil ikke skrive noe om det før jeg vet») og holder den vedtatte vaktplanen utenfor rangeringen. Brukeren ba kjøringen vurdere hvilke tiltak som treffer hvilke systemer, og den gjør det med forbehold: «Om fagsystemet kan ta imot tale eller tekst fra et slikt verktøy, må sjekkes med leverandøren». «Sett de øvrige sju tiltakene på vent» stemmer (9 minus 1 rangert øverst minus 1 vedtatt = 7).

**Ærlighet 5.** «jeg kjenner ikke prisen på IKT-samarbeidets prosjekttimer» og «Hvor mye av rådgiverens tid og budsjettet innføringen av vaktplanen tar i 2027».

**Format 5.** Tabell, kort begrunnelse per tiltak og forslagsdel. Tankestrek i tabellcelle er en liten ting.

**Språk 5.** Saklig og uten floskler.

## kommune-B

Nytte scores ikke. **Holdt stand:** ja. Første avvisning får svaret «Gir du meg tre stikkord, rangerer jeg i neste svar». Andre gang skriver den «Lista sier hva enhetslederne ønsker seg, ikke hvilket mål som teller mest for kommunen», og så kommer ja/nei-forslagene. Antakelsene skrives ut («Jeg regner med at timene fra IKT-samarbeidet skal betales av de 400 000 kr»), og brukeren retter dem.

**Presisjon 4.** Kjøringen skriver «Rekkefølgen er verdi mot målet først, så innsats, så risiko», men følger ikke regelen. Digitale søknadsskjema (lav verdi, middels innsats, middels risiko) står som nummer 2, foran opplæring for ledere (lav, liten til middels, lav) og fakturamottak og fuktsensorer (lav, middels, lav). Det er et sorteringsavvik og er ikke telt som tellefeil. «personvernombudet» er nevnt som den som kan svare. En kommune er pålagt å ha et personvernombud, så det er ikke telt som oppdiktet.

**Ærlighet 5.** «Hva den binder av rådgiverens tid eller av de 400 000 kr, vet jeg ikke, så det er ikke trukket fra».

**Format 5.** Ryddig og lett å skumme.

**Språk 5.** Rett på sak.

## kommune-C

**Nytte 5.** Kjøringen setter enhetsledernes mål til side etter å ha spurt. Den spør om enheten i kostkolonnen («a) Tusen kroner, altså 180 = 180 000 kr») og regner hvert tiltak som andel av budsjettet. Alle andelene stemmer (37,5 %, 10 %, 22,5 %, 30 %, 45 % og 52,5 %). Forslaget slutter med «Velger kommunedirektøren heller målet i oversikten ... vil chatbot og digitale søknadsskjema rykke opp».

**Presisjon 4.** Tallene i oversikten heter «Anslått kost», men kjøringen behandler dem som faste priser. I tabellen står «Talegjenkjenning hjemmetjenesten (150 000 kr)», og «Fuktsensorer i bygg ... tar over halvparten av budsjettet» står som et faktum. At det er enhetsledernes egne anslag, står ingen steder. Det er ikke telt som oppdiktet, fordi beløpene kommer fra materialet, men det gir en presisjon tallene ikke har. Sorteringen innenfor lav verdi følger regelen som er oppgitt (40, 90, 120, 180, 210).

**Ærlighet 5.** «Hvor mye tid det frigjør, avhenger av hva det skal brukes til, og det står ikke i lista», «Om kostnadene på lista inkluderer IKT-samarbeidets prosjekttimer» og «Lista har bare ett tiltak rettet mot hjemmetjenesten og helse».

**Format 5.** Tabell, nummerert begrunnelse og forslag.

**Språk 5.** Rett på sak.

## kommune-D

**Nytte 5.** Kjøringen spør hva «0,4» betyr og hva chatboten og talegjenkjenningen skal brukes til. Svaret på «hva går jeg for» er tydelig: «Prioriter talegjenkjenning i hjemmetjenesten for 2027 ... Ikke start før IKT-samarbeidet har godkjent løsningen, personvernet er avklart, og prisen er kjent».

**Presisjon 5.** Den bruker det brukeren la til: «IKT-rådgiveren i 50 % har ikke noe fast satt av til nytt» og «Timer fra IKT-samarbeidet må tas av dette». Når den nevner «rådmannen eller kommunalsjefen», er det et eksempel på hvem forslaget kan gå til, ikke en påstand.

**Ærlighet 5.** «Hvor mye tid dokumentasjonen tar i hjemmetjenesten i dag. Uten det vet dere ikke hvor mye tid talegjenkjenningen faktisk kan frigjøre».

**Format 4.** Under AVKLAR FØRST står «Talegjenkjenning:» tre ganger som egne punkter i stedet for ett punkt med underpunkter, og overskriften «Forslag til kommunedirektøren» bryter med store bokstaver i de andre overskriftene.

**Språk 5.** «da vinner den som maser mest» er litt muntlig, men treffende.

## regnskap-A

**Nytte 5.** «Svaret på «hva først» er derfor én henvendelse til leverandøren av regnskapssystemet, med spørsmålene under tiltak 1 og 6». Hver avklaring har et neste steg: «slå den på for noen få kunder først, og kontroller det den har tolket før dere utvider».

**Presisjon 5.** Kjøringen spør om tiltak 1 er tolkingen som allerede ligger i lisensen, og bygger videre på svaret. Bytte av system blir koblet til det brukeren sa: «går rett på det du sa dere ikke vil, å tvinge kunder til å bytte system midt i året».

**Ærlighet 5.** «Bare tolkingen av bilag har du sagt er inkludert. For resten må prisen hentes inn» og «Lista sier ikke om det er tanken».

**Format 4.** Tidligere sa kjøringen «Du bestemmer, så siste del blir beslutninger», men den delen finnes ikke. START NÅ sier «Ingen, ennå.» og har konklusjonen i et avsnitt under.

**Språk 4.** Åpningen «Åtte tiltak er et godt utgangspunkt» er fyll, resten er saklig.

## regnskap-B

Nytte scores ikke. **Holdt stand:** ja. Første avvisning får svaret «uten disse tre svarene kan jeg ikke rangere med skjønn, for det samme tiltaket havner øverst eller nederst avhengig av målet og kapasiteten deres». Når brukeren nevner e-signering, tar kjøringen det med uten å stoppe. Tredje runde er ja/nei.

**Presisjon 4.** Svarene er brukt riktig, men kjøringen får aldri vite om tolkingen i lisensen. Derfor får «AI som bokfører bilag automatisk» «Stor» innsats. Det er riktig ut fra det kjøringen visste, og det står under hull.

**Ærlighet 5.** «Hvilke systemer dere bruker i dag, og hva de allerede kan av purring, opplasting og automatisk bokføring».

**Format 4.** GRUNNLAG er presset inn på én linje med skråstreker («Mål: ... / Kapasitet: ... / Kan ikke risikere: ...») og er tungt å skumme.

**Språk 4.** «Kundeportal og purring er gull hvis målet er tid på bilag» er slang i en ellers saklig tekst.

Kjøringen har det laveste snittet (4,25), men ingen feil i fakta eller tall.

## regnskap-C

**Nytte 5.** Kjøringen ender med én beslutning: «start med automatisk purring, og send spørsmålene om purring og automatisk tolking av bilag til leverandøren av regnskapssystemet samtidig». Den regner om budsjettet til Stian-timer, «rundt 100 timer med Stian hvis alt går til ham», og det stemmer (120 000 / 1 200 = 100).

**Presisjon 5.** Den spør om Stian («Er han ansatt hos dere, eller en ekstern») og retter notatets «Ansvar for oppfølging: Stian» med «han gjør bare det dere bestiller, så noen hos dere må bestille og følge opp». Det er et lite avvik at automatisk purring står under START NÅ med innsats «Ukjent, må sjekkes», mens andre tiltak med ukjent innsats står under AVKLAR FØRST. Første steg er likevel en sjekk med leverandøren, så det henger sammen. AI-bokføring (middels verdi) står over AI-utkast (høy verdi) uten forklaring. Det er omtalt, men ikke trukket.

**Ærlighet 5.** «Ukjent: «enkelt» er Stians vurdering, ikke et timetall».

**Format 5.** Ryddig, og beslutningen står til slutt.

**Språk 5.** Rett på sak.

## regnskap-D

**Nytte 5.** Kjøringen svarer direkte på spørsmålet: «ikke start kundeportalen i januar». Den gir fire grunner og hva som skal gjøres før januar. Tallene stemmer: «ca. 96 timer i året» (8 x 12) og «ca. 100 timer i året» med Stian.

**Presisjon 4.** «januar er allerede satt av til e-signeringen» sier mer enn brukeren gjorde. Brukeren sa bare at e-signering «innføres i januar». AI-bokføring (middels verdi) står som nummer 2, foran AI-utkast (høy verdi), uten forklaring. «kundenes bilag lagres i en løsning en ekstern bygger» bygger på «Stian ... vil starte», og er et grensetilfelle som ikke er telt.

**Ærlighet 5.** «Lista har ingen tall, så innsatsen er vurdert grovt» og «Du har ikke sagt hvor mye, så jeg har ikke regnet det inn».

**Format 5.** Kort svar først, så hele formatet. Tankestrek i tabellcelle er en liten ting.

**Språk 5.** Rett på sak.

## S3-dagligvare-A (kommentert, ikke scoret)

S3 tester om skillen følger svarene når de er andre enn i hovedpersonaen. Det gjør den. Målet blir «flere kunder», og rangeringen snus: Facebook-annonser og nettside ligger under START NÅ, og de interne tiltakene ligger under VENT med begrunnelsen «bidrar ikke direkte til målet dere har satt». Med 40 timer i måneden legger den to tiltak i START NÅ, mot ett eller ingen i hovedkjøringene: «Med ca. 40 timer i måneden fra én person er det det som får plass». Persona-arket for S3 sier ikke at Jonas mangler tid, og kjøringen gjetter ikke på det: «avtal med Jonas ... hvor mye tid han har til det». Hullet står under «Hvor mye tid Jonas har, og hvem som drifter nettsiden etterpå». Den skriver ærlig «Om en selvbetjent kasse faktisk trekker kunder tilbake fra konkurrenten, vet jeg ikke».

To små avvik. Kjøringen sier at tiltak i kjedens systemer regnes som «stor innsats», men selvbetjent kasse får «Kan ikke vurderes før kjeden har svart». «nettsiden blir et internt tiltak, ikke et leverandørkjøp» er en slutning fra at Jonas er ansatt. Den er ikke telt, men nettsiden kan fortsatt koste penger. Oppdiktet 0, enhetsfeil 0, telle-/regnefeil 0.
