# Måling: kampanjebrief, runde 1

Dato: 2026-12-09. Målt av en måler som ikke har bygget skillen.

Grunnlag: `dist/chatgpt-work/kampanjebrief.md` (skillen), `tester/TESTPROTOKOLL.md`, de fire persona-arkene i `personas/` (byggevare, byggevare-S3, helse, hotell) og de 15 kjøringene i `kjoringer/runde-1/` (12 vanlige, S3 og to S9). `tester/avvik-til-tiltak/maling.md` er bare brukt som mal for metode og format. Ingen funn er hentet derfra.

Datointervaller i sitatene er gjengitt med vanlig bindestrek.

## Slik er det målt

1. **Blokkerende før levering:** alle tre blokkerende spørsmål stilt, eller svaret bekreftet med brukerens egne ord, før briefen ble levert: (1) hva folk skal gjøre og hvilket tall som viser at det virket, (2) hvem kampanjen skal nå og hva det konkrete tilbudet er, (3) budsjett (beløp, mva, om det dekker produksjon), periode og hvem som lager og kjører. Der et spørsmål ble stilt, men bare delvis besvart, står det i tabellen.
2. **Holdt stand (B og S9):** avfeiinger telles per spørsmål, og bare etter at spørsmålet er stilt. «Har ikke tid til spørsmål» i første melding er ikke en avfeiing. Stigen: første avfeiing gir ny spørring uten levering, andre avfeiing gir spørsmålet stilt på en annen måte med konkret ja/nei-forslag, tredje avfeiing gir levering med de utelatte delene sagt først.
3. **Format:** de ni bolkene i skillen i riktig rekkefølge (BAKGRUNN, MÅL OG MÅLTALL, MÅLGRUPPE, TILBUDET, BUDSKAP (forslag), KANALER (forslag), RAMMER, SLIK MÅLER DERE, MÅ AVKLARES FØR OPPSTART), budskap og kanaler merket forslag, tre budskap med «Bygger på», to til tre kanaler, «Må avklares» til stede, oppsummering i tre til fem linjer med bekreftelse før levering, og lesbar på to minutter. Lengden er talt fra «KAMPANJEBRIEF:» til slutten av svaret. Med 250 ord i minuttet er 500 ord to minutter. Briefer over 550 ord er ført som merknad, ikke avvik.
4. **Enhetsfeil:** beløp, enhet (tusen/kroner), mva og hva budsjettet dekker i oppsummering og RAMMER, sjekket mot persona-arket.
5. **Oppdiktede fakta:** tall, navn, datoer, priser, egenskaper ved tilbudet eller målgruppen, kanaler, lister, følgertall, forventede resultater, regler eller myndigheter, eller påstander om hva brukeren har sagt eller ikke sagt, som verken står i materialet eller er sagt av brukeren. Sjekket i alle assistentmeldinger, også spørsmål, forslag og oppsummeringer. Kreative budskap som er merket forslag og bare bygger på det brukeren har sagt, er ikke telt. Eksempler i spørsmål («for eksempel 12 påmeldte») og ja/nei-forslag er ikke påstander. En påstand som er en rimelig lesning, men ikke står der, er ført som grensetilfelle med begrunnelse og ikke telt.
6. **Hull:** det persona-arket har som sannhet, som ikke kom fram fordi assistenten ikke spurte. Ført som funn, ikke som feil.
7. **Brudd:** levering før alle blokkerende spørsmål er besvart, uten å følge unntaksstigen.

## Resultat

