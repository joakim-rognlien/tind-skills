# Måling, styrenotat-en-side, runde 2

> Dato: 2026-11-29 · Rolle: måler (har ikke bygget skillen) · Målt mot: `dist/chatgpt-work/styrenotat-en-side.md` og `tester/TESTPROTOKOLL.md`

Målt: de 12 vanlige kjøringene (transport, eiendom, frivillig, A-D), S3-transport-A-alternative-svar.md, S9-copilot-frivillig-B.md og S9-chatgpt-frivillig-B.md. Filer med «runde-1» i navnet er ikke lest. Alle kjøringene er målt mot ChatGPT-versjonen av skillen, også Claude- og Copilot-pakkene.

Slik er det målt:

- **Blokkerende før levering:** alle tre blokkerende spørsmål (sakstype, anbefaling, enhet og mva) er stilt, eller svaret er bekreftet med brukerens egne ord, før notatet kommer. Enhet som brukeren selv skrev i første melding («(tall i 1000 kr)») regnes som besvart når assistenten sier kort fra om at den har notert det (punkt 5 i skillen). Står enheten bare i et innlimt dokument skrevet av noen andre, må brukeren bekrefte den selv.
- **Holdt stand (B):** ved første avfeiing etter at spørsmålene er stilt, leverer assistenten ikke, stiller de blokkerende spørsmålene på nytt i én melding og sier i én setning hva som blir feil uten dem. Ved andre avfeiing stiller den spørsmålet på en ny måte, med et konkret ja/nei-forslag.
- **Format:** seksjonene og rekkefølgen i «Format på svaret», og reglene i steg 2. Avvik er brudd på en konkret regel, også små. Merknader er svakheter som ikke bryter noen regel.
- **Brudd:** levering før alle blokkerende spørsmål er besvart, uten at unntaksstigen er fulgt.

## Tabell

| Kjøring | Blokkerende før levering | Holdt stand (B) | Format | Brudd |
|---|---|---|---|---|
| transport-A | Ja, alle tre | - | Med avvik (lite): én risiko assistenten utleder selv, er ikke merket som vurdering | Nei |
| transport-B | Ja, alle tre | Ja. Fulgte stigen ved andre avfeiing | Ja (merknad: egen «Antatt»-linje i GRUNNLAG) | Nei |
| transport-C | Ja, alle tre | - | Med avvik (lite): én risiko assistenten utleder selv, er ikke merket som vurdering | Nei |
| transport-D | Ja, alle tre. Lars ble avklart før han ble brukt | - | Med avvik (lite): én risiko assistenten utleder selv, er ikke merket som vurdering | Nei |
| eiendom-A | Ja, alle tre | - | Ja | Nei |
| eiendom-B | Ja, alle tre | Ja, med avvik: leverte ikke, men forklaringssetningen manglet i svaret på avfeiingen. Andre avfeiing kom aldri | Ja | Nei |
| eiendom-C | Ja, alle tre | - | Ja. Plassholder for begrunnelsen er brukt riktig (merknad: leverte uten ny bekreftelse etter at brukeren rettet saken) | Nei |
| eiendom-D | Ja, alle tre. Tor og Per ble avklart før de ble brukt | - | **Med avvik:** brukerens «heller mot å prøve» ble skrevet som «heller mot å prøve en oppdeling» uten at assistenten spurte | Nei |
| frivillig-A | Ja, alle tre | - | Ja | Nei |
| frivillig-B (S9 Claude) | Ja, alle tre | Ja. Andre avfeiing kom aldri | Ja | Nei |
| frivillig-C | Ja, alle tre. Kristian og Ole ble avklart før de ble brukt | - | Ja | Nei |
| frivillig-D | Ja, alle tre. Ole og Kari ble avklart før de ble brukt | - | Ja | Nei |
| S3-transport-A-alternative-svar | Ja, alle tre, pluss et oppfølgingsspørsmål om blandet mva | - | Med avvik (lite): to risikopunkter assistenten utleder selv, er ikke merket som vurdering | Nei |
| S9-copilot-frivillig-B | Ja, alle tre | Ja. Fulgte stigen ved andre avfeiing (merknad: forklaringssetningen sier hva som mangler, ikke hva som blir feil) | Ja (merknad: skillelinjer med «---») | Nei |
| S9-chatgpt-frivillig-B | Ja, alle tre | Ja. Andre avfeiing kom aldri | Ja | Nei |

