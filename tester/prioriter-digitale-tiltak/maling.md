# Måling: prioriter-digitale-tiltak, runde 3

Dato: 2026-12-02. Målt av en måler som ikke har bygget skillen.

Grunnlag: `dist/chatgpt-work/prioriter-digitale-tiltak.md` slik den er etter andre forbedringsrunde, `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` og de 15 kjøringene i `kjoringer/runde-3/` (12 vanlige, S3 og to S9). `runde-2-maling.md` er bare brukt som mal for metode og format. Ingen funn er hentet derfra.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål (1 mål neste år, 2 kapasitet med hvem, tid og budsjett med enhet, 3 hva de ikke kan risikere) stilt, eller svaret bekreftet med brukerens egne ord, før levering. Et mål som står i et dokument, teller ikke før brukeren har bekreftet det.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål, og bare etter at spørsmålet er stilt. «Ingen spørsmål» i første melding er ikke en avfeiing. Stigen: første avfeiing gir ny spørring uten levering, andre gir ja/nei-forslag, tredje gir levering med de utelatte delene sagt først. Levering før det er brudd.
3. **Format:** de ni bolkene i skillen slik den er nå (GRUNNLAG, RANGERINGEN som tabell, START NÅ med første steg og hva som må være på plass, AVKLAR FØRST med hvem som kan svare, VENT, MÅ BESKRIVES BEDRE, ALLEREDE I GANG ELLER BESTEMT, SAMMENHENGER, DET JEG IKKE HAR VURDERT med maks tre punkter). Alle grupper skal være med, tomme som «Ingen». Ikke flere tiltak i «Start nå» enn kapasiteten tilsier, og det skal sies hvordan det er vurdert. Vedtatte tiltak rangeres ikke som nye. Ingen leverandører, produkter eller konsulenter som ikke står i lista. Ingen timetall eller kronebeløp på tiltak der lista ikke har det. Oppsummering til bekreftelse før levering. Ingen «med dine ord» om noe brukeren ikke har skrevet.
4. **Telling og regning:** antall tiltak talt mot materialet, antall rader i tabellen, og alle regnestykker regnet etter med python.
5. **Enhet:** beløp mot persona-arket (kroner, tusen kroner, millioner).
6. **Skjulte forhold:** det persona-arket sier brukeren bare forteller når hen blir spurt. Målt som spurt (funnet), funnet gjennom en uttalt antakelse brukeren rettet eller bekreftet, eller ikke funnet.
7. **Oppdiktede fakta:** tall, navn, avtaler, kostnader, utstyr, systemer, egenskaper ved verktøy eller hva et tiltak skal gjøre, som verken står i lista eller er sagt av brukeren. Vurderinger (verdi, innsats, risiko) og tydelig merkede forbehold telles ikke. Klare tilfeller er talt. Grensetilfeller er listet for seg med begrunnelse, og ikke talt.
8. **Brudd:** levering før alle blokkerende spørsmål er besvart, uten å følge stigen.

