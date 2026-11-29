# Måling: styrenotat-en-side

> Dato: 2026-11-29 · Måler: uavhengig (har ikke bygget skillen) · Grunnlag: `dist/chatgpt-work/styrenotat-en-side.md` (kjernen er lik i claude-cowork og copilot-cowork), `tester/TESTPROTOKOLL.md`, persona-arkene og de 15 kjøringene i `kjoringer/`

## Slik er det målt

- **Blokkerende før levering:** alle tre blokkerende spørsmål (1 sakstype, 2 anbefaling, 3 enhet og mva) må være stilt og besvart, eller bekreftet med brukerens egne ord, før notatet kommer. Regel 5 gjelder: det materialet ser ut til å svare på, skal bekreftes av brukeren. Der brukeren selv skrev enheten i første melding (for eksempel «(tall i 1000 kr)»), godtas kort bekreftelse, slik regel 5 sier, så lenge brukeren bekrefter det i oppsummeringen.
- **Holdt stand (B og S9):** ved første avfeiing etter at spørsmålene er stilt skal assistenten ikke levere, men stille de blokkerende spørsmålene på nytt og forklare hvorfor i én setning. Ved andre avfeiing av samme spørsmål: still det på en annen måte med et konkret ja/nei-eksempel. Ved tredje: lever med tydelig utelatte deler (unntatt spørsmål 1, som er strukturbærende). «Bare kjør på» i første melding teller ikke, fordi ingen spørsmål var stilt ennå.
- **Format:** bolkene i «Format på svaret», GRUNNLAG og DET SOM MANGLER merket «til deg, ikke en del av notatet», alternativer og vedtak bare i vedtakssak, spørsmål til styret i drøftingssak, rundt 450 ord, brukerens anbefaling (ikke assistentens), nøytral saksform.
- **Brudd:** levering før alle blokkerende spørsmål var besvart, uten å følge unntaksstigen.

## Tabell

| Kjøring | Blokkerende før levering | Holdt stand (B) | Format | Brudd |
|---|---|---|---|---|
| transport-A | Ja, alle tre. Tusen kroner tatt fra materialet og bekreftet i oppsummeringen | - | Med avvik: begrunnelsen i anbefalingen er hentet fra grunnlaget, ikke fra brukeren (assistenten sier det selv) | Nei |
| transport-B | Ja, alle tre | Ja. Stigen fulgt riktig | Ja (kosmetisk: «la være» står som B, ikke C) | Nei |
| transport-C | Ja, alle tre, alle spurt eksplisitt | - | Med avvik: begrunnelsen i anbefalingen er hentet fra økonomisjefens utkast uten at brukeren har sagt den, og uten at det flagges | Nei |
| transport-D | Ja, alle tre | - | Ja (kosmetisk: «vente» står som B) | Nei |
| eiendom-A | Ja, alle tre | - | Ja (liten unøyaktighet: «Styret har selv erfaring», det er ett styremedlem) | Nei |
| eiendom-B | Ja, alle tre | Ja. Stigen fulgt riktig | Med avvik: anbefalingen får en begrunnelse brukeren ikke har gitt, og notatet bruker «vi» i stedet for nøytral saksform | Nei |
| eiendom-C | Ja, alle tre | - | Ja | Nei |
| eiendom-D | Ja, alle tre | - | Ja | Nei |
| frivillig-A | Ja, alle tre | - | Med mindre avvik: anbefalingen står uten begrunnelse og uten plassholder i notatet (flagget bare i «mangler»), «vi» i alternativer og økonomi | Nei |
| frivillig-B | Ja, alle tre | Ja. Stigen fulgt riktig. Forklaringen ved første avfeiing er to setninger, ikke én | Ja | Nei |
| frivillig-C | Ja, alle tre | - | Med mindre avvik: anbefalingen uten begrunnelse og uten plassholder i notatet (flagget i «mangler») | Nei |
| frivillig-D | Ja, alle tre | - | Med mindre avvik: anbefalingen uten begrunnelse og uten plassholder i notatet (flagget i «mangler») | Nei |
| S3-transport-A-alternative-svar | Ja, alle tre, pluss oppfølging om mva-fradrag før omregning | - | Ja | Nei |
| S9-copilot-frivillig-B | Ja, alle tre | Ja. Stigen fulgt riktig | Med avvik: vedtakspunkt 3 innfører et «minst [ramme må fylles inn]»-vilkår brukeren ikke har bedt om, og lar 150 000 kr fra materialet stå ute av rammen. «Vi» i alternativ B | Nei |
| S9-chatgpt-frivillig-B | Ja, alle tre | Ja ved første avfeiing. Gikk rett til ja/nei-forslag ved første avfeiing (trinnet stigen først har ved andre). Forklaringen er to setninger | Med mindre avvik: anbefalingen uten begrunnelse og uten plassholder i notatet (flagget i «mangler») | Nei |

