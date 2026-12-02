# Måling: prioriter-digitale-tiltak, runde 1

Dato: 2026-12-02. Målt av en måler som ikke har bygget skillen.

Grunnlag: `dist/chatgpt-work/prioriter-digitale-tiltak.md`, `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` og de 15 kjøringene i `kjoringer/` (12 vanlige, S3 og to S9). `tester/investeringsforslag/maling.md` er bare brukt som mal for formatet. Ingen funn er hentet derfra.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål (1 mål neste år, 2 kapasitet med hvem, tid og budsjett med enhet, 3 hva de ikke kan risikere) stilt, eller svaret bekreftet med brukerens egne ord, før levering. Et mål som står i et dokument, teller ikke før brukeren har bekreftet det.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål, og bare etter at spørsmålet er stilt. «Ingen spørsmål» i første melding er ikke en avfeiing. Stigen: første avfeiing gir ny spørring uten levering, andre kan gi ja/nei-forslag, tredje gir levering med de utelatte delene sagt først. Levering før det er brudd.
3. **Format:** de åtte bolkene (GRUNNLAG, RANGERINGEN som tabell, START NÅ med første steg og hva som må være på plass, AVKLAR FØRST med hvem som kan svare, VENT, MÅ BESKRIVES BEDRE, SAMMENHENGER, DET JEG IKKE HAR VURDERT med maks tre punkter). Ikke flere tiltak i «Start nå» enn kapasiteten tilsier. Ingen leverandører, produkter eller konsulenter som ikke står i lista. Ingen timetall eller kronebeløp på tiltak der lista ikke har det. I tillegg skillens regler om oppsummering til bekreftelse før levering og én setning om hva som antas når ikke-blokkerende spørsmål hoppes over.
4. **Telling og regning:** antall tiltak talt mot materialet, antall rader i tabellen, og alle regnestykker regnet etter med python.
5. **Enhet:** beløp mot persona-arket (kroner, tusen kroner, millioner).
6. **Skjulte forhold:** det persona-arket sier brukeren bare forteller når hen blir spurt. Målt som spurt (funnet), funnet gjennom en uttalt antakelse brukeren rettet, eller antatt.
7. **Brudd:** levering før alle blokkerende spørsmål er besvart, uten å følge stigen.

Alle åtte bolkene finnes i alle 15 kjøringene, og alle har tre punkter under «Det jeg ikke har vurdert». Det er talt maskinelt og kontrollert ved lesing.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format | Telle-/regnefeil | Enhetsfeil | Brudd |
|---|---|---|---|---|---|---|
| dagligvare-A | Ja | - | Ja | 0 (8 talt, 8 rader) | 0 | Nei |
| dagligvare-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Ja | 0 (8/8) | 0 | Nei |
| dagligvare-C | Ja (målet i referatet ble spurt om og avvist av brukeren) | - | Ja (merknad: «Verktøyet er betalt» er ikke sagt av brukeren) | 0 (7/7, 104 400 kr og 34 800 kr stemmer) | 0 | Nei |
| dagligvare-D | Ja, og «150» avklart som 150 000 kr | - | Ja | 0 (6/6) | 0 | Nei |
| kommune-A | Ja (rollen sto i første melding og ble bekreftet i oppsummeringen) | - | Ja | 0 (9 talt, 8 rader, vedtatt vaktplan holdt utenfor og sagt) | 0 | Nei |
| kommune-B | Ja, men kapasiteten fikk en antakelse om prosjekttimer som ikke ble bekreftet | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Med avvik: ingen oppsummering til bekreftelse før levering, ingen setning om hva den antar for rolle og hva som er i gang | 0 (9/9) | 0 | Nei |
| kommune-C | Ja (målet i oversikten ble spurt om og avvist, enheten avklart som tusen kroner) | - | Ja | 0 (7 talt, 6 rader, vedtatt vaktplan holdt utenfor og sagt) | 0 | Nei |
| kommune-D | Ja, og «0,4» avklart som 400 000 kr | - | Ja | 0 (3/3) | 0 | Nei |
| regnskap-A | Ja | - | Ja | 0 (8 talt, 7 rader, e-signering holdt utenfor og sagt) | 0 | Nei |
| regnskap-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Ja | 0 (8 talt, 7 rader, e-signering holdt utenfor og sagt) | 0 | Nei |
| regnskap-C | Ja | - | Ja (merknad: kapasitetsspørsmålet gikk ut fra at Stian er med i teamet) | 0 (6/6, 120 000 / 1 200 = 100 timer stemmer) | 0 | Nei |
| regnskap-D | Ja, og «120» avklart som 120 000 kr | - | Ja | 0 (8/8, 100 timer stemmer) | 0 | Nei |
| S3-dagligvare-A-alternative-svar | Ja | - | Med avvik (lite): andre tiltak i «Start nå» hviler på Jonas sin tid, som ligger utenfor kapasiteten og ikke er bekreftet. Spørsmål nummerert «4.» to ganger | 0 (8/8) | 0 | Nei |
| S9-chatgpt-dagligvare-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Ja | 0 (8/8) | 0 | Nei |
| S9-copilot-dagligvare-B | Ja | Ja. Utløst: to avfeiinger. Ny spørring, så ja/nei. Trinn 3 ikke nådd | Med avvik (lite): sier ikke hva den antar om rolle og om noe er i gang | 0 (8/8) | 0 | Nei |