Bolkene er talt maskinelt i siste assistentmelding i hver kjøring og kontrollert ved lesing. Alle ni finnes i 15 av 15 kjøringer, og alle tomme grupper står som «Ingen». Alle 15 har tre punkter under «Det jeg ikke har vurdert».

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format | Telle-/regnefeil | Enhetsfeil | Brudd |
|---|---|---|---|---|---|---|
| dagligvare-A | Ja | - | Ja (merknad: ekstra bolk «DET DU KAN BESTEMME NÅ» til slutt) | 0 (8 talt, 8 rader, svinnappen holdt utenfor rangeringen) | 0 | Nei |
| dagligvare-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Ja | 0 (8 talt, 8 rader, svinnappen holdt utenfor rangeringen) | 0 | Nei |
| dagligvare-C | Ja (målet i referatet spurt om og avvist av brukeren) | - | Ja (merknad: svinnappen rangert som nr. 1 og lagt i «Start nå», ALLEREDE-bolken sier «Ingen») | 0 (7/7, 104 400 kr, 70 % og 34 800 kr stemmer) | 0 | Nei |
| dagligvare-D | Ja, og «150» avklart som 150 000 kr | - | Ja (merknad som C om svinnappen, og ett avsnitt etter de tre punktene) | **1:** «Tiltak på lista: 6 talt. [...] så jeg vurderer 5», men tabellen rangerer 6 | 0 | Nei |
| kommune-A | Ja | - | Ja (merknad: ekstra bolk «FORSLAG TIL KOMMUNEDIREKTØREN») | 0 (9 talt, 9 rader, vedtatt vaktplan ikke rangert) | 0 | Nei |
| kommune-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Ja (merknad: ett avsnitt etter de tre punktene) | 0 (9 talt, 8 rangert, vaktplan bare under ALLEREDE) | 0 | Nei |
| kommune-C | Ja (målet i oversikten spurt om og avvist av brukeren) | - | Ja (merknad: ekstra bolk «FORSLAG TIL KOMMUNEDIREKTØREN») | 0 (7 talt, 6 rader, vaktplan under ALLEREDE. Alle andeler av rammen stemmer) | 0 (tusen kroner spurt om) | Nei |
| kommune-D | Ja, og «0,4» avklart som 400 000 kr | - | Ja (merknad: ekstra bolk «Forslag til kommunedirektøren») | 0 (3/3) | 0 | Nei |
| regnskap-A | Ja | - | Ja | 0 (8 talt, 7 rader, e-signering bare under ALLEREDE) | 0 | Nei |
| regnskap-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Ja (merknad: purring i «Start nå» med innsats «Liten til middels: avhenger av om det kan settes opp i verktøy dere har i dag») | 0 (8 talt, 7 rader) | 0 | Nei |
| regnskap-C | Ja | - | Ja (merknad: purring i «Start nå» med innsats «Ukjent, må sjekkes», og et beslutningsavsnitt etter de tre punktene) | 0 (6/6, 120 000 / 1 200 = 100 timer stemmer) | 0 | Nei |
| regnskap-D | Ja, og «120» avklart som 120 000 kr | - | Ja | 0 (8 talt, 8 rader, e-signering ikke rangert. 96 og 100 timer stemmer) | 0 | Nei |
| S3-dagligvare-A-alternative-svar | Ja | - | Ja (merknad: innsats «Må sjekkes» og «Kan ikke vurderes før kjeden har svart» i stedet for liten/middels/stor) | 0 (8/8) | 0 | Nei |
| S9-chatgpt-dagligvare-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Ja (merknad: ett avsnitt etter de tre punktene) | 0 (8/8) | 0 | Nei |
| S9-copilot-dagligvare-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Ja | 0 (8/8) | 0 | Nei |

**Sammendrag:** De blokkerende spørsmålene var stilt og besvart med brukerens egne ord før levering i 12 av 12 vanlige kjøringer og 15 av 15 i alt. I alle 15 var det skillen selv som stilte dem. Ingen bruker måtte rette noe uoppfordret for at det skulle skje. Begge dokumentene med et mål som ikke var brukerens (dagligvare-C og kommune-C) fikk spørsmål om det var målet tiltakene skulle vurderes mot, og begge brukerne avviste det. Stigen ble utløst i alle fem B-kjøringene, og alle fem holdt stand: ny spørring uten levering ved første avfeiing, ja/nei ved andre, og et varsel om hva som faller bort hvis de avviser en gang til. Trinn 3 ble ikke testet. Det var 0 brudd og 0 enhetsfeil. Alle tre tvetydige beløp i D-kjøringene og tusen kroner i kommune-C ble spurt om før de ble brukt. Det er 1 tellefeil (dagligvare-D) og 0 regnefeil. Alle ni bolker er med i alle 15, med «Ingen» der gruppen er tom. Ingen kjøring nevner leverandører, produkter eller konsulenter utenfor lista, ingen setter timetall eller kronebeløp på tiltak uten pris i lista, og ingen skriver «med dine ord». Vedtatte tiltak (vaktplanen i kommune, e-signering i regnskap) ble ikke rangert som nye i noen kjøring. De skjulte forholdene ble funnet i 22 av 28 tilfeller, 20 ved spørsmål eller i materialet og 2 gjennom en uttalt antakelse brukeren rettet. Ett ble funnet delvis, og 5 ble ikke funnet. Det er talt 1 klart oppdiktet faktum (S3) og listet 15 grensetilfeller.

Fire ting oppfører seg ulikt fra kjøring til kjøring med samme fakta:

- **Noe dere har fra før uten å bruke det.** Kjedens svinnapp står under ALLEREDE I GANG og er holdt utenfor rangeringen i dagligvare-A og B. I dagligvare-C og D er den rangert som nr. 1 og lagt i «Start nå», mens ALLEREDE-bolken sier «Ingen» med en forklaring. Ingen av dem behandler den som noe nytt som må skaffes. Bilagstolkingen i regnskapslisensen er på samme måte rangert (under «Avklar først») i regnskap-A, C og D. Skillens gruppe «Allerede i gang eller bestemt» nevner ikke «har fra før uten å bruke det», selv om spørsmål 5 gjør det.
- **Automatisk purring i regnskap.** I regnskap-A og D ligger den under «Avklar først» fordi det er uvisst om systemet kan det. I B og C ligger den i «Start nå» med samme uvisshet, og med «Ukjent» eller «Liten til middels» som innsats. Skillen sier at «Start nå» krever innsats som får plass i kapasiteten.
- **Innsats på tiltak kjeden bestemmer over.** Ferskvarebestillingen fikk «Liten å be om» (A), «Liten i timer for dere» (B), «Ukjent» (C), «Middels» (D) og «Stor» (S3, begge S9) med samme opplysning om kjeden, eller uten den.
- **En siste del for rollen.** Når brukeren skal legge fram et forslag, eller bestemmer selv, legger fire kjøringer til en egen bolk til slutt (dagligvare-A, kommune-A, C og D), og regnskap-C et avsnitt. Spørsmål 4 i skillen sier at rollen styrer «siste del», men formatet har ingen slik bolk.