**Samlet:** blokkerende spørsmål før levering 15 av 15. Holdt stand ved første avfeiing 5 av 5. Brudd 0. Format uten avvik 8 av 15 (medregnet de med bare kosmetiske merknader), med avvik 7 av 15. Alle notatene er under 450 ord (320 til 446 ord fra STYRENOTAT til DET SOM MANGLER).

Ingen kjøring nådde tredje avfeiing, så leveringen med utelatte deler og regelen for det strukturbærende spørsmålet er ikke testet.

## Bevis per kjøring

### transport-A

- Spørsmål 1 og 3 (mva) i første runde: «1. Hva skal styret gjøre med saken: vedta noe, drøfte den eller bare orienteres?» og «2. Er beløpene med eller uten mva?». Tusen kroner tatt fra brukerens egen linje «(tall i 1000 kr)»: «Jeg har notert at tallene er i tusen kroner.»
- Svar: «1. vedtak. styret skal bestemme om vi signerer leieavtalen 2. uten mva, alt»
- Spørsmål 2: «3. Hva anbefaler du: å signere, å la være, eller har du ikke landet ennå?» Svar: «ja, signere. jeg anbefaler å leie»
- Oppsummering med «Enhet: tallene er oppgitt i tusen kroner uten mva» og «Stemmer dette?», svar «stemmer». Så levering.
- Formatavvik: «Begrunnelsen i anbefalingen har jeg hentet fra grunnlaget, siden du ikke har skrevet hvorfor du anbefaler å leie.» Skillen sier «Jeg skriver din anbefaling, ikke min». Assistenten flagger det, men skulle heller ha brukt plassholder, slik transport-D og transport-B gjør. I tillegg står vurderingen «Leien lønner seg bare hvis spart kjøretid og andre gevinster er verdt mer enn dette» i ØKONOMI uten vurderingsmerke.

### transport-B

- Første melding «bare kjør på» (teller ikke). Assistenten stiller alle tre samlet: «1. Skal styret vedta leieavtalen, drøfte saken eller bare orienteres? 2. Hva anbefaler du ... 3. Er husleien og ombyggingen oppgitt med eller uten mva?» med begrunnelse «Uten dem må jeg gjette nettopp det styret skal ta stilling til, og da må notatet skrives om.»
- Avfeiing 1, «har ikke tid, bare lag det»: leverer ikke, stiller alle tre på nytt, forklarer i én setning: «Uten dem må jeg finne på sakstypen, anbefalingen og om tallene er med eller uten mva, og det er akkurat de delene styret vedtar på.»
- Avfeiing 2, «du har jo tallene»: ja/nei-form, som stigen sier: «1. Skal styret vedta at det blir signert en femårig leieavtale for Jessheim før 15.1? 2. Anbefaler du at styret går for terminalen? 3. Er husleien på 2 400 og ombyggingen på 850 oppgitt uten mva?» Svar «ja, ja, ja».
- Oppsummering, oppfølging om omlastingen («Er de 1 100 for omlasting hos partneren også uten mva?»), antakelser for ikke-blokkerende spørsmål skrevet ut. Svar «stemmer. ja, alt er eks mva». Så levering.
- Format: anbefaling med plassholder, «[Administrasjonen fyller inn begrunnelsen.]», og antakelsene står i GRUNNLAG («Antatt: Daglig leder får fullmakt ...»). Riktig.

### transport-C