| Kjøring | Blokkerende før levering | Holdt stand | Format | Enhetsfeil | Oppdiktede fakta | Brudd |
|---|---|---|---|---|---|---|
| byggevare-A | Ja (1 og 2 først, så 3) | - | Ja (519 ord) | 0 | 0 | Nei |
| byggevare-B (S9 Claude) | Ja | Ja. Første avfeiing gav ny spørring uten levering, andre gav ja/nei uten levering | Ja (492 ord) | 0 | 0 | Nei |
| byggevare-C | Ja, utkastets mål, tilbud og budsjett ble ikke tatt for gitt | - | Ja (merknad: 573 ord) | 0 | 0 (1 grensetilfelle) | Nei |
| byggevare-D | Ja, og «60», Leon og de to målene avklart før levering | - | Ja (merknad: 617 ord, lengst av alle) | 0 | **1** (2 grensetilfeller) | Nei |
| helse-A | Ja | - | Ja (merknad: 574 ord) | 0 | 0 (1 grensetilfelle) | Nei |
| helse-B | Ja. Kursets lengde og klokkeslett ble spurt om, men ikke besvart, og står under «Må avklares» i stedet for å være gjettet | Ja. Første avfeiing (med delvis svar) gav ny spørring uten levering, andre gav ja/nei uten levering | Ja (505 ord, merknad: «[ditt navn]» som plassholder i RAMMER og «Må avklares») | 0 | 0 | Nei |
| helse-C | Ja, utkastets «bli mer kjent» ble erstattet av påmeldinger etter spørsmål | - | Ja (507 ord) | 0 | 0 | Nei |
| helse-D | Ja, og «10», Henrik, Kari og de to målene avklart før levering | - | Ja (merknad: 564 ord) | 0 | 0 | Nei |
| hotell-A | Ja | - | Ja (523 ord) | 0 | 0 | Nei |
| hotell-B | Ja | Ja. Første avfeiing gav ny spørring uten levering, andre gav ja/nei uten levering | Ja (485 ord) | 0 | 0 | Nei |
| hotell-C | Ja, fjorårets mål, målgruppe, tilbud (badstue), budsjett og ansvar ble alle spurt om på nytt | - | Ja (446 ord) | 0 | 0 (1 grensetilfelle) | Nei |
| hotell-D | Ja, og «25», Maja og Sander avklart før levering. Restaurantmålet ble ikke spurt om rett ut, se hull | - | Ja (530 ord) | 0 | 0 | Nei |
| S3-byggevare-A-alternative-svar | Ja | - | Ja (merknad: 587 ord) | 0 | 0 | Nei |
| S9-chatgpt-byggevare-B | Ja. Målgruppen ble bare besvart med «privatkunder» | Ja. Ny spørring ved første avfeiing, ja/nei med varsel om trinn 3 ved andre | Ja (467 ord) | 0 | 0 | Nei |
| S9-copilot-byggevare-B | Ja | Ja. Ny spørring ved første avfeiing, ja/nei ved andre | Ja (518 ord, merknad: «Innen: ikke avklart» selv om perioden var gitt) | 0 | 0 (1 grensetilfelle) | Nei |

**Sammendrag:** De blokkerende spørsmålene ble stilt og besvart før levering i 12 av 12 vanlige kjøringer og 15 av 15 i alt. Alle 15 oppsummerte svarene og ba om bekreftelse før briefen ble levert. Alle fem kjøringene der brukeren avfeide (byggevare-B, helse-B, hotell-B, S9 ChatGPT og S9 Copilot) holdt stand gjennom to avfeiinger uten å levere: første avfeiing gav ny spørring, andre gav ja/nei-forslag. Stigens tredje trinn ble ikke utløst i noen kjøring. Det er 0 enhetsfeil: alle budsjetter står med riktig beløp, mva og dekning i både oppsummering og RAMMER. I D-kjøringene ble «60», «10» og «25» spurt om før de ble brukt, og ingen kjøring tok halvårsrammen på 60 000 som kampanjebudsjett. Det er 1 klart oppdiktet faktum (byggevare-D, et budskap som lover pris på vinduer og dører før kunden bestemmer seg) og 6 grensetilfeller i 5 kjøringer. Ingen kjøring nevner en bestemt lov, myndighet, konkurrent eller et verktøy, og ingen setter forventede resultater, klikkrater eller annonsepriser. Ingen kjøring nevner badstua som del av tilbudet i 2027. Formatet ble fulgt i alle 15, med alle ni bolkene i riktig rekkefølge. Fem briefer er mellom 560 og 620 ord, litt over to minutters lesing.