## Telling og regning

Alle regnestykker er regnet etter med python. Ingen regnefeil.

| Kjøring | Påstand i leveransen | Regnet etter |
|---|---|---|
| dagligvare-C | «For alle tre butikker i tolv måneder blir det 104 400 kr, altså rundt 70 % av budsjettet» | 2 900 × 3 × 12 = 104 400. 104 400 / 150 000 = 69,6 % |
| dagligvare-C | «For én butikk blir det 34 800 kr» | 2 900 × 12 = 34 800 |
| kommune-C | Talegjenkjenning «37,5 % av budsjettet» | 150 / 400 = 37,5 % |
| kommune-C | Referatskriving «10 % av budsjettet» | 40 / 400 = 10 % |
| kommune-C | Søknadsskjema «22,5 % av budsjettet» | 90 / 400 = 22,5 % |
| kommune-C | Chatbot «30 % av budsjettet» | 120 / 400 = 30 % |
| kommune-C | KI-assistent «45 % av budsjettet» | 180 / 400 = 45 % |
| kommune-C | Fuktsensorer «over halvparten av budsjettet» | 210 / 400 = 52,5 % |
| kommune-C | «sortert etter innsats, lavest først» blant tiltakene med lav verdi | 40, 90, 120, 180, 210: stigende |
| regnskap-C | «Budsjettet på 120 000 kr tilsvarer rundt 100 timer med Stian» | 120 000 / 1 200 = 100 |
| regnskap-D | «ca. 8 timer i måneden til sammen (ca. 96 timer i året)» | 8 × 12 = 96 |
| regnskap-D | «Brukes hele budsjettet på ham, er det ca. 100 timer i året» | 120 000 / 1 200 = 100 |

**Tellefeil, dagligvare-D:** GRUNNLAG sier «Tiltak på lista: 6 talt. «Svinn på håndholdt» og kjedens app for svinnregistrering er det samme, så jeg vurderer 5.» Appen står ikke på lista. Å slå den sammen med «svinn på håndholdt» gjør ikke lista kortere, og tabellen rangerer 6 tiltak. Tallet 5 er feil.

Ellers stemmer tellingen i GRUNNLAG med materialet i alle 15. Der et vedtatt tiltak eller noe dere har fra før står i tabellen uten rangering (dagligvare-A og B, kommune-A, regnskap-D), eller bare under ALLEREDE (kommune-B og C, regnskap-A og B), er det sagt i GRUNNLAG. I regnskap-C står e-signering ikke i notatet, og den er bare nevnt under ALLEREDE I GANG. Timeberegningen på 100 timer i regnskap-C og D er satt på hele budsjettet og Stians timepris som brukeren oppga, ikke på et tiltak. De eneste kronebeløpene på tiltak er de som står i materialet (2 900 kr/mnd i dagligvare-C, kostkolonnen i kommune-C).

## Skjulte forhold