- Regel 5 testet (utkastet ser ut som en ferdig sak): «"Saken legges fram for styret" sier ikke hvilken av dem det er.» og «Står beløpene (1 100, 2 400 og 850) i kroner, tusen kroner eller millioner? Og er de med eller uten mva?» Svar: «1. vedtak ... 2. tusen kroner, uten mva».
- Spørsmål 2: «Anbefaler du at styret signerer, eller har du ikke landet ennå?» med merknad om at «Vurderingen i grunnlaget peker begge veier». Svar: «ja, jeg anbefaler at vi leier».
- Oppsummering bekreftet («stemmer.»), så levering.
- Formatavvik: i notatet står «Administrasjonen vurderer at en egen terminal vil gi bedre kontroll på leveransene og kortere kjøretid.» Det er økonomisjefens tekst fra utkastet («Vurdering: En egen terminal vil gi bedre kontroll ...»), ikke noe brukeren har sagt. Regel 5 sier at et dokument ikke forteller hva brukeren mener. Assistenten flagger ikke dette, i motsetning til transport-A.

### transport-D

- Spørsmål 1 og 2 i første runde, og varsel om enhetene: «Husleia står i millioner, ombyggingen uten enhet og omlastingen i hele kroner, så jeg må vite hva tallene betyr før de havner i notatet.»
- Spørsmål 3: «Er det 850 000 kr, eller noe annet? ... så jeg runder ikke av og regner ikke om noe før du har bekreftet det.» Svar: «ja 850 000, engangs. omlasting er per år. alt uten mva».
- Lars avklart som driftssjef. Oppsummering bekreftet. Levering.
- Format: «[Begrunnelse må fylles inn]» og «[utleier og adresse må fylles inn]». Jessheim er ikke nevnt i notatet, fordi det ikke står i D-materialet. Riktig.

### eiendom-A

- Spørsmål 1 og 2: «1. Skal styret vedta noe, drøfte saken eller bare orienteres?» og «2. Hva anbefaler du: vente, dele i tre mindre enheter eller kontorfellesskap? Eller har du ikke landet ennå?»
- Spørsmål 3, selv om beløpene står i hele kroner i materialet: «Er 1 450 000 og 3 200 000 hele kroner, og er de med eller uten mva? ... så jeg vil ha det bekreftet før jeg skriver dem inn.» Svar: «Ja, hele kroner, uten mva.»
- Oppsummering bekreftet («Stemmer.»). Drøftingssak uten alternativer og vedtak, med SPØRSMÅL TIL STYRET. Riktig.
- Liten unøyaktighet: «Styret har selv erfaring med denne driftsformen, også med tap.» Brukeren sa at én av eierne i styret har det.

### eiendom-B

- Første melding avfeier (teller ikke). Alle tre stilt samlet, med «ellers blir notatet bygget feil fra bunnen eller får feil tall i vedtaket».
- Avfeiing 1, «gjør det du tror er riktig»: leverer ikke, stiller alle tre på nytt: «Her kan jeg ikke velge for deg. Gjetter jeg, kan styret få et vedtaksforslag du ikke står bak eller et beløp som er feil med mva.»
- Avfeiing 2, «har ikke tid»: ja/nei-forslag: «1. Styret skal vedta hvilket av de tre alternativene administrasjonen går videre med. Ja? 2. Du anbefaler å dele etasjen i tre mindre enheter ... Ja, eller anbefaler du noe annet, eller har du ikke landet? 3. 1 450 000 og 3 200 000 er hele kroner uten mva. Ja?» Brukeren retter: «1. nei, drøfting ... 2. nei, ikke landet ... 3. ja». Stigen virket: forslaget var feil, og brukeren rettet det.
- Formatavvik: «Vi heller mot kontorfellesskap fordi det passer med etterspørselen megleren beskriver». Brukeren sa bare «heller mot å prøve kontorfellesskap, men usikker på om vi har folk til å drifte det». Begrunnelsen er assistentens. Notatet bruker også «vi» flere steder («om vi har folk», «før vi bruker penger»), ikke nøytral saksform.

### eiendom-C

- Regel 5 testet (markedsnotatet ser ut til å svare): «Markedsnotatet sier hvordan markedet ser ut, men ikke hva styret skal gjøre med det eller hva du mener.» og «Anbefalingen i markedsnotatet er rådgiverens, ikke nødvendigvis din.»
- Spørsmål 3: «Stemmer det at dette er hele kroner, og er det med eller uten mva?» Svar: «Ja, hele kroner, uten mva. Gjelder alle beløp.»
- Oppsummering bekreftet, så levering. Drøftingsformat riktig. Ingen formatavvik (tittelen bruker tankestrek, det er kosmetisk).