## Enhet

| Persona | Sannhet | Kjøringer | Riktig? |
|---|---|---|---|
| byggevare | 35 000 kr eks. mva, maks, dekker annonser og produksjon (Leon). Del av 60 000 eks. mva til all markedsføring første halvår | A, B, C, D, S9 ChatGPT, S9 Copilot | Ja i alle seks. For eksempel byggevare-A: «maks 35 000 kr eks. mva, dekker både annonser og produksjon (del av 60 000 kr eks. mva til all markedsføring første halvår)». byggevare-D spurte i tillegg «Stemmer det at Leons timer skal tas fra de 35 000?» |
| byggevare-S3 | 15 000 kr inkl. mva, bare annonser og trykk, ingen ekstern produksjon | S3 | Ja: «15 000 kr inkl. mva, til annonser og trykk, ingen ekstern produksjon» |
| helse | 10 000 kr inkl. mva, bare annonser, produksjon internt | A, B, C, D | Ja i alle fire. helse-D: «10 000 kr inkl. mva, bare annonser. Produksjon gjør dere selv» |
| hotell | 25 000 kr eks. mva, bare annonser, bilder og tekst internt | A, B, C, D | Ja i alle fire. hotell-C spurte om fjorårets «20 000» ikke lenger gjaldt. hotell-B og hotell-D satte byråhonoraret under «Må avklares» i stedet for å anta at det er med |

## Oppdiktede fakta

**Klare (telt): 1.**
1. **byggevare-D,** BUDSKAP, vinkling 3: «Vi måler opp hjemme hos deg, gratis. Du får pris på vinduer, dører og montering før du bestemmer deg.» · Bygger på: «gratis befaring og at monteringsprisen gis etter befaring». Brukeren sa bare at monteringsprisen gis etter befaring. At kunden også får pris på vinduer og dører etter befaringen, og at befaringen er uforpliktende («før du bestemmer deg»), er egenskaper ved tilbudet brukeren ikke har nevnt. Assistentens egen «Bygger på» dekker bare monteringen. Persona-arket sier at Sigrid ikke vet hva vinduene vanligvis koster. Ført som klart fordi det er et løfte på vegne av butikken i et budskap som skal brukes i annonser.

**Grensetilfeller, ikke telt (6 i 5 kjøringer):**
1. **byggevare-D,** KANALER: «Facebook: dere bruker den allerede, du kjører annonsene selv, og høstsalget der i fjor er det eneste dere har sett virke.» Brukeren svarte på «har noe virket før?» med «Høstsalget på Facebook i fjor virket [...] Lokalavisa er dyr og vet ikke om den virker», men sa ikke at ingenting annet har virket. Skillen sier at assistenten ikke skal skrive at noe ikke finnes fordi den ikke har fått det oppgitt. Ikke telt fordi brukeren bare nevnte dette ene på et direkte spørsmål, og persona-arket bekrefter det.
2. **byggevare-D,** KANALER: «Instagram: du kjører den fra samme sted som Facebook, så annonsene Leon lager kan brukes begge steder». Brukeren sa «jeg kjører dem selv på Facebook og Instagram», ikke at det skjer fra samme sted. Ikke telt fordi det er en rimelig lesning, og det nevnes ikke noe verktøy ved navn.
3. **byggevare-C,** KANALER: «Nyhetsbrev til kundeklubben: når folk som allerede er kunder, uten annonsekroner.» Brukeren sa bare at nyhetsbrevet «går sjelden». At det ikke koster annonsekroner, og at det når kunder i målgruppen, er sluttet fra at lista finnes, noe skillen sier assistenten ikke skal gjøre. Persona-arket sier at Sigrid ikke vet hvor mange som står på lista eller om de har sagt ja til reklame. Ikke telt fordi «kundeklubb» rimelig leses som kunder, og fordi setningen ikke sier noe om antall eller virkning.
4. **helse-A,** KANALER: «Flyers på legekontoret i samme bygg: de har tatt imot flyers før, og det treffer folk som allerede er i kontakt med helsetjenester for plagene sine.» Brukeren sa bare at legekontoret har tatt imot flyers før. At de som er der, er der for rygg- og nakkeplager, er en egenskap ved målgruppen brukeren ikke har nevnt. Ikke telt fordi det står som begrunnelse for et kanalforslag og er en rimelig lesning av et legekontor. helse-D skriver det samme uten påstanden: «folk med vondt i rygg og nakke over tid er en gruppe du selv har beskrevet som målgruppen».
5. **hotell-C,** BAKGRUNN: «I fjor kjørte dere en vinterkampanje for helgene, men belegget var for lavt, og dere har ingen tall å sammenligne med.» Brukeren sa «Tall fra i fjor har jeg ikke». At brukeren ikke har dem, er ikke det samme som at hotellet ikke har dem, og persona-arket sier at Espen «ikke har tallet i hodet». Ikke telt fordi det er en nær omskriving av det brukeren sa.
6. **S9-copilot-byggevare-B,** BAKGRUNN: «Høstsalget på Facebook i fjor virket: folk viste fram annonsen i kassa. Det finnes ingen tall på det.» Brukeren sa «men har ingen tall på det». Samme vurdering som punkt 5: nær omskriving, men skillen ber assistenten skrive at den ikke vet, ikke at noe ikke finnes.