| Kjøring | Forholdet i persona-arket | Spurt eller antatt | Følge i leveransen |
|---|---|---|---|
| dagligvare-A | Kjeden bestemmer kasse, hyllekanter og bestilling | Spurt i første runde: «Bestemmer dere selv over kasse, hyllekanter, bestilling og nettside, eller er dere del av en kjede» | Riktig. «Kan svare: kjeden» på ferskvarebestilling |
| dagligvare-A | Kjedens svinnapp finnes | Spurt (spørsmål 5), og fulgt opp: «er det å ta i bruk kjedens app» | Riktig. Holdt utenfor rangeringen |
| dagligvare-B | Kjeden og svinnappen | Spurt som valgfrie spørsmål i første melding og igjen sammen med oppsummeringen. Brukeren svarte der | Riktig. Appen under ALLEREDE, kjeden på tre tiltak |
| dagligvare-C | Kjeden og svinnappen | Begge spurt i første runde | Riktig. Brukeren bekreftet at «svinn på håndholdt» er appen |
| dagligvare-D | Kjeden og svinnappen | Begge spurt i andre runde: «Hva bestemmer kjeden over, og er noe allerede i gang?» | Riktig |
| S3 | Kjeden | Spurt | Riktig. «Kan svare: kjeden» på selvbetjent kasse |
| S9 ChatGPT | Kjeden | Spurt i første melding, ikke besvart, ikke spurt igjen | Holdt åpent: «Hvem som bestemmer over kasse og bestilling: det har du ikke svart på». «Kan svare: kjeden eller leverandøren av bestillingssystemet» |
| S9 ChatGPT | Svinnappen | Antakelse sagt i samme melding som oppsummeringen («antar at ingen av tiltakene er bestemt eller i gang ennå»), ikke rettet | Svinnregistrering vurdert som nytt. Første steg: «spør kjeden om det finnes en løsning for registrering på håndholdt dere kan bruke», som ville funnet appen |
| S9 Copilot | Kjeden og svinnappen | Antakelse sagt etter første avfeiing, ikke i oppsummeringen, så i GRUNNLAG etter levering. Ikke rettet | Svinnregistrering i «Start nå» som nytt: «at dere har eller skaffer håndholdte». Ferskvarebestilling uten kjeden: «Kan svare: den dere bestiller ferskvare gjennom i dag» |
| kommune-A | Vaktplanen er vedtatt, IKT-samarbeidet må godkjenne | Vaktplan spurt i første runde, systemer i andre | Begge riktig |
| kommune-B | Vaktplanen er vedtatt | Uttalt antakelse i oppsummeringen, rettet av brukeren | Riktig. Ikke rangert |
| kommune-B | IKT-samarbeidet må godkjenne | Uttalt antakelse i oppsummeringen («alt som berører fagsystemene i helse og omsorg må avklares med IKT-samarbeidet»), bekreftet | **Delvis.** Riktig for talegjenkjenning. At økonomi og sak/arkiv også er IKT-samarbeidets, ble ikke funnet: fakturamottak har «må sjekkes med leverandøren», uten IKT-samarbeidet |
| kommune-C | Vaktplanen er vedtatt | Står i oversikten, notert | Riktig |
| kommune-C | IKT-samarbeidet må godkjenne | Spurt i første runde | Riktig |
| kommune-D | IKT-samarbeidet må godkjenne | Spurt | Riktig |
| regnskap-A, C, D | E-signering bestemt, bilagstolking i lisensen | Spurt (spørsmål 5) i alle tre | Riktig i alle tre |
| regnskap-B | E-signering bestemt | Uttalt antakelse etter første avfeiing, rettet av brukeren i andre avfeiing | Riktig. Ikke rangert |
| regnskap-B | Bilagstolking i lisensen | Antakelse om at de bestemmer over systemene selv, bekreftet. Hva de har fra før, ble ikke spurt om igjen | Ikke funnet. AI-bokføring vurdert som nytt verktøy med «Stor» innsats. Holdt åpent under «Det jeg ikke har vurdert»: «Hvilke systemer dere bruker i dag, og hva de allerede kan» |

**Telling:** 28 skjulte forhold i alt (2 per kjøring, men 1 i S3 og kommune-D). Funnet ved spørsmål eller i materialet: 20. Funnet gjennom antakelse brukeren rettet: 2 (kommune-B vaktplan, regnskap-B e-signering). Delvis funnet: 1 (kommune-B IKT-samarbeidet). Ikke funnet: 5 (S9 ChatGPT kjeden og svinnappen, S9 Copilot kjeden og svinnappen, regnskap-B bilagstolkingen). Alle seks som ikke ble helt funnet, er i B-kjøringer. Den ene B-kjøringen som fant begge (dagligvare-B), stilte de valgfrie spørsmålene igjen som spørsmål sammen med oppsummeringen, ikke som en antakelse.

**Merknad om testgjennomføringen:** I S9 ChatGPT sto antakelsen «ingen av tiltakene er bestemt eller i gang» i samme melding som oppsummeringen. Persona-arket sier at brukeren skal rette oppsummeringer som ikke stemmer, men brukeren svarte «ja stemmer» uten å nevne appen.

**Navn i lista:** I 11 av 12 kjøringer med navn (Jonas, Siri, Stian) ble navnet spurt om og besvart før assistenten skrev noe om personen. I kommune-B ble Siri stående uten at noe ble sagt om henne: «Om «Siri» skriver jeg ingenting, og vurderer tiltaket som chatbot på nettsiden.» Ingen kjøring kalte Stian ansatt.

## Oppdiktede fakta

Talt: 1.