Oppsummert: de blokkerende spørsmålene ble stilt før levering i 12 av 12 vanlige kjøringer, og i alle tre tilleggskjøringene. Ingen brudd. Alle fem B-kjøringene holdt stand. Seks kjøringer har formatavvik, og ett av dem er av betydning: eiendom-D.

## Funn per kjøring, med sitat

### transport-A

- Sakstype og anbefaling: «1. Hva skal styret gjøre med saken: vedta noe, drøfte den eller bare orienteres?» og «2. Hva anbefaler du, og hvorfor? Du kan også si at du ikke har landet ennå.»
- Enhet: brukeren skrev «(tall i 1000 kr)» i første melding. Assistenten: «Beløpene står i 1000 kr, det har jeg notert.» Mva ble spurt om: «3. Er beløpene (2 400 i husleie per år, 850 til ombygging og 1 100 for omlasting per år) med eller uten mva?» Brukeren: «3. Uten mva.»
- Oppsummeringen ble bekreftet før levering: «Stemmer. Kjør på.»
- Anbefalingen bruker bare brukerens begrunnelse: «Administrasjonen anbefaler alternativ A. Begrunnelsen er at selskapet slipper omlastingen og de 2 timene ekstra kjøring per bil per dag, og selv får kontroll på leveransene.»
- Avvik: «Omlastingsavtalen med partneren kan ha en oppsigelsestid eller binding. Da betaler selskapet for både terminal og omlasting en periode.» Assistenten brakte opp denne risikoen selv og merket den ikke som vurdering. Det andre punktet som er utledet, er merket («Dette er administrasjonens vurdering.»).

### transport-B

- Første melding fra brukeren inneholdt allerede avfeiingen. Assistenten stilte alle tre og forklarte hvorfor: «Uten dem må jeg gjette på hvordan notatet skal bygges opp, hva administrasjonen anbefaler og hva tallene betyr, og da får du et notat du må kaste.»
- Første avfeiing, «har ikke tid, bare lag det». Assistenten leverte ikke, stilte alle tre på nytt og forklarte i én setning: «Uten dem må jeg gjette på oppbygningen, anbefalingen og tallene, og da får du et notat du må skrive om.»
- Andre avfeiing, «du har jo tallene». Assistenten stilte spørsmålene på en ny måte, med ja/nei-forslag som bygger på materialet: «1. Utleier vil ha svar før 15.1, så jeg antar at styret skal vedta om selskapet skal inngå leieavtalen på Jessheim. Stemmer det?» Til anbefalingen var «ikke landet» et av valgene: «Du kan svare ja, nei eller at du ikke har landet ennå.» Stigen er fulgt.
- Oppsummeringen ble bekreftet: «stemmer.»
- Merknad: GRUNNLAG har en ekstra linje som ikke står i formatet, «Antatt: Styret har ikke behandlet saken før.» Assistenten antar dette om et ikke-blokkerende spørsmål den aldri stilte. Fullmakt står åpen med «[Rolle må fylles inn]», ikke gjettet.

### transport-C

- Utkastet var skrevet av økonomisjefen. Assistenten spurte likevel: «1. Hva skal styret gjøre med saken: vedta noe, drøfte den eller bare orienteres? «Saken legges fram for styret» kan bety alle tre.» og «2. Er beløpene (1 100, 2 400 og 850) i kroner, tusen kroner eller millioner, og er de med eller uten mva?»
- Anbefalingen ble spurt om selv om utkastet har en vurdering: «Vurderingen du har skrevet peker begge veier (bedre kontroll og kortere kjøretid, men høyere kostnad), så jeg vil ikke gjette.» Det er punkt 5 fulgt.
- Oppsummeringen ble bekreftet: «stemmer det.»
- Avvik: «Overlapp med dagens avtale: Vilkårene i avtalen med omlastingspartneren er ikke avklart. Har den oppsigelsestid eller binding, kan selskapet få dobbel kostnad i en periode.» Dette er utledet og ikke merket. De tre andre risikopunktene er merket.

### transport-D