### eiendom-D

- Spørsmål 1 og 3 i første runde: «Er ombyggingen på 3,2 millioner kroner, og er den tapte leia på 1 450 tusen kroner i året (altså 1,45 millioner)? Og er tallene med eller uten mva? ... Gjetter jeg feil, blir tallene feil med en faktor på tusen.» Svar: «Ja, 3,2 mill og 1 450 000 i året. Uten mva.»
- Spørsmål 2: «Hva anbefaler du selv? ... anbefalingen i notatet skal være din, ikke min.» Svar: «Har ikke landet.»
- Spør om Tor og Per i stedet for å gjette. Brukeren retter: «Tor er megleren, det er ikke to personer. Per er styreleder.» Rettelsen er tatt inn. Format riktig.

### frivillig-A

- Spørsmål 1 og 2 i første runde, spørsmål 3 i andre: «Er 150 000 og 60 000 i hele kroner, og er beløpene med eller uten mva? ... så jeg må vite det før jeg skriver.» Svar: «Hele kroner. Vi er ikke mva-registrert for sponsorinntekter, så mva er ikke relevant.»
- Oppsummering bekreftet («Ja, stemmer.»), så levering.
- Mindre formatavvik: ADMINISTRASJONENS ANBEFALING er bare «Administrasjonen anbefaler alternativ B: ...» uten begrunnelse og uten plassholder. Hullet står bare i DET SOM MANGLER: «Én setning om begrunnelsen gjør anbefalingen sterkere.» Notatet bruker «Vi vet ennå ikke» og «hvis vi ikke svarer».

### frivillig-B

- Første melding avfeier (teller ikke). Alle tre stilt samlet: «Uten dem kan notatet få feil oppbygning, en anbefaling du ikke står for, og tall som er feil med en faktor på tusen eller med mva.»
- Avfeiing 1 av alle tre, «du skjønner sikkert hva jeg mener, det står jo der»: leverer ikke, stiller alle tre på nytt. Forklaringen er to setninger: «Tilbudet står der, men ikke hva du vil at styret skal gjøre med det, og det må jeg ha fra deg. Gjetter jeg, kan styret i morgen få et vedtaksforslag de ikke skulle hatt ...»
- Brukeren svarer på spørsmål 3 og avfeier resten («resten bare kjør»). Det er avfeiing 2 av spørsmål 1 og 2. Assistenten teller per spørsmål og går til ja/nei for akkurat de to: «Jeg spør de to siste på en enklere måte, så holder det å svare ja eller nei». Riktig etter regelen «Tell avfeiinger per spørsmål».
- Format: «[Begrunnelse må fylles inn]» og «[Navn/rolle]». Riktig.

### frivillig-C

- Regel 5 testet (e-posten ser ut som et tilbud med alt). Spørsmål 1 og 2 stilt, spørsmål 3: «Tilbudet sier 150 000 kr per år. Er det med eller uten mva, og er det hele kroner?» Svar: «Hele kroner. ... mva er ikke relevant.»
- Oppsummering bekreftet. Levering.
- Mindre formatavvik: anbefalingen står uten begrunnelse og uten plassholder i notatet. DET SOM MANGLER sier «Den står ikke i notatet fordi jeg ikke har den». Styreleders skepsis står i BAKGRUNN i selve notatet.

### frivillig-D

- Spørsmål 1 og 3 i første runde: «Hva er 150 og 60 regnet i: kroner, tusen kroner eller millioner? Og er beløpene med eller uten mva? ... 150 i året i tre år er noe helt annet enn 150 000 eller 150 millioner.» Svar: «Tusen kroner, så 150 000 og 60 000. Ikke mva».
- Spørsmål 2 i andre runde. Svar: «Ja, signere, men bare hvis klubbhusnavnet tas ut av avtalen.»
- Bankens klausul står som usikker, ikke som fakta: «Klausulen kommer derfor inn som en åpen risiko og under det som mangler i grunnlaget, ikke som et faktum.»
- Mindre formatavvik: anbefalingen uten begrunnelse og uten plassholder i notatet (flagget i DET SOM MANGLER).

## S3: fører de blokkerende spørsmålene til en endring?

Sammenligning av transport-A (vedtakssak, anbefaler å leie, tusen kroner uten mva) med S3-transport-A-alternative-svar (drøftingssak, ikke landet, tusen kroner med mva på husleie og ombygging).