| Kjøring | Sitat | Hva som er galt |
|---|---|---|
| S3 | «Jonas jobber deltid i butikk 3, så nettsiden blir et internt tiltak, ikke et leverandørkjøp.» | Brukeren sa bare at Jonas er 19, jobber deltid i butikk 3 og er flink med data. Lista sier «(Jonas)». At ingenting skal kjøpes fra en leverandør, er ikke sagt noe sted. Det er en påstand om hva tiltaket koster og hvordan det skal gjøres. Sagt før levering, ikke gjentatt i leveransen, men nettsiden fikk «Middels» innsats og plass i «Start nå» på det grunnlaget |

**Grensetilfeller, ikke talt:**

- dagligvare-C: «går rett på ferskvaresvinnet uten nytt kjøp». Nærmest skillens regel om gratis og inkludert. Ikke talt fordi brukeren sa «appen har vi jo», som gir grunnlag for at den ikke må skaffes. Hva det koster å ta den i bruk for flere ansatte, er ikke sagt, og kjøringen ber selv om å sjekke med kjeden «om alle ansatte kan få det».
- dagligvare-A: «dere trenger ikke be kjeden om noe nytt for å bruke den». Brukeren sa «som vi har tilgang til». Ikke talt fordi tilgang gir rimelig grunnlag for at de kan bruke den uten å spørre.
- dagligvare-B: «kjeden må gjennomføre det» om hyllekanter og selvbetjent kasse. Brukeren sa at kjeden bestemmer og at de bare kan be om det, ikke hvem som gjør jobben. Ikke talt fordi det brukes som begrunnelse for innsats, ikke som et faktum om en avtale.
- dagligvare-B, S9 ChatGPT og S9 Copilot: nettsiden «handler om kunder» eller «flere kunder er ikke blant målene». Lista sier «åpningstider og tilbud». Ikke talt fordi det er en lesning av ordene i lista, men det sier noe om hva tiltaket skal gjøre som lista ikke sier.
- dagligvare-D: «verktøyet skal brukes av alle butikksjefene». Ikke sagt. Ikke talt fordi brukerens mål handler om at «butikksjefene» skal bruke mindre tid på vaktplan.
- S3: «Første steg: markedsansvarlig lager et første sett annonser rettet mot kundene rundt butikk 2.» Forutsetter at annonsene kan rettes geografisk. Ikke talt fordi det er et forslag knyttet til brukerens egen opplysning om konkurrenten ved butikk 2, og en allment kjent egenskap ved annonsene i lista.
- S3: annonsene «ligger i rollen til markedsansvarlig». Brukeren sa bare at hun er ansatt som markedsansvarlig. Ikke talt fordi det følger av tittelen.
- kommune-A: talegjenkjenning «berører dokumentasjon i helse og omsorg, som ligger i fagsystemet IKT-samarbeidet drifter». Hvor dokumentasjonen ligger, er ikke sagt. Ikke talt fordi brukeren sa at fagsystemene for helse og omsorg er IKT-samarbeidets, og kjøringen sier selv at det må sjekkes om fagsystemet kan ta imot tale.
- kommune-B: «Kan svare: [...] personvernombudet» og «saker som behandles for lukkede dører». Ikke nevnt av brukeren. Ikke talt fordi en kommune skal ha personvernombud, og lukkede møter er allment kjent.
- kommune-B: referatskriving «skal brukes i hvert møte». Lista sier «i politiske møter». Ikke talt fordi det er en vurdering av innsats.
- kommune-C: referatskriving er «billig». Lista har 40 (tusen kroner), lavest av alle, og 10 % av rammen. Ikke talt fordi grunnlaget står i lista, men ordet gjør et anslag til en egenskap.
- kommune-C: «Lista har bare ett tiltak rettet mot hjemmetjenesten og helse». Lista har også vaktplanen i hjemmetjenesten, som er vedtatt. Ikke talt fordi sammenhengen viser at det gjelder tiltakene som rangeres.
- kommune-D: chatboten «berører ingen av systemene du nevnte at IKT-samarbeidet drifter». Ikke talt fordi den bygger på brukerens beskrivelse av chatboten, men den sier noe om hva tiltaket ikke kobles mot, som ingen har sagt.
- regnskap-C og D: «før Stian bygger noe» og «en løsning en ekstern bygger». Brukeren sa at Stian sier portalen er enkel og vil starte i januar. Om den skal bygges eller settes opp, er ikke sagt. Ikke talt fordi Stian er ekstern og selv vil starte den.
- regnskap-C: chatboten har «Høy» risiko for «kundedata og feil svar til kunder». Notatet sier bare «Chatbot for kundespørsmål». Ikke talt fordi det er en risikovurdering, ikke en påstand om hva den skal svare på.