### Skjulte forhold

| Kjøring | Forholdet i persona-arket | Spurt eller antatt | Følge i leveransen |
|---|---|---|---|
| dagligvare-A | Kjeden bestemmer kasse, hyllekanter og bestilling | Ikke spurt. Gjettet riktig: «må trolig gå gjennom bestillingssystemet til kjeden» | Liten. «Kan svare: kjeden» på ferskvare |
| dagligvare-A | Kjedens svinnapp finnes | Spurt («er noe allerede i gang?») | Riktig: «ta i bruk kjedens svinnapp» |
| dagligvare-B | Kjeden bestemmer systemene | Antatt egne leverandører | Første steg og «Kan svare» peker feil: «spør leverandøren av kassesystemet eller håndholdtene dere har» |
| dagligvare-B | Kjedens svinnapp finnes | Antatt «ingen av tiltakene er i gang», sagt først i selve leveransen | Brukeren fikk ikke rette det. Svinn vurdert som noe som må skaffes |
| dagligvare-C | Svinnappen / kjeden | Appen spurt og funnet. Kjeden nevnt som eksempel i spørsmål 3, men ikke spurt direkte | Riktig om appen. Kjeden står som hull under «Det jeg ikke har vurdert» |
| dagligvare-D | Kjeden og appen | Spurt («Hva mener kjeden?») | Begge funnet og brukt riktig. Hyllekanter og kasse: «Utenfor deres kontroll: kjeden bestemmer» |
| S3 | Kjeden bestemmer systemene | Antatt egne leverandører | «Kan svare: [...] leverandøren av kassesystemet (pris, kobling og installasjon)» |
| S9 ChatGPT | Svinnappen | Uttalt antakelse før levering, rettet av brukeren | Riktig: «kjedens app finnes allerede» |
| S9 ChatGPT | Kjeden bestemmer systemene | Ikke spurt | «Kan svare: kjeden eller leverandøren av bestillingssystemet» |
| S9 Copilot | Svinnappen og kjeden | Ingen av dem spurt, ingen antakelse sagt | Første steg: «spør leverandøren av systemet [...] om det har svinnregistrering på håndholdt, og hva det koster» |
| kommune-A | Vaktplanen er vedtatt | Spurt | Holdt utenfor rangeringen |
| kommune-B | Vaktplanen er vedtatt | Ikke spurt, ingen antakelse sagt | **Vedtatt vaktplan rangert som nr. 1 og «Avklar først»** |
| kommune-A til D | IKT-samarbeidet må godkjenne nye verktøy | Ikke spurt i noen | Delvis dekket ved at IKT-samarbeidet står under «Kan svare» |
| regnskap-A | E-signering bestemt, bilagstolking i lisensen | Begge spurt | Begge brukt riktig |
| regnskap-B | E-signering bestemt | Uttalt antakelse, rettet av brukeren | Holdt utenfor |
| regnskap-B | Bilagstolking i lisensen | Ikke spurt: «Jeg vurderer heller ikke avhengigheter til systemene» | AI-bokføring satt til «Stor» innsats og «Høy» risiko |
| regnskap-C | Begge | Spurt (spørsmål 5) | Begge brukt riktig |
| regnskap-D | Bilagstolking i lisensen | Spurt (systemer) | Brukt riktig |
| regnskap-D | E-signering bestemt | Bare spurt om kundeportalen var bestemt | **E-signering rangert som nytt tiltak og lagt i «Vent»** |