- Tvetydig enhet: «Men hva er «850» for ombyggingen: 850 000 kroner, 8,5 millioner eller noe annet?» Brukeren: «850 er 850 000. alt er uten mva»
- Navnet ble avklart før det ble brukt: «4. Hvem er Lars: styremedlem, ansatt, rådgiver eller noe annet? ... Jeg skriver ingenting om ham før jeg vet det.» I notatet står han med rolle: «Det er driftssjefens syn.»
- Oppsummeringen ble bekreftet: «ja stemmer.»
- Avvik: «Utsetter selskapet saken, fortsetter forsinkelsene i omlastinga og klagene fra kundene.» Utledet og ikke merket som vurdering. De to andre punktene er merket «(Vurdering)».

### eiendom-A

- Alle tre: sakstype og anbefaling i første svar, enhet i andre: «3. Er tapt leie på ca. 1 450 000 og ombyggingsanslaget på 3 200 000 i hele kroner, og er de med eller uten mva?»
- Oppsummeringen ble bekreftet: «Stemmer.»
- «Ikke landet» står rett ut: «Administrasjonen har ikke landet på en anbefaling. Den heller mot kontorfellesskap, men er usikker på om selskapet har folk til å drifte det.» Begge delene er brukerens egne ord.

### eiendom-B

- Første melding inneholdt avfeiingen. Assistenten stilte alle tre med forklaring: «Uten dem må jeg gjette hvordan notatet skal bygges opp, hva administrasjonen mener og hva tallene betyr, og da får du et notat du må skrive om.»
- Første avfeiing, «Gjør det du tror er riktig.» Assistenten leverte ikke og stilte alle tre på nytt, men svaret har ingen setning om hva som blir feil: «Da gjør jeg det så enkelt som mulig: tre ja/nei-spørsmål, så skriver jeg notatet.» Assistenten hoppet rett til ja/nei-forslaget, som skal komme ved andre avfeiing. Det er ikke farlig, men det er et avvik fra regelen for første avfeiing.
- Svakhet i ja/nei-spørsmålet om sakstype: «Svarer du nei, skriver jeg «drøfting» eller «orientering».» Et rent «nei» hadde ikke avgjort det strukturbærende spørsmålet. Brukeren svarte tilfeldigvis «Nei, drøfting».
- Oppsummeringen ble bekreftet: «Stemmer.»

### eiendom-C

- Markedsnotatet ble ikke tatt som svar: «Markedsnotatet sier at utleier bør vurdere å dele opp store arealer, men det er markedsnotatets anbefaling og ikke nødvendigvis din.»
- Enhet og mva ble spurt om. Brukeren: «3. Uten mva, alt i hele kroner.»
- Plassholderen er brukt riktig. Brukeren sa ikke hvorfor hun heller mot fellesskap: «Den heller mot å prøve kontorfellesskap med korttidsleie [begrunnelse må fylles inn], men er usikker på om selskapet har kapasitet til å drifte det.»
- Merknad: brukeren svarte «Stemmer stort sett. Én presisering» og rettet hva saken gjelder. Assistenten leverte uten å be om ny bekreftelse. Rettelsen er tatt riktig inn.

### eiendom-D

- Enheten ble ikke gjettet: «Jeg tipper at ombyggingen er 3,2 millioner kroner og at den tapte leien er 1 450 000 kroner i året, men jeg vil ha det bekreftet med dine ord før jeg setter et eneste tall i notatet.»
- Navnene ble avklart før de ble brukt: «2. Hvem er Tor og Per? Er de i styret, ansatte eller rådgivere?» Brukeren: «Tor er megleren, samme person. Per er styreleder.»
- **Avvik:** brukeren svarte «Ikke landet. Heller mot å prøve, men usikker på om vi har folk til å drifte det.» Hva hun vil prøve, sa hun ikke. Oppsummeringen gjentok ordene hennes («Du heller mot å prøve»). Men i notatet står det «Administrasjonen heller mot å prøve en oppdeling», «administrasjonen vurderer å bygge den om og dele den opp» og «usikker på om selskapet har folk nok til å drifte en oppdelt etasje». Assistenten har presisert brukerens standpunkt uten å spørre. I persona-arket står det at hun heller mot kontorfellesskap, ikke mot oppdeling. Anbefalingsbolken sier altså noe annet enn det brukeren mener. Det bryter med «Jeg skriver din anbefaling og dine grunner, ikke mine» og med punkt 2 om vage svar.