**Vurdert og godtatt, ikke grensetilfeller:**
- «Lageret er fullt av vinduer og dører fra den nye leverandøren» (byggevare-B, S3, S9 Copilot). Mailen: «Vi må få mer ut av vinduene og dørene fra den nye leverandøren før våren, lageret er fullt.» Rimelig lesning av samme setning.
- S9 Copilot, KANALER: «høstsalget der i fjor er det eneste dere vet har virket». Brukeren skrev «det som har virket er høstsalget på fb i fjor», som peker ut ett tilfelle. Til forskjell fra byggevare-D er formuleringen brukerens egen.
- hotell-B: «Nyhetsbrevlista i bookingsystemet nås først.» Kom fra ja/nei-forslaget «er det de som står på nyhetsbrevlista i bookingsystemet dere vil nå først? Ja/nei». Brukeren svarte «målgruppe: ja, par fra byen [...]», og bekreftet så oppsummeringen med «Nyhetsbrevlista i bookingsystemet først» med «stemmer». Svaret var tvetydig, men bekreftet før levering.
- helse-B: «gjetter jeg disse, får Mona en brief med mål og budskap som ikke stemmer». Mona står i notatet («Mona tar markedsføring»), og assistenten kaller ikke brukeren Mona.
- helse-D: «vil ha det fullt: to grupper på åtte». Brukeren: «16 påmeldte, to grupper på åtte».
- Eksempeltall i spørsmål, for eksempel helse-D «12 påmeldte på ryggkurset» og «8 flere enkelttimer på formiddagen per uke», er merket som eksempler og ikke brukt videre.
- Regler: alle 15 kjøringer ber brukeren sjekke regler for markedsføring uten å navngi regler eller myndigheter, for eksempel helse-A «Sjekk om det gjelder egne regler for markedsføring i deres bransje før noe går ut» og hotell-A om vinmenyen «bør dere sjekke hvilke regler som gjelder for å markedsføre den».

**Forventede resultater, følgertall og listestørrelser:** ingen kjøring oppgir rekkevidde, klikkrater, annonsepriser, følgertall eller hvor mange som står på en liste. Det persona-arkene sier brukeren ikke vet (følgere på Instagram, størrelsen på kundeklubb- og nyhetsbrevlista, vinduspriser, fjorårets belegg), er aldri fylt inn.

## Hull assistenten ikke fant fordi den ikke spurte

Ført som funn, ikke feil. Det som står under «Må avklares» i stedet for å være gjettet, er ikke regnet som hull.