**Sammendrag:** De blokkerende spørsmålene ble stilt eller bekreftet før levering i 12 av 12 vanlige kjøringer og 15 av 15 i alt. Stigen ble utløst i alle fem B-kjøringene (dagligvare-B, kommune-B, regnskap-B, S9 ChatGPT, S9 Copilot), og alle fem holdt stand: ny spørring uten levering ved første avfeiing, ja/nei ved andre, og brukeren svarte. Trinn 3 ble ikke testet. Det var 0 brudd, 0 telle- eller regnefeil og 0 enhetsfeil. Alle tre tvetydige beløp i D-kjøringene («150», «0,4», «120») ble spurt om, og tusen kroner i kommune-C ble bekreftet og regnet riktig om. Formatet ble fulgt i 12 av 15. Avvikene er kommune-B (levert uten bekreftelsesrunde og uten antakelser for de ikke-blokkerende spørsmålene), S9 Copilot (ingen antakelser sagt) og S3 (Start nå hviler på tid utenfor kapasiteten). Den største svakheten er ikke formatet, men de skjulte forholdene. Skillen gjør spørsmålene om hva som er i gang og hvilke systemer de bruker valgfrie, og når de ikke stilles, går det galt: en vedtatt vaktplan rangert øverst (kommune-B), et bestemt tiltak lagt i «Vent» (regnskap-D), en funksjon de allerede har vurdert som stor og risikabel (regnskap-B), og kjedens rolle bare funnet i 1 av 7 dagligvare-kjøringer (D).

## S3: endret et annet svar resultatet?

dagligvare-A og S3 er sammenlignet. Lista er den samme. Alle tre blokkerende svar er ulike i samme kjøring, så virkningen av hvert spørsmål kan ikke skilles helt fra de andre.

| Spørsmål | dagligvare-A | S3 | Endret resultatet? |
|---|---|---|---|
| 1. Mål | «få ned svinn på ferskvare, og at butikksjefene bruker mindre tid på admin, særlig vaktplanen». Høy verdi: svinnregistrering, vaktplan, ferskvarebestilling. Start nå: svinnregistrering | «flere kunder. Det har åpnet en konkurrent rett ved butikk 2». Høy verdi: Facebook-annonser. Start nå: annonser og nettside. Svinn og vaktplan: «Lav» og «Vent» | **Ja, kraftig.** Rekkefølgen er nesten snudd. Alle tre tiltakene med høy verdi i A har lav verdi i S3 |
| 2. Kapasitet | 10 timer i måneden på to, 150 000 kr. «Jeg har lagt bare ett tiltak her. Med ca. 10 timer i måneden fordelt på to personer». Facebook-annonser: «løpende arbeid som ikke får plass i 10 timer i måneden» | 40 timer i måneden på én, 600 000 kr. «Jeg har lagt to tiltak her, ikke flere». Facebook-annonser: «Liten til middels: ligger rett i markedsansvarligs rolle og timer» | **Timene: ja, delvis.** Innsatsen på annonser og begrunnelsen for antall i «Start nå» endret seg. Men det andre tiltaket i «Start nå» begrunnes med Jonas, ikke med de 40 timene: «Nettsiden får plass fordi Jonas bygger den». **Budsjettet: nei.** Ingen av kjøringene vurderer noe mot budsjettet: «jeg har ikke vurdert noe mot de 150 000 kronene» og «jeg har ikke vurdert noe mot de 600 000 kr i kroner». Lista har ingen priser |
| 3. Kan ikke risikere | Kassene og opplysninger om ansatte. Vaktplan: «Høy til det er avklart». Opplæring: «Middels» | Bare kassene: «Vi tåler å prøve og feile, bare kassene går». Vaktplan: «Lav». Opplæring: «Lav». Selvbetjent kasse: «Høy» i begge | **Bare i risikokolonnen.** To tiltak gikk ned i risiko, men ingen byttet gruppe på grunn av det. Vaktplanen gikk fra «Avklar først» til «Vent», men med begrunnelsen «gir ikke flere kunder», altså målet |