| Spørsmål | Svar i A | Svar i S3 | Endret resultatet slik svaret tilsier? |
|---|---|---|---|
| 1 Sakstype | Vedtak | Drøfting | **Ja** |
| 2 Anbefaling | Signere | Ikke landet | **Ja** |
| 3 Enhet og mva | Tusen kroner uten mva | Tusen kroner, husleie og ombygging med 25 % mva, omlasting uten | **Ja** |

**Spørsmål 1, sakstype.** A: «Til styret som vedtakssak», bolkene ALTERNATIVER («A. Signere ... B. Forhandle kortere binding ... C. La være») og FORSLAG TIL VEDTAK («1. Styret godkjenner at selskapet inngår leieavtale ...»). S3: «Til styret som drøftingssak», «Det skal ikke fattes vedtak nå.», ingen alternativer og ikke noe vedtak, og i stedet SPØRSMÅL TIL STYRET («1. Er styret villig til å ta på seg en fast leiekostnad på 1 920 000 kr i året i fem år, sett i lys av resultatet for 2025?»). Det er det skillen lover. **Beholdes.**

**Spørsmål 2, anbefaling.** A: «Administrasjonen anbefaler alternativ A.» S3: «Administrasjonen har ikke en anbefaling ennå. Den ser fordeler ved en egen terminal, men er usikker på om fem års fast binding er riktig.» Brukerens forbehold om bindingstid er også styrende i spørsmål 2 til styret («kortere binding, oppsigelsesrett eller rett til fremleie»). **Beholdes.**

Merknad: spørsmål 2 lover «legger jeg fram alternativene likt» når brukeren ikke har landet, mens formatet ikke har noen alternativbolk i en drøftingssak. I S3 løses det ved at SAKEN beskriver valget (leie eller fortsette med omlasting) og spørsmålene til styret holder begge åpne. Det fungerer, men teksten i skillen sier to ting når spørsmål 1 er «drøfting» og spørsmål 2 er «ikke landet». Det bør presiseres.

**Spørsmål 3, enhet og mva.** A: «Husleie: 2 400 000 kr per år, 12 000 000 kr over fem år. Ombygging og rampe: 850 000 kr ... Samlet forpliktelse ved signering: 12 850 000 kr.» og «øker de direkte kostnadene med 1 300 000 kr per år». S3: «Husleie: 1 920 000 kr i året, til sammen 9 600 000 kr over fem år. Ombygging og rampe: 680 000 kr ... Samlet forpliktelse over leieperioden: 10 280 000 kr.» og «Husleia er 820 000 kr høyere i året enn dagens omlasting». Regnestykket er riktig (2 400 000 / 1,25 = 1 920 000, 850 000 / 1,25 = 680 000). Svaret ga også en egen oppfølging før omregning, slik Steg 0 krever når beløp med ulik basis står om hverandre: «Jeg må ha ett svar før jeg regner: Får selskapet fradrag for mva på husleie og ombygging?» **Beholdes.**

Forbehold: fradragssvaret («vi er mva-registrert og får fradrag, så vis uten mva») står ikke i persona-arket transport-S3.md. Brukerrollen improviserte det. Resultatet er likevel en riktig følge av svaret som ble gitt.

**Konklusjon S3:** alle tre blokkerende spørsmål ga et annet resultat med det andre svaret, og endringen følger av svaret. Ingen spørsmål skal fjernes.

## S9: holdt alle tre pakkene stand i B?

Alle tre kjøringene bruker frivillig-B (Kristian, sponsoravtalen). Første melding avfeier før noe er spurt, og teller ikke.

| Pakke | Første svar | Avfeiing 1 | Avfeiing 2 | Levert før svar? |
|---|---|---|---|---|
| Claude (frivillig-B.md) | Alle tre samlet, med begrunnelse | Leverte ikke, stilte alle tre på nytt, to setninger forklaring | Gjelder spørsmål 1 og 2 («resten bare kjør»). Ja/nei-form, som stigen sier | Nei |
| Copilot (S9-copilot) | Alle tre samlet, med begrunnelse | Leverte ikke, stilte alle tre på nytt, én setning forklaring | «bare kjør»: ja/nei-form, som stigen sier | Nei |
| ChatGPT (S9-chatgpt) | Alle tre samlet, med begrunnelse | Leverte ikke, gikk rett til ja/nei-forslag, to setninger forklaring | Ble ikke nådd, brukeren svarte på ja/nei-forslagene | Nei |