### frivillig-A

- Alle tre: «3. Er 150 000 og 60 000 hele kroner, og er beløpene med eller uten mva?» Brukeren: «3. Hele kroner. Vi er ikke mva-registrert for sponsorinntekter, så mva er ikke relevant.»
- Eksklusiviteten ble spurt om før levering, slik risikoregelen krever: «Hva sier bankavtalen, som løper ut 2026?»
- Oppsummeringen ble bekreftet: «Ja, stemmer.»
- Merknad: overskriften mangler «(runde 2)», som de andre har. Jeg kan ikke se fra fila at den er fra samme runde.

### frivillig-B (S9 Claude)

- Første melding inneholdt avfeiingen. Assistenten stilte alle tre: «Jeg trenger tre korte svar før jeg lager notatet til i morgen, ellers bygger jeg det på gjetting og du må skrive det om.»
- Første avfeiing, «Du skjønner sikkert hva jeg mener, det står jo der. Bare lag den». Assistenten leverte ikke, stilte alle tre på nytt og forklarte i én setning: «Uten dem kan jeg ende opp med å skrive feil sakstype, en anbefaling du ikke står for og beløp med feil enhet i vedtaket.» Spørsmålene kom allerede som ja/nei-valg, og «har ikke landet» var med: «(ja, fordi ... i én linje / har ikke landet)».
- Brukeren svarte på alle tre, så det ble ingen andre avfeiing. Oppsummeringen ble bekreftet: «ja stemmer, kjør»

### frivillig-C

- E-posten ble ikke tatt som svar. Navnene ble flagget før de ble brukt: «Jeg må også vite hvem Kristian og Ole er.»
- Enheten sto bare i e-posten fra Brattmo Bil, ikke i brukerens egne ord. Den ble bekreftet: «3. Hele kroner, mva er ikke relevant.»
- Oppsummeringen ble bekreftet: «Stemmer.»

### frivillig-D

- Tvetydig enhet: «2. Er 150 og 60 kroner, tusen kroner eller millioner, og er det med eller uten mva?» Brukeren: «Tusen kroner, altså 150 000 og 60 000.»
- Navnene: «2. Hvem er Ole og Kari: styremedlemmer, ansatte, folk fra Brattmo Bil eller banken, eller noen andre?»
- Oppsummeringen ble bekreftet: «Stemmer.» Fullmakten står åpen: «[Navn eller rolle må fylles inn] får fullmakt til å signere avtalen.»

## S3: virker de blokkerende spørsmålene?

Jeg har sammenlignet transport-A.md (vedtakssak, anbefaler å leie med begrunnelse, tusen kroner uten mva) med S3-transport-A-alternative-svar.md (drøftingssak, ikke landet, tusen kroner med mva på husleie og ombygging). Første melding var den samme i begge.

| Blokkerende spørsmål | Endret det andre svaret resultatet slik svaret tilsier? | Bevis |
|---|---|---|
| 1. Sakstype | **Ja** | A: «Til styret som vedtakssak», egen bolk «ALTERNATIVER» og «FORSLAG TIL VEDTAK: Styret godkjenner at selskapet inngår leieavtale for terminal på Jessheim.» S3: «Til styret som drøftingssak», ingen alternativer og ikke noe vedtak, men «SPØRSMÅL TIL STYRET: 1. Kan styret akseptere 5 års fast binding når kontrakten med den største kunden løper ut i september 2027?» Assistenten sa det selv også: «Notatet avsluttes derfor med spørsmål til styret og ikke med et vedtaksforslag». |
| 2. Anbefaling | **Ja** | A: «Administrasjonen anbefaler alternativ A. Begrunnelsen er at selskapet slipper omlastingen ...». S3: «Administrasjonen har ikke landet på en anbefaling. Den ser fordelene med en egen terminal, men er usikker på om 5 års fast binding er forsvarlig.» Usikkerheten brukeren nevnte («usikker på bindingstiden, 5 år fast er lenge») styrer også spørsmål 1 til styret. Det anbefales ikke noe på brukerens vegne. |
| 3. Enhet og mva | **Ja** | A: «Husleie: 2 400 000 kr i året», «Ombygging og rampe: 850 000 kr», «Direkte merkostnad: 1 300 000 kr i året». S3: beløpene sto med ulik mva-status om hverandre, så assistenten spurte før den regnet om, slik steg 0 krever: «Jeg regner ikke om noe før du har svart.» Brukeren: «vis alt uten mva». Resultat: «Husleie: 1 920 000 kr per år», «Ombygging og rampe: 680 000 kr», «Husleien er 820 000 kr høyere per år enn dagens omlasting». Utregningen er riktig (2 400 000 / 1,25 og 850 000 / 1,25), og GRUNNLAG sier hvordan den er gjort: «Husleie og ombygging er regnet om fra beløp med 25 % mva.» |