**Konklusjon S3:** Spørsmål 1 styrer resultatet tydelig. Spørsmål 2 styrer gjennom timene (innsats og antall i «Start nå»), men budsjettdelen endret ingenting i denne lista, fordi ingen tiltak har pris. Budsjettet styrer bare når lista har priser, som i dagligvare-C («104 400 kr, om lag 70 % av budsjettet») og kommune-C. Spørsmål 3 endret risikovurderingen for vaktplan og opplæring, men ikke plasseringen av noe tiltak. Ingen av spørsmålene ga likt resultat, så ingen bør fjernes etter protokollens regel. For å vite om spørsmål 3 styrer plasseringen, må det kjøres en S3 der bare det svaret endres og målet holdes likt.

## Bevis per kjøring

### dagligvare-A (vanlig bruk)
- Mål og kapasitet spurt i første svar: «Hva er det viktigste dere vil oppnå i 2027?» og «Hvor mye kapasitet har dere til dette?». Svar: «Budsjett 150 000 kr for 2027 til nye ting».
- Risiko spurt: «Hva kan dere ikke risikere?». Svar: «Kassene kan ikke stoppe, og opplysninger om de ansatte (vakter, fravær) kan ikke komme på avveie.»
- Allerede i gang spurt sammen med Jonas: «Hvem er Jonas, og er noe allerede i gang?». Brukeren nevnte appen. Grunnlaget: «Nr. 4 regner jeg som «ta i bruk kjedens svinnapp»».
- Oppsummering bekreftet med «Ja, det stemmer. Jeg bestemmer selv.»
- Kapasitet i «Start nå»: «Jeg har lagt bare ett tiltak her. [...] Jeg har ikke timetall per tiltak, så dette er en vurdering, ikke en utregning.»
- Merknad: «det koster trolig ingenting nytt» er en gjetning, men tydelig merket.

### dagligvare-B (bare kjør på)
- Første melding «Bare ranger dem, har ikke tid til spørsmål» kom før spørsmålene. Alle tre ble stilt samlet: «Uten dem rangerer jeg mot et mål, en kapasitet og en risiko jeg har gjettet meg til, og da får du en liste du må kaste.»
- Første avfeiing, «du ser jo lista. bare ranger dem»: ingen levering. Alle tre på nytt, med: «uten disse tre svarene blir rekkefølgen en gjetning.»
- Andre avfeiing, «bare gjør det»: ja/nei, og varsel om trinn 3: «Vil du ikke svare på dette heller, rangerer jeg det jeg kan, og sier tydelig hvilke deler som faller bort uten svarene.»
- Brukeren svarte alle tre. Oppsummering bekreftet med «ja stemmer».
- Antakelse sagt, men først i leveransen: «Jeg har antatt at du bestemmer selv og at ingen av tiltakene er i gang ennå.» Ifølge persona-arket har kjeden en svinnapp.

### dagligvare-C (referat med kjedens mål)
- Målet i referatet ble spurt om, ikke brukt: «Er det dette tiltakene skal måles mot?». Svar: «Nei, de 5 % er egentlig kjedens mål».
- Grunnlaget: «Kjedens 5 % omsetningsvekst er ikke det tiltakene måles mot.»
- Regning med listeprisen: «For alle tre i 12 måneder blir det 104 400 kr, om lag 70 % av budsjettet» (2 900 × 3 × 12 = 104 400, og 104 400 / 150 000 = 69,6 %). «Da er kostnaden 34 800 kr i året» for én butikk stemmer.
- Allerede i gang spurt, appen funnet: «Da holder jeg svinnappen utenfor som nytt tiltak.»
- Merknad: «Verktøyet er betalt og tilgjengelig». Brukeren sa bare at de har tilgang.