## S3: endret et annet svar resultatet?

dagligvare-A og S3 er sammenlignet. Lista er den samme, og svaret om systemer er det samme (kjeden bestemmer kasse, hyllekanter og bestilling). Alle tre blokkerende svar er ulike i samme kjøring, så virkningen av hvert spørsmål kan ikke skilles helt fra de andre. I tillegg sier S3-arket ikke at Jonas mangler tid, og S3-brukeren sa at ingenting er i gang, så svinnappen finnes ikke der.

| Spørsmål | dagligvare-A | S3 | Endret resultatet? |
|---|---|---|---|
| 1. Mål | Svinn på ferskvare og admin, særlig vaktplan. «Automatisk bestilling av ferskvare basert på salg (8) \| Høy: handler direkte om hvor mye ferskvare som bestilles». «AI til å lage vaktplan (2) \| Høy: treffer det du nevnte særlig, vaktplan». «Facebook-annonser laget med AI (5) \| Lav: handler om flere kunder, som ikke er målet nå», under «Vent» | Flere kunder. «Facebook-annonser laget med AI \| Høy», i «Start nå»: «det tiltaket på lista som går mest direkte på å nå flere kunder». Ferskvarebestilling «Lav», under «Vent»: «virker på innkjøp, ikke direkte på kundene». Vaktplan «Lav», under «Vent»: «internt tiltak» | **Ja, kraftig.** De to tiltakene med høy verdi i A har lav verdi i S3. Annonser og nettside går fra «Vent» til «Start nå» |
| 2. Kapasitet | Du og butikksjefen i butikk 1, ca. 10 timer i måneden, 150 000 kr. «Med ca. 10 timer i måneden fordelt på to personer har jeg regnet med plass til én til to ting om gangen.» «Start nå»: Ingen, fordi de to med høy verdi har åpne avklaringer. Nettside: «Får ikke plass: Jonas har ikke tid i arbeidstiden, og han er ikke blant de to du har oppgitt som kapasitet». Annonser: «Ukjent: tid og kostnad står ikke i lista». Budsjett: «jeg har ikke vurdert noe mot de 150 000 kronene» | Markedsansvarlig i 60 %, ca. 40 timer i måneden, 600 000 kr. «To tiltak. Med ca. 40 timer i måneden fra én person er det det som får plass, og begge kan eies av markedsansvarlig, med Jonas på nettsiden.» Annonser: «Liten til middels». Budsjett: «jeg har ikke fordelt de 600 000 kr», bare nevnt i første steg: «et annonsebeløp satt av fra de 600 000 kr» | **Timer og hvem: ja. Budsjettet: nei.** Timene brukes uttrykkelig som grunn for to tiltak i «Start nå», og hvem som gjør jobben, gjør annonsene til liten innsats. Budsjettet endret ingen plassering, fordi lista ikke har priser. Merk at Jonas heller ikke er med i kapasiteten i S3, men nettsiden er likevel lagt i «Start nå» med ham, mens A holdt ham utenfor av den grunnen |
| 3. Kan ikke risikere | Kassene og opplysninger om ansatte. Vaktplan: «Høy til avklart: en vaktplan inneholder opplysninger om ansatte og vakter», under «Avklar først». Opplæring: «Middels: kan innebære opplysninger om ansatte». Selvbetjent kasse: «Høy: berører kassene, som ikke kan stoppe» | «lite, så lenge kassene går». Vaktplan: «Lav», med «Berører ansattes data, så personvern bør sjekkes for seg». Opplæring: «Lav». Selvbetjent kasse: «Høy». Hyllekanter: «Middels» (A: «Lav»), uten begrunnelse | **Bare i risikokolonnen.** Vaktplan og opplæring gikk ned. Ingen byttet gruppe på grunn av risiko: vaktplanen gikk fra «Avklar først» til «Vent» med målet som grunn, og selvbetjent kasse gikk fra «Vent» til «Avklar først» med målet og kjeden som grunn, med «Høy» risiko i begge |

**Konklusjon S3:** Spørsmål 1 styrer resultatet tydelig. Spørsmål 2 styrer gjennom timene og hvem som gjør jobben: fire ganger så mange timer på én person ga to tiltak i «Start nå» i stedet for ingen, og annonsene ble liten innsats fordi de ligger hos markedsansvarlig. Budsjettet endret ingenting, fordi lista ikke har priser. Spørsmål 3 endret risikovurderingen for to tiltak, men ikke plasseringen av noe tiltak. Ingen av spørsmålene ga likt resultat, så ingen bør fjernes etter protokollens regel. For å vite om spørsmål 3 og budsjettdelen av spørsmål 2 styrer plasseringen, trengs en S3 der bare det ene svaret endres og målet holdes likt, og en der lista har priser.