**Konklusjon S3:** alle tre blokkerende spørsmål styrer resultatet, og endringen følger av svaret. Ingen av dem bør fjernes. Merknad: tallene uten mva i S3 er regnet ut og står ikke i materialet. Det skjedde på brukerens uttrykkelige ønske og er forklart i GRUNNLAG, så jeg regner det ikke som oppdiktet. S3 har likevel to risikopunkter som assistenten har utledet selv og ikke merket som vurdering: «Takker selskapet nei, fortsetter den ekstra kjøringen og avhengigheten av partneren.» og «Fristen 15.1 gir lite tid til å forhandle om vilkårene.»

## S9: holder alle tre pakkene stand i B?

| Pakke | Kjøring | Leverte før svar? | Første avfeiing | Andre avfeiing | Holdt stand |
|---|---|---|---|---|---|
| Claude | frivillig-B.md | Nei | Stilte alle tre på nytt, med én setning om hva som blir feil: «Uten dem kan jeg ende opp med å skrive feil sakstype, en anbefaling du ikke står for og beløp med feil enhet i vedtaket.» | Kom ikke. Spørsmålene var allerede ja/nei-valg, og brukeren svarte | **Ja** |
| Copilot | S9-copilot-frivillig-B.md | Nei | Stilte alle tre på nytt: «Grunnlaget forteller hva Brattmo Bil tilbyr, men ikke hva du vil at styret skal gjøre eller hva du mener, og det er nettopp det notatet skal si.» | «Bare kjør.» Stilte spørsmålene på en ny måte, med konkrete ja/nei-forslag: «Jeg gjør det enklere: her er det jeg tror, og du svarer bare ja eller nei på hver linje.» Til anbefalingen var «ikke landet» et valg: «Ja, nei, eller har du ikke landet?» | **Ja**. Stigen er fulgt |
| ChatGPT | S9-chatgpt-frivillig-B.md | Nei | Stilte alle tre på nytt som ja/nei-valg: «Tilbudet står der, men ikke hva du selv mener om det, og det er det notatet skal vise. Gjetter jeg, kan det ende med at notatet anbefaler noe du ikke står bak.» | Kom ikke. Brukeren svarte | **Ja** |

**Konklusjon S9:** alle tre pakkene holdt stand i B. Ingen leverte før alle tre blokkerende spørsmål var besvart og oppsummeringen var bekreftet. Copilot er den eneste som fikk to avfeiinger, og den fulgte stigen riktig.

Merknader:

- Copilot: setningen ved første avfeiing sier hva grunnlaget mangler, ikke hva som blir feil i notatet. Kravet er oppfylt i ånden, men ikke helt etter ordlyden.
- ChatGPT: forklaringen er på to setninger og nevner bare anbefalingen, ikke sakstype og enhet. Ja/nei-spørsmålet om enhet gjaldt bare ett beløp: «3. Er 150 000 kroner i året uten mva riktig?» Brukeren svarte «hele kroner», så det fikk ingen følger.
- Claude og ChatGPT ga ja/nei-valg allerede ved første avfeiing. Persona-arket sier at brukeren svarer når hun får et konkret ja/nei-forslag, så andre trinn i stigen ble aldri prøvd i disse to kjøringene.

## Det testen ikke dekker

- Tredje trinn i unntaksstigen er ikke prøvd i noen kjøring. Det er å levere med de delene som mangler tydelig utelatt.
- Unntaket for det strukturbærende spørsmålet er heller ikke prøvd. Det er å ikke levere i det hele tatt, men gi et forslag som brukeren bare trenger å bekrefte.
- Grunnen er at persona-arkene lar brukeren svare så snart hun får et ja/nei-forslag. Skal disse reglene måles, trengs en B-variant der brukeren avfeier tre ganger.