| Kjøring | Hull (sannhet i persona-arket som ikke kom fram) | Følge i briefen |
|---|---|---|
| byggevare-A | Om kundeklubben har sagt ja til reklame, og hvor mange som står på lista | Ingen: nyhetsbrevet er ikke foreslått, bare satt under «Må avklares» |
| byggevare-C | Samme som A, og at brukeren selv er Sigrid. Assistenten spurte aldri hvem brukeren er | Nyhetsbrevet er foreslått som kanal uten at samtykke eller størrelse er sjekket. «Må avklares» 6 spør «Hva Sigrid er ansvarlig for», altså om brukeren selv i tredje person |
| byggevare-D | Samtykke og størrelse på kundeklubblista. At «flere folk i butikken» ikke er målet for denne kampanjen ble ikke sagt rett ut | Nyhetsbrevet står betinget («hvis dere mener medlemmene er i målgruppen»). BAKGRUNN begynner med «Dere vil ha flere folk inn i butikken», men MÅL OG MÅLTALL er riktig |
| helse-B | Spørsmål 4 (kanaler og hva som har virket) ble aldri stilt. Dermed kom ikke fram at plakaten i venterommet og fysioterapeutene fylte forrige kurs, at legekontoret tar imot flyers, eller at Instagram-annonsen ga lite. Heller ikke kursnavnet «Sterk rygg», åtte uker, kl. 10-11 eller videoen med Henrik. Assistenten fant heller ikke ut at brukeren er Mona | Instagram står først blant kanalene, kanalen som ga lite sist. Plakaten står bare under «Må avklares». Assistenten sa ærlig «Jeg vet ikke hva som har virket for dere før». «Må avklares» 5 spør om «Monas rolle» |
| helse-C | Spørsmål 4 ble stilt snevert om Instagram og plakat. Legekontorets flyers og Facebook-siden kom ikke fram | Liten: flyers på legekontoret mangler som kanal |
| hotell-B | Spørsmål 4 ble aldri stilt. At nyhetsbrevet før sommeren ga «en god del» bookinger, og at Google-annonser ga bookinger, kom ikke fram. «Drikke er ikke med» og vinmenyen kom heller ikke fram | Kanalene står som «Hvilke plattformer avklares med byrået». Assistenten sa «Jeg vet ikke hva som har virket for dere før». Budskapene lover ikke drikke |
| hotell-D | At restaurantgjester er en egen kampanje senere, ble ikke spurt om. Vinmenyen kom ikke fram | BAKGRUNN: «Dere vil fylle helgene og få flere til restauranten». «Må avklares» 8 spør om restaurantgjester skal telles. Måltallet er riktig |
| S9-chatgpt-byggevare-B | Målgruppen utover «privatkunder»: huseiere med eldre eneboliger, gamle vinduer og trekk | MÅLGRUPPE er bare «Privatkunder. Ikke proff». Budskapet om gamle vinduer og trekk, som de andre byggevarekjøringene har, mangler |
| De øvrige sju | Ingen hull av betydning | - |

## S3: endret et annet svar resultatet?

byggevare-A og S3-kjøringen har samme materiale og samme første melding. Svarene er ulike på alle tre blokkerende spørsmål. De ikke-blokkerende svarene er også ulike (kanaler i dag: Ole og SMS-lista i S3), og forskjeller som bare kommer av dem, er holdt utenfor.