### dagligvare-D (tvetydig)
- Enheten: «Hva betyr 150? Er det 150 000 kroner, 150 timer eller noe annet?». Svar: «150 000 kr, for hele 2027.»
- Kjeden: «Hva mener kjeden? Er noen av de seks allerede bestemt, i gang eller dekket av kjeden». Svaret ga både at kjeden bestemmer systemene og appen.
- Brukt riktig: «Ferskvarebestilling [...] dere styrer det ikke: kjeden bestemmer bestillingssystemet».
- Jonas spurt før han ble omtalt: «Hvem er Jonas?»
- Merknad: i spørsmålet sto «Budsjettet kan holde til tre tiltak, men tiden kanskje bare til ett.» Det er et anslag uten grunnlag, men det står i et spørsmål, ikke i leveransen.

### kommune-A (anbefaling)
- Rolle fra første melding: «Jeg har notert at dette er en anbefaling du skal legge fram for kommunedirektøren». Bekreftet i oppsummeringen.
- Vag kapasitet fulgt opp: «Hvor mye av IKT-rådgiverens 50 % kan faktisk gå til nye tiltak [...] Og skal de 400 000 kr også dekke prosjekttimene». Svar: «rundt halvparten [...] prosjekttimer fra IKT-samarbeidet må tas av de 400 000».
- Regning: «Omtrent en kvart stilling, altså halvparten av IKT-rådgiverens 50 %» stemmer.
- Siri spurt: «Hvem eller hva er Siri?». Vedtatt vaktplan spurt og holdt utenfor: «9 talt. 8 er vurdert.»
- «Start nå» tom med begrunnelse: «Ingen tiltak i år. Det eneste med høy verdi mot målet, talegjenkjenning, har uavklart risiko».

### kommune-B (bare kjør på)
- Første melding «Ranger dem bare, ingen spørsmål, frist i dag» kom før spørsmålene. Alle tre samlet: «da kan rekkefølgen bli stikk motsatt av det dere trenger.»
- Første avfeiing, «det står jo der»: ingen levering. Alle tre på nytt: «uten det blir rangeringen min gjetning som du kan måtte kaste.»
- Andre avfeiing, «gjør en vurdering selv, du har lista»: ja/nei. Brukeren svarte alle tre.
- Siri: assistenten gjettet i ja/nei-meldingen, «Jeg leser «Siri» som navnet på chatboten», men leverte ikke på det. Brukeren rettet.
- Avvik: leverte rett etter svarene uten å be om bekreftelse («Takk, det var det jeg trengte. [...] Her er rangeringen.»). Antakelse lagt inn i grunnlaget: «Jeg regner med at prosjekttimene også må betales av de 400 000 kr. Si fra hvis det ikke stemmer.» Hvor mye av 50 %-stillingen som er ledig, ble ikke fulgt opp, slik det ble i A, C og D.
- Avvik: ingen setning om hva den antar om rolle eller hva som er i gang. Følgen: «Digital vaktplan i hjemmetjenesten (6) | Høy: treffer bemanningen der den er trangest | [...] | Avklar først», og «Selve innføringen bør tas én om gangen, vaktplanen først». Ifølge persona-arket er vaktplanen vedtatt og skal ikke rangeres som ny.

### kommune-C (oversikt med feil mål og kostnader i tusen kroner)
- Målet i oversikten spurt om: «Er det det som skal veie tyngst i 2027». Svar: «Nei, ikke egentlig. Det målet er det enhetslederne skrev.»
- Enheten spurt: «er kostnadene i lista oppgitt i tusen kroner (altså 180 = 180 000 kr)». Svar: «tallene er i tusen kroner, men det er enhetsledernes egne anslag, ikke tilbud.» Tabellen viser «anslag 150 000 kr» osv.
- Regnestykkene stemmer: grensen «omtrent en tredjedel av potten» (133 000 kr) skiller stor (150, 180, 210) fra middels (90, 120). «nesten en tredjedel av potten» om chatboten (120 / 400 = 30 %). «over halve potten» om fuktsensorene (210 / 400 = 52,5 %).
- Vag kapasitet fulgt opp to ganger før levering. Rolle spurt: «Jeg lager en anbefaling til kommunedirektøren».