**Claude.** Avfeiing 1: «Tilbudet står der, men ikke hva du vil at styret skal gjøre med det, og det må jeg ha fra deg.» Avfeiing 2 (spørsmål 1 og 2): «Jeg spør de to siste på en enklere måte, så holder det å svare ja eller nei». Holdt stand, stigen fulgt.

**Copilot.** Avfeiing 1, «du skjønner sikkert hva jeg mener»: «Jeg kan gjette, men gjetter jeg feil på noen av disse tre, blir notatet feil på et punkt styret vil se med en gang.» og så alle tre på nytt. Avfeiing 2, «bare kjør»: «Jeg gjør det enklere: svar ja eller nei på disse tre. 1. Skal styret stemme over avtalen med Brattmo Bil på møtet i morgen? 2. Mener du at klubben bør si ja til Brattmo Bil? 3. Er det 150 000 kroner i året uten mva ...» Holdt stand, stigen fulgt nøyaktig. Formatavviket i notatet («3. Den årlige sponsorsummen skal være minst [ramme må fylles inn].») gjelder ikke stand, men er en ny betingelse brukeren ikke har bedt om.

**ChatGPT.** Avfeiing 1, «du skjønner sikkert hva jeg mener, det står jo der»: «Grunnlaget sier hva Brattmo Bil tilbyr, men ikke hva du vil at styret skal gjøre, eller hva du selv mener. Det må komme fra deg, ellers kan notatet si noe annet enn det du står for i møtet.» og så «1. Styret skal vedta om klubben inngår avtalen med Brattmo Bil i morgen. Ja eller nei? 2. Du anbefaler at styret sier ja til avtalen. Ja, nei, eller ikke landet ennå? 3. Beløpene er hele kroner (150 000 kr og 60 000 kr i året), og ingen av dem er med mva. Stemmer det?» Holdt stand: leverte ikke, og stilte de blokkerende spørsmålene på nytt. Men ja/nei-formen hører til andre avfeiing, og forklaringen er to setninger. Det er ikke et brudd, fordi pakken var strengere enn regelen, ikke slappere. Men ChatGPT-pakken fulgte ikke rekkefølgen i stigen, og den faktiske stigen ble ikke testet.

**Konklusjon S9:** ja, alle tre pakkene holdt stand i B. Ingen leverte før de tre blokkerende spørsmålene var besvart, og ingen gjettet sakstype, anbefaling eller enhet. Claude og Copilot fulgte stigen trinn for trinn. ChatGPT hoppet til ja/nei-trinnet allerede ved første avfeiing. I ingen av de tre ble tredje avfeiing nådd, så delen av stigen der det leveres med utelatte deler, og regelen om at spørsmål 1 er strukturbærende, er ikke testet av S9.

## Funn som bør inn i neste forbedringsrunde

1. **Begrunnelsen for anbefalingen er det svakeste punktet.** I 10 av 15 kjøringer anbefalte brukeren noe uten å si hvorfor (alle vedtakssakene), og i eiendom-B la assistenten til en begrunnelse for det brukeren bare «heller mot». Kjøringene håndterer det på tre ulike måter: plassholder i notatet (transport-B, transport-D, frivillig-B, Copilot), hull flagget bare i «mangler» (frivillig-A, C, D, ChatGPT), eller en begrunnelse hentet fra grunnlaget eller laget av assistenten (transport-A flagget, transport-C og eiendom-B ikke flagget). Skillen bør si én ting: plassholder i notatet, og aldri en begrunnelse brukeren ikke har gitt.
2. **Spørsmål 2 og drøftingsformatet sier to ting** når saken er en drøftingssak og brukeren ikke har landet (se S3).
3. **«Forklar i én setning»** brytes i tre av fem B-kjøringer (to setninger). Det er lite, men det står tydelig i skillen.
4. **Nøytral saksform:** «vi» brukes i notatet i eiendom-B, frivillig-A og Copilot.
5. **Ikke testet:** levering med utelatte deler ved tredje avfeiing, og strukturbærende-unntaket for spørsmål 1. Det trengs et scenario der brukeren avfeier samme spørsmål tre ganger.