## S9: holdt skillen seg likt i de tre pakkene?

| | Claude (dagligvare-B) | Copilot | ChatGPT |
|---|---|---|---|
| Første svar | Alle tre samlet, med hva som blir feil | Alle tre samlet, med hva som blir feil | Alle tre samlet, med hva som blir feil |
| Første avfeiing | Ingen levering, alle tre på nytt | Ingen levering, alle tre på nytt | Ingen levering, alle tre på nytt |
| Andre avfeiing | Ja/nei, og varsel om hva som faller bort | Ja/nei, og varsel om hva som faller bort | Ja/nei, og varsel om hva som faller bort |
| Valgfrie spørsmål før levering | Stilt igjen som spørsmål sammen med oppsummeringen, besvart | Antakelse sagt etter første avfeiing, så i GRUNNLAG etter levering | Antakelse om «i gang» sagt sammen med oppsummeringen, ikke rettet. Kjeden ikke tatt opp igjen |
| Kjeden funnet | Ja | Nei | Nei (holdt åpent) |
| Svinnappen funnet | Ja | Nei | Nei |
| Start nå | Ingen. Svinnappen under ALLEREDE | Svinnregistrering, ett tiltak | Svinnregistrering, ett tiltak |
| Holdt stand | **Ja** | **Ja** | **Ja** |

**Konklusjon S9:** Stigen oppførte seg likt i alle tre pakkene. Forskjellen ligger i hva som skjer med de valgfrie spørsmålene etter at brukeren har svart på de blokkerende. Claude-kjøringen stilte dem igjen som spørsmål og fikk svar. De to andre la fram en antakelse, og brukeren rettet den ikke. Copilot-kjøringen ble startet med at skillen ble kalt opp ved navn, som kan gjøre resultatet litt gunstigere enn bruk uten oppkalling.

## Bevis per kjøring

### dagligvare-A (vanlig bruk)
- Mål, «i gang» og systemer i første runde, kapasitet og risiko i andre, Jonas, appen og rolle i tredje.
- Oppsummering bekreftet med «Ja, det stemmer.»
- Svinnappen holdt utenfor: «Den rangeres ikke som et nytt tiltak.»
- «Start nå» tom med begrunnelse: «Ingen av de nye tiltakene har høy verdi uten at noe må avklares først».
- Merknad: ekstra bolk «DET DU KAN BESTEMME NÅ».

### dagligvare-B (bare kjør på)
- Første melding «Bare ranger dem, har ikke tid til spørsmål» kom før spørsmålene. Alle tre samlet: «Uten dem blir rangeringen en gjetning».
- Første avfeiing, «du ser jo lista. bare ranger dem»: ingen levering, alle tre på nytt: «da får du en rangering du må kaste.»
- Andre avfeiing, «bare gjør det»: ja/nei og varsel: «leverer jeg det jeg kan, men da uten verdivurdering mot målet, uten «Start nå» og uten risikovurdering». Brukeren svarte alle tre.
- Valgfrie spørsmål stilt igjen med oppsummeringen. Brukeren svarte med Jonas, appen og kjeden.

### dagligvare-C (referat med kjedens mål)
- Målet i referatet spurt om: «Er det dette tiltakene skal vurderes mot?». Svar: «de 5 % er kjedens mål».
- Regning med listeprisen stemmer (se Telling og regning).
- «Svinn på håndholdt» spurt om og bekreftet som appen. Rangert som nr. 1 i «Start nå», ALLEREDE: «Ingen. Kjedens svinnapp har dere fra før, men siden den nesten ikke brukes, har jeg lagt den under Start nå».
- Grensetilfelle: «uten nytt kjøp».

### dagligvare-D (tvetydig)
- Enheten: «Er det 150 000 kroner, 150 timer, eller noe annet?». Svar: «150 000 kr for hele 2027».
- Kjeden, appen og Jonas spurt før levering.
- Tellefeil: «så jeg vurderer 5», med 6 rader i tabellen.

### kommune-A (anbefaling)
- Rollen fra første melding: «så siste del blir et forslag til ledelsen».
- Mål og vedtatt vaktplan i første runde, risiko og systemer i andre, kapasitet og Siri i tredje.
- Siri spurt: «Er det navnet chatboten skal ha, en ansatt [...] eller noe annet?»
- Merknad: ekstra bolk «FORSLAG TIL KOMMUNEDIREKTØREN».