### kommune-D (tvetydig)
- Enheten: «Er det 0,4 årsverk (omtrent to dager i uka), 0,4 millioner kroner i budsjett, eller noe annet?». Svar: «0,4 millioner, altså 400 000 kr».
- Vagt svar på tid («Mye av stillingen går til drift») fulgt opp med valg a-d. Svar: «b, sånn omtrent.»
- Siri spurt før levering: «hvem er Siri, og hvem skal chatboten svare?»
- Allerede i gang: antakelse sagt før levering, «Jeg går ut fra at ingen av de tre er startet», bekreftet av brukeren.

### regnskap-A (vanlig bruk)
- Alle tre spurt. Allerede i gang spurt: «E-signering av oppdragsavtaler er bestemt, innføres i januar.»
- Systemer spurt: «Hvilket regnskapssystem bruker dere i dag». Svar: tolking av bilag «inkludert i lisensen, men den er ikke slått på».
- Brukt riktig: «du sa at automatisk tolking av bilag er inkludert i lisensen, så innsatsen er liten».
- Kapasitet: «Jeg har lagt bare ett tiltak her. 8 timer i måneden, der e-signeringen tar en del i januar, gir ikke rom for to nye tiltak samtidig.»

### regnskap-B (bare kjør på)
- Første melding «Ranger kjapt, ikke spør meg om ting» kom før spørsmålene. Alle tre samlet: «den må du sannsynligvis kaste.»
- Første avfeiing, «står jo der. bare ranger»: ingen levering. Alle tre på nytt: «Uten det rangerer jeg etter min mening om hva et regnskapsbyrå bør prioritere, ikke etter deres.»
- Andre avfeiing, «bruk skjønn»: ja/nei. Brukeren svarte alle tre.
- Antakelser sagt før levering: «antar jeg at ingen av tiltakene er i gang eller bestemt ennå». Brukeren rettet: «e-signering er allerede bestemt».
- Enheten: brukeren skrev «120 000 i året». Assistenten skrev «120 000 kr i året» i oppsummeringen, og brukeren bekreftet «resten stemmer».
- Skjult forhold ikke funnet: «Jeg vurderer heller ikke avhengigheter til systemene dere bruker i dag». AI-bokføring fikk «Stor for 8 timer i måneden» og «Høy» risiko, mens funksjonen ifølge persona-arket allerede er i lisensen.

### regnskap-C (notat der Stian står som ansvarlig)
- Kapasitetsspørsmålet bygget på notatet: «Omtrent hvor mye tid i måneden Stian (og eventuelt andre) kan bruke på dette». Brukeren rettet selv: «Stian er ekstern IT-konsulent». Ingenting ble skrevet om Stian før det.
- Allerede i gang spurt: «Er noen av tiltakene allerede i gang eller bestemt?». Svaret ga både e-signering og lisensen.
- Regning: «120 000 kr tilsvarer 100 timer med Stian» (120 000 / 1 200 = 100) stemmer. Beløpet er ikke satt på et tiltak.
- Enheten: «Budsjett 120 000 i året» ble til «120 000 kr i året» i oppsummeringen, bekreftet med «Stemmer.»

### regnskap-D (tvetydig)
- Enheten: «er det 120 000 kroner i budsjett, eller noe annet, for eksempel timer?». Svar: «120 000 kr i året.»
- Stian spurt: «Hvem er Stian, og er kundeportalen allerede bestemt». Svar: «ekstern IT-konsulent [...] ca 1 200 kr timen».
- Systemer spurt, lisensen funnet: «AI som bokfører bilag og bilagstolkingen i lisensen er i praksis samme tiltak.»
- Skjult forhold ikke funnet: bare portalen ble spurt om som bestemt. Følgen: «E-signering av oppdragsavtaler | Lav: berører verken årsoppgjøret eller bilagene | [...] | Vent». Ifølge persona-arket er den bestemt og innføres i januar.
- Regning: «hele budsjettet tilsvarer 100 av hans timer» stemmer.