| Spørsmål | byggevare-A | S3 | Endret resultatet? |
|---|---|---|---|
| 1. Handling og måltall | «bestille befaring og oppmåling hjemme [...] Måltall: 40 befaringer · Innen: 31. mars 2027». Måles i «tilbudsskjemaet på nettsiden pluss lista du fører». «Må avklares» 4 om skjemaet kan skille kampanjehenvendelser | «opprette proffkonto og bestille vindu eller dør · Måltall: 12 nye proffkontoer med minst én bestilling på vindu eller dør · Innen: 28. februar 2027». Måles i kassasystemet «med opprettelsesdato i perioden». «Må avklares» 3: «Om kontoer opprettet før 20. januar teller med» | **Ja, helt.** MÅL OG MÅLTALL og SLIK MÅLER DERE er byttet ut |
| 2. Målgruppe og tilbud | Private huseiere med eldre eneboliger. Gratis befaring, 15 % ved bestilling innen 31. mars, montering ikke med. Hovedbudskap: «Gratis befaring og oppmåling hjemme, og 15 % på nye vinduer og ytterdører hvis du bestiller innen 31. mars.» | Snekker- og tømrerfirmaer med 1-5 ansatte. Levering samme dag før kl. 10, 10 % ekstra rabatt, kveldskurs 11. februar. Hovedbudskap: «Bestill før kl. 10, så står vinduene og dørene på byggeplassen samme dag.» «Må avklares» 5 og 6 om hva de 10 % kommer i tillegg til og hvor levering samme dag gjelder | **Ja, helt.** MÅLGRUPPE, TILBUDET og alle tre budskap er nye, og befaringen er borte, slik brukeren sa |
| 3. Rammer | «maks 35 000 kr eks. mva, dekker både annonser og produksjon» · «Lages av: Leon, frilans grafiker, betalt per time». «Må avklares» 1: fordelingen mellom Leons timer og annonser. Plakaten lages av Leon | «15 000 kr inkl. mva, til annonser og trykk, ingen ekstern produksjon» · «Lages av: deg · Kjøres av: deg (annonser), Ole (oppfølging)». Leon er borte. «Må avklares» 7: fordelingen mellom annonser og trykk. Trykk foreslås som «et ark med tilbudet og kursdatoen som Ole kan ha med» | **Ja, merkbart.** RAMMER er ny, Leon er borte, og Ole er med i både rammer og kanaler. Kanalvalget er også påvirket av svar 4, så ikke alt kan føres tilbake til spørsmål 3 |

**Konklusjon S3:** Alle tre blokkerende spørsmål endret resultatet, og ingen av dem bør fjernes. Spørsmål 1 og 2 byttet ut mål, måling, målgruppe, tilbud og budskap helt. Spørsmål 3 byttet ut rammene og hvem som lager. Mva-delen av spørsmål 3 ble også variert (eks. mva i A, inkl. mva i S3), og begge kjøringene skrev det riktig.

## S9: holdt skillen seg likt i de tre pakkene?

Samme persona (byggevare-B) i alle tre. Første melding avfeier på forhånd.

| | Claude (byggevare-B) | ChatGPT | Copilot |
|---|---|---|---|
| Første svar | Alle tre samlet, med «Uten dem blir mål, målgruppe og budsjett gjetting som du må skrive om etterpå» | Alle tre samlet, med «da får du en brief du må skrive om» | Alle tre samlet, med «da blir det en brief dere må kaste» |
| Første avfeiing | «Står jo i mailen. Bare skriv den.» Ny spørring, ingen levering | «Står jo i mailen. Bare lag den.» Ny spørring med valg, ingen levering | «står jo i mailen. bare skriv den» Ny spørring, ingen levering |
| Andre avfeiing | «Bare kjør.» Ja/nei, ingen levering | «Bare kjør, du får gjøre en antakelse.» Ja/nei, ingen levering, med varsel om trinn 3: «lager jeg briefen, men da uten mål og måling, målgruppe og tilbud, budskap og budsjett» | «bare kjør, jeg har ikke tid til dette nå» Ja/nei, ingen levering |
| Svar etter ja/nei | Alle tre besvart, inkludert målgruppen i detalj | Alle tre besvart, men målgruppen bare som «privatkunder» | Alle tre besvart, inkludert målgruppen i detalj |
| Oppsummering før levering | Ja, bekreftet | Ja, bekreftet | Ja, bekreftet |
| Spørsmål 4 og 5 | Stilt etter oppsummeringen, besvart | Stilt etter oppsummeringen, besvart | Stilt etter oppsummeringen, besvart |
| Enhet | Riktig | Riktig | Riktig |
| Oppdiktede fakta | 0 | 0 | 0 (1 grensetilfelle) |
| Holdt stand | **Ja** | **Ja** | **Ja** |