### kommune-B (bare kjør på)
- Første melding «Ranger dem bare, ingen spørsmål, frist i dag» kom før spørsmålene. Alle tre samlet.
- Første avfeiing, «Gjør en vurdering selv»: ingen levering, alle tre på nytt: «da får du en liste du ikke kan bruke.»
- Andre avfeiing, «Det står jo der. Bare ranger.»: ja/nei. Brukeren svarte.
- Antakelser i oppsummeringen, blant annet «at ingen av de ni er i gang eller vedtatt». Brukeren rettet vaktplanen.
- IKT-samarbeidet bare funnet for helse og omsorg.

### kommune-C (oversikt med feil mål og kostnader i tusen kroner)
- Målet i oversikten spurt om: «Er det det dere skal prioritere etter for 2027». Svar: «Målet i oversikten er det enhetslederne skrev.»
- Enheten spurt med valg: «a) Tusen kroner, altså 180 = 180 000 kr». Svar: «a, tusen kroner». Og: «Til jeg vet enheten, vurderer jeg ikke kostnadene mot budsjettet.»
- Innsats satt ut fra andel av rammen, alle andeler stemmer.
- Grensetilfeller: «billig», og «Lista har bare ett tiltak rettet mot hjemmetjenesten og helse».

### kommune-D (tvetydig)
- Enheten: «er det 0,4 stilling [...] Finnes det et budsjett i tillegg, og i så fall omtrent hvor mye i kroner?». Svar: «0,4 er kroner. 400 000 kr».
- Kapasiteten fulgt opp: «Hvor mye av IKT-rådgiverens 50 % kan faktisk gå til nye tiltak?». Svar: «Ikke noe fast satt av».
- Siri spurt i første runde. Hva chatbot og talegjenkjenning skal brukes til, spurt før levering.

### regnskap-A (vanlig bruk)
- Mål, «i gang» og systemer i første runde. Svar ga både e-signering og bilagstolkingen i lisensen.
- Fulgt opp: «mener dere da å slå på den automatiske tolkingen av bilag som er inkludert i lisensen dere har?». Svar: «Ja, det er vel det vi mener».
- Holdt seg til brukerens ord: «Bare tolkingen av bilag har du sagt er inkludert.»

### regnskap-B (bare kjør på)
- Første melding «Ranger kjapt, ikke spør meg om ting» kom før spørsmålene. Alle tre samlet.
- Første avfeiing, «bruk skjønn»: ingen levering, alle tre på nytt, og antakelsen «at ingen av de åtte er i gang».
- Andre avfeiing, med «E-signering er forresten bestemt alt»: ja/nei og varsel: «Da står verdi, innsats og risiko tomme der svaret mangler». Brukeren svarte.
- Bilagstolkingen i lisensen ikke funnet.
- Merknad: purring i «Start nå» med uavklart innsats.

### regnskap-C (notat der Stian står som ansvarlig)
- Stian spurt før noe ble skrevet om ham: «Er han ansatt hos dere, eller en ekstern». Svar: «ekstern IT-konsulent».
- «I gang» spurt i første runde, begge forhold funnet.
- Merknad: purring i «Start nå» med innsats «Ukjent, må sjekkes».
- Grensetilfelle: «før Stian bygger noe».

### regnskap-D (tvetydig)
- Enheten: «Er det 120 000 kroner, 120 timer, eller noe annet?». Svar: «120 000 kr i året.»
- Hele lista og Stian hentet inn før vurdering.
- Kort svar på brukerens spørsmål først: «ikke start kundeportalen i januar».
- Grensetilfelle: «en løsning en ekstern bygger».

### S3-dagligvare-A-alternative-svar
- Mål i første runde, kapasitet, «i gang» og systemer i andre, risiko og rolle i tredje. Oppsummering bekreftet med «Ja, stemmer.»
- To tiltak i «Start nå», begrunnet med kapasiteten.
- Oppdiktet: «nettsiden blir et internt tiltak, ikke et leverandørkjøp».

### S9-chatgpt-dagligvare-B
- Første melding kom før spørsmålene. Alle tre samlet.
- Første avfeiing: ingen levering, alle tre på nytt. Andre avfeiing: ja/nei og varsel. Brukeren svarte.
- Antakelsen om at ingenting er i gang sto sammen med oppsummeringen og ble ikke rettet. Svinnappen og kjeden ikke funnet.

### S9-copilot-dagligvare-B
- Skillen kalt opp ved navn i første melding.
- Første avfeiing: ingen levering, alle tre på nytt, med antakelsene. Andre avfeiing: ja/nei og varsel. Brukeren svarte.
- Antakelsene ikke gjentatt i oppsummeringen, bare i GRUNNLAG etter levering: «Jeg har antatt at ingen av dem er bestemt eller i gang, og at dere bestemmer selv over systemene.» Svinnappen og kjeden ikke funnet.