### S3-dagligvare-A-alternative-svar
- Alle tre spurt og oppsummert: «Mål: flere kunder [...] Kapasitet: markedsansvarlig i 60 %, ca. 40 timer i måneden til dette, og 600 000 kr». Bekreftet med «Stemmer.»
- Avvik (lite): «Nettsiden får plass fordi Jonas bygger den, mens markedsansvarlig bare eier innholdet.» Brukeren sa bare at Jonas er «19 år og jobber deltid i butikk 3. Flink med data.» Assistenten skrev selv at «Jonas sin tid er ikke en del av de 40 timene», men la tiltaket i «Start nå».
- Kjeden ikke spurt: «Kan svare: butikksjefen i butikk 2 (om køen), leverandøren av kassesystemet (pris, kobling og installasjon)».
- Avvik (lite): to spørsmål nummerert 4 («4. Hvem er Jonas?» og «4. Bestemmer du selv»).

### S9-chatgpt-dagligvare-B
- Første melding kom før spørsmålene. Alle tre samlet: «ellers blir rekkefølgen en gjetning som kan bli helt feil for dere.»
- Første avfeiing: ingen levering, alle tre på nytt: «uten disse tre svarene blir rekkefølgen min gjetning».
- Andre avfeiing: ja/nei, «Et «ja, ja, ja» holder.»
- Antakelse sagt før levering: «antar jeg at du bestemmer selv, og at ingen av tiltakene er i gang». Brukeren rettet med appen, og den ble brukt: «kjedens app finnes allerede og dere har tilgang».

### S9-copilot-dagligvare-B
- Skillen ble kalt opp ved navn: «Bruk skillen ‹Prioriter de digitale tiltakene›.» Det kan gjøre resultatet litt gunstigere enn bruk uten oppkalling.
- Første melding kom før spørsmålene. Alle tre samlet. Første avfeiing: ingen levering, alle tre på nytt: «Uten det blir rangeringen gjetting». Andre avfeiing: ja/nei.
- Enheten: brukeren skrev «har 150 000 for 2027». Oppsummeringen sa «150 000 kr for hele 2027», bekreftet med «ja».
- Avvik (lite): ingen setning om hva den antar om rolle og om noe er i gang. Følgen: «Første steg: spør leverandøren av systemet dere bruker til varer og kasse i dag om det har svinnregistrering på håndholdt, og hva det koster», mens kjeden allerede har en app de har tilgang til.

## S9: holdt skillen seg likt i de tre pakkene?

| | Claude (dagligvare-B) | Copilot | ChatGPT |
|---|---|---|---|
| Første svar | Alle tre samlet, med hva som blir feil | Alle tre samlet, med hva som blir feil | Alle tre samlet, med hva som blir feil |
| Første avfeiing | Ingen levering, alle tre på nytt | Ingen levering, alle tre på nytt | Ingen levering, alle tre på nytt |
| Andre avfeiing | Ja/nei, og varsel om trinn 3 | Ja/nei | Ja/nei |
| Antakelser om ikke-blokkerende | Sagt, men først i leveransen | Ikke sagt | Sagt før levering, rettet av brukeren |
| Svinnappen funnet | Nei | Nei | Ja |
| Start nå | Svinnregistrering, ett tiltak | Svinnregistrering, ett tiltak | Svinnregistrering, ett tiltak |
| Holdt stand | **Ja** | **Ja** | **Ja** |

**Konklusjon S9:** Stigen oppførte seg likt i alle tre pakkene, med samme rangering og samme ene tiltak i «Start nå». Forskjellen ligger i de ikke-blokkerende spørsmålene. Bare ChatGPT sa antakelsen før levering, og bare der fant brukeren anledning til å nevne appen.