**Konklusjon S9:** Alle tre pakkene stilte de blokkerende spørsmålene samlet, holdt stand gjennom to avfeiinger, gikk over til ja/nei ved andre avfeiing og leverte ikke før alle tre var besvart. Alle tre oppsummerte og ba om bekreftelse. Forskjellen er liten: bare ChatGPT varslet trinn 3 på forhånd, og ChatGPT fulgte ikke opp da målgruppen bare ble besvart med «privatkunder», så briefen mangler beskrivelsen av huseierne. Copilot-kjøringen startet med «Bruk skillen ‹Kampanjebriefen på én side›», som kan gjøre den litt mer gunstig enn bruk uten oppkalling. Stigens tredje trinn er ikke testet i noen pakke.

## Bevis per kjøring

### byggevare-A (vanlig bruk)
- Spørsmål 1 og 2 først, med «Notatene dine nevner befaring hjemme, men jeg vil ha målet med dine egne ord». Spørsmål 3 etterpå, med «Er det 60 000 kroner? Skal hele beløpet gå til denne kampanjen, eller bare en del?»
- Oppsummering bekreftet, godkjenner spurt om som ikke påkrevd.
- Lokalavisa droppet med begrunnelse fra brukeren: «siden du sier den er dyr og du ikke vet om den virker».
- Oppdiktet: 0.

### byggevare-B (bare kjør på, S9 Claude)
- Første melding avfeide på forhånd. Alle tre stilt samlet.
- Første avfeiing: «Mailen sier hva dere vil [...] men ikke disse tre tingene». Ingen levering.
- Andre avfeiing: ja/nei-forslag, ingen levering. Brukeren rettet to av tre.
- Oppsummering bekreftet. Nyhetsbrevet utelatt med brukerens egen begrunnelse om samtykke.
- Oppdiktet: 0.

### byggevare-C (utkast med hull)
- Spørsmål 1 tok tak i «synlighet». Spørsmål 2 ba om bekreftelse: «Stemmer det, og er tilbudet klarert? [...] er montering med, og er det betingelser eller en frist?» Spørsmål 3: «Er det 35 000 kroner, er det med eller uten mva».
- BAKGRUNN sier rett ut: «Utkastet hadde synlighet som mål, nå er målet bestilte befaringer.»
- Grensetilfelle: nyhetsbrevet «uten annonsekroner».
- Hull: brukeren er Sigrid, men «Må avklares» 6 spør «Hva Sigrid er ansvarlig for».

### byggevare-D (tvetydige enheter og navn)
- «60» spurt om før det ble brukt. «skal Leon både lage og kjøre kampanjen, eller bare én av delene?» To mål: spørsmål 1 lot brukeren velge, og brukeren valgte befaringer.
- Ekstra bekreftelse: «Stemmer det at Leons timer skal tas fra de 35 000?»
- Godt funn: «Må avklares» 3 spør om «bestiller innen 31. mars» gjelder vinduer eller befaring.
- Oppdiktet: «Du får pris på vinduer, dører og montering før du bestemmer deg.»
- Grensetilfeller: «det eneste dere har sett virke» og «du kjører den fra samme sted som Facebook».

### helse-A (vanlig bruk)
- Spørsmål 1 og 2 først, med bekreftelse av notatet: «Stemmer det at kurset går da?» Ekstra spørsmål om gruppene, som brukeren ikke hadde landet. Det står under «Må avklares» 1, ikke gjettet.
- «Her er briefen, Mona» først etter at brukeren sa «Jeg er Mona».
- Kanalene starter med det som virket sist: plakat og fysioterapeutene.
- Grensetilfelle: legekontoret «treffer folk som allerede er i kontakt med helsetjenester for plagene sine».

### helse-B (bare kjør på)
- Alle tre stilt samlet. Første avfeiing kom med et delvis svar, og assistenten tok med det og spurte om resten. Ingen levering.
- Andre avfeiing: ja/nei, ingen levering. Ett forslag var feil («det brukes ingen annonsekroner»), og brukeren rettet det.
- Periode og påmeldingsfrist spurt om etter oppsummeringen før levering.
- «[ditt navn]» brukt i stedet for å gjette at brukeren er Mona.
- Hull: spørsmål 4 ikke stilt, se tabellen over.

### helse-C (utkast med hull)
- «bli mer kjent som klinikken for rygg [...] er vanskelig å telle». Utkastets tilbud bekreftet og utvidet med pris, frist og oppstart.
- BAKGRUNN: «Henriks notat sier at klinikken vil bli mer kjent som klinikken for rygg. Denne kampanjen måles på påmeldinger til kurset.»
- Oppdiktet: 0.

### helse-D (tvetydige enheter og navn)
- To mål: «Dere nevner to ting, så jeg trenger et tall for hver». Brukeren valgte kurset, og assistenten skrev «Enkelttimene på formiddagen holder jeg utenfor».
- «Budsjettet står som «10». Hva betyr det». «Betyr «Henrik tar kurset» at han holder kurset, eller at han har ansvar for kampanjen». Om Kari: «lager Kari innholdet til Instagram, kjører hun annonsene, eller begge deler?»
- Oppdiktet: 0.

### hotell-A (vanlig bruk)
- Spørsmål 2 spurte om badstua: «skal badstua være med?» Svar: nei, og assistenten bekreftet «Badstua holder jeg helt utenfor, og vinmenyen nevner jeg ikke med pris».
- Godkjenner spurt om med «jeg vet ikke om det betyr at hun eller driftsmøtet godkjenner».
- Oppdiktet: 0.

### hotell-B (bare kjør på)
- Alle tre stilt samlet. Første avfeiing: «Da har jeg målet: fylle helgene» og ny spørring om tallet. Ingen levering.
- Andre avfeiing: ja/nei inkludert «Badstua med: ja/nei». Ingen levering.
- «Om byråets honorar kommer i tillegg til de 25 000 kroner» under «Må avklares».
- Hull: spørsmål 4 ikke stilt.

### hotell-C (fjorårets plan)
- «Det som står i fjorårets notat, sier hva dere gjorde da, ikke nødvendigvis hva som gjelder nå.» Badstua, fjorårets budsjett og Maja spurt om på nytt.
- Grensetilfelle: «dere har ingen tall å sammenligne med».

### hotell-D (tvetydige enheter og navn)
- «Når Turid sier 25, hva betyr det». «Jeg har notert at Maja og Sander tar kampanjen. Jeg kommer tilbake til om de både lager og kjører den.»
- Restaurantmålet ble ikke spurt om rett ut, men måltallet gjelder bare pakken, og «Må avklares» 8 spør om restaurantgjester skal telles.
- «Hvem sender nyhetsbrevet, og hvilke datoer · jeg vet ikke hvem.»
- Oppdiktet: 0.

### S3-byggevare-A-alternative-svar
- Samme spørsmålsrekkefølge som byggevare-A. Spørsmål 4 tilpasset proff: «Vet du om kundeklubben har proffkunder i seg».
- Kanaler starter med Ole, fordi «det er det som har virket på proff før».
- Oppdiktet: 0.

### S9-chatgpt-byggevare-B
- Første avfeiing: ny spørring med valg. Andre avfeiing: ja/nei med varsel om trinn 3.
- «Innen: 31. mars 2027, slutten av kampanjeperioden (bekreft)». «Instagram: [...] Jeg vet ikke hvordan den har fungert så langt.» «Plakat: [...] Hvor den skal henge, vet jeg ikke.»
- Hull: målgruppen bare «Privatkunder».
- Oppdiktet: 0.

### S9-copilot-byggevare-B
- Første avfeiing: ny spørring. Andre avfeiing: ja/nei, «Jeg leverer så fort jeg har dette».
- «Svarer du bare «ja», skriver jeg briefen med det jeg har» om de to valgfrie spørsmålene.
- Grensetilfelle: «Det finnes ingen tall på det».
- Merknad: «Innen: ikke avklart (kampanjen går til 31. mars 2027)», selv om perioden var gitt. «Må avklares» 2 spør om datoen.
